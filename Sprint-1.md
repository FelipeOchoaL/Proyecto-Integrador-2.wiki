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
# Software Quality

## Naming Standards

The project adopts clear and consistent naming standards in order to improve **code readability, maintainability, and scalability**.  
Widely recognized conventions from the developer community are used for each technology implemented in the system.

The backend follows **Python (PEP 8)** conventions and **FastAPI** best practices, while the frontend follows the recommended conventions for **TypeScript**.

---

# 1. Backend

The backend of the project is developed using **Python with FastAPI**.  
For this reason, the standards defined in **PEP 8** are applied together with development conventions commonly used in **FastAPI REST API projects**.

## 1.1 Python Conventions (PEP 8)

The **PEP 8** guide defines the official style conventions for the Python language.  
These conventions aim to improve code readability and facilitate collaboration between developers.

### Main Rules

| Element | Convention | Example |
|--------|--------|--------|
| Variables | snake_case | `user_name` |
| Functions | snake_case | `calculate_total()` |
| Methods | snake_case | `get_user()` |
| Classes | PascalCase | `UserService` |
| Constants | UPPER_CASE | `MAX_BUFFER` |
| Modules | snake_case or lowercase | `database.py` |

### Additional Conventions

- **Internal** attributes or methods use a single underscore `_`.
- To avoid name collisions, a **double underscore `__`** can be used.
- Modules should have **short and descriptive names**.

---

## 1.2 FastAPI Conventions

FastAPI follows Python conventions and adds best practices for developing **modern REST APIs**.

### Main Rules

| Element | Convention | Example |
|--------|--------|--------|
| Files | snake_case | `users_router.py` |
| Directories | snake_case | `services/`, `schemas/` |
| Variables | snake_case | `user_id` |
| Functions | snake_case | `get_user()` |
| Classes (Pydantic) | PascalCase | `UserCreate`, `ItemResponse` |
| Endpoints | plural nouns | `/api/v1/users/` |
| Parameters | snake_case | `item_id` |

### Use of Asynchronous Functions

Endpoints are implemented using **asynchronous functions** to improve system performance.

```python
@router.get("/users/{user_id}")
async def get_user(user_id: int):
    return await service.get_user(user_id)
```

### Environment Variables

System configuration variables are defined using **SCREAMING_SNAKE_CASE**.

Examples:

```
DATABASE_URL
SECRET_KEY
API_VERSION
```

---

# 2. Frontend

The frontend of the project uses **TypeScript**, which has naming conventions widely adopted by the JavaScript community and recommended in official documentation.

These conventions help keep the code **consistent, strongly typed, and easy to understand**.

## 2.1 TypeScript Conventions

### Main Rules

| Element | Convention | Example |
|----------|-----------|---------|
| Variables | camelCase | `userName` |
| Functions | camelCase | `getUserData()` |
| Methods | camelCase | `fetchUsers()` |
| Classes | PascalCase | `UserService` |
| Interfaces | PascalCase | `User` |
| Types | PascalCase | `UserResponse` |
| Enums | PascalCase | `UserRole` |
| Constants | UPPER_CASE | `MAX_RETRIES` |
| Files | camelCase | `userService.ts` |

### Additional Conventions

Interfaces **do not use the prefix `I`**.

Correct:

```typescript
interface User {
  id: number
  name: string
}
```

Incorrect:

```typescript
interface IUser {
  id: number
}
```

Boolean variables should use **semantic prefixes**.

Examples:

```
isValid
hasPermission
shouldUpdate
```

Generics use the letter `T` or descriptive names.

Examples:

```
TValue
TResponse
```

---

## References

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
