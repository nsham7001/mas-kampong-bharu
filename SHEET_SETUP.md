# Google Sheet Setup Guide
### For MAS Kampong Bharu Website

This guide walks you through creating your Google Sheet CMS from scratch, filling it with your content, and connecting it to your website.

---

## Step 1: Create the Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com)
2. Click the **"+"** button to create a new blank spreadsheet
3. Click **"Untitled spreadsheet"** at the top and rename it to:
   `MAS Kampong Bharu — Website Content`

---

## Step 2: Create the Four Tabs

Your Sheet needs **exactly four tabs** with these names. The names must be typed exactly as shown (case-sensitive).

**To create a tab:**
- Click the **"+"** icon at the bottom left of the sheet
- Double-click the new tab name and rename it

Create these four tabs:
1. `site_config`
2. `services`
3. `team`
4. `gallery`

> ⚠️ If the tab names are spelled differently (e.g. `Site_Config` or `service`), the website won't be able to read them.

---

## Step 3: Set Up Each Tab with Column Headers

Click each tab and add the headers exactly as shown below.

---

### Tab 1: `site_config`

This tab controls the site-wide settings — your business name, hero photo, contact details, social links, and the announcement bar.

**Column headers (Row 1):**
```
key | value_en | value_bm
```

**Complete list of rows to fill in:**

| key | value_en | value_bm |
|-----|----------|----------|
| business_name | MAS Kampong Bharu | MAS Kampong Bharu |
| hero_photo_url | https://drive.google.com/uc?export=view&id=YOUR_PHOTO_ID | https://drive.google.com/uc?export=view&id=YOUR_PHOTO_ID |
| about_photo_url | https://drive.google.com/uc?export=view&id=YOUR_PHOTO_ID | https://drive.google.com/uc?export=view&id=YOUR_PHOTO_ID |
| about | Established in 1899 under a royal land grant from the Sultan of Selangor, Kampong Bharu is the only traditional Malay village still standing inside a major city. | Ditubuhkan pada tahun 1899 di bawah geran tanah diraja dari Sultan Selangor, Kampong Bharu adalah satu-satunya kampung Melayu tradisional yang masih berdiri di dalam bandar besar. |
| about_2 | While skyscrapers rose around it, Kampong Bharu held its ground. Wooden stilt houses, coconut palms, morning food stalls — they are all still here. | Walaupun pencakar langit tumbuh di sekelilingnya, Kampong Bharu tetap bertahan. Rumah banglo kayu, pokok kelapa, gerai makanan pagi — semuanya masih ada di sini. |
| announcement | 🕌 Free Heritage Walk every Tuesday, Thursday & Sunday — 9AM at Kelab Sultan Sulaiman | 🕌 Jalan Warisan Percuma setiap Selasa, Khamis & Ahad — 9PG di Kelab Sultan Sulaiman |
| email | info@maskampongbharu.org.my | info@maskampongbharu.org.my |
| phone | +60 3-XXXX XXXX | +60 3-XXXX XXXX |
| address | Kampong Bharu, 50480 Kuala Lumpur, Malaysia | Kampong Bharu, 50480 Kuala Lumpur, Malaysia |
| maps_embed_url | https://www.google.com/maps/embed?pb=!1m18… | https://www.google.com/maps/embed?pb=!1m18… |
| facebook_url | https://facebook.com/yourpage | https://facebook.com/yourpage |
| instagram_url | https://instagram.com/yourhandle | https://instagram.com/yourhandle |
| twitter_url | https://twitter.com/yourhandle | https://twitter.com/yourhandle |
| last_updated | 1 January 2025 | 1 Januari 2025 |

**Notes on specific keys:**

- **`hero_photo_url`** — the large background photo behind the main headline. Use a high-quality landscape photo showing traditional houses, ideally with the KL skyline. Leave empty and the navy blue background shows instead.
- **`about_photo_url`** — photo shown beside the "Our Story" section. Portrait or landscape both work.
- **`announcement`** — the gold bar at the very top of every page. Update this whenever you have a special event or notice. Leave both cells empty to hide the bar entirely.
- **`maps_embed_url`** — open Google Maps, search your address, click **Share → Embed a map**, copy the URL inside `src="…"` in the iframe code shown.

---

### Tab 2: `services`

This tab powers the **Food Trail** section of your website — the four (or more) dish cards that appear under "Where Flavour Meets Tradition".

> 💡 This tab was previously called "services" but now displays your food offerings. The tab name stays as `services` — do not rename it.

**Column headers (Row 1):**
```
name_en | name_bm | description_en | description_bm | where_en | where_bm | hours | photo_url | badge_en | badge_bm | visible
```

**Example rows:**

