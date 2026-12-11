# NoCap

**Premium AI. Free for students. No cap.**

NoCap is a desktop-style AI app for students with every top model in one place, for chat and code. It's free because short sponsored breaks play while the model thinks, and every break earns the student credits for premium models.

![NoCap website](assets/site_hero.png)

🎬 **Demo video:** [assets/NoCap-demo.mp4](assets/NoCap-demo.mp4)

## What's in the demo

- **Working chat** with live models through [Puter.js](https://docs.puter.com/) (no API key needed). If live models can't be reached, it falls back to scripted demo answers.
- **Chat and Code modes**, each with its own chat history
- **Model picker**: premium models cost credits, fast models are free
- **Sponsored breaks** under the answer while the model thinks: video, interactive demo, survey and podcast formats
- **Credits wallet**: breaks add credits, premium answers spend them
- **Memory**: the app learns interests from chats and picks ads to match, with "Why this ad?" on every ad. Students can see and delete everything.
- **Ad strip** above the text box and an **end card** after every answer

| A break plays while the model thinks | The answer, with credits added |
|---|---|
| ![Break](assets/app_break.png) | ![Answer](assets/app_answer.png) |

All brands shown in ads are fictional.

## Run it

It's one static file. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy on GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root. The site goes live at `https://<your-username>.github.io/nocap/`.

## Change the name

The product name appears as text throughout `index.html`. Search and replace `NoCap`.

---

Built for students, by students.
