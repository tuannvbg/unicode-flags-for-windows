<h1 align="center">🌍Unicode Flags for Windows + Unicode 17.0 & 18.0 Support</h1>

<div align="center">
  <p>
    <a href="https://github.com/tuannvbg/unicode-flags-for-windows/releases">
      <img src="https://img.shields.io/github/downloads/tuannvbg/unicode-flags-for-windows/total?label=Downloads&style=flat-square" alt="Downloads"/>
    </a>
    <a href="https://github.com/tuannvbg/unicode-flags-for-windows/stargazers">
      <img src="https://img.shields.io/github/stars/tuannvbg/unicode-flags-for-windows?label=Stars&style=flat-square" alt="Stars"/>
    </a>
    <a href="https://github.com/tuannvbg/unicode-flags-for-windows/watchers">
      <img src="https://img.shields.io/github/watchers/tuannvbg/unicode-flags-for-windows?label=Watchers&style=flat-square" alt="Watchers"/>
    </a>
    <a href="https://github.com/tuannvbg/unicode-flags-for-windows/forks">
      <img src="https://img.shields.io/github/forks/tuannvbg/unicode-flags-for-windows?label=Forks&style=flat-square" alt="Forks"/>
    </a>
  </p>
</div>


This project helps Windows 10 & 11 display full-color flag emojis 🇻🇳🇺🇸🇯🇵 and complete Unicode emoji sets:
- **Unicode 17.0**: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- **Unicode 18.0**: 🫫🫹🫹🏻🫹🏼🫹🏽🫹🏾🫹🏿 🫺🫺🏻🫺🏼🫺🏽🫺🏾🫺🏿 🫌🫝🛙🪋🪌🪍
> 📸 **Preview below — emojis will show correctly only on devices that already support Unicode 17.0 & 18.0.** If you see empty boxes □, your system needs the font package from this repository.

![Unicode 17.0 & 18.0 Preview](screenshots/U17.U18.Noto.Screenshot_2026-11-14_165615.png)
>📌 **Version Note**
Documentation and screenshots in this repository are based on Twemoji and Unicode standards.
Display of newer emojis (16.0, 17.0, 18.0 🫫...) depends on the font package you install.

