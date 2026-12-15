# Lobby Display — install guide

A slideshow for the lobby TV of a kollel, shul, school or any mosod: zmanim, davening times,
pictures, videos and Canva designs. Runs on a Windows 10 or 11 laptop, or a Mac, connected to
the TV. No account, no server, no monthly fee. It updates itself.

## Before you install: please read

Lobby Display is free software made for the lobbies of kollels, shuls, schools and any mosod.
It hasn't been through a professional security review, so please run it on a computer that
does nothing else:

- **Use a spare computer.** An old laptop or mini PC is perfect. Don't use one with personal
  files, email, banking or saved passwords. It should be a computer you could erase and set up
  again if you ever had to.
- **Put it on a guest network.** Most routers have a guest Wi-Fi that keeps each device separate
  from your office or home computers. Use that instead of your main network.
- **Keep the computer's own updates on.**

These are precautions: the same advice you'd follow for any screen or smart device in a public
space. The app is provided as is, without any warranty. By installing it you agree to use it at
your own risk, and that the Portland Kollel and the people who made it are not responsible for
any loss or damage. The app asks you to confirm this the first time it opens.

## What you need

- A Windows 10 or 11 laptop or mini PC (an older one is fine), or a Mac with macOS 12 or newer
  (Intel or Apple chip).
- A TV with HDMI, and a cable (or a DisplayPort-to-HDMI adapter).
- Internet for the first setup. After that it keeps playing without internet; it only needs
  it for weather, Google Sheet changes, Canva changes and updates.

## Install

1. On the laptop, open the **Releases** page of this repository and download the newest
   `LobbyDisplay_…_x64-setup.exe`. (Download it here, not through Google Drive or email —
   those sometimes block it.)
2. Open the downloaded file. Windows may show **"Windows protected your PC"**: the app is not
   signed with a paid certificate. Click **More info → Run anyway**.
3. Click through the installer. The app opens with a short **setup wizard**: your
   organisation's name, ZIP code (for zmanim and weather), and colors.

## Install on a Mac

1. On the **Releases** page download the newest `LobbyDisplay_…_mac.dmg` and open it.
2. Drag **Portland Kollel Lobby Display** onto **Applications**, then open it from Applications.
3. The Mac says it can't check the app (it isn't registered with Apple). Click **Done** — not
   *Move to Trash*. Then open **System Settings → Privacy & Security**, scroll down, and click
   **Open Anyway** next to the app's name. This is needed only once.

On a Mac the TV setup is the same, with these differences: use System Settings → Displays and
choose **Extended** (not Mirror) for the TV; the start-up checkbox is **Open at login**; and the
Mac keeps the screen awake by itself while the slideshow is showing.

## Set up the TV

1. Plug in the TV. Press **Windows + P** and choose **Extend**: the slideshow goes on the TV,
   the admin window stays on the laptop.
   Laptop lid closed, or the same picture on both? Turn on **One-screen mode** on the
   Overview page instead.
2. On the Overview page tick **Launch automatically when Windows starts**.
3. Set the laptop never to sleep: Settings → System → Power → Screen and sleep → **Never**
   (when plugged in).

From then on, turning the laptop on is enough.

## First slides

- **Zmanim**: worked out on the laptop from your ZIP code (Zmanim page). Pick which zmanim
  show, the opinions, candle-lighting minutes, English / Hebrew / both.
- **Davening times, shiurim**: Boards page → **+ Add board**. Type the rows, or connect a
  Google Sheet. A time can follow a zman ("Mincha 15 minutes before sunset, rounded down to
  5"), so it moves with the seasons.
- **Pictures and videos**: Playlist page → Add Image / Add Video. Use the 🗓 in the *When*
  column for a slide that should show only on certain days (a sponsorship, a yahrzeit).
- **Look**: Appearance page — ready-made themes or your own colors, a background picture,
  fonts and text size. Settings page — your logo and website.
- **Canva**: optional. The easy way: in Canva click Share → Download → MP4, then on the app's
  Canva page click **Import / Replace MP4 File**. No developer account needed. Import a new
  MP4 whenever the design changes.

## Canva that updates by itself (optional, about 10 minutes, once)

The app can check your Canva design every 30 minutes and download a fresh video when it
changes. For that Canva needs a free "integration" made under your own account:

1. Sign in to Canva with the account that has the design, and go to **canva.com/developers**.
   Canva may first ask you to turn on two-step sign-in (a code from your phone); follow its steps.
2. Under **Integrations** click **Create an integration**. Choose **Public** (Private is only
   for Canva Enterprise). Name it, for example "Lobby Display", and accept Canva's terms. You
   don't need to submit it for review: it works for your own account as it is.
3. **Configuration**: copy the **Client ID** into the app's Canva page (first box). Click
   **Generate secret** and copy it into the second box straight away: Canva shows it only once.
4. **Scopes**: tick **Read** next to `design:meta` and next to `design:content`. Nothing else.
5. **Authentication**: add this redirect URL exactly: `http://127.0.0.1:37845/canva/callback`
6. In the app: paste the design's link, tick **Update automatically every 30 minutes**, click
   **Save**, then **Connect to Canva…**. Sign in and click **Allow**.

Lost the secret? Generate a new one in Canva, paste it in, Save and Connect again.

## Keep people out (optional)

Settings → **Lock**: set a PIN, write down the recovery code, turn the lock on. Leaving the
slideshow, opening the admin and quitting then ask for the PIN, and the Windows key,
Alt+Tab and Alt+F4 stop working while the slideshow covers the screen. For a laptop nobody
can use for anything else, see Help → *Locking the computer completely* (a separate Windows
account, or Windows' kiosk mode).

## Updates

Settings → Updates → **Install updates automatically** (on by default): once a night,
between 2 and 5 AM, the app installs a newer version from this page and restarts. Or click
**Check for updates** any time.

## Help

Every option in the app has a **?** next to it, and the **Help** page answers the common
questions. If something goes wrong, Help → *Something else went wrong* shows where the log
file is — send it along with a description.
