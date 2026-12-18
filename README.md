# Jain Calendar Distribution – Salem

A website for the office team that gives out the free Jain calendars. It has a **Login** and stores **all data in the Google Sheet** "JPP Jain Calander Salem".

* **Families**: everyone from all the area tabs, with how many calendars each family gets and whether their map pin works. You can add families here.
* **Plan route**: the shortest (least petrol) or fastest order to visit every house, with km, petrol and ₹ cost, and the number of calendars to carry. It can split the houses across several vehicles or teams.
* **Distribute**: on the day, tap 🧭 to drive to the next house, then tap **Given**. The sheet records the time and who gave it.
* **Settings**: starting point, mileage, petrol price and calendar year, all saved in the sheet.

## How the Google Sheet is used

| Tab | What's in it |
|---|---|
| Each area tab (Shanker Nagar, New bus stand, Town, Shevapet …) | **Name**, **Location** (paste the Google Maps pin link), **Phone**, **Calendars** (leave blank for 1; type 2, 3 … if the family gets more), then the app fills **Latitude**, **Longitude**, **2027 Given** and **2027 Given By** |
| Settings | Starting point, mileage, petrol price, minutes per house, calendar year |
| Route Plan | The latest best route: team, stop number, name, area |

* The app adds any missing columns by itself the first time.
* To add a new area, add a new tab. The app picks it up on the next refresh.
* Short pins like `https://maps.app.goo.gl/…` work. The first load reads each pin and saves its Latitude/Longitude in the sheet. If a pin can't be read, Latitude shows `not found`. Tap **Fix** in the app, or clear the cell and fix the link.
* Every year gets its own "Given" columns, so last year's record stays in the sheet.

## One-time setup

### Step 1: Add the script to the Google Sheet
1. Open the sheet and click **Extensions → Apps Script**.
2. Delete what's in `Code.gs` and paste in everything from [`google-apps-script/Code.gs`](google-apps-script/Code.gs).
3. On the line `const STAFF_PASSWORD = 'CHANGE-ME';`, change `CHANGE-ME` to the password everyone will use to log in.
4. Click 💾 **Save**.
5. Click **Deploy → New deployment**, then click ⚙ and choose **Web app**:
   * Execute as: **Me**
   * Who has access: **Anyone**
6. Click **Deploy**, then **Authorize access**, and choose your Google account. On "Google hasn't verified this app", click **Advanced → Go to … (unsafe)** and **Allow**. This is your own script, so it's safe.
7. Copy the **Web app URL** (it ends in `/exec`).

> The sheet itself can stay **private** ("Restricted"). Only the script reads and writes it, and only after the correct password is entered.

### Step 2: Put the website on GitHub
1. Open `index.html` in Notepad. Near the top, replace `PASTE_YOUR_WEB_APP_URL_HERE` with the Web app URL from Step 1, and save.
2. At https://github.com, click **New repository**, name it `jain-calendar`, choose **Public**, and click **Create**.
3. Click **uploading an existing file**, drag in `index.html` and `README.md`, then click **Commit changes**. Leave `Code.gs` out of GitHub, because it contains the password.
4. Go to **Settings → Pages → Branch: main / (root) → Save**.
5. After 1–2 minutes the site is at `https://<your-username>.github.io/jain-calendar/`. Send this link to your team.

### Step 3: First login
1. Open the site, enter your name and the password.
2. In **Settings**, set the starting point (tap *Use my current location* while at the office), mileage and petrol price, then tap **Save to Google Sheet**.

## Changing the script later
If you edit `Code.gs`, click **Deploy → Manage deployments → ✏ Edit → Version: New version → Deploy**. The URL stays the same.
To change the password, edit `STAFF_PASSWORD` and redeploy the same way.

## How the route is calculated
* Road distances and driving times come from the free OpenStreetMap routing service (OSRM). There's no API key and no cost.
* The app tries thousands of visiting orders and keeps the shortest one. *Least distance* saves the most petrol; *Least time* avoids slow roads.
* If the routing service is down, the app uses estimated distances and says so.
* Google Maps links are split into parts of up to 9 stops, because Google Maps allows only that many per route.
