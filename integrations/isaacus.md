---
layout: integration
name: Isaacus
description: Use the latest foundational legal AI models from Isaacus in Haystack.
authors:
  - name: Isaacus
    socials:
      github: isaacus-dev
      linkedin: https://www.linkedin.com/company/isaacus/
type: Model Provider
logo: /logos/isaacus.png
version: Haystack 2.0
repo: https://github.com/isaacus-dev/isaacus-haystack
pypi: https://pypi.org/project/isaacus-haystack
report_issue: https://github.com/isaacus-dev/isaacus-haystack/issues
---

### Table of Contents
- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview
[Isaacus](https://isaacus.com/) is a foundational legal AI research company building AI models, apps, and tools for the legal tech ecosystem.

Isaacus offers first-class support for Haystack via the `isaacus-haystack` package, providing high-quality embedders and rerankers optimized for legal retrieval—most notably [Kanon 2 Embedder](https://isaacus.com/blog/introducing-kanon-2-embedder) and [Kanon 2 Reranker](https://isaacus.com/blog/kanon-2-reranker) (see the [Kanon 2 overview](https://isaacus.com/blog/introducing-kanon-2-embedder) and the [Massive Legal Embedding Benchmark](https://isaacus.com/blog/introducing-mleb)).

Isaacus also offers Kanon 2 Enricher, the world's first hierarchical graphitization model

## Installation
```bash
pip install isaacus-haystack
```
## Usage
For a more extensive overview of the capabilities of Isaacus legal models, refer to the [Isaacus API docs](https://docs.isaacus.com/capabilities).

### Components
- `IsaacusTextEmbedder` – embeds query text into a vector.
- `IsaacusDocumentEmbedder` – embeds Haystack `Document`s and writes to `document.embedding`.
- `IsaacusRanker` – orders Haystack `Document`s by relevance to a query and writes scores to `document.score`.
- `IsaacusEnricher` – enriches the metadata of `Document`s and writes to `document.meta`.


### Embedding models

Embedding models are most often used for semantic search: given a collection of documents, we want to find the set of documents which minimize the semantic distance to some query.

In the demonstration below, we embed documents with `IsaacusDocumentEmbedder` and write the embeddings to an `InMemoryDocumentStore` instance, which acts as a small vector database. When we then embed a query text using `IsaacusTextEmbedder`, our pipeline automatically scores documents based on their distance to the query!

```python
from haystack import Pipeline, Document
from haystack.document_stores.in_memory import InMemoryDocumentStore
from haystack.components.retrievers.in_memory import InMemoryEmbeddingRetriever
from haystack.utils import Secret
from haystack_integrations.components.embedders.isaacus import (IsaacusTextEmbedder, IsaacusDocumentEmbedder)

# Instantiate toy database and embedder.
store = InMemoryDocumentStore(embedding_similarity_function="dot_product")
embedder = IsaacusDocumentEmbedder(
    api_key=Secret.from_env_var("ISAACUS_API_KEY"),
    model="kanon-2-embedder",          # choose any supported Isaacus embedding model
    # dimensions=1792,                 # optionally set to match your vector database
)

# Create documents. 
raw_docs = [Document(content="Isaacus releases Kanon 2 Embedder: the world's best legal embedding model."),
            Document(content="Isaacus also offers legal zero-shot classification and extractive question answering models.")]

# Write our embeddings to the database.
store.write_documents(embedder.run(raw_docs)["documents"])

# Create a simple pipeline for semantic search.
pipe = Pipeline()

# Embed the query.
pipe.add_component("q", IsaacusTextEmbedder(
    api_key=Secret.from_env_var("ISAACUS_API_KEY"),
    model="kanon-2-embedder",
))

# Retrieve documents from database. 
pipe.add_component("ret", InMemoryEmbeddingRetriever(document_store=store))
pipe.connect("q.embedding", "ret.query_embedding")

print(pipe.run({"q": {"text": "Who built Kanon 2 Embedder?"}}))
```

Each `document.score` in the output represents the document's similarity to the query according to the configured similarity function, which in this case is the dot product. 

### Reranking models
It would be easy for us to extend the above pipeline by introducing an [Isaacus reranking model](https://docs.isaacus.com/capabilities/reranking). All we need to do is add a reranking step to the pipeline with `IsaacusRanker`.

```python
# Continuing from above example...
from haystack_integrations.components.rankers.isaacus import IsaacusRanker

ranker = IsaacusRanker(
    model="kanon-2-reranker",
    # top_k = 1,        # optionally specify the number of documents you want returned.
)

# Add a reranking step.
pipe.add_component("rank", ranker)
pipe.connect("ret.documents", "rank.documents")

query = "What is the best legal embedding model?"
print(pipe.run({"q": {"text": query}, "rank": {"query": query}}))
```

Each `document.score` now reflects the reranker score on the document's relevance to the query, rather than the simple dot product similarity used in the previous example.

### Enrichment models
Isaacus also offers enrichment models. As a Haystack component, these models can enrich `Document`s with structured metadata extracted from their content (see [enrichment](https://docs.isaacus.com/capabilities/enrichment)).

Below we demonstrate how you might get started with Isaacus' enrichment models. 
```python
from haystack import Document
from haystack_integrations.components.enrichers.isaacus import IsaacusEnricher

enricher = IsaacusEnricher(model="kanon-2-enricher")

docs = [Document(content="Elon Musk founded SpaceX in 2002 in Hawthorne, California. You can reach them at info@spacex.com or visit spacex.com.")]

result = enricher.run(documents=docs)
doc = result["documents"][0]

print("Persons:", doc.meta.get("persons"))
print("Locations:", doc.meta.get("locations"))
print("Emails:", doc.meta.get("emails"))
print("Websites:", doc.meta.get("websites"))
print("Dates:", doc.meta.get("dates"))
# ...
```

## License

`isaacus-haystack` is distributed under the terms of the [Apache-2.0](https://spdx.org/licenses/Apache-2.0.html) license.