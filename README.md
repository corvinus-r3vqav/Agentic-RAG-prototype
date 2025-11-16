# Agentic-RAG-prototype - Rendszerarchitektúra és tervezési jegyzetek

## Bevezetés
Ez a dokumentum tömör technikai áttekintést ad a CPU-alapú, lokálisan futó, retrieval-augmented kérdés-válasz agent architektúrájáról, a tervezési döntésekről, az alkalmazott technológiákról, a rendszer korlátairól és a jövőbeli fejlesztési irányokról.

## Rendszeráttekintés
A megoldás egy RAG (Retrieval-Augmented Generation) és feladatbontó pipeline-t valósít meg az alábbi összetevőkkel:

- **LLM:** HuggingFace *FLAN-T5-Large*
- **Embedding modell:** SentenceTransformers *all-MiniLM-L6-v2*
- **Index:** FAISS *IndexFlatIP*
- **Orchestration:** *LangGraph* több-lépcsős StateGraph

A pipeline lépései:

1. **Döntési réteg** – kell-e dokumentum-retrieval? (node_decide)
2. **Retrieval réteg** – FAISS keresés (node_retrieve)
3. **Feladatbontás** – a kérdés logikai részekre bontása (node_decompose)
4. **Subtask futtatás** – minden részfeladat külön LLM hívás (node_subtasks)
5. **Szintézis** – a teljes válasz összeállítása, forrásmegjelöléssel (node_synthesis)

## Pipeline komponensei és indoklásuk

### 1. Chunkolás és szövegfeldolgozás
A dokumentumok 500 karakteres chunkokra kerülnek felbontásra, 100 karakteres átfedéssel.

**Indoklás:**
- egyszerű megvalósítás  
- kevés CPU terhelés  
- jó szemantikai felbontás   

### 2. Embedding modell választása
**Model:** `sentence-transformers/all-MiniLM-L6-v2` (384 dim)

**Indoklás:**
- gyors CPU-n  
- alacsony memóriaigény  

### 3. Indexelés
**Index:** `FAISS IndexFlatIP`

**Indoklás:**
- gyors inner product alapú keresés    
- determinisztikus eredmény  
- CPU-n stabil és megbízható  
- kis adatbázis esetén jó választás

### 4. LLM kiválasztása
**Model:** `google/flan-t5-large`

**Indoklás:**
- az egyik legnagyobb modell, amely CPU-n is (lassan, de) fut  
- T5 architektúra: magas minőségű instrukciókövetés  
- egyszerű HuggingFace integráció  
- fejlesztési prototípusnak megfelelő lehet

**Hátrányok:**
- elég lassú CPU-n  
- több subtask → több forward pass → növekvő késleltetés  
- korlátozott/gyenge válaszminőség nagy GPU-modellekhez képest  

### 5. Retrieval és feladat feladatbontás logika
Egyszerű, szabály-alapú heurisztikák döntik el, hogy:
- szükséges-e retrieval,
- hogyan bontható a kérdés részfeladatokra.

**Indoklás:**
- determinisztikus  
- GPU nélkül is gyors  
- elkerül extra LLM hívásokat és ezáltal költséget, késleltetést  
- prototípusban ideális megközelítés, de production-ben szofisztikáltabb megközelítés szükséges 

### 6. LangGraph StateGraph
A pipeline minden lépése egy külön node, a teljes adatfolyamot az `AgentState` tartja össze.

**Előnyök:**
- átlátható működés  
- könnyű bővíthetőség  
- egyszerű hibakeresés  
- jó átmenet lehet jövőbeli production workflow-k felé

## Bottleneck-ek

1. **LLM gyenge válaszminősége, ismétlődő válaszok**
    A FLAN-T5-Large nagyon gyenge válaszokat adott, főleg szofisztikáltabb, több lépcsős user-query-kre.

2. **LLM inferencia sebesség**  
   A FLAN-T5-Large CPU-n meglehetősen lassú, minden subtask külön késleltetés.

3. **Tokenizációs overhead**  
   A T5 tokenizer és a pipeline() extra CPU időt igényel.

4. **Embedding számítás**  
   Bár a MiniLM gyors, nagy dokumentumállomány esetén CPU-n nem feltétlenül fog jól skálázódni.

5. **Szekvenciális végrehajtás**  
   Minden lépés egymás után fut, nincs batching, nincs párhuzamosítás.

## Teljesítménymérés és tesztelés

### Az alábbi méréseket érdemes lehet elvégezni:
- LLM futási idő subtask-onként  
- FAISS keresési idő  
- embedding számítás ideje  
- memóriahasználat  
- retrieval pontosság (pl. precision@k)
- legenerált válaszok relevanciája (pl. ROUGE, BLEU, BERTScore)

### Javasolt tesztelési módszerek:
1. Szintetikus benchmark kérdés-válasz halmaz elkészítése (ground truth QA dataset)  
2. Retrieval relevancia manuális ellenőrzése
3. Legenerált válaszok manuális ellenőrzése
4. Feladatbontási logika validálása  
5. Stresszteszt nagy dokumentumállománnyal

## Fejlesztési javaslatok

### 1. Modelloptimalizálás
- Nagyobb teljesítményű LLM kiválasztása (pl. API-n keresztüli eléréssel)
- Szofisztikáltabb embedding model kiválasztása

### 2. Vector store alkalmazása
- Chunk-ok, embedding-ek és metadata közös tárolása egy vector store-ban, amelyett, hogy csak a memóriában kerülnek tárolásra (mint a jelen prototípus esetében)

### 3. Retrieval fejlesztése
- HNSW kipróbálása  
- hibrid keresés (dense + keyword)
- Reranking
- Több metadata tárolás
- Semantic chunking
- Similarity search-ekkel kísérletezés
- User query rephrasing
- HyDE (Hypothetical Document Embeddings)


### 4. Intelligensebb task decomposition
- LLM bevezetése a decomposition lépéshez a szabály-alapú heurisztikák helyett

### 5. Cache-elés
- embedding cache  
- LLM output cache  
- retrieval cache hasonló kérdésekre  

### 6. Párhuzamosítás
- subtask-ok párhuzamos futtatása 

### 7. Skálázás
- Docker konténeresítés  
- API endpoint
- Frontend

