# Wedding site – setup

1. Copy this whole `martashaneilwedding` folder into the root of your GitHub Pages repo, commit and push.
   It goes live at shaneiln.com/martashaneilwedding/
2. **Change the password** (starter password is `ChangeMe2027`):
   - Open any page in your browser, press F12, open the Console, and run:
     `crypto.subtle.digest("SHA-256",new TextEncoder().encode("YOURPASSWORD")).then(b=>console.log([...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,"0")).join("")))`
   - Paste the result over the long hash after `const HASH=` in `details/password.js`.
3. **RSVP form:** create a free form at formspree.io, then replace `YOUR_FORM_ID` in `rsvp/index.html` with your form ID.
4. Replace every highlighted TBC (class `todo`) in `details/index.html` and `rsvp/index.html`.
5. **Fonts:** Le Jour Serif for headings and TT Norms for everything else. The web font files are already in the `fonts` folder.
6. Fonts: Le Jour Serif (headings) and TT Norms (everything else), files in `fonts/`. Colours live in the `:root` block at the top of `style.css`: beige #F5E1C1 (Pantone P 17-1 C, background), royal blue #1E4CA1 (P 102-8 C, text), burgundy #742429 (P 50-16 C, buttons, illustrations and accents). The splash artwork (`images/artwork.webp`) is not used on the splash page now.

Note: the details password is a soft gate. The content is still in the page source, so keep anything sensitive off it.
To remove the site later: delete this folder, commit, push.
