[android-coroutines](../../index.md) / [nl.adaptivity.android.kryo](../index.md) / [ParcelOutput](.)

# ParcelOutput

`class ParcelOutput : Output`

Output class that uses a parcel to serialize. Perhaps not sustainable and ByteArrayStreams are better.

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `ParcelOutput(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, bufferSize: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = DEFAULT_BUFFER)`<br>`ParcelOutput(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, bufferSize: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, maxBufferSize: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`)`<br>`ParcelOutput(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, buffer: `[`ByteArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)`?)`<br>`ParcelOutput(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, buffer: `[`ByteArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)`?, maxBufferSize: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`)` |

### Functions

| Name | Summary |
|---|---|
| [close](close.md) | `fun close(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [flush](flush.md) | `fun flush(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [setOutputStream](set-output-stream.md) | `fun setOutputStream(outputStream: `[`OutputStream`](https://developer.android.com/reference/java/io/OutputStream.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Companion Object Properties

| Name | Summary |
|---|---|
| [DEFAULT_BUFFER](-d-e-f-a-u-l-t_-b-u-f-f-e-r.md) | `const val DEFAULT_BUFFER: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
