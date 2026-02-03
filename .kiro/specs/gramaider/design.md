# design.md
Project: GramAider — Offline Multilingual Field Tutor + P2P Knowledge Mesh

## System architecture (textual components)
1. **Client App (Android / PWA)**  
   - UI: Chat screen, Pack Manager, Pairing screen.  
   - Local Data Store: SQLite for packs + metadata.  
   - AI Engine: Retrieval + intent classifier (TFLite).  
   - P2P Module: Wi-Fi Direct / Nearby API / BLE for discovery + encrypted pack exchange.  
   - Bridge Agent: WebSocket server on device for browser pairing (exposed only locally after QR pairing).

2. **Browser PWA (Teacher / Admin)**  
   - UI: Pack creation UI + pairing via QR.  
   - Pairing flow: Display QR that encodes device ID + ephemeral token.

3. **Optional Laptop Agent (for hackathon)**  
   - Small Node.js process to facilitate pairing if browser cannot reach mobile directly.

## Data model: Knowledge Pack (JSON schema)
```json
{
  "pack_id": "uuid-v4",
  "version": "1.0",
  "language": "hi-IN",
  "source": "gov-xyz",
  "created_by": "org-name",
  "signature": "hex-hmac-sha256",
  "cards": [
    {
      "card_id": "uuid",
      "question": "What to do for high fever in children?",
      "answer_text": "Give paracetamol 15mg/kg and seek a health center if fever > 48 hours.",
      "answer_audio": "base64-or-url",
      "icons": ["fever.png"],
      "tags": ["health","urgent"]
    }
  ]
}
