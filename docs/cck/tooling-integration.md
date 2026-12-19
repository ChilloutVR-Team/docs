# CCK Tooling Integration

This page is for authors of shaders, editor extensions and other third party tools that hook into the CCK build process.
It covers the build pipeline introduced in CCK 4 and how to migrate tools that used the CCK 3 build events.

## Scripting Symbols

The CCK defines the following scripting symbols, which you can use to compile code only when the CCK is present.

| Symbol | Defined in |
|---|---|
| `CVR_CCK_EXISTS` | CCK 3 and CCK 4 |
| `CVR_CCK_4_OR_NEWER` | CCK 4 and newer |

```csharp
#if CVR_CCK_4_OR_NEWER
    // CCK 4 build processor code
#elif CVR_CCK_EXISTS
    // CCK 3 build event code
#endif
```

## Build Processors

`CCKBuildProcessor` is the base class for creating build-time content processors, similar to Unity's `AssetPostprocessor`.
The CCK finds every non-abstract class that inherits from it automatically, so all you need is the class itself. It must have a parameterless constructor.

Processors run on a temporary copy of the content being built. Avatars and props are built from an instantiated copy, and worlds are built from a duplicate scene, so you can modify the content freely without touching the source.

!!! warning "Not everything is safe to modify during build"
    Only the objects within the scene are instanced by the CCK. Touching shared assets like animation clips, materials, animator controllers, etc. which do not exist in the scene still requires special handling by your tooling.

### Callbacks

Override the callbacks for the content types your tool cares about.

| Callback | When it runs |
|---|---|
| `OnWantsToBuildAvatar`, `OnWantsToBuildSpawnable`, `OnWantsToBuildWorld` | Before the build starts. Throw an exception to prevent the build. |
| `OnPreProcessAvatar`, `OnPreProcessSpawnable`, `OnPreProcessWorld` | After build validation, before the content is processed and bundled. |
| `OnPostProcessAvatar`, `OnPostProcessSpawnable`, `OnPostProcessWorld` | After processing and bundle creation. Use these to clean up temporary files or assets. |

### Build Context

Processors have access to the following members of the current build.

| Member | Description |
|---|---|
| `CallbackOrder` | Order in which processors are executed. Lower numbers run first. Defaults to `0`. |
| `BuildPurpose` | Why the content is being built, either `OnlinePublish`, `LocalTest`, or `PlayMode`. |
| `RootObject` | The root GameObject of the content being built. |
| `AssetInfo` | The `CVRAssetInfo` of the content being built. |
| `GetAllComponents<T>()` | Finds all components of a type on the content being built. |

