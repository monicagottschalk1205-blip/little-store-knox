# The Little Store on Knox: website

Static one-page site for The Little Store on Knox (2107 Knox St, North Kansas City, MO). Plain HTML, CSS and a little JavaScript. No build step, no dependencies. Open `index.html` in a browser, or serve the folder with any static host.

## Files
- `index.html`: the whole site (markup, styles and scripts in one file)
- `photos/`: all images. Keep the filenames the same when swapping a photo and nothing else needs to change.
- `robots.txt` and the `noindex` meta tag keep the draft out of search engines. Remove both before it goes live for real.

## Where to tweak things
- **Menu and prices:** the `#menu` section. Prices came from photographed shop menus, so confirm them with the shop.
- **Hours, phone and address:** the hero, the `#visit` section and the footer. The "Open now" line in the hero uses 8 am to 2 pm Central time, set in the small script at the bottom of the file.
- **Reviews:** the `#reviews` section. Each review is one `<figure class="q">`. The slideshow timing comes from word count, and the counter updates itself.
- **Instagram carousel:** the `#photos` section. Each photo appears twice in the track (the second set is `aria-hidden`), which makes the loop seamless. Add or remove photos in both sets.
- **Hero photos:** the `.sc` blocks at the top of the page. Their positions are in the CSS (`.sc.a` through `.sc.j`).
- **Colors and fonts:** CSS variables at the top of the `<style>` block (`--cream`, `--green`, `--green-d`, and so on). Fonts are Fraunces and DM Sans from Google Fonts.

## Notes
- Photos come from the shop's own Instagram and from photos taken in the shop. The "From the neighbors" reviews are Google reviews.
- The logo files in `photos/` were traced from a low-resolution source. A clean vector from the shop would be better if they have one.
