# Final Project: Build Something Useful With AI

## 1. What to build

In the audio notebooks the computer learned to **listen** (speech recognition, ASR 語音辨識) and to **speak** (text-to-speech, TTS 語音合成), and you talked with Gemini Live in real time. A **speech app** is the natural final project: an app that people would really want to use. You may also build an app with **other AI** of this course (language models, image generation and editing, or reinforcement learning 強化學習). Every final project is an **app**.

| When | What |
|---|---|
| **By the hand-in deadline** (see the course schedule) | **Hand in** everything with **one** Google Form (the teacher will post the link): your project title, two or three sentences on what it does and for whom, the AI techniques you use, your GitHub link and your demo video link |
| From the hand-in deadline until the review deadline | The **review Google Form** opens by itself. Review your classmates' projects with it (part 6) |

- **How it is scored**: your classmates read your GitHub page, watch your demo video, and score it (part 6).
- **In class** the teacher shows some speech apps to give you ideas: voice typing, meeting summaries, a daily news reader, English tutor apps, a restaurant voice agent, and meeting translation.
- **Hand in early, change it later.** You may fill in the form early, even with an unfinished project, and edit your answer at any time until the deadline, for example if your topic changes. The form keeps your latest answer, and it closes by itself at the deadline.
- **One email, three links.** At the start, the teacher emails you all three links of the final project. Keep this email:
  1. the **hand-in form**;
  2. a **read-only list of all projects**: every classmate's title, description, AI techniques, GitHub link and video link. You can open it at any time; it is updated a moment after each hand-in or edit. Its first row is an **example** from the teacher;
  3. the **review form**. It opens by itself at the hand-in deadline. Before that, the link only says that the form does not accept responses: this is normal. When it opens, you get one more email, with the same link.

There is **no sample code** for the final project. You do not need it: the lecture notebooks of this course already show every step you need, and part 3 tells you which one to start from.

## 2. Choose your topic

![What can you build?](images/fig1_project_ideas_en.png)

Your project is an **app**: a program that real people would want to use. You have two kinds of topics:

| Kind | What you do |
|---|---|
| **A. A speech app** (recommended) | an app in which speech is a core part |
| **B. Another AI app** | an app built on a language model, image generation and editing, or reinforcement learning |

You do not need to register your topic or ask for approval: you choose it yourself and give it in the hand-in form. Both kinds use the same README template, `README-Template.md`.

Whatever you choose, **you write the program yourself**: your own code that calls models or APIs. Making a picture, a song or a video on a commercial website is not a project.

**A. A speech app (recommended).** Speech must be a **core part** of it: the app listens, speaks, or both. Some ideas:

| Kind | The app… | Ideas |
|---|---|---|
| **Listen** | turns speech into text, then does something with it | voice notes → clean, well-written text; meeting minutes with a summary and action items; lecture captions you can ask questions about (RAG); voice commands for your midterm agent |
| **Speak** | turns text into natural speech | an article → a podcast with two hosts; a daily news reader in several languages; a read-aloud tool for documents (accessibility 無障礙); audio for language learning |
| **Talk** | listens and answers, as a conversation | an English speaking tutor; voice customer service (your midterm agent with a voice); a live interpreter for meetings; an interview practice coach |

A good topic **serves clear people for a clear purpose**, just like your midterm project. "A voice assistant for everything" is too wide; "a voice help desk for our lab's equipment bookings" is good. Growing your **midterm project** into a voice app is a great choice: it already has tools or RAG, and speech makes it much easier to use.

**B. Another AI app.** You may also build an app with other AI of this course:

| Kind | Ideas |
|---|---|
| **Language models** | an LLM fine-tuned for your field; an agent or RAG system that does a real job (a step beyond your midterm project) |
| **Image generation and editing** (生成與編修) | a tool that makes product pictures or posters from a description; an editor that changes or removes parts of a photo by an instruction; a consistent character for a picture book |
| **Reinforcement learning** (強化學習) | an agent that learns to play a game or to control a simple simulation |

