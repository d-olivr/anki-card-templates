<div align="center">

# 🎃 Hollows Eve — Card Template

<br>

<img src="https://img.shields.io/badge/HTML5-2b1838?style=for-the-badge&logo=html5&logoColor=ffc98a" />
<img src="https://img.shields.io/badge/CSS3-2b1838?style=for-the-badge&logo=css3&logoColor=ffc98a" />

</div>

<br>

A dark, purple-and-orange Anki card template for general study use, made for spooky season: a simple **front/back** layout with an optional example tucked behind a hint. It inherits the structure of [Anki Clover](https://github.com/d-olivr/anki-card-templates/blob/main/anki-clover-card-template), but swaps the greens for a Halloween palette, with spiderwebs in the corners, glowing accents and spooky emojis all around. Featuring a 'session' topbar plus decorated bubbles.

---

## 🟣 Preview
<div align="center">
   <img width="978" height="672" alt="preview" src="https://github.com/user-attachments/assets/a5aad285-c4d0-4572-a10e-d987ff8b559a" />
</div>


> Screenshots taken on Anki Desktop 25.09.2 using the [Onigiri](https://ankiweb.net/shared/info/1210908941) addon.

<br>

---

<br>

## 🦇 Features

### 🟠 Session topbar

A pill at the top of the card showing `study session` with a 🎃 in front of it, and the note's tags displayed right alongside it whenever the note has any, so it can give context without cluttering.

### 🟠 Decorated bubbles

Front and back share the same question bubble, with the `🦇` and `🕷️` emojis placed in the corners as decoration. You can change the emojis by adjusting the front and back html code. You can even use kaomojis instead, which looks super cute too (｡•̀ᴗ-)✧

### 🟠 Spiderwebs & glow

The card has spiderwebs in the top-right and bottom-left corners, drawn as inline SVG backgrounds (no extra files needed), plus soft orange and purple glows behind the content. On mobile the card drops the rounded frame and the webs shrink to fit the screen.

### 🟠 Collapsible example

The `eg` field stays hidden by default behind Anki's native hint (`{{hint:eg}}`), rendered with MathJax support (`{{mathjax:hint:eg}}`). The hint button gets a little 👻 and opens into a dashed purple box. This section comes in handy for extra context, formulas, or notes without cluttering the answer itself. Learn more about the [hint feature](https://docs.ankiweb.net/templates/fields.html#hint-fields)

### 🟠 Code rendering

Inline `code` becomes a dark pill with soft orange text, and `<pre><code>` blocks turn into a block styled like VSCode, with a subtle purple border. Using `<b>` inside `code`/`pre` highlights a specific token in the accent orange.

### 🟠 Math support

CSS is already set up for MathJax (`mjx-container`) and KaTeX, with both inline and block (`display="true"`) formulas respecting the card's width and alignment.

### 🟠 Cloze support

Cloze deletions are styled through the `.cloze` class, rendered in the accent orange with extra bold weight and a glow, so the hidden part stands out clearly from the rest of the card text.

### 🟠 Image Occlusion support

Image occlusion cards are styled to match the deck's theme: masks use the accent orange for active shapes and a muted purple for inactive ones.

### 🟠 Responsive layout

Dedicated `.mobile` rules shrink paddings, font sizes, and the background webs to better fit the Anki mobile screen, with no extra configuration needed.

<br>

---

<br>

## 🗂️ Field structure

| Field | Used in template | Description |
|---|---|---|
| `front` | `{{edit:front}}` (Front and Back) | Question / prompt, shown on both sides of the card |
| `back` | `{{edit:back}}` (Back) | Answer, shown in the answer bubble after flipping |
| `eg` | `{{mathjax:hint:eg}}` (Back) | Optional example or extra note, hidden behind a hint |
| `Tags` | `{{Tags}}` (Front and Back) | Displayed next to `study session` in the topbar whenever the note has tags |

<br>

---

<br>

## 🧛 Installation

1. Make sure to download the [Coolvetica Font](https://www.dafont.com/coolvetica.font).
2. Rename the font file to `_coolvetica_rg.ttf` (the exact name used in `@font-face`) and drop it into your [Anki media folder](https://docs.ankiweb.net/files.html#media):
   - **Windows:** `%APPDATA%\Anki2\<profile>\collection.media\`
   - **macOS:** `~/Library/Application Support/Anki2/<profile>/collection.media/`
   - **Linux:** `~/.local/share/Anki2/<profile>/collection.media/`
3. In Anki, click `Add`, then `Manage` next to Type, then `Add` and select `Basic` to create a new note type.
4. Select the new note type and click `Cards...`
5. Paste `front.html` into "Front Template", `back.html` into "Back Template", and `style.css` into "Styling", then click `Save`.
6. Back in `Manage Note Types`, select the note type and click `Fields...` to rename/add fields so they match `front`, `back` and `eg`, as described in the table above.
7. When creating new cards, select this template's note type and fill in the fields as described above.
8. Done :)

> **NOTE:** The font filename must start with `_` so Anki doesn't strip it during sync or delete it when [checking media](https://docs.ankiweb.net/media.html#checking-media).
