[android-coroutines](../../../index.md) / [nl.adaptivity.android.coroutines](../../index.md) / [Maybe](../index.md) / [Ok](.)

# Ok

`data class Ok<T> : `[`Maybe`](../index.md)`<T>`

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `Ok(data: T)` |

### Properties

| Name | Summary |
|---|---|
| [data](data.md) | `val data: T` |

### Inherited Properties

| Name | Summary |
|---|---|
| [isOk](../is-ok.md) | `val isOk: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>Helper to determine whether the maybe has a value. |

### Functions

| Name | Summary |
|---|---|
| [flatMap](flat-map.md) | `fun <R> flatMap(function: (T) -> R): R` |
| [select](select.md) | `fun <U> select(ok: U, cancelled: U, error: U): U` |

### Inherited Functions

| Name | Summary |
|---|---|
| [flatMap](../flat-map.md) | `fun flatMap(): T?`<br>Flatmap the identity function. Basically this gives the value for Ok, null when cancelled or throws the exception for an error state. |
| [onCancelled](../on-cancelled.md) | `fun <R> onCancelled(function: `[`Cancelled`](../-cancelled/index.md)`.() -> R): R?`<br>`fun onCancelled(function: `[`CancellationCallback`](../-cancellation-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`?` |
| [onError](../on-error.md) | `fun <R> onError(function: `[`Error`](../-error/index.md)`.(`[`Exception`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/index.html)`) -> R): R?`<br>`fun onError(function: `[`ErrorCallback`](../-error-callback/index.md)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`?` |
