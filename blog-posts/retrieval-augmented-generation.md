Anyone exploring AI soon encounters terms such as [LLMs](/ai-lexicon#large-language-model-llm), [embeddings](/ai-lexicon#embedding-model), and [vector databases](/ai-lexicon#vector-database). [Retrieval-augmented generation (RAG)](/ai-lexicon#retrieval-augmented-generation-rag) is one of the patterns behind many practical AI systems. The idea is simple: before answering, a language model retrieves relevant information from a knowledge base instead of relying only on what it learned during training.

## What Is RAG?

RAG stands for **[Retrieval-Augmented Generation](/ai-lexicon#retrieval-augmented-generation-rag)**. *Retrieval* finds relevant information, *augmentation* adds it to the prompt as context, and *generation* is the [language model](/ai-lexicon#large-language-model-llm)'s process of producing an answer.

A knowledge base might contain handbooks, PDFs, wikis, or database records. When someone asks a question, the system searches these sources for relevant passages and provides them to the language model along with the question. This gives the model access to current or company-specific information without retraining it.

A RAG system has two broad phases: preparing the knowledge base and retrieving information when a question comes in.

<div class="article-figure">
	<img src="blog-posts/rag-process.svg" alt="RAG process: documents are indexed, relevant passages are retrieved for a question, and the language model uses them as context.">
	<a href="#rag-process" role="button" tabindex="0" class="article-figure-expand" aria-label="View the RAG process image full size" title="View full size"><span aria-hidden="true">⛶</span></a>
</div>

## 1. Prepare the Knowledge Base

Before users ask questions, documents need to be prepared for search. This process is called **indexing**.

1. **Split documents:** Long documents are divided into smaller passages called *chunks*. Well-sized chunks make it easier to find the specific information a question needs.
2. **Create embeddings:** An [embedding model](/ai-lexicon#embedding-model) converts each chunk into a vector, a sequence of numbers that represents it for semantic search.
3. **Store the data:** A [vector database](/ai-lexicon#vector-database) stores each vector alongside its original text and metadata, such as the file name, page number, date, or access permissions.

## 2. Answer a Question

When a question arrives, the system searches the indexed knowledge in a few steps:

1. **Embed the question:** The same embedding model converts the question into a search vector.
2. **Retrieve relevant passages:** The [vector database](/ai-lexicon#vector-database) compares the search vector with the stored vectors and returns the closest matches along with their original text.
3. **Assemble the prompt:** The system combines the original question, the retrieved passages, and an instruction for the [language model](/ai-lexicon#large-language-model-llm), such as “Answer the question using these sources.”
4. **Generate an answer:** The language model uses this context to produce a clear response and, ideally, point to the sources it used.

## Embeddings and Vectors

An **[embedding model](/ai-lexicon#embedding-model)** maps text—and, depending on the model, images, audio, or code—to numerical representations called **vectors**. These vectors let a system search by meaning rather than relying only on exact word matches.

A vector is an ordered list of numbers, such as `[0.12, -0.48, 0.73, ...]`. On its own, the list means little to a person. In a vector space, however, items with similar content tend to be located near one another. This lets a search find relevant passages even when they use different words from the question.

## What RAG Can and Can't Do

[RAG](/ai-lexicon#retrieval-augmented-generation-rag) can provide a [language model](/ai-lexicon#large-language-model-llm) with information from a knowledge base and lets teams update that information without retraining the model. Retrieved passages can also support source citations. But RAG does not guarantee a correct answer: search can miss relevant material, and the model can misinterpret its context or still [make things up](/ai-lexicon#hallucination).

RAG does not provide [privacy](/ai-lexicon#data-privacy) by itself, either. For internal documents, the system must enforce access permissions during retrieval so users only receive information they are allowed to see.
 
