# Migrating from 0.3.x to 0.4.0

## `WebAuthnSigner`

* the `WebAuthnSigner` is renamed and moved from `@dfns/sdk-webauthn` to `@dfns/sdk-browser`
* `rpid` is removed from the signer configuration and returned in the action challenge
* type definition for `sign` is changed to signing the whole action challenge response

from `0.3.x`

```
import { WebAuthn } from '@dfns/sdk-webauthn'

...

const webauthn = new WebAuthn({ rpId: process.env.DFNS_APP_RPID! })
const assertion = await webauthn.sign(challenge.challenge, challenge.allowCredentials)

...

```

to `0.4.0`

```
import { WebAuthnSigner } from '@dfns/sdk-browser'

...

const webauthn = new WebAuthnSigner()
const assertion = await webauthn.sign(challenge)

...
```

see the [complete example](https://github.com/dfns/dfns-sdk-ts/blob/0.4.0/examples/sdk/auth-delegated/web/src/pages/Wallets.tsx#L61-L65) in the tutorial application.

## `PasskeysSigner`

* `rpid` is removed from the signer configuration and returned in the action challenge
* type definition for `sign` is changed to signing the whole action challenge response

from `0.3.x`

```
import { PasskeysSigner } from '@dfns/sdk-react-native'

...

const passkeys = new PasskeysSigner({ rpId: Config.DFNS_APP_RPID! })
const assertion = await passkeys.sign(challenge.challenge, challenge.allowCredentials)

...

```

to `0.4.0`

```
import { PasskeysSigner } from '@dfns/sdk-react-native'

...

const passkeys = new PasskeysSigner()
const assertion = await passkeys.sign(challenge)

...
```

see the [complete example](https://github.com/dfns/dfns-sdk-ts/blob/0.4.0/examples/sdk/auth-delegated/mobile/screens/Wallets.tsx#L63-L69) in the tutorial application.

## `AsymmetricKeySigner` and `AwsKmsKeySigner`

* `origin` and `crossOrigin` are deprecated and removed from the signer configuration
* type definition for `sign` is changed to signing the whole action challenge response. Because the user action signing flow is handled internally by the SDK for server side signing, no change to developer code.

from `0.3.x`

```
import { AsymmetricKeySigner } from '@dfns/sdk-keysigner'

...

const signer = new AsymmetricKeySigner({
    credId: process.env.DFNS_CRED_ID!,
    privateKey: process.env.DFNS_PRIVATE_KEY!,
    appOrigin: process.env.DFNS_APP_ORIGIN!,
})

...

```

to `0.4.0`

```
import { AsymmetricKeySigner } from '@dfns/sdk-keysigner'

...

const signer = new AsymmetricKeySigner({
    credId: process.env.DFNS_CRED_ID!,
    privateKey: process.env.DFNS_PRIVATE_KEY!,
})

...
```