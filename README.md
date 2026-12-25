# LangAI — AI 聽說沉浸式語言學習助手

> **AI Listening & Speaking Immersive Language Coach**
> 一個整合 AI 角色扮演、聽力訓練、影子跟讀的行動端語言學習應用。
> An AI-powered mobile app for immersive listening & speaking practice: roleplay, listening drills, and shadowing.

**📖 閱讀語言 / Reading language:** [🇹🇼 繁體中文](#-繁體中文) · [🇬🇧 English](#-english) · [📄 授權條款 / License](LICENSE.md) · [⚖️ 免責聲明 / Disclaimer](LICENSE.md#-免責聲明-disclaimer)

**📦 下載 / Download:** [Releases](https://github.com/aneterw/LangAI/releases) (APK · v0.5.0)

---

## 🇹🇼 繁體中文

### 關於 LangAI

LangAI 是一款以「聽說」為核心的沉浸式語言學習應用，透過 AI 對話、聽力訓練與影子跟讀，幫助學習者在真實情境中磨練母語之外語言的聽力、口語與發音。目前支援 **日語、英語、韓語** 三大語言，並可依學習者程度（初級／中級／高級）調整內容難度。

應用以 [Capacitor](https://capacitorjs.com/) 技術打造，可打包為 Android 原生 APK 安裝，並透過 `@capacitor-community/text-to-speech` 提供原生 TTS 朗讀。

### 核心功能

| 功能 | 說明 |
|------|------|
| 🎭 **角色扮演** | 依情境（餐廳點餐、機場海關、模擬面試等 15+ 場景）與敬語／平語、美／英／澳式口音與 AI 對手戲，即時獲得文法糾錯與「隨性／禮貌／正式」三種道地說法。 |
| 🎧 **聽力訓練** | 盲聽問答與聽寫複述兩模式，0.8x / 1.0x / 1.2x 語速階梯，AI 可無限生成新題目。 |
| 🗣️ **影子跟讀 (Shadowing)** | 針對目標語言發音痛點（高低音調、促音、連音、弱讀等）拆解練習，錄音即時比對準確度。 |
| 🔊 **TTS 朗讀** | 原生 TTS（Capacitor）+ Web Speech 雙重支援，可調整語速。 |
| 🎨 **雙主題** | 暗黑模式 / 玻璃（Glassmorphism）模式，字體可依比率縮放 (75%–150%)。 |
| 🌐 **多語介面** | 介面支援繁體中文、簡體中文、English、日本語、한국어 五種語言切換。 |
| 🔑 **自訂 LLM API** | 支援 OpenAI 相容介面（OpenAI、Nemotron、Qwen、DeepSeek、Ollama 等），可查詢模型清單、手動輸入模型名稱；未填金鑰時以「示範模式」運作。 |
| 📅 **每日練習菜單** | 依程度產生 4 項每日目標，可勾選追蹤進度。 |

### 技術堆疊

- **前端**：原生 HTML / CSS / JavaScript（單頁應用，`www/index.html`），[Tailwind CSS](https://tailwindcss.com) 透過 CDN 載入
- **跨平台容器**：[Capacitor](https://capacitorjs.com/) 9.x — 將 Web 應用包裝為 Android 原生 App
- **原生外掛**：[`@capacitor-community/text-to-speech`](https://github.com/capacitor-community/text-to-speech) 9.x — 原生語音合成
- **AI 後端**：OpenAI 相容 REST API（由使用者於 App 內輸入自己的 API Key）
- **Android**：Min SDK 26 / Target SDK 37，Gradle 8.x

### 安裝

**Android (APK)**

1. 至 [Releases](https://github.com/aneterw/LangAI/releases) 頁面下載最新 APK（v0.5.0）。
2. 於 Android 裝置上開啟 APK，允許「安裝未知應用程式」後即可安裝。
3. 首次啟動會先顯示「使用條款與免責聲明」，**必須勾選同意並點擊「同意並繼續使用」才能進入應用**。

**從原始碼建置**

```bash
# 1. 取得原始碼
git clone https://github.com/aneterw/LangAI.git
cd LangAI

# 2. 安裝依賴
npm install

# 3. 同步 Web 資源到 Android 專案
npx cap sync android

# 4. 建置 Release APK（需已安裝 Java 17 與 Android SDK）
cd android
./gradlew assembleRelease        # Linux / macOS
gradlew.bat assembleRelease      # Windows

# 產出位於 android/app/build/outputs/apk/release/app-release.apk
# 或產出 AAB：./gradlew bundleRelease
```

> **簽名設定**：Release 簽章從 `android/keystore.properties` 讀取（`storeFile`／`storePassword`／`keyAlias`／`keyPassword`），該檔與 keystore（`android/release-keystore.jks`）已加入 `.gitignore`，**不隨倉庫散布**。若不存在該設定檔，自動回退至 debug 簽章。要上架 Play Store，請以正式 keystore 建立自己的 `android/keystore.properties` 與 `release-keystore.jks` 後重建。

### 使用方式

1. **設定 AI API**：進入「設定」分頁，填入 `Base URL`（OpenAI 相容介面）與 `API Key`，點擊「查詢可用模型列表」後選擇模型。未填金鑰時，應用以內建「示範模式」運作，仍可體驗完整流程。
2. **選擇語言與程度**：頂部可切換 日語／英語／韓語，並依初／中／高級調整內容。
3. **開始練習**：「角色扮演」情境對談、「聽力訓練」盲聽與聽寫、「影子跟讀」發音比對。

### 資料與隱私

- 所有設定（含 API Key、介面語言、程度設定）僅儲存於裝置本機 `localStorage`，**不會上傳至任何伺服器**。
- AI 請求直接從裝置發送至您所填寫的 LLM 端點，開發者不經手您的資料。
- 第三方 LLM API 之資料處理與費用規範，依該服務供應商之條款。

### 授權條款

- 本專案之授權與免責聲明詳見 [LICENSE.md](LICENSE.md)。
- 使用本軟體即視同同意 [免責聲明](LICENSE.md#-免責聲明-disclaimer)。

### 開源致謝

LangAI 由以下開源專案與社群打造，特別感謝：

| 專案 | 用途 |
|------|------|
| [Capacitor](https://capacitorjs.com/) ([@ionic](https://github.com/ionic-team)) | 跨平台原生容器框架 |
| [@capacitor-community/text-to-speech](https://github.com/capacitor-community/text-to-speech) | 原生 TTS 語音合成外掛（社群專案） |
| [Tailwind CSS](https://tailwindcss.com/) | UI 樣式框架（CDN） |
| [Google Fonts — Inter & Noto Sans TC](https://fonts.google.com/) | 字型 |
| [Gradle](https://gradle.org/) | Android 建置工具鏈 |
| [AndroidX](https://developer.android.com/jetpack/androidx) | Android 官方支援庫 |

---

## 🇬🇧 English

### About LangAI

LangAI is an immersive language-learning app built around **listening and speaking**. It combines AI roleplay conversation, listening comprehension drills, and shadowing practice to help learners sharpen their aural, oral, and pronunciation skills in real-world scenarios. It currently supports **Japanese, English, and Korean**, with difficulty tuned to the learner's level (Beginner / Intermediate / Advanced).

The app is built with [Capacitor](https://capacitorjs.com/) and packages as a native Android APK, using `@capacitor-community/text-to-speech` for native text-to-speech.

### Core Features

| Feature | Description |
|---------|-------------|
| 🎭 **Roleplay** | Practice across 15+ scenarios (ordering at a restaurant, airport customs, mock interview, etc.) with polite/casual registers and US/UK/AU accents. Get instant grammar corrections plus "casual / polite / formal" natural phrasing suggestions. |
| 🎧 **Listening** | Blind-listening Q&A and dictation modes with a 0.8x / 1.0x / 1.2x speed ladder; the AI can generate unlimited new questions. |
| 🗣️ **Shadowing** | Drills targeted at each language's pronunciation pain points (pitch accent, geminate moras, linking, weak forms). Record and get instant accuracy comparison. |
| 🔊 **TTS** | Native TTS (Capacitor) with a Web Speech fallback, adjustable speaking rate. |
| 🎨 **Two Themes** | Dark mode / Glassmorphism mode, with proportional font scaling (75%–150%). |
| 🌐 **Multilingual UI** | Interface available in zh-TW, zh-CN, English, Japanese, and Korean. |
| 🔑 **Custom LLM API** | Works with any OpenAI-compatible endpoint (OpenAI, Nemotron, Qwen, DeepSeek, Ollama, …). Fetch the model list or type a model name. Runs in a built-in "demo mode" when no key is provided. |
| 📅 **Daily Practice Menu** | A 4-task daily goal generated per proficiency level, with progress tracking. |

### Tech Stack

- **Frontend**: Vanilla HTML / CSS / JavaScript (single-page app in `www/index.html`), [Tailwind CSS](https://tailwindcss.com) via CDN
- **Cross-platform shell**: [Capacitor](https://capacitorjs.com/) 9.x — wraps the web app into a native Android APK
- **Native plugin**: [`@capacitor-community/text-to-speech`](https://github.com/capacitor-community/text-to-speech) 9.x — native TTS
- **AI backend**: OpenAI-compatible REST API (the user supplies their own API key in-app)
- **Android**: Min SDK 26 / Target SDK 37, Gradle 8.x

### Installation

**Android (APK)**

1. Download the latest APK (v0.5.0) from [Releases](https://github.com/aneterw/LangAI/releases).
2. Open the APK on your Android device, allow "install from unknown sources," then install.
3. On first launch a "Terms of Use & Disclaimer" screen appears — **you must check the box and tap "Agree & Continue" to enter the app**.

**Build from source**

```bash
# 1. Get the source
git clone https://github.com/aneterw/LangAI.git
cd LangAI

# 2. Install dependencies
npm install

# 3. Sync web assets into the Android project
npx cap sync android

# 4. Build the Release APK (requires Java 17 + Android SDK)
cd android
./gradlew assembleRelease        # Linux / macOS
gradlew.bat assembleRelease      # Windows

# Output: android/app/build/outputs/apk/release/app-release.apk
# Or build an AAB: ./gradlew bundleRelease
```

> **Note:** The release build signs from `android/keystore.properties` (`storeFile` / `storePassword` / `keyAlias` / `keyPassword`). That file and the keystore (`android/release-keystore.jks`) are gitignored and are **not distributed with the repo**. When the properties file is absent, the build falls back to the debug keystore. To publish to the Play Store, create your own release keystore and `android/keystore.properties`, then rebuild.

### Usage

1. **Configure the AI API**: Go to the Settings tab, enter a `Base URL` (OpenAI-compatible) and an `API Key`, tap "Fetch Available Models," and pick a model. Without a key, the app runs in built-in demo mode and is fully usable.
2. **Pick language & level**: Switch between Japanese / English / Korean at the top and set Beginner / Intermediate / Advanced.
3. **Practice**: Roleplay conversations, listening drills, and shadowing.

### Data & Privacy

- All settings (including your API key, UI language, and level) are stored only in your device's local `localStorage` and are **never uploaded to any server**.
- AI requests go directly from your device to the LLM endpoint you configured; the developer does not handle your data.
- Third-party LLM API data handling and billing are governed by that provider's terms.

### License & Disclaimer

- See [LICENSE.md](LICENSE.md) for licensing and the [disclaimer](LICENSE.md#-免責聲明-disclaimer).
- By using this software you agree to the disclaimer.

### Open-Source Acknowledgments

LangAI is built on the following open-source projects and communities — thank you:

| Project | Used for |
|---------|----------|
| [Capacitor](https://capacitorjs.com/) ([@ionic](https://github.com/ionic-team)) | Cross-platform native container |
| [@capacitor-community/text-to-speech](https://github.com/capacitor-community/text-to-speech) | Native TTS plugin (community) |
| [Tailwind CSS](https://tailwindcss.com/) | UI styling (CDN) |
| [Google Fonts — Inter & Noto Sans TC](https://fonts.google.com/) | Typography |
| [Gradle](https://gradle.org/) | Android build toolchain |
| [AndroidX](https://developer.android.com/jetpack/androidx) | Official Android support libraries |
