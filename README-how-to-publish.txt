SERENI-CONCIERGE CUSTOMER APP: HOW TO PUBLISH
=============================================

WHAT THIS IS
A customer app (a "progressive web app") with four screens: Services, Estimate, Request and About.
Customers can install it on their phone's home screen. It can also be wrapped for Google Play.

FILES (keep them all together in one folder)
index.html, prices.json, the img folder (category pictures and header photo), manifest.webmanifest, sw.js, privacy.html, icon-192.png, icon-512.png, icon-maskable-512.png

STEP 1. PUT THE FILES ON THE INTERNET (free, about 10 minutes)
1. Create a free account at github.com.
2. Click New repository. Name it sereni-app. Keep it Public. Create it.
3. Click "uploading an existing file". Drag in ALL the files above. Click Commit changes.
4. Open Settings, then Pages. Under Branch choose main and the folder /(root). Save.
5. After a minute your address appears: https://YOUR-USERNAME.github.io/sereni-app/
6. Open that address on your phone to test it.

STEP 2. LET CUSTOMERS INSTALL IT WITHOUT THE PLAY STORE
- Android (Chrome): open the address, tap the menu, then Install app (or Add to Home screen).
  The About screen also has an Install button.
- iPhone (Safari): tap Share, then Add to Home Screen.
Share the address on WhatsApp, Facebook, Instagram and your business cards (or make a QR code of it).

STEP 3. GOOGLE PLAY STORE (optional, takes weeks)
1. Create a Google Play developer account at play.google.com/console. One-time fee US$25, plus identity verification.
2. Go to pwabuilder.com, enter your address from Step 1, choose Android, and download the package.
   It produces an .aab file and a signing key. Keep the signing key safe. You cannot publish updates without it.
3. In Play Console create the app and upload the .aab file.
4. Upload the digital asset links file that PWABuilder gives you to your website at /.well-known/assetlinks.json
   (GitHub Pages needs a small extra setup for this folder; ask me and I will prepare it).
5. Complete the store listing: name, description, screenshots, the icon (icon-512.png), and the privacy policy
   address: https://YOUR-USERNAME.github.io/sereni-app/privacy.html
6. Complete the Data safety and content rating forms. This app collects no data itself.
7. IMPORTANT RULE: a personal developer account created after 13 November 2023 must first run a CLOSED TEST with at least
   12 testers, all opted in for 14 days in a row, before it can apply for production. Plan about 3 to 4 weeks.
   A business (organisation) account does not have this rule, but needs business verification.

CHANGING PRICES WITHOUT ASKING ME (the admin part)
The customer app reads all services, prices and add-ons from one file, prices.json. Your quotation app is the master list.
1. In your quotation app, change prices, names, add-ons or remove services in Settings, as you always do.
2. Settings (top section) > Customer app: publish prices > tap "Publish prices to customer app" > Yes.
3. Customers see the new prices in a few minutes. The customer app shows "Prices last updated" under Services.
The panel tells you what has changed since your last publish ("2 prices changed, 1 added").
Items switched off, unnamed "New service" placeholders and the internal coordination fee are never sent to customers.

HIDING AND SHOWING SERVICES (customer app only)
Settings > Customer app: publish prices > Show or hide in the customer app. Untick a service, a whole category or an add-on to hide it
from customers. Tick it again to bring it back. Your quotation app is not changed by this. Tap Publish afterwards.

CHANGING A CATEGORY PICTURE
Settings > Customer app: publish prices > Category pictures > Choose, then pick a photo from your phone. It is resized and sent to GitHub
straight away. Tap Publish to show it to customers. Reset returns the category to the standard picture.
Upload the whole folder structure as it is: the img folder must stay next to index.html.

ONE-TIME SETUP FOR THE PUBLISH BUTTON (about 5 minutes)
1. On github.com open your profile picture > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
2. Name it Sereni prices. Expiration: choose the longest offered (when it expires, repeat these steps and paste the new key).
3. Repository access: Only select repositories > choose sereni-app.
4. Permissions > Repository permissions > Contents: Read and write. Nothing else.
5. Generate token, copy it (you only see it once).
6. In your quotation app, Settings > Customer app: publish prices. Fill in your GitHub username and paste the key. Repository (sereni-app) and branch (main) are filled in already.
The key stays on that one device and is not part of backups. Use "Forget access key" if you lose the device.
If publishing says the key is refused, make a new one. If the button cannot reach GitHub from where you use the app, tap
"Download prices file" and upload that prices.json to the repository (Add file > Upload files, replace the old one).

TRACKING CHANGES
- Quoting app: Settings > Change log lists every edit to prices, names, services, add-ons, fees, rates, what customers see, and every
  publish to the customer app, with the date and time. You can filter it, download it as a CSV file, or clear it. It is kept on that device.
  Under it, "Updates made to the apps" lists the changes I make to the design and features, with a version number.
- Customer app: every publish is saved on GitHub. Open your repository and tap Commits (the clock icon) to see each update and when it was
  made. You can open any one to see exactly what changed in prices.json. The Services screen shows "Prices last updated", and the bottom of
  the About screen shows the app version.

CHANGING THE DESIGN OR WORDING OF THE CUSTOMER APP
Ask me for a new copy, then replace the files on GitHub. Prices do not need this, only the publish button.

HOW REQUESTS WORK
Customers pick services (or describe what they need), add their name and phone, choose the area, date and payment, then send on WhatsApp
or by email. If their email app does not open, they can use Open in Gmail or Open in Outlook, or copy the message. Cash is shown as
"Cash in EC$, upfront (before service begins)". Customers can also choose cash in US$, CA$ or GB£, paid upfront. Prices are then shown in
that currency at the rates set in your quotation app Settings (US$ 2.67, CA$ 1.20, GB£ 3.00 at the moment) and sent when you Publish. For cash, the
customer says whether they will drop it off or want us to collect it.

WHAT IS NOT INCLUDED
Requests open WhatsApp or email on the customer's phone. They do not arrive in your quotation app automatically.
