# Launch checklist

Order for going online (2026-12-24). No passwords, keys or emails in this file: the repository is public.

## 1. Signing key (Ken, once)
- [x] Run `android\make-signing-key.ps1` in the app folder and choose a password.
- [ ] Copy `release.jks` and `key.properties` to a safe place outside the PC.
- [x] Google Cloud > APIs & Services > Credentials > Create credentials > OAuth client ID > Android: package `com.dinasgarments.app` and the SHA-1 the script shows. Without it Google sign-in fails in the released app.

## 2. Database rules for real use (Claude, after Ken's yes)
- [x] `20261224000005_launch_rules_and_backup.sql`: Time in from 5:00 AM, no "Allow time in again", data for the backup button.

## 3. Portal on Netlify (free)
- [x] The portal code is on GitHub.
- [x] Netlify > Add new project > GitHub > `D-Garments-System-Super_Admin`. The settings come from `netlify.toml`.
- [x] Environment variables: `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`, the same values as in `portal/.env.local`. Never the secret key.
- [x] Choose the project name: the address is https://dgarments-portal.netlify.app.
- [x] Supabase > Authentication > URL Configuration: Site URL = that address; Redirect URLs = add `https://NAME.netlify.app/**` (keep `http://localhost:5500/**` for testing).
- [ ] Test on the new address: sign in with the code, "Forgot password?", a wrong link, PDF and Excel.

## 4. App file and website (GitHub Pages, free)
- [x] `build-release.ps1` in the app folder makes `release\dinas-garments.apk` (one file for 32-bit and 64-bit phones, Android 7.0 or newer).
- [x] The website is online: https://pitarde.github.io/dinas-garments/ (repository `pitarde/dinas-garments`).
- [x] A release in that repository with `dinas-garments.apk`. The website then shows the download button by itself.
- [x] Remove the test app from the phones first (another key), then install from the website and try Google sign-in.

## 5. Launch day
- [ ] Download a last backup if anything must be kept.
- [x] Wipe (Claude, after Ken's yes on that day): `supabase/launch/wipe_test_data.sql`. Deletes every admin and employee account and all their data; the Super Admin and the catalog stay. Cannot be undone.
- [ ] Create Dina's account in the portal; employees sign up in the app.

## Every week
- [ ] Portal > Reports > Download backup, and move the file to a safe place.

## New app version later
1. In `pubspec.yaml` raise `version:` (for example `1.0.2+3`; the number after + must always go up).
2. In `release-notes.md` write what is new: English, a line with `---`, then Filipino. Employees see this in Check for updates.
3. Run `make-app.ps1` and test `release\dinas-garments.apk` on a phone, installed over the old app.
4. Commit and push the app code.
5. `gh release create v1.0.2 "...\release\dinas-garments.apk" --repo pitarde/dinas-garments --title "Dina's Garments 1.0.2" --notes-file "...\release-notes.md"`
6. The website and Check for updates follow by themselves within about 10 minutes.