The same rules apply as for a speech app: clear people, a clear purpose, and a demo video that shows your program really working.

## 3. Where to start

You already have working code for every part. Copy the parts you need from these lecture notebooks:

| Your app needs | Start from |
|---|---|
| Speech → text, then an LLM cleans, summarizes or translates it | The **Whisper ASR** notebook (section 8: Whisper + LLM editing) |
| Text → natural speech, in many languages and voices | The **TTS** notebook |
| A real conversation: listen, answer with a voice, interrupt | The **Gemini Live** notebook (and `tools/live_mic_chat.py`) |
| Tools or RAG behind the voice | Your **midterm project**, and units G-3 and H-1 |
| Another AI app (language models, image generation and editing, reinforcement learning) | The units of this course on that topic (LLM fine-tuning, agents and RAG, image generation and editing), the services' own documentation, and an AI coding tool |

**Free services you can use** (the same ones as in the lecture notebooks):

| Service | Speech → text | LLM | Text → speech | Notes |
|---|---|---|---|---|
| **School iAI** (NKUST) | `Asr` (Whisper large-v3-turbo) | `Furen-large` | `Speaker` | OpenAI format; `Asr` writes Chinese in simplified characters (convert with OpenCC) |
| **Gemini** (Google AI Studio) | `gemini-3.5-transcribe-live` | Gemini models | Gemini TTS (about 3 requests per minute) | Live API for real-time talk: `gemini-3.8-live`, `gemini-3.5-live-translate-preview` |
| **edge-tts** | | | 300+ voices, 70+ languages | no key needed; retry if it fails |
| **Groq** | Whisper large-v3 (fast) | open models | | free tier with daily limits |
| **On your own computer** | Whisper (transformers) | | Kokoro, Piper and other open-source TTS (TTS notebook, section 6) | no key; needs a GPU for big models |

`.env.example` in this folder lists the settings for these services. Free limits change often: check them in each service's console.

You may build the screen in any way: **Gradio** (recommended), another web framework, a desktop tool, a mobile app, or a LINE bot. As in the midterm project, **never put an API key in front-end or app code**.

## 4. Basic rules (everyone must do these)

1. **AI is the core part.** AI must be the **core part** of your project: speech for a speech app, or the AI of your topic for the others. **You write the program yourself**; content made on a commercial website is not a project.
2. **A public GitHub repository** with your code, a package list (`requirements.txt` or similar), `.env.example`, `.gitignore`, and a `README.md` written with **`README-Template.md`** in this folder.
3. **A demo video**, best kept **within about 3 minutes**, linked at the top of your README (part 5).
4. **No key in your repository.** `.env` must be in `.gitignore`. A key on GitHub can be stolen within hours.
5. **Voices with permission.** Record your own voice, or ask the people you record. If you clone a voice (聲音克隆), use only that person's own voice and their own spoken consent, never a synthetic one. Say in the video when a voice is synthetic.
6. **Fake data only**, as in the midterm project, or public data whose source you name.

## 5. What to hand in: your GitHub page is your report

![Hand in on GitHub, get scored by your classmates](images/fig2_hand_in_and_peer_review_en.png)

Your classmates score your project **from your GitHub page alone**. They do not have your keys or your GPU, so they cannot run your code. Your `README.md` is your report, and it must let a classmate understand what you did **within about two minutes**:

| Must have | Why |
|---|---|
| **One sentence under the title** | what your project does and for whom, so a classmate knows "What is this?" in five seconds |
| **A demo video** (within about 3 min) at the top | Speech apps must be **heard**: show a real user talking to your app, with sound (other topics: show the real input and output) |
| **Screenshots** | enough to show clearly what your app does (you may combine several screens into one image) |
| **1. The problem and who it is for** | the situation, the users (your "customers"), the problem today, your goal, and the strengths of your system |
| **2. What it does** | the main features in a few short lines |
| **3. How it works** | a **system architecture diagram** of your own system, and the models and services each part uses; the **technologies and frameworks** you used (language, APIs, libraries, user interface, where it runs); and **the hardest part** and how you solved it |
| **4. Results** | what works well, what does not and why, speed, what you would add next |
| **5. How to run it** | step by step, with `.env.example` |
| **6. AI tools used** | which AI tools you used |
| **7. References and credits** | papers, articles, documentation, models, data, voices and code from others, each with a link |

