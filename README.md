# Assistant documentaire RAG : maintenance industrielle et prévention des risques

Mini-projet RAG du module *Prompt Engineering & Agentic IA* (5ème année Génie Informatique DS, AU 2026/2027, Dr Ing Rihab Laajili).

Application de question-réponse en Python fondée sur le **Retrieval-Augmented Generation** : elle répond uniquement à partir d'un corpus de documents de l'INRS, cite ses sources (fichier et page) et refuse de répondre quand le corpus ne contient pas l'information.

**Auteur :** Ahmed Boudriga (monôme), classe 5 DS 2.

## Corpus

| Document | Format | Pages | Source |
|---|---|---|---|
| `TI-ED-4337.pdf` (TutoPrév' Accueil, Maintenance industrielle) | PDF | 24 | https://www.inrs.fr/dam/inrs/CataloguePapier/ED/TI-ED-4337.pdf |
| `ed123.pdf` (fiche pratique de sécurité ED 123) | PDF | 5 | https://www.inrs.fr/dam/inrs/CataloguePapier/ED/TI-ED-123.pdf |
| `ed129.pdf` (fiche pratique de sécurité ED 129, étapes d'une intervention de maintenance) | PDF | 5 | https://www.inrs.fr/dam/inrs/CataloguePapier/ED/TI-ED-129.pdf |

Les PDF sont fournis dans le dossier `data/`. Sur 34 pages, **28 sont utilisées** : la couverture, trois planches illustrées et deux formulaires vierges de `TI-ED-4337.pdf` sont exclus (pas de texte exploitable, pas d'OCR).

## Structure du dépôt

```
rag-MiniProjet/
├── data/                  # corpus (3 PDF INRS)
├── src/
│   ├── loader.py          # chargement, parsing, prétraitement
│   ├── chunking.py        # découpage en chunks + métadonnées
│   ├── indexing.py        # embeddings + indexation Chroma
│   ├── retrieval.py       # recherche Top-k
│   └── generation.py      # prompt + génération avec le LLM
├── tests/
│   ├── run_tests.py       # tests T1 à T5 (écrit tests_resultats.md)
│   └── captures.py        # sorties intermédiaires de chaque étape
├── app.py                 # interface Streamlit
├── tests_resultats.md     # résultats des tests T1 à T5
├── requirements.txt
└── README.md
```

## Pipeline RAG et traçabilité

| Étape | Fichier | Fonction |
|---|---|---|
| 1. Loading | `src/loader.py` | `load_documents` |
| 2. Parsing & Preprocessing | `src/loader.py` | `clean_text`, `_repeated_lines` |
| 3. Chunking & Metadata | `src/chunking.py` | `build_chunks` |
| 4. Embeddings | `src/indexing.py` | `embed_texts`, `get_embedding_model` |
| 5. Indexing & Storage | `src/indexing.py` | `build_index`, `get_collection` |
| 6. Retrieval | `src/retrieval.py` | `retrieve` |
| 7. Context Augmentation | `src/generation.py` | `build_prompt` |
| 8. Answer Generation | `src/generation.py` | `generate`, `_call_llm`, `_cited_indexes` |
| Interface | `app.py` | Streamlit |

## Choix techniques

| Composant | Choix |
|---|---|
| Parsing | PyMuPDF |
| Prétraitement | recollage des mots coupés, suppression des en-têtes répétés, des pointillés et gabarits de formulaires, exclusion des pages de moins de 100 caractères |
| Chunking | LangChain `RecursiveCharacterTextSplitter`, page par page : 800 caractères, chevauchement de 120 (**146 chunks**) |
| Métadonnées | `id` (`source_pN_cK`), `source`, `page` |
| Embeddings | Sentence Transformers `paraphrase-multilingual-MiniLM-L12-v2` (vecteurs de dimension 384) |
| Vector store | ChromaDB persistant (index HNSW, similarité cosinus), **146 vecteurs** |
| Retrieval | recherche sémantique, Top-k = 5 |
| LLM | Ollama en local, `gemma3:4b`, via une API compatible OpenAI |
| Interface | Streamlit |

## Installation

```bash
git clone https://github.com/AhmedBoudriga/rag-MiniProjet.git
cd rag-MiniProjet
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Au premier lancement, le modèle d'embedding est téléchargé (environ 470 Mo) et l'index vectoriel est construit automatiquement dans `chroma_db/`.

## Configuration du LLM

Le LLM est appelé via une API compatible OpenAI, configurée par **variables d'environnement** (aucune clé n'est stockée dans le code).

Option recommandée : Ollama en local, sans clé ni quota.

```bash
ollama pull gemma3:4b          # puis laisser le serveur Ollama actif (ollama serve si besoin)
export LLM_BASE_URL="http://localhost:11434/v1"
export LLM_API_KEY="ollama"
export LLM_MODEL="gemma3:4b"
```

Tout autre fournisseur compatible OpenAI (Gemini, OpenRouter, Mistral, Groq...) fonctionne en changeant ces trois variables. Les variables doivent être définies dans chaque nouveau terminal.

## Lancement

```bash
streamlit run app.py                                                      # interface web (http://localhost:8501)
python3 src/generation.py "Quels sont les cinq niveaux de maintenance ?"  # ligne de commande
python3 src/indexing.py                                                   # reconstruire l'index
python3 tests/run_tests.py                                                # tests T1 à T5
python3 tests/captures.py 1                                               # sorties intermédiaires (sections 1 à 6)
```

## Fonctionnalités

- Saisie d'une question, affichage de la réponse avec ses sources (fichier et page).
- **Mode diagnostic** : affichage des chunks récupérés, avec leurs scores, pour chaque question.
- Réglage du Top-k (1 à 10) dans la barre latérale.
- Historique des échanges conservé pendant la session.
- Temps de réponse affiché pour chaque question.

## Gestion des questions hors corpus

Deux garde-fous :

1. **Seuil de similarité (0,35)** : si aucun chunk ne l'atteint, l'application refuse sans appeler le LLM (ex. « Quelle est la capitale de l'Australie ? », meilleur score 0,145).
2. **Consigne du prompt** : le LLM doit répondre exactement « Je ne peux pas répondre : les documents du corpus ne contiennent pas d'information suffisante sur cette question. » quand les extraits ne suffisent pas.

Dans les deux cas, aucune source n'est affichée.

## Résultats des tests

| Test | Question | Retrieval pertinent ? | Sources correctes ? |
|---|---|---|---|
| T1 (explicite) | Quels sont les cinq niveaux de maintenance ? | Oui | Oui |
| T2 (explicite) | Quels sont les trois grands types de maintenance ? | Oui | Oui |
| T3 (multi-passages) | Mesures de prévention contre les chutes de hauteur et de plain-pied | Oui | Oui |
| T4 (reformulation) | Remettre une machine en marche après une réparation en sécurité | Non | Non |
| T5 (absente) | Prix d'un robot de maintenance prédictive | Sans objet | Aucune source inventée |

Les réponses complètes et les chunks récupérés sont dans `tests_resultats.md`.

## Limites et pistes d'amélioration

- Le retrieval est **purement sémantique** et sensible au vocabulaire : sur T4, le passage utile (`ed129.pdf` p.2) n'arrive qu'au 10ᵉ rang. Une recherche hybride (BM25 + embeddings) suivie d'un reranking améliorerait ce cas.
- Un LLM local de petite taille répond en 25 à 40 s sur CPU et cite parfois imparfaitement ses sources.
- Le corpus est petit (28 pages utilisées) : les questions hors du périmètre de la maintenance industrielle sont refusées.

## Sources et licence des documents

Documents publics de l'INRS (Institut national de recherche et de sécurité), utilisés à des fins pédagogiques. Les liens d'origine sont indiqués dans le tableau du corpus.