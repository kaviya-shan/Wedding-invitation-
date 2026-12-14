# Cinematic Wedding Invitation

## Upload to GitHub Pages
1. Extract this ZIP file.
2. In your GitHub repository choose **Add file → Upload files**.
3. Upload `index.html`, `README.md`, and the `assets` folder. Keep `index.html` at the repository root.
4. Commit changes.
5. Open **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
6. Wait for GitHub Pages to publish your site. The address will look like `https://YOUR-USERNAME.github.io/our-wedding-invitation/`.

## Personalize
Open `index.html` and edit the `WEDDING` object near the bottom: bride, groom, dateText, venue, address, mapSearch, and email. Change the event times and story text in the page too. Replace the sample gallery image URLs with your own image URLs or files.

## Music
Add an MP3 you have permission to use named `wedding-music.mp3` inside the `assets` folder. Visitors must tap the Music button before playback because browsers restrict autoplay.

## RSVP
The included RSVP form opens the visitor's email app. Replace `YOUR-EMAIL@example.com` in the WEDDING object with the email address that should receive replies. For automatic online collection, connect a form service such as Formspree and update the form submission code.
