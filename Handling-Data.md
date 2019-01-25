⚠️ The contents of this page is for advice only. It is not a legal document. ⚠️

- It is advised to process and store data **only** on that user's device. Do not process requests through a middle-man.
- In consideration of [FERPA](https://www2.ed.gov/policy/gen/guid/fpco/ferpa/index.html), protect the user's data as much as possible.
   - In a practical sense, don't request the user to verify their credentials for every operation. Please consider the user experience.
   - It is appropriate to ask for credentials when the app launches or after a timeout.
   - To make the process easier, it is appropriate to use another authentication method ("alt-auth") to autofill the user's credentials (e.g. Touch ID). The keychain where the credentials are stored should be encrypted in some sense.
      - It is important if some property of the alt-auth is changed (e.g. a new fingerprint is added), you should request the user to manually input their password, before allowing the user to continue using their alt-auth.

Related documentation regarding using an alt-auth:
- iOS: https://developer.apple.com/documentation/localauthentication
- Android: https://developer.android.com/reference/android/hardware/biometrics/BiometricPrompt
- Web: https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API