`README-Template.md` has all these parts: copy it into your repository as `README.md` and fill it in.

**Language of the README.** Your `README.md` must be **in English**, because your classmates come from different countries. A Chinese version is **optional but welcome**: put it in a second file, `README.zh-TW.md`, with the same parts, and link the two files at the top of each (the template has this line). Classmates score the English README; if you write only one README, write it in English.

**The demo video.** The rule for the video is simple: **a classmate who watches it must clearly understand what you built.** There is no fixed format. A good way is: **first show the app in use** in a real situation (who uses it, and what they do with it), **then explain your method and architecture** (which models and services do what). What you show, and how long each part is, is up to you; keep the whole video within about 3 minutes.

**One main video.** The hand-in form takes **one** video link: your **main demo video**, the one your classmates watch to score your project. If you made more videos (for example a longer demo or a second case), put their links in your README, under the main video.

**Language.** Your classmates come from different countries, so **narrate in simple English** (簡單的英文口語解說), even if your app is in Chinese. **English subtitles** (英文字幕) are recommended; an AI tool can make them for you. If your app works in Chinese, the demo part may show Chinese speech and Chinese text.

You may make the video in two ways:

- **Let an AI tool help you make it (recommended).** An AI tool can plan the parts, write the narration, read it with TTS, and put screenshots, recordings and captions together into a video. Give the AI your screenshots and screen recordings, or let an AI coding tool open your app and take the screenshots itself. If you do not know how, **ask the AI to teach you**, for example:

  ```text
  I built a speech app for my course final project (describe it in one or two sentences).
  I need a demo video of about 3 minutes: first my app in use with its real sound, then how it works (the method and the architecture).
  I use Windows and have these screenshots and a screen recording: (list them).
  Teach me step by step how to make the video with free tools, write simple English narration
  and English subtitles for each part (my app is in Chinese, so the demo part has Chinese speech),
  and tell me which parts you can make for me.
  ```

- **Or record it yourself.** Record your screen with the app's sound and your voice, for example with OBS Studio (free, Windows and Mac) or the Xbox Game Bar on Windows (Win + G).

Either way, the demo part must use your **real app with its real sound** (other topics: its real output), not a made-up animation. Watch the whole video once before you upload it, and check that every voice can be heard.

**Put the video in your README.** A video cannot be placed in a GitHub repository like a normal file and played there, so upload it to one of these places and put a link (or a player) at the top of your README:

| Where | Best for | Size limit |
|---|---|---|
| **YouTube** (recommended) | any video, also long or high quality | none for a 3-minute video |
| **GitHub attachment** | a small MP4 that plays inside the README page | **10 MB** (a free GitHub account) |
| **Google Drive** | if you cannot use YouTube | none for a 3-minute video |

**A. YouTube (recommended).** Uploading is not hard.

- **Format**: an **MP4** file (H.264 video, AAC sound) works best. This is what OBS, the Xbox Game Bar, CapCut, Clipchamp and most AI video tools save, so you usually do not need to convert anything. YouTube also takes MOV and WebM.
- **What you need**: a Google account (your school account or your own). The first time, YouTube asks you to create a **channel** (頻道): just accept the name it suggests.
- **After uploading**, YouTube needs a few minutes to process the video; for a 3-minute video this is usually quick. You can choose **Unlisted** while it uploads.
- **Subtitles**: you can burn them into the video, or upload an `.srt` subtitle file (字幕檔) in YouTube Studio → **Subtitles**.

