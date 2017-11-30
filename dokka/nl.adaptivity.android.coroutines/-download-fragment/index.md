[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [DownloadFragment](.)

# DownloadFragment

`class DownloadFragment : `[`Fragment`](https://developer.android.com/reference/android/app/Fragment.html)

Fragment that encapsulates the state of downloading a file.

TODO Actually handle the case where download completed when the activity is in the background.

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `DownloadFragment()`<br>Fragment that encapsulates the state of downloading a file. |

### Properties

| Name | Summary |
|---|---|
| [downloadReference](download-reference.md) | `var downloadReference: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html) |

### Functions

| Name | Summary |
|---|---|
| [onCreate](on-create.md) | `fun onCreate(savedInstanceState: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onSaveInstanceState](on-save-instance-state.md) | `fun onSaveInstanceState(outState: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |

### Companion Object Functions

| Name | Summary |
|---|---|
| [download](download.md) | `suspend fun download(activity: `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, downloadUri: `[`Uri`](https://developer.android.com/reference/android/net/Uri.html)`): `[`URI`](https://developer.android.com/reference/java/net/URI.html)<br>Download the resource at [downloadUri](download.md#nl.adaptivity.android.coroutines.DownloadFragment.Companion$download(android.app.Activity, android.net.Uri)/downloadUri) and return a URI of the local location`fun download(activity: `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`, downloadUri: `[`Uri`](https://developer.android.com/reference/android/net/Uri.html)`, callback: (`[`Maybe`](../-maybe/index.md)`<`[`URI`](https://developer.android.com/reference/java/net/URI.html)`>) -> `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Async version of [download](download.md) that has a callback instead of being a suspend function. |
| [newInstance](new-instance.md) | `fun newInstance(continuation: `[`Continuation`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.coroutines.experimental/-continuation/index.html)`<`[`URI`](https://developer.android.com/reference/java/net/URI.html)`>): DownloadFragment` |
