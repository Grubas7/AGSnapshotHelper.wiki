# Single device definition

## Acceptance criteria:
- Device definition object must allow to set device UI specific properties
-- size
-- safeAreaInsets
-- layoutMargins
-- horizontalSizeClass
-- verticalSizeClass
-- preferredContentSizeCategory
-- layoutDirection
-- directionalLayoutMargins
-- ?
- Single device must be accessible for Swift and Objective-C
- New device definition can be created at any time outside library (no needs to update library in case of new device release)

## Proposal:

Use NSObject subclass with `DeviceViewMockable` protocol conformance
```swift
class Phone_4Inches: NSObject, DeviceViewMockable {
    var name = "iPhone SE"
    var size = .init(width: 320.0, height: 568.0)
    var layoutMargins = .init(top: 8.0, left: 16.0, bottom: 8.0, right: 16.0)
    ...
}
```

# List of iOS devices
- Is accessible for Swift and Objective-C
- List must contain all possible variants
-- iPhone 3.5": portrait / landscape
-- iPhone 4": portrait / landscape
-- iPhone 4.7": portrait / landscape
-- iPhone 5.5": portrait / landscape
-- iPhone 5.8": portrait / landscape right / landscape left
-- iPad: portrait / landscape / portrait split view / landscape split view large / landscape split view small / landscape split view half
-- iPad Pro 10.5": portrait / landscape / portrait split view / landscape split view large / landscape split view small / landscape split view half
-- iPad Pro 12.9": portrait / landscape / portrait split view / landscape split view large / landscape split view small / landscape split view half

## Proposal:

```swift
?
```