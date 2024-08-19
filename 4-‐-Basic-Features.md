### ConfigFactory
- ConfigFactory is the main entry to use Config, you can build a ConfigFactory as following:
```java
    // https://github.com/anhcraft/config/blob/main/example/src/main/java/Main.java
    ConfigFactory factory =
        ConfigFactory.create()
            // register custom type adapter for Location
            .adaptType(Location.class, new LocationAdapter())
            
            // enable settings for the normalizer, here it ignores default values (e.g. zero, false, null)
            .enableNormalizerSetting(SettingFlag.Normalizer.IGNORE_DEFAULT_VALUES)
            
            // ignore empty dictionary
            .enableNormalizerSetting(SettingFlag.Normalizer.IGNORE_EMPTY_DICTIONARY)
            
            // use custom naming policy: automatically transforms camcelCase (field name) into kebab-case (property name)
            .useNamingPolicy(NamingPolicy.KEBAB_CASE)
            .build();
```
- Configuration management should be placed in a central place, consider making your own singleton config manager or a static utility class. For memory and performance reason, only build `ConfigFactory` once!
- Config allows customizing type-adapting similar to GSON `TypeAdapter`. The builder will set up default type adapters. A complete list of supported types can be found [here](https://github.com/anhcraft/config/tree/main/core/src/main/java/dev/anhcraft/config/adapter/defaults). It is possible to override registration of default type adapter.
- Normalizer and de-normalizer have settings on their behavior. A complete list of flags is [here](https://github.com/anhcraft/config/blob/main/core/src/main/java/dev/anhcraft/config/SettingFlag.java)
- Config provides implicit name mapping to convert the name of a field to the name of a relevant property (by default, it is off). Configuration might use kebab-case for example, so you can customize the naming policy. Config **always** assume that you follow Java convention: naming **instance** fields in camelCase. A few naming policies are [built-in](https://github.com/anhcraft/config/blob/main/core/src/main/java/dev/anhcraft/config/NamingPolicy.java), but you can totally customize!

### Schema and property
- The schema depicts the structure of a class. The property depicts a specific field.
- Config supports inheritance: The parent of a schema is similar to the superclass of the respective class
- **Declared property list** contains declared fields only (no inherited)
- **Effective property list** contains all fields declared and inherited since the root

### Normalize and de-normalize
```java
    // https://github.com/anhcraft/config/blob/main/example/src/main/java/Main.java
    Warehouse<Item<String>> item = new Warehouse<>();
    item.name = "test";

    Dictionary wrapper = (Dictionary) factory.getNormalizer().normalize(item);
    System.out.println(GSON.toJson(wrapper));
    System.out.println();

    //noinspection unchecked
    Warehouse<Item<String>> warehouse =
        (Warehouse<Item<String>>)
            factory
                .getDenormalizer()
                .denormalize(wrapper, new TypeToken<Warehouse<Item<String>>>() {});
    System.out.println("Name: " + warehouse.name);
```
- Normalizer and de-normalizer derive from the factory
- `Dictionary` implements `java.util.Map`, so you can use 3rd configuration libraries to serialize or deserialize `Dictionary` without custom type adapter
- TypeToken allows capturing full type information including generic. For non-generic class, you can simply pass the name, e.g. `Warehouse.class`

### Annotations
Config has a versatile annotation system to customize the schematic of class and field. This affects how normalization and denormalization work, and also other components such as ConfigDoc (the config documentation generator)

#### Customizing name and alias
- By default, the property name derives from the field name after applying naming policy, it is also called _Initial Primary Name_
- `@Name` can be used to explicitly define the primary name and aliases. This bypasses naming policy.
```java
Position pos; // field name is "pos" and property name is "pos"
@Name("position") Position pos; // field name is "pos" and property name is "position"
@Name("position", "p") Position pos; // field name is "pos" and property name is "position" and "p"
```
- If you want to keep the _Initial Primary Name_ and add more names for a property, `@Alias` can be used.  This also bypasses naming policy.
```java
@Alias("position", "p") Position pos; // field name is "pos" and property name is "pos", "position" and "p"
```
- If you use both `@Name` and `@Alias` at the same time, names from `@Name` come first, following `@Alias`:
```java
@Name("position", "p") 
@Alias("location")
Position pos; // field name is "pos" and property name is "position", "p", "location"
```
- Config has a very flexible mechanism to handle names. Duplication and non-blank names are discarded implicitly. If the name list becomes none, then the _Initial Primary Name_ is used as normal
```java
@Name("p", "p") Position pos; // field name is "pos" and property name is "p"

@Name("pos", "p") Position pos; // field name is "pos" and property name is "pos", "p"

@Name("", "   ") Position pos; // field name is "pos" and property name is "pos"
```

#### Property-field overriding
- You can override previous property-field mapping. This is super helpful when you inherit a non-controllable class and want to:
  + customize the field type from the superclass.
  + steal property access from a private field in the superclass
```java
public class Warehouse {
  public Position pos;
  private int numOfPackages; // oops, this is PRIVATE
  protected String manager;
}

public class CustomWarehouse extends Warehouse {
  public String pos; // this is field-hiding
  public long numOfPackages; // I will declare the field myself :)
  @Alias("manager") protected String supervisor; // property name is supervisor and manager
}
```
- **Does Config support private fields?** Yes! In `Warehouse` schema, there are two properties, both belonging to `Warehouse`. In `CustomWarehouse` schema, the property `numOfPackages` belongs to the corresponding field in `CustomWarehouse`

#### Exclude, Constant, Transient
- When scanning a class's schema, static, transient and native fields are excluded by default. However, you can mark `@Exclude` to exclude the field explicitly without using those modifiers.
- Use `@Constant` to prevent denormalization.
- Use `@Transient` to prevent normalization.

#### Optional
- The default behavior is that: If a field is de-normalized from a `null` value, it will override the default value of the field. If `@Optional` is used, `null` value will be skipped and the default value remains.
