[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [Maybe](index.md) / [flatMap](.)

# flatMap

`abstract fun <R> flatMap(function: (T) -> R): R?``fun flatMap(): T?`

Flatmap the identity function. Basically this gives the value for Ok, null when cancelled or
throws the exception for an error state.

