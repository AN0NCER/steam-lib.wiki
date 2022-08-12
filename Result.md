# LoginResult

LoginResult is an enum class containing:

* `LoginOkay` - user is authorized
* `GeneralFailure` - error login
* `BadRSA`
* `BadCredentials`
* `NeedCaptcha` - need confirmation code from the picture
* `Need2FA` - need confirmation from Steam Guard
* `NeedEmail` - need confirmation from mail
* `TooManyFailedLogins` - many failed logins

# LinkResult

LinkResult is an enum class containing:

* `MustProvidePhoneNumber` - no phone number on the account
* `MustRemovePhoneNumber` - a phone number is already on the account
* `MustConfirmEmail` - user need to click link from confirmation email
* `AwaitingFinalization` - must provide an SMS code
* `GeneralFailure` - general failure
* `AuthenticatorPresent`


# FinalizeResult

FinalizeResult is an enum class containing:

* `BadSMSCode` - incorrect sms codet
* `UnableToGenerateCorrectCodes ` - unable to generate correct codes
* `Success ` - account added successfully
* `GeneralFailure ` - general failure