# For My Azhagiye — birthday website

## Open it
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, or Firefox.
3. Enter PIN `1712` on the second page.

## Replace the photos
All image placeholders are in `assets/images/`. Replace each placeholder file with your real photo.
Keep the exact filename and extension if possible. For example, replace `blr_01.svg` with your photo and update the `src` in `script.js` if you use a different extension.
The filename prefixes identify the chapter:
- `blr_` first Bengaluru outings (4)
- `birthday_` first birthday together (4)
- `saree_` first saree moment (4)
- `nandi_` Nandi Hills bike trip (6)
- `daredevil_` funny daredevil period (2)
- `april_` April Chennai chapter (10)
- `may_` college guest speech (2)
- `may_more_` temples, shopping, mango festival, sticker (8)
- `requested_` requested photo (1)
- `june_` June promotion and Pondicherry (10)
- `july_` July Chennai and food dates (10)
- `august_` August memories (10)
- `october_` October birthday and Mysore (10)
- `november_` November new beginnings (5)
- `december_` December memories (4)
- `final_photos_` finest and craziest moments (10)

The image gallery uses `object-fit: contain`, so the entire photo remains visible without cropping. The caption is shown only after a photo is clicked, inside the pop-up.

## Replace the videos
Put your video files inside `assets/videos/` using these exact names:
- `birthday_video.mp4`
- `nandi_hills.mp4`
- `april_chennai.mp4`
- `the_walk_away.mp4`
- `june_pondicherry.mp4`
- `august_memories.mp4`
- `october_birthday.mp4`
- `all_time_angel_dance.mp4`
- `gift_glimpse.mp4`

MP4 (H.264) is recommended for browser compatibility. If a video is not present, the page shows a helpful placeholder instead.

## Personalise
- Change the PIN in `script.js` by finding `pin==='1712'`.
- Edit each chapter's title, subtitle, caption, photo count, and video filename in the `chapters` array near the top of `script.js`.
- The final birthday message is in `index.html`.
- The secret heart on the prank page is intentionally faint and tucked near the bottom-right corner. You can adjust `.hidden-heart` in `styles.css` if you want it easier or harder to find.

## Notes
This is a static website; no server or database is needed. For sharing online, upload the extracted folder to a static host such as GitHub Pages or Netlify. Keep the folder structure intact.


## Latest update
Every memory chapter now has a Previous button. The first chapter's Previous button returns to the memories introduction. A final “Thank you, hehe!” page with one replaceable photo appears after the last photo chapter. Replace `assets/images/thankyou_01.svg` with your own photo (or update its image filename in `script.js`).
