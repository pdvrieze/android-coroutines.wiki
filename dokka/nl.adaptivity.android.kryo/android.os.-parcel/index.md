[android-coroutines](../../index.md) / [nl.adaptivity.android.kryo](../index.md) / [android.os.Parcel](.)

### Extensions for android.os.Parcel

| Name | Summary |
|---|---|
| [readKryoObject](read-kryo-object.md) | `fun <T> `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`.readKryoObject(kryo: Kryo): T`<br>`fun <T> `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`.readKryoObject(context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): T`<br>`fun <T> `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`.readKryoObject(type: `[`Class`](https://developer.android.com/reference/java/lang/Class.html)`<T>, context: `[`Context`](https://developer.android.com/reference/android/content/Context.html)`): T`<br>`fun <T> `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`.readKryoObject(type: `[`Class`](https://developer.android.com/reference/java/lang/Class.html)`<T>, kryo: Kryo): T` |
| [writeKryoObject](write-kryo-object.md) | `fun `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`.writeKryoObject(obj: `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`?, kryo: Kryo = kryoAndroid): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
