# AMG Tutorial

Interactive 12-slide keynote presentation deck presented by **Guruprasath A M**.

## Folder Structure

```text
amg_tutorial/
├── index.html                        # Entry point for GitHub Pages (identical to amg_tutorial.html)
├── amg_tutorial.html                 # Main presentation deck
├── assets/
│   ├── amg_ai_explainer.mp4          # Slide 5 featured video (1080p H.264, ~18.4 MB)
│   └── amg_ai_explainer_poster.jpg   # Slide 5 preview thumbnail
└── README.md
```

> All QR codes and the Slide 4 comparison photograph are embedded directly inside the HTML files. Keep the `assets/` folder next to `index.html` and `amg_tutorial.html` so Slide 5's video loads cleanly on GitHub Pages.

## Push to GitHub

Open a terminal inside this folder and run:

```bash
git init
git add .
git commit -m "Publish AMG Tutorial presentation deck"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## Enable GitHub Pages

1. Open your repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then click **Save**.
5. Your live deck will appear at `https://<your-username>.github.io/<your-repo>/`.
