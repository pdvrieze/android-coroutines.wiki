[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [Maybe](.)

# Maybe

`sealed class Maybe<out T>`

### Types

| Name | Summary |
|---|---|
| [CancellationCallback](-cancellation-callback/index.md) | `interface CancellationCallback` |
| [Cancelled](-cancelled/index.md) | `object Cancelled : Maybe<`[`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing/index.html)`>` |
| [Error](-error/index.md) | `data class Error : Maybe<`[`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing/index.html)`>` |
| [ErrorCallback](-error-callback/index.md) | `interface ErrorCallback` |
| [Ok](-ok/index.md) | `data class Ok<T> : Maybe<T>` |
| [SuccessCallback](-success-callback/index.md) | `interface SuccessCallback<in T>` |

### Properties

| Name | Summary |
|---|---|
| [isOk](is-ok.md) | `val isOk: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>Helper to determine whether the maybe has a value. |

### Functions

| Name | Summary |
|---|---|
| [flatMap](flat-map.md) | `abstract fun <R> flatMap(function: (T) -> R): R?``fun flatMap(): T?`<br>Flatmap the identity function. Basically this gives the value for Ok, null when cancelled or throws the exception for an error state. |
| [map](map.md) | `fun <R> map(function: (T) -> R): Maybe<R>`<br>Create a new maybe with the function applied to the data (on Ok values only). |
| [onCancelled](on-cancelled.md) | `fun onCancelled(function: `[`CancellationCallback`](-cancellation-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`?`<br>`fun <R> onCancelled(function: `[`Cancelled`](-cancelled/index.md)`.() -> R): R?` |
| [onError](on-error.md) | `fun onError(function: `[`ErrorCallback`](-error-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`?`<br>`fun <R> onError(function: `[`Error`](-error/index.md)`.(`[`Exception`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/index.html)`) -> R): R?` |
| [onOk](on-ok.md) | `fun onOk(function: `[`SuccessCallback`](-success-callback/index.md)`<T>): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`?`<br>`fun <R> onOk(function: `[`Ok`](-ok/index.md)`<*>.(T) -> R): R?` |
| [select](select.md) | `abstract fun <T> select(ok: T, cancelled: T, error: T): T` |

### Companion Object Functions

| Name | Summary |
|---|---|
| [cancelled](cancelled.md) | `fun <T> cancelled(): Maybe<T>` |
| [error](error.md) | `fun <T> error(e: `[`Exception`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/index.html)`): Maybe<T>` |

### Inheritors

| Name | Summary |
|---|---|
| [Cancelled](-cancelled/index.md) | `object Cancelled : Maybe<`[`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing/index.html)`>` |
| [Error](-error/index.md) | `data class Error : Maybe<`[`Nothing`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-nothing/index.html)`>` |
| [Ok](-ok/index.md) | `data class Ok<T> : Maybe<T>` |
