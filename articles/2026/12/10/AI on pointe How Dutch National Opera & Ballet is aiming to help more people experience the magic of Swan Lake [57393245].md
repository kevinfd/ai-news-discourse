---
id: "57393245b4320d49"
title: "AI on pointe: How Dutch National Opera & Ballet is aiming to help more people experience the magic of Swan Lake"
url: "https://news.microsoft.com/source/emea/features/ai-on-pointe-how-dutch-national-opera-ballet-is-aiming-to-help-more-people-experience-the-magic-of-swan-lake"
link: "https://news.microsoft.com/source/emea/features/ai-on-pointe-how-dutch-national-opera-ballet-is-aiming-to-help-more-people-experience-the-magic-of-swan-lake"
source: "Microsoft Source"
domain: "news.microsoft.com"
source_type: "company_blog"
collector: "rss"
date: "2026-12-10T14:29:42Z"
published_date: "2026-12-10"
collected_at: "2026-12-11T13:04:39Z"
authors: ["sbaynes"]
language: "en"
summary: "Tags: \n\n Accessibility AI \n\n The post AI on pointe: How Dutch National Opera & Ballet is aiming to help more people experience the magic of Swan Lake appeared first on Source ."
tags: ["Diversity & Inclusion", "Accessibility", "AI"]
orgs: ["Microsoft", "OpenAI"]
topics: []
content_source: "fulltext"
word_count: 1629
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# AI on pointe: How Dutch National Opera & Ballet is aiming to help more people experience the magic of Swan Lake

Microsoft Source · sbaynes · 2026-12-10

AI on pointe: How Dutch National Opera & Ballet is aiming to help more people experience the magic of Swan Lake						 
					
									
AMSTERDAM—Floris Horsman didn’t see the menacing figure looming in the darkness.
Onstage at Dutch National Opera & Ballet, Von Rothbart, the evil sorcerer in “Swan Lake” was disguised as a bird, spying on Prince Siegfried as he walked toward a dark lake where he would encounter a swan-princess.
“I didn’t see the man lurking in the shadows,” Horsman says during intermission. “With low vision, these are the kinds of details that make it hard to follow the story.” However, through his headphones, Horsman could hear a description of what was unfolding onstage.
He was among a group of people with visual impairments testing new AI-powered technology designed to describe the action, scenery and costumes during a ballet performance.
“I’m a person with low vision,” explains Horsman, who lives in Utrecht and works in technology. “Unfortunately, that decreased over time. There’s a whole spectrum of disabilities, and people won’t always notice immediately. How much I see depends on the day. I see roughly 20 to 15%, mainly due to my cornea.”
Horsman has attended the ballet in the past, as well as theater. “You hear the music, the people. However, sometimes it’s hard to really follow the full story, the common thread.” When someone is dancing onstage or making certain gestures, for example, “you miss that, or you miss who is the key player at that point in time, or the décor,” he says. “If there are too many things happening I will miss details.”
Dutch National Opera & Ballet is working with Axians and Microsoft to explore how AI-generated audio descriptions could help people with visual impairments follow performances.
It’s particularly challenging for ballet, an entirely wordless art form. In the great classical ballet productions, plots often involve disguises, double-crosses and magic, conveyed through movement and music. The storyline builds dramatic tension but makes it that much harder for someone with visual impairments to follow.
						Let the performance begin 
					
“Swan Lake” offers no shortage of twists.
The ballet opens with a lavish birthday celebration for young Prince Siegfried. Dancers, in sumptuous costumes reminiscent of 17th-century Old Masters paintings, fill a stage resembling a lush garden.
Through their headphones, the testers hear an AI-generated female voice describing the scene: “Prince Siegfried stands alone at the front in gold and white, while courtiers and villagers dressed in soft earth tones festively surround the stage. The circle closes around Siegfried. Couples spin lightly around each other, skirts swirl up, and small greetings arise everywhere. The garden suddenly feels full, warm and lively.
“The queen strides in majestically in a heavy, glossy gown with a long train. Courtiers in red-and-gold costumes follow, and the light-hearted garden party settles into courtly solemnity,” the narrator says.
As night falls, Siegfried encounters the evil sorcerer Von Rothbart, who summons a swan from a dark lake. The swan transforms into the beautiful Odette, and Siegfried instantly falls in love.
If that seems convoluted (and it’s only Act 2), the plot thickens: Von Rothbart uses his daughter, Odile, to deceive Siegfried and prevent him from rescuing Odette (true love is the antidote to the spell, of course).
							   “It’s misunderstood,” van Kranen says. “Most people think you’re blind or you can see. It’s hard to explain what you can see or not.” 
						   
Brenda van Kranen, right, and her partner, Frans Voskuijl, examine how to adjust the volume on the headset’s controller. Photo by Nico Kroon for Microsoft.
						More than meets the eye 
					
