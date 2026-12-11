# LimbFit AI

**From two smartphone photos to a 3D-printable transradial prosthetic socket draft, with a cited clinical checklist.**

LimbFit AI is an open tool for rural rehabilitation technicians. It turns a phone camera, a printed ArUco marker and an entry-level 3D printer into a parametric socket design workflow. No CAD experience is required.

- **Live application:** [limbfit.vercel.app](https://limbfit.vercel.app)
- **Demo video:** [youtube.com/watch?v=GlgCu_GVyWQ](https://www.youtube.com/watch?v=GlgCu_GVyWQ)
- **Product requirements:** [docs/PRD.md](docs/PRD.md)
- **Model card:** [docs/MODEL_CARD.md](docs/MODEL_CARD.md)

> **Safety notice:** LimbFit AI produces a preliminary design draft only. It is not a certified medical device. A certified prosthetist must review every socket and checklist before any fitting.

---

## Contents

1. [The problem](#the-problem)
2. [How it works](#how-it-works)
3. [Features](#features)
4. [Architecture](#architecture)
5. [Tech stack](#tech-stack)
6. [Results](#results)
7. [Getting started](#getting-started)
8. [API reference](#api-reference)
9. [Project structure](#project-structure)
10. [Evaluation](#evaluation)
11. [Limitations](#limitations)
12. [Safety and ethics](#safety-and-ethics)
13. [Licenses](#licenses)

---

## The problem

In rural Punjab, agricultural machinery such as fodder cutters (*toka*) and threshers is a common cause of upper-limb injury, mostly among young workers. Imported prostheses are too expensive for most families.

3D printing has made the material cheap. The bottleneck is **design expertise**. A custom socket must fit the residual limb closely, and that normally requires trained CAD skills that local clinics do not have.

LimbFit AI targets this gap. A technician with a smartphone and a printer can produce a first draft, then send it to a prosthetist for review.

## How it works

1. **Capture.** The technician photographs the residual limb from the front and the side. A printed 50 mm ArUco marker in the frame gives the scale.
2. **Measure.** Computer vision detects the marker, segments the limb and extracts width and depth profiles along the limb axis.
3. **Design.** A parametric geometry engine lofts the cross-sections into an elliptical limb model, then builds a hollow socket with a wall, trim line, distal mount plate and bolt hole.
4. **Review.** The socket opens in a live 3D studio. The technician adjusts wall thickness, relief and trim height. Printability checks update with each change.
5. **Document.** A retrieval-augmented generation (RAG) pipeline retrieves guideline text from a local corpus and returns a cited rationale, a prosthetist checklist and a print guide in English and Urdu.

If photos are not possible, a manual mode accepts circumferences and limb length.

## Features

| Area | Capability |
|---|---|
| Capture | ArUco marker calibration (50 mm default, printable A4 PDF from the app) |
| Capture | Manual circumference and length input as a fallback |
| Vision | Background removal with `rembg`, largest-component cleanup, PCA alignment |
| Vision | Front and side profiles merged into elliptical cross-sections |
| Geometry | Parametric loft, adjustable relief, wall thickness and trim height |
| Geometry | Watertight STL and GLB export |
| Checks | Watertightness, volume, PETG weight, material cost in PKR, maximum overhang |
| RAG | ChromaDB retrieval over a 15-document corpus with source citations |
| RAG | LLM rationale through OpenRouter, with a deterministic fallback when no key is set |
| UI | Bilingual interface (English / Urdu) with RTL support |
| UI | Interactive Three.js socket viewer and live parameter controls |

## Architecture

```mermaid
flowchart LR
    A[Front and side photos] --> B[FastAPI vision pipeline]
    M[ArUco marker] --> B
    B --> C[Cross-sections]
    N[Manual measurements] --> C
    C --> D[Parametric geometry engine]
    D --> E[STL and GLB files]
    D --> F[Printability checks]
    C --> G[RAG retriever]
    H[Guideline corpus] --> G
    G --> I[Rationale, checklist, print guide]
    E --> J[Next.js studio]
    F --> J
    I --> J
```

The frontend is a Next.js single-page studio. The backend is a FastAPI service. The two communicate over HTTP. Generated files are served from the backend `static/outputs` directory.

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | Next.js 14, React 18, TypeScript, Tailwind CSS, Three.js, React Three Fiber |
| Backend | FastAPI, Uvicorn, Pydantic |
| Vision | OpenCV (ArUco), `rembg`, NumPy, SciPy, scikit-image |
| Geometry | trimesh, manifold3d |
| Retrieval | ChromaDB, `all-MiniLM-L6-v2` embeddings |
| Generation | OpenRouter API with a free Mistral model, optional |
| Evaluation | pytest, CSV result files |

## Results

### Geometry reconstruction

Each case rebuilds a socket from known cross-sections and compares the result with the target geometry. All cases pass the 5-second generation target.

| Case | Sections | Mean circumference error (mm) | Generation time (ms) |
|---|---|---|---|
| Short limb, 80 mm, uniform taper | 5 | 0.0 | 107.6 |
| Medium limb, 130 mm, irregular taper | 6 | 0.0 | 28.9 |
| Long limb, 180 mm, near-cylindrical | 6 | 0.0 | 27.9 |
| Manual input path | 4 | 0.0 | 27.6 |

Source: [`results/reconstruction_accuracy.csv`](results/reconstruction_accuracy.csv)

### Retrieval

Baseline retrieval uses ChromaDB with the default embedding function over the project corpus.

| Model | Recall@1 | Recall@3 | Recall@5 | MRR |
|---|---|---|---|---|
| Chroma default | 0.3333 | 0.5000 | 1.0000 | 0.5167 |

Source: [`eval/results/retrieval_baseline.csv`](eval/results/retrieval_baseline.csv)

## Getting started

### Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer
- A C++ build environment is not needed for the default setup; `manifold3d` ships binary wheels.

### Backend

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS or Linux
source .venv/bin/activate

pip install -r requirements.txt

# Build the local retrieval index (first run downloads the embedding model)
python -m app.rag.ingest

uvicorn app.main:app --reload --port 8000
```

The API is then available at `http://localhost:8000`. Interactive documentation is at `http://localhost:8000/docs`.

The first image request downloads the `rembg` segmentation model. Allow time for this download.

### Frontend

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

Open `http://localhost:3000`.

### Environment variables

| Variable | Where | Required | Purpose |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | `frontend/.env.local` | Yes | Backend base URL |
| `OPENROUTER_API_KEY` | Backend environment | No | Enables LLM-generated rationale. Without it, the backend uses a deterministic response built from retrieved context |

Do not commit `.env` or `.env.local` files. They are excluded by `.gitignore`.

## API reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Service status |
| `GET` | `/api/marker?size_mm=50` | Printable A4 PDF with an ArUco marker |
| `POST` | `/api/analyze` | Upload front and side images; returns sections, STL and GLB URLs, checks and timings |
| `POST` | `/api/analyze_manual` | Build a socket from circumferences and limb length |
| `POST` | `/api/regenerate` | Rebuild a socket from edited sections and parameters |
| `POST` | `/api/explain` | Return cited rationale, checklist and print guide |

Example request:

```bash
curl -X POST http://localhost:8000/api/analyze \
  -F "front_image=@front.jpg" \
  -F "side_image=@side.jpg" \
  -F "marker_mm=50"
```

## Project structure

```
limbfit-main/
├── backend/
│   ├── app/
│   │   ├── main.py            FastAPI routes
│   │   ├── checks.py          Printability and cost checks
│   │   ├── marker_pdf.py      ArUco marker PDF generator
│   │   ├── geometry/          Parametric limb and socket builder
│   │   ├── rag/               Ingest, retrieve and explain
│   │   └── vision/            Calibration, segmentation and profile extraction
│   ├── tests/                 Backend tests
│   └── requirements.txt
├── data/corpus/               Guideline documents used by the RAG pipeline
├── docs/                      PRD and model card
├── eval/                      Retrieval and vision evaluation scripts
├── frontend/                  Next.js studio
├── models/                    Adapter and predictor weights
├── results/                   Reconstruction accuracy results
└── scripts/                   Utility scripts
```

## Evaluation

Run the backend tests:

```bash
cd backend
pytest
```

Rebuild the retrieval baseline:

```bash
cd eval/retrieval
python baseline.py
```

Rebuild the reconstruction table:

```bash
cd eval
python reconstruction_accuracy.py
```

Each script writes its output to a CSV file so the reported numbers can be checked.

## Limitations

- **No clinical validation.** The pipeline has not been tested on patients. Geometry is checked against synthetic cases only.
- **Estimation model.** Cross-sections are treated as ellipses. The manual path assumes a fixed depth-to-width ratio of 0.85. Real limbs are not perfect ellipses.
- **Photo conditions matter.** Calibration and segmentation need good light, a plain background, and a flat marker beside the limb.
- **Retrieval corpus.** The corpus is small and partly synthetic. Retrieval quality on real clinical questions is not yet measured.
- **Adapter weights.** The retrieval adapter and vision predictor weights in `models/` come from experimental training scripts. They are not wired into the production path.
- **Single material estimate.** Cost uses one local PETG price and one density value. Treat the figure as an estimate.
- **No authentication.** The API is open. Do not deploy it with patient images on a public network without adding access control.

## Safety and ethics

- Every screen frames the output as a draft for prosthetist review.
- The system never claims clinical approval or guaranteed fit.
- Photos are processed for a single request and are not stored in a database.
- The design parameters are starting points for a trained reviewer, not final clinical decisions.

## Licenses

The guideline corpus is open access and redistributable. Per-document sources and licenses are listed in [`data/corpus/LICENSES.md`](data/corpus/LICENSES.md).
