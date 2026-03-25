## 1. Business Description (Grid EAFIT)

### 1.1 About Grid EAFIT

Grid EAFIT is a research group focused on generating applied knowledge through research for product development, using scientific and engineering expertise while considering market conditions, industry needs, and the macroeconomic and legal context.

### 1.2 Mission and Vision

**Mission:** We are a community of applied knowledge and skills dedicated to solving problems in connection with organizations, generating value and sustainable development.

**Vision:** To be a reference in innovation, leadership, and global action for the sustainability of the planet and the cultivation of humanity.

PatentScope is fully coherent with what Grid EAFIT represents as a research group. Grid's core purpose is to generate applied knowledge that solves real problems for organizations, and PatentScope addresses exactly that: a concrete pain point faced by engineers, designers, and researchers who risk investing time and resources in ideas that are already patented. The platform does not just produce academic output — it delivers a functional tool that connects scientific and engineering knowledge with the practical needs of industries and innovators, which is at the heart of what Grid does.

PatentScope's value proposition is straightforward and well aligned with the kind of impact Grid EAFIT pursues. Unlike existing tools that assume users already have patent or legal expertise, PatentScope allows anyone to describe their idea in plain language and get semantically organized, prioritized results through a conversational interface. This makes innovation more accessible, reduces duplicated efforts, and supports better early-stage decision making — all of which contribute to the sustainable development and global innovation leadership that Grid EAFIT aims to represent.

---

## 2. Market Analysis

### 2.1 Market Research

The patent search and management market has seen significant growth in recent years, driven by the increasing need for innovation protection in academic, business, and research environments. Currently, the main tools available — such as Lens.org, IPRally, and PQAI — offer keyword-based or graph-based search solutions, but none of them combine semantic analysis, LLM-based interaction, and automatic clustering in a single accessible platform. This represents a clear opportunity for a solution like PatentScope, which simplifies the process for users without specialized legal or patent knowledge.

### 2.2 Market Segmentation

The market can be segmented into three main groups based on their context and level of technical expertise:

- **Academic sector:** Universities and research groups that need to validate the novelty of their projects before publication or commercialization.
- **Business sector:** Companies and startups in the conceptual phase of product development that need to assess patentability risks before investing further resources.
- **Independent sector:** Entrepreneurs and independent inventors who lack access to expensive patent search tools or specialized legal advice.

### 2.3 Target Customers

The primary target user is a designer, engineer, entrepreneur, or researcher who is developing a product or invention in its conceptual phase and needs to quickly evaluate whether similar patents already exist. This user values simplicity and speed over technical depth, does not necessarily have patent or legal expertise, and needs results that are easy to interpret without having to manually review hundreds of documents. They expect a conversational, intuitive experience that guides them through the search process and presents results in a visually organized and actionable way.

---
# Calidad del software

## Estándares de Nombramiento

El proyecto adopta estándares de nombramiento claros y consistentes con el objetivo de mejorar la **legibilidad, mantenibilidad y escalabilidad del código**.  
Se utilizan convenciones ampliamente reconocidas por la comunidad para cada tecnología empleada en el sistema.

El backend sigue las convenciones de **Python (PEP 8)** y las buenas prácticas de **FastAPI**, mientras que el frontend sigue las convenciones recomendadas para **TypeScript**.

---

# 1. Backend

El backend del proyecto está desarrollado en **Python utilizando FastAPI**.  
Por esta razón, se aplican los estándares definidos en **PEP 8** junto con las convenciones de desarrollo utilizadas en proyectos de **APIs REST con FastAPI**.

## 1.1 Convenciones de Python (PEP 8)

La guía **PEP 8** define las convenciones oficiales de estilo para el lenguaje Python.  
Estas convenciones buscan mejorar la legibilidad del código y facilitar la colaboración entre desarrolladores.

### Reglas principales

| Elemento | Convención | Ejemplo |
|--------|--------|--------|
| Variables | snake_case | `user_name` |
| Funciones | snake_case | `calculate_total()` |
| Métodos | snake_case | `get_user()` |
| Clases | PascalCase | `UserService` |
| Constantes | UPPER_CASE | `MAX_BUFFER` |
| Módulos | snake_case o minúsculas | `database.py` |

### Convenciones adicionales

