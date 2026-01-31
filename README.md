# Bharat Kirana AI

> AI-powered inventory management and demand prediction for India's 12 million kirana stores. Voice & chat support in Hindi and regional languages. Offline-first. Built for Bharat.

---

## 🏪 Overview

**Bharat Kirana AI** helps small kirana store owners:
- **Record sales** via voice ("Chawal 5 kg add karo") or chat
- **Track inventory** and get low-stock alerts
- **Predict demand** with AI-powered reorder suggestions
- **Work offline** – syncs when internet is available
- **Use regional languages** – Hindi, English, Hinglish

---

## 📁 Repository Structure

```
├── requirements.md    # Requirements specification (EARS notation)
├── design.md         # Technical architecture & design
├── README.md         # This file
├── PRESENTATION_CONTENT.md  # Slide content for hackathon deck
└── populate_presentation.py # Script to populate PPT template
```

---

## 📋 Hackathon Submission

**Track:** AI for Retail, Commerce & Market Intelligence (Professional)

**Mandatory Deliverables:**
1. ✅ **requirements.md** – User stories & acceptance criteria (EARS notation)
2. ✅ **design.md** – Technical architecture, sequence diagrams, implementation plan
3. 📄 **Presentation (PDF)** – Use `PRESENTATION_CONTENT.md` or run `populate_presentation.py` with the hackathon PPT template, then export to PDF

---

## 🛠 Tech Stack (Proposed)

| Layer | Technology |
|-------|------------|
| Frontend | React + PWA |
| Backend | Node.js / Python (FastAPI) |
| Database | PostgreSQL |
| AI/NLP | Whisper (voice), Custom intent model |
| ML | Prophet / time-series for demand forecasting |
| Cloud | AWS (Lambda, RDS, S3) |

---

## 📖 Documentation

- **[requirements.md](./requirements.md)** – Full requirements in EARS notation
- **[design.md](./design.md)** – System architecture, components, data flow, deployment

---

## 🚀 Getting Started

*Implementation in progress. See `design.md` for phased implementation plan.*

---

## 📄 License

MIT (or as per hackathon guidelines)

---

**AI for Bharat Hackathon** | [Hack2skill Vision](https://vision.hack2skill.com/event/ai-for-bharat)
