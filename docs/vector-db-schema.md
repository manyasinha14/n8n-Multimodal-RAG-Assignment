# Vector Database Schema

## Collection

| Setting | Value |
|---|---|
| Database | Qdrant 1.20.1, local (`http://127.0.0.1:6333`) |
| Collection | `corporate_knowledge_base` |
| Vector size | 3072 (Google Gemini embeddings) |
| Distance | Cosine |
| Payload storage | On disk (`on_disk_payload: true`) |
| HNSW index | `m = 16`, `ef_construct = 100` |
| Point ID | UUID generated on insert |
| Created | 2026-12-13T20:07:56Z, automatically on the first insert from Pipeline A |

Pipeline B searches the same collection with the same Embeddings Google Gemini node settings. A different embedding model would produce vectors of a different size and the search would fail.

![Collection info](../screenshots/qdrant-collection-info.png)

## Point structure

Each point stores the chunk text in `content` and its metadata in `metadata`. This is a real point from the collection, page 1 of Corporate_Operations_Guide.pdf. It shows the PDF text, the table converted by Gemini into a Markdown table plus one sentence per row, and the diagram turned into a description with tags:

```json
{
  "id": "598cac24-b0e0-4b6d-b11a-ca9e7fa38084",
  "payload": {
    "content": "Source document: Corporate_Operations_Guide.pdf (page 1)\n\n# Corporate Operations Guide\n\n## Office Policies\n\n* Office access is available from 8:00 AM to 8:00 PM.\n* Visitor passes are mandatory for all external guests.\n* Sensitive reports must be stored in encrypted folders.\n* Quarterly compliance training is required for every employee.\n\n[TABLE: Team projects and leads overview]\n| Team | Projects | Lead |\n| --- | --- | --- |\n| Engineering | 14 | Aditi |\n| Design | 6 | Neha |\n| Marketing | 9 | Rahul |\n| Support | 18 | Priya |\n\nIn table \"Team projects and leads overview\", for Team = Engineering: Projects = 14, Lead = Aditi.\nIn table \"Team projects and leads overview\", for Team = Design: Projects = 6, Lead = Neha.\nIn table \"Team projects and leads overview\", for Team = Marketing: Projects = 9, Lead = Rahul.\nIn table \"Team projects and leads overview\", for Team = Support: Projects = 18, Lead = Priya.\n\n## Infrastructure Diagram\n\n[IMAGE: Infrastructure Diagram]\nThe diagram consists of three rectangular boxes connected horizontally by arrows from left to right. The leftmost box is beige and labeled \"Users\". An arrow points from \"Users\" to the middle box, which is green and labeled \"API\". Another arrow points from the middle box to the rightmost box, which is grey and labeled \"Storage\". The diagram illustrates the architecture where users send requests to the API service, which subsequently stores and retrieves data from the storage layer.\nTags: infrastructure, diagram, users, API, storage, architecture, system, requests",
    "metadata": {
      "source": "google_drive",
      "blobType": "text/plain",
      "loc": { "lines": { "from": 1, "to": 29 } },
      "source_file": "Corporate_Operations_Guide.pdf",
      "file_id": "1Gwpn3J97EKoGwzH7vHJKS8fbsnLiEDcR",
      "file_type": "pdf",
      "mime_type": "application/pdf",
      "source_url": "https://drive.google.com/file/d/1Gwpn3J97EKoGwzH7vHJKS8fbsnLiEDcR/view?usp=drivesdk",
      "content_type": "pdf_page",
      "page": 1,
      "row_number": "",
      "has_table": true,
      "has_image": true,
      "file_created_at": "2026-08-04T16:33:31.153Z",
      "file_modified_at": "2026-08-07T14:02:16.937Z",
      "ingested_at": "2026-12-13T20:13:51.264Z"
    }
  }
}
```

![Sample point](../screenshots/qdrant-sample-point.png)

## Metadata fields

Set in the Default Data Loader of Pipeline A, except `blobType` and `loc`, which are added by the document loader and text splitter.

