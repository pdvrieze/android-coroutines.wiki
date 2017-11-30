[android-coroutines](../../index.md) / [nl.adaptivity.android.coroutines](../index.md) / [android.accounts.AccountManager](index.md) / [getAuthToken](.)

# getAuthToken

`suspend fun <A : `[`Activity`](https://developer.android.com/reference/android/app/Activity.html)`> `[`AccountManager`](https://developer.android.com/reference/android/accounts/AccountManager.html)`.getAuthToken(activity: A, account: `[`Account`](https://developer.android.com/reference/android/accounts/Account.html)`, authTokenType: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, options: `[`Bundle`](https://developer.android.com/reference/android/os/Bundle.html)`? = null): `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?`

Get an authentication token from the account manager asynchronously. If required it will
take care of launching the permissions dialogs as needed.

**See Also**

[AccountManager.getAuthToken](https://developer.android.com/reference/android/accounts/AccountManager.html#getAuthToken(android.accounts.Account, java.lang.String, android.os.Bundle, android.app.Activity, android.accounts.AccountManagerCallback<android.os.Bundle>, android.os.Handler))

