<img src="assets/banner.svg" alt="Lockin. A padlock watches the reel count go from 20 to 40 to 60 and gets crosser, then cheers when you leave." width="100%">

Lockin is an Android app that counts the reels and Shorts you scroll, watches the time go, and sends a small padlock to tell you about it. He never blocks anything and never asks "are you sure?" before an app opens.

**[Download Lockin 0.3.2](https://github.com/NishDs-06/lockin-app/raw/main/lockin-5.apk)** for Android 10 or newer

## He has moods

<img src="assets/moods.svg" alt="Seven moods of the padlock: hello, under your limit, focus time, close to it, over it, way over it, you left." width="100%">

- **Every 20 reels** he pops up with your count. Tap **I'm done** and he throws confetti while you leave.
- **At your daily limit** a card slides in, then leaves by itself after 8 seconds.
- **When an exam is close** he brings it up right as you open Instagram.
- **When you do well** he celebrates: finished focus rounds, good days in a row, exams done.

You can also swap him for a character you design yourself.

## What you get

| | |
|---|---|
| **Today** | Time on the apps you picked, reels, XP and your streak |
| **Graphs** | Time per day, your worst hours, reels per day |
| **Goals** | A daily limit you set, exams and assignments, hours on a skill, focus rounds |
| **Friends** | A weekly leaderboard, if someone runs the sync service on their own laptop |

## Your data stays yours

- There is no account, no ads and no company server.
- Everything is stored encrypted on your phone. It leaves only if you connect a laptop yourself.
- Once a day on Wi-Fi, Lockin asks this page if there is a new version. It sends nothing about you.

## Install it

Lockin needs **Accessibility** access to count reels, and scam apps abuse that same permission. So in some countries, India included, Google blocks downloads like this one. Installing from a computer works:

1. On your phone, turn on **Developer options**, then **USB debugging**, and plug it into a computer.
2. Download the app above, and get [`adb` from Google](https://developer.android.com/tools/releases/platform-tools).
3. Run `adb install lockin-5.apk`
4. Open Lockin and follow **You**, then **Finish setting up**.
5. Turn USB debugging off again.

<details>
<summary><b>Does it read my screen?</b></summary>
<br>

It listens only to the apps you pick, plus Instagram and YouTube to count reels. It sees that a reel moved, not what was in it, and it never reads or saves text from another app.

</details>

<details>
<summary><b>The phone says "App was denied access"</b></summary>
<br>

That happens when the app came from a browser. Hold the Lockin icon, open **App info**, tap the three dots and choose **Allow restricted settings**.

</details>

<details>
<summary><b>Will it drain my battery?</b></summary>
<br>

It runs no timers while you use other apps. Inside an app you picked, it takes one quick look every 4 seconds, and about one a second while reels are open.

</details>
