# iOS Interview Prep Handbook

This document contains categorized iOS interview questions for senior-level roles (Nagarro, EPAM, FANG-level).

---

## 1. Closures & Memory Management
- What is the scope of a closure in Swift?
- What is an escaping closure vs a non-escaping closure?
- What is a capture list? Why do we use `[weak self]` or `[unowned self]` inside closures?
- How do closures cause retain cycles? Give an example.
- Difference between strong, weak, and unowned references.
- Explain ARC (Automatic Reference Counting) in iOS.
- How would you debug a memory leak in an iOS app?
- When do you use `autoreleasepool`?

---

## 2. SwiftUI & View Lifecycle
- What is the `View` protocol in SwiftUI?
- What is the difference between `@State`, `@StateObject`, `@ObservedObject`, and `@EnvironmentObject`?
- What is the difference between `@State` and `@StateObject`?
- What is a `Context` view in SwiftUI?
- Explain the SwiftUI view lifecycle.
- How does SwiftUI handle UI updates internally?
- What is the difference between SwiftUI and UIKit lifecycle methods?

---

## 3. Notifications
- Difference between Push Notification, Silent Notification, and Mutable Notification.
- How does APNs (Apple Push Notification service) work?
- How do you handle background notifications in iOS?
- What is `UNNotificationServiceExtension`? When would you use it?
- What is the difference between local notification and push notification?

---

## 4. Concurrency & Multithreading
- Explain concurrency in iOS.
- Difference between concurrency and parallelism.
- Difference between synchronous and asynchronous execution.
- How does GCD (Grand Central Dispatch) work? Explain queues (serial, concurrent).
- What is a Dispatch Group? Give a real-world use case.
- What is `dispatch_wait` and when would you use it?
- Difference between GCD and OperationQueue.
- What are structured concurrency features in Swift (`async/await`, `Task`, `TaskGroup`)?
- Difference between `Task {}` and `Task.detached`.
- How do you handle cancellation in Swift concurrency?
- What are race conditions? How do you avoid them?
- Explain multithreading in Swift with examples.

---

## 5. Swift Core Concepts
- Why is Swift called a Protocol-Oriented Programming (POP) language?
- Difference between OOP and POP.
- Explain Generics in Swift with an example.
- What are property wrappers in Swift? Explain `@State`, `@Binding`, `@Published`.
- What is `@Sendable` in Swift concurrency?
- Explain difference between `==` and `===`.
- What happens if a struct contains a reference type property?
- Explain tuples in Swift.
- Explain factorial pattern in Swift.
- Explain debouncing and throttling in Swift with use cases.

---

## 6. Architecture & Design Patterns
- Explain MVVM and its pros/cons.
- Difference between MVC, MVVM, and VIPER.
- Why is MVVM preferred in SwiftUI apps?
- What are SOLID principles? Explain with examples in Swift.
- What is dependency injection? Why do we use it?
- Example of Singleton in iOS. What are the drawbacks of Singleton?

---

## 7. iOS Lifecycle & App States
- Explain iOS app lifecycle.
- Difference between `viewDidLoad`, `viewWillAppear`, `viewDidAppear`.
- What are the iOS app states? (Active, Inactive, Background, Suspended, Not Running).
- What happens when an app goes to background?
- Can API calls continue in background state?
- What is AppDelegate vs SceneDelegate?

---

## 8. Core Data & Database
- What is Core Data? How is it different from SQLite?
- What are Core Data entities, attributes, and relationships?
- Difference between NSManagedObject and NSEntityDescription.
- How do you perform batch updates in Core Data?
- How do you handle versioning and migration in Core Data?
- Difference between Core Data, Realm, and SQLite.
- What are lightweight vs heavyweight migrations?

---

## 9. Networking
- How do you perform API calls in Swift (URLSession example)?
- Difference between URLSession dataTask, downloadTask, and uploadTask.
- What is `Codable` in Swift?
- How do you implement retries and exponential backoff in networking?
- How do you secure API communication in iOS?
- Explain debouncing in API calls (search bar example).

---

## 10. Frameworks & Features
- Explain Bluetooth integration in iOS.
- How do you implement In-App Purchases (IAP) in iOS?
- What is Swift Combine framework? Compare it with RxSwift.
- How does Combine handle backpressure?
- Difference between `map`, `flatMap`, and `compactMap` in Combine.
- What is `@Published` in Combine?

---

## 11. Quick Fire Senior-Level Questions
- What is the difference between `@MainActor` and `actor` in Swift concurrency?
- Explain structured vs unstructured concurrency.
- How do you implement caching in an iOS app?
- How do you handle offline data sync in iOS apps?
- What is dependency inversion principle? Apply it in Swift.
- How would you design a media streaming app (like Netflix/Spotify) architecture in iOS?
