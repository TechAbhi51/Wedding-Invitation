# Arti weds Manish - Digital Wedding Invitation

Static website (sirf HTML + JS). Koi server ya build ki zarurat nahi.

## Files
- `index.html`  : poora design aur animation
- `config.js`   : naam, date, time, venue, phone yahin badlo
- `couple.jpg`  : couple ki photo (naya photo dalna ho to isi naam se replace karo)
- `.nojekyll`   : GitHub Pages ko batata hai ki files jaisi hain waisi dikhao

## GitHub Pages par deploy
1. github.com par New repository banao (Public), naam jaise `wedding-invite`
2. Is folder ki saari files (index.html, config.js, couple.jpg, .nojekyll, README.md) upload karo
3. Settings -> Pages -> Source: Deploy from a branch -> Branch: `main` / `(root)` -> Save
4. 1-2 minute baad link: `https://<username>.github.io/wedding-invite/`
