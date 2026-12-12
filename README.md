# Communication City · LearnwithNitin

**Real English for real places.** A free, interactive English communication tool for students in Grades 6–8, by [LearnwithNitin](https://www.facebook.com/LearnwithNJ/).

![Communication City preview](preview.png)

Students take a placement test, practise real-life conversations in ten everyday places at their own level, and take a final test to see how much they have improved. Teachers see their whole class's progress on a simple dashboard.

---

## What's inside the tool

- **Placement test:** 12 questions across listening, reading, writing and speaking. In each skill the questions go from easy to hard, and harder questions count for more. The score sets the student's level: Beginner, Intermediate or Advanced.
- **10 places × 3 levels:** School, Making friends, Railway station, Airport, Market, Restaurant, Phone calls, Doctor & pharmacy, Asking directions and Emergencies. Each place has 6 steps:
  1. **Learn:** key phrases with audio, plus record-yourself shadowing
  2. **Listen:** a model conversation
  3. **Practise:** ordering, gap-fill and listening tasks, each with an explanation
  4. **Speak:** a role-play with feedback on the task, polite tone and full sentences
  5. **Write:** a real writing task with a checklist and a model answer
  6. **Mini-check:** earns a passport stamp
- **My mistakes:** wrong answers are saved for review until the student gets them right.
- **Final test and report:** before-and-after scores for each skill, the new level, a result code for the teacher, and a **certificate** students can save and share on WhatsApp.
- **Teacher dashboard:** a demo class with sample data, plus a "My class" view. Teachers paste in students' result codes to see levels, skills, places and each student's progress.
- **Safe for children:** no sign-up, no ads and no personal data collected, only anonymous visit counts. Progress is saved only in the student's own browser.

---

## Files in this folder

| File | What it is |
|---|---|
| `index.html` | The whole tool: one self-contained page |
| `preview.png` | The image shown when the link is shared on Facebook or WhatsApp (1200 × 630) |
| `logo.png` | The LearnwithNitin logo |
| `favicon.png` | The small icon in the browser tab |
| `apple-touch-icon.png` | The icon when saved to an iPhone or iPad home screen |
| `icon-192.png`, `icon-512.png` | App icons for Android and Chrome |
| `manifest.webmanifest` | Lets students install the tool on their phone like an app |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |
| `README.md` | This guide |

---

## How to publish it free on GitHub Pages

You don't need to know any coding.

1. **Create a GitHub account** at <https://github.com> if you don't have one.
2. **Create a new repository.** Click **+ → New repository** and name it exactly `communication-city`. Choose **Public**, then click **Create repository**.
3. **Upload the files.** On the new repository page, click **uploading an existing file**. Drag in **all** the files from this folder. On Windows and Mac, `.nojekyll` may be hidden; it's optional, so skip it if you can't see it. Click **Commit changes**.
4. **Turn on GitHub Pages.** Go to **Settings → Pages**. Under **Branch**, choose `main` and `/ (root)`, then click **Save**.
5. **Wait 1–2 minutes.** Your tool will be live at:
   `https://YOUR-GITHUB-USERNAME.github.io/communication-city/`

### Make the Facebook preview work (important)

Facebook needs the full web address of the preview image.

1. In your repository, open `index.html` and click the ✏️ pencil icon to edit it.
2. Near the top, replace **`YOUR-GITHUB-USERNAME`** with your actual GitHub username. It appears in **3 places**: `og:url`, `og:image` and `twitter:image`.
3. Click **Commit changes**.
4. Open the **Facebook Sharing Debugger** at <https://developers.facebook.com/tools/debug/>, paste your tool's link, and click **Scrape Again**. You should see the preview image, title and description.

> If you use a different repository name, or later connect your own domain such as `communicationcity.in`, use that address in the same 3 places instead.

---

## Sharing tips

- **Facebook:** post the link with a short video of a student using the tool. Facebook shows the preview image automatically.
- **WhatsApp:** once the tool is on your own address, a student's **Share on WhatsApp** button automatically includes a link back to the tool.
- **On phones:** students can add it to their home screen. In Chrome, use **⋮ → Add to Home screen / Install app**. On iPhone, use Safari **Share → Add to Home Screen**.

---

## Browser support

- Works in all modern browsers on phones, tablets and computers.
- **Speaking (microphone)** works best in **Google Chrome** on Android and desktop. If the microphone isn't available, students can type their answers instead.
- **Spoken audio** uses the device's built-in voices. Indian English voices are chosen when the device has them.

---

## Changing the content

All lesson content is inside `index.html`, in the `<script>` near the bottom:

| Look for | What it holds |
|---|---|
| `TESTS` | The starting test (`A`) and final test (`B`) |
| `MODS` | The 10 places, each with levels `1`, `2` and `3`: phrases, conversation, practice, role-play and mini-check |
| `WRITE` | The writing task for each place and level |
| `EXPL` | The explanation shown after each question |

Edit the text between the quotation marks, commit the change, and the site updates within a minute or two. Keep a backup copy before making big changes.

---

## Privacy

Communication City does not collect, send or store any personal data on a server. A student's nickname, scores and progress are saved only in their own browser on their own device. Students can clear them at any time with **Start over**. Teachers only see results that students choose to send them as a result code.

---

© 2026 LearnwithNitin · Learn • Create • Grow · <https://www.facebook.com/LearnwithNJ/>
All rights reserved.
