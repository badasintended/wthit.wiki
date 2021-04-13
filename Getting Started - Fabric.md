To get started making a WTHIT plugin, add the following to your `build.gradle`

## Repository
```gradle
repositories {
  maven { url "https://bai.jfrog.io/artifactory/maven" }
}
```

## Dependencies
```gradle
dependencies {
  // compile against the API
  modCompileOnly "mcp.mobius.waila:wthit-api:fabric-${wthitVersion}"

  // run against the full jar
  modRuntime "mcp.mobius.waila:wthit:fabric-${wthitVersion}"
}
```
#### Why compiling against the API?
When you compile against the full jar and use non API classes, your mod could break any time WTHIT updates.
On the other hand, the API jar is guaranteed to be stable. No breaking changes without deprecation time.

When you found yourself needing to touch non API classes, open an issue.
