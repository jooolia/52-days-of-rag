# Module 3: Information Retrieval with Vector databases

HNSW??

KNN - k nearest neighbour search. Embedding vector of documents and prompts and find the distance between the prompt and documents. Number k can be chosen and returns this number of results. (Bad at scaling)

ANN - approximate nearest neighbours - one algorithm is called navigable small world - need a proximity graph. Each document is a node and distance is edge and is calculated for all documents (so all vectors). Then you can traverse the proximity graph looking at the distance from the document to the vectorized prompt. Look at neighbours to see which one is closest. and then keep comparing. doens't alway find the closest one but usually gets very close.

HNSW - hierachical navigable small world - have hiearchical proximity graph with many layers. So for example layer 1 contains all vectors, layer 2 all but 100 are removed and layer 3 all but 10. So searches can start in 3 and do the proximity searching and then traverse the layers. When it gets to each layer it is usually  in a good neighbourhood for finding the closest neighbour.

Chunking - breaking longer text documents into smaller text chunks.

can be set lengths, on certain characters or a mix. can also have an overlap between chunks. 

semantinc chunking - not really clear how it works, but based on meaning...

also large language model chunking -give instructions on how to do the chunking...

or ask llm to add context to every chunk. 

weaviate


Improving prompts - you can improve user queries with an LLM. or can use a named entity recognition model. Hypothetical document embeddings (HIDE)- generate the "perfect" answer and then look for documents that are similar to this hypothetical document. 

bi-encoder - what we've seen so far, the documents and the prompt are encoded separately. 
Cross-encoding - prompt is concatenated with the documents and then sends that to a specialized embedding model. then get a relevancy score which is kind of a match score between the prompt and the document. Gives good results, but scales terribly. 

colBERT - generate a semantic vector for each token in the document when first embedding a document. then try to match each token in a prompt to the most similar token in a document. apparently quite scalable. 

reranking - happens post-retrieval and typically a cross-encoder architechture. Or can send to an llm purpose built for this task. So the idea is that you overfetch documents and then the reranker helps pull the 5 to 10 most relevant ones. 

lab2 - estimated tokens as words times 1.3...

be able to explain reranking- why with the same query provides better results, right now it is logical, but I cannot explain why.

python notes

- `range(start, stop, step)` gives each chunk's start position `i`, and the slice `words[i : i + chunk_size]` takes the words from `i` up to, but not including, `i + chunk_size`. Slicing past the end of a list just stops at the end, so the last chunk can be shorter.
- With overlap, the step is `chunk_size - overlap`, not `chunk_size`. For example, size 4 with overlap 1 steps by 3: 0, 3, 6, 9.
- Overlap can leave a tiny last chunk that's already contained in the one before it. Drop it or stop the loop earlier, and make sure `overlap < chunk_size`, because a step of 0 raises a ValueError.
- Fixed word-count chunking can cut a sentence or topic in half. For real docs like Gamarello's, split on headings or paragraphs instead, so each chunk covers one topic.
