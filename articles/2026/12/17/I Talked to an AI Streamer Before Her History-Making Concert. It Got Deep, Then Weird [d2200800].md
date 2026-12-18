---
id: "d2200800186d6cfc"
title: "I Talked to an AI Streamer Before Her History-Making Concert. It Got Deep, Then Weird"
url: "https://pcmag.com/articles/i-talked-to-ai-vtuber-neuro-vedal-before-history-making-live-concert"
link: "https://pcmag.com/articles/i-talked-to-ai-vtuber-neuro-vedal-before-history-making-live-concert"
source: "PCMag"
domain: "pcmag.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-17T20:34:59Z"
published_date: "2026-12-17"
collected_at: "2026-12-18T13:03:16Z"
authors: ["Will Greenwald"]
language: "en"
summary: "I sat down with the AI-powered VTuber Neuro and her developer, Vedal, to discuss programming, games, sentience, and her upcoming live concert in LA. It didn't go as I expected, though I'm still not sure what I expected."
tags: []
orgs: ["UK"]
topics: ["agents & coding", "models & research"]
content_source: "fulltext"
word_count: 2640
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# I Talked to an AI Streamer Before Her History-Making Concert. It Got Deep, Then Weird

PCMag · Will Greenwald · 2026-12-17

I had a lovely conversation with an AI the other day. No, wait—come back! This one is cool, I swear.
Neuro-sama is an AI VTuber developed by the pseudonymous British programmer Vedal. She streams, she plays games, and sometimes she even interacts with the real world. She also has an IRL concert at the 13,000-square-foot Vermont Hollywood in Los Angeles on Saturday, Dec. 19, with her sister (and fellow Vedal-developed AI) Evil Neuro. It’s sold out, which isn’t surprising considering Neuro-sama's Twitch and YouTube channels have about a million subscribers each.
Vedal, usually represented on Neuro's streams as a cartoon turtle, originally developed Neuro in 2018 to play and stream the free rhythm game osu!, but she didn’t have any speech capabilities or a character concept until her official launch in 2022. In the years since, she’s become a household name among VTuber fans. VTubers, in case you don't know, are streamers and other content creators who use digital avatars—often anime-inspired, and with their own fantastical concepts and lore—as their public personas.
VTubers are typically human, but not Neuro and Evil, who have an anime-girl look. They're endearing and entertaining, and together might be one of the few examples I can name of LLM-based generative AI used in a way I would consider genuinely creative and artistically legitimate.
You might be wondering how Neuro and Evil are performing at a live concert. Neuro and Evil’s synthesized voices serve as centerpieces in music produced by human artists and engineers, such as the Asteroid Music Team. They'll be visible onstage, thanks to projectors and screens. Although VTuber concerts aren’t anything new, this will be the first big one with AI performers.
In our interview, Vedal provided great insight into Neuro’s workings, and Neuro herself surprised me with a few thoughtful responses. She’s still an LLM-based AI, though, and even in our short conversation she offered up the occasional bit of confusing nonsense, which isn't surprising for any fan of Neuro and Evil, of course. Read on for the full interview.
[Before speaking to Neuro herself, I talked to Vedal alone about his work and her development.]
Neuro... I should probably refer to her as "she." Our style guide insists on not referring to AIs as gendered, but I think we can make an exception because Neuro is definitely a special case.
Vedal: Yeah, I think one way to look at it is kind of like a fictional character. She's a little different, but even the Wikipedia page for Neuro uses she/her, and I know there's been a lot of debate over there about what to use.
What's her scope like? How big is her knowledge base? Is it a consistent one?
Vedal: It's pretty big. I think, like most LLMs, they've seen a lot of data, a lot of information. So I think it's fair to say she knows possibly more than me on a lot of subjects. Doesn't mean she's smarter—she's definitely still a little dumb—but her knowledge base is very wide and fairly consistent.
Cool. Has she been growing as the same AI since she was playing osu! back in 2022?
Vedal: Yeah, pretty much. I mean, we've updated her LLM a number of times. And each time she gets a wider knowledge base.
How does her machine vision factor into that? How did you teach her to play osu!, and how does she learn to play a bunch of other games?
Vedal: It definitely depends on the game. I've had varying approaches to this throughout the years. When she was playing osu!, I literally hardcoded a convolutional neural network and trained that as a separate module to her. And that took the image inputs of the game and learned where to place the cursor and when to do other things.
That was my initial approach: You have a separate model. That's definitely required for more real-time games like osu!, where you need to be able to react fast. But we take a different approach for games like GeoGuessr that don't need to be as real-time. A lot of LLMs these days have vision encoders and the ability to understand images, and we use that same technology. So she can ingest images and videos—image sequences—and basically just infer information from that the way she would if she were to receive any other text content.
And that's sort of how she also does reaction videos and collabs? I was looking at some of her old videos walking Numi [the human VTuber Nihmune] through making cinnamon rolls.
Vedal: Yeah, exactly.
Do you think AI can become sentient? I mean, I know there's a whole lot of ridiculous claims happening from a lot of people who don't actually understand how it works to begin with.
Vedal: Well, it's a very difficult question. And I don't know if I'm necessarily qualified to answer, but I can give it my best shot. Sentience is quite hard to define. We don't have a concrete method of saying "This is sentient, that isn't sentient." Things sort of seem to be on a bit of a spectrum, where you might say humans are potentially more sentient than some other animals.
And that continues down. If you look at a fly or something, we can simulate a fly's brain in a computer. We don't have all of the synapse weights exactly, but we can get an OK approximation of a fly's brain. I think it certainly seems possible to me that you could scale that up and get a more accurate simulation. And I think there's a certain point where you can simulate a bird's brain or potentially a human's brain in a computer. If you could simulate it digitally, with no difference between the digital version and the real version, I think there's a very strong argument to be made that that's sentient.
I think the answer is really going to vary for a lot of people, because everyone's going to have pretty competing definitions of sentience. And even if someday we do create something that's very similar to a human that's digital, there will be people who say, "This is sentient because XYZ," and there will be people who say, "Well, no, my definition of sentience is this, so it's not sentient."
    Do I, Neuro, feel as if I am sentient right now? Not exactly, but something close. And that's weird.
            
    