`PlayMode` is used when content is built for [Test Mode](../scripting/getting-started/testing-your-content.md#test-mode). Your processors still run on a clone of the content, but no asset bundle is built, so skip steps that only matter for a real build, like shader locking.

### Example

```csharp
using CVR.CCKEditor.ContentBuilder;
using UnityEngine;

public class MyBuildProcessor : CCKBuildProcessor
{
    public override int CallbackOrder => 100;

    public override void OnPreProcessAvatar(GameObject avatar)
    {
        // Only run for online publishing
        if (BuildPurpose != BuildPurpose.OnlinePublish)
            return;

        // Easy access to all components of a type, no matter if it is an Avatar, Prop, or World
        foreach (var renderer in GetAllComponents<Renderer>())
        {
            // Processing logic here
        }
    }
}
```

## Editor-Only Components

Implement the `ICCKEditorOnly` interface on any component that should only exist in the editor. These components are automatically removed at the end of the build process.

```csharp
using CVR.CCKEditor.ContentBuilder;
using UnityEngine;

public class MyEditorTool : MonoBehaviour, ICCKEditorOnly
{
    // Component will be removed during build
}
```

GameObjects tagged `EditorOnly` are also removed from Avatars and Props, matching how Unity already handles them in scenes.

!!! info
    Editor-only components and GameObjects are not counted against the content validations, as they won't be included in the build.

## Build Processor Configuration

Processors can be enabled, disabled, or reordered per project without uninstalling the tool that adds them.
The settings are stored as JSON at `ProjectSettings/CCK/build_processor_settings.json`, keyed by the processor's full type name.

```json
{
  "ProcessorSettings": {
    "CVR.CCKEditor.ContentBuilder.Processors.CaptureWorldPanoramic": {
      "IsEnabled": true,
      "CustomOrder": 10000,
      "OverrideCallbackOrder": false
    }
  }
}
```

`CustomOrder` only replaces the processor's own `CallbackOrder` when `OverrideCallbackOrder` is `true`.

!!! note
    These settings may be exposed in the Control Panel's settings tab in a future update.

## Content Builder API

`ContentBuilderAPI` is the public API for building and uploading CCK content from code.
It supports async/await with cancellation, and reports build status and progress through events.

```csharp
await ContentBuilderAPI.BuildAndUpload(
    assetInfo,
    buildConfig,
    uploadInfo,
    legalAssurance,
    cancellationToken
);
```

!!! danger "Your tool must ask for the legal assurance"
    Any tool that routes the upload through its own interface must prompt the user with the legal assurance in the same way as the native build panel. The user has to confirm themselves that they have the rights to the content being uploaded and that it is tagged appropriately.

    You cannot automate the legal assurance checks for the users of your tool or alternative upload interface.

## Migrating from CCK 3

### Legacy Compatibility

The CCK 3 build events on `CCK_BuildUtility` (`PreAvatarBundleEvent`, `PrePropBundleEvent`, and `PreWorldBundleEvent`) are still fired, so existing tools keep working.
They are invoked by a built-in processor with a `CallbackOrder` of `-1`, before the common processors. They are not fired for `PlayMode` builds.

- Tools using these events keep working without changes
    - For example [Poiyomi](https://github.com/poiyomi/PoiyomiToonShader/blob/52b73edcb11d194ae68084da06a2833248326237/_PoiyomiShaders/Scripts/ThryEditor/External/Editor/AbiAutoAnchor.cs#L14), [Liltoon](https://github.com/lilxyzw/lilToon/blob/e0b739549b87263c007915bc200e0837fa156445/Assets/lilToon/External/Editor/ChilloutVRModule.cs#L20-L27), & [Zettais BakeBlenshapes Tool](https://github.com/ZettaiVR/UnityTools/blob/418e9834c939a0743cbb6eb6a9babd3e39fba63a/BakeBlendshapes/Editor/BakeBlendshapesBuildIntegration.cs#L270-L271)
- CCK 4 no longer enters play mode to upload, so scripts relying on play mode state changes for cleanup need updating
    - For example [UnusedBoneRefCleaner](https://github.com/NotAKidoS/UnusedBoneRefCleaner/blob/f62b1205e51b26de6a794eb094926fc15358f8e4/Editor/CCK_UnusedBoneRefCleaner_BuildHook.cs#L34-L42) & [Zettais RemoveUnneededBones Tool](https://github.com/ZettaiVR/UnityTools/blob/418e9834c939a0743cbb6eb6a9babd3e39fba63a/RemoveUnneededBones/Editor/RemoveUnneededBonesEditor.cs#L123)
- World building now uses a duplicate scene for non-destructive preprocessing
    - This fixes [CVRLuaTools](https://github.com/NotAKidoS/CVRLuaTools/blob/e266cdb1cbc25026478e67bbaf7a4d975926457e/Editor/CCKBuildEventListener.cs#L27-L36) not being able to destroy wrapper components on world build without modifying the source scene
    - See the updated [CVRLuaTools CCKBuildEventListener.cs](https://github.com/NotAKidoS/CVRLuaTools/blob/322bacef0fa848e49a2053c283bae22a49f6115e/Editor/CCKBuildEventListener.cs#L10-L24)

!!! info
    We do not plan to remove these old build events anytime soon, if ever, but we recommend using the new build processors if able. We know some third party packages are only able to hook the CCK via reflection right now & we do plan on solving that in the future.

### Migration Guide

Tools should be updated to use `CCKBuildProcessor` for better reliability and features.

```csharp
// Old (CCK 3)
using ABI.CCK.Scripts.Editor;

public class OldBuildHook
{
    [InitializeOnLoadMethod]
    static void Init()
    {
        CCK_BuildUtility.PreAvatarBundleEvent.AddListener(OnPreBuild);
    }

    static void OnPreBuild(GameObject obj)
    {
        // Logic
    }
}

// New (CCK 4)
using CVR.CCKEditor.ContentBuilder;

public class NewBuildProcessor : CCKBuildProcessor
{
    public override void OnPreProcessAvatar(GameObject avatar)
    {
        // Only run for online publishing
        if (BuildPurpose != BuildPurpose.OnlinePublish)
            return;

        // Easy component access no matter if it is an Avatar, Prop, or World
        foreach (var component in GetAllComponents<Component>())
        {
            // Logic
        }
    }
}
```

If your tool needs to support both CCK 3 and CCK 4, wrap each version in the [scripting symbols](#scripting-symbols) above.