👉 **Latest font with full Emoji 18.0 support built by me** — see the **Releases** section of this repository:
- ✅ **Noto Color Emoji 18.0 2D** — stable, recommended for daily use ⭐
- ✅ **seguiemj_1_33_mod_CN_fixed.ttf** — fixes incorrect China flag 🇨🇳 (resolves issue #3)
- ✅ **Noto Color Emoji 18.0 3D** — **NOW LIVE!** Ready for Windows 10/11 & Honor MagicOS in **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** 🎉
- ✅ **flag-emoji-for-windows-pro v2.0.0 — Typographic Precision Edition** — **PASS 100% typographic**, native Fluent 3D `COLRv1 + CBDT` hybrid engine with 262 flags & Unicode 18.0 support: **[tuannvbg/flag-emoji-for-windows-pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro/releases/tag/v2.0.0)** 🏆
- ⌨️ **TKey — Vietnamese Keyboard for Android**: Disable auto EN/VN switch permanently, VNI + Telex, notes, clipboard, developer row → **[tuannvbg/TKey](https://github.com/tuannvbg/TKey)** 🇻🇳

> 🚀 **NEW GENERATION UPGRADES AVAILABLE (THE 3D EMOJI TRILOGY)!**
> * **Gen 2 — Windows 11 Fluent 3D Hybrid Engine (`13.59 MB`):** Pure `COLRv1 + CBDT` with all **262 Flags + Unicode 18.0 + 3,136 Multi-Skin ZWJ Sequences**, Apple-style Ultra HD 8-Strike & Honor MagicOS `.hwt` → **[tuannvbg/flag-emoji-for-windows-pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro)** | 🌐 **[Live Showcase](https://tuannvbg.github.io/flag-emoji-for-windows-pro)**
> * **Gen 3 — Universal Studio Forge (Noto 3D U18+ / Apple / OneUI):** Full `sbix ➔ 109px CBDT` converter, Apple `morx ➔ GSUB` translator, Unicode 18.0+ optical upgrader & rootless `.hwt` packager → **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** | 🌐 **[Live Showcase](https://tuannvbg.github.io/universal-emoji-forge)**

🙌 Credits: Thanks to @Chasmical, @jjjuk and the community for valuable foundations.

📘 Available in:
- 🇺🇸 [English](./README.md) ← You are here
- 🇻🇳 [Tiếng Việt](./README.vi.md)
- 🇨🇳 [中文](./README.zh.md)
- 🇷🇺 [Русский](./README.ru.md)

---

## unicode-flags-for-windows 🇻🇳

**tuannvbg** — Making flag emojis work properly on Windows 😎🇻🇳🇺🇸

---

## ✨ Overview
Windows 10 and 11 do not natively display full-color Unicode flag emojis (e.g. 🇻🇳 🇺🇸 🇯🇵 🇫🇷 🇩🇪). This repository provides a complete solution — from system font patching to browser configuration.

No waiting for Microsoft. No half-measures. This is a technical fix built with determination and understanding.

## 🔧 Features
- Patches `Segoe UI Emoji` font with full `COLR/CPAL` color table support
- Registry updates to load the custom font
- Optimized for Chrome, Edge, Firefox
- Preserves original font weight and spacing
- Works on both **Windows 10** and **Windows 11**

## 📚 Installation Guides
- 🇺🇸 [English](./guides/windows.en.md)
- 🇻🇳 [Tiếng Việt](./guides/windows.vi.md)
- 🇨🇳 [中文](./guides/windows.zh.md)
- 🇷🇺 [Русский](./guides/windows.ru.md)
- 🌐 [Other languages](./guides/) (coming soon)

---

## 🧩 Emoji Picker & Unicode Versions — Technical Discovery

### ✅ Recommended Installation Method
Here's what I discovered: installing `Segoe.UI.Emoji.with.Twemoji.Flags.ttf` lets you:
- ✅ Enjoy the Windows 11-style emoji picker on Windows 10
- ✅ Display full Unicode 17.0 emojis: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- ✅ Render full-color national flag emojis: 🇻🇳🇺🇸🇯🇵

---

### 🔹 Step 1: Follow the setup guide
📖 [Installation Guide →](./guides/windows.en.md)

### 🔹 Step 2: Install the flag-support font
📁 Font: [`Segoe.UI.Emoji.with.Twemoji.Flags.ttf`](https://github.com/Chasmical/flag-emojis-for-windows)  
📁 Or download from [`/fonts/`](https://github.com/tuannvbg/unicode-flags-for-windows/tree/main/fonts)

- ✅ Displays full-color flag emojis (e.g. 🇯🇵🇫🇷🇧🇷)
- ✅ Works with Windows Emoji Picker (`Win + .`)
- 🧩 Combines Segoe UI Emoji v1.70 + Twemoji v17.0.3
- 📌 This font **complements** — does not fully replace — your system font

---

### 🔍 Technical Insight: Font Stacking for Extended Support

`seguiemj_1_31_mod.ttf` already supports flag emojis, but being based on the original Windows 10 font, emoji visuals are older — not as polished as Windows 11's Fluent 3D style.

→ That's why I use `Segoe.UI.Emoji.with.Twemoji.Flags.ttf` by Chasmical to:
- ✅ Keep full-color flag emojis
- ✅ Get Windows 11-quality Fluent 3D visuals (Segoe UI Emoji v1.70 base)
- ✅ Combine with `seguiemj_1_31_mod.ttf` to add Unicode 17.0 coverage

📌 Technical details:
- Chasmical's font **does not replace all emojis** — it adds **262 flag emojis** from Twemoji v17.0.3
- Remaining emojis use `Segoe UI Emoji v1.70` — Fluent 3D, Windows 11 26H2 (2026-08-27)
- From Chasmical's repository:

  > *"This font is based on Segoe UI Emoji v1.70 (https://emojipedia.org/microsoft-3D-fluent/windows-11-26h2-august-2026-update; Windows 11 26H2; 2026-08-27) and contains 262 flags from Twemoji v17.0.3 (https://github.com/jdecked/twemoji/commit/b6b55fef1e8636b540a6d016a4729ca8cdf2e60b; 2026-06-01)"*

🧠 Install `seguiemj_1_31_mod.ttf` first — the system falls back to it for Unicode 17.0+ emojis not present in Chasmical's font.
→ **Smart font stacking**:
- Primary font → newer Unicode glyphs
- Secondary font → Fluent visuals + flag emojis
- **Result**: Windows 10 displays like Windows 11 — with even better Unicode 17.0 support
### 🇨🇳 China flag fix (issue #3)
`seguiemj_1_33_mod.ttf` previously showed an incorrect historical flag for 🇨🇳.  
The fixed version `seguiemj_1_33_mod_CN_fixed.ttf` replaces it with the modern PRC flag.  
Idea: **Tuannvbg** — Implementation: **Grok (xAI)**.
---

### 📷 Browser Configuration for Correct Flag Colors
After installing the font, configure your browser to render flags properly:

✅ **Tip**: Set `'Noto Color Emoji'` as the preferred emoji font instead of `'Segoe UI Emoji'` to avoid blue-tinted or missing flags.

---

### 📸 Real-World Screenshots

#### 🧩 Windows 11-Style Picker on Windows 10
![Emoji Picker Win11 on Windows 10](./screenshots/win10/Win10.Emoji.Picker.Style.Win11.p2.20250930.JPG)

---

#### 🌐 Chrome with `'Noto Color Emoji'`
![Flag emojis in Chrome](./screenshots/win10/Win10.Chrome.Show.Fonts.NotoColorEmoji.20250930.JPG)

---

#### 🌐 Edge with `'Noto Color Emoji'`
![Flag emojis in Edge](./screenshots/win10/Win10.Edge.Show.Fonts.NotoColorEmoji.20250930.JPG)

---

#### 🔍 Emojipedia.org — Unicode 17.0 Test
![Chrome browsing emojipedia.org](./screenshots/win10/Win10.Chrome.blog.emojipedia.org.20250930.JPG)

---

#### ✨ Noto Color Emoji 18.0 — 2D Edition (New!)
**Brave Browser — Picker with Unicode 18.0**
![Brave Picker Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Picker2026-11-07_120242.png)

**Brave Browser — Unicode 18.0 on Page**
![Brave Web Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Screenshot2026-11-07_120242.png)

**Notepad — System-Level Verification**
![Notepad Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Notepad.Screenshot2026-11-07_120242.png)

---

### 🧪 Compatibility Table

| OS + Font Setup | Unicode 17.0 | Unicode 18.0 | Flag Emojis | Notes |
|---|---|---|---|---|
| Win10 + `seguiemj_1_31_mod.ttf` | ✅ | ❌ | ✅ | Full set, legacy visuals |
| Win10 + `seguiemj_1_31_mod.ttf` + Twemoji Flags | ✅ | ❌ | ✅ | Fluent style, lacks 18.0 |
| Win11 + `seguiemj_1_33_mod_CN_fixed.ttf` | ✅ | ❌ | ✅ | Fixed China flag 🇨🇳 (issue #3) |
| Win11 + Twemoji Flags only | ✅ | ❌ | ✅ | Chasmical's latest — v1.70, 262 flags, has 17.0, missing 18.0 |
| Win11 + `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` | ✅ | ✅ | ✅ | ⭐ **Recommended** — full support, unified design |

---

### 📢 Conclusion
✅ **Windows 10 can fully display flag emojis + Unicode 17.0**  
Install in the right order: **base font first**, **Twemoji Flags second**,  
and configure your browser to use `'Noto Color Emoji'` for perfect flag colors.

✅ **For full Unicode 18.0**: Get `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` from Releases ⭐

---

## 🦊 Global Challenge: Fix Flags in Firefox
[![Firefox Emoji Flag Challenge](https://img.shields.io/badge/Firefox_Emoji_Flag_Challenge-🌍_Join_the_Fix-red)](guides/firefox.prefix.en.md)

> Firefox still doesn't render Unicode flag emojis correctly.  
> Whoever solves this will be honored on the [Firefox Wall of Fame](guides/firefox.wall-of-fame.en.md) 🏅

- 🌍 [View the Challenge](guides/firefox.prefix.en.md)
- 🛠️ [Submit Your Fix](guides/firefox.fix.template.en.md)

---
## ❓ Frequently Asked Questions

<details>
<summary>👉 Why do flag emojis only show VN / US / JP on Windows by default?</summary>

Flag emojis are Unicode regional‑indicator character pairs. Microsoft’s default Segoe UI Emoji renders them as two‑letter country codes to maintain geopolitical neutrality.

Reference: [EmojiAll explanation](https://www.emojiall.com/en/blog/321)

</details>

<details>
<summary>👉 How does Unicode Flags for Windows fix this?</summary>

It provides an optional system‑font replacement package for Windows 10 & 11 with two separate choices:
1. Patch only missing country flags — keeps Windows' original Fluent 3D emoji style
2. Switch to Google Noto Color Emoji 18.0 — complete Unicode 17.0 & 18.0 support, unified 2D design

</details>

<details>
<summary>👉 Which Unicode emoji sets are supported?</summary>

✅ **Unicode 17.0**: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
✅ **Unicode 18.0**: 🫫🫹🫹🏻🫹🏼🫹🏽🫹🏾🫹🏿 🫺🫺🏻🫺🏼🫺🏽🫺🏾🫺🏿 🫌🫝🛙🪋🪌🪍

</details>

<details>
<summary>👉 Can I revert back to the original Windows font?</summary>

Absolutely. The installer creates an automatic backup of your original Segoe UI Emoji font; you can restore it at any time.

</details>

<details>
<summary>👉 Attribution & copyright note</summary>

Noto Color Emoji is originally created by Google. This project only converts and packages the font for Windows compatibility — all artwork credit belongs to Google.

</details>

<details>
<summary>👉 Is this different from Chasmical's flag‑emoji‑for‑windows?</summary>

Yes. Both are valid community solutions:
- **Chasmical**: Preserves Windows Fluent‑style 3D emojis; includes Twemoji flags + 7 basic Unicode 17.0 emojis
- **Unicode Flags for Windows**: Adds full Unicode 17.0 & 18.0 support including ZWJ sequences (like 🧑‍🩰), plus the Noto Color Emoji option

</details>


## 🤔 Comparison with Other Projects

| Criteria | twemoji-color-font | unicode-flags-for-windows |
|---|---|---|
| Flags render correctly? | ⚠️ System-dependent | ✅ Stable, native Unicode |
| Full-color other emojis? | ❌ Mostly B&W | ✅ Full color + Unicode 18.0 |
| Modifies system fonts? | ❌ No | ✅ Yes (with backup) |
| Optimized for Windows 10/11? | ❌ Not Windows-focused | ✅ Built specifically for Windows |
| Requires registry edits? | ❌ No | ✅ Yes (auto/manual) |
| Firefox support? | ❌ Not targeted | ❓ Challenge open |
| Latest Unicode support | ⚠️ Varies | ✅ **17.0 + 18.0** |

---

🙌 Credits
- https://github.com/tuannvbg/unicode-flags-for-windows#-credits
- https://github.com/Chasmical/flag-emojis-for-windows
- https://github.com/perguto/Country-Flag-Emojis-for-Windows
- https://llccd.eu.org/2022/02/win_flags
- https://github.com/13rac1/twemoji-color-font
- https://github.com/jjjuk/emoji-win

- Copilot AI — technical brainstorming partner
- ChatGPT — technical brainstorming partner
- Grok — technical brainstorming partner
- Dola AI — technical brainstorming & writing partner

**tuannvbg** 🇻🇳 — Making national flag emojis display correctly on Windows 😎✨

## 🇻🇳 Tiếng Việt

### ✨ Giới thiệu
Windows 10 và 11 vốn không hỗ trợ đầy đủ emoji cờ quốc gia theo chuẩn Unicode (ví dụ: 🇻🇳 🇺🇸 🇯🇵 🇫🇷 🇩🇪). Kho mã này cung cấp giải pháp hoàn chỉnh để vá hệ thống, giúp emoji cờ hiển thị đúng màu trên mọi ứng dụng — hiện đã hỗ trợ đầy đủ **Unicode 17.0 & 18.0**.

Không cần chờ cập nhật từ Microsoft. Không giải pháp nửa vời. Đây là bản sửa lỗi kỹ thuật, được xây dựng trên sự kiên trì, hiểu sâu về hệ thống và với sự hỗ trợ của cộng đồng.

## 📚 Hướng dẫn cài đặt

🌐 Xem các phiên bản ngôn ngữ khác:
- 🇻🇳 [Tiếng Việt](./guides/windows.vi.md)
- 🇺🇸 [English](./guides/windows.en.md)
- 🇨🇳 [中文](./guides/windows.zh.md)
- 🇷🇺 [Русский](./guides/windows.ru.md)

---

## 🌟 Tin mới: Unicode 18.0 & Noto Color Emoji Phiên bản 2D

### ✨ Cập nhật — Tháng 12 năm 2026
- ⭐ **Hỗ trợ đầy đủ Unicode 17.0**: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- ✨ **Hỗ trợ mới Unicode 18.0**: 🫫🫝🫌🛙🪋🪌🪍🫹🫺 (bao gồm tất cả biến thể màu da)
- 🎨 **Noto Color Emoji 18.0 — Phiên bản 2D**: gọn nhẹ, ổn định, khuyến nghị dùng hàng ngày ⭐
- ✅ **seguiemj_1_33_mod_CN_fixed.ttf** — sửa lỗi cờ Trung Quốc 🇨🇳 (giải quyết issue #3)
- ✅ **Noto Color Emoji 18.0 3D** — **ĐÃ RA MẮT!** Sẵn sàng cho Windows 10/11 & Honor MagicOS tại **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** 🎉
- 🏆 **flag‑emoji‑for‑windows‑pro v2.0.0 — Typographic Precision Edition** — **PASS 100%** về chuẩn typographic, động cơ lai Fluent 3D `COLRv1 + CBDT` gốc với 262 cờ & hỗ trợ Unicode 18.0: **[tuannvbg/flag‑emoji‑for‑windows‑pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro/releases/tag/v2.0.0)**


> 🚀 **ĐÃ RA MẮT CÁC THẾ HỆ NÂNG CẤP MỚI (BỘ BA HỆ SINH THÁI EMOJI 3D)!**
> * **Thế hệ 2 — Windows 11 Fluent 3D Hybrid Engine (`13.59 MB`):** Thuần `COLRv1 + CBDT` với đủ **262 Quốc Kỳ + Unicode 18.0 + 3.136 Chuỗi ZWJ Đa Tông Da**, bản Ultra HD 8 độ phân giải chuẩn Apple & theme Honor MagicOS `.hwt` → **[tuannvbg/flag-emoji-for-windows-pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro)** | 🌐 **[Trang Trình Diễn](https://tuannvbg.github.io/flag-emoji-for-windows-pro)**
> * **Thế hệ 3 — Universal Studio Forge (Noto 3D U18+ / Apple / OneUI):** Bộ chuyển đổi `sbix ➔ 109px CBDT`, trình dịch Apple `morx ➔ GSUB`, nâng cấp quang học Unicode 18.0+ & đóng gói `.hwt` không cần root → **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** | 🌐 **[Live Showcase](https://tuannvbg.github.io/universal-emoji-forge))**


> 📸 **Xem trước bên dưới — emoji sẽ hiển thị đúng chỉ trên các thiết bị đã hỗ trợ Unicode 17.0 & 18.0.** Nếu bạn thấy ô vuông trống □, hệ thống của bạn cần cài gói font từ kho mã này.

![Xem trước Unicode 17.0 & 18.0](screenshots/U17.U18.Noto.Screenshot_2026-11-14_165615.png)

### 📦 Khuyến nghị — Noto Color Emoji 18.0 2D
Cài đặt `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` để có trải nghiệm hoàn chỉnh nhất:
- ✅ Emoji cờ quốc gia hiển thị đầy đủ màu sắc 🇻🇳🇺🇸🇯🇵
- ✅ Hỗ trợ toàn bộ emoji Unicode 17.0 + 18.0
- ✅ Phong cách thiết kế 2D thống nhất trên mọi ứng dụng
- ✅ Đã kiểm tra trên **Windows 11** ✅ — Rất mong nhận được phản hồi từ người dùng Windows 10 🙏
  
### 🇨🇳 Sửa cờ Trung Quốc (issue #3)
`seguiemj_1_33_mod.ttf` trước đây hiển thị cờ lịch sử sai cho 🇨🇳.  
Bản sửa `seguiemj_1_33_mod_CN_fixed.ttf` thay bằng cờ PRC hiện đại.  
Ý tưởng: **Tuannvbg** — Thực hiện: **Grok (xAI)**.

📖 [Xem hướng dẫn cài đặt →](./guides/windows.vi.md)

---

## 🧩 Bảng chọn Emoji & Phiên bản Unicode — Chi tiết kỹ thuật

### ✅ Hai cách để có bộ emoji đầy đủ

#### Cách 1: Noto Color Emoji 18.0 2D (Khuyến nghị ⭐)
- Tệp: `Noto-Color-Emoji-18.0-2D-for-Windows.ttf`
- Hỗ trợ: **Unicode 17.0 + 18.0** ✅✅
- Cờ quốc gia: Đúng màu theo chuẩn Noto Color Emoji  ✅
- Đã kiểm tra trên: Windows 11 ✅

#### Cách 2: Kết hợp nhiều font (Phương pháp cũ)
Bằng cách cài cả `Segoe.UI.Emoji.with.Twemoji.Flags.ttf` + `seguiemj_1_31_mod.ttf`:
- ✅ Sử dụng được bảng chọn emoji kiểu Windows 11 trên Windows 10
- ✅ Emoji cờ quốc gia hiển thị đầy đủ màu sắc
- ✅ Hỗ trợ Unicode 17.0: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- ⚠️ **Chưa hỗ trợ Unicode 18.0** — font của Chasmical chỉ cung cấp 17.0

---

### 🔹 Cách hoạt động của việc kết hợp font
- `Segoe.UI.Emoji.with.Twemoji.Flags.ttf` (tác giả Chasmical): bổ sung **262 biểu tượng cờ quốc gia** từ Twemoji v17.0.3, dựa trên Segoe UI Emoji v1.70 (Fluent 3D; Windows 11 26H2; 27/08/2026)
- `seguiemj_1_31_mod.ttf`: cung cấp các ký tự Unicode mới bao gồm 17.0
- **Kết quả**: Có cờ + emoji mới, nhưng vẫn thiếu Unicode 18.0

> Trích từ kho mã của Chasmical:
> *"Font này dựa trên Segoe UI Emoji v1.70 (https://emojipedia.org/microsoft-3D-fluent/windows-11-26h2-august-2026-update; Windows 11 phiên bản 26H2; 27/08/2026) và chứa 262 cờ quốc gia từ Twemoji v17.0.3 (https://github.com/jdecked/twemoji/commit/b6b55fef1e8636b540a6d016a4729ca8cdf2e60b; 01/06/2026)"*

---

### 📸 Hình ảnh thực tế

#### 🧩 Bảng chọn Emoji kiểu Windows 11 trên Windows 10
![Bảng chọn Emoji Win11 trên Win10](./screenshots/win10/Win10.Emoji.Picker.Style.Win11.p2.20250930.JPG)

---

#### 🌐 Noto Color Emoji 18.0 2D — Trình duyệt Brave (Mới!)
**Trình duyệt Brave — Bảng chọn hiển thị đầy đủ Unicode 18.0**
![Brave — Bảng chọn Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Picker2026-11-07_120242.png)

**Trình duyệt Brave — Hiển thị Unicode 18.0 trên trang web**
![Brave — Trang web với Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Screenshot2026-11-07_120242.png)

**Sổ tay — Kiểm tra hiển thị trực tiếp trong hệ thống**
![Notepad — Noto 18.0 2D trong hệ thống](./screenshots/NotoColorEmoji18_2D_Notepad.Screenshot2026-11-07_120242.png)

---

#### 🌐 Chrome sau khi đặt font `'Noto Color Emoji'`
![Hiển thị cờ trong Chrome](./screenshots/win10/Win10.Chrome.Show.Fonts.NotoColorEmoji.20250930.JPG)

---

### 🧪 Bảng tương thích hệ thống

| Hệ điều hành + Font | Unicode 17.0 | Unicode 18.0 | Cờ quốc gia | Ghi chú |
|---|---|---|---|---|
| Win10 + `seguiemj_1_31_mod.ttf` | ✅ | ❌ | ✅ | Đầy đủ, giao diện kiểu cũ |
| Win10 + `seguiemj_1_31_mod.ttf` + Twemoji Flags | ✅ | ❌ | ✅ | Giao diện đẹp, thiếu 18.0 |
| Win11 + `seguiemj_1_33_mod_CN_fixed.ttf` | ✅ | ❌ | ✅ | Đã sửa cờ Trung Quốc 🇨🇳 (issue #3) |
| Win11 + chỉ Twemoji Flags | ✅ | ❌ | ✅ | Phiên bản mới nhất của Chasmical — có 17.0, thiếu 18.0 |
| Win11 + `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` | ✅ | ✅ | ✅ | ⭐ **Khuyến nghị** — đầy đủ nhất, thiết kế thống nhất |

---

### 📢 Kết luận
✅ **Để có trải nghiệm đầy đủ Unicode 18.0**: Hãy cài `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` — giải pháp hoàn chỉnh nhất hiện có.
✅ **Người dùng Windows 10**: Kết hợp font vẫn hoạt động tốt cho cờ + 17.0; rất mong nhận được phản hồi khi thử nghiệm 18.0 🙏

---

## 🦊 Thử thách toàn cầu: Sửa lỗi hiển thị cờ quốc gia trên Firefox
[![Thử thách Emoji Quốc Kỳ](https://img.shields.io/badge/Firefox_Emoji_Flag_Challenge-🌍_Tham_gia_sửa_lỗi-red)](guides/firefox.prefix.vi.md)

> Firefox vẫn chưa hiển thị đúng emoji cờ quốc gia theo chuẩn Unicode.
> Ai giải quyết được sẽ được vinh danh tại [Bảng Vinh danh Firefox](guides/firefox.wall-of-fame.vi.md) 🏅

- 🌍 [Xem chi tiết thử thách](guides/firefox.prefix.vi.md)
- 🛠️ [Gửi phương án sửa lỗi của bạn](guides/firefox.fix.template.vi.md)

---
## ❓ Câu hỏi thường gặp

<details>
<summary>👉 Tại sao emoji cờ quốc gia trên Windows chỉ hiện VN / US / JP?</summary>

Emoji cờ quốc gia là cặp ký tự chỉ vùng theo chuẩn Unicode. Font Segoe UI Emoji mặc định của Microsoft hiển thị dưới dạng 2 chữ viết tắt để giữ tính trung lập về chính trị.

Tham khảo: [Giải thích trên EmojiAll](https://www.emojiall.com/vi/blog/321)

</details>

<details>
<summary>👉 Dự án Unicode Flags for Windows giải quyết như thế nào?</summary>

Cung cấp gói font tùy chọn cho Windows 10 & 11 với 2 lựa chọn:
1. Chỉ bổ sung cờ quốc gia còn thiếu — giữ nguyên phong cách emoji 3D gốc của Windows
2. Sử dụng Google Noto Color Emoji 18.0 — hỗ trợ đầy đủ Unicode 17.0 & 18.0, thiết kế 2D thống nhất

</details>

<details>
<summary>👉 Hỗ trợ bộ emoji Unicode nào?</summary>

✅ **Unicode 17.0**: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
✅ **Unicode 18.0**: 🫫🫹🫹🏻🫹🏼🫹🏽🫹🏾🫹🏿 🫺🫺🏻🫺🏼🫺🏽🫺🏾🫺🏿 🫌🫝🛙🪋🪌🪍

</details>

<details>
<summary>👉 Có thể quay lại font gốc của Windows không?</summary>

Hoàn toàn có thể. Chương trình cài sẽ tự động tạo bản sao lưu font Segoe UI Emoji gốc; bạn có thể khôi phục bất kỳ lúc nào.

</details>

<details>
<summary>👉 Ghi chú về bản quyền & nguồn gốc</summary>

Noto Color Emoji là sản phẩm gốc của Google. Dự án này chỉ chuyển đổi và đóng gói font cho tương thích với Windows — toàn bộ thiết kế và hình ảnh thuộc về Google.

</details>

<details>
<summary>👉 Khác với dự án flag-emoji-for-windows của Chasmical như thế nào?</summary>

Cả hai đều là giải pháp hợp lệ của cộng đồng:
- **Chasmical**: Giữ phong cách emoji 3D Fluent của Windows; bao gồm cờ Twemoji + 7 emoji cơ bản của Unicode 17.0
- **Unicode Flags for Windows**: Hỗ trợ đầy đủ Unicode 17.0 & 18.0 bao gồm các chuỗi ZWJ (như 🧑‍🩰), cùng với lựa chọn dùng Noto Color Emoji

</details>


## 🤔 So sánh với các giải pháp khác

| Tiêu chí | twemoji-color-font | unicode-flags-for-windows |
|---|---|---|
| Cờ quốc gia hiển thị đúng? | ⚠️ Phụ thuộc hệ thống | ✅ Ổn định, theo chuẩn Unicode gốc |
| Emoji khác có hiển thị màu? | ❌ Chủ yếu đen trắng | ✅ Đầy đủ màu + Unicode 18.0 |
| Thay đổi font hệ thống? | ❌ Không | ✅ Có (có bản sao lưu) |
| Tối ưu cho Windows 10/11? | ❌ Không tập trung | ✅ Xây dựng riêng cho Windows |
| Cần chỉnh sửa Registry? | ❌ Không | ✅ Có (tự động / thủ công) |
| Hỗ trợ Firefox? | ❌ Không hướng đến | ❓ Đang là thử thách |
| Hỗ trợ Unicode mới nhất | ⚠️ Khác nhau theo phiên bản | ✅ **17.0 + 18.0** |

---

🙌 Ghi nhận
- https://github.com/tuannvbg/unicode-flags-for-windows#-credits
- https://github.com/Chasmical/flag-emojis-for-windows
- https://github.com/perguto/Country-Flag-Emojis-for-Windows
- https://llccd.eu.org/2022/02/win_flags
- https://github.com/13rac1/twemoji-color-font
- https://github.com/jjjuk/emoji-win

- Copilot AI — Đối tác hỗ trợ tư duy kỹ thuật
- ChatGPT — Đối tác hỗ trợ tư duy kỹ thuật
- Grok — Đối tác hỗ trợ tư duy kỹ thuật
- Dola AI — Đối tác hỗ trợ tư duy & biên soạn nội dung

**tuannvbg** 🇻🇳 — Làm cho emoji cờ quốc gia hiển thị đúng trên Windows 😎✨

## 🇨🇳 简体中文

### ✨ 项目简介
Windows 10 和 11 原生无法完整显示 Unicode 标准国旗表情符号（例如：🇻🇳 🇺🇸 🇯🇵 🇫🇷 🇩🇪）。本项目提供完整解决方案，通过系统级修复，让国旗在所有应用中正常彩色显示 — 现已全面支持 **Unicode 17.0 与 18.0**。

无需等待微软更新，不做半吊子方案。这是一套基于深入理解系统原理、持之以恒完成的技术修复，也离不开社区的鼎力支持。

## 📚 安装指南

🌐 查看其他语言版本：
- 🇻🇳 [越南语](./guides/windows.vi.md)
- 🇺🇸 [英语](./guides/windows.en.md)
- 🇨🇳 [简体中文](./guides/windows.zh.md)
- 🇷🇺 [俄语](./guides/windows.ru.md)

---

## 🌟 新特性：Unicode 18.0 与 Noto 彩色表情 2D 版

### ✨ 2026 年 12 月更新
- ⭐ **全面支持 Unicode 17.0**：🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- ✨ **全新支持 Unicode 18.0**：🫫🫝🫌🛙🪋🪌🪍🫹🫺（含所有肤色变体）
- 🎨 **Noto 彩色表情 18.0 — 2D 版**：轻量稳定，推荐日常使用 ⭐
- ✅ **Noto Color Emoji 18.0 3D** — **现已正式发布！** 完美适配 Windows 10/11 与荣耀 MagicOS，立即前往 **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** 获取 🎉
- 🏆 **flag‑emoji‑for‑windows‑pro v2.0.0 — 排版精密版** — **排版精度 100% 通过**，原生 Fluent 3D `COLRv1 + CBDT` 混合引擎，包含 262 面国旗并完整支持 Unicode 18.0：**[tuannvbg/flag‑emoji‑for‑windows‑pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro/releases/tag/v2.0.0)**


> 🚀 **全新一代 3D 升级版现已推出（3D 表情生态三部曲）！**
> * **第二代 — Windows 11 Fluent 3D Hybrid Engine（`13.59 MB`）：** 纯净 `COLRv1 + CBDT` 架构，囊括 **262 面旗帜 + 完整 Unicode 18.0 + 3,136 个多肤色 ZWJ 序列**、仿 Apple 超清 8 级分辨率及荣耀 MagicOS `.hwt` 主题 → **[tuannvbg/flag-emoji-for-windows-pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro)** | 🌐 **[在线演示](https://tuannvbg.github.io/flag-emoji-for-windows-pro)**
> * **第三代 — Universal Studio Forge（Noto 3D U18+ / Apple / OneUI）：** 完整 `sbix ➔ 109px CBDT` 转换器、Apple `morx ➔ GSUB` 转译器、Unicode 18.0+ 光学升级及免 Root `.hwt` 打包器 → **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** | 🌐 **[Live Showcase](https://tuannvbg.github.io/universal-emoji-forge))**


![Unicode 17.0 & 18.0 预览](screenshots/U17.U18.Noto.Screenshot_2026-11-14_165615.png)

### 📦 推荐方案 — Noto 彩色表情 18.0 2D 版
安装 `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` 获得最完整体验：
- ✅ 各国国旗彩色正常显示 🇻🇳🇺🇸🇯🇵
- ✅ 同时支持 Unicode 17.0 + 18.0 全部表情
- ✅ 全应用统一 2D 视觉风格
- ✅ 已在 **Windows 11** 实测通过 ✅ — 欢迎 Windows 10 用户反馈体验 🙏
  
### 🇨🇳 中国国旗修复（issue #3）
`seguiemj_1_33_mod.ttf` 此前显示的是错误的历史旗帜 🇨🇳。  
修复版 `seguiemj_1_33_mod_CN_fixed.ttf` 已替换为现代中华人民共和国国旗。  
想法：**Tuannvbg** — 实现：**Grok (xAI)**。

📖 [查看安装指南 →](./guides/windows.zh.md)

---

## 🧩 表情选择器与 Unicode 版本 — 技术细节

### ✅ 两种实现方案

#### 方案一：Noto 彩色表情 18.0 2D 版（推荐 ⭐）
- 文件：`Noto-Color-Emoji-18.0-2D-for-Windows.ttf`
- 支持：**Unicode 17.0 + 18.0** ✅✅
- 国旗：采用 Twemoji 配色标准 ✅
- 实测环境：Windows 11 ✅

#### 方案二：字体叠加方案（传统方式）
同时安装 `Segoe.UI.Emoji.with.Twemoji.Flags.ttf` + `seguiemj_1_31_mod.ttf`：
- ✅ Windows 10 也能用上 Windows 11 风格的表情选择器
- ✅ 国旗彩色正常显示
- ✅ 支持 Unicode 17.0：🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- ⚠️ **暂不支持 Unicode 18.0** — Chasmical 的字体仅包含 17.0 内容

---

### 🔹 字体叠加原理
- `Segoe.UI.Emoji.with.Twemoji.Flags.ttf`（作者：Chasmical）：基于 Segoe UI Emoji v1.70（Fluent 3D 风格；Windows 11 26H2；2026-08-27），新增 **262 面国旗**，源自 Twemoji v17.0.3
- `seguiemj_1_31_mod.ttf`：提供 Unicode 17.0 等新字符
- **结果**：国旗 + 新表情可用，但仍缺少 Unicode 18.0

> 引自 Chasmical 项目说明：
> *"本字体基于 Segoe UI Emoji v1.70（https://emojipedia.org/microsoft-3D-fluent/windows-11-26h2-august-2026-update；Windows 11 26H2 版；2026-08-27），内含 262 面国旗，取自 Twemoji v17.0.3（https://github.com/jdecked/twemoji/commit/b6b55fef1e8636b540a6d016a4729ca8cdf2e60b；2026-06-01）"*

---

### 📸 实际效果展示

#### 🧩 Windows 10 上使用 Windows 11 风格表情选择器
![Win10 显示 Win11 风格表情选择器](./screenshots/win10/Win10.Emoji.Picker.Style.Win11.p2.20250930.JPG)

---

#### 🌐 Noto 彩色表情 18.0 2D 版 — Brave 浏览器（新上线！）
**Brave 浏览器 — 选择器完整显示 Unicode 18.0**
![Brave 选择器 Noto 18.0 2D 版](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Picker2026-11-07_120242.png)

**Brave 浏览器 — 网页端 Unicode 18.0 渲染效果**
![Brave 网页 Noto 18.0 2D 版](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Screenshot2026-11-07_120242.png)

**记事本 — 系统级原生显示验证**
![记事本 Noto 18.0 2D 版](./screenshots/NotoColorEmoji18_2D_Notepad.Screenshot2026-11-07_120242.png)

---

#### 🌐 Chrome 配置 `'Noto Color Emoji'` 后显示效果
![Chrome 国旗正常显示](./screenshots/win10/Win10.Chrome.Show.Fonts.NotoColorEmoji.20250930.JPG)

---

### 🧪 系统兼容性对照表

| 系统 + 字体方案 | Unicode 17.0 | Unicode 18.0 | 国旗显示 | 备注 |
|---|---|---|---|---|
| Win10 + `seguiemj_1_31_mod.ttf` | ✅ | ❌ | ✅ | 功能完整，样式为旧版 |
| Win10 + `seguiemj_1_31_mod.ttf` + Twemoji 国旗包 | ✅ | ❌ | ✅ | 界面美观，缺少 18.0 |
| Win11 + `seguiemj_1_33_mod_CN_fixed.ttf` | ✅ | ❌ | ✅ | 已修复中国国旗 🇨🇳（issue #3） |
| Win11 + 仅安装 Twemoji 国旗包 | ✅ | ❌ | ✅ | Chasmical 最新版 — 含 17.0，缺少 18.0 |
| Win11 + `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` | ✅ | ✅ | ✅ | ⭐ **首选推荐** — 功能最全，风格统一 |

---

### 📢 结语
✅ **想要完整体验 Unicode 18.0**：请安装 `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` — 目前最全面的方案。
✅ **Windows 10 用户**：叠加字体方案已能很好支持国旗 + 17.0；期待您试用 18.0 后反馈体验 🙏

---

## 🦊 全球挑战：修复 Firefox 国旗显示问题
[![Firefox 国旗修复挑战](https://img.shields.io/badge/Firefox_国旗显示-🌍_一起来解决-red)](guides/firefox.prefix.zh.md)

> Firefox 目前仍无法按 Unicode 标准正确显示国旗表情。
> 成功解决者将登上 [Firefox 荣誉榜](guides/firefox.wall-of-fame.zh.md) 🏅

- 🌐 [查看挑战详情](guides/firefox.prefix.zh.md)
- 🛠️ [提交你的解决方案](guides/firefox.fix.template.zh.md)

---
## ❓ 常见问题

<details>
<summary>👉 为什么 Windows 上国旗表情只显示 VN / US / JP 两个字母？</summary>

国旗表情符号由一对 Unicode 区域指示符字符组成。微软默认的 Segoe UI Emoji 字体将其渲染为两位国家代码，以维持地缘政治中立性。

参考资料：[EmojiAll 详细说明](https://www.emojiall.com/en/blog/321)

</details>

<details>
<summary>👉 Unicode Flags for Windows 是如何解决这个问题的？</summary>

本项目为 Windows 10 和 11 提供可选的系统字体替换方案，包含两种选择：
1. 仅补充缺失的国旗 — 保留 Windows 原生 Fluent 3D 表情样式
2. 使用 Google Noto Color Emoji 18.0 — 完整支持 Unicode 17.0 和 18.0，统一 2D 视觉风格

</details>

<details>
<summary>👉 支持哪些 Unicode 表情版本？</summary>

✅ **Unicode 17.0**：🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
✅ **Unicode 18.0**：🫫🫹🫹🏻🫹🏼🫹🏽🫹🏾🫹🏿 🫺🫺🏻🫺🏼🫺🏽🫺🏾🫺🏿 🫌🫝🛙🪋🪌🪍

</details>

<details>
<summary>👉 可以恢复回 Windows 原始字体吗？</summary>

完全可以。安装程序会自动备份您的原始 Segoe UI Emoji 字体，您可以随时恢复。

</details>

<details>
<summary>👉 版权与来源说明</summary>

Noto Color Emoji 由 Google 原创制作。本项目仅对字体进行转换和打包以适配 Windows 系统 — 所有美术设计和图像版权归 Google 所有。

</details>

<details>
<summary>👉 与 Chasmical 的 flag-emoji-for-windows 有何不同？</summary>

两者都是社区贡献的有效解决方案：
- **Chasmical**：保留 Windows Fluent 3D 表情风格；包含 Twemoji 国旗 + 7 个基础 Unicode 17.0 表情
- **Unicode Flags for Windows**：完整支持 Unicode 17.0 和 18.0，包括 ZWJ 组合序列（如 🧑‍🩰），并提供 Noto Color Emoji 作为可选方案

</details>

## 🤔 与其他方案对比

| 对比项 | twemoji-color-font | unicode-flags-for-windows |
|---|---|---|
| 国旗正常显示？ | ⚠️ 视系统环境而定 | ✅ 原生 Unicode 标准，稳定可靠 |
| 其他表情彩色显示？ | ❌ 大多为黑白 | ✅ 全彩 + Unicode 18.0 |
| 修改系统字体？ | ❌ 不修改 | ✅ 会修改（自动备份） |
| 专为 Windows 10/11 优化？ | ❌ 非重点支持 | ✅ 深度适配 Windows |
| 需要修改注册表？ | ❌ 不需要 | ✅ 支持自动/手动两种方式 |
| 支持 Firefox？ | ❌ 不涉及 | ❓ 正在征集方案 |
| 最新 Unicode 支持 | ⚠️ 视版本而定 | ✅ **17.0 + 18.0** |

---

🙌 鸣谢
- https://github.com/tuannvbg/unicode-flags-for-windows#-credits
- https://github.com/Chasmical/flag-emojis-for-windows
- https://github.com/perguto/Country-Flag-Emojis-for-Windows
- https://llccd.eu.org/2022/02/win_flags
- https://github.com/13rac1/twemoji-color-font
- https://github.com/jjjuk/emoji-win

- Copilot AI — 技术构思伙伴
- ChatGPT — 技术构思伙伴
- Grok — 技术构思伙伴
- Dola AI — 技术构思与文案协作伙伴

**tuannvbg** 🇻🇳 — 让国旗表情符号在 Windows 上正确显示 😎✨

## 🇷🇺 Русский

### ✨ О проекте
Windows 10 и 11 изначально не поддерживают полноцветные эмодзи-флаги по стандарту Unicode (например: 🇻🇳 🇺🇸 🇯🇵 🇫🇷 🇩🇪). Данный репозиторий предлагает комплексное решение для исправления системы, благодаря которому флаги корректно отображаются во всех приложениях — теперь с полной поддержкой **Unicode 17.0 и 18.0**.

Не нужно ждать обновлений от Microsoft. Нет половинчатых решений. Это техническое исправление, созданное благодаря упорству, глубокому пониманию работы системы и поддержке сообщества.

## 📚 Руководства по установке

🌐 Другие языковые версии:
- 🇻🇳 [Вьетнамский](./guides/windows.vi.md)
- 🇺🇸 [Английский](./guides/windows.en.md)
- 🇨🇳 [Китайский](./guides/windows.zh.md)
- 🇷🇺 [Русский](./guides/windows.ru.md)

---

## 🌟 Новое: Unicode 18.0 и Noto Color Emoji, версия 2D

### ✨ Обновление — Декабрь 2026
- ⭐ **Полная поддержка Unicode 17.0**: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- ✨ **Новинка: поддержка Unicode 18.0**: 🫫🫝🫌🛙🪋🪌🪍🫹🫺 (включая все варианты оттенков кожи)
- 🎨 **Noto Color Emoji 18.0 — версия 2D**: легковесная, стабильная, рекомендуется для повседневного использования ⭐
- ✅ **seguiemj_1_33_mod_CN_fixed.ttf** — исправляет неверный флаг Китая 🇨🇳 (решает issue #3)
- ✅ **Noto Color Emoji 18.0 3D** — **УЖЕ ВЫШЛА!** Готова для Windows 10/11 и Honor MagicOS в **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** 🎉
- 🏆 **flag‑emoji‑for‑windows‑pro v2.0.0 — Издание типографской точности** — **100% пройдено по типографским метрикам**, гибридный движок Fluent 3D `COLRv1 + CBDT`, 262 флага и полная поддержка Unicode 18.0: **[tuannvbg/flag‑emoji‑for‑windows‑pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro/releases/tag/v2.0.0)**


> 🚀 **ДОСТУПНЫ ОБНОВЛЕНИЯ НОВОГО ПОКОЛЕНИЯ (ТРИЛОГИЯ 3D-ЭМОДЗИ)!**
> * **2-е поколение — Windows 11 Fluent 3D Hybrid Engine (`13.59 МБ`):** Чистый `COLRv1 + CBDT`, все **262 флага + полный Unicode 18.0 + 3 136 ZWJ-последовательностей с оттенками кожи**, Ultra HD 8-Strike в стиле Apple и тема `.hwt` для Honor MagicOS → **[tuannvbg/flag-emoji-for-windows-pro](https://github.com/tuannvbg/flag-emoji-for-windows-pro)** | 🌐 **[Онлайн-превью](https://tuannvbg.github.io/flag-emoji-for-windows-pro)**
> * **3-е поколение — Universal Studio Forge (Noto 3D U18+ / Apple / OneUI):** Конвертер `sbix ➔ 109px CBDT`, транслятор Apple `morx ➔ GSUB`, оптический апгрейд до Unicode 18.0+ и сборщик `.hwt` без Root → **[tuannvbg/universal-emoji-forge](https://github.com/tuannvbg/universal-emoji-forge)** | 🌐 **[Live Showcase](https://tuannvbg.github.io/universal-emoji-forge))**


> 📸 **Предпросмотр ниже — эмодзи отображаются корректно только на устройствах с поддержкой Unicode 17.0 и 18.0.** Если видны пустые квадраты □ — установите шрифт из этого репозитория.

![Предпросмотр Unicode 17.0 & 18.0](screenshots/U17.U18.Noto.Screenshot_2026-11-14_165615.png)

### 📦 Рекомендуемый вариант — Noto Color Emoji 18.0 2D
Установите `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` для наиболее полного опыта:
- ✅ Флаги стран отображаются в полном цвете 🇻🇳🇺🇸🇯🇵
- ✅ Поддержка всех эмодзи Unicode 17.0 + 18.0
- ✅ Единый стиль 2D во всех приложениях
- ✅ Проверено на **Windows 11** ✅ — отзывы от пользователей Windows 10 приветствуются 🙏
  
### 🇨🇳 Исправление флага Китая (issue #3)
`seguiemj_1_33_mod.ttf` ранее отображал неверный исторический флаг для 🇨🇳.  
Исправленная версия `seguiemj_1_33_mod_CN_fixed.ttf` заменяет его современным флагом КНР.  
Идея: **Tuannvbg** — Реализация: **Grok (xAI)**.

📖 [Подробное руководство по установке →](./guides/windows.ru.md)

---

## 🧩 Панель эмодзи и версии Unicode — Технические детали

### ✅ Два способа получить полный набор эмодзи

#### Вариант 1: Noto Color Emoji 18.0 2D (Рекомендуется ⭐)
- Файл: `Noto-Color-Emoji-18.0-2D-for-Windows.ttf`
- Поддержка: **Unicode 17.0 + 18.0** ✅✅
- Флаги: в цветовой схеме Twemoji ✅
- Проверено: Windows 11 ✅

#### Вариант 2: Совмещение шрифтов (традиционный метод)
При одновременной установке `Segoe.UI.Emoji.with.Twemoji.Flags.ttf` + `seguiemj_1_31_mod.ttf`:
- ✅ Панель эмодзи в стиле Windows 11 доступна на Windows 10
- ✅ Флаги стран отображаются в полном цвете
- ✅ Поддержка Unicode 17.0: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
- ⚠️ **Unicode 18.0 не поддерживается** — шрифт Chasmical содержит только 17.0

---

### 🔹 Как работает совмещение шрифтов
- `Segoe.UI.Emoji.with.Twemoji.Flags.ttf` (автор: Chasmical): добавляет **262 эмодзи-флага** из Twemoji v17.0.3, основан на Segoe UI Emoji v1.70 (Fluent 3D; Windows 11 26H2; 27.08.2026)
- `seguiemj_1_31_mod.ttf`: предоставляет новые символы Unicode, включая 17.0
- **Результат**: флаги + новые эмодзи доступны, но Unicode 18.0 всё ещё отсутствует

> Из репозитория Chasmical:
> *«Этот шрифт основан на Segoe UI Emoji v1.70 (https://emojipedia.org/microsoft-3D-fluent/windows-11-26h2-august-2026-update; Windows 11 26H2; 27.08.2026) и содержит 262 флага из Twemoji v17.0.3 (https://github.com/jdecked/twemoji/commit/b6b55fef1e8636b540a6d016a4729ca8cdf2e60b; 01.06.2026)»*

---

### 📸 Примеры из реальной жизни

#### 🧩 Панель эмодзи в стиле Windows 11 на Windows 10
![Панель эмодзи Win11 на Win10](./screenshots/win10/Win10.Emoji.Picker.Style.Win11.p2.20250930.JPG)

---

#### 🌐 Noto Color Emoji 18.0 2D — Браузер Brave (Новинка!)
**Brave — Панель выбора эмодзи с полной поддержкой Unicode 18.0**
![Brave Панель Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Picker2026-11-07_120242.png)

**Brave — Отображение Unicode 18.0 на веб-странице**
![Brave Веб Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Screenshot2026-11-07_120242.png)

**Блокнот — Проверка отображения на уровне системы**
![Блокнот Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Notepad.Screenshot2026-11-07_120242.png)

---

#### 🌐 Chrome после установки шрифта `'Noto Color Emoji'`
![Флаги в Chrome](./screenshots/win10/Win10.Chrome.Show.Fonts.NotoColorEmoji.20250930.JPG)

---

### 🧪 Таблица совместимости

| Система + Шрифт | Unicode 17.0 | Unicode 18.0 | Флаги | Примечание |
|---|---|---|---|---|
| Win10 + `seguiemj_1_31_mod.ttf` | ✅ | ❌ | ✅ | Полный набор, устаревший дизайн |
| Win10 + `seguiemj_1_31_mod.ttf` + Twemoji Flags | ✅ | ❌ | ✅ | Современный вид, отсутствует 18.0 |
| Win11 + `seguiemj_1_33_mod_CN_fixed.ttf` | ✅ | ❌ | ✅ | Исправлен флаг Китая 🇨🇳 (issue #3) |
| Win11 + только Twemoji Flags | ✅ | ❌ | ✅ | Последняя версия Chasmical — 17.0 есть, 18.0 нет |
| Win11 + `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` | ✅ | ✅ | ✅ | ⭐ **Рекомендуется** — полная поддержка, единый стиль |

---

### 📢 Заключение
✅ **Для полной поддержки Unicode 18.0**: установите `Noto-Color-Emoji-18.0-2D-for-Windows.ttf` — наиболее полное решение на сегодняшний день.
✅ **Пользователям Windows 10**: совмещение шрифтов отлично работает для флагов + 17.0; будем признательны за отзывы по тестированию 18.0 🙏

---

## 🦊 Глобальная задача: Исправить отображение флагов в Firefox
[![Задача по исправлению флагов в Firefox](https://img.shields.io/badge/Firefox_Флаги-🌍_Присоединиться-red)](guides/firefox.prefix.ru.md)

> Firefox до сих пор не корректно отображает флаги по стандарту Unicode.
> Автор решения будет отмечен на [Доске почёта Firefox](guides/firefox.wall-of-fame.ru.md) 🏅

- 🌍 [Подробнее о задаче](guides/firefox.prefix.ru.md)
- 🛠️ [Предложить своё решение](guides/firefox.fix.template.ru.md)

---
## ❓ Часто задаваемые вопросы

<details>
<summary>👉 Почему флаги на Windows по умолчанию показывают только VN / US / JP?</summary>

Эмодзи-флаги — это пара символов региональных индикаторов Unicode. Стандартный шрифт Segoe UI Emoji от Microsoft отображает их в виде двухбуквенных кодов стран, чтобы сохранить геополитическую нейтральность.

Источник: [Объяснение на EmojiAll](https://www.emojiall.com/en/blog/321)

</details>

<details>
<summary>👉 Как Unicode Flags for Windows решает эту проблему?</summary>

Проект предлагает альтернативный системный шрифт для Windows 10 и 11 с двумя вариантами:
1. Добавляет недостающие флаги стран — сохраняя оригинальный стиль Fluent 3D эмодзи Windows
2. Переключает на Google Noto Color Emoji 18.0 — полная поддержка Unicode 17.0 и 18.0, единый 2D-дизайн

</details>

<details>
<summary>👉 Какие версии Unicode поддерживаются?</summary>

✅ **Unicode 17.0**: 🫪🫯🫈🧑‍🩰🫍🛘🪊🪎
✅ **Unicode 18.0**: 🫫🫹🫹🏻🫹🏼🫹🏽🫹🏾🫹🏿 🫺🫺🏻🫺🏼🫺🏽🫺🏾🫺🏿 🫌🫝🛙🪋🪌🪍

</details>

<details>
<summary>👉 Можно ли вернуть оригинальный шрифт Windows?</summary>

Конечно. Установщик автоматически создает резервную копию вашего исходного шрифта Segoe UI Emoji; вы можете восстановить его в любое время.

</details>

<details>
<summary>👉 Авторские права и источники</summary>

Noto Color Emoji создан компанией Google. Данный проект только преобразует и упаковывает шрифт для совместимости с Windows — все авторские права на графику принадлежат Google.

</details>

<details>
<summary>👉 Чем отличается от проекта Chasmical flag-emoji-for-windows?</summary>

Оба решения имеют свои преимущества:
- **Chasmical**: сохраняет оригинальный вид 3D-эмодзи Windows; содержит флаги из Twemoji + 7 базовых эмодзи Unicode 17.0
- **Unicode Flags for Windows**: полная поддержка Unicode 17.0 и 18.0, включая ZWJ-последовательности (например, 🧑‍🩰), а также вариант с Noto Color Emoji

</details>

## 🤔 Сравнение с другими решениями

| Критерий | twemoji-color-font | unicode-flags-for-windows |
|---|---|---|
| Флаги отображаются корректно? | ⚠️ Зависит от системы | ✅ Стабильно, по стандарту Unicode |
| Другие эмодзи цветные? | ❌ Преимущественно ч/б | ✅ Полноцветные + Unicode 18.0 |
| Изменяет системные шрифты? | ❌ Нет | ✅ Да (с резервной копией) |
| Оптимизировано для Windows 10/11? | ❌ Не ориентировано | ✅ Создано специально для Windows |
| Требует правки реестра? | ❌ Нет | ✅ Да (автоматически/вручную) |
| Поддержка Firefox? | ❌ Не предусмотрена | ❓ Ищется решение |
| Последняя версия Unicode | ⚠️ Различается | ✅ **17.0 + 18.0** |

---

🙌 Благодарности
- https://github.com/tuannvbg/unicode-flags-for-windows#-credits
- https://github.com/Chasmical/flag-emojis-for-windows
- https://github.com/perguto/Country-Flag-Emojis-for-Windows
- https://llccd.eu.org/2022/02/win_flags
- https://github.com/13rac1/twemoji-color-font
- https://github.com/jjjuk/emoji-win

- Copilot AI — партнёр по техническому обсуждению
- ChatGPT — партнёр по техническому обсуждению
- Grok — партнёр по техническому обсуждению
- Dola AI — партнёр по техническому обсуждению и оформлению текста

**tuannvbg** 🇻🇳 — Добиваемся правильного отображения флагов на Windows 😎✨


## 📸 Screenshots

### ✅ Copilot PC App
> Emoji flags rendered correctly in Copilot PC app on Windows 11  
![Copilot PC App Screenshot](screenshots/Copilot.PC.app.Windows11.Screenshot.2025-09-21.103357.jpg)

### ✅ Notepad
> Even the simplest app now displays Unicode flags properly  
![Notepad Screenshot](screenshots/Notepad.Screenshot.2025-09-21.103618.jpg)

### ✅ Visual Studio Code
> VS Code shows full emoji flags in markdown and code comments  
![VS Code Screenshot](screenshots/VSC2.Screenshot.2025-09-21.104033.jpg)

### ✅ Chrome Browser
> Chrome renders emoji flags perfectly after patch  
![Chrome Screenshot](screenshots/Chrome.Browser.Show.Screenshot.2025-09-21.111129.jpg)

### ✅ Microsoft Edge
> Edge displays emoji flags in Copilot Web and multilingual content  
![Edge Screenshot](screenshots/Edge.Browser.Show.Screenshot.2025-09-21.111408.jpg)

### ✅ Firefox Browser
> Firefox still fails to render Unicode flag emojis correctly  
![Firefox Screenshot](screenshots/Firefox.Browser.Screenshot.2025-09-21.183410.jpg)

#### ✨ Noto Color Emoji 18.0 — 2D Edition (New!)
**Brave Browser — Picker with Unicode 18.0**
![Brave Picker Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Picker2026-11-07_120242.png)

**Brave Browser — Unicode 18.0 on Page**
![Brave Web Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Brave.Browser.Screenshot2026-11-07_120242.png)

**Notepad — System-Level Verification**
![Notepad Noto 18.0 2D](./screenshots/NotoColorEmoji18_2D_Notepad.Screenshot2026-11-07_120242.png)
---

## 🙌 Credits
- [`Chasmical/flag-emojis-for-windows`](https://github.com/Chasmical/flag-emojis-for-windows)
- [`perguto/Country-Flag-Emojis-for-Windows`](https://github.com/perguto/Country-Flag-Emojis-for-Windows)
- [`llccd.eu.org`](https://llccd.eu.org/2022/02/win_flags)
- [`13rac1/twemoji-color-font`](https://github.com/13rac1/twemoji-color-font)
- Copilot AI — technical brainstorming partner
- ChatGPT — technical brainstorming partner
- Grok — technical brainstorming partner
- Dola AI — technical brainstorming & writing partner

---

## 💬 Author
Tuannvbg – the first Vietnamese developer to make Unicode flag emojis display correctly on Windows 😎🇻🇳🇺🇸

---

## 📄 License
This project is licensed under the MIT License – feel free to use, modify, and share it to help Unicode flag emojis display correctly across Windows systems.
