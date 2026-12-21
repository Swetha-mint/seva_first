# SIGNALINK — Seva First Innovation Challenge Demo

**Sense. Process. Communicate. Assist.**

SIGNALINK is an early-stage assistive communication prototype exploring how selected hand gestures can be converted into readable text and browser-based speech output for everyday interactions at public-facing service counters.

This repository contains the dedicated demonstration build prepared for the **Seva First Innovation Challenge**.

- **Live demo:** https://swetha-mint.github.io/seva_first/
- **Founder & project lead:** Swetha Senthilkumar
- **Academic context:** First-year B.Tech Semiconductor Engineering, Symbiosis Skills & Professional University (SSPU), Pune

## What this demo currently shows

- Browser-based camera input and real-time hand-landmark tracking.
- A connected hand-skeleton visualisation rather than a displayed camera preview.
- Three selected prototype gestures: **HELLO**, **STOP**, and **YES**.
- Readable on-screen output and browser speech output for recognised gestures.
- A direct web link that can also be opened through an NFC tag configured with the demo URL.

The camera stream is processed in the browser for gesture recognition. This demo is not a complete Indian Sign Language (ISL) translator, and it does not claim to understand the full grammar, movement, or context of sign language. The selected gestures are a limited proof of concept.

## Public repository guide

| Repository | Purpose |
|---|---|
| [seva_first](https://github.com/Swetha-mint/seva_first) | Seva First challenge demonstration and its live project page. |
| [SIGNALINK-MVP-1](https://github.com/Swetha-mint/SIGNALINK-MVP-1) | Public browser MVP showing selected gesture recognition, stabilisation, text/speech output, and documented optional hardware-bridge experiments. |

The main engineering workspace and experimental iterations are maintained separately and are not part of this public showcase.

## Development roadmap

The following are planned development areas, not features claimed as complete in this demo:

- A structured, expert-reviewed ISL vocabulary and phrase database.
- Counter-specific vocabulary for settings such as OPD reception, institutional offices, and public helpdesks.
- Additional language output, including English, Marathi, and Hindi.
- Further offline-capable Progressive Web App (PWA) support.
- Evaluation with Deaf and hard-of-hearing users and qualified ISL practitioners.
- Future dedicated edge-computing hardware.

## Responsible development

SIGNALINK is being developed as an assistive technology project. Gesture coverage, recognition reliability, accessibility, and real-world usefulness require further testing with the communities the project aims to support. The current prototype should not be treated as a replacement for qualified interpreters or as a complete sign-language system.

**Project tagline:** Sense. Process. Communicate. Assist.