## Make a class that implements `IWailaPlugin`
```java
public class MyWailaPlugin implements IWailaPlugin {
  @Override
  public void register(IRegistrar registrar) {
      // register your component here
  }
}
```

## Register your plugin
In your `mods.toml`
```toml
[[wailaPlugins]]
id = "mymod:my_plugin1"
initializer = "com.example.MyPlugin1"

# with dependency
[[wailaPlugins]]
id = "mymod:my_plugin2"
initializer = "com.example.MyPlugin2"
required = "mod_a"

# also accept an array of dependencies
[[wailaPlugins]]
id = "mymod:my_plugin3"
initializer = "com.example.MyPlugin3"
required = ["mod_a", "mod_b"]
```
