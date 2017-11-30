[android-coroutines](../../../index.md) / [nl.adaptivity.android.coroutines](../../index.md) / [Maybe](../index.md) / [Cancelled](.)

# Cancelled

`object Cancelled : `[`Maybe`](../index.md)`<`[`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing/index.html)`>`

### Inherited Properties

| Name | Summary |
|---|---|
| [isOk](../is-ok.md) | `val isOk: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>Helper to determine whether the maybe has a value. |

### Functions

| Name | Summary |
|---|---|
| [flatMap](flat-map.md) | `fun <R> flatMap(function: (`[`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing/index.html)`) -> R): `[`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing/index.html)`?` |
| [select](select.md) | `fun <T> select(ok: T, cancelled: T, error: T): T` |

### Inherited Functions

| Name | Summary |
|---|---|
| [flatMap](../flat-map.md) | `fun flatMap(): T?`<br>Flatmap the identity function. Basically this gives the value for Ok, null when cancelled or throws the exception for an error state. |
| [onCancelled](../on-cancelled.md) | `fun <R> onCancelled(function: Cancelled.() -> R): R?`<br>`fun onCancelled(function: `[`CancellationCallback`](../-cancellation-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`?` |
| [onError](../on-error.md) | `fun onError(function: `[`ErrorCallback`](../-error-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`?`<br>`fun <R> onError(function: `[`Error`](../-error/index.md)`.(`[`Exception`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/index.html)`) -> R): R?` |
