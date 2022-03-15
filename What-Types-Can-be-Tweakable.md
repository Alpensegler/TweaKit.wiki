You can use `TweaKit` to tweak the value of types like `Bool`, `Int`, `String`, and so on.

## Tweakable

So how does `TweaKit` know whether a type is tweakable? The answer is `Tweakable`. Only types that conform to `Tweakable` can be passed to a `Tweak` initializer.

Here is the definition of `Tweakable`:

```swift
public protocol Tweakable: Storable {
    static var primaryViewReuseID: String { get }
    static var primaryView: TweakPrimaryView { get }

    static var hasSecondaryView: Bool { get }
    static var secondaryView: TweakSecondaryView? { get }
}
```

Every `Tweakable` type must have a primary view. The primary view is used for showing and tweaking the value, for example, `Bool` uses a switcher as its primary view.

Each tweak list maintains a reuse poll of primary views, so a list with hundreds of tweaks will not initialize hundreds of primary views.

A `Tweakable` type can opt-in a secondary view when its primary view has not enough room to display the UI for users to change the value. For example, `UIColor` uses a secondary view which uses some sliders for adjustment.

Primary here means the view is displayed alongside the tweak name in the list UI and secondary means the view is shown in a bottom panel sheet.

`TweaKit` has already made types that work out of the box conform to `Tweakable` and provide a default implementation for `RawRepresentable`.

## Storable

`Tweakable` inherits from `Storable`, which make `Tweakable` can be stored by `TweaKit`.

Here is the definition of `Storable`:

```swift
protocol Storable {
    static func convert(from data: Data) -> Self?
    func convertToData() -> Data
}
```

`Storable` is a type that can be stored by `TweaKit`. Since `TweaKit` stores value in the form of `Data`, the responsibility of `Storable` is to perform the conversion between `Self` and `Data`.

## I Want to Make My Types Tweakable

Firstly, Please check [Intermediate Tweak Types](https://github.com/Cokile/TweaKit/wiki/Intermediate-Tweak-Types) to see if reorder or selection meet your need. 

If not, you need to make your type conform to `Tweakable`.

For example, here is the type representing the app icon:

```swift
enum AppIcon: String, CaseIterable {
    case primary = "Default"
    case darkLaser = "Dark Laser"
}

extension AppIcon: Tweakable {
    static var primaryViewReuseID: String {
        TweakPrimaryViewDisclosurer.reuseID
    }
    static var primaryView: TweakPrimaryView {
        TweakPrimaryViewDisclosurer()
    }
    static var hasSecondaryView: Bool {
        true
    }
    static var secondaryView: TweakSecondaryView? {
        AppIconSecondaryView()
    }
}
```

The implementation of `AppIconSecondaryView` is omitted for simplicity, if you want to see the complete code, please check the demo app.
