# MERSI School — Static Website Project

An original, responsive, six-page school website created with plain HTML and CSS.

## Pages

- `index.html` — Home (includes the required student details at the bottom)
- `about.html` — About MERSI
- `academics.html` — Academic learning areas
- `admissions.html` — Admissions overview
- `student-life.html` — Student life
- `contact.html` — Contact guidance

## Folder structure

```text
mersi-school-website/
├── index.html
├── about.html
├── academics.html
├── admissions.html
├── student-life.html
├── contact.html
├── css/
│   └── style.css
└── assets/
    ├── favicon.svg
    └── learning-illustration.svg
```

## Important: personalise before publishing

Open `index.html` and replace the three placeholders in the footer with your actual:

- Full name
- Student ID
- Section

Also review the school details and update any information needed to match your teacher's instructions. The admissions and contact pages deliberately avoid inventing official dates, fees, addresses, phone numbers, or email addresses. Add only verified information.

## Preview on your computer

1. Extract the ZIP file (if using the ZIP download).
2. Open the `mersi-school-website` folder.
3. Double-click `index.html` to open the homepage in a browser.
4. Test every navigation link and check the site on a narrow/mobile browser window.

## Free hosting choice: Netlify

Netlify currently offers a free plan and supports deploying a static website by uploading the project folder.

1. Create or sign in to a Netlify account: https://app.netlify.com/
2. Open the manual deploy page: https://app.netlify.com/drop
3. Drag the extracted `mersi-school-website` folder onto the upload area (or follow the page's upload prompt).
4. Wait for Netlify to finish publishing. It will provide a public website URL ending in `netlify.app`.
5. Open that URL in a new browser tab. Test the homepage and all five other pages.
6. Submit that working public URL to your class representative.

Keep the folder and your Netlify account so you can update the site if needed. Do not submit the local file path or the ZIP download link as your website URL.

## Notes

- All pages link to the same stylesheet using the relative path `css/style.css`.
- The visual illustration and favicon are stored locally in `assets/`.
- This is a static HTML/CSS project. It has no database or server-side form processing.
