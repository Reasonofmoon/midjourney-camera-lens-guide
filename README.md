<a id="readme-top"></a>

<div align="center">

# Camera & Lens Prompt Guide for Midjourney

**About 150 camera terms (shot size, angle, focal length, aperture, lighting, film, optical effects, composition) in Korean and English, linked to the "Gaze of Creation" (생성의 시선) comic prompts, with a built-in prompt generator and cut planner. Based on Midjourney V8.2.**

[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-brightgreen)](https://devlog.moonlang.com/midjourney-camera-lens-guide/)
![Midjourney](https://img.shields.io/badge/Midjourney-V8.2-black)
![Static](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-blue)

**English** · [한국어](./README.ko.md)

[Open the guide](https://devlog.moonlang.com/midjourney-camera-lens-guide/)

</div>

---

## 📚 Chapters

| # | Topic | # | Topic |
|---|---|---|---|
| 01 | Principles for choosing a camera | 09 | Optical effects |
| 02 | Nine viewpoints of "Gaze of Creation" → camera terms | 10 | Composition & mise-en-scène |
| 03 | Shot sizes | 11 | Prompt structure & examples |
| 04 | Angle & height | 12 | Midjourney parameters (V8.2, 2026-10) |
| 05 | Lenses & focal length | 13 | Prompt generator v2 · cut planner · book-illustration mode |
| 06 | Aperture · shutter · camera movement | 14 | Tips & things to avoid |
| 07 | Lighting | 15 | Update notes & sources |
| 08 | Cameras · film · process | | |

> [!NOTE]
> The guide text is in Korean. Camera terms are given in both Korean and English, so the English terms can be pasted straight into prompts.

## 🛠️ Prompt generator

Chapter 13 builds a Midjourney prompt from form fields:

- **Content:** subject, scene, style, presets
- **Camera:** shot, angle, lens, aperture, shutter, light, camera body, film, composition, effects
- **Parameters:** `--ar`, `--s`, `--c`, `--exp`, `--sref`, `--no`, `--raw`, `--hd`, `--niji`

## 🚀 Run locally

```bash
git clone https://github.com/Reasonofmoon/midjourney-camera-lens-guide.git
cd midjourney-camera-lens-guide
python -m http.server 8080   # → http://localhost:8080
```

Or open `index.html` directly. There is no build step: the whole guide is `index.html`, `script.js` and `styles.css`.

<div align="center">

<a href="#readme-top">⬆ Back to top</a>

</div>
