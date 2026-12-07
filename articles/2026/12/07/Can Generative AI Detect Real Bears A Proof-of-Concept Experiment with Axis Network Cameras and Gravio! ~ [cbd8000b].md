---
id: "cbd8000bb840b54b"
title: "Can Generative AI Detect Real Bears? A Proof-of-Concept Experiment with Axis Network Cameras and Gravio! ~ Verification at Okuhida Bear Park! The Expanding Possibilities of ..."
url: "https://note.com/asteria_gravio/n/nc853c1f63d00?hl=en"
link: "https://note.com/asteria_gravio/n/nc853c1f63d00?hl=en"
source: "note"
domain: "note.com"
source_type: "mainstream_news"
collector: "bingnews"
date: "2026-12-07T00:08:00Z"
published_date: "2026-12-07"
collected_at: "2026-12-07T13:04:59Z"
authors: ["AI", "IoTデータ連携サービス「Gravio グラビオ」（アステリア株式会社"]
language: "en"
summary: "In recent years, the appearance of bears in areas where people live and work, such as residential neighborhoods, schools, and factories, has become a safety management issue. We want to quickly detect ..."
tags: []
orgs: ["Nvidia", "Google"]
topics: ["chips & infrastructure", "models & research", "safety & ethics", "jobs & society"]
content_source: "fulltext"
word_count: 3118
paywalled: false
image: "http://www.bing.com/th?id=ONUT.QhPGfiufZoMhlu53keKWGA&pid=News"
discussion_url: null
score: null
comments: null
community: null
---

# Can Generative AI Detect Real Bears? A Proof-of-Concept Experiment with Axis Network Cameras and Gravio! ~ Verification at Okuhida Bear Park! The Expanding Possibilities of ...

note · AI, IoTデータ連携サービス「Gravio グラビオ」（アステリア株式会社 · 2026-12-07

