# Aman AR War by AMANKARANYTFF - build aur Play Store guide

## 1. APK banana (test ke liye)
1. GitHub pe naya repo banao, is folder ki saari files upload karo (.github folder samet).
2. Actions tab > "Build Android" > Run workflow (push pe apne aap bhi chalta hai).
3. Khatam hone par Artifacts se `debug-apk` download karo aur phone pe install karo.

## 2. Play Store ke liye signed AAB
1. Keystore banao (ek baar, aur sambhal ke rakho, kho diya to update nahi de paoge):
   keytool -genkey -v -keystore upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
2. base64 upload.jks > key.txt
3. Repo > Settings > Secrets > Actions mein ye 4 secrets jodo:
   KEYSTORE_BASE64 (key.txt ka content), KEY_ALIAS (upload), KEYSTORE_PASSWORD, KEY_PASSWORD
4. Workflow dobara chalao. Artifacts mein `signed-aab` milega, wahi Play Console mein upload hoga.

## 3. Play Console checklist
- Developer account ($25 ek baar). Developer name: AMANKARANYTFF. Naye personal account ko production se pehle closed testing chahiye: 12 testers, 14 din.
- Privacy policy: privacy.html mein apna email daalo, repo ko GitHub Pages pe host karo, link Play Console mein do.
- Data safety form: koi data collect nahi hota, camera sirf live preview ke liye.
- Content rating questionnaire (shooting game, cartoon/sci-fi drones), target audience 13+.
- Assets: `store-assets/` mein icon 512x512 aur feature graphic 1024x500 ready hain. Screenshots apne phone se lo (kam se kam 2).
- Target API: Play har saal naya minimum maangta hai. Build latest Capacitor use karta hai, upload se pehle Play Console ka target API check kar lo.
- Naam/art: apna original naam aur apni art hi use karo. Light Wars AR ka naam, icon ya screenshots mat lo.
- App ke andar privacy link ab bundled privacy.html kholta hai. Play Console ke liye phir bhi GitHub Pages pe hosted link do. Email privacy.html mein add ho chuki hai.

## Firebase (live multiplayer aur online standings)
1. console.firebase.google.com pe naya project banao.
2. Authentication > Sign-in method > Anonymous ON karo.
3. Realtime Database banao, Rules mein `firebase-rules.json` ka content paste karo.
4. Project settings > Web app add karo, jo config mile use `www/index.html` ke upar `FBC` mein paste karo (apiKey, authDomain, databaseURL, projectId, appId).
5. Config na daalo to game normal chalega, bas online wale hisse "not set up" dikhayenge.

## V1.5 changes
Language picker (15 languages), sign-in screen, Play safe cards, callsign counter, data-share toggle, camera + location access, surroundings check before every match, Try gun, Looks viewer, two-track pass with Claim all, tab badges, standings Find me/Refresh with country flag, crate rarity, loading bar.

## V1.6 changes
Armory tabs (Primary/Secondary/Field kit) with 12 weapons and 3 field kits, Swap button in match, Gunsmith attachments, Choose Mode screen, Store (skins preview, calling cards, charms), Pass paging + cosmetic rewards + 2x XP, crate diamond animation, Squads standings + Top 50 with gun names, Gift/+/Settings buttons, menu translations for 13 languages. Firebase: paste the new firebase-rules.json (adds lbt).

## V1.7 changes
Settings screen, What's shared screen, pseudo-3D gun in Looks viewer, spinning drone rotors, upgrade levels now apply to any equipped gun.

## V1.8 changes
Look and feel pass: skyline background, beveled panels, green action buttons, top tab bar, rarity-colored gun cards, segmented stat bars, slanted mode cards.

## V1.9 changes
Real 3D (Three.js r128 from cdnjs, loads online) gun and drone models in the Looks viewer; falls back to the 2D layered view if offline.

## V1.10 changes
In-match 3D drones and first-person gun (Three.js, online first load; falls back to 2D), translations for 12 more UI words in 13 languages, Settings > Online setup lets you paste Firebase config without editing code.

## V1.11 changes
Skin bundles (charm, card, tracer), gun icons in standings, rank badge, invite friends and recent squadmates, richer music, sniper and swarmer drones.

## V1.12 changes
Stats and titles, weekly missions, Region standings, rival-drone sabotage in rooms, anonymous stats upload (only if Share data is on), ground-check warning, 2 new guns, Voltage skin, per-gun sound, camera-off themes. Paste the new firebase-rules.json (adds sab and stats).
