---
id: "74c8be602d1e819e"
title: "Probably Set Up Security Keys"
url: "https://lesswrong.com/posts/tquxZw73BZifo8sy7/probably-set-up-security-keys"
link: "https://lesswrong.com/posts/tquxZw73BZifo8sy7/probably-set-up-security-keys"
source: "LessWrong (curated)"
domain: "lesswrong.com"
source_type: "community"
collector: "rss"
date: "2026-12-17T06:19:48Z"
published_date: "2026-12-17"
collected_at: "2026-12-17T13:03:29Z"
authors: ["jefftk"]
language: "en"
summary: "A lot of people are recommending setting up \"security keys\", which are\nsmall electronic devices that act like keys to protect your accounts.\nI've \n\n also\nrecommended this , and as AI continues to make it easier to hack\nsoftware I think it's increasingly important.\n\nA security key (or \"Yubikey\", \"Fido2 key\", \"U2F\", etc) plugs into your\ncomputer or you tap it on your phone. When you log in you…"
tags: []
orgs: ["Google", "Anthropic", "Microsoft", "Apple"]
topics: ["safety & ethics"]
content_source: "summary"
word_count: 792
paywalled: false
image: null
discussion_url: null
score: null
comments: null
community: null
---

# Probably Set Up Security Keys

LessWrong (curated) · jefftk · 2026-12-17

A lot of people are recommending setting up "security keys", which are
small electronic devices that act like keys to protect your accounts.
I've 

 also
recommended this , and as AI continues to make it easier to hack
software I think it's increasingly important.

A security key (or "Yubikey", "Fido2 key", "U2F", etc) plugs into your
computer or you tap it on your phone. When you log in you enter your
password as normal, and then also tap the key. If someone tricks you
into going to an imposter site ("phishing") and you enter your
password, this would normally let them go use your password on the
real site. But tapping your key on the imposter site doesn't let them
capture anything they can use on the real site.

This is a big improvement over texted 2FA codes: if I'm tricked into
visiting "G00gle" and enter my password, they can put my password into
the real Google. I'll receive a 2FA code which will look (and be)
legit, enter that code into the fake site, they'll use it to log into
the real one, and I've lost. An authenticator app, where you enter a
number that changes over time ("TOTP"), has the same problem: you can
enter it into the wrong site. A security key defeats this attack,
because it knows what site it's talking to.

The downsides with these keys are the classic tradeoff between
"security" and "availability", and depend how the site handles them.
What should happen if you lose the key or it breaks?

At one end of the spectrum we have Google on their strictest settings.
If you enroll in their Advanced
Protection Program (recommended!) and set up security keys, you
cannot log in without them. This is great for security, but risks
availability: you can get locked out and lose
your account .

At the other end of the spectrum we have PayPal or Bank of America.
They'll let you set up a key, but they treat it as something you can
use when you can't get texted codes. This is great for
availability (one more way into your account) but it means that
adding a key doesn't increase security.

I find this pretty frustrating! My ideal would be to take the strict
and secure approach, and ensure availability through a combination of
being careful and having duplicates. Here's what I've done [1] for the
last ~five years, without issues:

 I have three security keys.
 
 At least one is always with me and at least
one is not with me.
 
 When setting them up on a new site I do it on all three [2], and
add the site to my list of places I've registered the keys.
 
 If one broke or got lost, I'd go through the list to revoke
the old one and set up a new one.

To be fair, hardware keys and per-site setup are inconvenient, and my
goal is to use them as little as possible: protect my highest-value
accounts (including my Google Account) with the keys, and delegate
everything else to my key-protected Google Account. You don't have to
use Google for this; it could be 1Password, Bitwarden, Microsoft,
Apple or some other group that takes security seriously. But (a) I
already need to trust Google as my email provider and (b) I have a
high opinion of their security team from when I worked there.

Having some centralized trusted agent, regardless of which one you go
with, is a good security-availability tradeoff for most people. For
me this looks like saving passwords and passkeys—which are a
virtual equivalent of a security key—in my (Google) password
manager, or using "sign in with Google" (OAuth) to log into sites.

You can get keys from Yubico ,
 Google ,
 Adafruit , and
others; they cost about $30. If you're looking at specs, get one
listing support for "U2F", "Webauthn", and "FIDO".

 Claude estimates it contributed 4% of words and 10% of ideas. 

[1] In thinking about whether this would work for you, a lot depends
on how likely you are to lose or break things. I'm pretty good at not losing
things , and the only time I've lost keys was 18 years ago when I
used to carry them on a carabiner and my belt loop broke without me
noticing. But if you often lose keys, your risk of accidentally
losing an account could be high enough that this isn't worth it.

[2] Since one key is always not with me this does add a short period
when I only have two keys enrolled, before I can enroll the third one.
Risk of both keys getting lost or broken before I can get the third
one enrolled is pretty low, though.

 Discuss
