# Move — Cloud Exercise Tracker

A static, mobile-friendly exercise tracker for GitHub Pages with Supabase email/password login and per-user cloud storage.

## What this version does
- Daily exercise checklist, exercise-specific remarks and daily notes.
- Monthly calendar and monthly exercise-wise statistics.
- Exercise library and JSON backup/restore.
- Supabase login; saves the full tracker record to the cloud after changes.
- Your account's data is isolated by Supabase Row Level Security (RLS).
- The browser keeps a local working copy, but the cloud database is the durable copy.

## 1. Create your Supabase project
1. Go to https://supabase.com/ and create a project.
2. In the project dashboard, open **SQL Editor**.
3. Open `supabase-setup.sql`, copy all its contents, paste into SQL Editor and run it.
4. Open **Project Settings / API** (or the Connect dialog) and copy:
   - Project URL
   - Publishable key (or legacy anon key)
5. Do **not** copy or use the `service_role` key or any secret key in this website.

## 2. Configure the website
1. Open `config.js`.
2. Replace `YOUR_SUPABASE_PROJECT_URL` with your Supabase Project URL.
3. Replace `YOUR_SUPABASE_PUBLISHABLE_KEY` with the publishable key.
4. Save the file.

The publishable/anon key is designed to be used in a browser. The SQL above enables RLS and restricts each signed-in user to their own row.

## 3. Publish on GitHub Pages
1. Create a new GitHub repository, e.g. `move-exercise-tracker`.
2. Upload these three files to the repository root:
   - `index.html`
   - `config.js`
   - `supabase-setup.sql` (kept as setup reference; it is not needed by the live website)
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the URL shown there.

## 4. Create your tracker account
1. Open your published website.
2. Enter your email and a password of at least 8 characters.
3. Choose **Create account**.
4. If Supabase email confirmation is enabled, confirm the email, then sign in.
5. Add your exercises and use the tracker. The sync status appears under your account.

For email confirmation redirects, add your GitHub Pages URL to Supabase **Authentication → URL Configuration → Redirect URLs** (for example `https://YOUR-USERNAME.github.io/move-exercise-tracker/`).

## Important data notes
- Cloud sync requires an internet connection. If you make changes offline, the browser's local copy remains, but this simple first cloud version does not automatically queue and reconcile offline edits. Reconnect before continuing and check the sync status.
- The cloud copy is associated with the signed-in account. Sign in with the same account on other devices.
- Avoid using the same account simultaneously on multiple devices while editing; this starter version uses a single per-user JSON record, not conflict-aware multi-device merging.
- Download a JSON backup occasionally (Insights → Download backup).
- If you clear browser data, your cloud record remains. Sign in again to reload it.
- GitHub Pages is public hosting: anyone can view the website source and `config.js`. Never place passwords, service-role keys, or private secrets in those files.
- Google Calendar support in this version is a downloadable `.ics` export that you import into Google Calendar; it is not automatic two-way calendar synchronisation.

## Troubleshooting
- **"Cloud setup is not configured yet"**: check `config.js` and ensure the URL/key placeholders were replaced.
- **Sign-up succeeds but sign-in fails**: confirm your email if email confirmation is enabled.
- **Permission / RLS error**: make sure `supabase-setup.sql` ran successfully in the correct Supabase project.
- **No data after sign-in**: confirm you used the same email account and check the sync status.
