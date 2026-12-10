# elastic-hybrid-vector-index

**Elasticsearch Banking Vector Index** — ingestion, multilingual embeddings, troubleshooting, and IBM watsonx Orchestrate integration.

**Objective:** Ingest document chunks into `banking-vector-index`, retain searchable content and metadata, and generate 384-dimensional vectors with `.multilingual-e5-small` for retrieval by an IBM watsonx Orchestrate agent.

All requests below are Elasticsearch Dev Tools (Kibana Console) syntax.

## 1. Target Design

- Extract text from PDF, DOCX, HTML, or TXT sources.
- Chunk by heading or paragraph, targeting 300-450 tokens with 50-75 tokens overlap.
- Index one chunk per Elasticsearch document.
- Prefix indexed text with `"passage: "` before generating the E5 vector.
- Store the original text in `content` and the embedding in `content_vector`.
- Use `"query: "` for search questions submitted to the E5 model.
- Expose `title`, `content`, and `url` to the IBM watsonx Orchestrate knowledge connection.

## 2. Create the Embedding Endpoint

```json
PUT _inference/text_embedding/banking-e5
{
  "service": "elasticsearch",
  "service_settings": {
    "model_id": ".multilingual-e5-small",
    "num_allocations": 1,
    "num_threads": 1
  }
}
```

Verification commands:

```
GET _inference/text_embedding/banking-e5

GET _ml/trained_models/_stats
```

## 3. Create the Ingest Pipeline

```json
PUT _ingest/pipeline/banking-e5-ingest-pipeline
{
  "description": "Generate multilingual E5 embeddings for banking document chunks",
  "processors": [
    {
      "script": {
        "tag": "prepare-e5-passage",
        "if": "ctx.containsKey('content') && ctx.content != null && ctx.content.length() > 0",
        "source": "ctx.embedding_input = 'passage: ' + ctx.content;"
      }
    },
    {
      "inference": {
        "tag": "generate-e5-content-vector",
        "model_id": "banking-e5",
        "input_output": [
          {
            "input_field": "embedding_input",
            "output_field": "content_vector"
          }
        ],
        "ignore_missing": false
      }
    },
    { "remove": { "field": "embedding_input", "ignore_missing": true } },
    { "remove": { "field": "model_id", "ignore_missing": true } },
    { "set": { "field": "embedding_model", "value": ".multilingual-e5-small" } },
    { "set": { "field": "embedding_timestamp", "value": "{{{_ingest.timestamp}}}" } }
  ],
  "on_failure": [
    { "set": { "field": "ingest_error.message", "value": "{{{_ingest.on_failure_message}}}" } },
    { "set": { "field": "ingest_error.processor_type", "value": "{{{_ingest.on_failure_processor_type}}}" } },
    { "set": { "field": "ingest_error.processor_tag", "value": "{{{_ingest.on_failure_processor_tag}}}" } }
  ]
}
```

## 4. Create `banking-vector-index`

```json
PUT banking-vector-index
{
  "settings": {
    "index.default_pipeline": "banking-e5-ingest-pipeline",
    "number_of_shards": 1,
    "number_of_replicas": 1,
    "refresh_interval": "5s"
  },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "document_id": { "type": "keyword" },
      "chunk_id": { "type": "keyword" },
      "chunk_number": { "type": "integer" },
      "title": {
        "type": "text",
        "fields": { "keyword": { "type": "keyword", "ignore_above": 512 } }
      },
      "content": { "type": "text" },
      "content_vector": {
        "type": "dense_vector",
        "dims": 384,
        "index": true,
        "similarity": "cosine"
      },
      "url": { "type": "keyword", "index": false, "doc_values": false },
      "source_system": { "type": "keyword" },
      "document_type": { "type": "keyword" },
      "language": { "type": "keyword" },
      "business_domain": { "type": "keyword" },
      "country": { "type": "keyword" },
      "classification": { "type": "keyword" },
      "access_groups": { "type": "keyword" },
      "effective_date": { "type": "date" },
      "expiration_date": { "type": "date" },
      "page_number": { "type": "integer" },
      "embedding_model": { "type": "keyword" },
      "embedding_timestamp": { "type": "date" },
      "ingested_at": { "type": "date" },
      "metadata": { "type": "flattened" },
      "ingest_error": { "type": "object", "enabled": true }
    }
  }
}
```

## 5. Simulate the Pipeline

```json
POST _ingest/pipeline/banking-e5-ingest-pipeline/_simulate?verbose=true
{
  "docs": [
    {
      "_source": {
        "document_id": "test-001",
        "chunk_id": "test-001-0001",
        "title": "Test document",
        "content": "This is a banking document used to validate vector generation.",
        "url": "https://bank.example/test",
        "source_system": "test",
        "document_type": "policy",
        "language": "en",
        "business_domain": "banking",
        "classification": "internal"
      }
    }
  ]
}
```

Confirm that `content_vector` is a flat array containing exactly 384 numeric values. The desired structure is:

```json
"content_vector": [0.012, -0.034, 0.056]
```

## 6. Index a Document Chunk

