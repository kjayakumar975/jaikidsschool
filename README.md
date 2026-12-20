# Jai Kids School website

A static website (HTML, CSS and JavaScript only). No build step, no server, free to host on GitHub Pages.
Campuses: Immadihalli and Nagondanahalli, Bengaluru.

## What is in this folder

| File or folder | Purpose |
|---|---|
| `index.html` | All the page content (text, sections, form) |
| `style.css` | Colours, backgrounds, layout |
| `script.js` | Enquiry form, WhatsApp button, photo slideshow |
| `images/` | Photos used by the site and the slideshow, plus `images.json` (the photo list) |
| `.github/workflows/gallery.yml` | Optional helper that keeps `images.json` up to date automatically |

---

## 1. Put the site on GitHub Pages

1. Create a free account at https://github.com and sign in.
2. Click **New repository**. Name it, for example, `jaikids-website`. Choose **Public** (GitHub Pages on a private repository needs a paid GitHub plan). Click **Create repository**.
3. Upload everything in this folder to the **root** of the repository (so `index.html` is at the top level, not inside another folder).
   - The easiest way to include hidden folders such as `.github` is **GitHub Desktop** or `git push`.
   - Dragging files into the GitHub web page works for normal files, but it may skip the hidden `.github` folder. See section 5 if that happens.
4. Open the repository **Settings > Pages**.
5. Under **Build and deployment > Source**, choose **Deploy from a branch**. Set **Branch** to `main` and **Folder** to `/ (root)`. Click **Save**.
6. Wait one or two minutes. The site appears at `https://<your-username>.github.io/<repository-name>/`. The address is shown at the top of the Pages settings screen.

To change anything later, edit the file in GitHub (pencil icon) or upload a new version. The site updates by itself within a minute or two.

---

## 2. Make the enquiry form send emails

The form uses **Web3Forms**, a free service that emails each enquiry to the school. The school's email address is **never written in the website files**. Only an access key is, and that key is safe to be public.

1. Go to https://web3forms.com.
2. Enter the **school's email address** (the one that should receive enquiries) and request an access key.
3. The key is emailed to that address. Open the email and copy the key.
4. Open `index.html`. Find this line:

   ```html
   <input type="hidden" name="access_key" value="YOUR_WEB3FORMS_ACCESS_KEY">
   ```

   Replace `YOUR_WEB3FORMS_ACCESS_KEY` with the key. Save (commit) the file.
5. **Test it.** Open the live site, fill in the form, press **Send enquiry**, and check the inbox (and the spam folder the first time).

Good to know:
- Until the key is added, the form shows "The form is not connected yet. Please use the WhatsApp button." instead of failing silently.
- A hidden spam-trap field is already built in.
- Free plans have a monthly limit on submissions. Check the Web3Forms pricing page for the current numbers.
- To receive enquiries at a different email, create a new key with the other address and replace the old one. Do not write the email address in the code or in this repository, because a public repository can be read by anyone.

### WhatsApp number

The same number is used for the call link, the hero WhatsApp button and the form's "Send on WhatsApp" button.
- Number now: **+91 74114 75487**.
- To change it, edit `WHATSAPP_NUMBER` at the top of `script.js` (country code plus number, no plus sign or spaces, e.g. `917411475487`). Then search `index.html` for `917411475487` and `74114 75487` and replace each one.

---

## 3. Photos and the slideshow

The slideshow reads the photos from the `images/` folder through the list in `images/images.json`.

- **Add a photo:** upload a `.jpg`, `.png` or `.webp` file into `images/`.
- **Remove a photo:** delete the file from `images/`.
- **Captions:** the file name becomes the caption. `annual-day-on-stage.jpg` shows as "Annual Day On Stage". Use clear names with hyphens.
- **Size:** keep each photo under about 300 KB so the site loads fast on phones. Free tools such as squoosh.app can shrink photos.
- **The list updates itself** if the helper in section 5 is switched on. If not, open `images/images.json` and add or remove the file name by hand, for example:

  ```json
  ["annual-day-on-stage.jpg", "fancy-dress-fun.jpg", "my-new-photo.jpg"]
  ```

Please make sure parents have agreed to their children's photos being shown on the website.

---

## 4. Use your own domain name (for example jaikids.in)

You can keep the free `github.io` address, or use a domain you have bought from a registrar such as GoDaddy, Namecheap, Hostinger, BigRock or Cloudflare. HTTPS (the padlock) is free.

