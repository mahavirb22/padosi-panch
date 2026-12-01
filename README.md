# Padosi Panch

**Neighbour fights, settled in 5 minutes.**

An AI Panch that listens to both sides by voice, cross-questions them, checks the housing society's own bylaws, and delivers a clause-cited verdict with a compromise both neighbours can sign.

> Built for **Build with Gemini: Pune Metro Edition** | Theme: **Civic and community tools**

| | |
|---|---|
| Live app (Google Cloud Run) | _Coming in Stage 2_ |
| Video demo | _Coming in Stage 2_ |
| Status | Stage 1: idea and architecture. Build in progress |

---

## The problem

Disputes over parking, noise, leaks and maintenance dues are part of everyday life in apartment societies. Formal mediation is slow or costly, so small disagreements turn into long feuds. There is no neutral, instant, rule-based first step that residents can use in their own language.

## The idea

*Padosi* means neighbour and *panch* means the panchayat, echoing "Panch mein Parmeshwar". Two neighbours face an AI Panch:

1. **Open a case.** Upload the society's bylaws PDF, choose a language, name both parties and the dispute type.
2. **The sitting.** Each side speaks by voice in Hindi, Marathi or English. The Panch interrupts, asks pointed questions and reacts to photo evidence (a leak, a parked vehicle, a noise log).
3. **The verdict.** The Panch reads out a ruling that cites real bylaw clauses, with each party's valid and weak points and a face-saving compromise.
4. **The settlement.** Both parties sign on screen and export a one-page settlement PDF.

> Padosi Panch is a **mediation aid, not legal advice**. It produces a voluntary compromise and does not replace a court, registrar or committee.

## How Gemini is used

| Capability | Use in Padosi Panch |
|---|---|
| Gemini Live API (native audio) | Interruptible, multi-turn voice sitting with a Panch persona |
| Long context | Full bylaws inside the Panch's prompt and the verdict step |
| Reasoning | A separate call weighs both sides against the clauses and proposes a compromise |
| Vision | Evidence photos become structured notes the Panch can refer to |
| Structured output | Bylaws index, verdict and settlement are schema-bound JSON |

### Grounding and the citation check

The bylaws are converted once into a clause-indexed JSON (clause ID, heading, text). Every clause in a verdict must match an entry in that index. The server **rejects any cited clause ID or quoted text that does not exist** in the uploaded bylaws, so verdicts are verifiable and not hardcoded.

```json
{
  "issue": "Parking slot encroachment",
  "findings": [
    {"party": "A", "valid_points": [], "weak_points": []},
    {"party": "B", "valid_points": [], "weak_points": []}
  ],
  "clauses_cited": [{"id": "7.3", "quote": "..."}],
  "ruling": "...",
  "compromise": {"terms": [], "review_after_days": 30},
  "panch_remark": "one light line",
  "disclaimer": "Mediation aid, not legal advice"
}
```

## Architecture

```
Browser (mobile-first web app)
  mic -> 16 kHz PCM | playback <- 24 kHz PCM | push-to-talk per party
  bylaws upload | evidence photos | verdict view | signature
        |  WebSocket (audio)            |  HTTPS (REST)
        v                               v
Cloud Run service (Python, FastAPI)
  /ws/sitting     proxy to Gemini Live (persona + bylaws in prompt)
  /api/bylaws     PDF -> clause index
  /api/evidence   photo -> structured notes
  /api/verdict    transcript + clauses -> verdict JSON
  /api/settlement verdict -> PDF
  citation validator
        |                  |                      |
        v                  v                      v
  Gemini Live API     Gemini API            Firestore + Cloud Storage
```

**Speaker handling:** each party has a push-to-talk button, and a short text tag such as `Speaker: Neighbour A (complainant)` is sent whenever the speaker changes. This avoids relying on voice separation from a single microphone.

## Tech stack

- **Frontend:** mobile-first web app, AudioWorklet for audio capture and playback
- **Backend:** Python, FastAPI, `google-genai` SDK
- **AI:** Gemini Live API (native audio), Gemini API for long context, vision and structured output
- **Data:** Firestore, Cloud Storage
- **Deploy:** Google Cloud Run (single service)
- **PDF export:** ReportLab or WeasyPrint

## Planned repository structure

```
padosi-panch/
  backend/
    main.py            # FastAPI app, routes, WebSocket proxy
    live_session.py    # Gemini Live session and persona prompt
    bylaws.py          # PDF -> clause index
    verdict.py         # verdict call and citation validator
    settlement.py      # settlement PDF
  frontend/            # web app and audio worklet
  samples/             # sample bylaws and sample dispute
  Dockerfile
  requirements.txt
  README.md
```

_This structure will be finalised with the code in Stage 2._

## Configuration (planned)

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Gemini API key (store in Secret Manager on Cloud Run, never commit it) |
| `GEMINI_LIVE_MODEL` | Current Gemini Live native-audio model name |
| `GEMINI_TEXT_MODEL` | Model for bylaws indexing, vision and verdict |
| `GCP_PROJECT` | Google Cloud project for Firestore and Cloud Storage |

## Run locally and deploy (planned)

Commands will be confirmed once the code is in place.

```bash
# local
pip install -r requirements.txt
uvicorn backend.main:app --reload

# deploy to Cloud Run (WebSockets need a long timeout and session affinity)
gcloud run deploy padosi-panch --source . --region asia-south1 \
  --allow-unauthenticated --timeout 3600 --session-affinity
```

## Privacy and safety

- Stores **transcripts only**, not raw audio.
- Demo cases use fictional parties and fictional bylaws.
- Every verdict shows a "mediation aid, not legal advice" disclaimer, and settlements are voluntary.
- The Panch is an original persona and does not imitate any real person or show.

## Roadmap

- [ ] Live voice sitting with the Panch persona
- [ ] Bylaws indexing and citation validator
- [ ] Verdict generation and settlement PDF
- [ ] Evidence photo reading
- [ ] Cloud Run deployment and public URL
- [ ] Pilot with a real housing society using consented cases
- [ ] More languages and a committee dashboard

## Team

Mahavir, Vishwakarma Institute of Technology (VIT), Pune

## License

MIT. Add a `LICENSE` file to the repository.
