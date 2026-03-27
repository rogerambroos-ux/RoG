# Realm of Godmode website

This package contains a one-page guild website for RoG, short for Realm of Godmode.

## Structure

rog-guild-site/
- index.html
- styles.css
- images/
  - rog-guardians.png
  - rog-mage.png

## Preview locally on Mac

Option 1:
Open `index.html` in your browser.

Option 2:
Use Visual Studio Code with the Live Server extension.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `rog-guild-site`
2. Upload all files from this folder to the root of that repository
3. Go to Settings > Pages
4. Under Build and deployment, choose:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /root
5. Save

After a short while, GitHub will publish the site on a public URL.

## Notes

- The website is fully static
- No build tools needed
- Images are already included
