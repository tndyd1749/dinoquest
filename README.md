# 🦕 DinoQuest — Kids Habit & Screen-Free Adventure PWA

A polished, mobile-first, standalone kids' habit app that runs in **any iPhone or Android browser** — no App Store or Play Store install needed. Kids complete daily real-world quests, earn **Dino Stars**, fill the **Egg Hatch Power** meter, and hatch **6 collectible baby dinosaurs**. Parents configure quests and rewards behind a **Parent Gate**, and a **Gumroad License Key** unlocks **DinoQuest Pro** (removes the ad banner, unlocks all 6 dinosaurs, unlimited custom quests, custom rewards).

---

## 📁 Files

```
dinoquest-app/
├── index.html            # The whole app (HTML + CSS + JS + inline SVG artwork, no external dependencies)
├── manifest.json         # PWA manifest (name, icons, standalone display, theme color)
├── sw.js                 # Service worker — caches the app shell for offline play
├── icons/
│   ├── icon-192.png      # PWA / favicon icon
│   ├── icon-512.png      # PWA icon (any + maskable)
│   └── apple-touch-icon.png  # iOS home-screen icon (180×180)
└── README.md
```

Everything is static — host the `dinoquest-app/` folder on **any HTTPS static host** (Netlify Drop, Cloudflare Pages, GitHub Pages, Vercel, Firebase Hosting, or your own server).

---

## ✨ What's inside

### Kid experience
- **Animated SVG dinosaur egg** that wiggles, cracks in 4 stages (25% / 50% / 75% / 100%) and bursts open with confetti.
- **6 collectible baby dinosaurs**, each with its own hand-drawn SVG art, egg color/pattern and personality:
  `Rexy` (green T-Rex), `Trike` (orange Triceratops), `Bronto` (blue Brontosaurus), `Stego` (purple Stegosaurus), `Ptero` (pink Pterodactyl), `Anky` (yellow Ankylosaurus).
- **Daily Quests** — Brush Teeth, Tidy Toys, Read 10 Min, Kind Helper, Veggie Power, Bedtime Ready — with big, tactile **"Done!"** buttons. Each quest gives **+10 ⭐ stars** and **+20 Egg Hatch Power**. Tap again to undo a mis-tap. Quests reset automatically every day (local time).
- **Reward Chest** — kids spend stars on parent-configured rewards (starter set: *Choose Bedtime Story* 10 ⭐, *15m Extra Play* 20 ⭐, *Special Treat* 30 ⭐). Redeeming creates a printable-style **Treasure Ticket** that a grown-up marks as used.
- **Dino Friends collection** — hatched dinos can be picked as the **egg buddy** that sits on the nest. Tapping a friend plays its little roar.
- **Sound** — every sound (chimes, crackles, fanfare, cute roars, egg squeaks) is synthesized live with the **Web Audio API**, so there are no audio files to download and it works 100% offline. Mute toggle in the header.
- **Haptics** on supported Android devices, confetti + floating "+10 ⭐" feedback.
- All progress is saved on the device in `localStorage` (key `dinoquest_state_v1`).

### Free plan vs DinoQuest Pro

| | Free | DinoQuest Pro ($4 one-time) |
|---|---|---|
| Dinosaurs | **Rexy only** (1 of 6) | **All 6** — Rexy, Trike, Bronto, Stego, Ptero, Anky |
| Active daily quests | **Up to 3** (parent can switch which 3) | All 6 built-ins, toggle freely |
| Custom quests | — | **Unlimited** |
| Custom rewards | 3 starter rewards | 3 starter + **unlimited custom** |
| Bottom banner (`#ad-banner`) | Sponsored "Upgrade to DinoQuest Pro — $4" banner | **Removed from the DOM completely**|

On the Free plan, once Rexy is hatched the next egg shows as a locked **"Mystery Pro Egg"**. Hatch Power keeps filling (up to 200, so nothing is wasted) and becomes hatchable the moment Pro is unlocked.

### Parent Mode (behind the Parent Gate)
Open it from the **shield button** in the header or the small **"👨‍👩‍👧 Parent Mode"** link on the Egg screen. The gate offers two ways through:
1. Solve a random multiplication question (e.g. `7 × 4 = ?`), **or**
2. **Press & hold for 1.5 seconds**.

