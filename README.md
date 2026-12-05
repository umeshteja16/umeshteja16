<p align="center">
  <img width="100%" alt="Umesh Teja · Backend engineering and search systems" src="https://capsule-render.vercel.app/api?type=rect&amp;color=0:101827,55:173047,100:164E50&amp;height=180&amp;text=Umesh%20Teja&amp;fontSize=54&amp;fontColor=F0FDFA&amp;fontAlign=50&amp;fontAlignY=45&amp;desc=BACKEND%20ENGINEERING%20%20%2F%20%20SEARCH%20SYSTEMS&amp;descSize=14&amp;descAlignY=70" />
</p>
<p align="center">
  <a href="https://github.com/umeshteja16/project-akasha"><b>Explore AKASHA ↗</b></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/umeshteja16?tab=repositories">All repositories</a>
</p>
`$ whoami`
I'm Umesh, a full-stack developer who likes working on what happens between a request and its response. On AKASHA, that means figuring out which passage in a pile of documents actually answers a question.
	
Building	VetlyHire, a managed recruitment platform, as a freelance engineer at Vishaan Innovations
Learning	Rust, with an interest in systems programming and performance
Background	B.Tech in Computer Science and Engineering (Data Science) · VNR VJIET, Hyderabad
Problem solving	300+ data structures and algorithms problems solved
AKASHA ↗
> *“I know I saved it somewhere, but where?”*
I built AKASHA so I could ask a question about my own files and jump from the answer to the passage it came from. It pairs local-first document search with a Gemini chat that cites its sources.
```mermaid
flowchart TD
    Q(["Your question"]) --> K["Keyword search"]
    Q --> V["Vector search"]
    K --> F["Reciprocal rank fusion"]
    V --> F
    F --> R["Cross-encoder reranking"]
    R --> A(["Answer with citations"])
    classDef endpoint fill:#164e50,stroke:#5eead4,color:#f0fdfa
    class Q,A endpoint
```
Behind the search. BullMQ workers extract text from uploads and use Tesseract OCR for scans. PostgreSQL full-text search finds exact terms, while pgvector finds passages with similar meaning. Rank fusion combines the two result lists, and a cross-encoder scores the strongest candidates against the original question.
Tools I work with
Area	Stack
Languages	TypeScript · Python
Web & APIs	React · Angular · Node.js · Fastify · Express · FastAPI
Data & workers	PostgreSQL · pgvector · MongoDB · Redis · BullMQ
ML & infrastructure	PyTorch · Hugging Face · Gemini API · Docker
<details>
  <summary><b>GitHub activity</b></summary>
  <br />
  <img width="460" alt="GitHub activity for umeshteja16" src="https://github-readme-stats.vercel.app/api?username=umeshteja16&amp;show_icons=true&amp;hide_border=true&amp;bg_color=101827&amp;title_color=5EEAD4&amp;icon_color=5EEAD4&amp;text_color=F0FDFA" />
</details>