Listen to the audio-described video version
Making something like ballet more accessible is complex, not least because people’s visual experiences and needs vary considerably.
Brenda van Kranen and her partner, Frans Voskuijl, who live in Alkmaar, enjoy live performances, especially cabaret. Van Kranen has about 20% of her vision in one eye that is expressed as tunnel vision, and her other eye is artificial. Because of cataracts at birth, Voskuijl has about 20% of his vision, mostly for distance—with glasses he can see about a meter away. His right eye can see only light and dark.
“It’s misunderstood,” van Kranen says. “Most people think you’re blind or you can see. It’s hard to explain what you can see or not.”
For van Kranen, one of the advantages of the system being developed is simplicity. The narration is delivered through discreet headphones with a small handheld controller to adjust the volume. “Otherwise I would use my cell phone to see what’s happening,” she says. “But you cannot do it here because people will have problems with the light of my phone.”
While the score by Pyotr Ilyich Tchaikovsky is widely recognized, each choreographer and ballet company brings their own twist to the performance.
The story itself may differ depending on the ballet company. In fact, “Swan Lake” is head-spinning in its diversity—endings range from tragedy to happily ever after. In Dutch National Ballet’s version, the prince defies the sorcerer but drowns in the lake.
That means Axians’ work is tailored to Dutch National Ballet’s production. Axians uses Azure OpenAI models in Microsoft Foundry to analyze the video to produce narration. Based on samples of video frames at certain intervals in sequence, the AI can infer what is happening onstage, whether a dancer is turning left or right or jumping, or a change in the décor, explains Teun van de Laar, an AI and data engineer with Axians.
“That is all turned into text, and the text is matched to whenever that frame was in the reference video,” he says. Then Azure Speech transforms the narration to audible speech, and “we check whether that piece of speech will fit in the range of time that we have for it.”
						Striking the right balance 
					
It’s a Goldilocks process—sample the frames too closely and the narration will be too long, but sample the frames too far apart and the spectator will miss what’s happening. The intervals are dynamic, with more during action and fewer when there is less movement. It needs to be just right. “That’s a bit of a tuning thing we do,” van de Laar says.
“It’s quite hard, as someone who is not visually impaired, to judge how much text is nice to hear,” he says. “We tried to include as many people as possible in the development of this application. Microsoft [has] some people in-house that know a lot about impairments. Through that collaboration, we did include many things that they found important.”
Microsoft and Dutch National Opera & Ballet also conducted online interviews and tests of the tool at a convention for people with visual impairments, to get feedback about voices, narration speed, speaking styles and more.
Another Goldilocks detail: getting the right proportion of story narration to technical explanation.
In its previous iteration, the tool would say, “man on the left with a gold tunic” or “old man with a staff.” “It was quite annoying to listen to, even though it might have been right,” van de Laar says. “When we included the script and a bit of a description of what the characters look like, the AI model could infer which of the characters it was. It could take that into the story, and it becomes a bit more romantic.”
The testers heard two voices narrate—one male and one female—and spectators using the technology will be able to select which they prefer. Eventually, they will also be able to change the language from the current Dutch to their language of choice, thanks to AI translation, van de Laar says.
						Opening the stage to more people 
					
							   “We realized, oh my goodness, we’re giving someone such a beautiful last moment of arts that they really can experience.” 
						   
Floor Eimers, soloist with Dutch National Ballet. Photo by I-MOR.
An orchestra may play the same notes that Tchaikovsky composed, but no two live performances are identical down to the minute. That means the narration must be sped up or slowed down in real time to match the music, using a technology built by Axians.
The goal is to eventually enable accessibility for every performance of the same production, available to many more users, van de Laar says.
Eelco Hosman, who lives in Huizen, sees only light and dark and loves listening to football matches and to classical music, which is what appealed to him about testing the ballet accessibility technology. Hosman isn’t familiar with ballet terms such as fouettés en tournant the way he knows football terminology, but he says the narration and music transported him with the story. He says football announcers are more exciting, but he would like to return to the ballet.
Another tester, Voskuijl, thinks that voices with more emotion would aid the narration. From the testers’ seats at the back of the orchestra, he can’t see the stage but says he might be able to distinguish the dancers from a front-row seat. That, along with the narration, would give him a real ballet experience.
Floor Eimers, a soloist with Dutch National Ballet for 15 years, recalls a letter from a woman who wrote that she was about to attend her last ballet performance because she was losing her eyesight. “We received the letter as a company,” Eimers says. “We were all so touched by it. It was such a special performance. We realized, oh my goodness, we’re giving someone such a beautiful last moment of arts that they really can experience.”
Dutch National Ballet is known for being innovative and taking risks in dance, and the pilot accessibility tool aligns with that spirit, she adds. “I’m super proud of the effort Dutch National Ballet is putting into expanding the accessibility for people, for all of the people to come to our theater.”
