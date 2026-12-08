# Leeds Foray Log

Mushroom-finds map for woods within 100 km of Leeds. Static site for GitHub Pages; finds and photos sync through Firebase (Google sign-in + Firestore). Satellite imagery is live from Esri World Imagery.

## One-time setup

### 1. Firebase (about 10 minutes)
1. Go to https://console.firebase.google.com → **Add project** (Google Analytics not needed).
2. **Build → Authentication → Get started → Sign-in method → Google → Enable**.
3. **Build → Firestore Database → Create database** → pick location `europe-west2 (London)` → start in **production mode**.
4. In Firestore, open the **Rules** tab, paste the contents of `firestore.rules`, and **Publish**.
5. **Project settings (cog) → Your apps → Web (</>)** → register an app (no hosting). Copy `apiKey`, `authDomain`, `projectId` and `appId` into `config.js`.

The free Spark plan is enough: 1 GiB storage (roughly 2,000+ photos) and 50,000 reads a day. No billing card needed, because photos are stored in Firestore rather than Cloud Storage.

### 2. GitHub Pages
1. Create a new repository on github.com (it can be private on a paid plan; public otherwise. Your finds are not in the repo, only the app).
2. Push this `site/` folder as the repository root:
   ```sh
   cd site
   git init -b main && git add . && git commit -m "Leeds Foray Log"
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**. The site appears at `https://<you>.github.io/<repo>/` within a minute or two.
4. Back in Firebase: **Authentication → Settings → Authorised domains → Add domain** → `<you>.github.io`.

### 3. On your phone
Open the site, sign in, then **Share → Add to Home Screen** (iPhone) or **⋮ → Install app** (Android). Allow location when asked.

## Updating
Edit `../leeds-foray-log.html` (or the build scripts), run `python3 ../build/make_site.py`, then commit and push. `config.js` is kept as-is.

## Offline use
Finds you open while online are cached on the device. You can log finds with no signal; they upload when you're back in range (the status chip shows "Saved offline"). Satellite tiles need signal; the woodland, terrain and contour maps are part of the site.
