---
id: "56925814af32ff40"
title: "Why I ditched my cloud-based password manager for a local app: 4 reasons"
url: "https://zdnet.com/tech/why-i-ditched-my-cloud-based-password-manager-for-a-local-app-4-reasons"
link: "https://zdnet.com/tech/why-i-ditched-my-cloud-based-password-manager-for-a-local-app-4-reasons"
source: "ZDNet"
domain: "zdnet.com"
source_type: "tech_press"
collector: "rss"
date: "2026-12-01T16:08:45Z"
published_date: "2026-12-01"
collected_at: "2026-12-02T13:06:29Z"
authors: ["Jack Wallen"]
language: "en"
summary: "For years, I used cloud-based password managers like Bitwarden, 1Password, and LastPass. With my new LAN-based option, I feel more secure and in control."
tags: ["Password Manager"]
orgs: ["Google", "Microsoft"]
topics: ["chips & infrastructure", "products & launches", "models & research"]
content_source: "fulltext"
word_count: 1147
paywalled: false
image: "https://www.zdnet.com/wp-content/uploads/sites/3/localpm.jpg"
discussion_url: null
score: null
comments: null
community: null
---

# Why I ditched my cloud-based password manager for a local app: 4 reasons

ZDNet · Jack Wallen · 2026-12-01

ZDNET’s key takeaways
- A password manager is a must.
- Depending on a cloud-based service might not be your best option.
- Consider bringing your password manager into your LAN.
If you’re serious about the security of your accounts, services, and the sites you frequent, a password manager is a must. This is especially true in today’s AI world, where hackers have more tools than ever to breach security, and simple, memorizable passwords are cracked in the blink of an eye.
Also: 6 ways to secure your 1Password account – and all password managers
Although nothing is 100% secure these days, you can give yourself a significant leg up by using very strong, complex passwords. If you cannot memorize a password, chances are good it’s pretty strong. But to manage those passwords, you need help in the form of a password manager.
More from ZDNET
When most people think of password managers, they think of those options that save their vaults to a cloud service for safekeeping. It makes sense. With your password vault in the cloud, you can access it anywhere. If you’re on the go, simply open your phone, and your passwords are right there for you.
Despite the convenience of that approach, I decided to take my passwords out of the cloud and put them in a local, open-source option — KeePassXC. This way, I could house my encrypted vault file on a Samba share and access it from any machine within my LAN.
I had several reasons for making this switch — let me share them with you.
1. Security
The likelihood of a hacker or hacking organization expending the time and effort needed to break into a single user’s password vault is exponentially lower than the likelihood of breaching an entire organization, with thousands of vaults for the taking. (1Password and LastPass have each been associated with data breaches this year.) Would a bully rather take a single kid’s lunch money or the entire class’s? You can bet they’ll go for the big payout every time.
I decided becoming a much smaller target was in my best interest. So, I pulled my passwords from a cloud service (Bitwarden) and moved them to the LAN-based, open-source KeePassXC.
Also: 7 apps I use to lock down, encrypt, and store my private files – and most are free
The security of the thing that keeps you secure should be at the forefront of your mind when it comes to technology.
2. Control
With a LAN-based solution, I control access, and my vault does not get transmitted beyond my home. If I only want one machine to have access to that vault, I can make that so. If I want to give every machine (even mobile devices) access to that vault, that is in my power. I am in control of every aspect of my password manager.
And with apps like KeePassXC, I get even more control because the app includes a vast array of settings (none of which have anything to do with AI). On top of that, KeePassXC is open source, so if I wanted to make changes (and have the skill), I can do so.
Also: The best password managers: Expert tested
Am I a control freak? Not really. This is about knowing that certain aspects of our lives can and should be under our control; for me, a password manager is one of them.
3. Ease of access
In the past, I’ve experienced instances where my password vault was inaccessible due to network failures, third-party service failures, or even app failures. Because my passwords are so complicated and I don’t allow my browsers to save them, I need constant access to my password vaults.
The easiest route to constant access is bringing my password vaults in-house. That’s not to say password managers that store your vaults in the cloud will fail you; however, sometimes there are issues beyond anyone’s control (such as your ISP going down).
To be clear, a site outage doesn’t mean you’d lose access to your entire vault. In fact, most password managers (at least the good ones) can store an encrypted vault on a local device and sync it when a network connection is restored.
Also: Don’t let an AI chatbot pick your password, ever
There’s always a “but.” Consider one scenario: You use a cloud-based password manager that works offline as long as your vault is locked and you’re not logged out of your account. You set your app to automatically log out of your account after a set period (for security), and it behaves exactly as prescribed. Then your ISP goes down. The only way to log back into your account is to authenticate with the third-party server, which you cannot access.
That sort of thing cannot happen with a LAN-based password manager.
That’s not to say a LAN-based solution is perfect. Your router could go down, someone could hack your Wi-Fi, or the machine hosting the vault database could go up in smoke. Nothing is ever 100%, but with a LAN-based solution, at least you know exactly where the vault database is and can move it if necessary.
4. The possibility of EOL
Have you ever experienced a product you depend on being sunsetted (the dreaded End of Life, aka EOL)? It’s happened to me several times with both apps and services — Skype, Google+, Loki Games, and TrueCrypt, to mention a few.
For the longest time, I assumed an app or service like a password manager would never reach EOL. Then, in 2025, both Microsoft and Dropbox announced they were discontinuing their password managers. Sadly, in this economic climate, nothing is certain. Yes, if a password manager were EOL’d, you could certainly export your vault and then import it into another service. But what happens if that service is hit with EOL? What then? Do you keep hopping from one service to another?
With a LAN-based password manager, at least I know that, if the developers abandon the app, I can keep using it on my LAN for as long as I need. Because KeePassXC is open-source, I don’t worry that it’ll be abandoned. Even if the current maintainers dropped the ball, I’m confident someone else would pick it up. Until another development team grabbed the ball and ran with it, I could keep using the password manager as-is.
Also: The best password managers for businesses
Don’t get caught unaware. In this world of ever-shifting, ever-evolving technology, you need to take as many precautions as possible to keep yourself secure. If that means bringing your password vaults into your LAN, then do it.
Since making that move, I’ve felt a bit more in control and at ease with my security. Is it a perfect solution? No. Does it better suit my needs? Yes. Am I glad that I made the move? You bet.
