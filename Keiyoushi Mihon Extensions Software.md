# Keiyoushi Mihon Extensions

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,100:2C5364&height=220&section=header&text=Keiyoushi%20Mihon%20Extensions&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=The%20Ultimate%20Extension%20Repository%20For%20Mihon%20And%20Tachiyomi&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-1.4.0-2C5364?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-98.8K-0F2027?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-Apache_2.0-FFD700?style=for-the-badge&logo=apache&logoColor=black)
![Platform](https://img.shields.io/badge/platform-android-3DDC84?style=flat-square&logo=android&logoColor=white)

</div>

---

## 📖 The Ultimate Manga Source Repository

For manga readers on Android, **Mihon** (formerly Tachiyomi) is the undisputed king. It is a powerful, open-source manga reader that supports hundreds of extensions. But the official repository is limited, and many sources are missing.

**Keiyoushi Mihon Extensions** is the solution. This is the most comprehensive, up-to-date extension repository for Mihon. It is a community-driven project that maintains and updates extensions for manga sources around the world.

This repository includes extensions for hundreds of manga websites in English, Japanese, Korean, Spanish, and more. It also includes a **Cloudflare Bypass** module that automatically resolves anti-bot challenges, ensuring your extensions always work. It is the ultimate tool for every manga reader.

<img width="554" height="554" alt="images (62)" src="https://github.com/user-attachments/assets/47fb6bf2-2d91-4be0-bf07-989013d07fda" />

---

## 🏗️ The Three Layers Of The Repository

We have structured the repository to be fast, reliable, and easy to install.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Extensions** | A library of manga source plugins | Kotlin, Android SDK |
| **The Bypass** | Automatic Cloudflare and DDoS protection | WebView, JavaScript |
| **The Repository** | A JSON index for Mihon to fetch | JSON, GitHub Pages |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **500+ Extensions** | Manga sources from around the world |
| **Cloudflare Bypass** | Automatically solves anti-bot challenges |
| **Multi-Language** | Extensions for English, Japanese, Korean, and more |
| **Auto-Updates** | The repository is updated daily |
| **Open Source** | Fully transparent, Apache 2.0 licensed, and free to use |
| **Mihon Compatible** | Works seamlessly with Mihon and Tachiyomi forks |

---

<div align="center">

### 🔗 Ready to expand your library?

[![Get Extensions](https://img.shields.io/badge/📖_GET_EXTENSIONS-0F2027?style=for-the-badge&logoColor=white)](https://share.google/7rmL2gyB1PZmzGiuK)

</div>

---

## ⚙️ Quick Setup

You need the Mihon app installed on your Android device.

```bash
# Step 1: Open Mihon and go to Settings
# Step 2: Navigate to "Browse" -> "Extensions"
# Step 3: Click the "Add Repository" button
# Step 4: Enter the following URL:
# https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.min.json
```

Once you add the repository, Mihon will display all available extensions. You can browse and install them with a single tap.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-2C5364?style=for-the-badge&logoColor=white)](https://share.google/7rmL2gyB1PZmzGiuK)

</div>

---

## 🧠 Under The Hood: The Cloudflare Bypass

How do extensions bypass Cloudflare's anti-bot protection? They use an **embedded WebView**.

When a manga site presents a Cloudflare challenge, the extension opens a hidden WebView inside the app. The WebView loads the challenge page and runs the JavaScript to solve it. Once the challenge is solved, the WebView extracts the `cf_clearance` cookie. This cookie is then used for all subsequent requests, allowing the extension to bypass the protection.

---

## 🛠️ Tech Stack

<div align="center">

![Kotlin](https://img.shields.io/badge/Kotlin-0095D5?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Mihon](https://img.shields.io/badge/Mihon-000000?style=flat-square&logo=tachiyomi&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=flat-square&logo=json&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We are a community of manga lovers and Android developers. If you have added a new source, improved the Cloudflare bypass, or found a bug in the repository, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-source`).
3. **Commit** your changes (`git commit -m 'Add new source'`).
4. **Push** to the branch (`git push origin feature/new-source`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your extensions, ask for help with Mihon, and discuss the latest trends in manga reading.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@keiyoushi.dev.

---

<div align="center">

### ⭐ If this repository expands your library, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/keiyoushi-mihon-extensions)

---

### 🚀 Start reading today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/7rmL2gyB1PZmzGiuK)

<sub>Crafted with precision and ❤️ by the Keiyoushi Mihon Extensions community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,100:0F2027&height=120&section=footer)

</div>