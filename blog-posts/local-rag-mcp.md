[RAG](/ai-lexicon#retrieval-augmented-generation-rag) implementations often use [embedding models](/ai-lexicon#embedding-model) and [vector databases](/ai-lexicon#vector-database). This AI Playground uses a smaller, inspectable setup: a collection of Markdown files, SQLite full-text search, and one [MCP](/ai-lexicon#mcp-model-context-protocol) tool connected to the existing Copilot SDK chat. The model decides whether to retrieve information for a question; the application does not search automatically for every prompt. This overview follows the main request path and its trade-offs.

<div class="article-figure">
	<img src="blog-posts/local-mcp-rag-flow.svg" alt="Diagram: Angular sends a question to FastAPI and the Copilot SDK; the hosted model can call a read-only MCP search backed by a local SQLite FTS5/BM25 index, then return an answer with sources.">
	<a href="#local-mcp-rag-flow" role="button" tabindex="0" class="article-figure-expand" aria-label="View the local RAG flow diagram full size" title="View full size"><span aria-hidden="true">⛶</span></a>
</div>

<h2 class="article-section-heading">Source collection and search index</h2>

The knowledge source is a collection of Markdown files. When the [MCP](/ai-lexicon#mcp-model-context-protocol) server starts, it reads the documents and divides their content into short, overlapping passages. It keeps each passage's section heading and source filename as metadata, so search results can be traced back to the original notes.

The passages are indexed with SQLite FTS5, an in-memory full-text search engine. FTS5 matches words in the question against the notes, and BM25 ranks the matches. Section headings receive extra weight, and the search returns up to four relevant passages. The index is rebuilt when the MCP server starts, so edits to the Markdown collection are included after the server is restarted.

This lexical approach is deliberately small: it needs no [embedding model](/ai-lexicon#embedding-model), [vector database](/ai-lexicon#vector-database), or separate database service. It works best when the question and notes use similar words. It may miss relevant information expressed with different vocabulary, so the returned passages are useful evidence rather than a guarantee of completeness.

<h2 class="article-section-heading">Model-directed retrieval through MCP</h2>

The [MCP](/ai-lexicon#mcp-model-context-protocol) server exposes one read-only search [tool](/ai-lexicon#tool-use) to the Copilot SDK chat. FastAPI configures that tool when it creates a chat session, and the SDK connects to the server through MCP's local standard input/output transport. The model receives the tool's description and input schema, along with guidance on when to search and how to use sources.

The tool is available during the conversation, but it is not called for every message. The hosted model decides whether a question is relevant to the Markdown collection and requests a search when it needs supporting information. For an unrelated question, it can respond without retrieval. The model does not read the files directly; it receives only the passages returned by the search tool.

<h2 class="article-section-heading">From question to answer</h2>

A question entered in the Angular AI Playground is sent to FastAPI, which passes it to the Copilot SDK session. The hosted model evaluates the prompt and either answers directly or requests the [MCP](/ai-lexicon#mcp-model-context-protocol) search. Before the tool runs, the SDK asks the application's permission handler. The handler [approves only the expected read-only search and rejects other permission requests](/ai-lexicon#least-privilege-agent-permissions), avoiding broad approval for unrelated tools.

When approved, the search ranks the indexed passages and returns the best matches with their source filenames and section headings. The SDK provides those excerpts to the hosted model, which uses them to compose an answer with source references. FastAPI then returns the answer to the Angular application. A new chat session receives the same MCP configuration, while the search index is refreshed when its server process starts.

<h2 class="article-section-heading">Data flow and limitations</h2>

The Markdown collection and its search index remain on the local machine. The selected passages, however, are sent through the [MCP](/ai-lexicon#mcp-model-context-protocol) tool and become context for the configured hosted model. This is not on-device [inference](/ai-lexicon#inference), so consider that data flow when choosing which notes to search.

SQLite FTS5 and BM25 keep this MVP easy to inspect and run without a separate database service. The trade-off is lexical matching: search can miss synonyms or concepts phrased differently, and retrieved passages may not fully support an answer. Source references make the model's evidence easier to check, but do not guarantee that the answer is correct.

The general [RAG](/ai-lexicon#retrieval-augmented-generation-rag) and MCP articles introduce the underlying concepts; this overview shows how they work together in the AI Playground.
