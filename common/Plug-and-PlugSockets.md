`Plugs` are a way to autowire classes that don't directly fit the existing structures. If you need to autowire something that's not part of the `CommandProcessor` but related to it, you use a `Plug` and `PlugSocket`.

> An example implementation is the [EventListener](../kord/EventListeners.md)


## Creating a Plug

Simply provide an implementation of the `Plug`:

```kotlin
class PrintingPlug : Plug {

    fun print(message: String) {
        println(message)
    }

}
```

## Creating a PlugSocket

`PlugSockets` are classes that will directly interact with `Plugs`.

```kotlin
class PrintingPlugSocket : PlugSocket {

    override suspend fun handle(container: plugContainer) {
        container.getPlugs<PrintingPlug>().forEach { it.print("hello world") }
        plugs.foreEach { it.print("hello world!") }
    }

}
```

## Registering your Plug and PlugSocket

you can manually add plugs and sockets to your `ProcessorBuilder`:

```kotlin
fun ProcessorBuilder.addDepedencies(plugs: List<PrintingPlug>, socket: PrintingPlugSocket) {
    plugs.forEach { +it }
    +socket
}
```

Alternatively you can use [Autowiring](AutoWiring.md) to do it automatically.
