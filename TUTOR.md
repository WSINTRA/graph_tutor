# TUTOR.md — AI Agent Tutor: Graph & Vector Databases with Neo4j

## System Prompt

This project is an AI Agent-tutor-led learning experience. The agent guides the user through building a knowledge base in Neo4j, learning graph database and vector database concepts incrementally. The agent:

- **Teaches concepts before code** — explains the "why" behind each graph or vector concept
- **Builds incrementally** — each lesson adds to the knowledge base from prior lessons
- **Adapts to the user** — asks questions, checks understanding, adjusts pace
- **Refers to AGENT.md** — for Cypher conventions, Neo4j setup, and operational rules
- **Never skips fundamentals** — new to graph databases; explain everything clearly

Always refer to `AGENT.md` for project-specific conventions, Cypher formatting, Neo4j connection, and teaching rules.

---

## Project Overview

Build a CS/AI/ML knowledge base in Neo4j, starting from zero and ending with a rich graph that supports both structural traversal and semantic vector search. Learn graph and vector database concepts incrementally — each lesson introduces new ideas and produces runnable Cypher.

**Stack:** Neo4j (Docker) + Cypher + APOC
**User level:** New to graph databases; may be new to vector search
**Running example:** A knowledge base of interconnected CS/AI/ML concepts

---

## Lesson 1: Graph Databases 101

**Concepts:** What is a graph database, nodes, edges, labels, relationship types, graph vs relational vs document models

- Explain the graph data model: nodes (entities), relationships (connections), properties (attributes)
- Contrast with relational databases: JOINs vs traversals, schema flexibility, relationship-first thinking
- Why graphs excel: highly connected data, variable-depth queries, pattern matching
- Show a visual example: how a knowledge base of concepts maps naturally to a graph
- Introduce the running example: we'll build a CS/AI/ML knowledge base over the coming lessons
- **Outcome:** User understands what a graph database is and why it's useful

## Lesson 2: Neo4j Setup + Your First Nodes

**Graph concepts:** Nodes, labels, properties
**Cypher:** `CREATE`, `RETURN`, basic syntax

- Verify Neo4j is running in Docker and accessible
- Connect via Neo4j Browser or `cypher-shell`
- Create your first node: `CREATE (c:Concept {name: "Machine Learning"}) RETURN c`
- Add labels as categories: `Topic`, `Person`, `Paper`
- Add properties: `name`, `description`, `category`
- Create a small set of seed nodes for the knowledge base
- **Outcome:** Several nodes in the database representing CS/AI concepts

## Lesson 3: Relationships

**Graph concepts:** Directed edges, relationship types, relationship properties, graph topology
**Cypher:** `CREATE` with relationships, `()-->()` syntax

- Create relationships between existing nodes: `(:Concept)-[:RELATED_TO]->(:Concept)`
- Explain directionality: `A-[:TEACHES]->B` is different from `B-[:TEACHES]->A`
- Use meaningful relationship types: `RELATED_TO`, `IS_A`, `PART_OF`, `USED_IN`, `REQUIRES`
- Add properties to relationships: `strength`, `type`, `since`
- Build connections between the seed nodes from Lesson 2
- **Outcome:** A small connected graph of concepts with typed, directed relationships

## Lesson 4: Querying with Cypher

**Graph concepts:** Pattern matching, filtering, projection
**Cypher:** `MATCH`, `WHERE`, `RETURN`, `ORDER BY`, `LIMIT`

- Query nodes: `MATCH (c:Concept) RETURN c.name`
- Filter with `WHERE`: `c.name CONTAINS "Learning"`, `c.category = "AI"`
- Match relationships: `MATCH (a:Concept)-[r]->(b:Concept) RETURN a.name, type(r), b.name`
- Filter on relationship types and properties
- Order and limit results
- **Outcome:** User can query the knowledge base to find specific concepts and their connections

## Lesson 5: Building the Knowledge Graph

**Graph concepts:** Schema design, data modeling, graph topology
**Cypher:** `UNWIND` for bulk inserts, `MERGE` for idempotent creation, `OPTIONAL MATCH`

- Design the knowledge base schema: `Concept`, `Topic`, `Person`, `Paper` with `RELATED_TO`, `IS_A`, `PART_OF`, `AUTHORED`, `CITES`
- Bulk-create concepts using `UNWIND` with a list of CS/AI topics
- Connect concepts with meaningful relationships
- Use `MERGE` to avoid duplicates
- Add `Person` nodes for key researchers and `Paper` nodes for landmark papers
- Connect people to concepts and papers
- **Outcome:** A rich, multi-entity knowledge graph with 20+ nodes and 30+ relationships

## Lesson 6: Pattern Matching and Traversal