| name_en | name_bm | description_en | description_bm | where_en | where_bm | hours | photo_url | badge_en | badge_bm | visible |
|---------|---------|----------------|----------------|----------|----------|-------|-----------|----------|----------|---------|
| Nasi Lemak | Nasi Lemak | KL's most iconic breakfast — fragrant coconut rice with sambal, anchovies, peanuts and egg. | Sarapan paling ikonik KL — nasi lemak wangi bersama sambal, ikan bilis, kacang dan telur. | Wanjo, Jalan Raja Alang | Wanjo, Jalan Raja Alang | 6:00 AM – 12:00 PM | https://drive.google.com/uc?export=view&id=… | Must Try | Wajib Cuba | TRUE |
| Satay Padang | Satay Padang | Kampong Bharu's own style — skewered meat in a rich yellow spiced sauce. | Gaya tersendiri Kampong Bharu — daging cucuk dalam sos kuning berempah yang kaya. | Pak Saf, Jalan Raja Muda Musa | Pak Saf, Jalan Raja Muda Musa | 5:00 PM – 11:00 PM | https://drive.google.com/uc?export=view&id=… | Local Favourite | Kegemaran Tempatan | TRUE |
| Kuih-Muih | Kuih-Muih | Traditional Malay cakes and sweets — steamed, fried, and layered. | Kuih dan manisan tradisional Melayu — kukus, goreng, dan berlapis. | Morning market, Jalan Raja Alang | Pasar pagi, Jalan Raja Alang | 6:00 AM – 10:00 AM | https://drive.google.com/uc?export=view&id=… | Heritage Recipe | Resepi Warisan | TRUE |
| Roti Canai & Teh Tarik | Roti Canai & Teh Tarik | Crispy, flaky flatbread with dhal or curry — the perfect way to end a heritage walk. | Roti canai rangup dengan dhal atau kari — cara terbaik untuk menamatkan jalan warisan. | Various mamak stalls | Gerai mamak pelbagai | All Day | | | | TRUE |

**Column guide:**

| Column | What to put in it |
|--------|------------------|
| `name_en` / `name_bm` | Dish name in each language |
| `description_en` / `description_bm` | 1–2 sentence description |
| `where_en` / `where_bm` | Stall or restaurant name and street |
| `hours` | Opening hours — same for both languages (e.g. `6:00 AM – 12:00 PM`) |
| `photo_url` | Google Drive direct image link (see photo instructions below) |
| `badge_en` / `badge_bm` | Optional label on the photo corner — e.g. `Must Try` / `Wajib Cuba`. Leave empty for no badge. |
| `visible` | `TRUE` to show, `FALSE` to hide |

---

### Tab 3: `team`

This tab powers the **Community Leaders** section — cards showing each person's photo, name, role, and short bio.

**Column headers (Row 1):**
```
name | role_en | role_bm | bio_en | bio_bm | photo_url | visible
```

**Example rows:**

| name | role_en | role_bm | bio_en | bio_bm | photo_url | visible |
|------|---------|---------|--------|--------|-----------|---------|
| Dato' Haji Ahmad | Chairman | Pengerusi | Leading our community with wisdom and long-standing dedication. | Memimpin komuniti kami dengan kebijaksanaan dan dedikasi yang mendalam. | https://drive.google.com/uc?export=view&id=ABC123 | TRUE |
| Puan Aminah Binti Hamid | Secretary | Setiausaha | Coordinating all community initiatives with remarkable efficiency. | Menyelaraskan semua inisiatif komuniti dengan cekap dan penuh perhatian. | https://drive.google.com/uc?export=view&id=DEF456 | TRUE |
| En. Roslan Bin Ismail | Treasurer | Bendahari | Ensuring the financial health and transparency of our organisation. | Memastikan kesihatan kewangan dan ketelusan penuh organisasi kami. | https://drive.google.com/uc?export=view&id=GHI789 | TRUE |

**Notes:**
- `name` has no language split — a person's name is the same in both languages
- Leave `photo_url` empty if you don't have a photo yet — a placeholder icon shows instead
- `bio_en` / `bio_bm` should be 1–2 sentences maximum

---

### Tab 4: `gallery`

This tab powers the **Gallery** section. Photos are displayed in a masonry grid and can be filtered by category using the buttons at the top of the gallery.

**Column headers (Row 1):**
```
image_url | caption_en | caption_bm | category | visible
```

**Example rows:**

| image_url | caption_en | caption_bm | category | visible |
|-----------|------------|------------|----------|---------|
| https://drive.google.com/uc?export=view&id=IMG001 | Kampung Baru Gateway — Minangkabau-inspired arch | Gerbang Kampung Baru — gerbang berinspirasi Minangkabau | architecture | TRUE |
| https://drive.google.com/uc?export=view&id=IMG002 | Rumah Biru — the iconic Blue House | Rumah Biru yang ikonik | architecture | TRUE |
| https://drive.google.com/uc?export=view&id=IMG003 | Nasi Lemak at dawn — Wanjo restaurant | Nasi Lemak waktu subuh — Restoran Wanjo | food | TRUE |
| https://drive.google.com/uc?export=view&id=IMG004 | Morning community gathering | Perhimpunan komuniti pagi | people | TRUE |
| https://drive.google.com/uc?export=view&id=IMG005 | Citrawarna Festival — cultural performance | Festival Citrawarna — persembahan budaya | culture | TRUE |