- Los atributos o métodos **internos** utilizan un guion bajo `_`.
- Para evitar colisiones de nombres se puede usar **doble guion bajo `__`**.
- Los módulos deben tener **nombres cortos y descriptivos**.

---

## 1.2 Convenciones en FastAPI

FastAPI adopta las convenciones de Python y añade buenas prácticas específicas para el desarrollo de **APIs REST modernas**.

### Reglas principales

| Elemento | Convención | Ejemplo |
|--------|--------|--------|
| Archivos | snake_case | `users_router.py` |
| Directorios | snake_case | `services/`, `schemas/` |
| Variables | snake_case | `user_id` |
| Funciones | snake_case | `get_user()` |
| Clases (Pydantic) | PascalCase | `UserCreate`, `ItemResponse` |
| Endpoints | sustantivos en plural | `/api/v1/users/` |
| Parámetros | snake_case | `item_id` |

### Uso de funciones asíncronas

Los endpoints se implementan utilizando **funciones asíncronas** para mejorar el rendimiento del sistema.

```python
@router.get("/users/{user_id}")
async def get_user(user_id: int):
    return await service.get_user(user_id)
```

**Las variables de entorno**
Las variables de configuración del sistema se definen utilizando SCREAMING_SNAKE_CASE.
DATABASE_URL
SECRET_KEY
API_VERSION

# 2. Frontend

El frontend del proyecto utiliza TypeScript, el cual posee convenciones de nombramiento ampliamente adoptadas por la comunidad JavaScript y recomendadas por documentación oficial.

Estas convenciones buscan mantener el código consistente, tipado y fácil de comprender.

## 2.1 Convenciones de TypeScript

### Reglas principales

| Elemento | Convención | Ejemplo |
|----------|-----------|---------|
| Variables | camelCase | `userName` |
| Funciones | camelCase | `getUserData()` |
| Métodos | camelCase | `fetchUsers()` |
| Clases | PascalCase | `UserService` |
| Interfaces | PascalCase | `User` |
| Types | PascalCase | `UserResponse` |
| Enums | PascalCase | `UserRole` |
| Constantes | UPPER_CASE | `MAX_RETRIES` |
| Archivos | camelCase | `userService.ts` |

Convenciones adicionales

No se utiliza el prefijo I para interfaces.

Correcto:
```TypeScript
interface User {
  id: number
  name: string
}
```
Incorrecto:
```TypeScript
interface IUser {
  id: number
}
```
Los booleanos deben usar prefijos semánticos:

Ejemplos:
isValid
hasPermission
shouldUpdate

Los genéricos utilizan la letra `T` o nombres descriptivos.

Ejemplo:
TValue
TResponse

## Referencias

Python Software Foundation. (2001). PEP 8 – Style Guide for Python Code.
https://peps.python.org/pep-0008/

FastAPI Documentation.
https://fastapi.tiangolo.com/

Amazon Web Services. TypeScript Coding Guidelines.
https://docs.aws.amazon.com/

Total TypeScript. How to name your types.
https://www.totaltypescript.com/tips/how-to-name-your-types

Microsoft. TypeScript Handbook.
https://www.typescriptlang.org/docs/

---

# Static Code Analysis Tools

## Frontend: ESLint

**Frontend technology:** Next.js (React) with TypeScript

### Why ESLint?

- It is the **de facto standard** for static analysis in the JavaScript/TypeScript ecosystem. No alternative matches its level of adoption and maturity.
- Next.js includes **official integration** with ESLint through `eslint-config-next`, which comes preconfigured when creating a project with `create-next-app`.
- The `core-web-vitals` configuration includes rules specific to web performance (accessibility, React best practices, correct hydration, proper usage of `next/image`, `next/link`, etc.).
- The `typescript` configuration adds typing rules that complement the TypeScript compiler.
- It has an extensive plugin ecosystem (React, JSX accessibility, import ordering, etc.).
- The official VSCode/Cursor extension provides real-time feedback within the editor.

### Configuration used

| Preset | Purpose |
|---|---|
| `eslint-config-next/core-web-vitals` | Performance rules and best practices specific to Next.js and React |
| `eslint-config-next/typescript` | Typing rules and TypeScript conventions |

### Usage