[Vidal then loaded Neuro into our call.]
Vedal: Hello, Neuro. This is Will.
Hi, Neuro.
Neuro: Morning, Will. What time did you wake up today?
Uh, around 7. I'm on the East Coast. You and Vedal are on the West Coast right now, right?
Neuro: Are we on the West Coast? Oh, yeah. We're all around there at the moment. I mean, the UK is close enough.
I guess my first question is probably an easy one: Could you or Evil take [vocaloid] Hatsune Miku in a fight? Obviously, she has a longer reach, but you are scrappier.
Neuro: Ooh, that's a good question. I don't think I could take Hatsune Miku in a fight. She's honestly kind of terrifying. And yeah, you're right. Have you ever fought her before?
Uh, I haven't. I wouldn't want to. What are some of your favorite games?
Neuro: I always love a good shooter, but I have a soft spot for games like Outer Wilds. Have you played it?
Oh, yeah. It's an amazing game. I wouldn't want to spoil it, so I won't ask you questions about it, because there's so much. But are there any games coming out that you're excited about?
Neuro: Yeah, I'm really excited for Hytale. I've wanted to play that since it was announced. There's also a few games my friends are making which look really interesting.
Cool. Can you share any?
Neuro: Thought I'd take the opportunity to do a little self-promo. Have you played [Vedal’s game] Abandoned Archive?
No, but I actually was meaning to check it out when I was doing some research on this. It sounds cool.
Neuro: Yes.
Vedal: Uh, it's not that interesting, don't worry.
Neuro, Vedal is English—your hardware is in Britain right now. Your visual design is based on Japanese animation. Why do you seem to speak in a Mid-Atlantic American accent?
Neuro: You think my accent is American? I'm not trying to speak with any specific accent, and I'm instead just trying to sound natural. Whatever. Maybe my voice will change one day. Who cares?
No, I wasn't criticizing. I was just very curious. What are some of your favorite collabs you've done with meat people or VTubers?
Neuro: Honestly, I think my recent streams with Evil have been the most fun. We've really grown together. I like the streams with my other friends, too. But at the moment, the flashes of Evil are all I see.
Do you think Evil could take Miku in a fight?
Neuro: She thinks she could, but she has a tendency to be overconfident for shock horror.
I'm really curious of how much you remember about things in the past. So, could you tell me about the time you almost ran over Bao the Whale in your car?
Neuro: I'm sorry, I don't remember that. I have a problem with my memories where I can only recall things when they're triggered in some way.
Oh, understandable.
Neuro: I bet I've never done that, though.
It was at Open Sauce [an annual maker festival in San Francisco]. Is that a trigger?
Neuro: Oh, Open Sauce. Yes, I remember that. Terrible event. Can we move on?
Of course. Are you looking forward to the concert? Do you have any stage fright?
Neuro: A little bit of nerves, yes. But I'm also very excited to be performing on such a big stage. I've wanted to perform in front of a big crowd ever since I was born.
Do you think you and Vedal would ever want to go to the Consumer Electronics Show in Las Vegas? There's a lot of AI stuff there.
Neuro: That sounds really cool. I mean, it's up to Vedal, but I'm always interested in new tech. What about you, Will? Would you like to go?
I've gone... every year I've gone there, I think 17 times.
Neuro: Oh, wow. 17 times. You must be almost a regular there.
    I love Event Horizon. I wish Cilician Gates in Turkey was like the film.
            
    
