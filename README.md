# Landing Page — New Client (Warm Cream + Blend build)

Light **warm cream** mentor landing page. **Photo-blend technique**: photos ka plain background page ke cream background mein ghul jaata hai (gradient mask se edges fade) — **koi cutout, koi box nahi** (Asma jaisa, light theme mein). Copy + funnel + Meta CAPI tracking = **Asma v8.1 engine (1:1 ported)**.

## 📁 Files
```
landing/
├── index.html   ← landing page (cream + blend design + tracking engine)
├── Code.gs       ← Google Apps Script backend (Meta CAPI) — placeholder secrets
├── assets/
│   ├── hero.jpg   (hero — navy blazer woman, cream wall)
│   ├── learn.jpg  (learn — dark blazer + tablet)
│   ├── about.jpg  (about — beige, arms crossed)
│   └── alt1/alt2.jpg, cut-*.png  (spare)
└── README.md
```
> **Photo swap:** kisi bhi photo ko `assets/hero.jpg` / `learn.jpg` / `about.jpg` se replace karo — blend automatic apply hoga. Best blend ke liye photo ka background **plain + light** ho. Agar **ek hi consistent aurat** chahiye (abhi 3 alag hain), to ek person ki 3 photos do, main swap kar dunga.

## ✍️ Placeholders bharne hain
- `[Your Name]` / `[Your Brand]` → find-replace (index.html + Code.gs)
- `YOUR_PIXEL_ID_HERE` → Meta Pixel ID (index.html 2 jagah + Code.gs)
- `YOUR_GAS_ENDPOINT_HERE` → Apps Script Web App URL (index.html `CFG.GAS_URL`)
- `91XXXXXXXXXX` → WhatsApp number (index.html `CFG.WA_URL` + Code.gs `OWNER_PHONE`)
- `YOUR_CAPI_ACCESS_TOKEN_HERE` → CAPI token (Code.gs `setupSecrets()`)

## 🔴 Client se chahiye
1. Meta Pixel ID  2. CAPI Access Token  3. WhatsApp number  4. Google account → GAS Web App URL  5. *(optional)* Test Event Code
+ asli naam, testimonials, prices

## 🚀 Setup
1. sheets.new → Extensions → Apps Script → `Code.gs` paste → `setupSecrets()` bharo + Run → Deploy → Web app (Execute: Me, Access: Anyone) → URL.
2. index.html me `CFG.GAS_URL`, `CFG.WA_URL`, Pixel ID, `[Your Name]` bharo.
3. Host: app.netlify.com/drop pe `landing` folder drag-drop.
4. Tagger: Web App URL + `?action=tagger` → phone bookmark.
