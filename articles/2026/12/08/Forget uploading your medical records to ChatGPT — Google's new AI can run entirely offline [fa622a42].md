---
id: "fa622a42e89f9eab"
title: "Forget uploading your medical records to ChatGPT — Google's new AI can run entirely offline"
url: "https://tomsguide.com/ai/forget-uploading-your-medical-records-to-chatgpt-googles-new-ai-can-run-entirely-offline"
link: "https://tomsguide.com/ai/forget-uploading-your-medical-records-to-chatgpt-googles-new-ai-can-run-entirely-offline"
source: "Tom's Guide"
domain: "tomsguide.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-08T06:15:00Z"
published_date: "2026-12-08"
collected_at: "2026-12-08T13:03:58Z"
authors: ["Amanda Caswell"]
language: "en"
summary: "null"
tags: ["AI"]
orgs: ["Google", "OpenAI", "Anthropic", "Hugging Face"]
topics: ["health & science", "models & research", "search & media", "agents & coding"]
content_source: "fulltext"
word_count: 670
paywalled: false
image: "https://cdn.mos.cms.futurecdn.net/bhMxDLhuGV6NN3Dmp8QUGW-1920-80.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Forget uploading your medical records to ChatGPT — Google's new AI can run entirely offline

Tom's Guide · Amanda Caswell · 2026-12-08

Forget uploading your medical records to ChatGPT — Google's new AI can run entirely offline
A developer created a solution to help keep your medical information safer
Just days after Google released MedGemma 2, developer Ashutosh Shrivastava published a guide to building a tmedical record managemen application that runs entirely offline on a Mac. For those struggling with the idea of uploading their medical records to ChatGPT or even Claude, this might be a compromise worth trying.
Called KinDesk, the application processes blood tests, medical scans and clinical documents, tracks changes in lab results over time and generates printable summaries for doctor appointments.
Built on Gemma 4, MedGemma 2 comes in two variants, a smaller 4B model intended for mobile and edge devices and a 26B mixture-of-experts model with approximately 4 billion active parameters per token.
Both models have been validated at 128,000 tokens of context, making it possible to process extensive patient histories. Google has also expanded support for medical imaging to include mammograms, ultrasound images and electrocardiograms, while the smaller model supports medical audio and dictation transcription.
Building a private medical AI
Shrivastava runs the unquantized 26B model through Ollama, with a FastAPI backend, SQLite database and React 19 interface packaged in a native Swift application weighing less than 2MB, excluding the model and its dependencies.
Each family member has a separate record database, with patient isolation enforced by the backend rather than through instructions given to the model. Password-protected PDFs are decrypted in memory, and the application standardizes 88 common biomarkers and supports exporting records using the HL7 FHIR R4 healthcare interoperability standard.
Shrivastava encountered a problem when combining structured JSON output and tool calling in a single Ollama API request, which resulted in malformed JSON or missing tool calls. He addressed this by separating document extraction from conversations that require tool execution.
Sign up to the Tom's AI Guide weekly newsletter summing up all the biggest AI news you need to know. Plus, analysis from our AI editors and tips on how to use the latest AI tools!
Clinical calculations are handled by deterministic Python functions, while model-generated Python code runs in a macOS sandbox that blocks network access, file writes and access to stored medical records.
Running medical AI on a smartphone
Google estimates that the full-precision 26B model requires approximately 58GB of inference memory, compared with 18GB for the uncompressed smaller model. A mixed-precision build of the smaller model brings that requirement down to approximately 4GB to 5GB, making offline deployment feasible on compatible smartphones and tablets.
The models are available through Ollama, Hugging Face, MLX and llama.cpp, with Google also providing preconverted checkpoints for mobile development through LiteRT-LM.
Final thoughts
Users interested in building their own healthcare applications can access Google's MedGemma documentation and adapt the models for their own workloads.
Google cautions that MedGemma 2 requires independent validation before clinical deployment and is not intended to provide diagnoses or treatment recommendations directly to patients.
KinDesk is similarly intended for record organization and appointment preparation, rather than clinical decision-making. AI is not a substitute for a human doctor.
More from Tom's Guide
Amanda Caswell is the AI Editor at Tom's Guide and one of today’s leading voices in AI and technology. 
A celebrated contributor to various news outlets, her sharp insights and relatable storytelling have earned her a loyal readership. Amanda’s work has been recognized with prestigious honors, including outstanding contribution to media.
Known for her ability to bring clarity to even the most complex topics, Amanda seamlessly blends innovation and creativity, inspiring readers to embrace the power of AI and emerging technologies.
As a certified prompt engineer, she continues to push the boundaries of how humans and AI can work together.
Beyond her journalism career, Amanda is a long-distance runner and mom of three. She lives in New Jersey.
Next Badge:
More Comments/Likes Until Your Next Badge
You must confirm your public display name before commenting
Please logout and then login again, you will then be prompted to enter your display name.
