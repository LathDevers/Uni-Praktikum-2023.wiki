> Flutter is a cross-platform UI toolkit, that also allows applications to interface directly with underlying platform services.

*The goal is to enable developers to deliver high-performance apps that feel natural on different platforms, embracing differences where they exist while sharing as much code as possible.*

During development:
- Flutter apps run in a VM 
  - this VM offers **stateful hot reload** of changes without needing a full recompile

For release:
- Flutter apps are compiled directly to machine code
  - *(Intel x64 or ARM instructions, or to JavaScript on the web)*

# Architectural layers

Flutter is a **layered** system.

<img src="https://github.com/LathDevers/flutter-training/blob/master/src/flutter-architectural.svg" width="600" />

To the underlying OS, Flutter apps look just like native apps.

### Embedder

- platform-specific
  - Android: Java and C++
  - iOS and macOS: Objective-C
  - Windows and Linux: C++
- *other embedders also exist*

### Flutter engine

- the core of Flutter
- graphics (rasterizes scenes when new frame is to be painted)
- File and Network I/O
- Dart runtime

> exposed by `dart:ui` API

### Flutter framework

This is what developers typically interact with.

- **Foundational** classes and building block services (animation, painting, gestures)
- **tree of renderable objects** (that can be manipulated with dynamically)
- **widgets layer**
- **Material** and **Cupertino** libraries use widgets layer to implement design languages

*Many higher-level features that developers might use are implemented as packages, including platform plugins like `camera` and `webview`, as well as platform-agnostic features like `characters`, `http`, and `animations` that build upon the core Dart and Flutter libraries. Some of these packages come from the broader ecosystem, covering services like in-app payments, Apple authentication, and animations.*

# Anatomy of an app

<img src="https://docs.flutter.dev/assets/images/docs/app-anatomy.svg" width="300"/>

**OS** ← *app package* ← **Runner** ← *pieces* ← **Embedder** ← *rasterized scenes* ← **Engine** ← *scenes* ← **Framework** ← *widget tree* ← **Dart App** ← *UI*

# Reactive UIs

> Flutter is a reactive, pseudo-declarative UI framework.

<img src="https://docs.flutter.dev/assets/images/docs/arch-overview/trees.png" width="800"/>

*inspired by Facebook's React framework*

Flutter uses three trees of objects / three different concepts to make the rendering of a UI as performent as possible.

A **Widget** is an immutable description of part of a UI.
- This means, that a **widget** cannot be changed after creation. *(So how can Flutter update the UI? This is why we need the other 2 trees.)* This is the declarative part of the Flutter framework.
- A **widget** describes the configuration for an **element**.

An **Element** is an instantiation of a **widget** at a particular location in the tree.
- This is the mutable piece of the tree.
- This manages the life cycle of a **widget**.

A **RenderObject** handles size, layout and painting.
- Flutter looks at the tree of **RenderObjects** when drawing the UI.

Widgets are represented by immutable classes.\
These classes configure a tree of objects.\
This is used to manage another tree of objects for layout.\
And this is used to manage another tree of objects for compositing.

> Flutter is a **series of mechanisms** for efficiently propagating changes across these trees.

# Widgets

A widget declares its user interface by overriding the `build()` method, which is a function that converts state to UI.

The `build()` method is by design fast to execute and should be free of side effects, allowing it to be called by the framework whenever needed (potentially as often as once per rendered frame).

Widgets are
- a unit of composition
- building blocks of a UI
- immutable declarations of part of the UI

### Widget hierarchy

```dart
MaterialApp // the container that hosts the Flutter app
└───Scaffold
    └───Builder
        └───Column
            ├───Text
            ├───SizedBox
            └───ElevatedButton
```

1. Each widget nests inside its parent
2. Widgets receive `context` from the parent

Update UI → Framework **replaces widgets in the hierarchy** + compares the old and new widgets and efficiently updates the UI.

Flutter has its own implementations of each UI control, rather than deferring to those provided by the system *(e.g., there is a pure Dart implementation of both iOS and Android switch control)*

This way:
- dev can create any arbitrary changes on widgets
- better performance *(by not having to transition back and forth between Flutter code and platform code)*
- look is not locked to platform

# Sources

[**Flutter Docs**](https://docs.flutter.dev/resources/architectural-overview)\
[<img src="https://upload.wikimedia.org/wikipedia/commons/0/09/YouTube_full-color_icon_%282017%29.svg" width="20"/> **How Flutter renders Widgets**](https://youtu.be/996ZgFRENMs)

---

[*<< Vorherige Seite*](my-first-flutter-app) | [*Nächste Seite >>*](backend)