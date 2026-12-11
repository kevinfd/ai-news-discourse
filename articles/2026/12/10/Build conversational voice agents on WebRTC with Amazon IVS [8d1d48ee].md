---
id: "8d1d48ee03e46f29"
title: "Build conversational voice agents on WebRTC with Amazon IVS"
url: "https://aws.amazon.com/blogs/machine-learning/build-conversational-voice-agents-on-webrtc-with-amazon-ivs"
link: "https://aws.amazon.com/blogs/machine-learning/build-conversational-voice-agents-on-webrtc-with-amazon-ivs"
source: "AWS Machine Learning Blog"
domain: "aws.amazon.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-10T21:29:28Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["Charles Duyk"]
language: "en"
summary: "Users judge a conversational voice agent in the first few seconds. If replies lag or arrive in choppy bursts, the conversation stops feeling natural, no matter how capable the model is. WebRTC supports real-time communication over the internet, which makes it a natural fit for voice agents. However, running WebRTC reliably for users around the world is a major infrastructure project. \n Amazon…"
tags: ["Advanced (300)", "Amazon Interactive Video Service", "Announcements"]
orgs: ["Amazon"]
topics: ["agents & coding", "search & media", "models & research"]
content_source: "fulltext"
word_count: 2376
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Build conversational voice agents on WebRTC with Amazon IVS

AWS Machine Learning Blog · Charles Duyk · 2026-12-10

Artificial Intelligence
Build conversational voice agents on WebRTC with Amazon IVS
Users judge a conversational voice agent in the first few seconds. If replies lag or arrive in choppy bursts, the conversation stops feeling natural, no matter how capable the model is. WebRTC supports real-time communication over the internet, which makes it a natural fit for voice agents. However, running WebRTC reliably for users around the world is a major infrastructure project.
Amazon Interactive Video Service (Amazon IVS) Real-Time Streaming manages that WebRTC infrastructure for you and delivers audio with latency as low as 80 milliseconds. With the recently released Amazon IVS Broadcast SDK for Linux, your server-side voice agent can join the same WebRTC session as your users.
In this post, you build a conversational voice agent with Amazon Nova 2.5 Sonic and connect it to a web application using Amazon IVS. The sample has two parts: a web application and a Go service. The Go service bridges Amazon IVS and Nova 2.5 Sonic. It receives the user’s spoken audio, streams it to Nova 2.5 Sonic, and publishes the agent’s spoken reply back to the user. Amazon IVS handles the real-time media transport, so your application can focus on the conversation.
The challenges of building voice agents in the real world
Picture a traveler in a crowded airport terminal, using her airline’s mobile app to ask a voice agent to rebook a canceled flight. Hundreds of other travelers share her cell tower, and her connection loses packets now and then. How quickly the answer reaches her depends less on the model than on how the audio travels. If replies stall, she repeats herself, talks over the agent, or gives up and asks for a human.
WebSockets and WebRTC are the two most common ways to send audio to and from voice agents. Each has its pros and cons:
Over a WebSocket, audio travels on TCP, which delivers every byte in order. This guarantees that media data reaches the recipient. However, when one packet is lost, TCP holds back everything behind it until that packet is resent. A gap of a few milliseconds turns into a stall of at least one full network round trip. After the stall, the held-back audio arrives all at once.
Unless your application adds logic to skip ahead, each stall adds to the delay, and the conversation falls further behind real time. The same delay applies to her voice going the other way. The agent hears late that she has finished speaking, or that she has started talking over it.
Over WebRTC, audio travels on UDP, and each packet plays when it’s due. If a packet is lost, the receiver fills in the short gap and keeps playing, so she hears a brief blip instead of a pause. WebRTC has built-in mechanisms to keep conversations flowing: a jitter buffer smooths out uneven arrival, and the connection adapts its bit rate as the network changes. The conversation stays in real time.
That doesn’t make WebSockets the wrong choice. On stable connections, such as between servers inside AWS, ordered delivery works well. But on the user’s side of the conversation, WebRTC provides the media handling that you’d otherwise need to build yourself: buffering, codec handling, and network adaptation. The protocol also supports real-time latency by default. Running WebRTC reliably for users around the world remains a major infrastructure project. Amazon IVS Real-Time Streaming manages that infrastructure for you.
When to use Amazon IVS Real-Time Streaming
Amazon IVS Real-Time Streaming is managed WebRTC. You create a stage, give each participant a token, and Amazon IVS handles the audio between your users and your agent.
- Fully managed – You don’t deploy, patch, or scale any media infrastructure. You create a stage with a single API call, and Amazon IVS runs the rest.
- Global by default – Amazon IVS ingests each participant’s audio at a location near them and carries it between locations over the AWS global network, using a global data plane. Users get a low-latency connection wherever they are.
- Proven at scale – Amazon IVS is built on the same global network that powers Twitch, so your voice agent runs on infrastructure designed for very large live audiences.
- SDKs for every client – Users join from apps built with the Amazon IVS broadcast SDKs for web, Android, and iOS. Your agent server joins the same stage with the Linux broadcast SDK. Every participant connects the same way, with a token.
- AWS native – You manage Amazon IVS with the same AWS Identity and Access Management (IAM), APIs, and tools as the rest of your AWS workload. For example, built-in recording saves each conversation directly to Amazon Simple Storage Service (Amazon S3). Stage metrics go to Amazon CloudWatch, and participant and stage events go to Amazon EventBridge, where they can start follow-up workflows.
- Room to grow – A stage supports multiple participants, so you can bring a human agent or a supervisor into the conversation later.
Solution overview
The Amazon IVS Real-Time Streaming Linux broadcast SDK extends Amazon IVS to headless server applications. In Amazon IVS, a stage is a resource you create so participants can exchange audio and video in real time. With the Linux broadcast SDK, your agent server joins a stage as a participant, and the SDK handles signaling, connection setup, and audio transport. The SDK is a single native library with a C API, plus a Go package, ivsclient, that wraps it. This sample uses the Go package.
The sample you build connects a user in a web application to a voice agent built with Amazon Nova 2.5 Sonic. It creates a stage that the web application and the Go service each join as a participant. To join, each participant uses a short-lived participant token. The token also sets what the participant can do on the stage: publish to send audio, and subscribe to receive audio from other participants. Amazon IVS moves audio between the browser and the Go service over WebRTC. The Go service then connects to Nova 2.5 Sonic through the Amazon Bedrock InvokeModelWithBidirectionalStream API, a bidirectional HTTP/2 event stream. Each connection uses the transport that fits its network: WebRTC for the user’s changing connection, and an ordered stream for the stable connection inside AWS.
The browser joins the stage with the IVS sample CodePen, which uses the Amazon IVS real-time streaming Web broadcast SDK, to publish the user’s microphone audio to a stage. The agent server, called the bridge, joins the same stage using the Amazon IVS real-time streaming Linux broadcast SDK. When someone joins, the bridge works as follows:
- It subscribes to that participant’s audio through the Linux broadcast SDK.
- It converts the audio into the format expected by Amazon Nova 2.5 Sonic: 
         
  - Decodes and resamples the audio to 24 kHz.
  - Packages it into 32 ms frames.
