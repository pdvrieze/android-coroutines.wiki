[android-coroutines](../index.md) / [nl.adaptivity.android.coroutines](index.md) / [ParcelableContinuation](.)

# ParcelableContinuation

`fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, T> ParcelableContinuation(handler: `[`SerializableHandler`](-serializable-handler/index.md)`<A, T>, requestCode: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = -1): `[`ParcelableContinuationCompat`](-parcelable-continuation-compat/index.md)`<A, T>`
`fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, T> ParcelableContinuation(handler: A.(T) -> `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`, requestCode: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = -1): `[`ParcelableContinuationCompat`](-parcelable-continuation-compat/index.md)`<A, T>`