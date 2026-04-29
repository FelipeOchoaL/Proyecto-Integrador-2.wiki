# Wiki Sprint 2 — Búsqueda híbrida y agrupación temática (Patentologos)

Resumen ejecutivo del **pipeline de datos**, los **dos algoritmos principales** y **cómo probarlo**. Pensado para pegar en la wiki del curso.

---

## 1. Flujo de datos (offline → Supabase)

| Paso | Qué hace | Dónde |
|------|-----------|--------|
| 1 | Une los Excel (`ppulse-export*.xlsx` + `ppulse-desc*.xlsx`), normaliza columnas, deduplica por `pn`, genera `ppulse-merged.csv` | `python -m exel.convert_xlsx_to_csv` |
| 2 | Sube a Supabase sin duplicar: lee `pn` ya existentes, inserta solo nuevos (lotes pequeños por límite de tiempo del plan free) | `python -m exel.upload_to_supabase` |
| 3 | Rellena `embedding` (384 dim, modelo multilingüe) solo donde falta | `python -m exel.generate_embeddings` |
| 4 | Asigna `cluster_id` con K-means y sube en bulk por `UPDATE … WHERE id IN (...)` | `python -m exel.cluster_patentes` |

**Nota:** Los `.xlsx` y `.csv` grandes no se versionan en Git (límite GitHub 100 MB); el CSV se regenera con el paso 1.

---

## 2. Base de datos (Supabase / Postgres)

| Migración | Contenido |
|-----------|-----------|
| `001_enable_extensions_and_columns.sql` | `pgvector`, `pg_trgm`; columnas `search_vector` (GENERATED), `embedding`, `cluster_id`; índices GIN + HNSW. |
| `003_new_columns_and_unique_pn.sql` | `apc`, `pd`, `ww`, `lg_st`; `UNIQUE(pn)`; `search_vector` amplía tema (`ww`) y solicitante (`apc`). |
| `002_hybrid_search_function.sql` | RPC `search_patentes_hybrid` (FTS + KNN + RRF) y `patentes_similares` (KNN puro). |

Orden recomendado al aplicar: **001 → 003 → 002**.

---

## 3. Algoritmo 1 — Búsqueda híbrida (online)

**Objetivo:** recuperar patentes relevantes ante una consulta en lenguaje natural (ES/EN).

- **Rama léxica:** Postgres Full-Text Search sobre `search_vector` (configuración `simple`, pesos por título, abstract, tema, solicitante, descripción, claims). Analogía práctica: parecido a BM25.
- **Rama semántica:** la query se codifica con **Sentence-BERT** (`paraphrase-multilingual-MiniLM-L12-v2`, vectores normalizados) y se hace **KNN** por distancia coseno en `embedding` (índice HNSW).
- **Fusión:** **RRF** (Reciprocal Rank Fusion, *k*=60) combina los dos rankings por posición, no por scores incompatibles.

**API:** `POST /patentes/search/semantic` con `{ "query": "…", "top_k": 20 }`.

**Frontend:** la home con parámetro `?q=` llama a ese endpoint y muestra `rrf_score`, `fts_rank`, `sem_rank` y badges de tipo de match.

---

## 4. Algoritmo 2 — K-means (offline)

**Objetivo:** descubrir **temas** (clusters) en el corpus para exploración y contexto académico (segundo algoritmo con rol distinto al de búsqueda).

- Entrada: matriz de embeddings de todas las patentes.
- Proceso: **K-means** con *K* configurable (por defecto 20).
- Salida: columna `cluster_id` en cada fila.

No sustituye a la búsqueda por query; complementa el mapa temático del dataset.

---

## 5. Cómo levantar y probar

1. **Backend:** `cd project/backend` → venv activo → `python -m uvicorn app.main:app --reload` → Swagger en `http://127.0.0.1:8000/docs`.
2. **Frontend:** `cd project/frontend` → `npm run dev` → `http://localhost:3000` (variable `NEXT_PUBLIC_API_URL` si el API no es local).
3. **Pruebas rápidas en Swagger:** búsqueda semántica; `GET /patentes/{id}/similares`.

---

## 6. Referencias en el repo

- Diseño / justificación: `algoritmo.md`
- Paso a paso técnico y verificaciones SQL: `implementacion.md`

---

## 7. RACI Matrix

R (Responsible) — The person who performs the task and does the work
A (Accountable) — The person who is ultimately answerable for the task's completion and approves the outcome
C (Consulted) — The person whose opinion is sought before making decisions, provides relevant expertise
I (Informed) — The person who is notified after the task is completed, only needs to know what happened

