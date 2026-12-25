<h1 align="center">Hi, I'm Enes Caglar!</h1>
<p align="center"><b>Data & AI/ML Engineer</b> · M.Sc. Information Engineering student at TUM (Heilbronn) · B.Sc. Computer Science & Engineering, Sabanci University</p>
<p align="center">
  <a href="https://enescaglar.com">enescaglar.com</a> ·
  <a href="https://linkedin.com/in/enescaglarr">LinkedIn</a> ·
  <a href="mailto:mail.enes.caglar@gmail.com">mail.enes.caglar@gmail.com</a>
</p>
<br/>

I like understanding systems end-to-end: from the data pipeline that feeds a model to the kernel that runs it on the edge.

### Featured

- [**robust-table-ocr**](https://github.com/enescaglarr/robust-table-ocr): reads scanned, faxed and photographed financial tables, offline and on CPU only; challenge score 0.957 on 100 unseen generated tables against 0.301 for plain Tesseract, and TEDS 0.844 on the hidden test set at CF Hackathon 2026 (team entry, the parsing pipeline is my work)
- [**wealth-management-text-to-sql**](https://github.com/enescaglarr/wealth-management-text-to-sql): two ways to turn questions into SQL over a warehouse with synthetic data; on the 26 test questions the documentation does not route, 26 right with RAG grounding and 23 zero-shot, with a read-only SQL guard
- [**mobilenet-edge-deployment**](https://github.com/enescaglarr/mobilenet-edge-deployment): group graduation project; TensorRT FP16 runs MobileNetV2 at 0.30 ms per image against 0.37 ms in FP32 (A100, batch 1), plus my hand-written FP16 CUDA kernels
- [**glass-box-rag**](https://github.com/enescaglarr/glass-box-rag): RAG support assistant that shows its retrieval scores, the exact prompt and its confidence, with a repeatable eval suite (Gemini + FAISS + Streamlit)

### More

- [**inbox-triage**](https://github.com/enescaglarr/inbox-triage): serverless Gmail agent on AWS Lambda that sorts threads, labels them and drafts replies; an eval on 23 hand-labelled emails found a prompt defect (18 to 22 correct with Gemini)
- [**machine-generated-code-detector**](https://github.com/enescaglarr/machine-generated-code-detector): SemEval-2026 Task 13 in a team of five; my ModernBERT scored 0.997 validation F1 and collapsed on the hidden test set, with an honest analysis of why
- [**turkish-hmm-pos-tagger**](https://github.com/enescaglarr/turkish-hmm-pos-tagger): HMM + Viterbi from scratch on a Turkish treebank; 92.8% accuracy with 14 tags against an 86.9% most-frequent-tag baseline
- [**ethics-risk-agent**](https://github.com/enescaglarr/ethics-risk-agent): explainable risk prioritizer with a rule engine, policy RAG and Streamlit; my own later rebuild of the idea behind our 1st place at the SOCAR Türkiye x AWS AI Mini Bootcamp (team of four)
- [**multi-agent-personal-assistant**](https://github.com/enescaglarr/multi-agent-personal-assistant): AutoGen SelectorGroupChat routing Gmail, Calendar, weather and search to specialized agents
- [**movie-knowledge-graph-rag**](https://github.com/enescaglarr/movie-knowledge-graph-rag): knowledge-graph RAG on Neo4j + Gemini with Cypher fixes driven by failure testing
- [**document-type-classifier**](https://github.com/enescaglarr/document-type-classifier): 5-class ID document classifier, from-scratch CNN to fine-tuned MobileNetV2 at 97.5%
- [**resume-jd-scorer**](https://github.com/enescaglarr/resume-jd-scorer): Gemini embeddings + Groq for resume-to-JD matching, Streamlit + PDF report

Write-ups and interactive demos for the four featured projects and the first four below them: [enescaglar.com](https://enescaglar.com)

### Stack

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=mysql&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white" alt="PySpark"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/Microsoft_Fabric-0078D4?style=flat&logo=microsoft&logoColor=white" alt="Microsoft Fabric"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" alt="LangChain"/>
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white" alt="CUDA"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker"/>
</p>
