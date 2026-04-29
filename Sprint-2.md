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


<p>¿Quieres ajustar algo o seguimos con otra parte de la documentación?</p></body></html>


