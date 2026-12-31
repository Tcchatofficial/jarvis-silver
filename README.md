# Project JARVIS — Sir Silver Edition (PWA)

## Version 4: optional free cloud intelligence

This is an iPhone-first Progressive Web App. It can be added to the iPhone Home Screen from Safari.

### AI brain setup (no subscription / no paid fallback)
1. Create a free Groq developer account at https://console.groq.com/ .
2. Create an API key at https://console.groq.com/keys .
3. Do not add a payment method or buy credits if you require a strict $0 setup.
4. Open JARVIS, scroll to **Intelligence Core**, paste the key, choose **GPT-OSS 20B**, then tap **Save brain settings**.
5. Tap **Test connection**. After it succeeds, general questions and multi-turn conversations are sent to the selected Groq model.

The app uses Groq's free API access only. It does not attempt a paid tier, buy credits, or fall back to a paid provider. Free access is rate-limited and provider terms/models may change; when the free quota is unavailable, JARVIS reports the error and retains its offline commands.

### Privacy and key handling
- The API key is stored in this browser's local storage on this device. It is not embedded in the source code or exported in the JSON backup.
- Anyone with access to this browser profile/device may be able to inspect local browser storage. Remove the key in JARVIS or revoke it in Groq Console if the device is shared or lost.
- When cloud AI is enabled, the conversation context and explicitly saved memory facts included in the prompt are sent to Groq for inference. Do not send information you do not want processed by the provider.
- The app itself does not store your key in the public GitHub repository. Never commit API keys to source control.

## Included features
- iPhone-first dark JARVIS interface.
- Local conversation history (up to 100 messages).
- Explicit personal memory: `Remember that ...`, `What do you remember?`, `Forget the last thing`.
- Offline built-in commands for greetings, identity, time/date, help, opening YouTube/Spotify/Google/TikTok, and clearing chat.
- Groq cloud AI chat with recent conversation context and saved memory context.
- Model selection (GPT-OSS 20B recommended; Qwen 3.8 27B alternative).
- British English speech synthesis with pace/pitch controls and automatic spoken replies.
- Browser speech recognition where supported; iPhone keyboard dictation fallback.
- Export/import local JSON backup; API key is excluded from backups.
- Offline app shell and Home Screen PWA support.

## Important limitations
- This is a PWA, not a native signed `.ipa`.
- iOS Safari speech recognition support varies. Background wake-word listening and unrestricted background tasks are not available to a normal PWA.
- Speech uses voices exposed by iOS/Safari; it is not a Paul Bettany voice clone.
- The app cannot automatically access iPhone messages, contacts, photos, files, or other apps.
- Cloud AI requires internet and a free Groq API key. Free limits can change and are not guaranteed as a permanent service.

## Publish free
Use a public GitHub repository and GitHub Pages. Upload all files in this folder to the repository root, then Settings > Pages > deploy from `main` / root. Since the repository is public, the app source is public. Never commit secrets or personal data. Open the Pages URL in Safari > Share > Add to Home Screen.