- It streams the audio to Amazon Nova 2.5 Sonic through the AWS SDK for Go v2.
- Amazon Nova 2.5 Sonic replies with 24 kHz speech, which the bridge places into an IVS AudioSource.
- The browser receives the reply through the same stage.
- When the participant talks over the reply, Amazon Nova 2.5 Sonic signals an interruption and the bridge drops the unplayed audio.
Note: Amazon Bedrock closes a bidirectional stream after 8 minutes, so the Go service opens a new Nova 2.5 Sonic stream for the same participant shortly before that limit.
Handle interruptions cleanly
When a user talks over the agent (barge-in), the sample responds in three places:
- The model detects the interruption – Nova 2.5 Sonic recognizes that the user started speaking and signals the interruption in its output stream.
- The agent stops speaking – The bridge discards model audio it has queued but not yet published to the IVS AudioSource, so the user doesn’t hear stale speech.
- The browser prevents false interruptions – Echo cancellation on the microphone keeps the agent’s voice from the speakers from triggering a false interruption.
Prerequisites
Complete these prerequisites:
- Use an AWS account with permissions for Amazon IVS Real-Time Streaming (ivs:CreateStage, ivs:CreateParticipantToken, ivs:DeleteStage).
- Confirm that Amazon IVS Real-Time Streaming and Amazon Nova 2.5 Sonic are available in the AWS Region that you plan to use.
- Before production use, define controls for responsible AI, including content safety, privacy, human escalation, and monitoring. Amazon Bedrock Guardrails can help apply safeguards consistently.
- Use an Amazon Elastic Compute Cloud (Amazon EC2) instance running Amazon Linux 2023, on x86-64 or ARM64. The Linux broadcast SDK needs glibc 2.34 or later, libcurl 7.68 or later, and a CA certificate bundle. A t3.small or t4g.small is enough for one conversation. 
         
  - Attach an instance role that allows bedrock:InvokeModel on the Nova 2.5 Sonic model. Amazon Bedrock authorizes InvokeModelWithBidirectionalStream under that action.
  - Use a security group with no inbound rules. WebRTC media and the Amazon Bedrock stream are both outbound. Use AWS Systems Manager Session Manager for a shell on the instance.
