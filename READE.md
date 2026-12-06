# SHIFAYAH — Freelance Portfolio

A responsive, single-page portfolio website for web development, UI/UX, graphic design, AI/ML, and data analytics.

## Project structure

```text
shifayah-portfolio-github/
├── index.html
├── README.md
└── .gitignore
```

## Run locally in Visual Studio Code

1. Extract the ZIP file.
2. Open Visual Studio Code.
3. Select **File → Open Folder**.
4. Choose the extracted `shifayah-portfolio-github` folder.
5. Open `index.html`.
6. Install the **Live Server** extension if you do not already have it.
7. Right-click `index.html` and select **Open with Live Server**.

You can also open `index.html` directly in a browser. Live Server is more convenient while editing.

## Before publishing

Open `index.html` and update these items with your real details:

- Email address: search for `hello@shifayah.design` and replace it with the email address where you want enquiries sent.
- Social profiles: replace the placeholder GitHub, Instagram, and LinkedIn URLs with your profile URLs.
- Profile and project images: replace the sample image URLs with your own images if desired.
- Project descriptions and internship details: verify that all displayed information is accurate.

The site currently uses Tailwind CSS, Google Fonts, and Lucide icons through CDN links. An internet connection is needed for those external resources to load.

## Publish to GitHub

### Option A — Upload using the GitHub website

1. Sign in to GitHub.
2. Click **New repository**.
3. Enter a repository name, for example `shifayah-portfolio`.
4. Choose **Public** if you want the portfolio source to be publicly visible.
5. Click **Create repository**.
6. In the new repository, choose **Add file → Upload files**.
7. Upload `index.html`, `README.md`, and `.gitignore` from this folder.
8. Click **Commit changes**.

### Option B — Push from the VS Code terminal

Open the project folder in VS Code, then open **Terminal → New Terminal** and run:

```bash
git init
git add .
git commit -m "Add SHIFAYAH portfolio website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/shifayah-portfolio.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. Create the empty repository on GitHub first. If Git asks you to sign in, complete the GitHub authentication prompt.

## Publish the website with GitHub Pages

1. Open your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Click **Save**.
6. Wait for GitHub Pages to publish. The website URL will appear in the Pages section, usually:
   `https://YOUR-USERNAME.github.io/shifayah-portfolio/`

Because the entry file is named `index.html` and is in the repository root, GitHub Pages can serve it directly.

## Notes

- This is a static frontend portfolio; it does not require Python, Node.js, or a database.
- The enquiry form prepares an email using the visitor's email application. It does not store submissions in a database or send them automatically.
