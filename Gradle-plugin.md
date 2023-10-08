# Gradle plugin
**A nice way to manage the ShowCase dependencies**


It was added in ShowCase 0.2.9, together with new project architecture.

## Installation

To install the ShowCase gradle plugin simply:
```kotlin
plugins {
    id("io.github.rebokdev.ShowCase-Gradle")
}
```

## Usage

You can access the package IDs via the ShowCase object, here's an example:
```kotlin
dependencies {
   implementation(ShowCase())
}
```


## Available dependencies in the ShowCase object

```
ShowCase() - all dependencies in one bundle
  ⤷ ShowCase.Core - Core dependency providing basic stuff for making slideshows.
  ⤷ ShowCase.Themes() -> All official themes in one package
    ⤷ ShowCase.Themes.nova -> The recommended theme for most slideshows
  ⤷ ShowCase.Exports() -> All official exports in one package
    ⤷ ShowCase.Exports.pptx -> ShowCase pptx export(for now only for jvm, it uses POI)
```