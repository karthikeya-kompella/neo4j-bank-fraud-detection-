# Neo4j Bank Fraud Detection

A graph-based fraud detector that models customers, accounts, shared
identifiers and money transfers in **Neo4j**, finds **fraud rings, circular
money flows and mule accounts** with Cypher, combines them into an explainable
risk score, and serves everything through a **FastAPI** backend with an
interactive network view.

---

## Why a Graph?

Fraud is relational. One account receiving many small payments looks normal on
its own; the same account receiving from ten strangers and forwarding the money
within hours does not. Customers who look unrelated may share a phone number or
device. These patterns are paths and clusters, which a graph database queries
directly — a relational database would need many self-joins.

## Graph Model

```
(:Customer)-[:OWNS]->(:Account)-[:TRANSFERRED {amount, ts}]->(:Account)
(:Customer)-[:USES]->(:Device)
(:Customer)-[:HAS_PHONE]->(:Phone)
(:Customer)-[:HAS_ADDRESS]->(:Address)
```

Uniqueness constraints on every node id and an index on `TRANSFERRED.ts` keep
loading idempotent and time filters fast.

## Detection Patterns

| Pattern | How it works |
|---|---|
| **Fraud rings** | Customers sharing a device, phone or address are linked; a **disjoint-set (union-find)** merges direct and indirect links into rings. Identifiers shared by more than `max_share` customers (e.g. public Wi-Fi) are ignored. Each ring reports its shared identifiers and money moved inside it. |
| **Circular transfers** | Cypher finds cycles `A → B → … → A` of length 3–5 where every transfer is above a minimum amount, transfers happen in time order, and the whole loop completes within a time window — classic layering / round-tripping. |
| **Mule accounts** | Accounts that receive from many distinct senders in a short window and forward most of the money (`out ≥ out_ratio × in`). |
| **Risk score (0–100)** | Combines the three signals per customer: ring membership (+25, more for larger rings), an account in a cycle (+35), a mule account (+30) — with a human-readable reason for every point. |

## API

| Endpoint | Returns |
|---|---|
| `GET /` | Interactive network visualiser (vis-network) |
| `GET /health` | Health check |
| `GET /stats` | Node and relationship counts |
| `GET /rings?min_size=3&max_share=12` | Fraud rings |
| `GET /cycles?min_amount=5000&window_hours=72&limit=200` | Circular transfers |
| `GET /mules?min_senders=10&window_hours=72&out_ratio=0.7` | Mule accounts |
| `GET /risk?top=50` | Highest-risk customers with reasons |
| `GET /graph?customers=…&accounts=…` | Subgraph for visualisation |

Interactive docs: http://127.0.0.1:8000/docs

## Synthetic Data and Evaluation

`scripts/generate_data.py` creates a realistic banking graph and **plants**
known fraud, saving the answers to `data/ground_truth.json`:

| | Count |
|---|---:|
| Customers | 2,000 |
| Accounts | 2,497 |
| Identifiers (devices, phones, addresses) | 6,006 |
| Transfers | 8,093 |
| Planted fraud rings | 6 |
| Planted cycles | 12 |
| Planted mule accounts | 3 |

`scripts/evaluate.py` compares what the detectors find with the planted fraud
and prints precision, recall and F1 for each pattern.

## Tech Stack

| | |
|---|---|
| Graph database | Neo4j 5 (Community), Cypher |
| Backend | Python, FastAPI, Uvicorn, Neo4j Python driver |
| Algorithms | Union-find for ring grouping; variable-length path matching for cycles |
| Frontend | Single HTML page with vis-network |
| Infrastructure | Docker Compose |

## Getting Started

Requires Python 3.10+ and Docker.

```bash
git clone https://github.com/karthikeya-kompella/neo4j-bank-fraud-detection-.git
cd neo4j-bank-fraud-detection-

docker compose up -d                 # Neo4j at http://localhost:7474
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                 # matches the docker-compose credentials

python -m scripts.generate_data      # synthetic data + ground truth
python -m scripts.load_graph         # load into Neo4j
python -m scripts.evaluate           # precision / recall / F1 per pattern
uvicorn app.main:app --reload        # API + visualiser at http://127.0.0.1:8000
```

## Project Structure

```
├── app/
│   ├── main.py          FastAPI routes
│   ├── detection.py     ring grouping (union-find), cycles, mules, risk scoring
│   ├── queries.py       all Cypher in one place
│   ├── db.py            Neo4j driver helpers
│   └── static/index.html  network visualiser
├── scripts/
│   ├── generate_data.py synthetic data with planted fraud
│   ├── load_graph.py    constraints, indexes and batched loading
│   └── evaluate.py      detection vs ground truth
├── docker-compose.yml   Neo4j 5
└── requirements.txt
```

## Notes

- Detections are **investigation signals**, not proof of fraud; real use would
  need validation, tuning and human review.
- The Docker credentials are for local development only — change them before
  exposing Neo4j anywhere.

## Author

**Karthikeya Kompella** — [GitHub](https://github.com/karthikeya-kompella) ·
[LinkedIn](https://www.linkedin.com/in/karthikeyakompella/)
