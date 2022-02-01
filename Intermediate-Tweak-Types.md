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

And you want to change the order of these tabs, then you can create such tweak like:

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




