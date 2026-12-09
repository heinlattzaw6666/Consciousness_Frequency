# သတိအဆင့်မြေပုံ 3D (PWA)

Static web app ဖြစ်ပါတယ်။ Build step မလိုပါ။ `index.html`, `model.js`, `libs/`, `icons/`, `manifest.webmanifest`, `sw.js` ကို ဆာဗာမှာ တင်ရုံပါပဲ။

## Local စမ်းရန်
```
python3 -m http.server 8080
```
`http://localhost:8080` ကိုဖွင့်ပါ။ Service worker က https သို့မဟုတ် localhost မှာပဲ အလုပ်လုပ်ပါတယ်။

## Git
```
git init && git add . && git commit -m "init"
git branch -M main
git remote add origin https://github.com/<you>/<repo>.git
git push -u origin main
```

## Cloudflare Pages
Workers & Pages → Create → Pages → Connect to Git → repo ရွေးပါ။ Framework preset: None၊ Build command: ဗလာ၊ Output directory: `/` (သို့မဟုတ် ဗလာ)။ Deploy ပြီးရင် `https://<project>.pages.dev` ရပါမယ်။

Git မသုံးဘဲ တင်ချင်ရင်: `npx wrangler pages deploy . --project-name=<name>`

## ဖုန်းမှာ App အဖြစ်ထည့်ရန်
- iPhone: Safari ဖွင့်ပြီး Share → Add to Home Screen
- Android: Chrome ဖွင့်ပြီး ⋮ → Install app

## Update တင်ရင်
`sw.js` ထဲက `V="cm3d-v1"` ကို v2၊ v3 စသဖြင့် တိုးပါ။ မတိုးရင် ဖုန်းမှာ cache အဟောင်းပဲ ပေါ်နေနိုင်ပါတယ်။
