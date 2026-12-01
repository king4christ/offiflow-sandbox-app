# OffiFlow Sandbox

The test app for the [OffiFlow Security Challenge](https://offiflow.com/security-challenge).

**Test money only, never real money.** OffiFlow Sandbox runs on OffiFlow's sandbox, with test money and two test banks. Nothing in it is real money, and nothing you do in it moves real money. It isn't the OffiFlow app: OffiFlow publishes its real Android app only at [offiflow.com/download](https://offiflow.com/download).

## The rules

Read them before you start: **https://offiflow.com/security-challenge**

Test only on the sandbox, with sandbox accounts you created. Testing the live service, or anyone else's real account, isn't allowed and won't be paid.

**Sign up first** with [this short form](https://docs.google.com/forms/d/e/1FAIpQLSfWxVlYkgChqcQPDyROAqOknMXISM-zPGsctaMm1ppgRZzreQ/viewform): it lets us match your sandbox accounts to you and reach you about your reports. We read every report, but rewards are paid only to people who've signed up.

## Get the app

OffiFlow Sandbox 1.0.0 (build 11): [OffiFlow-Sandbox.apk](https://github.com/king4christ/offiflow-sandbox-app/releases/download/sandbox-1.0.0-build11/OffiFlow-Sandbox.apk), from [this release](https://github.com/king4christ/offiflow-sandbox-app/releases/tag/sandbox-1.0.0-build11).

Check the file before you install it. Its SHA-256 must be this one, every character:

```
8ce461b5b908eaf156fc6ebea98266152fd5d5199bb05daf92d972a430846243
```

On a computer, on macOS or Linux:

```
shasum -a 256 OffiFlow-Sandbox.apk
```

On Windows:

```
certutil -hashfile OffiFlow-Sandbox.apk SHA256
```

On the phone, some file manager apps show a file's SHA-256 in its details. The challenge page on offiflow.com shows the same SHA-256. If yours is different, don't install the file: tell security@offiflow.com.

## Install it on Android

1. Download `OffiFlow-Sandbox.apk` on the phone (or copy it there) and open it.
2. Android asks you to let the browser or files app you opened it with install apps ("Allow from this source"), and Google Play Protect may offer to scan the app, or warn that it doesn't know it, because it isn't from Google Play. Go ahead only once the file's SHA-256 has matched.
3. It installs as "OffiFlow Sandbox", next to any other app.
4. Afterwards, turn "Install unknown apps" back off for that browser or files app (Settings > Apps > that app > Install unknown apps).

Offline wallets need a phone that launched with Android 12 or later.

## Sign in

Use any Nigerian mobile number and the code `000000`. No text message is sent.

## Report a bug

Sign up first with [this short form](https://docs.google.com/forms/d/e/1FAIpQLSfWxVlYkgChqcQPDyROAqOknMXISM-zPGsctaMm1ppgRZzreQ/viewform) if you haven't: rewards are paid only to people who've signed up. Then email **security@offiflow.com** from the address you signed up with, one bug per email, with the subject "Security Challenge:" and a short title. What to send, and what happens next, is on https://offiflow.com/security-challenge.