1. Go to <https://studio.youtube.com>, click **Create → Upload videos**, and choose your MP4.
2. Fill in a title, answer "No, it's not made for kids", click **Next** to the last page, and under **Visibility** choose **Unlisted** (不公開): only people with the link can watch it, and it does not appear in search. Click **Save**.
3. Copy the video link, for example `https://youtu.be/AbCdEf12345`. The part after the last `/` (`AbCdEf12345`) is the **video ID**.
4. In `README.md`, paste this line and replace both `VIDEO_ID`s with your video ID. GitHub cannot play YouTube inside the page, so this line shows the video's picture, and a click on it opens YouTube:

   ```markdown
   [![Watch the demo video](https://img.youtube.com/vi/VIDEO_ID/hqdefault.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)
   ```

**B. GitHub attachment (small files only).** A 3-minute video is often larger than 10 MB; make it smaller first (for example 720p, or ask an AI tool how to compress it), or use YouTube.

1. On your repository page on GitHub, open the **Issues** tab and click **New issue** (you do not need to create it).
2. **Drag your MP4 into the comment box.** GitHub uploads it and writes a link like `https://github.com/user-attachments/assets/1a2b3c…`.
3. Copy that link, then close the issue page without submitting.
4. In `README.md`, paste the link **alone on its own line**. GitHub shows a video player there.

**C. Google Drive.** Upload the MP4, click **Share**, set **General access** to **Anyone with the link**, copy the link, and put it in your README as a normal link:

```markdown
**▶ [Watch the demo video](https://drive.google.com/your-link)**
```

Whichever you choose, **open your README in a private (incognito) browser window** and check that the video plays without logging in.

**Put the screenshots in your README.** Unlike the video, screenshots go **inside your repository**, in a folder named `images/`:

```text
my-project/
├── README.md
├── app.py
└── images/
    ├── screen1.png
    ├── screen2.png
    └── screen3.png
```

1. Take the screenshots (Windows: **Win + Shift + S**; Mac: **Cmd + Shift + 4**) and save them as PNG files in `images/`. Use short English file names with no spaces, such as `screen1.png`.
2. In `README.md`, show an image with `![a short description](images/screen1.png)`. The path is **relative** (相對路徑) to `README.md`, so do not write `C:\Users\...`: that path exists only on your computer.
3. To put three screenshots side by side, use a table, as in `README-Template.md`:

   ```markdown
   | Main screen | A typical result | A tricky case |
   |---|---|---|
   | ![main](images/screen1.png) | ![result](images/screen2.png) | ![tricky](images/screen3.png) |
   ```

4. Upload the `images/` folder together with `README.md`, then open your repository page on GitHub and check that every image shows. A broken image is almost always a wrong path, a file that was not uploaded, or upper and lower case that do not match (`Screen1.PNG` is not `screen1.png` on GitHub).

Keep each image small (under about 1 MB); crop it to the part that matters. A diagram for "How it works" goes into `images/` in the same way.

**How to hand in.** Fill in the **hand-in Google Form** (the teacher will post the link) by the hand-in deadline: choose your student ID and name from the class list, then give your project title, two or three sentences on what your project does and for whom, the AI techniques you use (check all that apply), your GitHub link and your demo video link. Sign in with your **school Google account**, and use the same account for the review form later. You may hand in early and edit your answer at any time until the deadline: open the form again with the same account and click **Edit your response**. The form closes by itself at the deadline. We use the version in your repository at the deadline; later changes do not count. If you have never used Git, follow section 6.3 of the midterm project guide: an AI coding tool can upload your project for you.

## 6. How it is scored: by your classmates

Your final project grade has two parts:

| Part | Points | How |
|---|---|---|
| **Your project** | 90 | the average of the scores from your classmates and from yourself (below), × 0.9 |
| **Your reviews** | 10 | you review **every** classmate's project with the review form. **If we do not receive your review form, you get 0 of these 10 points.** |

