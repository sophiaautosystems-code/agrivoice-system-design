# AgriVoice — Voice-Based Agricultural Information System for Guyanese Farmers

**Status:** Concept and Design — presented as academic project
**Type:** Systems design / ICT for development
**Context:** Developed as part of IT studies at the University of Guyana

---

## The Problem

Small-scale farmers in Guyana — particularly in rural and hinterland communities — face a persistent information gap. Agricultural guidance, weather advisories, pest alerts, and market prices exist, but they are typically distributed through text-based channels that assume literacy, consistent internet access, and a device capable of handling web content.

Many farmers have mobile phones. Far fewer have reliable data connections or the digital literacy to navigate web-based resources. The information that could help them doesn't reach them in a form they can use.

---

## What Was Designed

AgriVoice is a voice-based agricultural information system designed for Guyanese farmers. It delivers agricultural guidance — crop management, weather alerts, pest control, market pricing — through voice interaction accessible via basic mobile phone, requiring no smartphone, no data connection, and no reading.

The system is designed around how farmers in rural Guyana actually communicate, not around the technology available in urban centres.

---

## Core Design Principles

Voice-first, not text-converted-to-voice. The system is designed from the ground up for spoken interaction — not a website with a screen reader added on. Responses are conversational, use local terminology, and are structured for listening, not reading.

Works on basic mobile via USSD or IVR. These protocols are available on any mobile network, on any phone, without internet. A farmer dials a number, navigates a spoken menu, and receives the information they need.

Localised to Guyanese agricultural context. Content covers crops grown in Guyana, pests relevant to Guyanese conditions, weather patterns by region, and pricing from local markets.

Low friction for low-trust users. System interactions are designed for users who may be sceptical of new technology. Short sessions, clear prompts, no registration required for basic queries.

---

## System Architecture (Proposed)

Farmer dials AgriVoice number from any mobile phone. IVR/USSD layer handles call routing and menu navigation. Voice query is interpreted via pre-set menu options or voice-to-text. Content engine retrieves relevant agricultural information from: crop guidance database, weather API (Guyana Meteorological Service), market price database (Ministry of Agriculture), and pest and disease alert system. Response is delivered in spoken Guyanese Creole English. Farmer receives actionable guidance without internet or literacy requirement.

---

## Why This Matters in the Guyanese Context

Guyana's agriculture sector employs a significant portion of the rural population, particularly in the hinterland and coastal regions. The digital divide between Georgetown and rural communities is pronounced. ICT-for-development solutions designed for urban assumptions consistently fail to reach the communities that most need them.

AgriVoice is designed with this constraint as the starting point, not an afterthought.

---

## Relevance to ICT4D Principles

This project engages directly with ICT4D framework challenges documented in the literature: the gap between technology availability and technology access, the importance of local language and context, and the risk of designing systems that replicate existing inequalities rather than addressing them.

---

## Author

**Sophia** — IT Student, University of Guyana
