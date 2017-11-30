[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [SuspendableDialog](.)

# SuspendableDialog

`open class SuspendableDialog<T> : `[`DialogFragment`](https://developer.android.com/reference/android/app/DialogFragment.html)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `SuspendableDialog()` |

### Functions

| Name | Summary |
|---|---|
| [dispatchResult](dispatch-result.md) | `fun dispatchResult(resultValue: T): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onCancel](on-cancel.md) | `open fun onCancel(dialog: `[`DialogInterface`](https://developer.android.com/reference/android/content/DialogInterface.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onDismiss](on-dismiss.md) | `open fun onDismiss(dialog: `[`DialogInterface`](https://developer.android.com/reference/android/content/DialogInterface.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [show](show.md) | `suspend fun show(activity: `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, tag: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): `[`DialogResult`](../-dialog-result/index.md)`<T>` |
