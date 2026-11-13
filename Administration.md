![The Administration overview](https://raw.githubusercontent.com/FilipNone/StarBooru/main/docs/showcase/admin-dark.webp)

The first account on a server is its admin. Admins find all of this under *Settings › Administration*.

## Overview

Totals for posts, tags, accounts and storage, the database size, uploads per day for the last 30 days, and the server's own status.

## Accounts

Change roles, disable an account, reset a password, set a storage limit, or delete an account. Uploads past a limit are refused. Everyone can see their own usage in *Settings*.

To let people register by themselves, turn on open registration under *Server*.

## Server settings

The name, open registration and recycle-bin days live under *Server*. They apply at once and override the environment variables. The [AI tools](AI-features) are there too.

## Signing in through another service

StarBooru can sign people in with an OpenID Connect provider such as Authentik, Keycloak, Authelia or Google. Passwords keep working next to it.

1. At the provider, create a confidential client using the authorization code flow, with scopes `openid profile email`. Set the redirect URI to `https://your-domain/api/v1/auth/oidc/callback`.
2. On the server, set `STARBOORU_PUBLIC_URL`, `STARBOORU_OIDC_ISSUER`, `STARBOORU_OIDC_CLIENT_ID`, `STARBOORU_OIDC_CLIENT_SECRET` and `STARBOORU_OIDC_NAME`.
3. Redeploy. The sign-in screen then shows *Sign in with …*.

A first-time sign-in makes a new account when registration is open. With registration closed, people sign in once with a password, then link the provider under *Settings › Ways to sign in*.

## API keys

*Settings › API keys* makes keys for scripts and other tools. They can be full or read-only, and never expire or last 30, 90 or 365 days. The token is shown once, and keys can't manage sign-ins, the password or other keys.

See the [HTTP API](https://github.com/FilipNone/StarBooru/blob/main/docs/api.md).

## Your own account

*Settings* also holds your theme, accent colour (a preset, or any colour from the picker's wheel or a hex value) and language, your password, and a list of signed-in devices. *Effects*, under *Appearance*, sets how much the app draws on this device: *Reduced* shows plain surfaces in place of the frosted glass and leaves out the entrance of new thumbnails and the glow behind a picture. *Automatic*, the default, switches to that by itself once scrolling has stuttered a few times, and *Full* keeps everything. Changing your password signs out your other devices. While you type a new password, the box turns from red to green to show how hard it is to guess.

Sign-ins are limited: after 10 failures in 15 minutes an account has to wait, even with the right password.
