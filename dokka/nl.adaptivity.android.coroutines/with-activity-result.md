[android-coroutines](../index.md) / [nl.adaptivity.android.coroutines](index.md) / [withActivityResult](.)

# withActivityResult

`fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`> A.withActivityResult(intent: `[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`, body: A.(`[`ActivityResult`](-activity-result.md)`) -> `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Extension method for activity that invokes [Activity.startActivityForResult](https://developer.android.com/reference/android/app/Activity.html#startActivityForResult(android.content.Intent, int)) and invokes the
callback in [body](with-activity-result.md#nl.adaptivity.android.coroutines$withActivityResult(nl.adaptivity.android.coroutines.withActivityResult.A, android.content.Intent, kotlin.Function2((nl.adaptivity.android.coroutines.withActivityResult.A, nl.adaptivity.android.coroutines.Maybe((android.content.Intent)), kotlin.Unit)))/body) when complete. For use in Kotlin consider [activityResult](android.app.-activity/activity-result.md) as a suspending
function instead.

### Parameters

`intent` - The intent to invoke.

`body` - The callback invoked on completion.

**Receiver**
The activity that is extended.

`fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`> A.withActivityResult(intent: `[`Intent`](https://developer.android.com/reference/android/content/Intent.html)`, options: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`?, body: `[`SerializableHandler`](-serializable-handler/index.md)`<A, `[`ActivityResult`](-activity-result.md)`>): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Extension method for activity that invokes [Activity.startActivityForResult](https://developer.android.com/reference/android/app/Activity.html#startActivityForResult(android.content.Intent, int)) and invokes the
callback in [body](with-activity-result.md#nl.adaptivity.android.coroutines$withActivityResult(nl.adaptivity.android.coroutines.withActivityResult.A, android.content.Intent, android.os.Bundle, nl.adaptivity.android.coroutines.SerializableHandler((nl.adaptivity.android.coroutines.withActivityResult.A, nl.adaptivity.android.coroutines.Maybe((android.content.Intent)))))/body) when complete. For use in Kotlin consider [activityResult](android.app.-activity/activity-result.md) as a suspending
function instead.

### Parameters

`intent` - The intent to invoke.

`options` - The options to pass on the activity start.

`body` - The callback invoked on completion.

**Receiver**
The activity that is extended.

