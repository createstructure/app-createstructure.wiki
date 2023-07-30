## :octocat: Directory structure :octocat:

```
../repo
├── Gemfile
├── android
│   ├── app
│   │   ├── build.gradle
│   │   └── src
│   │       ├── debug
│   │       │   └── AndroidManifest.xml
│   │       ├── main
│   │       │   ├── AndroidManifest.xml
│   │       │   ├── kotlin
│   │       │   │   └── it
│   │       │   │       └── castellanidavide
│   │       │   │           └── createstructure
│   │       │   │               └── createstructure
│   │       │   │                   └── MainActivity.kt
│   │       │   └── res
│   │       │       ├── drawable
│   │       │       │   ├── background.png
│   │       │       │   └── launch_background.xml
│   │       │       ├── drawable-hdpi
│   │       │       │   └── splash.png
│   │       │       ├── drawable-mdpi
│   │       │       │   └── splash.png
│   │       │       ├── drawable-v21
│   │       │       │   ├── background.png
│   │       │       │   └── launch_background.xml
│   │       │       ├── drawable-xhdpi
│   │       │       │   └── splash.png
│   │       │       ├── drawable-xxhdpi
│   │       │       │   └── splash.png
│   │       │       ├── drawable-xxxhdpi
│   │       │       │   └── splash.png
│   │       │       ├── mipmap-hdpi
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-mdpi
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-xhdpi
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-xxhdpi
│   │       │       │   └── ic_launcher.png
│   │       │       ├── mipmap-xxxhdpi
│   │       │       │   └── ic_launcher.png
│   │       │       ├── values
│   │       │       │   └── styles.xml
│   │       │       ├── values-night
│   │       │       │   └── styles.xml
│   │       │       └── values-night-v31
│   │       │           └── styles.xml
│   │       └── profile
│   │           └── AndroidManifest.xml
│   ├── build.gradle
│   ├── gradle
│   │   └── wrapper
│   │       └── gradle-wrapper.properties
│   ├── gradle.properties
│   ├── settings.gradle
│   └── settings_aar.gradle
├── assets
│   └── images
│       ├── GitHub.png
│       ├── autoLogin.png
│       ├── login.png
│       ├── loginError.png
│       ├── manualLogin.png
│       ├── networkError.png
│       ├── settings.png
│       ├── token.png
│       └── use.png
├── docs # documentation
│   ├── CHANGELOG.md
│   ├── LICENSE
│   ├── README.md
│   ├── app-createstructure-Class-UML.svg
│   └── app-createstructure.drawio
├── icon
│   └── createstructure.png
├── ios
│   ├── Flutter
│   │   ├── AppFrameworkInfo.plist
│   │   ├── Debug.xcconfig
│   │   └── Release.xcconfig
│   ├── Runner
│   │   ├── AppDelegate.swift
│   │   ├── Assets.xcassets
│   │   │   ├── AppIcon.appiconset
│   │   │   │   ├── Contents.json
│   │   │   │   ├── Icon-App-1024x1024@1x.png
│   │   │   │   ├── Icon-App-20x20@1x.png
│   │   │   │   ├── Icon-App-20x20@2x.png
│   │   │   │   ├── Icon-App-20x20@3x.png
│   │   │   │   ├── Icon-App-29x29@1x.png
│   │   │   │   ├── Icon-App-29x29@2x.png
│   │   │   │   ├── Icon-App-29x29@3x.png
│   │   │   │   ├── Icon-App-40x40@1x.png
│   │   │   │   ├── Icon-App-40x40@2x.png
│   │   │   │   ├── Icon-App-40x40@3x.png
│   │   │   │   ├── Icon-App-60x60@2x.png
│   │   │   │   ├── Icon-App-60x60@3x.png
│   │   │   │   ├── Icon-App-76x76@1x.png
│   │   │   │   ├── Icon-App-76x76@2x.png
│   │   │   │   └── Icon-App-83.5x83.5@2x.png
│   │   │   ├── LaunchBackground.imageset
│   │   │   │   ├── Contents.json
│   │   │   │   └── background.png
│   │   │   └── LaunchImage.imageset
│   │   │       ├── Contents.json
│   │   │       ├── LaunchImage.png
│   │   │       ├── LaunchImage@2x.png
│   │   │       ├── LaunchImage@3x.png
│   │   │       └── README.md
│   │   ├── Base.lproj
│   │   │   ├── LaunchScreen.storyboard
│   │   │   └── Main.storyboard
│   │   ├── Info.plist
│   │   └── Runner-Bridging-Header.h
│   ├── Runner.xcodeproj
│   │   ├── project.pbxproj
│   │   ├── project.xcworkspace
│   │   │   ├── contents.xcworkspacedata
│   │   │   └── xcshareddata
│   │   │       ├── IDEWorkspaceChecks.plist
│   │   │       └── WorkspaceSettings.xcsettings
│   │   └── xcshareddata
│   │       └── xcschemes
│   │           └── Runner.xcscheme
│   └── Runner.xcworkspace
│       ├── contents.xcworkspacedata
│       └── xcshareddata
│           ├── IDEWorkspaceChecks.plist
│           └── WorkspaceSettings.xcsettings
├── l10n.yaml
├── lib
│   ├── generated
│   │   ├── intl
│   │   │   ├── messages_all.dart
│   │   │   └── messages_en.dart
│   │   └── l10n.dart
│   ├── l10n
│   │   ├── app_en.arb
│   │   └── app_it.arb
│   ├── main.dart
│   ├── model
│   │   ├── Account.dart
│   │   ├── Answers.dart
│   │   ├── CheckboxFormField.dart
│   │   ├── InAppBrowserWithEndingLink.dart
│   │   ├── NetworkCheck.dart
│   │   ├── SettingsData.dart
│   │   └── SettingsType.dart
│   ├── view
│   │   ├── AutoLogin.dart
│   │   ├── Credits.dart
│   │   ├── Home.dart
│   │   ├── Login.dart
│   │   ├── ManualLogin.dart
│   │   ├── NoNetwork.dart
│   │   ├── Settings.dart
│   │   ├── Template.dart
│   │   └── Tutorial.dart
│   └── viewmodel
│       ├── AutoLoginViewModel.dart
│       ├── CredentialsViewModel.dart
│       ├── HomeViewModel.dart
│       ├── LoginViewModel.dart
│       ├── ManualLoginViewModel.dart
│       ├── NoNetworkViewModel.dart
│       ├── SettingsViewModel.dart
│       ├── TemplateViewModel.dart
│       └── TutorialViewModel.dart
├── pubspec.lock
├── pubspec.yaml
└── test
    └── widget_test.dart

56 directories, 117 files
```
