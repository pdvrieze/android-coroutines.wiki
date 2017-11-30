[android-coroutines](../index.md) / [nl.adaptivity.android.kryo](.)

## Package nl.adaptivity.android.kryo

### Types

| Name | Summary |
|---|---|
| [AndroidKotlinResolver](-android-kotlin-resolver/index.md) | `class AndroidKotlinResolver : DefaultClassResolver` |
| [KotlinObjectInstantiatorStrategy](-kotlin-object-instantiator-strategy/index.md) | `class KotlinObjectInstantiatorStrategy : InstantiatorStrategy` |
| [KryoParcelable](-kryo-parcelable/index.md) | `class KryoParcelable<out T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> : `[`Parcelable`](https://developer.android.com/reference/android/os/Parcelable.html)<br>A [Parcelable](https://developer.android.com/reference/android/os/Parcelable.html) that can be stored using [Kryo](#). For now it is hardcoded to use the Kryo object created by [kryoAndroid](kryo-android.md). |
| [ParcelInput](-parcel-input/index.md) | `class ParcelInput : Input`<br>Input class that uses a parcel to serialize. Perhaps not sustainable and ByteArrayStreams are better. |
| [ParcelOutput](-parcel-output/index.md) | `class ParcelOutput : Output`<br>Output class that uses a parcel to serialize. Perhaps not sustainable and ByteArrayStreams are better. |

### Extensions for External Classes

| Name | Summary |
|---|---|
| [android.os.Parcel](android.os.-parcel/index.md) |  |
| [com.esotericsoftware.kryo.Kryo](com.esotericsoftware.kryo.-kryo/index.md) |  |

### Properties

| Name | Summary |
|---|---|
| [kryoAndroid](kryo-android.md) | `val kryoAndroid: Kryo`<br>Get a Kryo serializer for a context-less application. For serialization this should not make a difference, but for deserialization any contexts present in the state will lead to failure. |

### Functions

| Name | Summary |
|---|---|
| [kryoAndroid](kryo-android.md) | `fun kryoAndroid(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): Kryo`<br>Get a Kryo serializer that handles Android contexts special. It allows dynamic replacement of markers indicating a context with the passed in context (or application context if that applies). |
