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

# Análisis estático de código

El proyecto utiliza herramientas de análisis estático de código para mejorar la calidad, consistencia y mantenibilidad del software.

Estas herramientas permiten detectar errores tempranamente, asegurar el cumplimiento de estándares de nombramiento y aplicar formateo automático del código.

## Backend

El backend utiliza las siguientes herramientas:

- Ruff
- MyPy

Ruff permite detectar errores de estilo, problemas de código y aplicar corrección automática siguiendo las convenciones de Python definidas en PEP 8.

MyPy se utiliza para realizar verificación estática de tipos en Python.

## Frontend

El frontend utiliza:

- ESLint

ESLint analiza el código TypeScript para detectar errores y aplicar reglas de estilo.

## Beneficios

- Cumplimiento automático de estándares de código
- Detección temprana de errores
- Código más consistente
- Reducción de errores humanos
- Mejora de la mantenibilidad del sistema