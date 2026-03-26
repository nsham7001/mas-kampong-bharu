# Your Website Owner's Guide
### MAS Kampong Bharu — Complete Maintenance Manual

> 🇲🇾 **Versi Bahasa Melayu tersedia:** Lihat [OWNER_GUIDE_BM.md](./OWNER_GUIDE_BM.md)

---

## Welcome

Congratulations — your website is live! This guide is written for you, the business owner. You don't need any technical knowledge to keep your website looking great and up to date.

**Everything you need is in two places:**
1. **Google Drive** — where your photos live
2. **Google Sheets** — where all your text, food listings, team information, and gallery captions live

That's it. No code. No passwords to complicated systems. No need to call a developer for everyday updates.

> **The golden rule:** Your website automatically reads your Google Sheet every time someone visits the page. Edit the Sheet → visitors see the change instantly.

---

## What You Need

- A **Google account** (you almost certainly have one already)
- A web browser (Chrome, Firefox, Safari — any will do)
- That's it ✓

---

## Your Website at a Glance

Your site has these sections, in order:

| Section | What it shows | Controlled by |
|---------|--------------|---------------|
| Announcement bar | A notice at the very top (e.g. walk schedule) | `site_config` → `announcement` key |
| Hero | Large headline photo and main tagline | `site_config` → `hero_photo_url` |
| Stats strip | 125 years, 7 villages, etc. — fixed numbers | Built into the website |
| Visit & Explore | Four "Eat / Walk / Shoot / Learn" cards | Built into the website |
| Our Story | Heritage description and team photo | `site_config` → `about`, `about_2`, `about_photo_url` |
| Food Trail | Dish cards with location and hours | `services` tab |
| Heritage Walk | Walk schedule and route stops | Built into the website |
| Gallery | Photo grid with category filters | `gallery` tab |
| Community Leaders | Team member cards | `team` tab |
| Plan Your Visit | Transport, timing, walk schedule | Built into the website |
| Contact & Map | Email, phone, address, map | `site_config` tab |
| Footer | Logo, links, last-updated date | `site_config` → `last_updated` |

---

## Part 1: Updating Your Content

### How to Open Your Google Sheet

