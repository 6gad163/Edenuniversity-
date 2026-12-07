# Eden University — Student Portal

A responsive static web application for the **Eden University Student Portal**, featuring student authentication, the official Eden University crest hardcoded directly into the HTML source code, tuition fee status, and official examination results.

## Login Credentials

- **User ID**: `2024010153`
- **Password**: `Mafuku`

## Repository Structure

```text
├── index.html      # Main HTML markup with embedded Base64 Eden University logo
├── style.css       # Responsive styling, logo sizing & print rules
├── script.js       # Authentication logic & session handling
├── logo.png        # Standalone copy of the Eden University crest
├── vercel.json     # Clean routing configuration for Vercel deployment
├── .gitignore      # Standard ignore rules for OS/editor files
└── README.md       # Project documentation
```

## Deployment

### GitHub Pages
1. Upload all files in this folder to the root of your GitHub repository.
2. Go to **Settings > Pages**, select the `main` branch and `/ (root)` folder, and click **Save**.

### Vercel / Netlify
1. Import your GitHub repository into Vercel or Netlify.
2. Leave the build command blank (static site) and deploy directly from the root directory.
