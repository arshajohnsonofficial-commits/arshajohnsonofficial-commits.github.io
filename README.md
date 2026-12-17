# Arsha Johnson — GitHub Portfolio Package

This folder contains everything needed for your GitHub cybersecurity portfolio:

1. **`PROFILE_README.md`** — Your GitHub Profile README (displayed on `https://github.com/arshajohnsonofficial-commits`).
2. **`index.html` + `style.css`** — A dark-themed GitHub Pages portfolio website (for `https://arshajohnsonofficial-commits.github.io`).

---

## How to Publish Your GitHub Profile README

1. On GitHub, create a **new public repository** named **`arshajohnsonofficial-commits`** (exact match to your username).
2. Add a `README.md` file in that repository and paste the contents of `PROFILE_README.md`.
3. Commit it — GitHub will automatically display it at the top of your profile page.

---

## How to Publish Your GitHub Pages Portfolio Site

1. On GitHub, create a **new public repository** named **`arshajohnsonofficial-commits.github.io`**.
2. Push `index.html` and `style.css` from this `github_portfolio/` folder:
   ```powershell
   cd "c:\Users\Arsha\Desktop\Fake Login Detector\github_portfolio"
   & "D:\Git\cmd\git.exe" init
   & "D:\Git\cmd\git.exe" branch -M main
   & "D:\Git\cmd\git.exe" add index.html style.css
   & "D:\Git\cmd\git.exe" commit -m "Initial commit: Cybersecurity Portfolio"
   & "D:\Git\cmd\git.exe" remote add origin https://github.com/arshajohnsonofficial-commits/arshajohnsonofficial-commits.github.io.git
   & "D:\Git\cmd\git.exe" push -u origin main
   ```
3. Wait 1–2 minutes and visit `https://arshajohnsonofficial-commits.github.io`.
