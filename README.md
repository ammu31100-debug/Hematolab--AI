# HematoLab AI

An educational hematology laboratory web app built with HTML, CSS and JavaScript.

## Features
- Patient details and CBC data entry
- Basic rule-based haemoglobin and red-cell index pattern screening
- WBC and platelet count screening prompts
- WBC differential entry and percentage-total check
- Peripheral smear and additional test fields
- CBC chart
- Image OCR using Tesseract.js
- PDF report export
- Local browser report history
- Basic Progressive Web App manifest

## Files
- `index.html` – application structure
- `style.css` – responsive design
- `script.js` – analysis, OCR, chart, history and PDF logic
- `manifest.json` – PWA metadata
- `README.md` – project information

## Run locally
Open `index.html` in a modern browser with an internet connection. CDN libraries are used for Chart.js, Tesseract.js and jsPDF.

## Deploy with Netlify
1. Upload all project files to the root of a GitHub repository.
2. In Netlify, choose **Add new site → Import an existing project**.
3. Connect GitHub and select this repository.
4. Build command: leave blank.
5. Publish directory: `.` (repository root).
6. Deploy the site.

## Important limitations
This is a student/educational prototype. The interpretation is rule-based and is not a trained AI model, validated diagnostic device, or substitute for a laboratory information system. Reference intervals vary by age, sex, pregnancy, method and laboratory. Do not use it for patient diagnosis or treatment decisions. OCR can misread numbers; verify every extracted result. Patient data saved in history remains in local browser storage on the device.
