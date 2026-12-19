# CCK 4.0.3 Release Notes

## Changelog:

- Added support for the newer face tracking system, which can set animator parameters instead of just blendshapes
    - This already works on `2026.3.0` stable
- Added `PauseBuiltInBlinking` and `PauseBuiltInGaze` to the `CVRFaceTracking` component
    - They're enabled by default and only show up in Unified Expressions mode
    - When enabled, they stop the built-in blinking and eye movement when the corresponding unified expressions are set via OSC
- Added a warning when using the `CVRFaceTracking` component with v2 synced parameters
- Added validation for the Animator Update Mode
- Added new `CVRParameterStream` entries (requires `2026.4.0-nightly.5` or higher)
    - Transform local scale and global scale
    - Gesture value left and right
    - `User/Owner Primary Color`, `Secondary Color`, and `Emission Color` R/G/B
    - `General/Local Player Eye Tracking` and `General/Local Player Mouth Tracking`
- Player Color can now be used as the source for the default color in the AAS color menu
    - This uses the wearer's player colors (primary/secondary/emission) when applying the default profile
- Fixed LTCGI not working
