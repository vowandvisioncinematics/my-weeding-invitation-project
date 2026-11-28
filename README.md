# C Lakshmi & Deekshith H — Wedding Invitation

**Reception:** Saturday, 17 April 2027 · 6:30 PM onwards
**Muhurtham:** Sunday, 18 April 2027 · 8:35 AM to 9:35 AM
**Venue:** Sun Palace, Thirumagondanahalli, Bengaluru, Karnataka 562107

## 1. Add Your Media Files

Place your files inside `assets/` using these names (or update the paths in `index.html`):

- **Music:** `assets/audio/wedding-song.mp3`
- **Images:** `assets/images/hero-arch.png`, `assets/images/lakeside-backdrop.jpeg`, `assets/images/mandapa-scene.jpg`
- **Photos:** Put your photos in `assets/photos/` and list them in the `photos` array in `index.html`. File names are case-sensitive, so `photo2.JPG` and `photo2.jpg` are different files.
- **Videos:**
  - `assets/videos/engagement-1.mp4`
  - `assets/videos/engagement-2.mp4`
  - `assets/videos/save-the-date-1.mp4`
  - `assets/videos/save-the-date-2.mp4`
  - `assets/videos/save-the-date-3.mp4`

*(Keep each video under 100 MB for GitHub, or host larger videos on YouTube/Cloudinary and paste the URLs in `videoSlots`.)*

## 2. Set the Exact Map Location

In `index.html`, find `VENUE_MAPS_URL` near the top of the script. Open the hall in Google Maps, tap **Share**, copy the link and paste it there.

## 3. Wishes & Blessings

Wishes are saved in a shared Supabase table. This invitation tags its wishes with `WEDDING_ID = 'lakshmi-deekshith-2027'`, so the table needs a `wedding` text column:

```sql
alter table wishes add column if not exists wedding text;
```

## 4. Push to GitHub

```bash
git init
git add .
git commit -m "Lakshmi & Deekshith wedding invitation"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## 5. Deploy on Vercel

Import the repository at https://vercel.com/new with **Framework Preset: Other** and click **Deploy**.

---

Created by [@vowandvisioncinematics](https://github.com/vowandvisioncinematics)