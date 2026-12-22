The local [RAG](/ai-lexicon#retrieval-augmented-generation-rag) tool in the AI Playground searches Markdown notes with SQLite FTS5 and BM25. That works well when a question and the notes share vocabulary, but it misses synonyms and differently phrased ideas. The usual next step is semantic search with [embeddings](/ai-lexicon#embedding-model) and a [vector database](/ai-lexicon#vector-database). For this showcase project I want a compromise: a store that is as close as possible to a real vector database, but still light enough to run inside a local application. This post compares the realistic options against that goal.

<h2 class="article-section-heading">Two requirements pulling in opposite directions</h2>

The first requirement is **realism**. A showcase should demonstrate what a [vector database](/ai-lexicon#vector-database) actually does: [approximate nearest-neighbor indexes](/ai-lexicon#ann-index-approximate-nearest-neighbor-index), filtering on metadata, collections or tables, and ideally [hybrid search](/ai-lexicon#hybrid-retrieval-and-memory-pipeline) that combines vectors with keywords. A store that only compares every vector one by one does not show these ideas.

The second requirement is **weight**. The store should run inside the application process, with no server, container or daemon to start. It should keep its data in a local file or folder that is easy to inspect and delete, install without a long chain of dependencies, and work on a Windows development machine. Scale hardly matters: a personal collection of notes produces a few thousand passages, not millions.

Every option below is judged on how well it balances the two.

<h2 class="article-section-heading">The options at a glance</h2>

- **LanceDB:** an embedded [vector database](/ai-lexicon#vector-database) with [ANN indexes](/ai-lexicon#ann-index-approximate-nearest-neighbor-index), filtering and [hybrid search](/ai-lexicon#hybrid-retrieval-and-memory-pipeline). High realism, low weight.
- **Qdrant local mode:** the real Qdrant API, running in-process without a server. High realism, moderate weight.
- **sqlite-vec:** a SQLite extension with brute-force vector search. Minimal weight, limited realism.
- **Chroma (persistent mode):** a friendly embedded vector database with a large dependency tree.
- **NumPy and a file:** vectors in an array saved to disk. The lightest option, but not a database.
- **Milvus and Weaviate:** full vector databases that normally run as servers. Realistic, but not lightweight.

<h2 class="article-section-heading">LanceDB: closest to the real thing, still embedded</h2>

<div class="article-logos">
	<img src="blog-posts/logos/lancedb.png" alt="LanceDB logo">
</div>

LanceDB is the closest embedded alternative to Qdrant. It stores its data in a local folder and runs inside the application, yet it offers what makes a [vector database](/ai-lexicon#vector-database) a vector database: [approximate nearest-neighbor indexes](/ai-lexicon#ann-index-approximate-nearest-neighbor-index), payload filtering, [hybrid search](/ai-lexicon#hybrid-retrieval-and-memory-pipeline) with full-text, and a table-based API that feels similar to working with a Qdrant collection. It has Python and TypeScript clients. The price is a somewhat heavier install than sqlite-vec, because it brings Arrow-based dependencies along.

<h2 class="article-section-heading">Qdrant local mode: the real API without the server</h2>

<div class="article-logos">
	<img src="blog-posts/logos/qdrant.svg" alt="Qdrant logo">
</div>

Qdrant is a popular [vector database](/ai-lexicon#vector-database) whose normal deployment is a separate server. Its Python client can also open a folder or an in-memory instance directly, using the same API as the full product. That makes it literally the closest option: moving to a real Qdrant server later would not require code changes. The local mode is meant for prototyping and testing and is practical only up to tens of thousands of points. It also brings more dependencies than the other embedded options and is limited to Python in this mode.

<h2 class="article-section-heading">sqlite-vec: the minimal option</h2>

<div class="article-logos">
	<img src="blog-posts/logos/sqlite.svg" alt="SQLite logo (sqlite-vec is an extension for SQLite)">
</div>

sqlite-vec is a small SQLite extension that adds vector columns and distance queries. It fits this project well because the RAG tool already uses SQLite: passages, metadata and [embeddings](/ai-lexicon#embedding-model) can live in one `.db` file, and a query is plain SQL. The trade-off is realism. It performs brute-force search, comparing the query against every stored vector, and has no [approximate nearest-neighbor index](/ai-lexicon#ann-index-approximate-nearest-neighbor-index) and no built-in hybrid search. That is perfectly fine up to roughly 100,000 passages, but it demonstrates less of what a [vector database](/ai-lexicon#vector-database) does.

<h2 class="article-section-heading">Chroma and NumPy</h2>

<div class="article-logos">
	<img src="blog-posts/logos/chroma.png" alt="Chroma logo">
	<img src="blog-posts/logos/numpy.svg" alt="NumPy logo">
</div>

Chroma in persistent mode has the friendliest API of all and is a real embedded [vector database](/ai-lexicon#vector-database). Its large dependency tree, however, works against the lightweight goal. A plain NumPy array saved to a file is lighter still and is enough for a few thousand passages. It is not really a vector database, though, so it makes a weaker showcase.

<h2 class="article-section-heading">Milvus and Weaviate: real, but heavy</h2>

<div class="article-logos">
	<img src="blog-posts/logos/milvus.svg" alt="Milvus logo">
	<img src="blog-posts/logos/weaviate.png" alt="Weaviate logo">
</div>

Milvus and Weaviate are full-featured [vector databases](/ai-lexicon#vector-database), and in their usual deployment they run as servers or containers. They are the most realistic options on this list and the furthest from lightweight. For a local demo they are more infrastructure than the project needs.

<h2 class="article-section-heading">My choice</h2>

Because the goal is the compromise between realism and weight, **LanceDB** is my pick. It is embedded and file-based like the minimal options, but it supports the features that define a real [vector database](/ai-lexicon#vector-database). Its table, filter and index concepts also carry over to Qdrant, so the showcase stays honest about how a production system works.

Qdrant local mode is the runner-up, and the better choice if a later move to a Qdrant server is likely. sqlite-vec remains the right answer if the only goal is the smallest possible change to the existing SQLite setup.

Whichever store is chosen, I would keep the FTS5 index next to it. That makes a comparison possible: the same questions can be run through lexical search, semantic search and a combination of both, which shows where each approach helps and where it fails.

[Embeddings](/ai-lexicon#embedding-model) also need a model. That model can run locally or be called through a hosted API and, as with the chat model, the second choice sends the text of the passages off the machine. The data flow considerations from the previous overview still apply.
