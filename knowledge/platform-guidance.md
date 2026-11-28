# Platform Guidance

## Principle

Respect the conventions of the platform being built for. Do not apply web interaction assumptions to native applications or copy a native pattern into the web without considering user expectations.

## Apple platforms

Reference the Apple Human Interface Guidelines and current SwiftUI/UIKit documentation for:
- Navigation and presentation conventions.
- Typography and system text behavior.
- Safe areas and layout.
- System materials and appearance.
- Platform controls and interaction.
- Accessibility and dynamic type.
- Motion and feedback.

Apple's visual language is a reference for craft and platform fit, not a universal style to imitate in every product.

## Google and Android

Reference Material Design 3 and Android/Jetpack Compose documentation for:
- Design tokens and component behavior.
- Adaptive layouts and window sizes.
- Navigation and system interaction.
- Accessibility and scalable content.
- Android-specific controls and conventions.

Material is a design system, not a requirement that every Android app look identical.

## Cross-platform

### React Native
Use React Native's platform-aware accessibility and component behavior. Verify iOS and Android differences rather than assuming identical output.

### Flutter
Distinguish responsive layout (adapting to available space) from adaptive behavior (adapting to platform and input conventions). Consider phones, tablets, foldables, orientation, keyboard, and pointer input where relevant.

## Web

Use semantic browser-native behavior first. Follow the existing framework and design system. Ensure layouts work with keyboard, pointer, touch, zoom, and assistive technology.

## Decision process

1. Identify the target platform and supported versions.
2. Inspect the current app and platform conventions.
3. Consult official platform documentation for uncertain or consequential decisions.
4. Use shared design language where appropriate, but preserve platform-specific behavior.
5. Test on each target platform when possible; disclose untested platforms.
