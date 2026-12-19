# Setup Unity and CCK

The Content Creation Kit (CCK) is how you create and upload content to ChilloutVR.

## Downloads

##### Download CCK 4

[ :fontawesome-solid-download: Download Content Creation Kit v<span data-cck="cck4.version">…</span>](#){ .md-button .md-button--primary data-cck-href="cck4.downloadUrl" }

[:octicons-book-16: Full Changelog](../changelogs/release-4.0.3/)

##### Download Unity for CCK 4

The CCK requires **Unity <span data-cck="cck4.unity.version">…</span>**.

[ :fontawesome-solid-download: Unity <span data-cck="cck4.unity.version">…</span> (Unity Hub)](#){ .md-button .md-button--primary data-cck-href="cck4.unity.hub" }
[ :fontawesome-solid-download: Unity <span data-cck="cck4.unity.version">…</span> (Win-Executable)](#){ .md-button data-cck-href="cck4.unity.executable" }

!!! info "Regarding the Unity Security Update Advisory"
    **Unity <span data-cck="cck4.unity.version">…</span>** will be flagged by Unity Hub as vulnerable due to a recent Unity Security Update Advisory.
    This issue does not affect the Unity Editor and is specific to player builds only, so __it is safe to use this version__ for creating content in ChilloutVR.

## Installation

1. In Unity Hub, create a new project with Unity <span data-cck="cck4.unity.version">…</span> using the **3D (Built-In Render Pipeline)** template.
2. Import the CCK package downloaded above with **Assets > Import Package > Custom Package**.
3. Once Unity finishes compiling, open the CCK from **ChilloutVR CCK > Control Panel**.

Already have a project with an older CCK in it? Follow [Updating the CCK](#updating-the-cck) instead.

##### Signing in to the CCK

To sign in to the CCK, you will need your Content Creation Kit Master Key. **This is not the same as your ChilloutVR account password.**
You can find your master key through the [Community Hub](https://hub.chilloutvr.net/) in your profile settings under **Access Key Management**.
You will then sign in with that key and your username.

## Updating the CCK

We recommend a clean import every time you update the CCK, even between minor versions.
Importing on top of an old version can leave behind files that were moved or removed, and those leftovers can cause errors.

1. **Back up your project.** Close Unity and copy the whole project folder somewhere safe.
2. **Delete the old CCK folders** from your `Assets/` directory. Delete whichever of these are present:

    | Folder | Shipped with |
    |---|---|
    | `CVR.CCK` | CCK 4 |
    | `ABI.CCK` | CCK 3 and older |
    | `ABI.MODS` | CCK 3 and older |
    | `ABI.QA` | CCK 3 and older |

    These folders only hold files we distribute with the CCK. Never keep your own content inside them, as it is deleted along with them on every update.

3. **Import the new CCK package** with **Assets > Import Package > Custom Package**.

### Upgrading from CCK 3

CCK 3.16.4 was the last release of CCK 3 and used Unity 2021.3.45f2. CCK 4 requires Unity <span data-cck="cck4.unity.version">…</span>, so moving a CCK 3 project over means upgrading both the CCK and Unity.
CCK 4 includes all functionality of CCK 3. You cannot have both in the same project, as they conflict.

1. **Back up your project.** Close Unity and copy the whole project folder somewhere safe.
2. **Check the project is healthy.** Open it in its current Unity version and look for errors in the console. Problems that exist before the upgrade will still be there after it.
3. **Remove CCK 3.** Close Unity and delete the `ABI.CCK`, `ABI.MODS` and `ABI.QA` folders from `Assets/`. Removing the old CCK first avoids a wave of compile errors when the project opens in the new Unity version.
4. **Upgrade Unity.** Follow [Upgrading Unity versions](#upgrading-unity-versions) below.
5. **Import CCK 4.** Once the project opens without errors, import the CCK 4 package downloaded above.

!!! tip "Making tools that hook into the CCK build?"
    See [CCK Tooling Integration](tooling-integration.md) for the CCK 4 build pipeline and how to migrate tools from the CCK 3 build events.

## Upgrading Unity versions

There is no tool that upgrades your project for you, so every step below is done by hand.
The same steps apply to future Unity upgrades.

!!! warning "Upgrades cannot be undone"
    Unity rewrites your project files when it opens them in a newer version. Opening an upgraded project in the older version again is not supported.
    Make a backup before you start, and keep it until you are sure the upgraded project works.

### Unity 2019 or 2021 to Unity 2022

1. **Install Unity <span data-cck="cck4.unity.version">…</span>** with the buttons under [Downloads](#downloads).
2. **Back up your project and remove the old CCK** as described in [Upgrading from CCK 3](#upgrading-from-cck-3).
3. **Update your other tools first.** Shaders, editor extensions and other third party packages need versions that support Unity 2022. Get those from their authors before upgrading, or remove the tools you no longer use.
4. **Change the project's Unity version.** In Unity Hub, click the Unity version next to your project, pick <span data-cck="cck4.unity.version">…</span> and open it. Confirm the upgrade when Unity asks.
5. **Wait for the first import.** Unity reimports every asset in the project, which can take a long time on large projects.
6. **Fix any errors.** If scripts fail to compile, Unity offers to open in Safe Mode. Use it to see which scripts are failing. These almost always come from outdated third party tools, so update or remove them.
7. **Check the Package Manager.** Packages installed through **Window > Package Manager** may need an update for Unity 2022. Update any that show errors.
8. **Import the CCK** and test your content before uploading it.

## Publishing Content

To publish any content, log in to the [Community Hub](https://hub.chilloutvr.net/) and open your content's details page. 
From there, click **Submit for Publication** and follow the on-screen instructions.

You can quickly open the details page in several ways:

* **From the Community Hub:** click the **My Content** button up top, find your created content, and click **Manage**.
* **From the CCK Builder Tab:** click the `▼` utility button in the top-right and select **Open in Browser**.
* **From the CCK Browser Tab:** search for your created content and click the **View on Hub** button.
* **In-game:** use the **Open in Hub** button on the content's in-game details page.

<hr>
**Any questions left?**  
See our [FAQ](faq.md), check out our [Discord](https://discord.gg/ChilloutVR), take a look at our 
[Feedback Platform](https://github.com/ChilloutVR-Team/ChilloutVR/issues) or mention us on Twitter [@ChilloutVR](https://twitter.com/ChilloutVR).