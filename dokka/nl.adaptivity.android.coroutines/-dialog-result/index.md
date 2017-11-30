[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [DialogResult](.)

# DialogResult

`sealed class DialogResult<T>`

Class representing the result of a dialog

### Types

| Name | Summary |
|---|---|
| [Success](-success/index.md) | `data class Success<T> : DialogResult<T>` |

### Functions

| Name | Summary |
|---|---|
| [Cancelled](-cancelled.md) | `fun <T> Cancelled(): DialogResult<T>` |
| [flatMap](flat-map.md) | `abstract fun flatMap(): T?` |

### Inheritors

| Name | Summary |
|---|---|
| [Success](-success/index.md) | `data class Success<T> : DialogResult<T>` |