- Install the AWS Command Line Interface (AWS CLI) where you create the stage and participant tokens, using credentials with the IVS permissions in the first prerequisite.
Build and verify the voice agent
Complete these steps from a terminal on the EC2 instance, except where a step says otherwise. The repository includes the Go bridge, test tools, and setup scripts.
- Clone the sample repository.
- Install the build tools and build the sample. 
         
         The script checks the glibc version and installs Go 1.24 and gcc, because the Linux broadcast SDK calls its native library through cgo. During the build, Go downloads the SDK module, which includes the native library. The script then builds three programs into bridge/bin/: 
  - bridge is the voice agent.
  - nova-check tests Amazon Nova 2.5 Sonic on its own.
- Create the stage. 
         
         The commands create a private temporary directory, TOKEN_DIR, to hold the stage details and, in the next step, the participant tokens. Running the AWS CLI with create-stage creates the stage that the browser and the agent both join.
- Create the participant tokens. 
         
         The agent’s token includes the role=bot attribute. Start the agent before the token expires, and create a fresh token each time you start it. The browser token prints to the terminal and you paste it into the browser in step 7.
- Test Nova 2.5 Sonic. 
         
         Setting the AWS Region tells the agent and nova-check which Region to call Amazon Bedrock in. Running nova-check streams question.wav, a short recording of “What is the capital of France?” included in the repository, to Nova 2.5 Sonic the same way the agent does. It saves the reply to reply.wav. Expect the question and answer as text, the time to first audio, and “PASS” printed to your terminal. If this step fails, check the model ID, model access, IAM permissions, and Region.
- Start the voice agent with its token. 
         
         The agent uses the Linux broadcast SDK to join the stage as a participant, then waits for someone to join. The SDK also writes detailed WebRTC diagnostics to the same output. The grep keeps only the agent’s own log lines, and tee saves everything to the log file. Expect to see “bot joined the Stage”, then “bridge ready; waiting for users to join the Stage.”
- Open the IVS sample CodePen and join the stage. 
         
  - Paste the browser token, allow camera and microphone access, and join.
  - The agent’s log shows “conversation started”, then “receiving user audio”, when it begins listening to you.
- Test the conversation with the agent. 
         
  - Say: “Hi, can you hear me?” Then ask: “What is the capital of France?” Interrupt the agent while it speaks to verify barge-in. Then leave the stage in the CodePen and join again to verify that the agent ends the conversation and picks you up again.
- Review the runtime events. 
         
         Confirm the following: 
  - The logs report the stage connection, the start of the conversation, your audio arriving, and each transcript line.
  - Each reply has a time to first audio line, the time from the Nova 2.5 Sonic transcript of your words to its first audio at the agent.
  - Your interruption appears as a barge-in line, and leaving appears as conversation ended reason=user_left.
  - In the audio stats lines, userBuffersDropped, novaFramesDropped, and playoutPushErrors stay at 0.
Clean up resources
- Stop the agent with Ctrl+C, and leave the stage in the browser.
- Delete the stage.
- Remove the participant tokens and unset the local variables.
- Stop or terminate the EC2 instance if you no longer need it.
The EC2 instance, active stage participants, and Amazon Bedrock model usage can incur charges. For details, refer to Amazon EC2 pricing, Amazon IVS pricing, and Amazon Bedrock pricing.
Where to go from here
You can extend this sample without changing its architecture. For example:
- Mobile apps – This sample uses a web page, but users can join the same stage from iOS or Android apps built with the Amazon IVS broadcast SDKs, without changes to the Go service.
- Human takeover – When a conversation needs a person, a human agent joins the stage and the voice agent stops publishing audio. The customer stays in the same conversation instead of being transferred.
- Supervision and coaching – A supervisor joins with subscribe capability to listen in, or with publish capability to coach the agent.
- Multi-participant conversations – Several users join the same stage and talk with the voice agent together. To support this, update the Go service to handle more than one participant at a time.
Conclusion
Users judge a voice agent by how the conversation feels, and that depends as much on the audio transport as on the model. With Amazon IVS Real-Time Streaming carrying the audio, replies keep arriving in real time on a congested network, and when the traveler talks over the agent, it stops and listens. The Linux broadcast SDK connects your agent server to the same managed, global WebRTC service your users connect to. You can then spend your time on the voice agent instead of the infrastructure behind it.
Start with the Amazon IVS voice agent sample and the Amazon IVS Real-Time Streaming Linux Broadcast SDK documentation.