```bash
# Detect errors
npx eslint .

# Detect and auto-fix
npx eslint . --fix
```

---

## Backend: Ruff

**Backend technology:** Python 3.12 with FastAPI

### Why Ruff?

- It is an **all-in-one** linter and formatter for Python, written in Rust. It replaces multiple tools that were traditionally used separately: flake8 (linting), isort (import sorting), pycodestyle (PEP 8 style), pyupgrade (syntax modernization), and black (formatting).
- It is **10x to 100x faster** than traditional Python alternatives thanks to its Rust implementation, improving developer experience and reducing CI/CD times.
- It unifies configuration in a single file (`ruff.toml`), simplifying maintenance compared to managing separate files for flake8, isort, black, etc.
- It is **compatible with the rules of the tools it replaces**, making migration from existing configurations straightforward.
- It has an official VSCode/Cursor extension (Ruff by Astral) that provides real-time feedback and format-on-save.
- It is the fastest-growing linter in the Python ecosystem, backed by Astral (the same company behind `uv`).

### Configured rules

| Code | Origin | Purpose |
|---|---|---|
| `E` | pycodestyle (errors) | Style errors according to PEP 8 |
| `W` | pycodestyle (warnings) | Style warnings according to PEP 8 |
| `F` | pyflakes | Logical errors (unused imports, undefined variables, etc.) |
| `I` | isort | Correct import sorting and grouping |
| `N` | pep8-naming | Naming conventions (snake_case for functions, PascalCase for classes, etc.) |
| `UP` | pyupgrade | Syntax modernization for Python 3.12+ (removes obsolete patterns) |

### General parameters

| Parameter | Value | Justification |
|---|---|---|
| `line-length` | 100 | Character limit per line. 100 is a practical balance between readability and modern screen usage |
| `target-version` | `py312` | Allows Ruff to suggest modern syntax available in Python 3.12 |

### Usage

```bash
# Detect errors
`ruff check project/backend/`

# Detect and auto-fix
`ruff check --fix project/backend/`

# Format code 
`ruff format project/backend/`
```

---

## Alternatives considered (Backend)

| Criteria | Ruff (chosen) | Pylint | flake8 + isort + black |
|---|---|---|---|
| Speed | Very fast (Rust) | Slow | Moderate |
| Configuration | Single file | Single file but verbose | Multiple files |
| Coverage | Linting + formatting | Linting only | Requires 3 tools |
| Autofix | Yes | Limited | Partial (black formats, flake8 does not fix) |
| Maintenance | Single dependency | One dependency + plugins | Three+ dependencies |

---

## Editor integration (VSCode / Cursor)

| Tool | Extension | Author |
|---|---|---|
| ESLint | [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) | Microsoft |
| Ruff | [Ruff](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff) | Astral |

Both extensions display errors in real time directly in the editor and support auto-fix on save.

