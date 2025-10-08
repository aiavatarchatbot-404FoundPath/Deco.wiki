# CSV Ingest & Backfill API

### `POST /api/ingest-csv`
- Reads CSV
- Creates documents
- Chunks text
- Embeds using OpenAI

### `POST /api/backfill-file-chunks`
- Finds rows missing embeddings
- Processes in batches (200)
