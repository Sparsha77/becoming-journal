# The Becoming Journal — 2027
*A year of becoming more of myself.*

Phase 1 of 5: design system, sign-in, onboarding, dashboard, navigation, settings, backups and the full Supabase foundation.

```
becoming-journal/
├── index.html            ← the whole app (HTML + CSS + vanilla JS, no build step)
├── supabase/schema.sql   ← tables, Row Level Security and storage policies for ALL phases
└── README.md             ← this guide
```

---

## 1. Try it right now (no setup)

Double-click `index.html` and choose **Explore the demo journal**. Demo mode uses sample data saved only in that browser and is clearly labelled with a blue banner. It never touches a real account.

---

## 2. Set up Supabase (about 10 minutes)

1. **Create a project.** Go to [supabase.com](https://supabase.com), sign in, choose **New project**, give it a name and a database password, and pick the region closest to you (Mumbai for India).
2. **Create the database.** Open **SQL Editor → New query**, paste the whole of `supabase/schema.sql` and press **Run**. You should see *Success. No rows returned*. The script is safe to run again.
   It creates 22 private tables, turns on Row Level Security for every one, creates a private `journal-media` storage bucket, and makes a profile automatically for each new account.
3. **Configure sign-in URLs.** Go to **Authentication → URL Configuration**:
   - **Site URL:** your GitHub Pages address, e.g. `https://yourname.github.io/becoming-journal/`
   - **Redirect URLs:** add the same address. Add `http://localhost:8000/` too if you test locally.

   Without this, confirmation and password-reset emails send people to the wrong page.
4. **Email confirmation (your choice).** Under **Authentication → Sign In / Providers → Email**, "Confirm email" is on by default, so new accounts must click an email link before signing in. Turn it off if you are the only user and want to skip that step.
5. **Copy your keys.** Go to **Project Settings → API Keys** and copy:
   - the **Project URL** (`https://xxxx.supabase.co`)
   - the **Publishable key** (`sb_publishable_…`). On older projects this is the **anon / public** key.

   ⚠️ **Never** use the `secret` (`sb_secret_…`) or `service_role` key. The app detects these and refuses to start with them.
6. **Add the keys to the app.** Open `index.html` in a text editor and fill in the `CONFIG` block near the top of the `<script>`:
   ```js
   const CONFIG = {
     SUPABASE_URL: 'https://xxxx.supabase.co',
     SUPABASE_PUBLISHABLE_KEY: 'sb_publishable_xxxxxxxx',
     STORAGE_BUCKET: 'journal-media',
   };
   ```
   The publishable key is meant to be public. Row Level Security is what keeps each person's entries private.

   *(If you leave CONFIG empty, the app shows a setup screen where you can paste the keys. They are then saved in that browser only, so this is useful for testing but not for the live site.)*

---

## 3. Publish on GitHub Pages

1. Create a GitHub repository, e.g. `becoming-journal`. It can be public, because there are no secrets in the code.
2. Upload `index.html` (with your CONFIG filled in) to the root of the repository. Uploading `README.md` and `supabase/` as well is optional.
3. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, and save.
4. After a minute or two your journal is live at `https://<username>.github.io/becoming-journal/`.
5. Make sure that exact address is your Supabase **Site URL** and is listed under **Redirect URLs** (step 2.3).

**To update later:** replace `index.html` in the repository. Your data lives in Supabase, so updates never touch it.

**Local testing:** password sign-in works when you open the file directly. Email links need a real web address, so run `python3 -m http.server 8000` in the folder and visit `http://localhost:8000/`.

---

## 4. How saving works

- Every typed change is **written to the browser first**, then sent to Supabase. The indicator at the top right shows *Unsaved changes… → Saving… → All changes saved*.
- **Offline:** a dark banner appears and the indicator reads *Offline · kept on this device*. Changes sync automatically when you reconnect, and the app retries every 30 seconds.
- If you try to close the tab with unsynced changes, the browser asks before leaving. Signing out with unsynced changes asks for confirmation.
- Dates are stored as **local calendar dates** (e.g. `2027-03-14`), so an entry written at 11:50 pm never jumps to the next day.
- Photos are resized in the browser (to a maximum of 1800 px), stored in a **private** bucket under your own user folder, and shown through links that expire after an hour.

---

## 5. Backups and data recovery

**Export:** go to **Settings & backup → Export backup**. This downloads `becoming-journal-backup-YYYY-MM-DD.json` containing every record from every section.
- Recommendation: export once a month and keep copies in two places (e.g. Google Drive and your laptop).
- Photos are not copied into the file. They stay in Supabase Storage, and the backup records where each one lives.

**Restore:** go to **Settings & backup → Import backup** and choose the file. After you confirm, records are added or updated. Entries with the same date or month are overwritten with the backup's version, and **nothing is deleted**. You can restore into a brand-new account as well, because every record is re-assigned to whoever is signed in.

**Extra safety (optional):** Supabase paid plans include daily database backups. On the free plan, the monthly JSON export is your safety net. You can also download photos from **Storage → journal-media**.

**Forgotten password:** use **Forgot password?** on the sign-in page. The emailed link opens the journal on a *Choose a new password* screen.

---

## 6. Testing checklist

**Setup & security**
- [ ] With CONFIG empty, the setup screen appears, and "Explore the demo journal" works
- [ ] Pasting a `sb_secret_…` key is refused with a warning
- [ ] `schema.sql` runs without errors, and running it a second time also succeeds

**Authentication**
- [ ] Create an account (and confirm the email if confirmation is on)
- [ ] Sign in; a wrong password shows a friendly error
- [ ] Refresh the page: you stay signed in
- [ ] Close the browser and reopen it: you are still signed in
- [ ] Forgot password: email arrives → link opens the new-password screen → new password works
- [ ] Sign out returns you to the sign-in page
- [ ] A second account sees none of the first account's data

**Onboarding**
- [ ] A first sign-in shows the welcome flow; Back and Continue work
- [ ] Empty answers are blocked with a gentle message
- [ ] Refresh halfway through: your answers are still there
- [ ] Optional photo uploads; "Skip for now" works
- [ ] Settings → Replay welcome walks through it again with your answers filled in

**Dashboard**
- [ ] Greeting, today's date, word of the year, life sentence and focus areas are correct
- [ ] Countdown: before 2027 it shows "days until 2027 begins"; during 2027, "days left"
- [ ] Type the three priorities → "All changes saved" → refresh → they are still there
- [ ] Tick a priority and a habit → refresh → they are still ticked
- [ ] Add, rename and archive habits from **Edit**
- [ ] Quick journal entry saves (it will appear on the Daily Journal page in Phase 3)
- [ ] Empty states appear for goals, money, books and travel in a new account

**Saving & offline**
- [ ] Turn off Wi-Fi → offline banner → edit a priority → turn Wi-Fi on → it syncs
- [ ] Sign in on a second device → the same data appears

**Images**
- [ ] Profile photo upload, change and remove (Settings)
- [ ] A large phone photo uploads (it is resized automatically)

**Navigation, search, backup**
- [ ] Every sidebar link opens; sections for later phases show an honest "Phase N" page
- [ ] Search finds journal text, goals, books and trips
- [ ] Export downloads a JSON file; Import restores it

**Mobile & accessibility**
- [ ] On a phone: the ☰ menu opens and closes the navigation (also with Esc and by tapping outside)
- [ ] Cards stack in one column; nothing scrolls sideways
- [ ] The whole app can be used with Tab, Enter and Esc
- [ ] With "Reduce motion" on in the OS, animations are switched off

---