| Field | Meaning |
|---|---|
| `source_file` | File name in Google Drive |
| `file_id` | Google Drive file ID, stays the same if the file is renamed |
| `file_type` | File extension (`pdf`, `png`, `csv`, ...) |
| `mime_type` | MIME type of the file sent to the model |
| `source` | Where the file came from (`google_drive`) |
| `source_url` | Link to open the original file in Drive |
| `content_type` | Kind of chunk (see below) |
| `page` | Page number for PDF chunks, empty otherwise |
| `row_number` | Row number for CSV/JSON chunks, empty otherwise |
| `has_table` | The chunk contains a table or table rows |
| `has_image` | The chunk contains an image description |
| `file_created_at` | Created time in Drive |
| `file_modified_at` | Last modified time in Drive |
| `ingested_at` | When Pipeline A processed the file |
| `blobType` | Type of the loaded document (`text/plain`) |
| `loc.lines` | Line range of the chunk inside its document |

### `content_type` values

| Value | Produced by |
|---|---|
| `pdf_page` | One PDF page transcribed by Gemini: text, Markdown tables, one sentence per table row, image and diagram descriptions |
| `image_description` | Gemini's description of an image file: description, transcribed text, tags |
| `text` | Plain text from `.txt` / `.md` |
| `table_row` | One CSV row written as a sentence, e.g. `Record 1 from table "Employees.csv" (columns: Employee, Department, Manager): Employee = Alice; Department = AI; Manager = John.` |
| `json_record` | One JSON record flattened into `path = value` pairs |

## How chunks are tracked

- **File:** every chunk carries `file_id`, `source_file` and `source_url`, so any answer can be traced back to the original file in Drive.
- **Position:** PDFs are split into one document per page before chunking, so each chunk has its `page`. CSV and JSON produce one document per row or record, with `row_number`. Inside a document, `loc.lines` gives the chunk's line range.
- **Chunking:** Recursive Character Text Splitter with 2000-character chunks (≈ 500 tokens) and 200-character overlap (≈ 50 tokens).
- **Self-describing text:** each document starts with a header such as `Source document: Corporate_Operations_Guide.pdf (page 1)`, so a retrieved chunk makes sense even without its metadata.
- **Citations:** Pipeline B's Build Context node lists `source_file`, `page` and the relevance score for every retrieved chunk, and the answer names the source file.

## Current contents

After the test runs the collection held 28 points:

| File | content_type | Points |
|---|---|---|
| Employees.csv | table_row | 15 |
| Corporate_Operations_Guide.pdf | pdf_page | 4 |
| Office_image.png | image_description | 3 |
| Employee_handbook.pdf | pdf_page | 3 |
| Company_policies.pdf | pdf_page | 3 |

Each file is small (Employees.csv has 5 rows, Corporate_Operations_Guide.pdf has 1 page), so these counts mean the files were ingested several times during testing. Ingestion appends and does not replace, so every run adds a new copy (see below).

![Points per file](../screenshots/qdrant-points-per-file.png)

## Re-indexing and removing duplicates

To replace one file's vectors, delete its points by `file_id`, then run Pipeline A again. For example, for Corporate_Operations_Guide.pdf:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:6333/collections/corporate_knowledge_base/points/delete -ContentType 'application/json' -Body '{"filter":{"must":[{"key":"metadata.file_id","match":{"value":"1Gwpn3J97EKoGwzH7vHJKS8fbsnLiEDcR"}}]}}'
```

To start clean, delete the collection and run Pipeline A's manual trigger once:

```powershell
Invoke-RestMethod -Method Delete http://127.0.0.1:6333/collections/corporate_knowledge_base
```

To list what is stored, grouped by file:

```powershell
(Invoke-RestMethod -Method Post -Uri http://127.0.0.1:6333/collections/corporate_knowledge_base/points/scroll -ContentType 'application/json' -Body '{"limit":1000,"with_payload":true,"with_vector":false}').result.points.payload.metadata | Group-Object source_file, content_type | Select-Object Count, Name
```
