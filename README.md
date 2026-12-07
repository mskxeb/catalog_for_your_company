# Company Catalog Website

A catalog website any company can use to show its items. Works in English, Urdu and Pashto (with right-to-left layout).

Files: index.html, catalog.json, manifest.json, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png

## For each new client
1. Create a new GitHub repository (Public) and upload ALL the files above.
2. Settings > Pages > Deploy from a branch > main > / (root) > Save.
3. The site link is https://USERNAME.github.io/REPO-NAME/

## Set up the company (no coding)
1. Open the site link and add #admin at the end, or click "Admin" in the footer.
2. Log in. Default password: admin123 (change it in Company & settings).
3. Fill in company name, tagline, about, contact numbers, colours, logo, languages and categories.
4. Add items with photos in the Items tab.
5. Click "Download catalog.json".
6. In GitHub: Add file > Upload files > drop catalog.json > Commit changes.
7. After about a minute, everyone who opens the link sees the update.

## Notes
- Changes are saved in your browser until you upload catalog.json. Use "Reset to published" to discard them.
- To rename the Android app, edit "name" and "short_name" in manifest.json before building the APK.
- Keep catalog.json under about 18 MB (the admin panel shows the size).
- If you forget the admin password, edit "adminPassword" inside catalog.json on GitHub.