At the hand-in deadline, **the review Google Form** (the third link in the first email) opens by itself, and an email tells the whole class. Everyone fills in this same form once, and may edit the answer until the review deadline (see the course schedule). The form **closes by itself at the review deadline; late reviews are not accepted.** It has one page per project, with the student's name, the project title, and its GitHub and video links. On each page, read the README, watch the video, and score two criteria in a small table: **click one button, 1 to 5 stars, in each row**. The two criteria count equally:

| Criterion (each counts equally) | What to look for |
|---|---|
| **1. Idea** | Is it useful or interesting? Would real people want to use it? |
| **2. Results and presentation** | Does the video clearly show it really working on real input (real speech for a speech app)? Is it technically challenging, for example several models working together, real-time use, noisy or mixed-language input, your own data or a tuned model? Are the hard cases handled? Can a classmate understand the project from the README and the video in a few minutes? |

Your classmates cannot run your code, so they judge your technique **from what your README and video show**. Show the hard parts clearly.

**No demo video, or the video link does not open: Results and presentation gets at most 1 star.**

**How many stars?** For each criterion:

| Stars | When to give them | Score |
|---|---|---|
| ★ or ★★ | the basic functions work | 80 or 85 |
| ★★★ | well done | 90 |
| ★★★★ or ★★★★★ | very well done | 95 or 100 |

Every star count is worth a score out of 100, starting from 75 (75 + 5 × stars).

One classmate's score for your project is the average of the two criteria. For example, 4 and 5 stars give (95 + 100) / 2 = 97.5. Your project score is the average of all these scores, your own included (after dropping one highest and one lowest score), × 0.9.

- **No project, no project points.** If you do not hand in a GitHub project by the deadline, your project gets **0 points**. The hand-in form closes by itself at the deadline, and late hand-ins are not accepted. Projects that were not handed in, or whose GitHub link does not open, are **not in the review form**, so nobody has to score them. (You can still earn the review points by reviewing the others.)
- Your own project is in the form too: score it honestly. This is your **self-assessment** (自評), and it counts in the average like every other score.
- For each project, **one highest and one lowest** score are dropped before the average is taken, so one very high or very low score cannot change the result much. If several scores tie for the highest (or the lowest), only one of them is dropped; the others still count. For example, the scores 100, 100, 95, 90 and 80 drop one 100 and the 80, and the average is (100 + 95 + 90) / 3 = 95.
- Review honestly and carefully: read every README and watch every video before you score it.
- **The teacher checks the reviews.** A program looks for signs of careless reviewing, for example the same stars for every project, scores that have nothing to do with how good the projects are, or a self-score much higher than the class's. The teacher then reads those reviews. **Careless reviews can lose some or all of the 10 review points.**
- The teacher checks the basic rules of part 4. A project that breaks them (for example, no video, or a key in the repository) loses points or is not reviewed.

## 7. Before you hand in

- ☐ AI is the core part of my own program (speech for a speech app).
- ☐ I filled in the hand-in Google Form with my school Google account by the deadline, and my latest answer has the right title, description, GitHub link and video link.
- ☐ My repository is public, and the link opens in a private (incognito) window.
- ☐ My README follows `README-Template.md`: one sentence under the title, demo video link at the top, 3+ screenshots, the problem and who it is for, what it does, how it works (architecture diagram, technologies and frameworks, the hardest part), results, how to run, AI tools, references and credits.
- ☐ My `README.md` is in English (a Chinese `README.zh-TW.md` is optional), and the two files link to each other if I wrote both.
- ☐ My demo video (made with an AI tool or by me) is narrated in simple English (English subtitles if possible), first shows the app in use (with real sound), then the method and architecture, is not too long (within about 3 minutes), and opens without logging in.
- ☐ My repository has `.env.example` and `.gitignore`, and NOT `.env`. No key is in any file.
- ☐ Every recorded voice is mine or used with permission; synthetic voices are said to be synthetic.
- ☐ After the deadline: I reviewed every classmate's project with the review form (10 points).

