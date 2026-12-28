# ericponvelle.com portfolio: draft v5 (launch-ready)

Plain HTML and CSS, made for GitHub Pages. You do every step below yourself; nothing here has been set up on your accounts.

## 1. Files

- A. `index.html`: the page. It's launch-ready: no placeholders show. The AI proof link and the Projects section are commented out until you have something to link.
- B. `CNAME`: one line, `ericponvelle.com`. GitHub Pages uses it to serve the site at your domain.
- C. `resume.pdf`: not included yet. Once the resume has no red placeholders, the final PDF can go here as-is (it no longer has your phone number).

## 2. Fix the nameservers first (this is why the site says "Server Not Found")

- A. Your domain still points to `ns-cloud-c1` through `ns-cloud-c4.googledomains.com`. That's Google Domains DNS, which Google retired after selling the business to Squarespace. Nothing answers there for your domain anymore, so lookups fail.
- B. You can do this step now, before the resume is final. The domain doesn't work at all today, so there's nothing to break, and DNS changes can take up to a day to spread.
- C. hosting.com says to add the domain to your hosting account **before** pointing its nameservers there: in my.hosting.com, **Websites → Add website**, start from scratch, enter `ericponvelle.com`.
- D. In the Hosting Panel, go to **Hosting & Servers**, find your hosting account, and click **Manage**. Copy the nameservers listed for your account. They vary by account, so don't guess them.
- E. In the domain's settings at hosting.com, replace the four `googledomains.com` nameservers with the ones you copied.
- F. Check it: at whatsmydns.net, enter `ericponvelle.com` and choose **NS**. Once it shows hosting.com's nameservers around the world, the domain has its own DNS zone that you control.

## 3. Publish on GitHub Pages

- A. Create a **public** repository named exactly `EricPonvelle.github.io`.
- B. Add `index.html`, `CNAME`, and `resume.pdf`, then push to `main`.
- C. In the repository, go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
- D. Under **Custom domain**, enter `ericponvelle.com` and save.
- E. Optional: GitHub recommends verifying the domain first (account **Settings → Pages**). This keeps anyone else from claiming it if your Pages site is ever turned off.

## 4. Point the domain at GitHub (in hosting.com's DNS editor; in cPanel it's **Zone Editor**)

- A. hosting.com may have created A records pointing at its own server. Replace the A records for the bare domain (`@`) with these four:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- B. Set `www` as a **CNAME** to `EricPonvelle.github.io`. With both in place, `www.ericponvelle.com` redirects to `ericponvelle.com`.
- C. Wait for DNS to update (usually minutes, sometimes up to a day). Then, back in **Settings → Pages**, turn on **Enforce HTTPS**.
- D. Alternative: since you already pay for hosting, you could skip GitHub and upload these files to `public_html` in cPanel. GitHub Pages is still the recommendation, because the site's Git history becomes part of what you're showing.

## 5. Email at your domain (Proton)

- A. In Proton, go to **Settings → Domain names → Add domain** and enter `ericponvelle.com`.
- B. Add the records Proton shows you (verification TXT, MX, SPF, DKIM, DMARC) to the same DNS zone as step 4. Web records (A, CNAME) and mail records (MX, TXT) don't conflict.
- C. Create the address `eric@ericponvelle.com` (or whichever name you prefer). Send a test message both ways before the address goes on the resume.

## 6. Check it

- A. Open `ericponvelle.com` and `www.ericponvelle.com` in a private window. Both should show the page over `https://`.
- B. Update the website field on your GitHub profile to `https://ericponvelle.com`, and your location to Geneva, Illinois.

Sources: GitHub Docs, "Managing a custom domain for your GitHub Pages site." Google Cloud, "Squarespace purchase of Google Domains FAQ." hosting.com KB, "Connect a domain you bought somewhere else." Proton Support, "How to use a custom domain with Proton Mail."