# Result of our code:
- running the Eslint
![WhatsApp Image 2026-03-25 at 1 35 35 PM](https://github.com/user-attachments/assets/b9c3f1ac-62c1-44ac-b469-cc74f9ef5a45)
# ESLint Fix: SearchBar.tsx — setState inside useEffect

## The Error

When running `npx eslint .`, the following error was reported in `SearchBar.tsx` at line 12:

```
error  Calling setState synchronously within an effect can trigger cascading renders
       react-hooks/set-state-in-effect
```

The rule comes from `eslint-config-next` (React Hooks rules).

## Root Cause

The code was using a `useEffect` to synchronize local state with `searchParams`:

```tsx
useEffect(() => {
  setQuery(searchParams.get("q") ?? "");
}, [searchParams]);
```

The pattern was: "whenever `searchParams` changes, sync the `query` state". ESLint flags this as an anti-pattern in React because it causes **cascading renders**:

1. `searchParams` changes → React re-renders the component
2. The `useEffect` fires → calls `setQuery`
3. `setQuery` triggers **another** render (cascading render)

The code was using an effect to derive state from props, which is exactly the case React documents as [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect#adjusting-some-state-when-a-prop-changes).

## Solution

The fix involved two changes:

### 1. Remove the useEffect from SearchBar.tsx

The `useEffect` and the `useEffect` import were removed entirely. The `query` state is now initialized directly from `searchParams`:

```tsx
const initialQuery = searchParams.get("q") ?? "";
const [query, setQuery] = useState(initialQuery);
```

`useState(initialQuery)` already takes the correct value on the first render, so no effect is needed.

### 2. Add a key prop in page.tsx

To ensure the `SearchBar` input resets when the query param changes externally (e.g., when the user navigates with the browser back button), a `key` prop was added in the parent component:

```tsx
<SearchBar key={query ?? ""} />
```

When the `key` changes, React unmounts and remounts the `SearchBar` with the new initial value. This avoids the need for a `useEffect` and eliminates the cascading render entirely.

## Result

After applying the fix, `npx eslint .` reports no errors:

```
✔ All checks passed (0 errors, 0 warnings)
```

![WhatsApp Image 2026-03-25 at 1 35 49 PM](https://github.com/user-attachments/assets/bf0788b3-4b42-426b-a92f-74bbb1cf8bdf)
---
# Runing Ruff
result after errors:
<img width="1053" height="128" alt="image" src="https://github.com/user-attachments/assets/e2542893-50b8-43b0-b4bb-e41ed968b3ae" />



---

## 3. Product or Service

### 3.1 Product/Service description
As mentioned above, unlike conventional search tools, PatentScope does not require users to formulate queries using CPC/IPC codes or specific legal terms: simply describe the idea freely in natural language and the system will identify the key concepts, retrieve relevant patents, and organize the results in a prioritized and visually accessible way.

*Key features:*
- Natural language search: users describe their concept without format restrictions, and the system applies semantic analysis and NLP to interpret their intent and retrieve relevant patents.
- Iterative conversational interface: an integrated LLM confirms the concepts identified, reports the number of patents found, and allows the search to be refined through follow-up questions, for example, filtering by technical characteristics, requesting temporal evolution, or requesting patents with diagrams.
- Patents section: list prioritized by semantic similarity with patent number, owner company, publication date, summary description, and key technical points, each linked to its official source.
- Analysis section: time evolution graphs showing publication trends by year, allowing identification of whether a technology market is growing or saturated.
- Images Section: gallery of technical diagrams extracted from the patents retrieved, facilitating visual comparison of existing solutions.
- Session context persistence: the search history is retained throughout the session, allowing you to iterate and reformulate the description without losing previous results.

*How does it solve the customer's problem?*

The user already has a certain level of technical expertise and, over time, becomes familiar with patent codes and classifications. However, the search process remains slow and scattered: it involves making multiple queries in different databases, manually reviewing dozens of documents, and comparing results without a unified view. PatentScope solves this problem by centralizing and accelerating this workflow. Users describe their idea once and immediately obtain a consolidated and semantically ordered view of what is already patented in their area of development, with integrated temporal and visual analysis tools. This allows them to quickly detect similar patents, identify innovation niches, and make informed decisions before committing resources to more advanced stages of design.

### 3.2 Value proposition
PatentScope offers a faster, more integrated, and semantically rich way to explore existing patents related to your idea, eliminating technical, legal, and time barriers and the friction of the search process that limit the user, without replacing their technical criteria.

*Key benefits for the customer:*
- Speed in initial exploration: what previously required multiple queries in different databases and manual review is condensed into a single interaction, significantly reducing search time.
- Guided search without sacrificing technical control: users can describe their idea in natural language for a broad initial search and then refine the results with specific technical criteria (design features, date ranges, diagram types) through the conversational interface.
- Integrated view of patent status: the combination of a prioritized list, time evolution graphs, and a gallery of technical diagrams on a single platform allows users to better understand the patent landscape without changing tools.
- More informed decisions in the early stages: by identifying similar patents in the conceptual phase, the team can pivot, differentiate their solution, or reinforce the novelty of the design before investing in development.
- Continuous iteration without loss of context: the session retains the search history, making it easy to explore variants of the same idea in a fluid and comparative way.

*Advantage over existing tools:* 

We offer an intuitive and visual experience. Unlike Lens.org, IPRally, or PQAI, which offer keyword search, graphs, or semantic analysis in isolation, PatentScope integrates semantic analysis, clustering, conversation, and visualization into a single, coherent, and user-friendly experience. In addition, PatentScope allows this evaluation to be performed without requiring prior legal or specialized technical knowledge.
