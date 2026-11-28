[PRIVACY.md](https://github.com/user-attachments/files/35554416/PRIVACY.md)
# Privacy Policy — WaveTrace — Music Finder

**Effective Date:** November 28, 2026  
**Applies to:** WaveTrace — Music Finder browser extension (Chrome Web Store ID `jihpdpacdjjndpcfopkgcbobnnfjfgob`) and the optional WaveTrace Companion for Windows.

---

## 1. Summary

WaveTrace is built around **local-first privacy**:

- **No WaveTrace backend servers:** WaveTrace does not operate cloud servers that collect, store, or proxy your audio, browsing activity, or credentials.
- **No tracking or analytics:** WaveTrace contains zero telemetry, zero advertising SDKs, zero third-party analytics scripts, and zero cross-site tracking.
- **No accounts required:** You do not create a WaveTrace account to use the extension or the Windows Companion.
- **Strictly user-initiated audio capture:** WaveTrace never listens in the background and never records your microphone or tabs automatically. Audio is captured **only** when you explicitly click a scan button or upload a file in the Audio Editor.

---

## 2. Information WaveTrace Processes

### A. Captured Tab Audio & Uploaded Audio Files
- When you start a **Short Scan** or **Ultra** scan, WaveTrace captures audio solely from the active browser tab using the Chrome `tabCapture` API for the duration you configure (or until you press stop/cancel).
- When you use the **Audio Editor**, the audio file you select is decoded and edited locally in your browser's memory.
- Audio clips are held **in memory** and sent **only** to the recognition engines you have explicitly enabled in *Recognition services*.
- Audio clips are **never** stored in match history and **never** sent to WaveTrace developers.
- **Optional Local Clip Saving (Off by Default):** If you explicitly enable *Save captured audio clips* in Preferences, WaveTrace saves a local WAV copy to your own disk (`%LOCALAPPDATA%\WaveTrace\Clips` on Windows). You control and can delete these files at any time.

### B. Recognition Credentials (BYO API Keys)
- If you enable optional browser-based engines (**AudD**, **ACRCloud**, or **AcoustID**), the API tokens/keys you enter are stored locally in `chrome.storage.local` on your device.
- Credentials are transmitted **only** to the specific third-party provider to which they belong. They are never logged in error diagnostics, never sent to any other service, and never synced outside your browser profile by WaveTrace.

### C. Local Preferences, Match History & Session Diagnostics
WaveTrace stores the following data strictly on your local device:
- **Preferences (`chrome.storage.local`):** Enabled engines, clip durations, theme, surface style, language, preferred streaming service, and onboarding/review dismissal state.
- **Match History (`chrome.storage.local`):** Up to 15 recent song matches (title, artist, album, timestamp, and public links). No audio is stored in history. You can clear history with one click at any time.
- **Session State (`chrome.storage.session`):** Ephemeral scan state and session-only engine health error codes (redacted of secrets and file paths), automatically cleared when the browser closes.
- **Local AI Model Cache (`IndexedDB`, optional):** Only if you choose to download or import an MDX-Net `.onnx` model for in-browser vocal/instrumental stem separation in the Audio Editor, the model file is cached locally in `IndexedDB` (`wavetrace-ai-models`) so it does not need to be re-downloaded.

### D. Information WaveTrace Does NOT Collect
WaveTrace does **not** collect, read, or transmit:
- Your browsing history, page DOM content, cookies, passwords, or form inputs.
- Personal identifying information (name, email, phone number, address, or payment details).
- Background audio or microphone recordings.

---

## 3. Third-Party Services & Data Sharing

WaveTrace only transmits audio or fingerprints to third-party recognition services that **you explicitly enable and trigger**. Each external service processes requests under its own privacy policy and terms of service:

| Service | When Contacted | Data Sent | Provider Privacy Policy |
|---|---|---|---|
| **AudD** (`https://api.audd.io/`) | Only if enabled by you during a scan | Captured audio clip (WAV) + your AudD API token | [audd.io](https://audd.io/) |
| **ACRCloud** (`https://*.acrcloud.com/`) | Only if enabled by you during a scan | Captured audio clip (WAV) + HMAC-signed request using your ACRCloud project credentials | [acrcloud.com/privacy](https://www.acrcloud.com/privacy/) |
| **AcoustID** (`https://api.acoustid.org/`) | Only if enabled by you during an Ultra scan | Compact **Chromaprint fingerprint** computed locally in your browser + track duration + your AcoustID application client key *(raw audio is not uploaded)* | [acoustid.org](https://acoustid.org/) |
| **Shazam** *(via optional Windows Companion)* | Only if Companion is installed and Shazam is enabled during a scan | Acoustic signature/clip processed locally by the Companion and queried for song identification | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) |
| **Google Song Search** *(via optional Windows Companion + Google component)* | Only if installed and Google is enabled during a scan | Captured audio clip routed locally to the on-demand Google Song Search runtime on your PC *(no Google account sign-in is required or used)* | [policies.google.com/privacy](https://policies.google.com/privacy) |
| **Hugging Face** *(optional Audio Editor AI download)* | Only if you manually click **Download AI model** inside the Audio Editor | Standard HTTPS GET request to fetch the open-weight `Kim_Vocal_2.onnx` model file; **zero user audio** is uploaded | [huggingface.co/privacy](https://huggingface.co/privacy) |
| **GitHub Releases** *(optional Companion download)* | Only if you click the Companion download link | Opens the official release page/installer on GitHub | [docs.github.com/site-policy/privacy-policies](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) |
| **YouTube / Spotify / Apple Music / MusicBrainz** | Only if you click a song link on a match result | Opens the selected track link or search query in a new browser tab | Respective platform policies |

WaveTrace **never sells, rents, or transfers** user data to data brokers, advertisers, or unrelated third parties.

---

## 4. Optional WaveTrace Companion for Windows

The Windows Companion is entirely optional and runs locally on your PC:
- It registers a Chrome/Edge/Brave/Opera Native Messaging host (`com.wavetrace.companion.development`) strictly scoped to the WaveTrace extension ID.
- It runs **on demand** when triggered by the extension — it does not install background telemetry services, startup miners, or always-on listeners.
- If you opt into the Google component during setup, the setup utility downloads official runtime components directly to your local user folder (`%LOCALAPPDATA%\WaveTrace Google\Runtime`) with zero Google login required.
- All Companion files, local runtime data, and Native Messaging registry entries can be completely removed via Windows *Apps & Features* uninstall.

---

## 5. Browser Permissions Justification

WaveTrace requests only the minimum Manifest V3 permissions required for its core functionality:

- **`activeTab`**: Grants temporary access only to the tab you actively invoke WaveTrace on.
- **`tabCapture`**: Captures the audio stream of the active tab strictly during a user-initiated recognition scan.
- **`offscreen`**: Creates a short-lived MV3 offscreen document for Web Audio resampling, WAV encoding, in-browser Chromaprint generation, and provider network calls.
- **`storage`**: Stores your settings, match history, and user-provided API keys locally on your device.
- **`nativeMessaging`**: Exchanges local JSON messages with the optional WaveTrace Companion installed on your Windows PC.
- **Host permissions (`https://api.acoustid.org/*`, `https://api.audd.io/*`, `https://*.acrcloud.com/*`)**: Narrowly restricted to the three direct browser recognition APIs supported by WaveTrace. WaveTrace does not request `<all_urls>` or access to arbitrary websites.

---

## 6. Chrome Web Store User Data Policy (Limited Use)

WaveTrace's use and transfer of information received from Chrome APIs strictly adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq/), including the **Limited Use** requirements:

- User audio and data are used solely to provide the user-facing music identification and local audio editing features requested by the user.
- Data is never used for personalized advertising, profiling, creditworthiness assessment, or training generalized AI/ML models.
- Humans do not read or listen to user audio data because WaveTrace operates no collection servers.

---

## 7. Data Retention & How to Delete Your Data

Because all WaveTrace data is stored locally on your device, you have full control at all times:
- **Match History:** Open WaveTrace → **History** → click **Clear**.
- **API Credentials:** Open WaveTrace → **Recognition services** → clear the fields and save, or disable the provider.
- **Cached Browser AI Model:** Remove via the Audio Editor stem panel or clear extension site data.
- **Optional Saved WAV Clips:** Delete the folder `%LOCALAPPDATA%\WaveTrace\Clips`.
- **Complete Removal:** Uninstall the WaveTrace extension from your browser (and, if installed, uninstall *WaveTrace Companion* from Windows *Settings → Apps*).

---

## 8. Children's Privacy

WaveTrace does not knowingly collect personal information from anyone, including children under the age of 13 (or the applicable age of digital consent in your jurisdiction).

---

## 9. Changes to This Privacy Policy

If WaveTrace adds new features, permissions, or recognition providers, this Privacy Policy will be updated alongside the extension release with a revised effective date.

---

## 10. Contact

For privacy questions, security reports, or support inquiries, please open an issue on the official repository:  
👉 **https://github.com/WavetraceOfficial/Wavetrace/issues**
