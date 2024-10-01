## 📅  Date 01.10.2024
### ✔️ _Participant List_

- [X] Mehmet Efe AKCA
- [X] Nazire ATA
- [X] Enes BASER
- [X] Cagatay COLAK
- [X] Aslı GOK
- [X] Tarık Can Özden
- [ ] Ahmet Enes Semerci
- [X] Atakan YASAR

### 📑  _Work Done During the Lab (Deliverables)_

1. Discussed the requirements in the Requirements Specification document [🔗 Document Link](https://docs.google.com/document/d/11sfnuuFubBtVJHK5ImGJnsxv02XV4UADdsJBXsu_tbk/edit#heading=h.xfwtbycy6ilt)

2. Discussed the selection of W3C standard of the project
 

3. Elicited requirements with client, received following deliverables (not exhaustive):
*  - Implement a recommendation algorithm

4. Discussed recommendation algorithms that can be used:
   - Vectorization of the users & posts with programming languages to find cosine similarity: 
        * For each user (0 for languages not followed and 1 for languages followed), 
        * For each posted question (0 if language not in tags and 1 if language in tags)
   - Vectorization of the posts with doc2vec embeddings:
        * Users' vectors can be the average of the vectors of liked posts.
        * Posts' vectors can be calculated by concatenating title and descriptions with doc2vec embeddings.
   - Graph based recommendations using Graph Databases.


### 📌 _Action Items_
1. Created Customer Milestone-1 

## References
- [🔗  pgvector](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html)
- [🔗  TF-IDF ](https://medium.com/@dhanyakrishnan8109/search-with-tf-idf-algorithm-in-information-retrieval-systems-d18e7d1e25c3)
- [🔗  Grahp DB](https://docs.tigergraph.com/graph-ml/3.9/similarity-algorithms/cosine-similarity-of-neighborhoods-batch)