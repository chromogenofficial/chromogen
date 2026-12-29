<!-- Source of truth for the README of the PUBLIC download repo github.com/chromogenofficial/chromogen.
     Publish it (from the Windows PC, gh is logged in as chromogenofficial) with:
       SHA=$(gh api repos/chromogenofficial/chromogen/contents/README.md --jq .sha)
       gh api -X PUT repos/chromogenofficial/chromogen/contents/README.md -f message="README: <what changed>" -f content="$(base64 -w0 docs/public-readme.md)" -f sha="$SHA" -f branch=main
     Public copy: the strip list at the top of CHANGELOG.md applies. Describe only features that are in the
     release customers can download today (docs/release-process.md step 7). -->
# Chromogen

**Develop your photos like film.** Chromogen is a standalone photo editor for Windows and macOS built around film emulation.

Website: https://chromogen.app · What's new: https://chromogen.app/changelog · Contact: halide@chromogen.app

This repository carries the release downloads.

## What it is

Instead of dropping a preset on a finished JPEG, Chromogen develops the photo the way film does: 13 film stocks measured from real film, a response that changes with exposure, push and pull development, grain modeled as optical density, linear-light halation and a zone-system darkroom with brush, gradient, radial and luma masks. Around the darkroom sits the rest of a photographer's workflow, from moodboard to print, in the same application. Edits live in a small sidecar file beside each photo; originals are never touched. One licence works on both platforms.

## Download

