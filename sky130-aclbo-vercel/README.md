# ACL-BO / SKY130 — AI Analog Circuit Sizing Lab

Static web showcase for our Experiential Learning project: **Active Constraint-Learning Bayesian Optimization (ACL-BO)** for a SkyWater 130nm Two-Stage Miller OTA (Gap 1 solved at nominal `tt`, 27°C, 1.8 V).

## Deploy on Vercel (Zero Build Step!)

### Option 1: GitHub + Vercel (Recommended)
1. Push the contents of this folder to a new GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import that repo.
3. Keep Framework Preset as **Other** (no build command needed) and click **Deploy**.

### Option 2: Vercel CLI
```bash
npx vercel --prod
```

### Offline Presentation Backup
Double-click `index.html` in any modern browser — all datasets (`benchmark_results.json`, `dataset_all.csv`, `good_designs.csv`) and all 6 Python source files are pre-bundled locally, so it works even without Wi-Fi.
