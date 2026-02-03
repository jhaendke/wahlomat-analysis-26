## Voting Advice Applications and Party Self-Assessment: A Critique of the German Wahl-O-Mat

Course: Advanced Computational Methods<br />
Lectured by Dominic Lammert, Ph.D @ Technical University of Munich

### Can we trust voting advice applications (VAAs) that base their recommendations on parties' self-assessment?
The [Wahl-O-Mat](https://www.wahl-o-mat.de/) (WoM) has been criticized for over- and underrepresenting certain positions by multiple parties, researchers, and media. Nontheless, it remains highly popular, especially among young people, before elections in Germany. 

A recent study by [Monzel et al. (2025)](https://doi.org/10.1057/s41599-025-04841-9)[^1] questions the issue-centric assumptions on voting behavior which underpin traditional VAAs like the WoM. They find that a considerable amount of variance in individual voting decisions must be attributed to latent factors such as political ideology. 

We analyze how much of this ideological component - approximated by the content of a party's election manifesto - is reflected in its individual WoM statements (i.e., "justifications" for its positioning). Uncovering a mismatch between the numerical self-assessment and the qualitative statement may give us an idea of how reliable the VAA's recommendations, are with respect to a party's true intentions.

We use expert-coded party manifestos from the [Manifesto Project](https://manifestoproject.wzb.eu/)[^2] and machine-readable WoM data provided by Felix Bolte[^3].

### 1. RQ 1: How closely do WoM statements align with party manifestos across federal elections?

We measure the degree of the match between a party's election manifesto and each of their WoM statements. This is done by calculating the similarity between embeddings of the WoM statements and manifesto sections using a pre-trained language model (``paraphrase-multilingual-MiniLM-L12-v2``)[^4] [^5]. We receive a **smilarity score**. Thereby, we answer whether a party delibirately misrepresents its own "true" stance. Additionally, we can spot trends over time and parties.

### 2. RQ 2a: Do parties use innocuous language to relativize their positions?

We construct an **extremism score** for all WoM party statements using a language model (Llama 8B). We compare the score against the occurence of a fixed list of "hedge words" that might be used to relativize a party's statement. We receive a **correlation score**.

### 3. RQ 2b: Do parties misrepresent the degree of extremism of their positions?

We measure the degrees of extremism of a party's statements and compare them to the party's numerical positionings. We receive a **correlation score**. Hypothetically, disproportional use of a *neutral* positioning could be used strategically to "hack" the recommender algorithm. Alternatively, parties might also exaggerate their position and indicate polarized positionings more often than their statements would suggest. 


2026 | Benedikt Igl, Jannis Haendke, Tim Würfl<br />
*Like our work? Drop us a message & let's chat about the next data project!*

---

[^1] Monzel, M., Grünhage, T., & Reuter, M. (2025). Is issue voting solely based on issues? Latent factors of political ideology in response patterns of voting advice applications. Humanities and Social Sciences Communications, 12(1), 522. [https://doi.org/10.1057/s41599-025-04841-9](https://doi.org/10.1057/s41599-025-04841-9)

[^2] Lehmann, Pola / Franzmann, Simon / Al-Gaddooa, Denise / Burst, Tobias / Ivanusch, Christoph / Regel, Sven / Riethmüller, Felicia / Volkens, Andrea / Weßels, Bernhard / Zehnter, Lisa (2025): The Manifesto Data Collection. Manifesto Project (MRG/CMP/MARPOR). Version 2025a. Berlin: Wissenschaftszentrum Berlin für Sozialforschung (WZB) / Göttingen: Institut für Demokratieforschung (IfDem). [https://doi.org/10.25522/manifesto.mpds.2025a](https://doi.org/10.25522/manifesto.mpds.2025a)

[^3] Bolte, F. (2025). qual-o-mat-data. JSON data from Wahl-O-Mat (Version 9a3a210) [Dataset]. GitHub. [https://github.com/gockelhahn/qual-o-mat-data](https://github.com/gockelhahn/qual-o-mat-data)

[^4] Reimers, N., & Gurevych, I. (2019). Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks (Version 1). arXiv. [https://doi.org/10.48550/arxiv.1908.10084](https://doi.org/10.48550/arxiv.1908.10084)

[^5] Reimers, N., & Gurevych, I. (2020). Making Monolingual Sentence Embeddings Multilingual using Knowledge Distillation (Version 2). arXiv. [https://doi.org/10.48550/arxiv.2004.09813](https://doi.org/10.48550/arxiv.2004.09813)
