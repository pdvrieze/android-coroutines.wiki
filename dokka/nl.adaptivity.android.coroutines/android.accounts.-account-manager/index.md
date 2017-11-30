[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [android.accounts.AccountManager](.)

### Extensions for android.accounts.AccountManager

| Name | Summary |
|---|---|
| [getAuthToken](get-auth-token.md) | `suspend fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`> `[`AccountManager`](https://developer.android.com/reference/android/accounts/AccountManager.html)`.getAuthToken(activity: A, account: `[`Account`](https://developer.android.com/reference/android/accounts/Account.html)`, authTokenType: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, options: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`? = null): `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?`<br>Get an authentication token from the account manager asynchronously. If required it will take care of launching the permissions dialogs as needed. |
| [hasFeatures](has-features.md) | `suspend fun `[`AccountManager`](https://developer.android.com/reference/android/accounts/AccountManager.html)`.hasFeatures(account: `[`Account`](https://developer.android.com/reference/android/accounts/Account.html)`, features: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?>): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
