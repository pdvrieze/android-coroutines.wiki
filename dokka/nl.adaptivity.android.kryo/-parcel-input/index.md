[android-coroutines](../../index.md) / [nl.adaptivity.android.kryo](../index.md) / [ParcelInput](.)

# ParcelInput

`class ParcelInput : Input`

Input class that uses a parcel to serialize. Perhaps not sustainable and ByteArrayStreams are better.

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `ParcelInput(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, bufferSize: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = DEFAULT_BUFFER)`<br>`ParcelInput(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, buffer: `[`ByteArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)`?)`<br>`ParcelInput(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, buffer: `[`ByteArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)`?, offset: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, count: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`)` |

### Functions

| Name | Summary |
|---|---|
| [available](available.md) | `fun available(): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [close](close.md) | `fun close(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [fill](fill.md) | `fun fill(buffer: `[`ByteArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)`, offset: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, count: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [setInputStream](set-input-stream.md) | `fun setInputStream(inputStream: `[`InputStream`](https://developer.android.com/reference/java/io/InputStream.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Companion Object Properties

| Name | Summary |
|---|---|
| [DEFAULT_BUFFER](-d-e-f-a-u-l-t_-b-u-f-f-e-r.md) | `const val DEFAULT_BUFFER: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