Can Generative AI Detect Real Bears? A Proof-of-Concept Experiment with Axis Network Cameras and Gravio! ~ Verification at Okuhida Bear Park! The Expanding Possibilities of Video Utilization with Local Generative AI (VLM) ~
In recent years, the appearance of bears in areas where people live and work, such as residential neighborhoods, schools, and factories, has become a safety management issue.
- We want to quickly detect when a bear has entered the premises.
- It is difficult for people to continuously monitor surveillance camera footage.
- When a bear is detected, we want to automatically notify relevant personnel along with the surrounding situation.
One option for addressing these challenges is a combination of network cameras and generative AI that understands images.
On the other hand, surveillance camera footage may capture people's faces, so it is necessary to consider privacy and the cloud usage costs associated with continuous AI video analysis. Against this backdrop, there is growing interest in local generative AI that analyzes camera footage on-site without sending it to the cloud.
In October 2026, in collaboration with Axis Communications K.K., we conducted a bear detection proof-of-concept experiment at Okuhida Bear Park in Takayama City, Gifu Prefecture.
By combining Axis network cameras, our AI/IoT data integration service Gravio, and local generative AI, we verified bear detection, situational awareness, and notification using actual Japanese black bears.
What we confirmed in this proof-of-concept experiment
- Recognized actual Japanese black bears.
- Described not only the presence of bears but also the surrounding situation in text.
- Recognized bears at a distance of approximately 28 meters.
- Analyzed 1,582 images on-site in about one hour using local generative AI.
In this article, we will introduce the mechanisms and verification results of the proof-of-concept experiment, the challenges toward practical application, and the possibilities for new video utilization using generative AI in companies and local governments.
[1] Taking on the challenge of bear detection with Generative AI x Gravio! From "watching" to "understanding" camera footage
Network cameras are used for various purposes such as security and facility management. With the evolution of generative AI, efforts are expanding beyond just capturing and recording video to understanding on-site situations and utilizing that information for business operations.
Generative AI that understands images is called "VLM (Vision Language Model)." 
The feature of VLM is that it can not only recognize what is in an image, but also read the state of the subject and the surrounding situation and explain it in words.
For example, in bear detection, the following information can be obtained by analyzing camera images with VLM:
- Whether a bear is visible.
- Whether there are multiple bears.
- Where the bear is located.
- Whether the bear is walking or resting.
Furthermore, by combining it with Gravio, you can set instructions for the AI according to the application and automate notifications, recording, and visualization based on the judgment results.
The feature of this mechanism is that it does not end with just analyzing camera footage with AI, but converts it into information that can be utilized for on-site operations.
[2] Verification with actual Japanese black bears at Okuhida Bear Park! Proof-of-concept experiment in an outdoor environment with rocky areas and elevation differences
There are 33 Asian black bears kept in the verification area, and we conducted the verification in an outdoor environment with rocky areas, watersides, and elevation differences. 
Bears in the distance appear small and may blend into rocky areas or shadows. Also, how they appear on camera changes depending on the bear's orientation and posture. 
We verified how well generative AI can recognize actual bears in such a unique outdoor environment.
- Installing network cameras on-site
We installed network cameras facing the breeding area and captured wide-angle footage of the entire area and zoomed-in footage of specific areas. 
We also checked how differences in the shooting range and the way the bears appear affect the AI's recognition results.
- Overview of the proof-of-concept experiment
\[\begin{array}{|l|l|} \hline \rule{0pt}{2.4em}\textbf{\scriptsize{Item}} & \textbf{\scriptsize{Details}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Date of implementation}} & \text{\scriptsize{Tuesday, October 27, 2026}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Location}} & \text{\scriptsize{Okuhida Bear Park (Takayama City, Gifu Prefecture)}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Verification subject}} & \text{\scriptsize{Asian black bear (33 bears in the verification area)}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Network camera}} & \text{\scriptsize{AXIS P1487-LE Bullet Camera}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{AI/IoT data integration service}} & \text{\scriptsize{Gravio}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{AI execution environment (hardware)}} & \begin{array}{l} \text{\scriptsize{Lenovo ThinkStation PGX}} \cr \text{\scriptsize{(Equipped with NVIDIA GB10 Grace Blackwell /}} \cr \text{\scriptsize{128GB unified memory)}} \end{array} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Generative AI model (VLM)}} & \begin{array}{l} \text{\scriptsize{Google Gemma 4 26B A4B}} \cr \text{\scriptsize{(NVIDIA NVFP4 quantized version)}} \end{array} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Inference engine}} & \text{\scriptsize{vLLM (local execution)}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Image resolution used for AI analysis}} & \text{\scriptsize{Full HD (1,920×1,080 pixels)}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{System uptime}} & \text{\scriptsize{Approx. 63 minutes}} \cr \hline \end{array}\]
*Model used: nvidia/Gemma-4-26B-A4B-NVFP4
*This proof-of-concept experiment was not intended for wild bear sightings, but was conducted in the controlled breeding environment of Okuhida Bear Park.
[3] Camera image quality that supports AI image recognition
In image recognition using generative AI, not only the performance of the AI itself, but also the clarity, resolution, and brightness of the source images are important. 
In an outdoor environment like this, how clearly the camera can capture bears in the distance or in the shadows of rocks affects the AI's recognition results. 
The outdoor-ready network camera used this time, the "AXIS P1487-LE Bullet Camera," is equipped with Axis's proprietary 9th-generation chip, "ARTPEC-9." It supports advanced image processing and on-camera AI processing. 
It also features technology to obtain high-quality images in various shooting environments.
- High-resolution shooting to capture distant objects and fine details (approx. 5 megapixels)
- Technology to capture colors and details even in dimly lit environments (Lightfinder 2.0)
- Technology to capture details even in places with high contrast, such as between sun and shade (Forensic WDR)
- Technology to obtain images even in total darkness using infrared illumination (OptimizedIR)
These proprietary Axis video technologies support the acquisition of high-quality image data for the generative AI to understand the characteristics of the subject and the surrounding situation. 
Product details: AXIS P1487-LE Bullet Camera
[4] AI analysis on-site without sending camera images to the cloud. Connecting cameras and local generative AI with Gravio
In this proof-of-concept experiment, images obtained from the network camera were analyzed by the generative AI "Google Gemma 4" running on an AI-dedicated PC installed on-site. 
Gravio plays the role of connecting a series of processes, such as acquiring images from the camera, coordinating with the generative AI, and notifying, recording, and visualizing based on the judgment results. 
■STEP 1: Capture
Capture the scene with a network camera and obtain images at regular intervals. 
■STEP 2: Understand with AI
Pass the images and instructions to the generative AI via Gravio to determine the presence of bears and the surrounding situation. 
■STEP 3: Notify
Notify relevant parties of necessary information based on the AI's judgment results. 
■STEP 4: Record and utilize
Record and visualize the judgment results to use for later confirmation, understanding occurrence trends, and considering countermeasures.
With Gravio, you can set what you want the generative AI to check using Japanese instructions. You can also change notification conditions based on judgment results to suit on-site applications. 
For example, in a general safety monitoring system, you can build a mechanism that links with chat notifications or warning light activation.
- Local generative AI that can be used even for camera footage that cannot be taken outside the company
In this proof-of-concept experiment, we analyzed the captured bear images on an AI-dedicated PC installed on-site without sending them to an external cloud AI.
This mechanism also has advantages for deployment to local governments and companies.
For example, since surveillance cameras in urban areas or factories may capture human faces, vehicles, or internal facility equipment, it can be difficult to send footage externally from the perspective of privacy and information security.
Even in such environments, local generative AI becomes a powerful option for utilizing camera footage with AI.
Furthermore, if the configuration allows image analysis and recording of results to be completed on-site, even if an internet line failure occurs, these processes can continue as long as the on-site equipment and network are operating normally.
[5] How well could generative AI recognize actual bears?
- Verification Result 1: Recognizing the presence of multiple bears
We verified this under two shooting conditions: wide-angle footage and zoomed-in footage.
In the wide-angle footage showing multiple bears, out of 490 image analyses, it determined that a bear was present in 99.8% of cases.
Also, in the zoomed-in footage, we confirmed recognition in scenes where one bear was walking or where it was at the water's edge.
* 99.8% is the rate at which the AI determined a bear was present under these wide-angle shooting conditions, and it does not indicate detection accuracy in urban areas or recognition accuracy for individual bears.
- Verification Result 2: Describing not just the presence of bears, but also the surrounding situation
In this verification, we confirmed cases where it could not only recognize that a bear was present, but also describe the situation, such as a bear resting on rocks, the presence of multiple bears, or the state of facilities like a zoo in text.
By adding descriptions of where the bear is and what the situation is to the information that "a bear has been detected," it helps stakeholders who receive the notification grasp the situation on-site and consider subsequent responses. 
Being able to read not just the presence or absence of an object, but also the surrounding situation and explain it in words is a unique feature of generative AI that understands images.
- Verification Result 3: Recognizing bears at a distance of approximately 28m
In this proof-of-concept experiment, we confirmed cases of recognizing bears at a point approximately 28m away from the camera.
Also, while there were cases where it could recognize bears that appeared small within the overall image, a tendency was observed where recognition became more difficult the smaller they appeared.
\[\begin{array}{|l|l|} \hline \rule{0pt}{2.7em} \textbf{\scriptsize{Size of bear in image (width)}} & \textbf{\scriptsize{Trend of recognition results}} \cr \hline \rule{0pt}{2.7em} \text{\scriptsize{Approx. 60 pixels or more}} & \text{\scriptsize{Relatively stable and easy to recognize}} \cr \hline \rule{0pt}{2.7em} \text{\scriptsize{Approx. 45-60 pixels}} & \text{\scriptsize{Cases of successful recognition confirmed}} \cr \hline \rule{0pt}{2.7em} \text{\scriptsize{Approx. 35-40 pixels}} & \text{\scriptsize{Instances of recognition even for small individuals}} \cr \hline \end{array}\]
From these results, it became clear that not only the performance of the AI, but also the camera installation position, shooting range, and how large the target object appears in the image are important.
This is a point to consider when performing video analysis using AI in factories and facilities, not limited to bear detection.
* Distance and pixel counts are reference values estimated and approximated from the Full HD verification images used this time, and do not guarantee detectable distance or performance.
- Verification Result 4: Recognizing bears even in dark images
We confirmed cases of recognizing the presence of bears even in images where the brightness was lowered to simulate nighttime shooting environments.
Moving forward, verification using actual nighttime environments and images from thermal cameras that capture heat emitted by objects will also be an important theme.
*This proof-of-concept experiment was conducted during the day, and detection performance in actual nighttime environments has not been verified.
[6] 1,582 items analyzed in about 1 hour! Confirming the processing performance of local generative AI
To detect bear sightings quickly, not only is AI recognition accuracy important, but also the speed of analysis and continuous operation.
In this proof-of-concept experiment, images obtained from one network camera were analyzed over approximately one hour.
- Main verification results of this experiment
\[\begin{array}{|l|l|} \hline \rule{0pt}{2.4em}\textbf{\scriptsize{Verification Item}} & \textbf{\scriptsize{Result}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{System Uptime}} & \text{\scriptsize{Approx. 63 min}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Number of Images Analyzed}} & \text{\scriptsize{1,582}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{System Processing Errors}} & \text{\scriptsize{0}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{AI Image Analysis Time}} & \text{\scriptsize{Approx. 0.75 sec (median)}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{From Capture to Result Save}} & \text{\scriptsize{Approx. 3.1 sec (median)}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Time for 95\% of processing to complete}} & \text{\scriptsize{Within approx. 6.5 sec}} \cr \hline \rule{0pt}{2.4em}\text{\scriptsize{Time for 99\% of processing to complete}} & \text{\scriptsize{Within approx. 8.1 sec}} \cr \hline \end{array}\]
Half of the processing tasks were completed within approximately 3.1 seconds from capture to saving the analysis result. 
Also, in this verification using one camera, we confirmed stable operation even when the image acquisition interval was changed to 1 second. 
By linking the camera and local generative AI with Gravio, we were able to confirm the potential of a system that continuously analyzes on-site images and extracts necessary information.
*Zero processing errors does not indicate that there were no AI misrecognitions or missed detections. Also, the processing time from capture to result saving is not the arrival time at the notification destination.
[7] Challenges identified in the proof-of-concept experiment and improvements in recognition and judgment. Recognition results vary depending on the bear's distance and posture
In this proof-of-concept experiment, while we were able to recognize the actual presence of bears and the surrounding situation, cases where recognition was difficult were also confirmed.
- The bear is far from the camera and appears small.
- The bear is blending into rocky areas or shadows.
- The bear's features are difficult to distinguish, such as when seen from behind.
- Only a part of the bear's body is visible at the edge of the image.
- Focusing not only on "is there a bear?" but also on "is there an animal?"
In the 9 cases where a bear was misrecognized as another animal such as a dog or cat, in all instances it did recognize the fact that "an animal is present". 
For example, in a facility where animals do not normally enter, by adding "an animal is present" to the notification conditions in addition to the judgment of "a bear is present," it is possible to reduce missed detections. 
With Gravio, since you can change the instructions to the AI and the notification conditions, you can build a system according to the location and purpose of monitoring. 
On the other hand, there is a possibility that unnecessary notifications from dogs, cats, etc., may increase. Therefore, it is important to verify the AI's recognition accuracy and judgment conditions according to the actual usage environment.
*Although 9 misrecognitions were confirmed, some non-detected images remain unconfirmed, and the overall miss rate has not been measured.
[8] Summary | Possibilities for video utilization with generative AI revealed through the proof-of-concept experiment
In this proof-of-concept experiment conducted at Okuhida Bear Park, we combined Axis network cameras, Gravio, and local generative AI to verify the recognition of actual Asiatic black bears, the textual description of surrounding conditions, and continuous image analysis.
On the other hand, challenges for practical application also became apparent, such as differences in recognition results depending on shooting distance and how the subject appears.
Capture the site clearly with high-quality camera footage, use generative AI to understand the situation, and notify, record, and visualize the judgment results.
Through this proof-of-concept experiment, we confirmed the potential for new applications of camera footage.
Moving forward, we will continue to advance initiatives that utilize network cameras and generative AI to manage site safety and solve social issues.
Finally, we would like to express our sincere gratitude to everyone at Okuhida Bear Park for their cooperation in conducting this proof-of-concept experiment and for allowing us to film the footage.
Planning & Verification: Asteria Corporation (Gravio)
Technical & Equipment Cooperation: Axis Communications K.K.
Provision of Verification Environment: Okuhida Bear Park (2535 Hitogane, Okuhida Onsengo, Takayama City, Gifu Prefecture)
Video Filming Cooperation: Okuhida Bear Park
It's Not Just About Bear Detection! Expanding Video Utilization with Generative AI × Gravio
Do you have any of the following challenges or needs in your workplace or facility?
- Safety measures at manufacturing sites: I want to be alerted to dangerous situations that could lead to contact between workers and vehicles such as forklifts.
- Confirmation of protective equipment usage: I want to check the usage status of helmets, safety vests, etc.
- Facility and parking lot management: I want to grasp the number of vehicles and usage status of the parking lot without having to go there in person.
- Wildlife and pest control: I want to quickly detect animal intrusions into factories, logistics warehouses, public facilities, etc.
- Safety management of hazardous areas: I want to quickly detect entry into hazardous or restricted areas.
- Confirmation of aisles and work environments: I want to check for items left in aisles or obstacles to reduce the burden of safety patrols.
By combining situational judgment by generative AI with notification, recording, and visualization by Gravio, we support early awareness of dangers, reduction of the burden of confirmation tasks, and continuous operational improvement. A key feature of Gravio is that you can configure what the AI checks and under what circumstances it sends notifications to suit your site's specific needs. There may be information in the camera footage you are currently using that you are not yet utilizing for your business.
Why not try video analysis using generative AI at your own site?
- "How much can AI recognize and judge using my company's camera footage?"
- "Can I make better use of the surveillance cameras I'm currently using for safety management and operational improvement?"
- "Can I use generative AI for camera footage that cannot be taken outside the company?"
For companies with these challenges or questions, Gravio offers an "AI Safety Monitoring Package" that allows you to verify video analysis using local generative AI.
By combining Gravio, generative AI models, and an AI-dedicated PC (an AI workstation equipped with AMD or NVIDIA), you can use it via a monthly subscription. Without having to purchase expensive AI-dedicated PCs, we support verification using your company's site environment and camera footage.
What you can verify at your own site
- What kind of information can be obtained from camera images?
- With what degree of accuracy can objects and dangerous situations be recognized?
- How can AI judgment results be notified, recorded, and visualized?
- Can AI be utilized without sending images outside the company.
Before full-scale implementation, why not first verify the potential of generative AI using challenges from your own familiar workplace?
Please feel free to consult with us even if you are at a stage where a concrete implementation plan has not yet been decided.
Please also inquire about details such as pricing and terms of service.
▼ Consult about AI utilization in your workplace and the "AI Safety Monitoring Package"
https://www.asteria.com/jp/contact/gravio/
▼ About the AI/IoT data integration service "Gravio"
https://www.gravio.com/jp-ai-vision
▼ Click here for the latest Gravio webinars and event information!
https://attendee.bizibl.tv/companies/coT6RGcBIl09
