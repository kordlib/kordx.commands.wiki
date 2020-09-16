## Setting a prefix for a specific context

kordx.command's prefixes are configured with `PrefixConfigurations`, these allow you to set a `PrefixSupplier` (`suspend (event) -> String`) per context.

```kotlin
val prefixes = prefix {
    add(MyContext) { "!" }
}
```

## Setting a prefix for every context

Setting a `PrefixSupplier` for the `CommonContext` will act as a fallback for contexts that don't have their own `PrefixSupplier`.


```kotlin
val prefixes = prefix {
    add(CommonContext) { "++" } //Since `MyContext` does not have its own supplier, it will default to this supplier

    add(AnotherContext) { "!" } // `AnotherContext` has its own supplier, so it will choose this one rather than the common one.
}
```

## Registering your prefix configuration

 You can add a `PrefixConfiguration` to the `ProcessorBuilder` manually: 

 ```kotlin
fun ProcessorBuilder.addConfiguration(config: PrefixConfiguration) {
    prefix {
        config.apply()
    }
}
 ```

Alternatively you can use [Autowiring](AutoWiring.md) to do it automatically.