**Order matters: add the domain in GitHub first, then change DNS.** Doing it the other way round can let someone else claim your address.

### Step A: Add the domain in GitHub
1. Repository **Settings > Pages**.
2. Under **Custom domain**, type your domain and click **Save**.
   - Use `www.yourdomain.com` if you want the `www` version as the main address, or `yourdomain.com` for the plain version.
   - GitHub automatically sends visitors from the other version to the main one, as long as both DNS setups below are done.
   - GitHub creates a file called `CNAME` in your repository. Do not delete it.
3. Optional but recommended: verify the domain under your account **Settings > Pages > Add a domain**. This protects against takeover.

### Step B: Set DNS records at your domain registrar
Open the registrar's **DNS management** page. Delete any old conflicting `A` or `CNAME` records for the same names, then add:

**For the plain domain (`yourdomain.com`): four A records**

| Type | Name / Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

Optional, for IPv6, four AAAA records on `@`:
`2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

**For `www.yourdomain.com`: one CNAME record**

| Type | Name / Host | Value |
|---|---|---|
| CNAME | `www` | `<your-github-username>.github.io` |

The value is only your username plus `.github.io`. **Do not add the repository name** to it. Avoid wildcard (`*`) records.

### Step C: Wait, then switch on HTTPS
1. DNS changes can take up to 24 hours (often much less).
2. In **Settings > Pages**, GitHub shows "DNS check successful" when ready.
3. Tick **Enforce HTTPS**. If the box is greyed out, wait a little and refresh.

### Step D: Check
Open `https://yourdomain.com` and `https://www.yourdomain.com`. Both should show the site. These values come from GitHub's documentation and can change, so if something does not work, compare with *GitHub Docs > Pages > Managing a custom domain*.

---

## 5. Other GitHub settings

### Let the photo list update itself (optional)
The file `.github/workflows/gallery.yml` rebuilds `images/images.json` whenever photos are added or removed.
1. Make sure the `.github` folder is in the repository (see below if it is missing).
2. Go to **Settings > Actions > General > Workflow permissions**, choose **Read and write permissions**, and **Save**.
3. Upload a photo. After about a minute, a commit called "Update gallery list" appears automatically. Refresh the site to see the photo.
4. You can also run it by hand: **Actions > Update gallery list > Run workflow**.

### If the `.github` folder did not upload
On the repository page click **Add file > Create new file**. In the name box type `.github/workflows/gallery.yml` (typing the slashes creates the folders), paste the contents of the file from this project, and click **Commit changes**.

### Keep the site safe
- Do not put passwords, personal email addresses or private phone numbers in any file. Everything in a public repository is public.
- Turn on **two-factor authentication** for the GitHub account.
- Give repository access to as few people as needed (**Settings > Collaborators**).

---

## 6. Text you may want to update later

All placeholders are now filled in. Things that may change over time, all in `index.html`:
- Class timings: Playgroup and Nursery 9:00 am to 12:30 pm; Junior KG and Senior KG (pre-primary) 9:00 am to 1:30 pm; Day Care 9:00 am to 6:00 pm.
- The "A day at Jai Kids" schedule (a sample day, so edit the times to match your routine).
- The admission documents list (search for "Documents to bring").
- Parent reviews (search for "What parents say").

School visits are welcome on any day.

---

## 7. Test on your own computer (optional)

Open a terminal in this folder and run `python3 -m http.server 8000`, then visit http://localhost:8000. Opening `index.html` by double-click also works, but the photo list then uses a built-in backup list instead of `images.json`.

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| Site shows a 404 page | Pages not enabled, or `index.html` is not at the repo root. Re-check section 1. |
| Changes not visible | Wait 1 to 2 minutes, then hard refresh (Ctrl+Shift+R, or clear the phone browser cache). |
| Form says "not connected yet" | The Web3Forms key has not been pasted into `index.html` (section 2). |
| Form says "Could not send" | Check the key is correct and the internet is working. Use WhatsApp meanwhile. |
| New photo not in slideshow | Add its name to `images/images.json`, or enable the workflow (section 5). |
| Custom domain not working | Wait for DNS, remove conflicting old records, and confirm the CNAME value has no repo name. |
| "Enforce HTTPS" greyed out | DNS is not ready yet. Wait and refresh. |
