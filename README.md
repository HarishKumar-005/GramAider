# GramAider — Offline Multilingual Field Tutor + P2P Knowledge Mesh

**One-line problem statement:**  
Frontline workers and learners in India often lack reliable internet access, preventing timely access to accurate, local-language guidance when it matters most.

**Tagline:** AI that works where the internet doesn’t.

---

## Project summary
GramAider is an offline-first, multilingual field tutor for frontline workers (ASHA, agri extension, teachers). It provides fast local Q&A from curated knowledge packs and securely shares those packs with nearby devices via peer-to-peer sync — all without requiring continuous internet.

This repo contains the hackathon-ready MVP: Android app + optional PWA pairing demo + sample knowledge packs.

---

## Key features (MVP)
- Offline Q&A using local, curated knowledge packs (Hindi-first)
- P2P Knowledge Pack sync (Wi-Fi Direct / Nearby / Bluetooth)
- Pack management: import / export / index / version metadata
- Browser pairing via QR (teacher/browser → device) to receive packs
- Minimal, mobile-first UI designed for low-literacy users
- Privacy-first: local-only processing by default; encrypted transfers; pack signing

---

## Tech stack (MVP)
- Mobile: Android (Kotlin), SQLite (Room)
- P2P / Discovery: Android Nearby API / Wi-Fi Direct / Bluetooth (fallbacks)
- ML (offline): TensorFlow Lite for intent classification / retrieval
- ASR/TTS: Android speech-to-text & TTS (or Whisper tiny as laptop fallback)
- Web: React PWA (pairing UI + admin pack uploader)
- Optional Node helper: small Node.js process for demo pairing (only if needed)
- Build & CI: Gradle (Android), npm (PWA), GitHub Actions (optional)

---

## Repo structure (suggested)
