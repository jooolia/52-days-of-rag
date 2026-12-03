# Module 3: Information Retrieval with Vector databases

HNSW??

ANN HNN


weaviate


lab2 - estimated tokens as words times 1.3...

python notes

- `range(start, stop, step)` gives each chunk's start position `i`, and the slice `words[i : i + chunk_size]` takes the words from `i` up to, but not including, `i + chunk_size`. Slicing past the end of a list just stops at the end, so the last chunk can be shorter.
- With overlap, the step is `chunk_size - overlap`, not `chunk_size`. For example, size 4 with overlap 1 steps by 3: 0, 3, 6, 9.
- Overlap can leave a tiny last chunk that's already contained in the one before it. Drop it or stop the loop earlier, and make sure `overlap < chunk_size`, because a step of 0 raises a ValueError.
- Fixed word-count chunking can cut a sentence or topic in half. For real docs like Gamarello's, split on headings or paragraphs instead, so each chunk covers one topic.