1. Go to [drive.google.com](https://drive.google.com)
2. Find the sheet named **"MAS Kampong Bharu — Website Content"**
3. Click to open it
4. You'll see four tabs at the bottom: `site_config`, `services`, `team`, `gallery`

Each tab controls a different part of your website.

---

### How to Edit Text in English and Bahasa Melayu

Every piece of text on your website has **two versions** — one in English, one in Bahasa Melayu.

- Columns ending in `_en` → English text
- Columns ending in `_bm` → Bahasa Melayu text

**Example (in the `site_config` tab):**

| key | value_en | value_bm |
|-----|----------|----------|
| about | Kampong Bharu has stood for 125 years... | Kampong Bharu telah berdiri selama 125 tahun... |

**To update text:**
1. Find the row with the `key` you want to change
2. Click the cell in the `value_en` column and type your new English text
3. Click the cell in the `value_bm` column and type your new Bahasa Melayu text
4. Press **Enter** — the change is saved automatically

> ⚠️ **Always fill in both `_en` and `_bm` columns.** If you leave `_bm` empty, the website will show the English text to Bahasa Melayu visitors instead of a blank — but it's best to fill both.

---

### How to Update the Announcement Bar

The gold bar at the very top of every page is controlled by the `announcement` key in `site_config`.

**To update the announcement:**
1. Open the `site_config` tab
2. Find the row where `key` = `announcement`
3. Update `value_en` with your English announcement text
4. Update `value_bm` with the Bahasa Melayu version
5. Press **Enter**

**To hide the announcement bar entirely:**
- Clear both `value_en` and `value_bm` cells so they are empty

> 💡 Good uses for the announcement bar: special events, Ramadan opening hours, upcoming heritage walk cancellations, festival notices.

---

### How to Update Food Items

Food items appear in the **"Where Flavour Meets Tradition"** section and are stored in the **`services`** tab.

**To change a dish description or location:**
1. Open the **`services`** tab
2. Find the row for the dish you want to update
3. Edit the relevant cells — `description_en`, `description_bm`, `where_en`, `where_bm`, or `hours`
4. Press **Enter**

**To add a new dish:**
1. Open the **`services`** tab
2. Scroll to the last row with data
3. Click the empty row below it and fill in each column:
   - `name_en` — Dish name in English (e.g. `Bubur Lambuk`)
   - `name_bm` — Dish name in Bahasa Melayu
   - `description_en` — 1–2 sentences in English
   - `description_bm` — 1–2 sentences in Bahasa Melayu
   - `where_en` — Stall name and street in English
   - `where_bm` — Stall name and street in Bahasa Melayu
   - `hours` — Opening hours, e.g. `7:00 AM – 2:00 PM` (same for both languages)
   - `photo_url` — Google Drive direct image link (see photo upload guide below)
   - `badge_en` — Optional corner label, e.g. `Seasonal` (leave empty for none)
   - `badge_bm` — Same label in Bahasa Melayu, e.g. `Bermusim`
   - `visible` — Type `TRUE`

**To remove a dish without deleting it:**
- Change its `visible` cell from `TRUE` to `FALSE`

---

### How to Add or Remove a Team Member

**To add a new community leader:**
1. Open the **`team`** tab
2. Click on the first empty row at the bottom
3. Fill in:
   - `name` — Full name (same for both languages)
   - `role_en` — Title in English (e.g. `Chairman`)
   - `role_bm` — Title in Bahasa Melayu (e.g. `Pengerusi`)
   - `bio_en` — 1–2 sentences in English
   - `bio_bm` — 1–2 sentences in Bahasa Melayu
   - `photo_url` — Google Drive direct image link
   - `visible` — Type `TRUE`

**To remove a team member without deleting the row:**
1. Find their row in the `team` tab
2. Change the `visible` cell from `TRUE` to `FALSE`
3. They disappear from the website immediately

> ⚠️ **Don't delete rows** — change `visible` to `FALSE` instead. This keeps your data safe and lets you bring them back later.

---

### How to Upload a Photo and Add it to the Site

Photos live in **Google Drive**. Follow these steps exactly:

**Step 1 — Upload the photo**
1. Go to [drive.google.com](https://drive.google.com)
2. Open your **"MAS Kampong Bharu — Website Photos"** folder
3. Click **"+ New"** → **"File upload"**
4. Choose your photo and wait for it to upload

**Step 2 — Get the shareable link**
1. Right-click the uploaded photo
2. Click **"Share"**
3. Under "General access", click the dropdown and select **"Anyone with the link"**
4. Click **"Copy link"** — you now have a link like:
   `https://drive.google.com/file/d/1AbCdEfGhIj.../view?usp=sharing`

**Step 3 — Convert to a direct image link**
The link above doesn't work directly as an image. You need to convert it.

Your link contains a **File ID** — the long string between `/d/` and `/view`:
```
https://drive.google.com/file/d/[FILE_ID_HERE]/view?usp=sharing
```

Copy just the File ID, then build this URL:
```
https://drive.google.com/uc?export=view&id=[FILE_ID_HERE]
```

**Example:**
- Original link: `https://drive.google.com/file/d/1AbCdEfGhIjKlMnOpQrSt/view?usp=sharing`
- File ID: `1AbCdEfGhIjKlMnOpQrSt`
- Direct image URL: `https://drive.google.com/uc?export=view&id=1AbCdEfGhIjKlMnOpQrSt`

**Step 4 — Paste into the Sheet**
1. Go to your Google Sheet
2. Find the correct row and tab (e.g. `gallery` for a gallery photo, `team` for a person's photo)
3. Paste the direct image URL into the `photo_url` or `image_url` column
4. Press **Enter**

> ⚠️ **The most common mistake** is pasting the original sharing link instead of the converted direct URL. If your photo doesn't appear, check that the URL starts with `https://drive.google.com/uc?export=view&id=`

---

### How to Add a Photo to the Gallery

1. Upload your photo to Google Drive and convert the link (see above)
2. Open the **`gallery`** tab
3. Add a new row at the bottom:
   - `image_url` — the direct Google Drive image link
   - `caption_en` — short caption in English (or leave empty)
   - `caption_bm` — short caption in Bahasa Melayu (or leave empty)
   - `category` — type one of these values exactly: `architecture`, `food`, `culture`, or `people`
   - `visible` — type `TRUE`

> ⚠️ The `category` value must be **lowercase**. If you type `Architecture` or `FOOD`, the gallery filter buttons won't work correctly for that photo.

> 💡 The **"All"** filter always shows every photo. The other filter buttons (Architecture, Food, Culture, People) only show photos whose `category` matches. A photo with no category set will only appear under "All".

---

### How to Hide Any Item Without Deleting It

In every tab (`services`, `team`, `gallery`), find the row you want to hide and:
1. Click the `visible` cell
2. Change `TRUE` to `FALSE`
3. Press **Enter**

The item disappears from the website immediately. Change it back to `TRUE` to restore it.

---

## Part 2: Managing Bilingual Content

### Understanding `_en` and `_bm` Columns

Every piece of text your visitors read exists in two versions:

| Column suffix | Language | Example columns |
|---------------|----------|----------------|
| `_en` | English | `name_en`, `description_en`, `where_en`, `value_en` |
| `_bm` | Bahasa Melayu | `name_bm`, `description_bm`, `where_bm`, `value_bm` |

When a visitor clicks the **EN** button in the top navigation, they see all `_en` text.
When they click **BM**, they see all `_bm` text.

Their language preference is remembered — so the next time they visit, the site opens in their chosen language automatically.

---

### Tips for Keeping Both Languages in Sync

- **Always update both columns at the same time.** When you change a dish name or description in English, update the Bahasa Melayu column in the same session.
- For `name` (people's names), `hours`, `category`, `photo_url`, `image_url`, and `visible` — these have no language split. One value applies to both languages.
- For `where_en` / `where_bm` in the food tab — you can usually copy the same value into both if the stall name is the same in both languages.
- The `hours` column (e.g. `6:00 AM – 12:00 PM`) is the same for both languages — no need to duplicate it.

---

### What Happens If a `_bm` Column Is Left Empty?

**The website will not break.** If a `_bm` cell is blank, the site automatically shows the English (`_en`) text to Bahasa Melayu visitors instead.

This is the "fallback" behaviour. It keeps the page from ever showing blank spaces.

However, Bahasa Melayu visitors will see English text in that spot. **Always aim to fill both columns** to give every visitor the best experience.

---

## Part 3: Deploying an Update (Re-uploading to Netlify in 60 Seconds)

Because your website reads the Google Sheet live on every visit, **most updates happen automatically** — you don't need to re-upload anything for text, photo, or food listing changes.

You only need to re-upload `index.html` if your developer has made a change to the website file itself (e.g. updated the layout or added a new section).

**Steps to re-upload:**
1. You'll receive the updated `index.html` file from your developer
2. Go to [netlify.com](https://netlify.com) and log in
3. Click on your site name in the dashboard
4. Look for the **"Deploys"** tab
5. Drag and drop the new `index.html` file onto the deploy area
6. Wait about 10 seconds — your site is updated ✓

> 💡 That's it. Netlify handles everything else automatically.

---

## Part 4: Custom Domain (Optional)

If you want your website to be at `www.maskampongbharu.org.my` instead of the Netlify-generated URL:

1. **In Netlify:**
   - Go to your site → **"Domain settings"**
   - Click **"Add custom domain"**
   - Type your domain name and click **"Verify"**
   - Netlify will show you DNS records to add

2. **At your domain registrar** (e.g. Exabytes, Shinjiru — where you bought the domain):
   - Log in and find **"DNS Management"** or **"DNS Settings"**
   - Add the records Netlify gave you:
     - **CNAME record**: `www` → the value Netlify gives you
     - **A record** (if needed): `@` → the IP address Netlify gives you
   - Save the changes

3. **Wait 24–48 hours** for the changes to take effect worldwide

> ⚠️ DNS changes can take up to 48 hours to propagate. Your site may temporarily show the old URL during this time — this is normal.

---

## Part 5: Troubleshooting

### 1. My changes in the Sheet aren't showing on the website

**Most likely cause:** Your browser is showing a cached (old) version of the page.

**Fix:** Press **Ctrl + Shift + R** (Windows/Linux) or **Cmd + Shift + R** (Mac) to do a hard refresh. This forces the browser to fetch everything fresh from the Sheet.

If the problem persists, wait 1–2 minutes and try again. Google Sheets can take a moment to publish updates.

---

### 2. A photo isn't showing — there's a broken image or blank space

**Most likely cause:** The photo URL in the Sheet is wrong, or the file isn't shared publicly.

**Fix:**
1. Open the relevant tab and find the `photo_url` or `image_url` cell
2. Make sure the URL starts with: `https://drive.google.com/uc?export=view&id=`
3. Make sure the Google Drive file is shared as **"Anyone with the link"**
4. Copy the URL from the Sheet, paste it into a new browser tab, and press Enter — you should see the photo

> ⚠️ A common mistake is pasting the sharing URL (which ends in `/view?usp=sharing`) instead of the converted direct URL.

---

### 3. The gallery filter buttons aren't working correctly

**Most likely cause:** The `category` value in the `gallery` tab is not typed in lowercase.

**Fix:**
1. Open the `gallery` tab
2. Check every row in the `category` column
3. Make sure the value is typed in lowercase: `architecture`, `food`, `culture`, or `people`
4. Correct any rows where it's capitalised (e.g. change `Architecture` to `architecture`)

---

### 4. The language toggle (EN / BM) isn't switching the content

**Most likely cause:** The `_bm` columns in your Sheet haven't been filled in.

**Check:**
1. Open your Sheet and look at the `services`, `team`, and `gallery` tabs
2. Make sure every `_bm` column has text in it
3. If they're empty, the site shows English text as a fallback — it looks like the language isn't changing

**Fix:** Fill in the `_bm` columns for any rows that are empty.

---

### 5. The whole page shows placeholder content instead of my Sheet data

**Most likely cause:** The Google Sheet is not published to the web, or the Sheet ID in the website file is wrong.

**Fix:**
1. Open your Google Sheet
2. Click **File** → **Share** → **Publish to web**
3. Make sure **"Entire Document"** and **"Comma-separated values (.csv)"** are selected
4. Click **"Publish"** (if it's not already published)
5. If the problem continues, contact your developer to verify the Sheet ID in `index.html`

---

## Quick Reference Card

```
╔══════════════════════════════════════════════════════════════╗
║           MAS KAMPONG BHARU — WEBSITE CHEAT SHEET           ║
╠══════════════════════════════════════════════════════════════╣
║ UPDATE ANNOUNCEMENT BAR  ║ site_config → announcement key   ║
║ UPDATE HERO PHOTO        ║ site_config → hero_photo_url     ║
║ UPDATE ABOUT TEXT        ║ site_config → about, about_2     ║
║ UPDATE FOOD ITEMS        ║ services tab → edit any row      ║
║ ADD A FOOD ITEM          ║ services tab → new row → TRUE    ║
║ ADD A TEAM MEMBER        ║ team tab → new row → TRUE        ║
║ ADD A GALLERY PHOTO      ║ gallery tab → new row → TRUE     ║
║ SET GALLERY CATEGORY     ║ gallery tab → category column    ║
║                          ║ (architecture/food/culture/      ║
║                          ║  people — must be lowercase)     ║
║ HIDE ANYTHING            ║ visible column → FALSE           ║
║ ADD A PHOTO              ║ Upload to Drive → share →        ║
║                          ║ uc?export=view&id=FILE_ID        ║
║ REFRESH YOUR BROWSER     ║ Ctrl+Shift+R / Cmd+Shift+R       ║
║ RE-UPLOAD THE SITE       ║ Netlify → Deploys → drag file    ║
╠══════════════════════════════════════════════════════════════╣
║ KEY RULES:                                                   ║
║  • Always fill BOTH _en AND _bm columns                      ║
║  • category values must be lowercase                         ║
║  • Use uc?export=view&id= format for all photo URLs          ║
╚══════════════════════════════════════════════════════════════╝
```

---

*If you need help, contact your web developer with a screenshot of the issue and which tab/column in the Sheet you were editing.*
