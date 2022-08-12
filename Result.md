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

# FinalizeResult

FinalizeResult is an enum class containing:

* `BadSMSCode` - incorrect sms codet
* `UnableToGenerateCorrectCodes ` - unable to generate correct codes
* `Success ` - account added successfully
* `GeneralFailure ` - general failure