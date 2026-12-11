# Mushroom spotter

Mushroom-spot map centred on Leeds. Each spot keeps dated observations (species, abundance, notes, photos), so you can follow how a spot flushes through the season. Static site hosted on Vercel (deployed from the GitHub repo `callumyap/foragr`); spots and photos sync through Firebase (Google or email sign-in + Firestore). The log is shared: everyone with access sees and edits the same spots, observations, photos and mushrooms. Satellite imagery is live from Esri World Imagery; footpaths, woods, roads and places are from OpenStreetMap.

## One-time setup

### 1. Firebase (about 10 minutes)
1. Go to https://console.firebase.google.com → **Add project** (Google Analytics not needed).
2. **Build → Authentication → Get started → Sign-in method**: enable **Google**, then **Add new provider → Email/Password** and enable the first switch (Email/Password; leave Email link off).
3. **Build → Firestore Database → Create database** → pick location `europe-west2 (London)` → start in **production mode**.
4. In Firestore, open the **Rules** tab, paste the contents of `../firestore.rules`, and **Publish**. That file sits outside this repo because it lists the accounts allowed to use the app. Anyone else can sign in but can't read or save anything. Email accounts must confirm their address (the app emails a link) before they're let in, so nobody can claim an approved email they don't own. To let someone in, add their email to the list and publish the rules again.
5. **Project settings (cog) → Your apps → Web (</>)** → register an app (no hosting). Copy `apiKey`, `authDomain`, `projectId` and `appId` into `config.js`.

The free Spark plan is enough: 1 GiB storage (roughly 2,000+ photos) and 50,000 reads a day. No billing card needed, because photos are stored in Firestore rather than Cloud Storage.

### 2. Vercel
1. Push this `site/` folder as the root of a GitHub repository (already done: `callumyap/foragr`, branch `main`). Your spots are not in the repo, only the app.
2. On https://vercel.com, sign in with GitHub → **Add New… → Project** → import the repository.
3. Leave **Framework Preset** as **Other**, with no build command and the root directory as `./`, then **Deploy**. The site appears at `https://<project>.vercel.app`.
4. Back in Firebase: **Authentication → Settings → Authorised domains → Add domain** → your `<project>.vercel.app` domain (and any custom domain you add in Vercel).

Every push to `main` redeploys automatically. Sign-in only works on the authorised domains, so it won't work on Vercel's per-branch preview links.

### 3. On your phone
Open the site, sign in, then **Share → Add to Home Screen** (iPhone) or **⋮ → Install app** (Android). Allow location when asked.

## Updating
Edit `../leeds-foray-log.html` (or the build scripts), run `python3 ../build/make_site.py`, then commit and push from `site/`; Vercel redeploys automatically. `config.js` is kept as-is.

To refresh the footpaths from OpenStreetMap: `../build/fetch_paths.sh <download dir>` (about 36 Overpass queries), then `python3 ../build/paths.py <download dir> ..` and rebuild.

## Shared data
Firestore collections, all shared by approved accounts:
- `spots`: location and spot notes.
- `observations`: one document per observation, with `spot` pointing at its spot, so two people logging at the same spot (even offline) never overwrite each other. Each records who logged it (`by`), and the app shows "Logged by …" on other people's observations.
- `photos`: photo data (JPEG data URLs).
- `species`: additions, edits and removals for the mushroom database.

Before the log was shared, each account kept its own data under `users/{uid}`. The first time each person signs in to the shared version, their spots, photos and mushroom edits are copied into the shared collections once (`users/{uid}/meta/app.sharedFrom` records it). A built-in mushroom both people edited is merged (notes joined, photos combined). The originals under `users/{uid}` are left untouched as a backup, as is the older `finds` collection.

## Mushroom database
The **Mushroom database** tab lists the built-in mushrooms plus any added. Additions, edits (name, Latin name, notes, photos) and removals are stored in the shared `species` collection; the built-in list itself lives in the app. Renaming a mushroom also renames it in every observation.

## Location search
The search bar on the map finds your spots, named woods and the towns and villages in the map data, plus OS grid references and lat, long, all without a connection. Online it also asks postcodes.io (UK postcodes, no key) and Photon (photon.komoot.io, an OpenStreetMap search) for anywhere else in Britain. Both are free public services, so the app waits until you pause typing and caches results.

## Offline use
Spots you open while online are cached on the device. You can log finds with no signal; they upload when you're back in range (the status chip shows "Saved offline"). Satellite tiles need signal; the woodland, footpath, terrain and contour maps are part of the site.
