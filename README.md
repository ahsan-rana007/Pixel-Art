# Pixel Art

▶️ **[Play the WebGL demo](https://ahsan-rana007.github.io/Pixel-Art/)**

A pixel-art colouring app built in Unity. Pick a picture from the library and fill in the numbered pixels with the matching colours to reveal the artwork, in both 2D and 3D modes.

## Gameplay / Features

- Colour-by-number pixel painting with a colour palette, colour pointer and brush tools
- Picture library/gallery scene plus daily art challenges
- Separate 2D and 3D colouring scenes
- Helper tools such as bomb and bulb (hint) buttons
- Creation window for finished artwork, with background music and sound effects
- AdMob ads, Unity Purchasing, Google Play Games, OneSignal notifications and analytics integration

## Tech Stack

- Unity 2022.3.11f1
- C#
- TextMesh Pro, Unity UI (uGUI), Unity Purchasing, Visual Scripting
- Google Mobile Ads (AdMob), Google Play Games, OneSignal SDKs

## Project Structure

- `Assets/Scripts/` — colouring logic, palette/UI windows, data, ads and analytics
- `Assets/Scenes/` — LoadingScene, 2DScene, LibraryScene and 3DScene
- `Assets/Images/`, `Assets/Prefab/`, `Assets/Materials/`, `Assets/Sounds/` — artwork and content
- `Assets/GoogleMobileAds/`, `Assets/GooglePlayGames/`, `Assets/OneSignal/` — third-party SDKs
- `Packages/` and `ProjectSettings/` — Unity package and project configuration

## Getting Started

1. Open the project in Unity 2022.3.11f1 (or a compatible 2022.3 LTS version).
2. Open `Assets/Scenes/LoadingScene.unity`, the first scene in the build settings.
3. Press Play, or build for Android/iOS from Build Settings.

## Notes

- AdMob, Google Play Games, OneSignal and Firebase/Google API keys in this repository are placeholders — replace them with your own IDs and config files before publishing.