```json
PUT banking-vector-index/_doc/retail-loans-policy-001-0001
{
  "document_id": "retail-loans-policy-001",
  "chunk_id": "retail-loans-policy-001-0001",
  "chunk_number": 1,
  "title": "Retail Loan Approval Policy",
  "content": "Loan approval requires customer identification, affordability assessment and credit-risk evaluation.",
  "url": "https://bank.example/policies/retail-loans",
  "source_system": "policy-repository",
  "document_type": "policy",
  "language": "en",
  "business_domain": "retail-banking",
  "country": "GR",
  "classification": "internal",
  "access_groups": ["retail-credit-users", "risk-management-users"],
  "page_number": 4,
  "effective_date": "2026-01-01",
  "ingested_at": "2026-10-15T14:00:00Z",
  "metadata": {
    "department": "Retail Credit",
    "version": "3.2",
    "owner": "Credit Risk"
  }
}
```

## 7. Resolve `strict_dynamic_mapping_exception` for `model_id`

**Observed error:** mapping set to strict, dynamic introduction of `[model_id]` within `[_doc]` is not allowed.

**Cause:** the inference processor produced a top-level `model_id` field that is not declared in the strict index mapping.

### Preferred correction

Remove `model_id` immediately after inference. The pipeline in Section 3 already includes this processor:

```json
{
  "remove": {
    "field": "model_id",
    "ignore_missing": true
  }
}
```

### Alternative correction

If retaining `model_id` is required, add it explicitly to the mapping:

```json
PUT banking-vector-index/_mapping
{
  "properties": {
    "model_id": { "type": "keyword" }
  }
}
```

Do not use both `model_id` and `embedding_model` unless both fields serve a documented purpose. For a clean schema, retain `embedding_model` and remove `model_id`.

## 8. Fallback for Nested Inference Results

Use this only if simulation returns `content_vector` as an object containing `predicted_value` and `model_id` rather than a flat vector array.

```json
PUT _ingest/pipeline/banking-e5-ingest-pipeline
{
  "description": "Generate E5 vectors and normalize the inference result",
  "processors": [
    {
      "script": {
        "if": "ctx.content != null",
        "source": "ctx.embedding_input = 'passage: ' + ctx.content"
      }
    },
    {
      "inference": {
        "model_id": ".multilingual-e5-small",
        "target_field": "_inference_result",
        "field_map": { "embedding_input": "text_field" },
        "inference_config": {
          "text_embedding": { "results_field": "predicted_value" }
        }
      }
    },
    {
      "rename": {
        "field": "_inference_result.predicted_value",
        "target_field": "content_vector"
      }
    },
    {
      "remove": {
        "field": ["_inference_result", "embedding_input"],
        "ignore_missing": true
      }
    },
    { "set": { "field": "embedding_model", "value": ".multilingual-e5-small" } },
    { "set": { "field": "embedding_timestamp", "value": "{{{_ingest.timestamp}}}" } }
  ]
}
```

## 9. Test Vector Retrieval

```json
POST banking-vector-index/_search
{
  "size": 10,
  "_source": ["document_id", "chunk_id", "title", "content", "url", "page_number"],
  "knn": {
    "field": "content_vector",
    "query_vector_builder": {
      "text_embedding": {
        "model_id": "banking-e5",
        "model_text": "query: What checks are required before approving a retail loan?"
      }
    },
    "k": 10,
    "num_candidates": 100
  }
}
```

## 10. IBM watsonx Orchestrate Configuration

- Add an Elasticsearch knowledge source to the agent.
- Select `banking-vector-index`.
- Map Title to `title`, Body to `content`, and URL to `url`.
- Use a read-only Elasticsearch API key.
- Apply authorization filters using `access_groups` before results reach the agent.

Suggested advanced vector query body:

```json
{
  "knn": {
    "field": "content_vector",
    "query_vector_builder": {
      "text_embedding": {
        "model_id": "banking-e5",
        "model_text": "query: $QUERY"
      }
    },
    "k": 10,
    "num_candidates": 100
  },
  "_source": ["title", "content", "url", "document_id", "chunk_id", "page_number"]
}
```

## 11. Production Validation Checklist

- [ ] `content_vector` contains exactly 384 numeric values.
- [ ] Every chunk contains `title`, `content`, and `url`.
- [ ] No input sent to the model exceeds 512 tokens.
- [ ] Indexed text uses `passage:` and question text uses `query:`.
- [ ] The Orchestrate credential is read-only.
- [ ] Authorization is enforced with Elasticsearch filters, not only agent instructions.
- [ ] Document updates replace previous chunks and deletions remove all associated chunks.
- [ ] Greek and English banking questions are included in retrieval evaluation.
- [ ] Inference failures and documents without vectors are monitored.

Monitoring queries:

```
GET banking-vector-index/_count

GET banking-vector-index/_search
{
  "size": 0,
  "query": {
    "bool": {
      "must_not": { "exists": { "field": "content_vector" } }
    }
  }
}

GET banking-vector-index/_search
{
  "size": 20,
  "query": { "exists": { "field": "ingest_error" } }
}
```
