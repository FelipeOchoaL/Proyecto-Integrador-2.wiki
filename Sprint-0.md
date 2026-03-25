## 1. Problem Description

In design and engineering projects, one of the main risks in product development is investing time and resources in ideas or solutions that are already protected by patents. Currently, patent search and retrieval are carried out mostly manually, relying on keywords and technical classifications, which can be slow and incomplete. In many cases, this type of search produces results that are too broad, forcing the manual review of an unmanageable volume of patents, even when specific technical characteristics are being sought.

As a response to this need, the development of a web page capable of automating the process of retrieving relevant patents from a textual description, that is, a prompt, of a product or project in the conceptual phase is proposed. This description would allow the early identification of morphological or functional similarities with existing patents.

---

## 2. Roles

| Nombre | Correo | Rol | Foto |
|---|---|---|---|
| Jean Carlo Ardila Acevedo | jardilaa@eafit.edu.co | Frontend Developer | <img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/19e79f2f-85d0-4a63-a887-ee80afc87bfc" /> |
| Felipe Ochoa Lotero | fochoal@eafit.edu.co | Backend Developer | <img width="150" height="150" alt="image" ![WhatsApp Image 2026-03-25 at 12 04 56 PM](https://github.com/user-attachments/assets/6508b695-e553-4aea-90c2-b39c1d977641) />|
| Maria Antonia Muñoz Jimenez | mamunozj@eafit.edu.co | Tester/QA | <img width="150" height="150" src="https://github.com/user-attachments/assets/13eaee32-243e-4f77-a85e-e35e0fd95b0a" />
| Esteban Villa Parra | evillap1@eafit.edu.co | User Experience | <img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/7a380e87-551f-42d4-bba3-bd8b4d2f56b7" />
| Juan Jose Restrepo Hernandez | jjrestreph@eafit.edu.co | Analyst/Scrum master | <img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/4fa922ca-8979-435c-ba9a-deb053f8fb10" />

---

## 3. Target Audience and Context

### 3.1 Target Audience

The system is aimed at designers, engineers, entrepreneurs, companies, and research groups who are developing products or inventions in the conceptual phase and need to evaluate their viability in terms of patentability before moving on to later stages of the design process.

### 3.2 Context of Use

The solution will be used in academic, business, and research environments through a web platform accessible from the user's device. The system will interact with patent databases for information retrieval, allowing users to support their design decisions from the early stages of product development.

---

## 4. User Interaction Process

The user accesses the web platform and is presented with a text input form where they can freely describe their product or invention concept, with no format restrictions. Once the description is submitted, the system processes it using semantic analysis and NLP techniques, and an integrated LLM responds confirming the key concepts it identified and the number of relevant patents found. 
From this point, the interaction becomes iterative: the user can continue refining their search through a conversational interface, asking follow-up questions such as requesting the temporal evolution of patents in that technology, filtering by specific technical characteristics, or requesting patents that include technical diagrams. The LLM responds to each of these requests and updates the results accordingly.

The results are organized across three main sections, accessible from the navigation menu. In the Patents section, the user finds a prioritized list of patents ordered by semantic similarity, where each entry includes the patent number with a link to the official source, the owning company, publication date, a brief description, and key technical points. In the Analysis section, the user can explore the temporal evolution of patents through charts that show publication trends by year, helping identify whether a market is growing or saturating. Finally, in the Images section, the user can browse a gallery of technical diagrams extracted from the retrieved patents, allowing for a visual comparison of existing solutions.
Throughout the entire session, the search context is preserved, allowing the user to iterate and reformulate their description without losing previous results.

---

## 5. Specific Concepts

| Término | Definición |
|---|---|
| **Patent** | A legal document granted by a government authority that protects an invention by giving its owner exclusive rights over its use, production, or commercialization for a limited period of time. In this project, patents are the primary objects of analysis, as the system searches and compares them against user descriptions to detect potential conflicts or similarities in early design stages. |
| **Morphological analysis** | The study of the form and structural characteristics of a product or system. In the context of this project, it is used to identify physical or functional similarities between a new product concept and existing patented inventions, helping detect potential overlaps even when different terminology is used. |
| **Natural Language Processing (NLP)** | A branch of artificial intelligence that combines linguistics and machine learning to enable systems to process, interpret, and generate human language. In this system, NLP is the core technology that allows users to describe their product in plain text and have the system understand its meaning deeply enough to compare it against existing patents. |
| **Clustering** | A machine learning technique used to automatically group elements based on their similarity, without prior labeling. In this system, it is applied to organize retrieved patents into meaningful groups based on their semantic relationships, making it easier for users to identify patterns and overlaps with their product description. |
| **Semantics** | The study of meaning and relationships between concepts or texts. In the context of this system, semantic analysis allows the comparison of a product description with existing patents based on their meaning rather than exact keywords, enabling more accurate and relevant retrieval results. |
| **Patent Number** | The unique identifier assigned to a specific patent document. It refers to one exact patent. Example: `CN109838351B` identifies one specific patent. |
| **Patent Code (Classification Code)** | A code that represents a specific technological feature or technical field, not a single patent. It is used to group patents by technical characteristics. Example: `F03D13/25` |

---

# Determination of Needs

---

## 6. Functional Requirements

| ID | Nombre | Descripción |
|---|---|---|
| RF01 | Product description input | The system must allow the user to enter a free-text description of the product or invention in its conceptual phase, without format restrictions. |
| RF02 | File upload as search context | The system must allow the user to upload one or more files (for example, PDF or TXT) containing information about the product or project, so that the system uses this content as context for the analysis and search of related patents. |
| RF03 | Automatic translation for processing | The system must automatically translate the user's input description into the language required for internal processing and return the results in the user's original language. |
| RF04 | Semantic similarity analysis | The system must analyze the product description to identify functional and morphological similarities with existing patents, even when different terminology is used. |
| RF05 | Retrieval of relevant patents | The system must retrieve a reduced set of relevant patents based on the similarity analysis performed on the input description. |
| RF06 | Semantic clustering of results | The system must automatically group the retrieved patents into clusters according to their semantic similarity. |
| RF07 | Detection of potential competitors | The system must identify potential competitors when the same company or patent holder appears repeatedly within a cluster. |
| RF08 | Initial visualization of results | The system must display the five (5) most relevant results in the initial view without requiring vertical scrolling, including the patent code and a representative image. |
| RF09 | Visual summary per cluster | The system must present a visual summary for each cluster that includes the number of patents, the associated codes, and between one (1) and three (3) representative images, prioritizing technical diagrams when available. |
| RF10 | Progressive exploration of patent information | The system must allow the user to progressively explore patent information from the cluster level down to the individual patent detail, including temporal evolution information when available. |
| RF11 | Links to official sources | The system must display each patent number and provide a direct link to the corresponding official database. |
| RF12 | User registration and authentication | The system must require user registration and authentication to access patent search and visualization functionalities. |
| RF13 | Export of results in PDF | The system must allow the user to export patent codes and summarized cluster information in PDF format. |
| RF14 | Handling of empty results | The system must inform the user when no similar patents are found and request a reformulation of the input description. |
| RF15 | Persistence of search context | The system must preserve the user's search context during the session to allow iterative reformulation of the description. |

---

## 7. Competitor Analysis

### Application 1: [Lens.org](http://lens.org/)

**Provider Company:** Cambia Information (non-profit organization based in Australia)

**Cost:**
- General public access: Free
- Individual commercial use license: ~ $1,000 USD/year
- Enterprise institutional accounts: From $5,000 USD/year

**What it does:**
Lens provides a large patent database with powerful search tools. Users can search by keywords, classifications, and other filters to find patent documents from many countries.

**Differentiating factor:**
Our solution automatically groups and filters results by meaning, making it easier for non-experts to find the most relevant patents quickly. While Lens returns broad lists that require manual review.

---

### Application 2: [IPRally.com](https://www.iprally.com/)

**Provider Company:** IPRally Technologies Oy (technology startup based in Helsinki, Finland)

**Cost:**
- Base plan: ~ €3,000 – €5,000 EUR/year
- Trial period: Free for a limited time
- Enterprise plans: Custom pricing

**What it does:**
IPRally uses advanced graph and technical analysis tools to map deep relationships between patents. It is designed for legal professionals who need detailed technical and legal insights.

**Differentiating factor:**
Our system lets any user describe an idea in simple terms and get relevant results without needing specialized patent or legal knowledge; unlike IPRally, which assumes users already know patent terminology.

---

### Application 3: [PQAI](https://search.projectpq.ai/) (Patent Query AI)

**Provider Company:** Open-source project led by Sam Zellner and open-source community contributors

**Cost:**
- Basic plan: Free (searches limited to 20 results)
- PQAI+ (Plus): $20 USD/month ($240 USD/year)
- Enterprise plan: ~ $700 USD/month (advanced API and private deployment)

**What it does:**
PQAI provides an AI-based patent search from natural language queries, returning a ranked list of matching patents.

**Differentiating factor:**
Our solution not only finds relevant patents but also organizes them into semantic clusters so users can see how patents relate conceptually, which helps interpret results faster than a simple ranked list.

---

## 8. Story Mapping

![Patentes(story mapping) (1)](https://github.com/user-attachments/assets/81624b3d-6634-42a9-8485-85b9eb44d8ef)

---

## 9. Architecture Design

### Scope

Through this solution, it is expected that, by means of the app, users will be able to consult existing patents using scripts in which AI identifies similarities or already created patents related to the solution or product. The MVP would allow users to interact within the application in a fluent way where they can add images and text to find and compare this patents. Transforming a free-text product description into a reduced, semantically relevant, and clustered set of patent codes.

---

### Non-Functional Requirements

| ID | Nombre | Descripción |
|---|---|---|
| NFR 1 | Interoperability | The system must be able to integrate with different external patent databases through standard interfaces. |
| NFR 2 | Secure Access to Patent Data | All communication between the web platform and external patent databases (such as USPTO or EPO) must use secure protocols to ensure data integrity and confidentiality. |
| NFR 3 | Semantic Analysis Performance | The system must process a conceptual product or project description and return a reduced set of semantically relevant patents within an acceptable time, which should not exceed 10 seconds under normal operating conditions. |
| NFR 4 | Result Interpretability | Patent search results must be presented in a structured way and grouped according to their semantic similarity, allowing users to easily identify morphological or functional overlaps with their project. |
| NFR 5 | Academic Reproducibility of the Analysis | The system must allow the same analysis to be repeated under the same conditions (same project description and same patent data sources), producing comparable results to support academic evaluation and validation processes. |

---
![WhatsApp Image 2026-03-04 at 6 53 22 AM](https://github.com/user-attachments/assets/b6bd1dfb-fc1a-4d50-ad63-8add03646aa3)
---

### Component Description

#### 1. Web Client (Frontend)

**Description:** The Web Client is the user-facing component of the system. It provides a graphical interface that allows users to enter a textual description (prompt) of a product or project in its conceptual phase. It also displays the retrieved patents and their clustering results in a structured and visual manner, enabling manual review and exploration.

**Technologies:**
- HTML5
- CSS3
- JavaScript
- React.js or Angular (optional)
- RESTful communication over HTTPS

---

#### 2. Backend API (Application Server)

**Description:** The Backend API acts as the central orchestrator of the system. It receives requests from the Web Client, manages request validation and error handling, and coordinates the interaction between the Patent Retrieval Engine, the AI/NLP Component, and the Clustering Module. This component is responsible for the overall workflow and business logic of the application.

**Technologies:**
- .NET Web API or Node.js or Python (FastAPI or Flask)
- RESTful services
- JSON for data exchange

---

#### 3. Patent Retrieval Engine

**Description:** The Patent Retrieval Engine is responsible for searching and filtering relevant patents from the database based on the processed user prompt. It applies information retrieval techniques, keyword matching, and semantic similarity search to identify potentially related patents.

**Technologies:**
- Python-based retrieval services
- Elasticsearch or similar search engines
- NLP libraries for text processing

---

#### 4. AI / NLP / ML Component

**Description:** This component performs semantic analysis of the user-provided prompt and patent documents. It generates embeddings, extracts relevant features, and computes similarity metrics that enable a deeper understanding of morphological and functional relationships between the input description and existing patents. This component can be implemented as an internal service or integrated through external AI APIs.

**Technologies:**
- External AI APIs (e.g., OpenAI, Google Gemini, Hugging Face)
- Python (PyTorch, TensorFlow, spaCy)
- Natural Language Processing and Machine Learning models

---

#### 5. Clustering and Similarity Module

**Description:** The Clustering and Similarity Module groups the retrieved patents based on their semantic similarity to the user prompt and to each other. Its goal is to reduce the volume of results and organize patents into meaningful clusters, facilitating efficient analysis and decision-making by the user.

**Technologies:**
- Python
- Scikit-learn (K-Means, hierarchical clustering)
- Vector similarity algorithms (cosine similarity, Euclidean distance)

---

#### 6. Patent Database and Search Index

**Description:** This subsystem stores patent documents and their associated metadata, including textual content and indexing information. It supports efficient retrieval through keyword-based search and vector-based similarity queries, enabling scalable and fast access to large patent collections.

**Technologies:**
- Relational databases (PostgreSQL or MySQL) or non relational (MongoDB)
- Search engines (Elasticsearch)

---

### Component Diagram

<img width="2467" height="1628" alt="Diagrama en blanco (4)" src="https://github.com/user-attachments/assets/32b1acb8-36ac-432e-89bb-8928822ca207" />

---

## 10. Interactive Mockup

In this section you can explore the interactive prototype of the software created in Figma.

[Figma Interactive Prototype](https://www.figma.com/design/UJkKDXEXLjERvhifLw10xN/Mockup-1?node-id=0-1&t=Y05x8vZhDFxQnLg1-1)
