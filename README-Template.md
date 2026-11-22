# (Your Project Title, e.g. "LabDesk Voice: Book Lab Equipment by Talking")

**English** | [中文](README.zh-TW.md)

<!-- README.md must be in English. A Chinese version is optional: copy this file to README.zh-TW.md, translate it
     (an AI tool can help), and change its line above to  [English](README.md) | **中文**
     If you write only README.md, delete the language line. -->

> (One sentence: what it does and for whom. e.g. "A voice help desk that lets students in our lab book equipment and ask about lab rules, in Chinese or English.")

<!-- How to use this template: copy it into your repository as README.md, replace every (…) with your own text,
     and delete these comments. Keep it short: a classmate should understand your project within about two minutes. -->

## Demo Video

[![Watch the demo video (1 min 50 s)](https://img.youtube.com/vi/VIDEO_ID/hqdefault.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)

<!-- YouTube: replace both VIDEO_IDs with your video ID (the part after youtu.be/), and write your video's real length.
     GitHub attachment (10 MB or less): delete the line above and paste the https://github.com/user-attachments/assets/… link alone on its line.
     Google Drive: delete the line above and write  **▶ [Watch the demo video](your Google Drive link)**
     See part 5 of the guide for the steps.
     The video: made with an AI tool (recommended) or recorded yourself; narrated in simple English, English subtitles
     if possible; within about 3 minutes; no fixed format: first show the app in use with its real sound,
     then explain the method and the architecture.
     Check that it plays in a private (incognito) window, and that the sound can be heard. -->

## Screenshots

<!-- Use as many screenshots as you need to show clearly what your app does, for example the main screen and a typical
     result. You may combine several screens into one image. Save them as PNG in a folder of this repository
     (e.g. images/) and upload that folder too. Paths are relative to README.md (images/screen1.png),
     never a path on your computer such as C:\Users\... -->

![(What this screenshot shows)](images/screen1.png)

## 1. The Problem and Who It Is For

| | |
|---|---|
| The situation | (When and where does the problem happen? e.g. "During an experiment, a student's hands are busy and they need to check the safety rules or book the next free slot.") |
| Who uses it | (The users, your "customers". e.g. "Students and assistants of our lab, on a phone browser.") |
| The problem today | (What is slow, hard or annoying now? e.g. "They must stop, take off their gloves, and look through a long PDF and a shared sheet.") |
| My goal | (What should be better with your app? Measurable if you can. e.g. "Book or cancel a slot in one sentence, in under 10 seconds.") |
| Its strengths | (What can your system do, and what makes it better than the way people do it now? e.g. "It knows our real equipment list and bookings, saves a booking in one sentence, and works hands-free.") |


## 2. What It Does

<!-- The main features, 3 to 6 short lines. -->

- (e.g. Book, cancel and list equipment slots by voice.)
- (e.g. Answer questions about the lab rules, with the rule number.)
- (e.g. Speak the answer back, in the language of the question.)

## 3. How It Works

### System architecture

<!-- Required: one diagram (an image) of YOUR OWN system: its main parts, and how data flows between them.
     You may draw it with draw.io, PowerPoint, Mermaid, or ask an AI tool to draw it. -->

![System architecture](images/architecture.png)

(2–4 sentences: what each part in the diagram does, and which model or service it uses.)

### Technologies and frameworks

| | What I used |
|---|---|
| Language | (e.g. Python 3.11) |
| Speech models and APIs | (e.g. School iAI Asr, Gemini Live API, edge-tts) |
| LLM, agent or RAG | (e.g. Furen-large through the OpenAI library, LangChain, ChromaDB) |
| User interface | (e.g. Gradio 5, Streamlit, a web page, a LINE bot) |
| Other libraries and tools | (e.g. PyTorch, FFmpeg, OpenCC) |
| Where it runs | (e.g. my laptop, Google Colab T4, Hugging Face Spaces) |

### The hardest part

(Required: the hardest technical problem you met, and how you solved it, in 3–5 sentences.
e.g. "Answers were too long to listen to, so the agent now answers in two sentences and shows the details on the screen.")


## 4. Results

- **What works well**: (…)
- **What does not work yet, and why**: (…)
- **Speed**: (e.g. about 3 s from the end of speech to the first sound of the answer)
- **What I would add next**: (…)


## 5. How to Run It

1. Install the packages: `pip install -r requirements.txt`
2. Copy `.env.example` to `.env` and put your own keys in it. **Never upload `.env`.**
3. Run: `python app.py`, then open the link it prints.

(Anything special: a GPU, a microphone, the browser to use…)

## 6. AI Tools Used

(Which AI tools you used, e.g. ChatGPT, Claude Code, Gemini CLI, GitHub Copilot.)

## 7. References and Credits

<!-- Everything you used that is not yours, each with a link. -->

- **Papers, articles and tutorials**: (e.g. [Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)](https://arxiv.org/abs/2212.04356))
- **Documentation**: (e.g. [Gemini Live API](https://ai.google.dev/gemini-api/docs/live))
- **Models and services**: (e.g. School iAI Asr and Furen-large, edge-tts)
- **Data**: (made up by me / public data from …, with its license)
- **Voices**: (my own voice / classmates who agreed / synthetic voices from …)
- **Images and icons**: (my own / from … with its license / made with an AI tool)
- **Code from others**: (repository link, and what you took from it)
