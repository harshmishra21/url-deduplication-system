# 🔗 URL Deduplication System

A complete Python-based system that detects and removes duplicate URLs from a dataset using **URL normalization**, **SHA-256 hashing**, **Bloom filters**, and **SQLite storage**.

> **Subject:** System Design  
> **Topic:** URL Deduplication System  
> **Language:** Python 3.10+

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [System Design Architecture](#-system-design-architecture)
  - [High-Level Architecture](#high-level-architecture)
  - [Component Diagram](#component-diagram)
  - [Data Flow Pipeline](#data-flow-pipeline)
  - [Database Schema](#database-schema)
  - [Module Breakdown](#module-breakdown)
  - [How the Bloom Filter Works](#how-the-bloom-filter-works)
  - [Time & Space Complexity](#time--space-complexity)
- [Dependencies](#-dependencies)
- [Setup Instructions](#-setup-instructions)
- [Execution Steps](#-execution-steps)
- [Sample Output](#-sample-output)
- [Additional Project Details](#-additional-project-details)

---

## 📖 Project Overview

When collecting URLs from the web (crawlers, data pipelines, link managers), the **same page often appears in many different forms**:

```
https://Google.COM/               ← same as https://google.com
https://example.com?b=2&a=1       ← same as https://example.com?a=1&b=2
https://github.com/topics#readme  ← same as https://github.com/topics
https://stackoverflow.com:443/q   ← same as https://stackoverflow.com/q
```

This system **detects all such duplicates and keeps only one unique copy** per logical URL. It does this through a multi-stage pipeline:

1. **Normalize** the raw URL into a canonical form
2. **Hash** the normalized URL using SHA-256
3. **Check** the hash against a Bloom filter (fast, in-memory)
4. **Confirm** against SQLite (accurate, persistent)
5. **Store** or **Discard** based on the result

### Why This Matters

| Problem | Impact |
|---|---|
| Web crawlers revisiting the same pages | Wastes bandwidth, time, and compute |
| Duplicate entries in databases | Inflates storage, corrupts analytics |
| Search engines indexing duplicates | Degrades result quality |
| Data pipelines with redundant records | Slows downstream processing |

---

## 🏗 System Design Architecture

### High-Level Architecture

The system follows a **layered pipeline architecture** with five cooperating modules. Each module has a single responsibility and communicates through well-defined interfaces.

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                              │
│     (CLI Demo  /  Python API  /  File Input)                     │
└────────────────────────┬─────────────────────────────────────────┘
                         │  raw URLs (list[str])
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│                   ORCHESTRATION LAYER                             │
│                  DeduplicationEngine                              │
│   ┌──────────┐  ┌──────────┐  ┌───────────┐  ┌──────────────┐   │
│   │Normalizer│→ │  Hasher  │→ │Bloom Filter│→ │ DB Manager   │   │
│   └──────────┘  └──────────┘  └───────────┘  └──────────────┘   │
│                                                                   │
│   Stats Tracker  •  Batch Processor  •  Report Generator          │
└────────────────────────┬─────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────────┐
│                     STORAGE LAYER                                 │
│                  SQLite Database                                  │
│         ┌──────────────┐  ┌───────────────┐                      │
│         │  url_hashes  │  │ url_metadata  │                      │
│         │  (hash index)│  │ (full records)│                      │
│         └──────────────┘  └───────────────┘                      │
└──────────────────────────────────────────────────────────────────┘
```

### Component Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        A["CLI Demo<br/>(main block)"]
        B["Python API<br/>(import & use)"]
        C["File Input<br/>(load_urls_from_file)"]
    end

    subgraph "Orchestration Layer"
        D["DeduplicationEngine"]
    end

    subgraph "Processing Modules"
        E["URLNormalizer<br/>── normalize()"]
        F["HashGenerator<br/>── generate()"]
        G["BloomFilter<br/>── add() / __contains__()"]
    end

    subgraph "Storage Layer"
        H["DatabaseManager<br/>── SQLite"]
        I[("url_hashes<br/>table")]
        J[("url_metadata<br/>table")]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    H --> J
```

### Data Flow Pipeline

This is the **step-by-step journey of a single URL** through the system:

```mermaid
flowchart TD
    START(["Raw URL Input"]) --> N["Step 1: URLNormalizer.normalize()"]

    N -->|"None (invalid)"| INV["❌ Mark INVALID<br/>stats.invalid_urls += 1"]
    N -->|"Normalized string"| H["Step 2: HashGenerator.generate()<br/>SHA-256 → 64-char hex"]

    H --> BF{"Step 3: Bloom Filter<br/>hash in bloom?"}

    BF -->|"NO (definitely new)"| STORE["Step 4a: Store<br/>• DB insert (both tables)<br/>• bloom.add(hash)<br/>• stats.unique_kept += 1"]
    BF -->|"YES (maybe seen)"| DB{"Step 3b: DB Confirm<br/>db.hash_exists()?"}

    DB -->|"YES (confirmed dup)"| DUP["❌ Mark DUPLICATE<br/>stats.duplicates_found += 1<br/>stats.bloom_catches += 1"]
    DB -->|"NO (false positive)"| FP["Step 4b: Store<br/>• DB insert (both tables)<br/>• bloom.add(hash)<br/>• stats.unique_kept += 1<br/>• stats.db_catches += 1"]

    STORE --> RESULT(["Return result dict"])
    DUP --> RESULT
    FP --> RESULT
    INV --> RESULT

    style START fill:#4CAF50,color:#fff
    style RESULT fill:#2196F3,color:#fff
    style INV fill:#f44336,color:#fff
    style DUP fill:#ff9800,color:#fff
    style STORE fill:#4CAF50,color:#fff
    style FP fill:#4CAF50,color:#fff
```

### Database Schema

The system uses **SQLite** with two tables connected by the `hash` field:

```mermaid
erDiagram
    url_hashes {
        TEXT hash PK "SHA-256 hex digest"
        TEXT normalized_url "Canonical URL form"
        REAL first_seen "Unix timestamp"
    }

    url_metadata {
        INTEGER id PK "Auto-increment"
        TEXT original_url "Raw URL as received"
        TEXT normalized_url "Canonical URL form"
        TEXT hash FK "References url_hashes.hash"
        REAL timestamp "Unix timestamp"
    }

    url_hashes ||--o{ url_metadata : "hash"
```

**Why two tables?**

| Table | Purpose | Access Pattern |
|---|---|---|
| `url_hashes` | Fast O(1) duplicate lookup via indexed `hash` column | Read-heavy (checked on every URL) |
| `url_metadata` | Full audit trail with original + normalized URLs | Write-heavy (one insert per unique URL) |

### Module Breakdown

#### Module 1 — `URLNormalizer`

**Purpose:** Convert any URL into its canonical (standard) form so that visually different but logically identical URLs produce the same output.

**Normalization Steps:**

```
Input:  "HTTPS://Example.COM:443/path/?b=2&a=1#section"

Step 1: Lowercase scheme & host     →  "https://example.com:443/path/?b=2&a=1#section"
Step 2: Remove default port (:443)  →  "https://example.com/path/?b=2&a=1#section"
Step 3: Remove trailing slash       →  "https://example.com/path?b=2&a=1#section"
Step 4: Sort query params           →  "https://example.com/path?a=1&b=2#section"
Step 5: Remove fragment (#section)  →  "https://example.com/path?a=1&b=2"

Output: "https://example.com/path?a=1&b=2"
```

**Validation:** The normalizer also validates hostnames — checking against IP addresses, localhost, and RFC-compliant domain labels (max 253 chars, no whitespace, valid label format).

---

#### Module 2 — `HashGenerator`

**Purpose:** Convert a normalized URL string into a fixed-length, unique fingerprint.

```
Input:  "https://google.com"
Output: "e8b7be43..." (64-character SHA-256 hex digest)
```

**Why SHA-256?**
- **Deterministic:** Same input → same output, every time
- **Fixed-length:** Always 64 hex chars regardless of URL length
- **Collision-resistant:** Practically impossible for two different URLs to produce the same hash
- **Fast:** Computes in microseconds

---

#### Module 3 — `DatabaseManager`

**Purpose:** Persistent storage and retrieval of unique URLs using SQLite.

**Key Operations:**

| Method | What it does | Time Complexity |
|---|---|---|
| `hash_exists(hash)` | Check if a hash is already stored | O(1) via index |
| `insert_url(...)` | Insert into both tables | O(1) amortized |
| `get_all_unique_urls()` | Retrieve all stored URLs | O(n) |
| `get_stats()` | Count records in both tables | O(1) |

---

#### Module 4 — `DeduplicationEngine`

**Purpose:** The central orchestrator that ties all modules together into a single pipeline.

**Key Design Decision — Two-Level Duplicate Check:**

```
Level 1: Bloom Filter (in-memory, ~O(1), probabilistic)
    ├── "Definitely NOT seen" → Skip DB, store directly ✅
    └── "MAYBE seen" → Go to Level 2

Level 2: SQLite DB (on-disk, O(1) indexed, exact)
    ├── "Confirmed duplicate" → Discard ❌
    └── "False positive" → Store ✅
```

This two-level approach avoids hitting the database for every URL. For large datasets, the Bloom filter catches most duplicates without any disk I/O.

---

#### Module 5 — File Input Handler

**Purpose:** Utility functions to load URLs from text files or Python lists.

- `load_urls_from_file(filepath)` — Reads from `.txt` file (one URL per line, `#` for comments)
- `load_urls_from_list(urls)` — Accepts a Python list directly

---

### How the Bloom Filter Works

A Bloom filter is a **space-efficient probabilistic data structure** that tells you:
- **"Definitely NOT in the set"** — 100% accurate
- **"PROBABLY in the set"** — small chance of being wrong (false positive)

```
┌───────────────────────────────────────────────────┐
│                  Bloom Filter                      │
│  Bit Array:  [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]     │
│                                                    │
│  Adding "https://google.com":                      │
│    hash_1 → index 2                                │
│    hash_2 → index 5                                │
│    hash_3 → index 8                                │
│                                                    │
│  Bit Array:  [0, 0, 1, 0, 0, 1, 0, 0, 1, 0]     │
│                                                    │
│  Checking "https://google.com":                    │
│    index 2 = 1 ✓, index 5 = 1 ✓, index 8 = 1 ✓  │
│    → "PROBABLY in set" ✅                          │
│                                                    │
│  Checking "https://new-url.com":                   │
│    index 1 = 0 ✗                                   │
│    → "DEFINITELY NOT in set" ✅                    │
└───────────────────────────────────────────────────┘
```

**Configuration in this project:**
- **Capacity:** 100,000 URLs
- **Error rate:** 0.1% (1 false positive per 1,000 checks)
- The system includes a **fallback pure-Python Bloom filter** if `pybloom-live` is not installed

---

### Time & Space Complexity

| Operation | Time Complexity | Space Complexity |
|---|---|---|
| URL Normalization | O(L) where L = URL length | O(L) |
| SHA-256 Hashing | O(L) | O(1) — always 64 chars |
| Bloom Filter Lookup | O(k) where k = number of hash functions | O(m) — bit array size |
| Bloom Filter Insert | O(k) | O(1) per insert |
| DB Hash Lookup | O(1) via indexed column | O(n) total storage |
| DB Insert | O(1) amortized | O(n) total storage |
| **Full Pipeline (per URL)** | **O(L + k)** ≈ **O(L)** | — |
| **Batch Processing (N URLs)** | **O(N × L)** | **O(N) for DB + O(m) for Bloom** |

---

## 📦 Dependencies

| Package | Version | Type | Purpose |
|---|---|---|---|
| **Python** | 3.10+ | Runtime | Core language (uses `str \| None` union syntax) |
| **hashlib** | built-in | Standard Library | SHA-256 hash generation |
| **sqlite3** | built-in | Standard Library | Persistent URL storage |
| **urllib.parse** | built-in | Standard Library | URL parsing & reconstruction |
| **ipaddress** | built-in | Standard Library | IP address validation |
| **re** | built-in | Standard Library | Regex for port stripping & host validation |
| **time** | built-in | Standard Library | Timestamps for records |
| **pybloom-live** | latest | External (optional) | Production Bloom filter implementation |

> **Note:** The system runs with **zero external dependencies** thanks to the built-in fallback Bloom filter. Installing `pybloom-live` is recommended for production use but not required.

---

## ⚙️ Setup Instructions

### Prerequisites

- Python 3.10 or higher installed on your system
- `pip` package manager (comes with Python)
- Git (for cloning the repository)

### Step-by-Step Setup

**1. Clone the repository**

```bash
git clone https://github.com/harshmishra21/url-deduplication-system.git
cd url-deduplication-system
```

**2. (Optional) Create a virtual environment**

```bash
python -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate         # Windows
```

**3. Install the optional external dependency**

```bash
pip install pybloom-live
```

> Skip this step if you want to use only the standard library (the built-in fallback Bloom filter will be used automatically).

**4. Verify the installation**

```bash
python -c "import url_deduplication_system; print('Setup successful!')"
```

---

## 🚀 Execution Steps

### Option A — Run the Built-in Demo

```bash
python url_deduplication_system.py
```

This processes **16 sample URLs** (including duplicates, invalid URLs, and unique URLs) and prints a full deduplication report. Uses an **in-memory SQLite database** (`:memory:`) so nothing is written to disk.

---

### Option B — Use as a Python Module

```python
from url_deduplication_system import DeduplicationEngine

# Initialize with a persistent database
engine = DeduplicationEngine(db_path="myurls.db")

urls = [
    "https://google.com",
    "https://GOOGLE.COM/",       # duplicate — will be detected
    "https://wikipedia.org",
]

# Process and print results
results = engine.process_batch(urls, verbose=True)
engine.print_report()

# Retrieve all unique URLs
for entry in engine.get_unique_urls():
    print(entry["normalized_url"])

engine.close()
```

---

### Option C — Load URLs from a Text File

Create a text file (`my_urls.txt`) with one URL per line:

```
# my_urls.txt — lines starting with # are comments
https://google.com
https://GOOGLE.COM/
https://wikipedia.org
https://example.com/search?q=hello&lang=en
https://example.com/search?lang=en&q=hello
```

Then process it:

```python
from url_deduplication_system import DeduplicationEngine, load_urls_from_file

engine = DeduplicationEngine(db_path="output.db")
urls = load_urls_from_file("my_urls.txt")
engine.process_batch(urls)
engine.print_report()
engine.close()
```

---

### Option D — Process a Single URL

```python
from url_deduplication_system import DeduplicationEngine

engine = DeduplicationEngine(db_path=":memory:")

result = engine.process_url("https://Example.COM/path?b=2&a=1#frag")
print(result)
# {'status': 'unique', 'original_url': '...', 'normalized_url': '...', 'hash': '...'}

result = engine.process_url("https://example.com/path?a=1&b=2")
print(result)
# {'status': 'duplicate', ...}

engine.close()
```

---

## 📊 Sample Output

```
=================================================================
  URL DEDUPLICATION SYSTEM — Processing Batch
=================================================================
  [+] UNIQUE      https://google.com
  [=] DUPLICATE   https://GOOGLE.COM/
  [=] DUPLICATE   https://google.com/
  [=] DUPLICATE   HTTP://Google.Com
  [+] UNIQUE      https://example.com/search?q=hello&lang=en
  [=] DUPLICATE   https://example.com/search?lang=en&q=hello
  [+] UNIQUE      https://github.com/topics/python
  [=] DUPLICATE   https://github.com/topics/python#readme
  [+] UNIQUE      https://stackoverflow.com:443/questions
  [=] DUPLICATE   https://stackoverflow.com/questions
  [+] UNIQUE      https://wikipedia.org/wiki/Python
  [+] UNIQUE      https://youtube.com/watch?v=dQw4w9WgXcQ
  [+] UNIQUE      https://openai.com
  [+] UNIQUE      https://anthropic.com
  [!] INVALID
  [!] INVALID     not_a_url

=================================================================
  DEDUPLICATION REPORT
=================================================================
  Total URLs processed     : 16
  Unique URLs kept         : 8
  Duplicates removed       : 6
  Invalid / unparseable    : 2
  Deduplication rate       : 37.5%
-----------------------------------------------------------------
  Bloom filter catches     : 6  (no DB query needed)
  DB confirmation catches  : 0  (Bloom false positives)
  URLs stored in database  : 8
=================================================================
```

---

## 📁 File Structure

```
url-deduplication-system/
├── url_deduplication_system.py   ← Main source code (all 5 modules)
├── README.md                     ← This file
└── URL_Deduplication_Documentation.pdf  ← Detailed documentation
```

---

## 📚 Additional Project Details

### Design Decisions & Trade-offs

| Decision | Rationale | Trade-off |
|---|---|---|
| **SHA-256 for hashing** | Deterministic, fast, collision-resistant | Slightly slower than MD5, but far more secure and reliable |
| **Bloom filter as pre-check** | Avoids expensive DB reads for most checks | Uses extra memory; can have false positives (never false negatives) |
| **SQLite for storage** | Zero-config, ships with Python, ACID compliant | Not suitable for distributed/multi-machine setups |
| **In-memory fallback Bloom** | Runs with zero external dependencies | Less optimized than `pybloom-live` for very large datasets |
| **Two-table schema** | Separates fast lookup (`url_hashes`) from audit trail (`url_metadata`) | Slight data duplication (normalized_url in both tables) |

### Normalization Rules Summary

| Rule | Before | After |
|---|---|---|
| Lowercase scheme & host | `HTTPS://GOOGLE.COM` | `https://google.com` |
| Remove default port | `https://example.com:443` | `https://example.com` |
| Remove trailing slash | `https://example.com/` | `https://example.com` |
| Sort query parameters | `?b=2&a=1` | `?a=1&b=2` |
| Remove fragment | `#section` | *(removed)* |
| Add missing scheme | `google.com` | `https://google.com` |

### Key Metrics Tracked

The system maintains runtime statistics accessible via `engine.stats`:

| Metric | Description |
|---|---|
| `total_seen` | Total number of URLs processed |
| `unique_kept` | URLs stored as unique |
| `duplicates_found` | URLs identified as duplicates |
| `invalid_urls` | URLs that failed validation |
| `bloom_catches` | Duplicates caught by Bloom filter (saved a DB query) |
| `db_catches` | Bloom filter false positives (required DB confirmation) |

### Bloom Filter Configuration

| Parameter | Default Value | Meaning |
|---|---|---|
| `bloom_capacity` | 100,000 | Maximum number of unique URLs expected |
| `bloom_error_rate` | 0.001 (0.1%) | Probability of a false positive |

These are configurable when initializing the engine:

```python
engine = DeduplicationEngine(
    db_path="myurls.db",
    bloom_capacity=1_000_000,    # for 1M URLs
    bloom_error_rate=0.0001      # 0.01% false positive rate
)
```

### Scaling Considerations

| Scale | Recommended Approach |
|---|---|
| < 100K URLs | Current system (SQLite + in-memory Bloom) |
| 100K – 10M URLs | Increase Bloom capacity, use persistent SQLite file |
| 10M+ URLs | Swap SQLite → PostgreSQL, use Redis-backed Bloom filter |
| Distributed (multi-machine) | Kafka for ingestion, Cassandra for storage, distributed Bloom |

### Future Scope

- 🌐 **REST API** wrapper using Flask/FastAPI
- 📄 **CSV/JSON** input file support
- 🔄 **Redis-backed Bloom filter** for multi-machine deployments
- 📡 **Real-time deduplication** via Kafka message queue
- 📊 **Web dashboard** to visualize deduplication statistics
- 🧪 **Unit test suite** with pytest

---

## 🔗 GitHub Repository

**[https://github.com/harshmishra21/url-deduplication-system](https://github.com/harshmishra21/url-deduplication-system)**

```bash
git clone https://github.com/harshmishra21/url-deduplication-system.git
```

---

## 📄 License

This project is created for educational purposes as part of a System Design course.
