# Gemini-chan Elements — Antigravity UI Theme Collection

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

A four-theme UI plugin for **Google Antigravity** inspired by Gemini 4's chemical elements: **Oxygen (`08 O`)**, **Carbon (`06 C`)**, **Neon (`10 Ne`)**, and **Helium (`02 He`)**. Pairs seamlessly with the **[Gemini-chan & Claude-chan Antigravity Pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet)** sidebar plugin.

---

## Preview

### Gemini · Oxygen (`08 O`, Dark) — New in v2.1.0
![Gemini Oxygen Animated Home](assets/home-oxygen.webp)

### Gemini · Carbon (`06 C`, Dark)
![Gemini Carbon Home](previews/01_carbon_home.png)
![Gemini Carbon Chat and Synced Pet](previews/04_carbon_chat_pet.png)

### Gemini · Neon (`10 Ne`, Dark)
![Gemini Neon Home](previews/02_neon_home.png)
![Gemini Neon Chat and Synced Pet](previews/05_neon_chat_pet.png)

### Gemini · Helium (`02 He`, Light)
![Gemini Helium Home](previews/03_helium_home.png)
![Gemini Helium Chat and Synced Pet](previews/06_helium_chat_pet.png)

---

## Included Themes

| Theme | Mode | Element & Spectrum | Palette Vibe |
| --- | --- | --- | --- |
| **Gemini · Oxygen** | Dark | `08 O` · Water garden & paramagnetic orbitals | Neutral charcoal `#1A1C20` with oxygen sky-blue `#3B79B8` accents & seamless animated WebP wallpaper |
| **Gemini · Carbon** | Dark | `06 C` · Graphene & diamond refraction | Low-glare charcoal `#1B1C20` with warm gold hairlines and cobalt accents |
| **Gemini · Neon** | Dark | `10 Ne` · `640 nm` neon discharge glow | Deep indigo-charcoal `#1A1C25` with muted crimson-coral & violet accents |
| **Gemini · Helium** | Light | `02 He` · Ice-blue & `587.6 nm` D3 gold | Calm cool dove-gray `#C4CDDB` with crisp slate text and aurora blue accents |

### Design Details
- **Built for daily coding**: Low-glare charcoal dark surfaces and calm dove-gray light surfaces tuned to WCAG AA contrast for long sessions without harsh pure-white text or jarring syntax overrides.
- **Home vs. Chat split**: Animated Gemini-chan Home wallpapers (seamless looping animated WebP for Oxygen; CSS-animated 2K SVGs for Carbon, Neon, and Helium) on the **New Chat** home screen; once you start chatting, Gemini-chan steps aside and leaves clean, character-free botanical/orbital accents so text and code stay sharp.
- **Native CSS-animated SVG accents**: Gently swaying botanical petals and bubbles for Oxygen, or slowly orbiting electron shells (`2,4` for Carbon, `2,8` for Neon, `2` for Helium) in the top-right corner plus soft drifting motes above the composer — zero scripts, zero prompt tokens, respects `prefers-reduced-motion`.
- **Automatic pet sync**: When paired with **[Gemini-chan & Claude-chan Antigravity Pet](https://github.com/OrangeOrcaDraws/gemini-chan-antigravity-pet)**, the sidecar inherits the active theme palette automatically.

---

## Installation

### Quick Install (macOS / Linux)

Clone straight into your global Antigravity plugins directory:

```bash
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git ~/.gemini/config/plugins/gemini-chan-theme
```

### Quick Install (Windows)

**PowerShell:**

```powershell
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme"
```

**Command Prompt (CMD):**

```cmd
git clone https://github.com/OrangeOrcaDraws/gemini-chan-theme.git "%USERPROFILE%\.gemini\config\plugins\gemini-chan-theme"
```

**Without Git (ZIP download):** Click **Code → Download ZIP**, extract the archive into `%USERPROFILE%\.gemini\config\plugins\gemini-chan-theme\` so `plugin.json` sits directly inside that folder (not nested inside an extra subfolder), then restart Antigravity if the plugin does not appear immediately.

### Update

```bash
# macOS / Linux
git -C ~/.gemini/config/plugins/gemini-chan-theme pull

# Windows (PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\gemini-chan-theme" pull
```

### Apply in Antigravity

1. Open **Plugins** in Antigravity (or **Settings > Appearance > Preset**).
2. Find **Gemini-chan Elements** and click **Apply** on **Gemini · Oxygen**, **Gemini · Carbon**, **Gemini · Neon**, or **Gemini · Helium**.
3. Open **New Conversation** to see the 2K Home wallpaper, and any active conversation to see the orbital Chat background and animated atomic emblem.

To switch back anytime, select **Default** (or any other preset) under **Settings > Appearance > Preset**.

---

## License & Credits

- **Plugin configuration & SVG animations**: MIT License (see [LICENSE](LICENSE)).
- **Gemini-chan artwork & wallpapers**: Created by [@OrangeOrcaDraws](https://x.com/OrangeOrcaDraws), shared under CC BY-NC-SA 4.0 for personal theme use.
- LLM-chan character concepts are inspired by ZipZipPipe & the open LLM-chan community (CC BY-NC-SA 4.0).
