[android-coroutines](../../index.md) / [nl.adaptivity.android.kryo](../index.md) / [KryoParcelable](.)

# KryoParcelable

`class KryoParcelable<out T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> : `[`Parcelable`](https://developer.android.com/reference/android/os/Parcelable.html)

A [Parcelable](https://developer.android.com/reference/android/os/Parcelable.html) that can be stored using [Kryo](#). For now it is hardcoded to use the Kryo
object created by [kryoAndroid](../kryo-android.md).

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `KryoParcelable(data: T)`<br>A [Parcelable](https://developer.android.com/reference/android/os/Parcelable.html) that can be stored using [Kryo](#). For now it is hardcoded to use the Kryo object created by [kryoAndroid](../kryo-android.md). |

### Properties

| Name | Summary |
|---|---|
| [data](data.md) | `val data: T` |

### Functions

| Name | Summary |
|---|---|
| [describeContents](describe-contents.md) | `fun describeContents(): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [writeToParcel](write-to-parcel.md) | `fun writeToParcel(dest: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`, flags: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Companion Object Functions

| Name | Summary |
|---|---|
| [createFromParcel](create-from-parcel.md) | `fun createFromParcel(parcel: `[`Parcel`](https://developer.android.com/reference/android/os/Parcel.html)`): KryoParcelable<`[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`>` |
| [newArray](new-array.md) | `fun newArray(size: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<KryoParcelable<`[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`>?>` |