| Platform | Download | Requirements |
|---|---|---|
| Windows 10 / 11 (64-bit) | [ChromogenSetup.exe](https://github.com/chromogenofficial/chromogen/releases/latest/download/ChromogenSetup.exe) | 8 GB RAM (16 GB for RAW and batch work), about 2 GB of disk |
| macOS 11 or later, Apple Silicon (M1 to M4) | [Chromogen-AppleSilicon.dmg](https://github.com/chromogenofficial/chromogen/releases/download/mac-latest/Chromogen-AppleSilicon.dmg) | 8 GB RAM (16 GB for RAW and batch work), about 2 GB of disk |
| macOS 11 or later, Intel | [Chromogen.dmg](https://github.com/chromogenofficial/chromogen/releases/download/mac-latest/Chromogen.dmg) | 8 GB RAM (16 GB for RAW and batch work), about 2 GB of disk |

The macOS builds are notarized by Apple. Install notes: https://chromogen.app/download. Current version numbers and release notes: https://chromogen.app/changelog

## The film stocks

Aureon 100 (vivid fine-grain negative) · Azura 100 (precise cool slide) · Solia 200 (golden warm scan) · Cira 200 (easy consumer scan) · Meridian 250 (daylight cine) · Viridia 250 (vivid daylight cine) · Verel 400 (soft pastel negative) · Sevra 400 (gentle portrait negative) · Aurex 400 (versatile consumer negative) · Vesper 400 (classic consumer negative) · Argent 400 (true-black mono negative) · Nocta 500T (tungsten cine negative) · Prisma (crisp digital slide look). 36 looks in all.

Every stock is measured from a reference target shot on real film and read on lab scanners, then rebuilt as a characteristic curve and dye-layer colour: https://chromogen.app/accuracy

## The rest of the workflow

- **References** keeps the pictures, fonts, video, sound and documents you collect for ideas, with folders, tags, stars and smart folders, and **Save to Chromogen**, a browser plugin for Chrome and Edge, saves pictures from web pages. **Moodboard** lays them out before a shoot, tidied in one click and exported as an image or a PDF.
- **Copy from card** brings a camera card's new photos in, checked and filed by day, month or one folder.
- **Library** that uses your existing folders as the catalog: a Pick room for culling, with close-up focus checks and up to four photos side by side, **Even out**, which gives every photo in a scene the same light, **Match lighting**, which gives the selected photos the light of one photo, star ratings, filters and smart views, collections shown as covers, an Organize tool that re-files photos by date, camera or rating, **Convert** to JPEG, PNG, TIFF or WebP, copy-and-paste of an edit onto one or many selected photos, and **Locked**, a password-locked, encrypted place for photos you want to keep private; folders of thousands of photos import without freezing or filling the computer's memory, with previews prepared in the background or only as you browse, and a folder you have opened before opens at once. Photo info types a photo's title, caption, keywords, creator, copyright and place, saved beside the photo and carried into exports; photos on a drive that is not connected stay in the Library as Offline and come back when it is. A Calendar keeps shoots, call sheets and a per-day edit meter; Send to hands a photo to Capture One, Lightroom or Photoshop.
- **Auto Develop** meters exposure and balance for you; the Roll pass applies one consistent treatment across a whole shoot.
- **Retouch** workspace that finds the faces in a photo on its own, with a Face card by part (skin with Blemishes and Eye bags, outline, eyes, nose, mouth), makeup (eyeliner and lashes, Eyebrow Styles, Lip Makeup), a **Hair** card that removes stray hairs (around the hair, over the face and body, across the hair, or picked by hand), and a Cleanup card with **Fix dust**, **Reduce reflections** for photos taken through glass, and a Heal tool with Heal, Clone and **Remove**: brush over a thing, or click an object, and the gap fills from the photo itself, with nothing leaving your computer.
- **AI Denoise** takes high-ISO noise out of RAW photos with Chromogen's own AI model, on your computer, before the film look and its grain. **Lens Sharpen** puts back the detail the lens and the sensor softened, before the film goes on; six grain types, with the colour stocks carrying the grain a lab scanner reads from real film, and **Colour separation**, which sets how far apart a colour stock's colours sit: further apart without clipping, or closer together for a softer, more muted palette.
- **Lens** puts the photo through a lens picked by its picture: Anamorphic, Swirl, Shapes (bubbles, hearts, stars or rings), Modern, Fisheye, Tilt-Shift or Vintage, with focus on the subject or on a point and a blur that follows the distances in the photo.
- **Motion Blur** (linear, zoom, spin) with its own apply area, and **Lab Scan film frames** from real lab-scanned 35 mm negatives.
- **Creative effects**: VHS for still photos, Thermal false colour, Stamp Cutout, A4 Hand-Cut (the photo printed on thin A4 paper cut into strips), Star Filter rays and a Streak Filter's long anamorphic streak from the photo's own lights, Prism Filter (soft ghost copies of the scene, as through a prism held in front of the lens), Crystal Filter (the photo seen through a piece of cut glass, in six cuts you turn and move right on the photo), Mist Filter (the glow of a Black Mist and other diffusion filters), Subject Glow (the subject as glowing light in a night scene), Textured Glass (ribbed or frosted glass over the photo or behind the subject), Petal Lens (every light around one sharp place a petal), Relight (lamps and bars of light added to a photo already taken, placed by a dot and a depth, lighting faces and surfaces by their shape, with a tint for the room and a light for the backdrop), Super 8 (the look of a scanned small-gauge film frame, with five film looks and an Overscan view), and light leaks rebuilt from real scans.
- **Variations** deals nine takes of your photo in a grid: click one and eight more are dealt, with the film, develop, finish, effects and tone each lockable (the effects start off). Crop with nine grid overlays, from Thirds to the Golden spiral, and straighten with guides or **Auto straighten**, which levels a tilted horizon and stands leaning walls upright. **Text behind the subject**, text on an arc, a wave, a circle or along a drawn shape or line, layer groups and smart guides, with 17 blend modes, Fill and Knockout for text, and a **Draw** tool for marks on the photo.
- **Match look**: your photo beside a reference, with up to twelve at hand and a zoom on each, with histograms, scopes, a tone map, a colour cube and a Difference score. **Match** moves it toward a reference's contrast, colour and brightness, keeps faces' own skin tone, and matches several selected photos at once.
- **Colour** built around a live colour map of the photo you can drag colours on, with one tool at a time: Grade (three-way wheels with lift, gamma and gain, Blending and Balance), Mix (a colour mixer with a precise brightness range), Curves (Hue vs Hue, Hue vs Sat, Hue vs Luma, Luma vs Sat and Sat vs Sat, drawn in the colours they make), Skin (pick, shift, even out and protect the skin of the person in the photo) and Primaries (move the red, green and blue every colour is built from), plus Colour Unify and a **Colour card** match to a photographed 24-patch ColorChecker that can be saved as a profile for each camera, alongside live waveform, parade and vectorscope displays and automatic lens correction.
- **Motion** makes a video out of photos, video clips, text and music, from fourteen templates, and exports an MP4.
- **Instagram** is a place to design a post on the phone: up to 20 slides, each with its own layout and words, and stories from the same post.
- **Design** tools for the finished image: an editorial text designer, carousels (one runs the photos as a strip of instant-film prints), split panels, contact sheets, Editorial magazine and photo-book layouts, photo calendars and instant film prints. **Saved layouts, mockups and posts**: save what you make with a name, open it again later, and delete one or all with Undo.
- **Mockups and books**: the photo drops into device, frame, poster, book, billboard and CD scenes for previews, a photo scene can keep the whole scene inside a 16:9, 1:1 or 4:5 frame, and Book Studio lays out an editable photo book for print. One **Send to** menu on every page that makes something adds the piece to your Library or a book page, or opens it in Mockups or Instagram.
- **Export** with ICC colour management (sRGB, Adobe RGB, Display P3, ProPhoto), print sizes, test strips, soft proofing and a watermark in one of six text looks or your own logo; Keep photo info carries the photo's title, caption, keywords, creator, copyright and rating into the export, and **HDR** export makes JPEGs whose highlights glow on HDR screens while every other screen shows your edit unchanged. The Export page exports your layouts, mockups and posts with your photos in one run. Develops render on the graphics card.

## Formats and integrations

- 16-bit RAW from the major camera makers, JPEG and TIFF; RAW is developed scene-linear with highlight reconstruction
- Non-destructive editing: a small sidecar file beside each photo, originals untouched
- Lightroom Classic and Capture One: set Chromogen as an external editor; Save & Return writes the developed file straight back
- Presets are shown on your own photo and import as native looks: .xmp, .lrtemplate, .costyle, ICC profiles and .cube LUTs
- Photos are processed on your computer and are not uploaded

## Trial and pricing

Free 4-day trial with the real app: full RAW developing, all 13 stocks and 36 looks, exports up to 2048 px, no credit card. On Windows the exports are clean; on macOS premium stocks and looks carry a trial mark. Then $29 a month, $228 a year, or $498 once (lifetime, every future update included). One license activates both the Windows and the macOS app, on one computer at a time.

## Support

Questions, bug reports and feature requests: halide@chromogen.app. Requests go straight to the person who writes the code.
