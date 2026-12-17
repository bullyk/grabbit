# Grabbit

Your GitHub builds, on your phone, automatically.

Grabbit is an Android app for developers who build their Android apps with GitHub Actions. It
watches your repos, and when a new build lands it downloads the APK and installs it. No cables,
no hunting through the Actions tab, no unzipping artifacts by hand.

- Works with **Actions artifacts** and **release APKs**, from public and private repos.
- **Auto update** per app, with background checks (every 15 minutes to once a week, Wi-Fi only if you like).
- **Change version**: pick a branch and an earlier build to go back to.
- Shows builds on their way, failed builds, and your Actions minutes for the month.
- Blocks a build signed with a different key than the one you installed before.

## Install

1. On your phone, download the newest `grabbit-x.y.z.apk` from [Releases](../../releases/latest).
2. Open it. Android asks once to allow installs from your browser or file manager.
3. Tap **Sign in with GitHub**, enter the code it shows on github.com, then choose which repos
   Grabbit can see. It gets read-only access to those repos and nothing else. Grabbit then
   updates itself.

### Prefer a token?

Tap **Use a token instead** and make a [fine-grained token](https://github.com/settings/personal-access-tokens/new) with:

- *Repository access*: all repositories, or just the ones you want.
- *Repository permissions*: **Actions: Read** and **Contents: Read**.
- Optional, *Account permissions*: **Plan: Read**, to see this month's build minutes.

## Privacy

Grabbit has no server and collects nothing. Your sign-in is encrypted on the phone with the Android
Keystore and is only ever sent to GitHub's API. Downloads stay in Grabbit's private storage and are
deleted after install.

## Bugs and ideas

[Open an issue](../../issues/new). Settings → Report a bug fills in your app and Android version.

## Licence

Free to use, all rights reserved. See [LICENSE](LICENSE). Grabbit installs builds from repositories
you connect and doesn't review them: only install software you trust.

A SuperTool made by Bully.
