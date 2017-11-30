[android-coroutines](../index.md) / [nl.adaptivity.android.coroutines](.)

## Package nl.adaptivity.android.coroutines

### Types

| Name | Summary |
|---|---|
| [DialogResult](-dialog-result/index.md) | `sealed class DialogResult<T>`<br>Class representing the result of a dialog |
| [DownloadFragment](-download-fragment/index.md) | `class DownloadFragment : `[`Fragment`](https://developer.android.com/reference/android/app/Fragment.html)<br>Fragment that encapsulates the state of downloading a file. |
| [Maybe](-maybe/index.md) | `sealed class Maybe<out T>` |
| [ParcelableContinuation](-parcelable-continuation/index.md) | `open class ParcelableContinuation<T> : `[`Parcelable`](https://developer.android.com/reference/android/os/Parcelable.html) |
| [ParcelableContinuationCompat](-parcelable-continuation-compat/index.md) | `class ParcelableContinuationCompat<A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, T> : `[`ParcelableContinuation`](-parcelable-continuation/index.md)`<T>` |
| [RetainedContinuationFragment](-retained-continuation-fragment/index.md) | `class RetainedContinuationFragment : `[`Fragment`](https://developer.android.com/reference/android/app/Fragment.html) |
| [SerializableHandler](-serializable-handler/index.md) | `interface SerializableHandler<A, T>` |
| [SuspendableDialog](-suspendable-dialog/index.md) | `open class SuspendableDialog<T> : `[`DialogFragment`](https://developer.android.com/reference/android/app/DialogFragment.html) |

### Type Aliases

| Name | Summary |
|---|---|
| [ActivityResult](-activity-result.md) | `typealias ActivityResult = `[`Maybe`](-maybe/index.md)`<`[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`?>` |

### Extensions for External Classes

| Name | Summary |
|---|---|
| [android.accounts.AccountManager](android.accounts.-account-manager/index.md) |  |
| [android.app.Activity](android.app.-activity/index.md) |  |

### Properties

| Name | Summary |
|---|---|
| [COROUTINEFRAGMENT_RESULTCODE_START](-c-o-r-o-u-t-i-n-e-f-r-a-g-m-e-n-t_-r-e-s-u-l-t-c-o-d-e_-s-t-a-r-t.md) | `const val COROUTINEFRAGMENT_RESULTCODE_START: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [KEY_ACTIVITY_CONTINUATION](-k-e-y_-a-c-t-i-v-i-t-y_-c-o-n-t-i-n-u-a-t-i-o-n.md) | `const val KEY_ACTIVITY_CONTINUATION: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |

### Functions

| Name | Summary |
|---|---|
| [ParcelableContinuation](-parcelable-continuation.md) | `fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, T> ParcelableContinuation(handler: `[`SerializableHandler`](-serializable-handler/index.md)`<A, T>, requestCode: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = -1): `[`ParcelableContinuationCompat`](-parcelable-continuation-compat/index.md)`<A, T>`<br>`fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, T> ParcelableContinuation(handler: A.(T) -> `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`, requestCode: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = -1): `[`ParcelableContinuationCompat`](-parcelable-continuation-compat/index.md)`<A, T>` |
| [withActivityResult](with-activity-result.md) | `fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`> A.withActivityResult(intent: `[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`, body: A.(`[`ActivityResult`](-activity-result.md)`) -> `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>`fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`> A.withActivityResult(intent: `[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`, options: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`?, body: `[`SerializableHandler`](-serializable-handler/index.md)`<A, `[`ActivityResult`](-activity-result.md)`>): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Extension method for activity that invokes [Activity.startActivityForResult](https://developer.android.com/reference/android/app/Activity.html#startActivityForResult(android.content.Intent, int)) and invokes the callback in [body](with-activity-result.md#nl.adaptivity.android.coroutines$withActivityResult(nl.adaptivity.android.coroutines.withActivityResult.A, android.content.Intent, kotlin.Function2((nl.adaptivity.android.coroutines.withActivityResult.A, nl.adaptivity.android.coroutines.Maybe((android.content.Intent)), kotlin.Unit)))/body) when complete. For use in Kotlin consider [activityResult](android.app.-activity/activity-result.md) as a suspending function instead. |
