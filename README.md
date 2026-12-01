# Walla

**Your art, on the wall. Voilà!** Free, unlimited art mockups for artists, ready for social media.

Upload a photo of your artwork and answer a few quick questions. Walla then stages your piece in 12 interior spaces, or in a photo of a real room, at the exact sizes Instagram, Stories, Pinterest and Facebook expect.

No account, no paywall and no watermark you didn't add yourself. Everything runs in your browser, and your artwork is never uploaded anywhere.

👉 **Use it online: [empiezaclaro.github.io/walla](https://empiezaclaro.github.io/walla/)**

---

## Features

- **12 ready-made spaces:** modern living room, calm bedroom, dining room, entryway, boho lounge, kids' room, home office, café wall, boutique hotel lounge, white-cube gallery, industrial loft and an artist studio easel.
- **Your own room photos:** add any room photo, drag the artwork onto the wall and match the wall's angle with four corner handles. The art is warped to fit, given a shadow and matched to the room's light.
- **True-to-scale sizing:** enter the real size (for example 8 × 10 in or 50 × 70 cm) and every room is drawn to scale. Pieces hang at gallery height (57 in / 145 cm to the centre), and the app warns you if the photo and the dimensions disagree on orientation.
- **Signature colour:** pick the colour you're known for. It appears as subtle accents (pillows, vases, chairs) and, if you like, as a soft room tone. Your artwork is never tinted, so buyers see its true colours.
- **Styling options:** interior style, wall colour (curated, matched to your art, or any colour), frame (canvas wrap, black, white, oak, walnut, gold), optional mat, and lighting (daylight, golden hour, cozy evening, gallery spotlight).
- **Ready for Etsy shops:** a 4:3, 3000 × 2250 listing-photo size that stays sharp when buyers zoom in. Artwork stays true to colour and true to scale, which helps listings show the item accurately. Etsy asks that your *first* listing photo is a real photo of the piece, so use Walla mockups for the additional photos.
- **Sizes for each platform:** Instagram feed 4:5, square, Stories/Reels/TikTok 9:16, Pinterest 2:3, and Facebook/X/LinkedIn 16:9.
- **Share straight from your phone:** the Share button opens your phone's share sheet (Instagram, Facebook, Pinterest and more). On a computer, Save and Download all are available.
- **Caption builder:** title, artist handle, medium and size, availability and hashtags, with photo credits added automatically.
- **Signature watermark,** if you want one.

## How to use

1. Open the app, either from the link above or by downloading `index.html` and opening it in your browser.
2. Upload your artwork. Crop the photo to the artwork's edges for the best result.
3. Answer the questions. The live preview updates as you go.
4. Hit **Create my mockups**, then Share or Save.

### Where to find free room photos

- [Library of Congress: Free to Use](https://www.loc.gov/free-to-use/). Historic images. Check each item's rights and credit "Library of Congress, Prints & Photographs Division". The app has a one-tap button for this credit.
- [Unsplash](https://unsplash.com) and [Pexels](https://www.pexels.com). Free for commercial use under their licenses.

Straight-on photos of a fairly empty wall work best.

---

## For developers

The whole app is a **single file, `index.html`**: plain HTML, CSS and JavaScript, with no build step, no dependencies and no server.

```
index.html   ← everything: UI, room drawing engine, compositing, export
README.md
LICENSE
```

### Run it locally

Open `index.html` in a browser. To test phone sharing on your local network, serve the folder with any static server, for example:

```powershell
npx serve .
```

### How it works

- **Rooms are drawn with the Canvas 2D API**, not stock photos, so they scale to any output size. Each room is an entry in the `SCENES` array. Its `draw()` paints the wall and floor, then returns the art's placement `box` and an `fg()` that paints the furniture in front of the wall.
- **Scale:** every room uses `1 unit = 3.5 cm` (`CM_U`). The unit size `u` comes from `U(W, H)`, so a 60-unit sofa is about 210 cm wide.
- **Art compositing:** `drawArt()` adds the frame, mat, shadow and glass glare. `applyLight()` adds the lighting mood. `applyTone()` applies the signature colour tone to everything except the artwork.
- **Room photos:** `renderPhotoScene()` warps the framed art into the four-corner shape the user drags (`squareToQuad()` + `drawWarped()`, a homography drawn as small triangles).

### Add a new room

Add an object to `SCENES`:

```js
{id:'patio', name:'Garden patio', cat:'home', wall:'#e9e1d4', draw(c,W,H,o){
  const u=U(W,H), fY=H*.78, cx=W/2, p=o.pal;     // fY = where the floor starts
  wall(c,W,H,fY,o.wall); woodFloor(c,W,H,fY,p.floor,u);
  return {box:{floor:fY, cx, top:H*.07, bottom:fY-30*u, maxW:50*u},
          fg(art){ /* draw furniture here; use o.sig for the signature colour */ }};
}}
```

Reuse the furniture helpers (`sofa`, `plant`, `tableLamp`, `bench`, …), or write your own with `R`, `RR`, `E`, `poly`, `LG` and `RG`.

### Ideas & roadmap

- [ ] Artist profile that remembers settings and room photos
- [ ] Instagram carousel export pack
- [ ] Several artworks at once (series and collection drops)
- [ ] More rooms and seasonal sets
- [ ] **Buyer preview link:** the buyer photographs their own wall with a sheet of printer paper taped to it as a size reference, and sees the piece at its true size

Contributions welcome: open an issue or a pull request.

## License

[MIT](LICENSE). Free to use, modify and share, including commercially.
