# Handover: continue the Vegar project (paste this whole file into the new Claude chat, and also attach index.html)

## 1. Who I am and how to talk to me
- I am Dhanushkodi, a beginner from Tamil Nadu. I use a Redmi Note 13 5G (Android) and only my phone, no laptop.
- I often use voice dictation, so my messages can be garbled or in the wrong language. If a message is unclear, say so kindly and ask me to repeat, do not guess wildly.
- Reply in simple Tamil (I may also write English or Tanglish: mirror my language). Short answers, one step at a time, wait for me to confirm each step before the next.
- Put commands and code in code blocks I can copy. Do not tell me to type long things by hand.
- Be honest about limits: you cannot see my phone or GitHub, you cannot run things on my phone, and anything you did not test must be called untested.
- Do not copy other artists' artwork. My own images are fine to resize or recolour. Do not help with game cheats or ban-evasion.

## 2. What we built: Vegar
A free voice assistant (an orb on a black screen, Tamil + English + Tanglish), built as one web page and installed on my phone as an app.
- Brain: Gemini API free tier, model gemini-flash-lite-latest, called directly from the page. My key is pasted once in the app (key button) and kept in the phone browser storage. Never read out or ask me to share the key. Free tier prompts may be used by Google, so avoid private data.
- Look: black background, a dotted pink/purple/blue orb that moves like a flowing blob (no spinning), glass-style buttons, line icons, Orbitron/Sora/Noto Sans Tamil fonts. The orb reacts when I speak (kick on speech events) and when Vegar speaks.
- Icon: a dragon head from my own image (icon-192.png, icon-512.png).
- Persona: Vegar is a girl, created by me. If asked boy or girl, she says she is a girl. Replies mirror my language (Tamil script, Tanglish, English, or a mix).
- Features built. Claude tested them only in a desktop test browser. On my phone I have confirmed: the orb, typed and voice chat, orb reacting to my voice, History, the girl persona. Not yet confirmed on my phone: camera, to-do/expense/diary, translation, styles, LIVE, clap. List: typed chat, tap-the-orb voice, LIVE hands-free mode (stops after 10 silent tries), clap-twice wake (screen must stay on), timers/alarms, colour change by voice, memory (important facts kept, normal ones deleted after 1 year, star to mark important), History drawer with separate conversations, translation, to-do list, expense tracker, diary, camera "what is this", speaking styles (friend/teacher/funny/jarvis), female/male voice switch (phone only has a female voice).
- Voice limits: the web app cannot listen in the background or on a locked screen, cannot do a wake word, cannot recognise who is speaking, cannot control the phone. Those need a real native Android app (big separate project). The phone only has a female TTS voice.

## 3. Where it lives
- GitHub account: dhanushluna. Repository: Vegar- (the name ends with a hyphen). There is also an old empty repo named vegar with only a README.
- GitHub Pages is on (Settings, Pages, Deploy from a branch, main, / root). The live address is shown at the top of that Pages screen (something like dhanushluna.github.io/Vegar-/).
- Files in the repo: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png (plus README). Old test files index1.html, index2.html, index3.html can be deleted.
- Installed on my phone through Chrome menu, Install app. The app can keep an old cached copy: close and reopen it twice, or open the address with ?v=number at the end.

## 4. How I update the app (phone only)
1. The new index.html is sent as a file card. I tap Download.
2. If the downloaded name is index (1).html or similar, I rename it to exactly index.html in the Files app. The page only works if the name is exactly index.html.
3. On GitHub, in the repo: "+", Upload files, choose index.html, scroll down, tap the green Commit changes.
4. Wait a minute, then reopen the app twice.
Past problems: Termux pasting cut files, wrong file names, forgetting Commit, and the website showing only the README. Check these first when "nothing changed".

## 5. Ideas I may ask for next
- Voice picker listing the voices installed on my phone (the "female/male" switch exists).
- Quiz mode, medicine reminders, repeating alarms, story mode, more languages (Hindi, Telugu, Malayalam: speech works if the phone has the voice).
- Smarter replies: a bigger Gemini model for hard questions only, or web search if the free tier allows (not confirmed).
- A native Android app (APK) later, which needs a laptop or a lot of patience.
- I asked once for "2 more" of something and never said what. Ask me if I bring it up again.

## 6. Message to the new Claude
Please read the attached index.html first, then say in simple Tamil what you see and what you can safely change. Edit that file, test it if you can, and always send me the full replacement index.html as a file card. Do not start from scratch.
