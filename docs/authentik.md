# Web IP Phone behind authentik

You can put Web IP Phone behind [authentik](https://goauthentik.io) forward auth on your reverse proxy (tested with
Nginx Proxy Manager 2.16 and authentik 2026.8): browsers then see authentik's login before Web IP Phone's own login.
The Android app (from 1.2.0) supports this: it detects authentik, signs in once in the system browser and
keeps working in the background.

## How the Android app does it

- Every request to the server goes through an OkHttp interceptor (`android/app/src/main/java/.../net/Authentik.kt`; the same file is used in
  wa_logger, insta_logger, web-ip-phone and RWR).
- When the proxy answers with authentik's sign-in redirect (`/outpost.goauthentik.io/start` or an
  `/application/o/authorize/` redirect back to the outpost), the app shows **Sign in with authentik** instead of
  following it into an HTML page.
- Sign-in: OAuth 2 authorization code with PKCE (S256) and `state`, in a Custom Tab (or the default browser),
  against a **public** authentik client. authentik sends the browser back to `<applicationId>:/authentik`, the
  app exchanges the code for an access token (short-lived) and a refresh token (`offline_access`).
- Both tokens are stored encrypted with a non-exportable AES-256-GCM key in the Android Keystore; app data is
  excluded from backups.
- Each request to that server (and only that server: the token is never sent to another origin) carries
  `Authorization: Bearer <access token>`. The proxy's outpost checks it with authentik's token introspection.
  The app's own bearer token moves to `X-App-Authorization`; the proxy puts it back into `Authorization` (step 4), so the server needs no change.
- The access token is refreshed a minute before it expires, and once more if the proxy still asks for a sign-in
  (revoked early). If authentik refuses the refresh token (expired or revoked), the app forgets the sign-in and
  shows the sign-in screen again (the phone cannot ring until then).
- A refresh is sent once and never re-sent automatically (from 1.2.1): when authentik rotates the refresh token, a
  re-sent request carries the old, now revoked token and authentik refuses it ("Revoked refresh token was used").
  Set the provider's *Refresh Token threshold* (setup step 1) so authentik does not rotate on every refresh;
  otherwise any refresh whose answer is lost (network switch, the phone dozing) ends the sign-in.
- The outpost's own session cookie is kept out of the app's cookie jar, so every request is checked with the
  token and revoking the app's tokens in authentik takes effect within minutes.
- Changing or forgetting the server (or signing out) revokes the refresh token at authentik.

## Setup

1. **authentik: a public OAuth2 client for the app.** Applications → Providers → Create → OAuth2/OpenID:
   client type *Public*, client ID `webiphone-android` (the app's default; editable under *authentik client ID…*),
   grant types *authorization code* + *refresh token*, redirect URI (regex)
   `^io\.github\.revocx35\.webipphone(\.debug)?:/authentik$`, scopes `openid`, `profile`, `offline_access`, a signing key (RS256),
   e.g. access token 10 minutes and refresh token 30 days. Set **Refresh Token threshold** clearly below the refresh
   token validity, e.g. `days=7`: authentik then issues a new refresh token only when the old one has less than a week
   left. With `seconds=0` or a threshold equal to the validity (`days=30`) it rotates the refresh token on **every**
   refresh (every ~10 minutes while the app is used), and the first refresh answer lost on a flaky mobile link
   leaves the app with a revoked token: you are asked to sign in again every few days. Create an application for
   it and bind the users/groups that may use the app.
2. **authentik: a proxy provider for the site.** Proxy provider in *Forward auth (single application)* mode with
   the external host `https://phone.example.com`, *Intercept header auth* on, add it to the embedded outpost, and
   bind the same users/groups to its application.
3. **Let the app's tokens through:** edit the OAuth2 provider from step 1 and add the proxy provider from step 2
   to its *Federated OIDC Providers* (`jwt_federation_providers`). authentik's token introspection only accepts a
   token of provider A for proxy provider B when **A lists B** (not the other way round).
4. **Nginx Proxy Manager:** in the proxy host's *Advanced* tab put a `location /` with `auth_request
   /outpost.goauthentik.io/auth/nginx`, the `/outpost.goauthentik.io` location proxied to authentik and the
   `@goauthentik_proxy_signin` redirect (authentik's NPM example). Because NPM drops its own `location /` when the
   advanced config has one, repeat what NPM puts there (`include conf.d/include/proxy.conf;` and the websocket
   headers).
   This app also sends its own token in `Authorization`, so it moves that token to `X-App-Authorization` when
   authentik is in use; put it back for the server in the same `location /`:
   ```nginx
   set $app_auth $http_authorization;
   if ($http_x_app_authorization) { set $app_auth $http_x_app_authorization; }
   proxy_set_header Authorization $app_auth;
   proxy_set_header X-App-Authorization "";
   ```
5. In the app: enter the server address as usual and tap **Sign in with authentik**.

Web IP Phone's own login, sessions and 2FA stay as they are; authentik is an extra layer in front.
