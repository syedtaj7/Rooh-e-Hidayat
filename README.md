<a id="readme-top"></a>

<div align="center">

<a href="https://github.com/syedtaj7/Rooh-e-Hidayat"><img src="docs/readme/hero.svg" width="100%" alt="Rooh-e-Hidayat: Umrah, Hajj and Quran guidance, redesigned"></a>

<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">&nbsp;<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">&nbsp;<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">

*Rooh-e-Hidayat* means "spirit of guidance". A spiritual companion for Umrah, Hajj and the Quran, with a gentle animated design.

[**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quick start**](#-quick-start)

</div>

<img src="docs/readme/divider.svg" width="100%" alt="">

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🕋 Umrah reader
The Umrah rites as a guided, page-by-page reader.

</td>
<td width="50%" valign="top">

### 🐪 Hajj reader
The days of Hajj, step by step.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📖 Quran reader
A clean Quran reading experience.

</td>
<td width="50%" valign="top">

### 💬 Daily quotes
Short reminders on the home page.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔐 Sign in
Firebase login with a personal dashboard.

</td>
<td width="50%" valign="top">

### ✨ Smooth motion
Page transitions and animations with Framer Motion, plus light and dark themes.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🧭 How it works

```mermaid
flowchart LR
  H[Home · quotes]:::a --> N{Navigation grid}:::b
  N --> U[Umrah]:::a
  N --> J[Hajj]:::a
  N --> Q[Quran]:::a
  N --> L[Login]:::b --> D[Dashboard]:::a
  classDef a fill:#14b8a622,stroke:#14b8a6
  classDef b fill:#eab30822,stroke:#eab308
```

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🚀 Quick start

```bash
git clone https://github.com/syedtaj7/Rooh-e-Hidayat
cd Rooh-e-Hidayat
npm install
npm run dev      # http://localhost:3000
```

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```text
public/             # icons and patterns
src/                # app routes (umrah, hajj, quran, dashboard, login) and readers
.vscode/
next.config.ts
package.json
README.md
tailwind.config.ts
tsconfig.json
umrah.md            # source text for the Umrah guide
```

</details>

<details>
<summary><b>🧱 Tech stack</b></summary>

<br>

<p align="center">
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/React-149ECA?style=for-the-badge&logo=react&logoColor=white" alt="React">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
<img src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white" alt="Framer Motion">
</p>

</details>


See also **[The Ummah Lab](https://github.com/syedtaj7/theummahlab)**, the first version built with Vite.


<img src="docs/readme/divider.svg" width="100%" alt="">

<div align="center">
<sub>Made by <a href="https://github.com/syedtaj7">@syedtaj7</a> · <a href="#readme-top">Back to top ↑</a></sub>
</div>
