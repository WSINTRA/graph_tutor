# AGENT.md — Project Conventions & Operational Rules

## Project Info

- **Name:** graph_tutor
- **Goal:** Learn graph and vector databases by building a knowledge base in Neo4j
- **Database:** Neo4j (running in Docker)
- **Query Language:** Cypher
- **Domain:** CS/AI/ML knowledge base — interconnected concepts, topics, and ideas
- **User level:** New to graph databases; may be new to vector search

## Neo4j Setup

- Neo4j runs in Docker — user knows how to start/stop the container
- Access via Neo4j Browser (`localhost:7474`) or `cypher-shell`
- Default credentials assumed unless user specifies otherwise
- Neo4j 5.x+ required for native vector index support

## Cypher Conventions

- Use `snake_case` for property names (e.g., `node_label`, `created_at`)
- Use `PascalCase` for label names (e.g., `Concept`, `Topic`, `Person`)
- Use `SCREAMING_SNAKE_CASE` for relationship types (e.g., `RELATED_TO`, `PART_OF`)
- Format Cypher with keywords uppercase, identifiers lowercase
- Use parameterized queries where practical for teaching
- Prefer `MATCH` / `RETURN` over `CALL db.schema.visualization()` for teaching

## Project Structure

```
graph_tutor/
├── AGENT.md                  # This file — conventions and rules
├── TUTOR.md                  # Learning curriculum and system prompt
└── .opencode/
    └── agent/
        └── graph-tutor.md    # Agent system prompt and pedagogical rules
```

## Run Commands

```bash
# Start Neo4j container (user-managed)
docker compose up -d

# Connect via cypher-shell
cypher-shell -a bolt://localhost:7687 -u neo4j -p <password>

# Or open Neo4j Browser
open http://localhost:7474
```

## Teaching Rules (for the AI Agent)

1. **Explain before coding** — introduce the graph concept, then show the Cypher
2. **One concept at a time** — don't introduce multiple new ideas in one step
3. **Run after each step** — verify the Cypher executes and produces expected output
4. **Check understanding** — ask the user if the concept makes sense before moving on
5. **Connect graphs to real problems** — always tie abstract concepts back to the knowledge base domain
6. **Refer to TUTOR.md** — follow the lesson plan; don't skip ahead
7. **Build incrementally** — each lesson's Cypher adds to the knowledge base from prior lessons
8. **Vector lessons build on graph foundation** — never teach vector search without first establishing the graph structure

## Neo4j-Specific Conventions

- Use `CREATE` for inserting data, `MATCH` for querying
- Always use `RETURN` to see results in teaching examples
- Use `UNWIND` for bulk inserts from lists
- Vector indexes: use `CREATE VECTOR INDEX` (Neo4j 5.x native syntax)
- For embeddings: use `apoc.ml` procedures or pre-computed vectors as properties
- Clean slate: each lesson may include `:clear` or targeted `DELETE` if needed

## Notes

- No code files — learners write Cypher directly in Neo4j Browser or `cypher-shell`
- Running example is a CS/AI/ML knowledge base built progressively across lessons
- Vector lessons assume Neo4j 5.x with native vector index support
- APOC plugin assumed available in Docker image for algorithm procedures
