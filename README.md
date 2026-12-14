# Boss — No Audience, No Problem

A private, browser-based social feed for your own thoughts and posts. Boss includes local demo accounts, editable profiles, saved posts, and clearly identified **Boss Labeled Posts (BLPs)**.

## Features

- Sign up and log in with an email and password
- Create, like, save, and delete posts
- Edit your display name, username, bio, and location
- Browse your feed, profile, and saved posts
- Export your profile and posts as JSON
- Add sample BLP demo posts at random intervals of 5–25 minutes
- Responsive layout for desktop and mobile
- Store accounts and data in the browser using `localStorage`

## Run it

1. Save the app as `index.html`.
2. Open `index.html` in a modern browser.
3. Sign up with a name, email, and password.

No server or build tools are required. Data is stored in the browser on the device where you use the app.

## Demo account behavior

This is a front-end demo, **not secure authentication**:

- Signup information and passwords are stored in browser `localStorage`.
- Accounts are only available in the same browser and site origin.
- Clearing browser storage removes the accounts and posts.
- Do not use a real or reused password.
- The app does not send data to a server.

For real accounts, deploy a backend with server-side authentication, password hashing, HTTPS, access controls, and persistent database storage.

## Boss Labeled Posts (BLPs)

BLPs are automated sample posts:

- A BLP may be added every random 5–25 minutes while the page is open.
- Each BLP has a demo name and username.
- Every BLP is labeled **“Boss Labeled Post (BLP) · Demo”**.
- BLPs are stored with the signed-in account’s local posts.
- BLP timers run only while the page is open; they are not server-scheduled.

## Data and privacy

Boss stores data in browser `localStorage`. It does not sync between devices or browsers. Anyone with access to the same browser profile may be able to view or change the stored data.

Use **Export my data** to download the current profile and posts as a JSON file. **Clear my posts** removes posts for the current account. Logging out does not delete saved data.

## Project structure

    .
    └── index.html    # App markup, styling, and JavaScript

The project is a single-file app: CSS and JavaScript are included in the HTML.

## Troubleshooting

- **I see code instead of the app:** Save the file with an `.html` extension, such as `index.html`.
- **Login does not work:** Accounts only exist in the browser where they were created. Make sure you are using the same email and password.
- **My data disappeared:** Check that you are using the same browser and site origin, and that browser storage was not cleared.
- **Demo posts are not appearing:** Keep the page open; the first BLP can take up to 25 minutes.
- **Changes are not visible:** Refresh the page and check that you edited the correct `index.html`.

## Customizing BLPs

In the JavaScript, edit `BLP_MESSAGES` to change sample post text and `DEMO_AUTHORS` to change the demo display names and handles. Keep the BLP label visible so generated posts are distinguishable from user-written posts.