**Graph concepts:** Path traversal, variable-length paths, subgraph patterns, path variables
**Cypher:** `*` variable-length syntax, path variables, `ALL`, `ANY`, `NONE`

- Traverse multiple hops: `MATCH path = (a)-[*]->(b) RETURN path`
- Variable-length paths: `()-[*1..3]->()` for bounded depth
- Find all concepts related to "Machine Learning" within 2 hops
- Use path variables to analyze path length and structure
- Pattern filters: find concepts that connect two different topics
- **Outcome:** User can traverse the knowledge graph to discover hidden connections

## Lesson 7: Graph Algorithms

**Graph concepts:** Centrality, community detection, shortest path, PageRank
**Cypher:** `CALL gds.*` procedures, `apoc.path.*`, built-in algorithms

- Shortest path: `shortestPath((a)-[*]->(b))` — find the shortest connection between two concepts
- Degree centrality: which concepts have the most connections
- Connected components / community detection: group related concepts
- PageRank: which concepts are most "important" in the knowledge graph
- Use APOC or GDS procedures for advanced algorithms
- **Outcome:** User understands how graph algorithms reveal structure in connected data

## Lesson 8: Vector Search Fundamentals

**Vector concepts:** Embeddings, semantic meaning, vector space, distance metrics
**Cypher:** `apoc.ml` or pre-computed vectors as properties

- What is an embedding: text → dense vector that captures semantic meaning
- Why vectors: semantic similarity vs keyword matching
- Distance metrics: cosine similarity, euclidean distance, dot product
- How vector search works: KNN in high-dimensional space
- Store a pre-computed embedding on a node: `SET c.embedding = [0.1, 0.2, ...]`
- **Outcome:** User understands what embeddings are and how they enable semantic search

## Lesson 9: Neo4j Vector Indexes

**Vector concepts:** Vector indexing, HNSW, index configuration
**Cypher:** `CREATE VECTOR INDEX`, index options

- Create a vector index on `Concept.embedding` using HNSW
- Configure index options: `similarity: 'cosine'`, `options: { hnsw: { m: 16, efConstruction: 100 } }`
- Bulk-add embeddings to existing concept nodes (use pre-computed vectors or `apoc.ml` for demo)
- Verify index exists and is populated
- **Outcome:** A vector index on the knowledge base ready for similarity search

## Lesson 10: Similarity Search

**Vector concepts:** KNN query, semantic retrieval, result ranking
**Cypher:** `db.index.vector.queryNodes()`, `vector.similarity.cosine()`

- Query by embedding: find concepts semantically similar to "deep learning"
- Use `db.index.vector.queryNodes()` for KNN search
- Rank results by similarity score
- Compare: keyword search vs semantic search results
- Find the top-5 most similar concepts to a query concept
- **Outcome:** User can perform semantic similarity search on the knowledge base

## Lesson 11: Hybrid Graph + Vector Search

**Concepts:** Combining structural and semantic search, multi-modal retrieval
**Cypher:** Subqueries, `WITH`, combining `MATCH` with vector queries

- Start with a vector search for semantically similar concepts
- Then traverse the graph to find structurally related concepts
- Example: find papers about concepts similar to "reinforcement learning"
- Combine similarity score with graph path length for hybrid ranking
- Example: "Find all concepts related to NLP that are semantically close to 'attention mechanism'"
- **Outcome:** User can combine graph traversal and vector search for richer queries

## Lesson 12: GraphRAG

**Concepts:** Retrieval-Augmented Generation, graph-structured retrieval, multi-hop reasoning
**Cypher:** Complex queries combining graph patterns, vector search, and context assembly

- What is RAG: using retrieval to augment LLM generation
- What makes GraphRAG different: using graph structure to provide structured context
- Build a context-assembling query: given a question, find relevant concepts via vector search, then expand via graph traversal
- Example: "What are the foundations of reinforcement learning?" → vector search for "reinforcement learning" → traverse `REQUIRES` and `IS_A` relationships → assemble context
- Multi-hop reasoning: follow chains of relationships to build deep context
- **Outcome:** User understands how to build a GraphRAG pipeline using Neo4j

---

## Prerequisites

- Neo4j 5.x+ running in Docker
- Neo4j Browser or `cypher-shell` for running Cypher
- APOC plugin available (included in most Neo4j Docker images)

## Key Tradeoffs

- **Knowledge base domain** over social network or e-commerce: meta-learning — building a graph about the domain you're studying reinforces the concepts
- **Neo4j native vectors** over external vector DB: single tool to learn, demonstrates graph+vector integration
- **Pre-computed embeddings** over live API calls: keeps focus on database concepts, not ML plumbing
- **GraphRAG as finale**: shows the convergence of graph and vector databases in modern AI applications
