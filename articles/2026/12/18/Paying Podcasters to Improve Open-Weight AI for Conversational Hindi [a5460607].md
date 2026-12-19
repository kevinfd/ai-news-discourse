---
id: "a54606072b9a3a7e"
title: "Paying Podcasters to Improve Open-Weight AI for Conversational Hindi"
url: "https://zencastr.com/blog/paying-podcasters-to-improve-conversational-hindi"
link: "https://zencastr.com/blog/paying-podcasters-to-improve-conversational-hindi"
source: "Zencastr"
domain: "zencastr.com"
source_type: "community"
collector: "hackernews"
date: "2026-12-18T18:10:15Z"
published_date: "2026-12-18"
collected_at: "2026-12-19T13:03:05Z"
authors: ["onel"]
language: "en"
summary: "Zencastr Research\nHow Zencastr fine-tuned NVIDIA's Nemotron 3.5 ASR on Hindi conversations from paid podcasters, creating the state-of-the-art open-weight streaming Hindi model.\nToday, Zencastr has released a measurably improved version of NVIDIA's open-weight Nemotron 3.5 ASR streaming model[1] for Hindi, fine-tuned with conversations from our podcasting platform. Our model improves word error…"
tags: []
orgs: ["Nvidia", "Hugging Face"]
topics: ["models & research", "jobs & society", "chips & infrastructure", "products & launches"]
content_source: "fulltext"
word_count: 1138
paywalled: false
image: null
discussion_url: "https://news.ycombinator.com/item?id=50955073"
score: 20
comments: 0
community: "Hacker News"
---

# Paying Podcasters to Improve Open-Weight AI for Conversational Hindi

Zencastr · onel · 2026-12-18

