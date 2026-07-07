# RNSVGFilters Xcode 27 Reproduction

Minimal Expo SDK 57 project reproducing a CocoaPods/Xcode build failure from
`react-native-svg@15.15.4`.

With Xcode 27 / iOS 27 SDK, CocoaPods generates the `RNSVG-RNSVGFilters`
resource bundle target with `IPHONEOS_DEPLOYMENT_TARGET = 12.4`, even though the
generated Expo Podfile uses iOS `16.4`.

Related upstream issue:
https://github.com/software-mansion/react-native-svg/issues/2992

## Environment

- Expo SDK `57`
- React Native `0.86.0`
- React `19.2.3`
- `react-native-svg` `15.15.4`
- pnpm
- Xcode `27.0` beta / iOS `27.0` SDK

## Reproduction

```sh
pnpm install
pnpm exec expo prebuild --platform ios --clean
rg -n "RNSVG-RNSVGFilters|IPHONEOS_DEPLOYMENT_TARGET = 12\\.4" ios/Pods/Pods.xcodeproj/project.pbxproj
pnpm ios
```

The generated Pods project contains:

```text
INFOPLIST_FILE = "Target Support Files/RNSVG/ResourceBundle-RNSVGFilters-RNSVG-Info.plist";
IPHONEOS_DEPLOYMENT_TARGET = 12.4;
PRODUCT_NAME = RNSVGFilters;
```

Building with Xcode 27 fails with:

```text
The iOS deployment target 'IPHONEOS_DEPLOYMENT_TARGET' is set to 12.4, but the range of supported deployment target versions is 15.0 to 27.0.x. (in target 'RNSVG-RNSVGFilters' from project 'Pods')
```