## Reference material

`FYR-參考/` has two longer documents for ideas: **Speech + LLM application scenarios** (18 scenarios in six areas, with how to pick a topic), and an older **voice typing project plan** (Groq Whisper + Gemini, with a full design for cleaning up speech-to-text output).

## 中文摘要

- **題目兩類，都是應用**：
  - A. 語音應用（建議）：用課程語音單元學到的「聽」與「說」，做一個真正有人想用的 App。
  - B. 其他 AI 應用：語言模型、圖片生成與編修，或強化學習。
- **一定要自己寫程式**：在商業網站上做出來的圖片、音樂或影片不算專題。不提供範例程式，從課程講義複製需要的部分即可。
- **時程**：
  - 不需要先登記題目，也不需要老師同意。繳交截止日之前填**一份** Google 表單，一次交齊：題目、兩三句說明、用到的 AI 技術（可複選）、公開的 GitHub 網址與影片連結。
  - 可以提早填，作品還沒完成也可以；截止前隨時都能修改答案，例如換題目。表單在截止時會自動關閉。
  - 一開始老師會寄一封信，裡面有期末專題的三個連結，請保留這封信：繳交表單、「全班作品一覽表」（唯讀，隨時可以看到每位同學的題目、說明、AI 技術、GitHub 與影片連結，第一列是老師的範例），以及互評表單。
  - 互評表單在繳交截止時自動開放，開放前點進去只會顯示「不接受回應」，這是正常的；開放時會再寄一封信通知，連結相同。每件作品一頁，標示 P01、P02… 編號、同學姓名與題目。互評截止前可以修改答案。
  - 繳交表單與互評表單都會在截止時自動關閉，遲交一律不收。
- **README 就是報告**：
  - 必須用英文寫，中文版 README.zh-TW.md 可選、歡迎。
  - 要讓同學在兩分鐘內看懂。
  - 用 README-Template.md：標題下一句話說明、影片、截圖（能說清楚即可）、使用情境與對象、主要功能、怎麼運作（系統架構圖、技術與框架、最難的部分）、結果、怎麼執行、AI 工具、參考資料。
- **截圖**：放在 repo 的 images/ 資料夾，README 用相對路徑 `![說明](images/screen1.png)` 顯示。
- **示範影片**：
  - 格式不限，總長大約 3 分鐘以內。建議先展示使用情境（真實的聲音或真實的輸入與輸出），再介紹方法與架構；要展示哪些內容自由發揮。
  - 繳交表單只能填**一支**主要的示範影片（同學評分看這一支）；其他影片的連結放在 README 裡。
  - 用簡單的英文口語解說，最好加英文字幕；中文應用的示範段落可以出現中文。
  - 建議請 AI 協助製作，也可以自己錄。
  - 建議上傳 YouTube（MP4 即可，操作不難）並設為「不公開」，在 README 用縮圖連結；10 MB 以下的小檔也可用 GitHub 附件直接播放。
- **成績**：
  - 作品 90 分：同學只看 GitHub 互評，點子、成果與呈現兩項各給 1–5 顆星。1–2 顆是基本功能可用，3 顆是做得不錯，4–5 顆是做得很好；沒有影片或影片打不開，成果與呈現最多 1 顆星。自己的作品也要評（自評），自評分數和同學的分數一起算平均。星數換算為 80、85、90、95、100 分後取平均，去掉一個最高分與一個最低分後再平均（同分的只去掉一個，其他照算），乘 0.9。
  - 評分他人 10 分：沒交互評表單就是 0 分。老師會用程式檢查評分是否認真（例如每件都給同樣星數、分數和作品好壞無關、自評遠高於全班），再由老師看過；亂評會扣掉部分或全部的 10 分。
  - 沒交 GitHub 專案者作品分為 0，也不會出現在互評表單上。
- **其他規定**：金鑰不可上傳。
