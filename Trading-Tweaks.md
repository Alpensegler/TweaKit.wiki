Tweaks can be Traded. Trade is the collective name for import and export.

## Tradable

`TweaKit` uses JSON for trade under the hood. Since not every type can be encoded/decoded as a JSON value, only types that conform to `Tradable` can be traded.

Here is the definition for `Tradable`:

```swift
public protocol Tradable {
    static func unmarshal(from value: TweakTradeValue) -> Self?
    func marshalToValue() -> TweakTradeValue
}

enum TweakTradeValue {
    case bool(Bool)
    case int(Int)
    case uInt(UInt)
    case double(Double)
    case string(String)
    case array([TweakTradeValue])
}
```

Here is the example JSON from the demo app:

```jsonc
{
  "supported_version" : 1, // this is a reserved field.
  "tweaks" : [
    {
      "list" : "Root View",
      "section" : "Interaction",
      "tweak" : "Shake To Show Tweaks",
      "value" : false
    },
    {
      "list" : "Root View",
      "section" : "UI",
      "tweak" : "Navigation Title",
      "value" : "Example"
    },
    {
      "list" : "Sketch",
      "section" : "Actions",
      "tweak" : "Order",
      "value" : [
        "undo",
        "redo",
        "clear"
      ]
    },
    {
      "list" : "Sketch",
      "section" : "Info",
      "tweak" : "Name",
      "value" : "The Sketch"
    },
    {
      "list" : "Sketch",
      "section" : "Line",
      "tweak" : "Line Color",
      "value" : "#FFFF0000"
    },
    {
      "list" : "Sketch",
      "section" : "Line",
      "tweak" : "Line Width",
      "value" : 1.4
    },
  ]
}
```

The reason why using a general name like `Tradable` rather than a specified name like `JSONConvertible` is that we may support other data-interchange formats in the future.

## Import

`TweaKit` does not allow you to change the value of a tweak directly like `myTweak = true`. But you can achieve this by importing new values for the tweak.

To import tweaks, you need to provide a `TweakTradeSource` to `TweaKit`. `TweaKit` has a builtin source called `TweakTradeFileSource`, you can use it to import tweaks from local json file:

```swift
let source = TweakTradeFileSource(name: "Sample Tweaks", filePath: Bundle.main.path(forResource: "tweaks", ofType: "json")!)
Tweaks.context.import(from: source) { error in
   if error == nil { return }
   // error handling code
}

```
You can also create your source type by conforming to the `TweakTradeSource` protocol.

Instead of import tweaks programmatically, you can also import tweaks in the tweak UI. You can feed the sources through `TweakContextDelegate`:

```swift
func tradeSources(for context: TweakContext) -> [TweakTradeSource] {
    [
        TweakTradeFileSource(name: "Sample Tweaks", filePath: Bundle.main.path(forResource: "tweaks", ofType: "json")!),
    ]
}
```

Import is useful when it comes to feature flagging. For example, the server can dynamically turn off a feature for some users by sending `false` as the tweak value to these users.

## Export

You can also export tweaks from the tweak UI. You can export
1. a single tweak
2. tweaks in a section
3. tweaks in a list
4. tweaks in a preset

Preset is a way to group tweaks upon exporting. You can add a tweak to a preset by:

```swift
myTweak.addExportPreset("My Preset")
```

To export tweaks, you need to provide a `TweakTradeDestination` to `TweaKit`. `TweaKit` has several builtin destination types: 
1. `TweakTradePasteboardDestination` will set the general pasteboard's string value with the JSON string.
2. `TweakTradeConsoleDestination` will print the JSON string to console.
3. `TweakTradeActivityDestination` will feed the JSON data to a `UIActivityViewController`.
