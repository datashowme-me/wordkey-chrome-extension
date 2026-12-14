# WordKey Chrome Extension Privacy Policy

**Last Updated:** 2026-12-08

## 1. Local-First Architecture (Zero Developer Servers)
WordKey is built as a 100% local-first Chrome Manifest V3 extension. All personal learning data—including your vocabulary notebook, contexts, tags, review events, mastery metrics, mistake counts, and preferences—is stored exclusively inside your browser via `chrome.storage.local`.

WordKey operates **no backend server**, requires **no account or login**, and **never collects, tracks, sells, or uploads** your browsing history or personal data.

## 2. Minimal Permissions & Zero-Injection Option
- **Pure Offline Zero-Injection Mode**: Injects zero scripts into web pages and reads no webpage content.
- **On-Demand Extraction (Default)**: Reads active-tab text strictly locally inside your browser only when you explicitly click **Extract Current Page** or use the right-click context menu.
- **Optional Selection Lookup Bubble**: Disabled by default. Activated only if you explicitly grant Chrome's optional host permissions; lookups run against bundled local dictionaries.

## 3. Optional Online Human Pronunciation
When **Online Human Pronunciation** is enabled (default), the extension fetches public MP3 pronunciation audio for the single English word being practiced from Google Dictionary static CDN (`ssl.gstatic.com`) or Youdao Dictvoice (`dict.youdao.com`). No user identifiers, cookies, or page URLs are transmitted. You can disable online audio at any time in Settings to use 100% offline browser Web Speech synthesis.

## 4. Optional BYOK (Bring-Your-Own-Key) AI Explanations
If you voluntarily enable BYOK AI contextual definitions and supply your own API key (e.g., DeepSeek, OpenAI-compatible, or Gemini):
- Your API key is stored only in local `chrome.storage.local`.
- Only the single word and context sentence you explicitly ask to explain are sent directly from your browser to your configured API endpoint.
- Exported JSON backups **automatically strip** your `apiKey` field so secrets are never leaked in backup files.

## 5. Open-Source Attribution
Bundled offline dictionaries and mechanical switch audio samples include community open-source resources under the GNU GPL v3 license. Full attribution and license notices are included in `dicts/NOTICE.md` and `dicts/COPYING.txt` inside the extension package.

## 6. Contact
For privacy inquiries or support, please open an issue in this repository or contact us via the Chrome Web Store support tab.
