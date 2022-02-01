### How to Observe the Change of a Tweak

```swift
// hold the token strongly or the observation will stop
let token = $myTweak.startObservingValueChange { oldValue, newValue, manuallyChanged in
    // ...
}

$myTweak.stopObservingValueChange(token: token)
```