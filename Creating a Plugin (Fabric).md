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
In your `fabric.mod.json` add a custom value
```json5
{
  "waila:plugins": {
    "id": "mymod:my_plugin",
    "initializer": "foo.bar.Baz",
  }
}
```
`waila:plugins` can also be an array of objects instead of a singular object.    
A required field can be added to specify mods required for that plugin to be loaded.
It can either be a single string or an array of strings.
```json5
{
  "waila:plugins": {
    "id": "mymod:my_plugin",
    "initializer": "foo.bar.Baz",
    "required": "mod_a" 
  }
}
```
