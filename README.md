# LinguaDragon – Local Translator 🐉

Follow Japanese or English speech with live Chinese captions on your Mac. In **AI Interview**, select a question to get a short Japanese answer with furigana, then read a longer follow-up when you're ready. You can also follow the conversation from your phone.

**Apple Silicon · macOS 26+ · Chinese interface**

**[Download LinguaDragon Local 1.2 for Mac · App + source (ZIP)](https://github.com/Emersonyy/linguadragon-local/raw/refs/heads/main/LinguaDragonLocal-1.2-GitHub.zip)**

The archive includes the Mac app, Swift and C source files, a build script and third-party notices. You only need Xcode if you want to rebuild the app.

### What's new in 1.2

Prepare questions from multiple interview scripts in one folder. Each file gets its own set of questions and follow-ups. Check the passage and question counts for each file, then retry only the files that failed.

## Start translating

1. Extract LinguaDragonLocal-1.2-GitHub.zip, move **LinguaDragonLocal.app** to Applications and open it. The bundled app is ad-hoc signed and not notarized by Apple. If macOS blocks it, review the source and the options in **System Settings → Privacy & Security**.
2. Open **离线设置 / 下载语言包**. Prepare speech recognition for Japanese or English and download the corresponding translation pack to Simplified Chinese. For your own replies, also prepare Chinese → Japanese or Chinese → English.
3. Choose **声音来源** (audio source) and **对方语言** (speaker language). Click **开始翻译** and grant the requested permission. Use **查看演示** to explore the interface without live audio.

| To hear | Choose | Setup |
| --- | --- | --- |
| A meeting, lecture or video playing on the Mac | System audio | Allow screen and system audio capture, then select the app or screen in the macOS picker. |
| Someone speaking nearby | Microphone | Allow microphone access. For an external mic, first choose it in System Settings → Sound → Input. |

Stop translation before changing sources or input devices. The app listens to one source at a time and does not identify individual speakers.

## Live captions and Japanese recognition

The main view shows the original speech and a Chinese preview while the speaker is talking. The preview can change before the sentence is finalized. Use **窗口置顶** to keep the window above other apps. The **不透明度** slider adjusts the main window from 35% to 100% and remembers your choice.

Choose **桌面字幕模式** for a transparent floating window with Chinese captions.

| Gesture | Action |
| --- | --- |
| Drag the text | Move the caption window |
| Drag the bottom-right corner | Resize the caption area |
| Scroll over the text | Adjust the font size |
| Click once | Choose black or white text, close captions or return to the main window |
| Double-click | Show the main window |

For technical Japanese, enable **日语片假名增强** in offline settings. It uses terminology hints, the previous five segments and terms extracted from reference documents. Add recurring corrections one per line, such as `ミュテックス=ミューテックス`. Remove a line to undo that rule. The rules are saved locally.

## AI Interview (1.2)

Open **AI 面试**. Manual mode is the default. You can listen and translate without requesting an answer for every sentence.

### Prepare from multiple documents

1. Enter the role or research area, key terms and your own experience. Distinguish your work from the requirements of a job or the findings of a paper.
2. Put your notes in a dedicated folder and choose **选择稿件文件夹**. Keep the reference toggle on. Open **查看明细** to check file names, extracted passages, question counts and reading warnings.
3. Click **提前备答 · Codex**. The app processes each readable file separately and groups the resulting questions by file name. Expand a question to read its answer. You can stop preparation and keep completed results, or use **重试失败项** to retry only the files that failed.
4. After changing the files, click **重新读取** and prepare again. Preparation uses Codex allowance for each file. You can skip it and ask a new question directly.

For example, a document listing three preferred placements can lead to separate questions about their order, why you chose the first one and how your experience fits it. A question asking for the list needs a different answer from a follow-up asking why.

**Supported files** include text-based PDF, Word (.doc and .docx), Markdown (.md and .markdown) and UTF-8 .txt. Run OCR on image-only scans first. Export slides to a searchable PDF. The app indexes text locally and uses keyword matching. Preparation samples up to 20 passages across each file, so long documents may contain questions it misses.

### Answer a question

- **Choose a caption.** Start translation, open **选句** and click **回答此句**. If recognition split the question, select the last fragment. The app includes up to three preceding segments and their available translations, plus recent suggested answers to help resolve follow-ups.
- **Answer before the sentence ends.** Click **立即回答** to use the current live caption, or type a question in the input box.
- **Enable automatic replies** with **开始自动回答**. The app looks for question cues in live speech. **暂停自动回答** stops automatic requests while captions continue.
- **Review the result.** The first line is a short spoken answer. **接着说** adds a longer continuation below it without replacing the opening. Both include Japanese readings and Chinese translations. Choose **仅短答** to skip the continuation. Use **问答** to revisit an answer, inspect its context or regenerate it.

A matching prepared answer can appear immediately. For a new question, an available Apple Intelligence model can draft the opening while Codex works in parallel. The first usable opening stays visible. Codex generates the continuation separately. Speed depends on the Mac, network and service availability. Interview mode skips web search. Check names, readings, rankings and personal claims before using a draft.

## Meeting replies and projects

In the regular translation view, choose **帮我回复** or **回复此句** on a finalized caption. Add a question of your own, choose whether to include reference material and request a reply. Regular Codex replies can use the preceding translated conversation and search public sources when references are insufficient. You can also type your own Chinese response and translate it locally. Copy the plain Japanese or the annotated version. The app never sends a draft to meeting participants or speaks it aloud.

Use **新建工程** to save a transcript. Each project has a folder under `~/Desktop/会议记录/`. The app saves the original text and translations to `会议工程.json` as you go. **打开** reopens a project. **导出 PDF** exports it on demand. A normal quit also exports the active project. Force-quitting cannot trigger that export. Projects remember the reference folder path and background information. Select the folder again if you move it.

## Use a phone as a second display

Connect the Mac and phone to the same trusted Wi-Fi network. On the Mac, choose **手机显示 · 扫码** and scan the QR code with your phone. Keep the Mac awake and the app open. No APK, iPhone app or separate phone login is required.

The browser shows live previews, recent captions and history. Select a finalized line to ask Codex, or type Chinese to get Japanese with furigana. When AI Interview is open on the Mac, **面试速答** requests a short answer and shows the follow-up on the phone.

The pairing link uses a session token over **unencrypted local HTTP**. Keep the QR code private. Stopping sharing invalidates the link. If the phone cannot connect, check local network permission, firewall rules and guest Wi-Fi isolation. Sharing your entire screen may still reveal app windows or notifications.

## What stays local?

| Feature | Requirements and data flow |
| --- | --- |
| Speech recognition, translation, captions and PDF export | Run on the Mac after language setup. No OpenAI API key or Codex login is needed. The app does not save captured audio or screen video. |
| Local drafting | Requires Apple Intelligence to be enabled and the system language model to be available. Local drafting alone does not disable parallel Codex requests in AI Interview. |
| Codex replies, preparation and detailed answers | Require a compatible Codex CLI, your own ChatGPT sign-in, internet access and available usage allowance. Requests may include the question, conversation context, background, file names and enabled document excerpts. Automatic mode can send requests without a click for each question. |
| Phone display | Shares captions and replies with the paired browser over the local network. Processing stays on the Mac or uses the selected Codex features. |

For Codex setup, sign in with your own ChatGPT account using `codex login` and check `codex login status`. The app does not retrieve private memories from unrelated Codex chats. For local captions only, leave interview automation off and skip Codex preparation and reply requests.

## Build from source

Extract the archive and open Terminal in the directory containing `build.command`, `Source/`, `Vendor/` and `LinguaDragonLocal.app/`. Use Xcode with Swift, Clang and a macOS SDK that includes the macOS 26 APIs.

~~~sh
zsh build.command
~~~

The script compiles the QR library and Swift sources for arm64, replaces the executable in the included app bundle and applies an ad-hoc signature. Keep the bundle in place for its icon, resources and Info.plist.

## License and attribution

The QR code library by Project Nayuki retains its MIT license notice in `THIRD_PARTY_NOTICES.txt`. No license has been selected for the original application code or artwork. LinguaDragon Local is an independent project and is not an official OpenAI product.
