# 🏮 Tappy Food — Night-Market Street Food Delivery 🏮

Welcome to the **Tappy Food** repository! 🌮🍔 This is a premium, flat-designed, single-page web application featuring high-contrast colors, chunky typography, and bold aesthetics inspired by street-side food stalls and late-night markets.

---

## 🎨 Theme Overview: "Street Food"
The project uses the **Street Food** design language: a flat, vintage-modern aesthetic reminiscent of fresh butcher paper menus, dark marker headlines, and neon sign boards.

### 🌟 Key Design Pillars
*   **Flat Over Gradients 🟦:** Gradients are strictly avoided. All cards, borders, buttons, and backgrounds use pure flat colors to achieve a high-impact, clean look.
*   **The Single-Accent Rule 🎯:** The high-visibility Tertiary Neon Red (`#F23C3C`) is reserved for exactly **one** primary call-to-action (CTA) per viewport.
*   **Negative Space 🌬️:** Negative space is a first-class feature here. The warm neutral background carries the layout without unnecessary clutter.

---

## 🖌️ Design Specs & System Tokens

### 🎨 Color Palette
| Color | Token | HEX Code | Purpose |
|---|---|---|---|
| **Background (Butcher Paper)** | `neutral` | `#F5E9CF` | The primary foundation of the viewport. |
| **Surfaces (Cards & Headers)** | `surface` | `#FCF3DC` | Holds card contents, inputs, and the sticky nav. |
| **Headline Text** | `primary` | `#1A0F05` | Bold headings, brand marks, and body text. |
| **Muted Details & Borders** | `secondary` | `#7A6A54` | Secondary text, borders, and input labels. |
| **Action Accent** | `tertiary` | `#F23C3C` | Highlighted CTA button (Neon accent). |

### 🔠 Typography (Google Fonts)
*   **Display Header (Hero Titles) 📢:** `Bowlby One`, `4.5rem`, Weight: 400, Letter-spacing: `-0.01em`
*   **H1 (Section Headings) 🏷️:** `Bowlby One`, `2.4rem`, Weight: 400
*   **Body Paragraphs 📄:** `DM Sans`, `1rem`, Line-height: `1.55`
*   **Labels & Metadata 🔖:** `DM Sans`, `0.78rem`, Weight: 700 (Bold), Letter-spacing: `0.06em` (Uppercase)

### 📐 Spacing & Borders
*   **Rounded Corners (`border-radius`):**
    *   `sm`: `4px` (Inputs & Labels)
    *   `md`: `8px` (Buttons)
    *   `lg`: `14px` (Surfaces & Cards)
*   **Spacing Units (`margin`/`padding`):**
    *   `sm`: `8px`
    *   `md`: `16px`
    *   `lg`: `32px` (Card padding, section gaps)

---

## 🚀 How to Run the Project

Since this is a lightweight, production-ready static site, you don't need complex bundlers! You can run it instantly:

### 1️⃣ Option A: Double-Click (Simple)
Simply open your File Explorer, navigate to the folder, and double-click **`index.html`** to load it directly in any modern browser.

### 2️⃣ Option B: Run a Local Dev Server (Recommended)
If you want smooth anchor transitions and a proper local environment, spin up a server:

*   **Node.js (npm):**
    ```bash
    npx http-server
    ```
*   **Python:**
    ```bash
    python -m http.server 8000
    ```
    *(Then open `http://localhost:8000` in your browser)*

---

## 📂 Project Structure
```bash
CSS Selector/
├── index.html       # 📄 Core HTML structure with semantic elements and inline SVGs
├── style.css        # 🎨 Neo-Brutalist CSS Styles & Theme Tokens
├── README.md        # 📖 Documentation (You are here!)
└── Gemini_...png    # 🖼️ Local backup resource image
```

Enjoy exploring the night market flavors with **Tappy Food**! 🍜✨
