[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [DownloadFragment](index.md) / [download](.)

# download

`suspend fun download(activity: `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, downloadUri: `[`Uri`](https://developer.android.com/reference/android/net/Uri.html)`): `[`URI`](https://developer.android.com/reference/java/net/URI.html)

Download the resource at [downloadUri](download.md#nl.adaptivity.android.coroutines.DownloadFragment.Companion$download(android.app.Activity, android.net.Uri)/downloadUri) and return a URI of the local location

`@JvmStatic fun download(activity: `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, downloadUri: `[`Uri`](https://developer.android.com/reference/android/net/Uri.html)`, callback: (`[`Maybe`](../-maybe/index.md)`<`[`URI`](https://developer.android.com/reference/java/net/URI.html)`>) -> `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

Async version of download that has a callback instead of being a suspend function.