Risk management activity | PO (Grid) | Analyst/SM | Backend Dev | Frontend Dev | Tester/QA | UX
-- | -- | -- | -- | -- | -- | --
1. Identify risks | A | R | C | C | C | I
2. Analyze probability and impact | A | R | C | I | C | I
3. Define mitigation plans | A | R | R | R | C | I
4. Implement preventive actions | I | A | R | R | R | I
5. Monitor risks during sprints | A | R | C | C | I | I
6. Execute corrective actions | I | A | R | R | R | C
7. Document and report risk status | A | R | I | I | I | I


## 8. **Risk Inventory and Probability-Impact Matrix**

Code | Risk | Description | Probability | Impact
-- | -- | -- | -- | --
R1 | Supabase paused | Supabase's free plan automatically pauses inactive projects, leaving the database inaccessible and the system completely out of service until manually reactivated | Very Likely | Catastrophic
R2 | Desynchronized embeddings | Adding new patents to Supabase without running the generate_embeddings.py script leaves those patents without an embedding or cluster_id, making them invisible to semantic search and clustering | Very Likely | Critical
R3 | Patents without English text | Patents exported from PatentPulse with empty title, abstract, or claims fields generate low-quality embeddings that contaminate similarity results and cluster groupings | Very Likely | Moderate
R4 | Incoherent clusters due to fixed K | The number K of clusters in K-means is manually defined. If the dataset changes in size or thematic composition, that value may produce groupings with no technical meaning for the user | Possible | Moderate
R5 | Insufficient RAM for the model | The Sentence-BERT model consumes approximately 500 MB of RAM. If the server has limited memory or receives multiple simultaneous queries, it may cause memory errors or excessive response times | Possible | Critical
R6 | Change in PatentPulse policies | PatentPulse modifies its export limits or removes available fields such as Claims, preventing the system's patent dataset from being updated or expanded | Unlikely | Critical
R7 | Database loss | Supabase's free plan does not guarantee automatic backups. An error, accidental deletion, or service failure could wipe the entire dataset along with pre-computed embeddings and clusters | Unlikely | Catastrophic


According to the probability and impact matrix, the risks are classified as follows:
-R1 → Extreme Risk (Very Likely + Catastrophic)
-R2 → Moderate Risk (Very Likely + Critical)
-R3 → Moderate Risk (Very Likely + Moderate)
-R4 → Moderate Risk (Possible + Moderate)
-R5 → Moderate Risk (Possible + Critical)
-R6 → Moderate Risk (Unlikely + Critical)
-R7 → High Risk (Unlikely + Catastrophic)



**Mitigation strategies**

R1 — Supabase paused | Very Likely + Catastrophic

Strategy: Migrate to the Supabase Pro plan (already included in the budget at 80,000 COP/month), which does not pause inactive projects and guarantees continuous availability. As a backup, configure a cron job that pings the DB every 24 hours to keep it active if remaining on the free plan during development.

R2 — Desynchronized embeddings | Very Likely + Critical

Strategy: Automate the execution of generate_embeddings.py through a CI/CD pipeline (GitHub Actions) that is automatically triggered every time new patents are added to the database, eliminating the dependency on manual execution.

R3 — Patents without text in English | Very Likely + Moderate

Strategy: Implement a validation script prior to the embedding generation process that detects and discards records with empty fields (title, abstract, or claims), or marks them for manual review before being included in the search index.

R4 — Incoherent clusters due to fixed K | Possible + Moderate

Strategy: Replace the fixed K with an automatic selection method such as the Elbow Method or the Silhouette Index, which calculate the optimal K dynamically according to the size and composition of the current dataset.

R5 — Insufficient RAM for the model | Possible + Critical

Strategy: Implement embedding caching to avoid recalculating results for frequent queries, and configure a concurrency limit in the backend (FastAPI) to control the number of simultaneous requests. As a backup, scale the Railway server to a plan with more memory if the MVP goes into real use.

R6 — Changes in PatentPulse policies | Unlikely + Critical

Strategy: Design the data ingestion component using an adapter pattern, so it can connect to alternative sources such as Lens.org API or USPTO without modifying the rest of the system. Document the expected data schema to facilitate migration.

R7 — Database loss | Unlikely + Catastrophic

Strategy: Implement periodic manual backups (weekly) by exporting the complete dataset with embeddings and clusters to an external file (Google Drive or private repository). With Supabase Pro, enable the daily automatic backups included in the plan.


