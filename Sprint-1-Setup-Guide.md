# Sprint 1 – Setup Guide (Accounts and Login)

One-time setup Ken does so the Sprint 1 code works. Everything here is **free**.
Never paste a password, secret key or app password into the chat, the docs or the code – these repos and the Google Doc are public. Type them only in the Supabase / Google dashboards or your own terminal.

Do the steps in order. Tick each one.

---

## 1. Database: apply migration 5 (5 minutes)
1. Supabase dashboard → your project → **SQL Editor** → **New query**.
2. In VS Code open `D-Garments-System-SuperAdmin/supabase/migrations/20261217000001_accounts_and_signup.sql`, copy all of it, paste, **Run**. If Supabase shows "Potential issue detected", choose **Run and enable RLS**.
3. It should say *Success*. If not, send Claude the error text.

## 2. Your Super Admin account (5 minutes)
1. Supabase → **Authentication → Users → Add user → Create new user**.
2. Email: your main Gmail. Password: your own password following your rule – **at least 12 characters, 1 capital letter, 1 special character**. Tick **Auto Confirm User**. Create.
3. SQL Editor → New query → paste this, replace `YOUR_GMAIL` with your Gmail (keep the quotes), **Run**:
   ```sql
   insert into public.profiles (id, username, full_name, role, email)
   select id, 'Ken Pitarde', 'Ken Pitarde', 'super_admin', lower(email)
   from auth.users where lower(email) = lower('YOUR_GMAIL');
   ```
   It should say *1 row* affected. (The database allows only one Super Admin.)
4. Supabase → **Authentication → Sign In / Providers → Email**: set **Minimum password length = 12** (the portal checks the capital letter and special character).
5. Supabase → **Authentication → URL Configuration**:
   - **Site URL:** `http://localhost:5500`
   - **Redirect URLs → Add:** `http://localhost:5500/**`
   (When the portal goes live on Netlify, add its address here too.)

## 3. "Sign in with Google" (15 minutes, Google Cloud – free)
1. Open https://console.cloud.google.com → top bar **Select a project → New project** → name `Dinas Garments` → Create, then select it.
2. **APIs & Services → OAuth consent screen** (Google Auth Platform):
   - App name `Dina's Garments`, user support email = your Gmail, audience **External**, developer contact = your Gmail. Save.
   - Under **Audience**, click **Publish app** (otherwise only listed "test users" can sign in). Basic sign-in (name + email) needs no Google review.
3. **Clients → Create client → Web application**:
   - Name: `Supabase`
   - Authorized redirect URI: `https://myrurtjtmbpbvywmvyvf.supabase.co/auth/v1/callback`
   - Create → copy the **Client ID** and **Client secret** (keep the secret private).
