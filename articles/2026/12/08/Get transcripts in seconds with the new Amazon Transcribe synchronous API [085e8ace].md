---
id: "085e8ace2e031dac"
title: "Get transcripts in seconds with the new Amazon Transcribe synchronous API"
url: "https://aws.amazon.com/blogs/machine-learning/get-transcripts-in-seconds-with-the-new-amazon-transcribe-synchronous-api"
link: "https://aws.amazon.com/blogs/machine-learning/get-transcripts-in-seconds-with-the-new-amazon-transcribe-synchronous-api"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-08T21:31:51Z"
published_date: "2026-12-08"
collected_at: "2026-12-09T13:04:33Z"
authors: ["Mallik Panchumarthy"]
language: "en"
summary: "Before November 20, 2026, you had two options for transcription of recorded audio with Amazon Transcribe service. Batch transcription is built for throughput: you upload audio to Amazon Simple Storage Service (Amazon S3) , start a transcription job, and poll for completion or wait for a notification. Streaming transcription is built for live audio: you open a persistent connection and send audio…"
tags: ["Amazon Transcribe", "Announcements", "Intermediate (200)"]
orgs: ["Amazon"]
topics: ["jobs & society", "agents & coding"]
content_source: "fulltext"
word_count: 1009
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Get transcripts in seconds with the new Amazon Transcribe synchronous API

AWS Machine Learning Blog · Mallik Panchumarthy · 2026-12-08

Artificial Intelligence
Get transcripts in seconds with the new Amazon Transcribe synchronous API
Before November 20, 2026, you had two options for transcription of recorded audio with Amazon Transcribe service. Batch transcription is built for throughput: you upload audio to Amazon Simple Storage Service (Amazon S3), start a transcription job, and poll for completion or wait for a notification. Streaming transcription is built for live audio: you open a persistent connection and send audio in chunks as it’s captured.
On November 20, 2026 we introduced the Amazon Transcribe synchronous API, TranscribeAudio. There’s no job to start, no status to poll, and no connection to keep open. You get transcripts back in a single response using the same transcription engine as Amazon Transcribe batch transcription, along with the Amazon Transcribe features you already use. The synchronous API fills the gap between the batch and stream for interactive applications that already have the whole file.
With the new Amazon Transcribe synchronous API, you send a complete audio file in one request and get the full transcript back in a single response within seconds. Many speech applications work with audio that’s already recorded: a voicemail, a recorded support call, a video clip, or a voice note a user just uploaded. These applications need the transcript right away, while the user is still waiting.
In this post, we show when to use the synchronous API, what it supports, and how to make your first request. We also show how to move an existing batch workload to it.
When to use synchronous, batch, or streaming
Choose the API based on how your audio arrives and how quickly you need the result:
The synchronous API is a good fit for interactive experiences, such as:
- Voice assistants and conversational applications that convert a recorded user turn into text before processing.
- Agent-assist tools that transcribe a call segment on demand.
- Clip transcription in media, collaboration, and productivity applications.
- Voicemail and voice notes that users expect to read as soon as they finish recording.
For voice applications, use the synchronous API when you capture the complete user turn before you process it, as in push-to-talk, voice notes, and turn-based assistants. Use streaming transcription when the agent must react while the user is still speaking, such as barge-in or full-duplex conversations.
What the synchronous API supports
The synchronous API supports these Amazon Transcribe features in a single request and response:
The synchronous API gives you a full transcript with word-level timestamps, smart formatting, language selection or identification, speaker diarization, channel identification, custom vocabulary, vocabulary filtering, and PII redaction, all in one request. Because you can send custom vocabularies and vocabulary filters with the request, you don’t need a separate setup step before your first call.
Supported audio and limits
The synchronous API accepts audio up to 1 hour. For longer audio, or for bulk processing, use batch transcription. For best accuracy, use lossless formats such as FLAC or 16-bit PCM WAV where you can.
Prerequisites
To follow the examples in this post, you need:
- An AWS account with AWS Identity and Access Management (IAM) permission for transcribe:TranscribeAudio.
- Amazon S3 permissions for S3 input or output: s3:GetObject on the audio object and s3:PutObject on the output location.
- An AWS SDK or AWS Command Line Interface (AWS CLI) version that includes TranscribeAudio.
Make your first request
The following Python example transcribes a two-speaker call recording and prints it turn by turn with speaker labels:
The response includes the full transcript, word-level timing, and speaker labels, along with metadata such as the audio format, sample rate, and number of speakers:
To transcribe audio that’s already in Amazon S3, replace MediaBytes with MediaFileUri. This is also the most direct option from the AWS CLI:
The same request with the AWS SDK for JavaScript v3:
To redact PII, add the redaction settings to the same request. The redacted transcript is returned in RedactedResults.
Moving from batch transcription
If you already use batch transcription for shorter audio, such as voicemails and recordings under 15 minutes, and want results faster, move to the synchronous API. Most of your request settings carry over. The main difference is that you no longer manage a job:
For longer audio, bulk processing of many files, and workloads where you don’t need an immediate result, stay with batch transcription.
Things to know
- Quotas: For default request quotas and how to request an increase, see Amazon Transcribe endpoints and quotas.
- Timeouts and retries: Requests for long audio take longer to complete. Set your client timeout above the expected processing time, and retry throttling errors with exponential backoff. The AWS SDKs do this by default.
- PII redaction Regions: PII redaction is available in every launch Region except South America (São Paulo).
- Data privacy: By default, Amazon Transcribe can use content it processes to improve the service. You can opt out with an AWS Organizations opt-out policy. For details, see Opting out of using your data.
Availability and pricing
The Amazon Transcribe synchronous API is available in these AWS Regions: US East (N. Virginia), US East (Ohio), US West (Oregon), Asia Pacific (Mumbai), Asia Pacific (Seoul), Asia Pacific (Singapore), Asia Pacific (Sydney), Asia Pacific (Tokyo), Canada (Central), Europe (Frankfurt), Europe (Ireland), Europe (London), and South America (São Paulo).
For the full list of supported languages and locales, see Supported languages and language-specific features in the Amazon Transcribe Developer Guide.
Pricing is $0.0070 per minute of audio, billed per second. For details, see Amazon Transcribe pricing.
Clean up
The examples in this post don’t create persistent resources. If you uploaded sample audio to Amazon S3 or wrote transcripts to an S3 output location, delete those objects to avoid ongoing storage charges.
Conclusion
The Amazon Transcribe synchronous API returns a complete transcript in a single request and response, with the Amazon Transcribe features you already use. Use it for voicemail, recorded calls, clips, and turn-based voice applications, and keep streaming for live audio and batch for long files and bulk work.
To get started, see:
