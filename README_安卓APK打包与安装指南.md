# 小星宝英语乐园 (Little Star English) · 安卓版 APK 封装工程

本工程已将 **4岁宝宝英语启蒙全功能离线应用** 完整封装为原生 Android Studio (Kotlin + WebView + 原生离线英语 TTS 语音桥接) 工程，支持所有 **Android 7.0 ~ Android 15** 手机与学习平板。

## ✨ 针对国产安卓手机/平板的专项优化
1. **100% 纯离线零广告**：所有卡通插画、字母描红画板、16大主题1230个分级核心词（含26字母共1256张词卡）、积木拼词、小狮子智能问答、错题复习特训、3D翻转词卡库均已内联打包进 `app/src/main/assets/index.html`，断网/飞行模式下依然流畅运行，杜绝宝宝误点外链。
2. **原生 Android TTS 语音桥接 (`MainActivity.kt`)**：针对部分国产安卓系统 WebView 不支持网页 `speechSynthesis` 发音的问题，已内置 `@JavascriptInterface` 原生 `android.speech.tts.TextToSpeech` 桥接，并声明 Android 11+ `TTS_SERVICE` 权限，支持 `0.75x` 慢速跟读与 `1.0x` 自然常速切换。
3. **防宝宝误触退出 + 本地存档**：开启 `domStorageEnabled` 永久保存星星贴纸、错题本与家长自建词卡；拦截系统返回手势（优先退回乐园首页，避免宝宝误触关闭应用）。

## 🚀 生成 `.apk` 安装包的三种方式

### 方式一：本地 Android Studio 一键打包（推荐有电脑环境）
1. 解压本压缩包，打开 **Android Studio** -> 选择 **Open** -> 选中解压后的 `LittleStarEnglishAndroid` 文件夹。
2. 等待底部 Gradle 自动同步完成（约 1~2 分钟）。
3. 点击顶部菜单栏 **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**。
4. 右下角弹出提示后点击 **locate**，即可在 `app/build/outputs/apk/debug/app-debug.apk` 获取安装包，发送到安卓手机或平板即可安装（桌面图标为探险小狮子“小星宝英语”）。

### 方式二：免安装任何开发软件 · GitHub 云端自动编译 APK
工程已内置 `.github/workflows/build-apk.yml` 自动打包脚本：
1. 在 GitHub 新建一个仓库（私有或公开均可），将解压后的全部文件上传至仓库。
2. 打开仓库顶部的 **Actions** 标签页，点击 **Build Little Star English Android APK** 工作流。
3. 等待约 2 分钟编译完成后，在页面下方 **Artifacts** 处直接点击下载 `LittleStarEnglish-Android-APK` 即可获得 `.apk` 安装包！

### 方式三：零编译即刻全屏体验
直接将随附的单文件 `little_star_english.html`（或本压缩包内的 `app/src/main/assets/index.html`）通过微信/数据线传到安卓平板或手机，使用 Chrome / Edge / 系统浏览器打开，点击浏览器菜单 **“添加到主屏幕”**，即可像原生 App 一样全屏运行。
