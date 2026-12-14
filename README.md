# Gapimiz

A communication and speech app for children and adults with autism and other speech difficulties, made first of all for Uzbekistan and the CIS countries.

*Nutqida qiyinchiligi bor bolalar va kattalar uchun muloqot va oʻyin ilovasi.*

**[Open the app](https://shakhzodmir.github.io/g/)**. It installs on a phone, a computer or an interactive whiteboard, and works offline after the first visit.

<p align="center">
  <img src="docs/screens/home.jpg" width="30%" alt="Home screen with the main sections" />
  <img src="docs/screens/my-day.jpg" width="30%" alt="My day: a visual schedule" />
  <img src="docs/screens/games.jpg" width="30%" alt="Games grouped by skill" />
</p>

## What is inside

- **Talk (AAC):** cards with voice in Uzbek (Latin and Cyrillic) and Russian. A 6 x 6 core board with fixed places, topics, your own voice recordings and photos, a "show" mode, plus a keyboard and a pain scale for adults.
- **My day, timer and stars:** visual supports that make the day predictable.
- **Calm corner and "Break":** the button is always in the same place; breathing is silent by default.
- **My feelings and social stories.**
- **Games and warm-up:** no losing and no timers. The microphone and camera are optional and everything stays on the device.
- **Whiteboard mode:** large and within children's reach, with a panel for the teacher.
- **Adults' area:** progress without grades, a card editor, profiles, settings, a data backup and printable cards.

## Principles

Calm by default: nothing flashes or makes an unexpected sound. There are no ratings and no day streaks, and mistakes are never punished. Data is stored only on the device.

## Built with

Vite, React 19, TypeScript, PWA (Workbox), Dexie and Motion.

```bash
npm install
npm run dev          # http://localhost:5173
npm run typecheck && npm test
npm run build        # dist/
npx playwright test  # end-to-end tests (run npm run build first)
```

More in `docs/` (mostly in Russian): the product specification and plan in `docs/superpowers/`, the research report in `docs/research/research-report.md`, the list a native speaker and a speech therapist should check before a pilot in `docs/content-review-v0.1.md`, and `scripts/README.md` on how to regenerate the voice clips and symbols.

## Licences

Symbols: Microsoft Fluent Emoji (MIT). Voice: clips made with Microsoft Azure Neural TTS (a synthetic voice that can be replaced by a recorded speaker before a pilot). Fonts Nunito and Onest: SIL OFL 1.1. Details are in the "About" section of the app.

Gapimiz is not a medical device and does not replace sessions with a specialist.