Inside Parent Mode you can:
- See the current plan and **enter a Gumroad license key** to unlock Pro (plus a subtle **"Try Demo Pro (preview only)"** link for testing, and **Remove Pro from this device**).
- Toggle which quests are active (Free: max 3; Pro: any) and **add/delete custom quests** (Pro).
- View rewards, **add/delete custom rewards** (Pro, 5–100 ⭐).
- See redeemed tickets and mark them used.
- **Reset All Progress** (keeps the Pro unlock and mute setting).

---

## 🔑 Gumroad License Key setup (do this once)

The app verifies license keys against Gumroad's real API:

```
POST https://api.gumroad.com/v2/licenses/verify
Content-Type: application/x-www-form-urlencoded
product_id=<GUMROAD_PRODUCT_ID>&license_key=<key>&increment_uses_count=false
```

1. **Create the Gumroad product** (suggested title: *DinoQuest Pro — Ad-Free Unlock & All 6 Dinosaurs*, price **$4.00**). You can upload `index.html` (or a small ZIP with the `dinoquest-app/` folder + README) as the product file. See `downloads/dinoquest-listing.md` for ready-made listing copy.
2. In the Gumroad product editor, **enable license keys** so every buyer receives a unique key (Gumroad's product settings → license keys / "generate a license key per sale" option).
3. Copy the product's **Product ID** (Gumroad product → *Share* / *Advanced* — the ID looks like `aBcDeFgHiJkLmN`; it is **not** the permalink).
4. Open `dinoquest-app/index.html` and edit the two config lines near the top of the `<script>` block:

   ```js
   var GUMROAD_PRODUCT_ID = 'YOUR_GUMROAD_PRODUCT_ID'; // ← paste your Product ID here
   var GUMROAD_PRODUCT_URL = '';                       // ← optional: 'https://yourname.gumroad.com/l/dinoquest'
   ```

   `GUMROAD_PRODUCT_URL` is optional. When set, the Upgrade sheet shows a **"Get Pro on Gumroad — $4"** button that opens that link. When empty, the button is simply hidden and the sheet tells parents to enter the key in Parent Mode.
5. Re-upload the edited `index.html` to your host. That's it.

### How verification behaves
- On `success: true` the app checks `purchase.refunded` / `purchase.chargebacked` (refunded or disputed keys are rejected), then saves **`dinoquest_pro = "true"`** in `localStorage` (and inside the app state) and immediately:
  - **removes `#ad-banner` from the DOM**,
  - activates all 6 built-in quests and unlocks all 6 dinosaurs,
  - enables unlimited custom quests and custom rewards.
- Clear error messages for every failure:
  - empty key or unconfigured Product ID,
  - **offline** (`navigator.onLine === false`) → "You're offline. Connect to the internet and try again.",
  - network/CORS failure → "Couldn't reach Gumroad. Check your internet connection…",
  - timeout (15 s AbortController) → "Gumroad took too long to answer…",
  - rejected key → shows Gumroad's own `message` (e.g. "That license key does not seem to exist."),
  - 404 → product not found (check `GUMROAD_PRODUCT_ID`),
  - 429 → rate limit, try again shortly,
  - refunded / disputed → not eligible.
- Keys are checked online only at the moment of activation; after that Pro works offline because the flag is stored locally.
- **Demo Pro**: while `ENABLE_DEMO_PRO = true`, Parent Mode shows a subtle "Try Demo Pro (preview only)" link that unlocks everything for testing without a real key. Set `ENABLE_DEMO_PRO = false` before launch to hide it. Removing Pro (or resetting the site data) clears it.

> ⚠️ **CORS note:** browsers call Gumroad's API directly. Gumroad's API sends permissive CORS headers, so verification works from an HTTPS page. If you ever host behind a strict CSP or call from `file://`, add `connect-src https://api.gumroad.com` to your CSP / serve over HTTPS.
>
> **Client-side check honesty:** because this is a pure static PWA, the license flag lives in `localStorage`. It stops casual sharing and unifies the upgrade flow, but a determined adult could edit it. That's a normal trade-off for static, no-backend apps at this price point. If you later want server-grade enforcement, put a tiny proxy in front of the Gumroad verify call.

---

## 🚀 Deploy & install (no app store)

1. Upload the whole `dinoquest-app/` folder to any HTTPS static host, e.g. **Netlify Drop** (drag the folder onto app.netlify.com/drop), **Cloudflare Pages**, **GitHub Pages**, or **Vercel**.
2. Share the URL with parents.
3. **iPhone (Safari):** open the URL → Share → **Add to Home Screen**. It launches full-screen like an app.
4. **Android (Chrome):** open the URL → menu → **Add to Home screen / Install app**.
5. After the first load, the service worker (`sw.js`) caches the app shell, so DinoQuest opens and plays **offline** (all artwork and sounds are inline/synthesized).

> Service workers require **HTTPS** (or `localhost`). Opening `index.html` directly from disk (`file://`) still works for the game, but offline caching is skipped.

### Updating the app later
When you change `index.html`, bump `CACHE_NAME` in `sw.js` (e.g. `'dinoquest-v1'` → `'dinoquest-v2'`) so returning users get the new version.

---

## 🛠 Customizing

All settings sit near the top of the `<script>` in `index.html`:

| Setting | Default | Meaning |
|---|---|---|
| `GUMROAD_PRODUCT_ID` | `'YOUR_GUMROAD_PRODUCT_ID'` | Your Gumroad Product ID (required for real license checks) |
| `GUMROAD_PRODUCT_URL` | `''` | Optional Gumroad product link for the "Get Pro" button |
| `ENABLE_DEMO_PRO` | `false` | Show the subtle "Try Demo Pro" preview link (`false` for production) |
| `HATCH_PER_QUEST` | `20` | Egg Hatch Power per quest (5 quests = 1 hatch) |
| `FREE_DINO_ID` | `'rexy'` | The one dinosaur hatchable on the Free plan |
| `FREE_QUEST_LIMIT` | `3` | Active-quest limit on the Free plan |

Other easy tweaks:
- **Starter quests** → `DEFAULT_QUESTS` (id, name, icon key, active). Default actives: Brush Teeth, Tidy Toys, Read 10 Min.
- **Starter rewards** → `DEFAULT_REWARDS` (name, icon key, star cost).
- **Dinosaur names / roles / facts** → `DINOS`.
- **Colors & theme** → the `:root` CSS variables (`--cream #FFF7EA`, `--outline`, tactile button/lip colors) and the flat vector scenes inside the hero card.
- **Custom icon pickers** in Parent Mode → `ICONS` (label + sticker colour, sprite symbol `i-<key>` in the `#icon-defs` sprite), `QUEST_ICON_LIST`, `REWARD_ICON_LIST`. Old saved states that stored emoji are mapped through `LEGACY_ICON` — the UI itself uses only custom SVG icons (no emoji).
- **Typography** → Google Fonts `Fredoka` (display) + `Nunito` (body) with rounded system fallbacks.
- **Ad network hook** → see the commented block right above `#ad-banner` in `index.html`: swap `.ad-copy` for your AdSense `<ins class="adsbygoogle">` unit and keep the `id="ad-banner"` wrapper so Pro still removes the whole slot.

### Storage keys
- `dinoquest_state_v1` — JSON game state (stars, hatch power, hatched dinos, quests, rewards, tickets, settings).
- `dinoquest_pro` — `"true"` when Pro is active (removed on deactivate / reset).

To wipe everything on a test device: open the browser console and run `localStorage.clear()` (or use Parent Mode → Reset All Progress).

---

## 🔒 Privacy
- No accounts, no analytics, no tracking, no external fonts, images or audio.
- Everything stays in the device's `localStorage`.
- The only outbound request the app ever makes is the Gumroad license verification, sent only when a parent presses **Verify & Unlock Pro**.
- The service worker never intercepts cross-origin requests (so Gumroad calls always go straight to the network).

---

## ✅ Verification checklist (what was tested)

- `index.html` JS: syntax-checked and exercised end-to-end with a headless DOM harness (init, state persistence, daily reset, quest complete/undo, stars & hatch power accounting, 4-stage egg crack + hatch celebration flow, locked Pro egg, Free 3-quest limit, custom quests/rewards, redeem → ticket → parent-gated "used", parent gate math + 1.5 s hold, Pro unlock removing `#ad-banner` from the DOM, Pro deactivation restoring the banner and trimming quests, reset-all keeping Pro, mute toggle, tab switching, Escape-to-close).
- **Gumroad verify flow** tested with a mocked API: request URL/method/body, `success:true` → `dinoquest_pro === "true"` + Pro activated, invalid key message, refunded rejection, offline message, network error message.
- All inline SVG dino + egg artwork rendered to PNG and visually inspected with resvg.
- `manifest.json` validated as JSON; `sw.js` evaluated and exercised for install / activate / same-origin cache / cross-origin passthrough / offline navigation fallback.
- Icons generated at 192, 512 and 180 (apple-touch-icon).
