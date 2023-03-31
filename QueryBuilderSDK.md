`QueryBuilderSDK` provides several functions to configure the module as a whole.

## `static func setComparableTypes(to array: [(any IsComparable.Type)])`
`QueryBuilder` conforms several common types to `IsComparable` out of the box:
* `Bool`
* `Date`
* `String`
* `Int`
* `Double`
* `Float`
If you've conformed additional types to `IsComparable`, you need to call `setComparableTypes` in your `AppDelegate`

```swift
// AppDelegate.swift

import QueryBuilderSwiftUI
import UIKit

class AppDelegate: NSObject, UIApplicationDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey : Any]? = nil) -> Bool {
        QueryBuilderSDK.setComparableTypes(to: [FeedEntry.Status.self, Feed.self])
        return true
    }
}
```

```swift
// MyApp.swift

import SwiftUI

@main
struct MyApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate
    
    var body: some Scene {
        WindowGroup {
            MyView()
        }
    }
}
```