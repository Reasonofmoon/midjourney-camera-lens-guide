<a id="readme-top"></a>

<div align="center">

# 생성의 시선 × 카메라·렌즈 프롬프트 가이드

**샷 사이즈, 앵글, 초점거리, 조리개, 조명, 필름, 광학 효과, 구도까지 150여 개 카메라 어휘를 한국어·영어로 정리하고 「생성의 시선」 만화 원고 프롬프트와 연결한 가이드입니다. 프롬프트 생성기와 컷 플래너를 포함하며, Midjourney V8.2 기준입니다.**

[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-brightgreen)](https://devlog.moonlang.com/midjourney-camera-lens-guide/)
![Midjourney](https://img.shields.io/badge/Midjourney-V8.2-black)
![Static](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-blue)

[English](./README.md) · **한국어**

[가이드 열기](https://devlog.moonlang.com/midjourney-camera-lens-guide/)

</div>

---

## 📚 목차

| # | 주제 | # | 주제 |
|---|---|---|---|
| 01 | 카메라를 고르는 원칙 | 09 | 광학 효과 |
| 02 | 「생성의 시선」의 아홉 가지 시점 → 카메라 어휘 | 10 | 구도와 미장센 |
| 03 | 샷 사이즈 | 11 | 프롬프트 구조와 예시 |
| 04 | 앵글과 높이 | 12 | 미드저니 파라미터 (V8.2 · 2026-10 기준) |
| 05 | 렌즈와 초점거리 | 13 | 프롬프트 생성기 v2 · 컷 플래너 · 원서 삽화 모드 |
| 06 | 조리개 · 셔터 · 카메라 움직임 | 14 | 팁과 피할 것 |
| 07 | 조명 | 15 | 갱신 노트 · 출처 |
| 08 | 카메라 · 필름 · 프로세스 | | |

## 🛠️ 프롬프트 생성기

13장에서 입력 칸을 채우면 미드저니 프롬프트가 만들어집니다.

- **내용:** 피사체, 장면, 스타일, 프리셋
- **카메라:** 샷, 앵글, 렌즈, 조리개, 셔터, 조명, 카메라 기종, 필름, 구도, 효과
- **파라미터:** `--ar`, `--s`, `--c`, `--exp`, `--sref`, `--no`, `--raw`, `--hd`, `--niji`

## 🚀 로컬 실행

```bash
git clone https://github.com/Reasonofmoon/midjourney-camera-lens-guide.git
cd midjourney-camera-lens-guide
python -m http.server 8080   # → http://localhost:8080
```

`index.html`을 바로 열어도 됩니다. 빌드 단계가 없고, 가이드 전체가 `index.html`, `script.js`, `styles.css` 세 파일입니다.

<div align="center">

<a href="#readme-top">⬆ 맨 위로</a>

</div>
