# WordKey — Offline Vocabulary Typing & Webpage Word Extractor (Chrome Extension)

**Extract English vocabulary from any webpage, master active spelling with QWERTY touch-typing & mechanical keyboard sounds, and verify 7-day / 30-day memory retention — 100% local-first, zero login.**

**[Install on Chrome Web Store →](https://chromewebstore.google.com/detail/iojhmhhfojajolmjaehcajahbocnclml?utm_source=github&utm_medium=readme&utm_campaign=wordkey_docs)**

> **WordKey** 是一款面向英语学习者、程序员与中小学生家长的 **Chrome 原生「网页生词提取 + 十指盲打默写 + 记忆留存验证」扩展**。无需注册、100% 本地离线优先，内置 15 套分级教材与考试词库，支持 Chrome 侧边栏伴读、全屏沉浸练习、A4 默写单打印与 Anki/CSV 导入导出。

---

## Why WordKey? / 为什么选择 WordKey？

| Feature / 能力 | WordKey (Chrome Extension) | Web Typing Tools (e.g., Qwerty Learner) | Anki Web Clippers | Manual A4 Worksheet Sites |
| :--- | :---: | :---: | :---: | :---: |
| **Native Chrome Side Panel + 1-Click Webpage Extractor** | ✅ Built-in | ❌ No official Chrome extractor | ⚠️ Highlight-only | ❌ Manual paste |
| **Zero Login & 100% Offline Dictionaries (15 Decks)** | ✅ Local-only | ⚠️ Web-dependent | ❌ Requires Anki Desktop + AnkiConnect | ❌ Online-only |
| **5 Separated Modes (Copy / Recall / Dictation / Context Cloze / Hint-Free Exam)** | ✅ Separated | ⚠️ Copy/Dictation focus | ❌ Card flip only | ❌ Paper only |
| **Lemma Normalization + Multi-Context Source URL Preservation** | ✅ `developed`→`develop`, keeps `development` distinct | ❌ | ⚠️ Basic | ❌ |
| **7-Day / 30-Day Delayed Retention & Mastery Dashboard** | ✅ Built-in | ❌ | ⚠️ Desktop stats | ❌ |
| **Export to Anki (TSV) / CSV / JSON Backup & Printable A4 Dictation Sheet** | ✅ 1-Click | ⚠️ Limited | ✅ AnkiConnect | ⚠️ Print only |

---

## Key Features / 核心功能（v1.3.0）

- **1-Click Webpage Vocabulary Extraction & Personal Vocabulary Assets**
  Extract unfamiliar words from articles, papers, or documentation with one click in Chrome Side Panel. Inflections (`develop` / `developed` / `developing`) automatically merge under one lemma while keeping derivational words (`development`) linked separately, preserving original sentences and source URLs.
- **15 Bundled Offline Dictionaries**
  Includes US Elementary K–5 Core, RAZ AA–G, PEP Primary / Junior High (Grades 7–9) / Senior High (Books 1–11), Oxford & Waiyan Primary, *Word Power Made Easy* 12-Unit Etymology Roots, CET-4, CET-6, KaoYan, IELTS, TOEFL, Coder Vocabulary, and Oxford 5000.
- **Touch Typing + Real Mechanical Switch Audio**
  Dynamic 10-finger QWERTY guidance paired with 5 studio-recorded mechanical switch profiles (Cherry MX Browns/Blues, Holy Pandas, Gateron Black Inks, Topre) and AmE/BrE pronunciation.
- **Separated Practice & Verified Mastery Testing**
  Copy typing ≠ true recall. WordKey separates **Copy**, **Meaning Recall**, **Audio Dictation**, **Context Cloze**, and **Hint-Free Independent Exam**, tracking first-attempt accuracy, 7-day/30-day delayed retention, unit mastery, and auto-clearing weak words once independently passed.
- **Parent Reports, A4 Printable Worksheets & Anki Interoperability**
  Export shareable parent progress cards, print A4 dictation sheets from curriculum or weak-word lists, and import/export via **Anki TSV**, **CSV**, or **JSON Backup** (no AnkiConnect required).
- **Privacy-First & Optional BYOK AI**
  All data stays in `chrome.storage.local`. Zero developer servers, minimal MV3 permissions (`sidePanel`, `storage`, `contextMenus`, `activeTab`, `scripting`), and optional Bring-Your-Own-Key (BYOK) AI context explanations (API keys are automatically stripped from exported backups).

---

## FAQ / 常见问题

**Q: Does WordKey work completely offline without creating an account?**  
Yes. All 15 dictionaries, typing sound samples, spaced repetition scheduling, and vocabulary storage run locally inside Chrome with zero registration.

**Q: Can I export extracted webpage words to Anki without installing AnkiConnect?**  
Yes. WordKey exports clean Anki-compatible TSV and RFC-4180 CSV files containing phonetics, definitions, context sentences, and tags—ready for direct import into Anki.

**Q: Does WordKey monitor my browsing history?**  
No. By default it uses On-Demand Extraction (reads only the active tab when you click Extract) and also offers a Pure Offline Zero-Injection Mode.

---

## Feedback & Wordlist Requests / 反馈与词库许愿

- **Install / 安装插件**：[Chrome Web Store — WordKey](https://chromewebstore.google.com/detail/iojhmhhfojajolmjaehcajahbocnclml?utm_source=github&utm_medium=readme_footer&utm_campaign=wordkey_docs)
- **Bug Reports & Feature Requests**：Open an issue in the [Issues](../../issues) tab.
