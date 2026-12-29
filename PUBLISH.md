# Publish Kiranbandi02 profile (manual steps)

Local package lives at: `/Users/kiranbandi07/Projects/Kiranbandi02`

## 1. GitHub login (required once)

```bash
gh auth refresh -h github.com -s workflow -s user
gh auth status
```

Complete the device flow in the browser when prompted.

- **workflow** scope — push `.github/workflows/snake.yml`
- **user** scope — update profile bio / website / location via API

Then push the snake workflow (file is already in the local clone):

```bash
cd /Users/kiranbandi07/Projects/Kiranbandi02
git add .github/workflows/snake.yml
git commit -m "Add contribution snake workflow"
git push
```

## 2. Create repo and push profile README

```bash
cd /Users/kiranbandi07/Projects/Kiranbandi02
git init -b main
git add README.md assets .github
git commit -m "$(cat <<'EOF'
Add premium GitHub profile README for Kiranbandi02.

Pulse-first landing page with custom synthwave assets, project showcase, stats, and contribution snake workflow.
EOF
)"
gh repo create Kiranbandi02 --public --source=. --remote=origin --push
```

If the repo name is taken (unlikely for profile repo), use:

```bash
gh repo create Kiranbandi02/Kiranbandi02 --public --source=. --remote=origin --push
```

## 3. Update profile sidebar

```bash
gh api -X PATCH user -f name='Kiran Bandi' \
  -f bio='Full-stack · Rails + React · building Pulse for macOS · open to opportunities' \
  -f blog='https://kiranbandi.in' \
  -f location='Bangalore, India'
```

## 4. Pin six repositories (GitHub UI)

Profile → **Customize your pins** → select:

1. `Kiranbandi02` (this profile repo)
2. `pulse`
3. `MRI-to-CT-translation-using-cycle-GAN`
4. `audio-denoising-using-unet`
5. `Chauffeur`
6. `face-recognition-using-LDA-CDLDA`

## 5. Repo descriptions (run after auth)

```bash
gh api -X PATCH repos/Kiranbandi02/pulse \
  -f description='A friendlier Activity Monitor for macOS — live CPU, memory, disk & network in plain English. Menu bar + widgets. MIT.' \
  -f homepage='https://kiranbandi.in/pulse.html'

gh api -X PATCH repos/Kiranbandi02/MRI-to-CT-translation-using-cycle-GAN \
  -f description='CycleGAN-based MRI → CT translation for medical imaging research.'

gh api -X PATCH repos/Kiranbandi02/audio-denoising-using-unet \
  -f description='UNet spectrogram denoising — PyTorch audio noise reduction.'

gh api -X PATCH repos/Kiranbandi02/Chauffeur \
  -f description='Android ride-sharing app with live location, auth and payments.'

gh api -X PATCH repos/Kiranbandi02/face-recognition-using-LDA-CDLDA \
  -f description='Face recognition research comparing LDA and CDLDA (OpenCV + Python).'

gh api -X PATCH repos/Kiranbandi02/to_do \
  -f description='Minimal todo list in Go — CLI practice project.'
```

## 6. Contribution snake

After the first push, open **Actions** on `Kiranbandi02/Kiranbandi02` → run **Generate contribution snake** workflow manually. Snake images appear on the `output` branch within a few minutes.

## 7. Optional cleanup

Archive or set private (if you prefer): `age_calculator`, `Recipe_Book_APP`, `LGMVIP-JAVA`, and tutorial forks (`awesome`, `cpython`, `ML-For-Beginners`, `Data-Science-For-Beginners`, `n8n`).