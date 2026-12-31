# Floating Letters Animation in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/CoolTextDrawingAnimation?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

Letters in the same color as the background, visible only through their moving shadows. Tap letters to collect them in a card.

<img src="docs/preview.webp" width="400" alt="Letters appearing through their shadows">

## How it works

- `TextStyle(shadow = ...)` with an animated offset and blur makes the letters appear.
- `rememberInfiniteTransition` moves each letter, delayed by its position in the word.
- `updateTransition` slides the card in.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later. To build from the terminal, use `./gradlew assembleDebug`.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/cooltextdrawinganimation/MainActivity.kt).

## License

[MIT](LICENSE)