Zencastr Research
How Zencastr fine-tuned NVIDIA's Nemotron 3.5 ASR on Hindi conversations from paid podcasters, creating the state-of-the-art open-weight streaming Hindi model.
Today, Zencastr has released a measurably improved version of NVIDIA's open-weight Nemotron 3.5 ASR streaming model[1] for Hindi, fine-tuned with conversations from our podcasting platform. Our model improves word error rate on conversational Hindi from 12.44% to 7.42%, positioning our model as the state-of-the-art open-weight streaming model for Hindi speech. As a member of the NVIDIA Inception program for start-ups since 2020, we're proud to give back to the open-model community we build on.
The model is open-weight and available for anyone to download on Hugging Face here.
Why did we do this? This initiative began when we saw that our product wasn’t serving Hindi-speaking podcasters well. We found that the underlying models powering our creator tools were struggling to accurately transcribe Hindi-language podcasts, leading to limitations for Hindi-speaking creators interacting with Zencastr’s automatic editing and clipping features.
Instead of scaling our compute or model size, we tapped into our most valuable resource: our podcasters. Their real conversations powered this training. And most importantly, the creators who contributed to the training data set were compensated for their contribution through our Creator+ India program.
At Zencastr, we’re creator-first technologists who build for podcasters. For over a decade, we’ve translated new tech into tools and monetization opportunities for our creators. This marks an exciting next chapter for us: finding new ways for creators to improve the AI that supports their workflows, and creating new monetization opportunities for podcasters in the process.
NVIDIA's release of nemotron-3.5-asr-streaming-0.6b in June was an exciting step forward for open-weight multilingual transcription. To adapt this efficient base model to Hindi, we collected 32,843 hours of speech across 37.84 million utterances from 3,113 speakers from our paid Creator+ India podcasting program. We then ran iterative student training on this pool, using a larger teacher model as an agreement filter on the student's own transcripts.
For each utterance, we compute a teacher transcript using Indic-Transcribe-core[2] and a set of candidate student transcripts using NVIDIA's Nemotron 3.5 ASR. We retain utterances where the student label is an exact match with the teacher label after basic Devenagari normalization. Student transcripts that pass this agreement filtering are then used as the target transcript for that training utterance. Using student labels helps keep the fine-tuning tethered to the base model’s existing distribution. This student-teacher agreement process yields a set of refined utterances that we then use to begin a training round.
What makes this process iterative is that after the training round completes, we compute new student transcripts using the fine-tuned checkpoint. We repeat the selection process with these updated student labels and kick off another training round, initialized from the base model. This process slowly grows the pool of training samples, improving validation set performance on each round. We stop iterating once successive rounds no longer produce meaningful gains. This plateau reflects the limits of the model's parameter count, the teacher's performance, and our data pool; in theory more parameters, a stronger teacher, or more data could improve the base model even further.
The results speak for themselves: on Voice Arena’s public Hindi test set, we reduce the orthographically informed Word Error Rate (OI-WER)[3] of NVIDIA’s Nemotron 3.5 ASR from 12.44% to 7.42%, a 40% relative reduction. Our approach eclipses the performance of IndicConformer, the best prior open-weight model of comparable size (600M parameters). Further, we observe similar gains on other conversational and scripted test sets, including IndicVoices, Vaani, and an internal Zencastr test set.
Further technical details can be found on our Hugging Face release page.
We acknowledge that Hindi is only one of the many languages of India, and we hope to expand this work to enable creators in other speech communities in the future.
The impact of these improvements goes far beyond Zencastr’s creator tools. For hundreds of millions of Hindi-speakers (dubbed the “non-typing majority”), voice is the primary interface for engaging with the internet. Improving Nemotron in Hindi means improving accessibility for Hindi speakers to any technology built with the model. That is why it was so important for us to fine-tune an open-weight model anyone can build with.
Open weights matter for creators, too. Improving an open model means the opportunity to improve any tool creators use. We deliberately improved a model small enough to run on a creator’s own device, so creators who want to run their workflows locally can have that option. And it means the work these podcasters contributed to belongs to everyone. That's the spirit of podcasting, a medium that has always run on an open protocol: RSS. That openness, in both culture and infrastructure, is a big part of why podcasting has stayed so independent and creator-driven.
Zencastr is in a unique position to build a bridge between the speech models that power our podcasting tools and the creators whose conversations can meaningfully improve those models. This release is a first step, and we see really exciting opportunities for podcasters in all languages. In this next chapter, we're guided by two simple principles:
- Compensation: when podcasters' work contributes to AI, they should be compensated.
- Choice: if they don't want their work to contribute to AI, it won't.
Creators aren't a monolith, so we don't treat them like one. For podcasters who'd rather their work not train AI, we offer an old deal: pay a subscription for your software, and your recordings stay out of AI training.
For everyone else, we're offering a new deal – one that supports creators while they put in their 10,000 hours. They get the exact same tools the pros use, on the most generous free plan in podcasting. And through programs like Creator+ India that we're piloting now, they can get paid not for their audience size, but for their time and passion. On Zencastr, creators and AI make each other better.
We're in the early innings of AI, and we don't yet know every way creators will get paid in this new world. But that future is being written now, and we’re committed to representing creators at the table. We've paid podcasters more than $1 million, and we're on track to 10x that number in the next 12 months thanks to new programs at the intersection of creativity and AI. We’re excited to share them with you soon, so stay tuned.
If you're building open-source models and need one fine-tuned, reach out to us at research@zencastr.com.
[1] NVIDIA. Nemotron 3.5 ASR Streaming 0.6B. Model release, Hugging Face. https://huggingface.co/NVIDIA/nemotron-3.5-asr-streaming-0.6b
[2] Bodhan AI and AI4Bharat. Indic-Transcribe-core. Model release, Hugging Face. https://huggingface.co/bodhan-ai/indic-transcribe-core
[3] Kaushal Santosh Bhogale, Tahir Javed, Greeshma Susan John, Dhruv Rathi, Akshayasree Padmanaban, Niharika Parasa, and Mitesh M. Khapra. 2026. Towards Orthographically-Informed Evaluation of Speech Recognition Systems for Indian Languages. arXiv:2603.00941. https://arxiv.org/abs/2603.00941