**The `category` column — how the filter buttons work:**

The gallery has five filter buttons at the top: **All · Architecture · Food · Culture · People**. The `category` value you enter determines which filter button shows that photo.

| Value to type | Filter button it appears under |
|---------------|-------------------------------|
| `architecture` | Architecture |
| `food` | Food |
| `culture` | Culture |
| `people` | People |
| *(leave empty)* | Only visible under "All" |

> ⚠️ Type the category in **lowercase** exactly as shown. `Architecture` (capital A) will not match the filter — use `architecture`.

> 💡 Captions are optional. Leave `caption_en` and `caption_bm` blank if you don't want a caption to appear on hover.

---

## Step 4: Publish the Sheet to the Web

This step makes your Sheet readable by the website. **You only need to do this once.**

1. In your Google Sheet, click **File** in the top menu
2. Hover over **Share**, then click **Publish to web**
3. In the dialog that appears:
   - Left dropdown: select **"Entire Document"**
   - Right dropdown: select **"Comma-separated values (.csv)"**
4. Click **"Publish"**
5. When asked "Are you sure?", click **"OK"**
6. Close the dialog

> ⚠️ If you skip this step, your website will use the built-in placeholder content and won't read from your Sheet.

---

## Step 5: Find Your Sheet ID

Your Sheet ID is the long string of letters and numbers in the Sheet's URL.

**Your Sheet URL looks like this:**
```
https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms/edit#gid=0
```

**Your Sheet ID is the part between `/d/` and `/edit`:**
```
1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms
```

Copy this ID — you'll need it in the next step.

---

## Step 6: Add Your Sheet ID to the Website

1. Open `index.html` in a text editor (Notepad on Windows, TextEdit on Mac, or any code editor)
2. Use **Find** (Ctrl+F or Cmd+F) to search for:
   ```
   YOUR_GOOGLE_SHEET_ID
   ```
3. You'll find this line near the top of the `<script>` section:
   ```js
   const SHEET_ID = 'YOUR_GOOGLE_SHEET_ID';
   ```
4. Replace `YOUR_GOOGLE_SHEET_ID` with your actual Sheet ID, keeping the quotes:
   ```js
   const SHEET_ID = '1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms';
   ```
5. **Save the file**
6. Re-upload `index.html` to Netlify (see Deployment section below)

---

## Converting a Google Drive Photo Link (Quick Reference)

**Original sharing link (does NOT work as an image):**
```
https://drive.google.com/file/d/1AbCdEfGhIjKlMnOpQrSt/view?usp=sharing
```

**Extract the File ID** (the part between `/d/` and `/view`):
```
1AbCdEfGhIjKlMnOpQrSt
```

**Build the direct image URL** (paste this into the Sheet):
```
https://drive.google.com/uc?export=view&id=1AbCdEfGhIjKlMnOpQrSt
```

> ⚠️ **Always make sure the file is shared as "Anyone with the link"** — otherwise the website cannot load the image and a blank space will appear.

---

## Deployment Options

Once you've added your Sheet ID and saved `index.html`, go live using one of these free options:

| Host | How to Deploy | Best For |
|------|--------------|----------|
| **Netlify** ⭐ | Go to [app.netlify.com/drop](https://app.netlify.com/drop), drag and drop `index.html` | **Easiest — recommended** |
| GitHub Pages | Create a GitHub repo, upload `index.html`, enable Pages in Settings → Pages | Free, version-controlled |
| Cloudflare Pages | Connect a GitHub repo or upload directly at dash.cloudflare.com | Fast global CDN |

### Recommended: Netlify Drag-and-Drop

1. Go to **[app.netlify.com/drop](https://app.netlify.com/drop)**
2. Drag your `index.html` file onto the page
3. Wait ~10 seconds
4. Your site is live at a URL like `https://random-name-123.netlify.app`
5. (Optional) In your Netlify dashboard, rename the site to `maskampongbharu.netlify.app`

---

## Final Checklist Before Going Live

- [ ] All four tabs created with correct names: `site_config`, `services`, `team`, `gallery`
- [ ] `site_config` filled in — especially `business_name`, `email`, `phone`, `address`
- [ ] `hero_photo_url` set (or leave empty for navy background)
- [ ] `services` tab filled with food items — at least 3 rows with `visible` set to `TRUE`
- [ ] `gallery` tab — each row has a `category` value in lowercase (`architecture`, `food`, `culture`, `people`)
- [ ] All `_bm` columns filled in (never leave them empty)
- [ ] Sheet published to web as CSV (File → Share → Publish to web)
- [ ] Sheet ID pasted into `index.html`
- [ ] `index.html` uploaded to Netlify
- [ ] Visited the live URL — announcement bar shows, hero loads
- [ ] Tested the EN / BM language toggle — all text switches
- [ ] Tested the Gallery filter buttons — each category filters correctly
- [ ] Tested on a phone — mobile layout looks correct

---

*For questions, contact your web developer with your Sheet URL and a screenshot of the issue.*