4. **Clients → Create client → Android**:
   - Package name: `com.dinasgarments.app`
   - SHA-1 (this PC's debug key): `33:48:2F:BD:32:E4:39:F1:FD:7A:6E:68:20:0C:CA:79:C3:A7:30:CD`
   - Create. (A release key for the final APK gets its own SHA-1 later.)
5. Supabase → **Authentication → Sign In / Providers → Google** → Enable:
   - **Client IDs:** the Web client ID (from step 3).
   - **Client Secret:** the Web client secret.
   - Save. If phone sign-in later fails with a "nonce" error, turn on **Skip nonce checks** here.
6. In `D-Garments-System-Application/env.json` set `"GOOGLE_WEB_CLIENT_ID"` to the **Web** client ID (it is public; the file is not uploaded to GitHub anyway).

## 4. Gmail app password for the "account ready" email (5 minutes)
1. https://myaccount.google.com → **Security** → turn on **2-Step Verification** (needed for app passwords).
2. Search **App passwords** → create one named `D-Garments` → copy the 16-letter password.
3. Keep it for step 5. Do not paste it anywhere else.

## 5. Deploy the server function (10 minutes, in your own terminal)
Open a terminal in `C:\Users\pitar\Documents\D-Garments-System-SuperAdmin` and run, one at a time:
```powershell
npx supabase login
```
(Opens the browser; allow it.)
```powershell
npx supabase secrets set --project-ref myrurtjtmbpbvywmvyvf GMAIL_USER=YOUR_GMAIL GMAIL_APP_PASSWORD=YOUR_APP_PASSWORD
```
(Replace both values; the app password without spaces. Or add them in Supabase → **Edge Functions → Secrets**.)
```powershell
npx supabase functions deploy admin-accounts --project-ref myrurtjtmbpbvywmvyvf
```
It should end with *Deployed Functions … admin-accounts*. Redeploy with the same command after every change to the function.

## 6. Email + password login for employees and Admin (10 minutes, added 2026-12-17)
Employees and Admin can sign in with their Gmail **and a password**, or with Google (the quick way). They make their first password with **Forgot password?**: the app emails them a code. Two one-time settings:
1. **Send the code through your Gmail (free).** Supabase's own email sender only reaches you, the project owner, so codes to employees need your Gmail. Supabase → **Authentication → Emails → SMTP Settings** → turn on **Enable custom SMTP**:
   - Sender email: your Gmail · Sender name: `Dina's Garments`
   - Host: `smtp.gmail.com` · Port: `465`
   - Username: your Gmail · Password: the **app password** from step 4 (type it only here)
   - Save. (Supabase then allows about 30 emails per hour by default, which is plenty.)
2. **Put the code in the reset email.** Supabase → **Authentication → Emails → Templates → Reset Password**:
   - Subject: `Dina's Garments password code / Code para sa password`
   - Body (replace everything, keep the `{{ }}` parts exactly):
```html
<h2>Dina's Garments</h2>
<p>Your password code / Ang iyong code: <b style="font-size:22px">{{ .Token }}</b></p>
<p>Type this code in the app. It works once and expires in 1 hour.<br>I-type ang code na ito sa app. Isang beses lang ito magagamit at mag-e-expire sa loob ng 1 oras.</p>
<p>Super Admin portal only: <a href="{{ .ConfirmationURL }}">set a new password here</a>.</p>
<p>If you did not ask for this, ignore this email.<br>Kung hindi ikaw ang humiling nito, huwag pansinin ang email na ito.</p>
```
   - Save. Your portal "Forgot password" keeps working through the link line.
3. **Redeploy the function** (its "account ready" email now explains both ways to sign in) with the deploy command from step 5.

## 6b. Only registered people get a sign-in account (1 minute, added 2026-12-17)
Supabase → **Authentication → Sign In / Providers** (User Signups section) → turn **off** "Allow new users to sign up" → **Save**.
Without this, every unregistered Google account that taps "Sign in with Google" gets an empty sign-in account in Authentication → Users (it can see nothing, but it is clutter). With it off, Supabase refuses them before anything is created and the app shows "not registered". Approving and Add account still work: the server function creates accounts with its admin rights, which this setting does not block.

## 7. Try it
- **Portal (React):** open the SuperAdmin folder in VS Code → Run and Debug → **D-Garments Portal (React)** (or in a terminal: `cd portal`, then `npm run dev`) → open http://localhost:5500 in Edge or Brave → sign in with your Gmail + password. First time only: in `portal`, run `npm install`; the `.env.local` file with the Supabase URL and publishable key is already made on your PC.
- **App:** open the Application folder → connect your phone → run **D-Garments App (Android)** → Sign up with a *second* Gmail → approve it in the portal → sign in with Google on the phone. Then log out, tap **Forgot password?**, get the code by email, make a password, and sign in with Gmail + password.
- Then run the **Sprint 1 test cases in Tab 3** of the Google Doc and fill in Pass/Fail.

## Notes
- Approving creates the sign-in account with the Gmail already confirmed, so the person's first "Sign in with Google" links to it automatically.
- If the Gmail secrets are missing, accounts are still created; the portal then says the email was not sent – tell the person yourself.
- All emails go through your Gmail: the "account ready" email from the server function (step 5) and the password codes from Supabase (step 6). Without step 6, Forgot password only works for your own Gmail.
