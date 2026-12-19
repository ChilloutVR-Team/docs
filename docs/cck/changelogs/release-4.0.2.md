# CCK 4.0.2 Release Notes

## Changelog:

- Combined the CVRAvatarPickupMarker and SpawnablePickupMarker components into a new CVRContentPlacard component
    - The UI has been redesigned to better display the content image and publication status, and responds to whether the content is available to you or does not exist
    - It can also display **Worlds, Groups, and Profiles**, with exposed events to recycle a card at runtime
    - The old components still work as before, and now have a migration GUI to convert them to the new placard
- Added damage number customization to `CombatSystem` and `Object Health`
    - Damage numbers can be toggled, use a custom number sprite sheet, and have their own damage and healing colors
    - Example sprite sheets are included in `CVR.CCK/Assets/Textures`
- Removed the project requirement for the Force Text Asset Serialization mode
    - Unity can ignore this project setting for complex scene assets, so it was not a reliable requirement
- Removed "Meow" from the Standard Locomotion state tag
- Fixed world builds failing to open the temporary scene copy in projects with binary-serialized scenes
