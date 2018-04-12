# To do

## Single device definition
- Single device must be accessible for Swift and Objective-C

### Proposal:

Use NSObject subclass with `DeviceViewMockable` protocol conformance
```swift
class Phone_4Inches: NSObject, DeviceViewMockable {
    var name = "iPhone SE"
    var size = .init(width: 320.0, height: 568.0)
    var layoutMargins = .init(top: 8.0, left: 16.0, bottom: 8.0, right: 16.0)
    ...
}
```

## List of iOS devices
- must contain all possible variants (e.g.: iPad Pro 10.5", landscape, smaller windows of split view / iPhone X, landscape)

### Proposal:

```swift
?
```
