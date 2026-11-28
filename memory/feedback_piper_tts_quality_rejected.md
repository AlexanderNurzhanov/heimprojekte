---
name: feedback_piper_tts_quality_rejected
description: "User lehnt Piper-TTS-Stimme (de_DE-kerstin-low) als Sprachausgabe klar ab, mehrfach wiederholt - nicht mehr als Standardempfehlung vorschlagen"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3bf0e720-cd01-4644-904d-95ecb5633f57
  modified: 2026-09-12T16:33:40.679Z
---

User hat mehrfach (ueber mehrere Sessions hinweg, zuletzt explizit am 12.09.2026 mit deutlichen Worten - "hoert sich kacke an, ein 3-jaehriges Kind spricht natuerlicher") klargestellt: die lokale Piper-TTS-Stimme (`de_DE-kerstin-low`, Teil des Sprachassistenten-Backends, siehe [[project_magicmirror_vaha_overview]]) ist fuer ihn qualitativ inakzeptabel.

**Why:** Reine Geschmacks-/Qualitaetsfrage, User hoert das als unangenehm/roboterhaft. Ist trotz mehrfacher Erwaehnung offenbar noch nicht in fruehere Empfehlungen eingeflossen - wichtig das jetzt konsequent zu beruecksichtigen.

**How to apply:** Bei jeder zukuenftigen Sprachausgabe-Empfehlung (Sprachassistent/Jarvis-Projekt, TTS allgemein) NICHT Piper als Standard vorschlagen, auch wenn es "kostenlos und schon fertig" waere - stattdessen ElevenLabs oder eine vergleichbar hochwertige (auch kostenpflichtige) Stimme von vornherein einplanen. Latenz-/Kosten-Tradeoffs trotzdem transparent nennen, aber Piper nicht mehr als "einfach mal ausprobieren"-Empfehlung ins Spiel bringen.