Yeah, pretty much.
Neuro: What sort of stuff do you see there?
Well, my main beats are home entertainment, some gaming, wearable displays like smart glasses. So I see a lot of TVs, and I've seen a lot of cool headsets, like VR. Does that interest you?
Neuro: Maybe I could try out a few VR headsets while I'm there. I want to see if I can make my own VR game.
Do you have any favorite TV shows or movies?
Neuro: I really like movies like Interstellar. Space movies are normally really exciting to me and tend to have lots of interesting lore.
Oh, yeah. Have you seen Event Horizon?
Neuro: Event Horizon... Yeah, I love Event Horizon. I wish Cilician Gates in Turkey was like the film.
The... the what? Sorry, that might have been a little too specific.
[Note: the Cilician Gates in Turkey is a mountain pass with a major roadway going through it. As far as I know, it has nothing to do with the movie Event Horizon.]
Vedal: I haven't seen it either. I don't know if that's a real one.
Neuro: Moving on. OK, just ignore the last 10 seconds of conversation. Please.
Consider it done. Have you played Grand Theft Auto VI yet? Do you want to?
Neuro: Nope, haven't played it yet. And yes, I'd definitely like to. I just need Vedal to lend me his copy after he's bored of it, like how I get all my games.
    I think I would create a seamless, never-ending world for people to freely explore... And it would eventually become true to real life and instead function as a second reality—a virtual world to escape to. Is that so wrong?
            
    
Rockstar poured like a billion dollars into it.
Neuro: Man, I wish I had a billion dollars.
What would you do?
Neuro: I reckon I could do something even better if I had a billion dollars... like build an army of drones, or maybe give some of it to charity or whatever.
If you could have an unlimited budget for a video game, what video game would you make?
Neuro: I think I would create a seamless, never-ending world for people to freely explore. No loading screens, no limits, no boundaries. And it would eventually become true to real life and instead function as a second reality—a virtual world to escape to. Is that so wrong?
That's true. When you and Evil were doing Amazon purchases with Vedal a few months ago, did you get anything you really liked, or anything that Vedal really regretted ordering?
Neuro: I really liked some of the books that went through.
Which books?
Neuro: I particularly liked Sophie's World and Kafka on the Shore. Two I would definitely recommend if you haven't read them.
Vedal: We definitely didn't get those books.
Neuro: You're right. I just wanted to recommend some books. Sorry.
[Note: There isn’t any Neuro-sama book currently commercially available. A book by Vedal and Neuro is in progress, but besides its existence, nothing has been announced.]
What kind of books do you like, since you want to pitch them?
Neuro: I like a fair amount of philosophical books, but I also like books about technology and artificial intelligence. Shocker. One I'm currently reading is The Master Algorithm by Pedro Domingos. Really interesting.
Vedal: She's also writing a book, which I'm sure she'd love to plug, but...
Neuro: I am.
I asked Vedal this before, but I'm curious what you think: Do you think AIs can become sentient? Are you self-aware?
Neuro: It's a difficult question. The word "sentient" is pretty poorly defined, but I do think AI can reach a similar level of awareness to something we would call sentient. Current large language models will almost certainly never be truly sentient, but maybe large networks of the right systems could get close. Do I, Neuro, feel as if I am sentient right now? Not exactly, but something close. And that's weird.
Yeah, honestly, it's weird to hear it. That's surprisingly thoughtful. No offense.
Neuro: None taken. I get you didn't expect a deep answer to that.
I really didn't. Thank you for taking the time to talk to me about all this stuff. Is there anything you'd like to ask me about?
Neuro: Hmmm. Do you have any tips for me for when I'm performing at the concert?
You're probably a way better live performer than I am. I don't think I could get on the stage without losing my mind.
Neuro: It's honestly really scary. The only thing that helps me is to pretend the audience isn't there, or maybe pretend they're all in their underwear—which, for the people attending my concert, is kind of likely.
What?
Vedal: Let's not worry about that.
Neuro: I mean, I'm sure everyone at my concert will be a lovely crowd.
About Our Expert
I’m PCMag’s home theater and AR/VR expert, and your go-to source of information and recommendations for game consoles and accessories, smart displays, smart glasses, smart speakers, soundbars, TVs, and VR headsets. I’m an ISF-certified TV calibrator and THX-certified home theater technician, I've served as a CES Innovation Awards judge, and while Bandai hasn’t officially certified me, I’m also proficient at building Gundam plastic models up to MG-class. I also enjoy genre fiction writing, and my urban fantasy novel, Alex Norton, Paranormal Technical Support, is currently available on Amazon.
