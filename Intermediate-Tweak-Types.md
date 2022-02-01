`TweaKit` has already made frequently used primitive types tweakable, such as `Bool`, `Int`, `Double`, `String` and so on. These types should cover most of the use cases. But `TweaKit` is beyond than that.

## Reorder

Suppose you have a type represents the order of the tabs of your app home page:

```swift
enum HomeTab: CaseIterable {
    case feed
    case chat
    case me
}
```

And you want to change the order of these tabs, then you can create a tweak like:

```swift
@Tweak(name: "Home Tabs", defaultValue: HomeTab.allCases)
static var homeTabs
```

Here the type of `homeTabs` is `[HomeTab]`. Before you can use `TweaKit` to reorder elements of it, You need to make `HomeTab` meets some constraints:

```swift
extension HomeTab: TweakSecondaryViewItemConvertible {
    var displayText: String {
        switch self {
        case feed: return "feed"
        case chat: return "chat"
        case me: return "me"
        }
    }
}
```

If your type has already conformed to `CustomStringConvertible` or `RawRepresentable where RawValue: TweakSecondaryViewItemConvertible` then you can use the default implementation `TweaKit` provided:

```swift
enum HomeTab: String {
    // ...
}

extension HomeTab: TweakSecondaryViewItemConvertible {
  // do nothing here, use the default implementation
}
```

`TweakSecondaryViewItemConvertible` inherits from `Storable` and `Equatable` so also make your types conform to these protocols. Please check [What Types Can be Tweakable](https://github.com/Cokile/TweaKit/wiki/What-Types-Can-be-Tweakable) for more information about `Storable`.

Primitive types have already conformed to `TweakSecondaryViewItemConvertible`.

## Selection

Suppose you have a type that represents the l10n of your type:

```swift
enum L10N: CaseIterable {
    case en
    case zh
    case ja
}
```

And you want to switch the l10n, then you can create a tweak like:

```swift
@Tweak(name: "App L10N", defaultValue: L10n.en, options: L10N.allCases)
static var currentL10N
```
Here the type of `currentL10N` is `L10n`. Before you can use `TweaKit` to select a l10n options, You need to make `L10N` conform to `Selectable`, which is simply a type alias of `TweakSecondaryViewItemConvertible` mentioned above.

That's it.

