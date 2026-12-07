# Subiksha R — Personal Portfolio

A responsive, dark-themed personal portfolio for Subiksha R, a B.Tech Artificial Intelligence and Data Science student. It presents her academic profile, technical skills, internships, project, certifications, and contact links in a lightweight static site.

## Technologies

- HTML5
- CSS3 (responsive layouts, custom illustrations, and reduced-motion support)
- Vanilla JavaScript

The site has no framework, build step, backend, or package installation requirement. Google Fonts are loaded online; system font fallbacks are included.

## Folder structure

```text
Subiksha-Portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── images/
│   └── resume/
│       └── Subiksha_R_Resume.pdf   (add your own resume PDF here)
└── README.md
```

## Run in VS Code

1. Open the `Subiksha-Portfolio` folder in Visual Studio Code.
2. To use Live Server, install the **Live Server** extension if it is not already installed.
3. Right-click `index.html` and choose **Open with Live Server**. The site opens in your browser and refreshes when files are saved.
4. You can also open `index.html` directly in a browser; no server or build command is required.

## Replace or add profile images

The current hero uses a custom CSS illustration and the project card uses inline SVG, so no image files are required. To use a profile image, add it to `assets/images/`, then update the hero markup in `index.html` and its styles in `css/style.css`. Use a locally stored image and descriptive `alt` text.

## Resume PDF

The resume PDF is stored at this relative path:

```text
assets/resume/Subiksha_R_Resume.pdf
```

There is currently no resume download button on the website. If you decide to add one later, link to the path above from `index.html`. Note that static-site assets can still be opened directly by URL when deployed; remove the PDF from `assets/resume/` as well if you do not want it included in the published site.

## Customize personal details

- Edit the text and links in `index.html` to update your introduction, education, internships, project, certifications, and contact information.
- Update colors, typography, spacing, and responsive styles in `css/style.css`.
- Update menu, scroll-reveal, back-to-top, and copyright-year behavior in `js/script.js`.
- The contact form is intentionally not simulated: contact actions use real `mailto:`, `tel:`, LinkedIn, and GitHub links.
- If you change the resume filename or location, update the path in this README and any resume link you add to `index.html`.

## Deploy with GitHub Pages

1. Create a GitHub repository and add the contents of this folder to its root.
2. Push the files to the repository's default branch.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and the `/ (root)` folder, then save.
5. Wait for the Pages deployment to finish and open the URL shown in the Pages settings.

All site assets use relative paths, so the static page can be served from the repository root without a build step.
