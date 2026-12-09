---
source: stratechery
from: Ben Thompson <email@stratechery.com>
subject: "iOS and AI, The App Inversion, AI Abstraction (Stratechery Update 12-9-2026)"
date: 2026-12-09T11:02:28.000Z
extracted: 2026-12-09T14:08:13.805Z
---

# iOS and AI, The App Inversion, AI Abstraction (Stratechery Update 12-9-2026)

**From:** Ben Thompson <email@stratechery.com>  
**Date:** 2026-12-09T11:02:28.000Z

---

Mark Gurman argues that iOS needs to be rethought for AI; I think he's right, and I think that Apple's software position is more dire than anyone — including Apple — understands.

View in browser ( https://stratechery.com/2026/ios-and-ai-the-app-inversion-ai-abstraction/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2lvcy1hbmQtYWktdGhlLWFwcC1pbnZlcnNpb24tYWktYWJzdHJhY3Rpb24vIl19LCJleHAiOjE3OTk0MDYxNDgsImlhdCI6MTc5NjgxNDE0OCwiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJmZWVkOnJlYWQgYXJ0aWNsZTpyZWFkIGFzc2V0OnJlYWQgY2F0ZWdvcnk6cmVhZCBlbnRpdGxlbWVudHMiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.kP4bFqAnoRCjNOuZZ5GafN7pzPdGdwQTvdPT28EbsSU87BdWL0OhYl0TDVAjjuAuH_CHiJFQGr5_L27tdqsUQg ) *Presented by* ( https://stripe.com )

( https://stratechery.com )

*********************************************
iOS and AI, The App Inversion, AI Abstraction
*********************************************

( https://stratechery.com/2026/ios-and-ai-the-app-inversion-ai-abstraction/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2lvcy1hbmQtYWktdGhlLWFwcC1pbnZlcnNpb24tYWktYWJzdHJhY3Rpb24vIl19LCJleHAiOjE3OTk0MDYxNDgsImlhdCI6MTc5NjgxNDE0OCwiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJmZWVkOnJlYWQgYXJ0aWNsZTpyZWFkIGFzc2V0OnJlYWQgY2F0ZWdvcnk6cmVhZCBlbnRpdGxlbWVudHMiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.uXd5hgjPDm-FFfEZri89K5nogcDMFStCLjUBYwt-Fs6GgsBJ2hwfV2OX5L4xmWUoXppvC30mP2iJif_gNcuF4w ) Wednesday, December 9, 2026

Good morning,

It’s the holiday season, which is a great time to remind you that you can give the gift of Stratechery ( https://stratechery.passport.online/member/gift ) ! There are one-month, six-month, and one-year options, and we can deliver the gift on Christmas Day.

On to the Update:

iOS and AI
----------

Mark Gurman in his weekly Power On Bloomberg column ( https://www.bloomberg.com/news/newsletters/2026-12-06/apple-discusses-ai-agent-app-store-exploring-leather-like-techwoven-replacement ) :

When Apple Inc. introduced the original iPhone in 2007, much of the attention was focused on its thin design and large multitouch screen. But what ultimately enabled the device to change the world was its operating system, then known as iPhone OS. During the device’s development, then-Chief Executive Officer Steve Jobs famously pitted two software approaches against each other: repurposing the operating system that ran on the iPod or developing an entirely new platform based on the software that runs on the Mac. Apple, of course, went with the latter, and the rest is history. That decision bears revisiting today.

Apple had a successful operating system franchise in Mac OS X, with an interface and features tailored to an era of point-and-click computing on internet-connected desktops and laptops. It took that software and reinvented it for what it envisioned as a new era of computing built around apps and the mobile web.

We’ve been living in the world of what is now known as iOS for two decades. But we’re now at another inflection point, entering a time that increasingly trades browsing and apps for proactive information, artificial intelligence and AI agents. Yet, unlike in 2007 when Apple reinvented its software for mobile computing, there appears to be little momentum within the company to rearchitect iOS for this new age.

Instead, for the past few years, Apple has been layering AI technology and Siri assistant capabilities within its existing app-based operating system and interface, rather than fundamentally rethinking its software for a new computing paradigm. In 2025, it redesigned iOS with the Liquid Glass interface, but the change was far from a fundamental rethink around AI.

I am going to be writing a lot more about the new epoch of AI personal computing soon — assuming no more tech CEOs get fired — but I thought this was an excellent column that was very much worth highlighting, and, as you might expect, it has spurred a lot of debate in the Apple ecosystem. John Gruber and I debated it on yesterday’s Dithering ( https://dithering.passport.online/member/episode/i-os-in-an-ai-world ) , and Gruber further expressed his skepticism on Daring Fireball ( https://daringfireball.net/2026/12/britches_resizing ) :

Gurman speaks of “Mac OS X” like it was put out to pasture starting in 2007 and is now a historical artifact, like the iPod. But here we are in 2026 and there are more Mac users than ever, Apple is selling more Macs than ever, and, on the whole, the Macintosh is better and more essential than ever. I think iOS has a very similar future ahead of it today that MacOS had 20 years ago when Apple was on the cusp of announcing the first iPhone. The idea that Apple should throw it out and start over is one of the dumbest things I’ve ever heard.

I don’t think that is what Gurman is proposing, but even if he is, he might be right! But before I get to that, it’s worth pointing out that Steve Jobs provided the framework to support Gurman’s proposal that AI deserves something new. From the famous 2007 iPhone introduction:

VideoPress Video Player ( https://videopress.com/embed/KBSy8mVu )

We’ve been very lucky to have brought a few revolutionary user interfaces to the market in our time. First was the mouse, the second was the click wheel, and now we’re going to bring multi-touch to the market. And each of these revolutionary user interfaces has made possible a revolutionary product: the Mac, the iPod, and now the iPhone.

The revolutionary user interface for large language models is pretty obvious; it’s right there in the name: natural language. Everything you do with AI is first and foremost about natural language. You don’t code, you describe the architecture of a program; you don’t draw, you describe an image; you don’t design, you click the mic button and dump out the largest amount of word salad possible to explain what you want and — in contrast to nearly every other interface — the messier and more complex the description the better the AI handles it. There’s a further point there as well: the optimal input method for natural language is, of course, speaking. No, you can’t speak everywhere, but when you can, it is simply by far the best way to work with AI.

This raises two Apple-specific points. First, one of the big questions I had about the Duo before I got one was how does the user interface on a squat screen (both the closed screen and the landscape screen) work when there is a keyboard taking up a huge amount of space? The answer, in my experience, is that there is no need for a keyboard! The optimal Duo experience is simply talking to it and then viewing the result on the beautiful big screen.

This brings me to the second Apple-specific point: this experience that I am talking about is primarily available in the AI apps, which provide their own transcription service. Just click the little mic and you get perfect transcription along with the entire screen to view the response. The problem with this experience, however, is that it makes using every other app downright painful, because there the built-in transcription offering is Apple’s. And, make no mistake, Apple’s transcription is awful. It’s stunning how bad it is. I built my own transcription service that is leagues better than Apple’s offering. Yes, you can use third-party keyboards, but that’s fairly janky, and also should not be required. It is honestly stunning to me how badly Apple has dropped the ball here.

It also, maybe more than anything, makes me believe that Apple really fundamentally lacks an understanding of the new AI paradigm. There are lots of reasons why Siri is a hard problem, for example; there simply is no excuse for iOS’s built-in interface for the next computing paradigm to be so bad, unless you don’t recognize that it is the next paradigm.

Presented by

Stripe Economics recently looked at the rise of the solopreneur ( https://www.stripeeconomics.com/p/the-age-of-the-solopreneur?utm_source=stratechery&utm_campaign=paid-newsletter ) and found that more than twice as many solopreneurs earned over $1 million in 2025 as in 2023 and three times as many crossed $5 million and $10 million.

Usually building a company requires figuring out what to build, coding it, pricing it, marketing it, selling it, and operating it. But give one person agents and suddenly it’s a viable business.

That doesn’t mean agents can run every part of a business, or that every solo founder is suddenly going to build a massive company. But it does suggest a meaningful change in what one person can plausibly attempt.

The Internet lowered the minimum viable size of a company. AI may be raising the maximum revenue of a one-person company.

You can read more about the workings of the Internet economy over at Stripe Economics ( https://www.stripeeconomics.com/?utm_source=stratechery&utm_campaign=paid-newsletter ) Substack.

The App Inversion
-----------------

Gurman points to the app ecosystem as something that is holding Apple back:

Apple has financial reasons to be reluctant: Upending apps in favor of AI agents could jeopardize its $20 billion-plus-a-year App Store business. Then there’s the roughly $20 billion a year that Apple makes from its search agreement with Google, an arrangement that will come under more pressure if Apple shifts its users from searching in Safari to looking things up with AI. Losing a few billion dollars from each could be the difference between revenue growth and posting a decline that sends its stock tumbling…

That’s the dilemma facing Apple: Reinventing its core software platform for the next phase of computing could come at an enormous short-term financial cost and alienate some loyal users today. But failing to cannibalize its own businesses, as it successfully did time and again during the Jobs era, would undoubtedly come at an even greater cost over the long term. Apple is facing the innovator’s dilemma and is at risk of becoming obsolete like so many companies before it.

This gets at a critical point that pushes back on Gruber’s assertion that the current iOS paradigm has another 20 years in front of it, just like the Mac paradigm did when the iPhone was introduced: the fact of the matter is that AI threatens both paradigms at the same time, precisely because it takes aim at apps, at least apps as we always understood them.

Specifically, apps were purpose-built programs built by developers for widespread use, taking advantage of the fact that software is expensive to build but endlessly replicable. Value accrued to platforms that had the most apps, because users wanted all kinds of different software, and thus preferred platforms that had the most (and best) apps; that has definitely been iOS, and, particularly when it comes to “best”, the Mac as well.

AI is the exact opposite. Software is cheap to build, whether that be an actual app, or simply the answer to a question, whether that be text, a graph, or an interactive UI ( https://stratechery.com/2024/the-gen-ai-bridge-to-the-future/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI0L3RoZS1nZW4tYWktYnJpZGdlLXRvLXRoZS1mdXR1cmUvIl19LCJleHAiOjE3OTk0MDYxNDgsImlhdCI6MTc5NjgxNDE0OCwiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJmZWVkOnJlYWQgYXJ0aWNsZTpyZWFkIGFzc2V0OnJlYWQgY2F0ZWdvcnk6cmVhZCBlbnRpdGxlbWVudHMiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.xxZcPFOXQX-ySnPLQIYG25zQMfwIa6FamACsH7YhMGXarVi45ylL4_FdMPatajvSgZDyNwr08WH_-1hvO5DK2A ) ; AI output is completely disposable, and intended for one person. Sure, you can try to sell it, but ultimately, given the minimal barrier to entry, the market for new apps (and, my bet is, for old apps) is going away. Why pay for someone else’s app when you can get exactly what you want on demand, either in ephemeral fashion or merely disposable?

To use a personal example, I mentioned I built my own transcription service; this afternoon I spun up an iOS app that does nothing other than transcribe my speech and put it on the clipboard so I can paste it wherever I want. Then, I wanted to transcribe the Steve Jobs clip above: in the course of writing this Update I made a Mac app that lets me drag a movie clip or paste a YouTube link, specify a time, and get a perfect transcription back immediately. I’m never going to sell it, and I’m going to use it all of the time; I’m definitely never going to go looking for a 3rd-party solution.

I get it, I’m not the typical user. But that is why I think this paragraph from Gurman is particularly astute:

Beyond the shift toward voice, computing is increasingly centered on what a user wants to do, rather than how to do it. Traditional apps aren’t going away tomorrow, but the familiar grid of app icons and the notification and multitasking systems that define today’s smartphones are now relics of a different era. The idea of unlocking your phone, choosing an app to launch and multitasking into another one is going to die out soon.

What sounds more appealing: spending your time searching for apps someone else made that do 80% of what you want, and then mentally tracking which does what, and operating as a one-person systems integrator, all with your finger, or simply saying what you want and getting it? I can promise you, the latter is much more fun, and much more efficient; the only argument in favor of the former is that that is how we have always done it.

And, when it comes to Apple, I’ve been pointing out all year ( https://stratechery.com/2026/the-iphone-duo-the-intelligent-personal-hub-apple-watch-audio-intelligence/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L3RoZS1pcGhvbmUtZHVvLXRoZS1pbnRlbGxpZ2VudC1wZXJzb25hbC1odWItYXBwbGUtd2F0Y2gtYXVkaW8taW50ZWxsaWdlbmNlLyJdfSwiZXhwIjoxNzk5NDA2MTQ4LCJpYXQiOjE3OTY4MTQxNDgsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.0X47e_SYphrc81eQL4nmt6ToelbNOZlydzq4_YQiNFtR-FWYcFLIL-3k5Y0sL1y4SvsVr1nEKN8faEisRA__EA ) how Apple’s app-centric mindset is blinding it to this reality. I wrote after the iPhone event ( https://stratechery.com/2026/the-iphone-duo-the-intelligent-personal-hub-apple-watch-audio-intelligence/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L3RoZS1pcGhvbmUtZHVvLXRoZS1pbnRlbGxpZ2VudC1wZXJzb25hbC1odWItYXBwbGUtd2F0Y2gtYXVkaW8taW50ZWxsaWdlbmNlLyJdfSwiZXhwIjoxNzk5NDA2MTQ4LCJpYXQiOjE3OTY4MTQxNDgsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.PDoq8V9XCQIhfnjvdo6l2TjQQ-dlw_KC3bwSq_SFjvwyqLiOU153_z6_mZsw3GNGaCSQFjfXjzt7f5DRje8Imw ) :

This is a subtler point, but perhaps the most profound: in Apple’s vision, the utility of Intelligence is defined by its ability to augment your existing workflow. Thus the reference to updating your calendar and reminders. It’s very possible, however, that the better workflow is to outsource a lot of work that used to happen in apps to the agent directly. What’s better, using a structured reminders app that you have to check, or simply being reminded directly by an agent? In truth the answer will likely vary by person, but it’s worth pointing out that Apple is so married to the app paradigm that they probably never even considered the alternative.

That’s the scariest thing: Gurman’s argument is being dismissed out of hand, not because it’s wrong, but because it’s unfathomable.

AI Abstraction
--------------

This is, in broad strokes, the argument I made last week about agentic commerce ( https://stratechery.com/2026/agentic-commerce-and-cart-construction/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2FnZW50aWMtY29tbWVyY2UtYW5kLWNhcnQtY29uc3RydWN0aW9uLyJdfSwiZXhwIjoxNzk5NDA2MTQ4LCJpYXQiOjE3OTY4MTQxNDgsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.jS9ejmD0fn6y9p05FNJchENgMeK-Fsdkyi4zQIdDA_o2qzG2Ou4QdyFhgwJWsPjUDlbMwDTuaJLgK7aSxCmpJA ) :

The new paradigm, however, is not a purchaser, but a partner. It’s the digital manifestation of Jim, working with me to solve a problem, and then constructing carts across the Internet that provide the pieces to enact a solution. And, in this framing, I couldn’t be less interested in Alexa for Shopping: I don’t iterate on my problem with a shopping bot, I do that with the agent I’m working with on the overall project; it follows that when it is time to buy, it is absurd to think that any agent can fill my carts. The agent that I want to help me buy is the agent who helped me understand and craft a solution to my problem.

The fundamental paradigm shift of AI is that it moves humans up in terms of abstraction. Instead of having to figure out what I want to buy and then going to a store to buy it, I figure out what I want to accomplish, whether it be a meal, a project, or a gift, and the purchase is simply an implementation detail; when it comes to apps, instead of figuring out what app to get and how to use it, I figure out what I want to accomplish, whether it be transcription, remote access ( https://github.com/Stratechery/duo-desktop ) , or literally anything else you can imagine, and the app or answer is simply an implementation detail.

Or, to take it back to that Jobs clip, you could stick with the terminal, but most people preferred to use a mouse; you could stick with buttons, but most people preferred to use a click wheel; you could stick with a stylus or a keypad, but most people preferred touch screens. In this case, you could stick with apps, but I think most people will, well before 20 years are up, prefer answers.

This Update will be available as a podcast later today. To receive it in your podcast player, visit Stratechery ( https://stratechery.passport.online/member ).

The Stratechery Update is intended for a single recipient, but occasional forwarding is totally fine! If you would like to order multiple subscriptions for your team with a group discount (minimum 5), please contact me directly.

Thanks for being a subscriber, and have a great day!

Listen to this update and other Stratechery Plus content in your podcast player:
Stratechery ( https://stratechery.passport.online/member/podcast?url=https%3A%2F%2Fstratechery.passport.online%2Ffeed%2Fpodcast%2FCLKjCzLJnXsHRUFPqZ2K9 ) | Sharp Tech ( https://sharptech.fm/member/podcast?url=https%3A%2F%2Fsharptech.fm%2Ffeed%2Fpodcast%2FCLKjCzLJnXsHRUFPqZ2K9 ) | Dithering ( https://dithering.passport.online/member/podcast?url=https%3A%2F%2Fdithering.passport.online%2Ffeed%2Fpodcast%2FCLKjCzLJnXsHRUFPqZ2K9 ) | Sharp China ( https://sharpchina.fm/member/podcast?url=https%3A%2F%2Fsharpchina.fm%2Ffeed%2Fpodcast%2FCLKjCzLJnXsHRUFPqZ2K9 )
Greatest Of All Talk ( https://goat.passport.online/member/podcast?url=https%3A%2F%2Fgoat.passport.online%2Ffeed%2Fpodcast%2FCLKjCzLJnXsHRUFPqZ2K9 ) | Asianometry ( https://asianometry.passport.online/member/podcast?url=https%3A%2F%2Fasianometry.passport.online%2Ffeed%2Fpodcast%2FCLKjCzLJnXsHRUFPqZ2K9 )

Subscription Information

Member: cmatecun
Email: cmatecun@gmail.com
Member since: August 10, 2025
Your subscription renews every year
Renewal date: August 10, 2027

You are receiving this email because you are subscribed to Stratechery ( https://stratechery.com ).

Click here ( https://stratechery.passport.online/member/login?email=cmatecun%40gmail.com ) to view your account and manage your subscriptions.
Click here ( https://stratechery.passport.online/member/unsubscribe?unsub=https%3A%2F%2Fstratechery.passport.online%2Fapi%2F1.0.0%2Fusers%2FCLKjCtDhPT8bsKnDAgUcu%2FchannelOptOut%3Faccess_token%3DeyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZS9hcGkvMS4wLjAvdXNlcnMvQ0xLakN0RGhQVDhic0tuREFnVWN1L2NoYW5uZWxPcHRPdXQ_Y2hhbm5lbD1lbWFpbFx1MDAyNnJlZGlyZWN0X3VyaT1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRm1lbWJlciUyRnVuc3Vic2NyaWJlIl19LCJleHAiOjE3OTk0MDYxNDgsImlhdCI6MTc5NjgxNDE0OCwiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJtZW1iZXI6d3JpdGUiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.rXXDqdhU2nWPnsM9QWqF0M2HFcBC-5juTn1VVbMEYoDjVuznVSOtz760jgCBf4h54BDtvhWbIm_BKeBJ8iAt4w%26channel%3Demail%26redirect_uri%3Dhttps%253A%252F%252Fstratechery.passport.online%252Fmember%252Funsubscribe ) to unsubscribe.

© 2026 Stratechery LLC ( https://www.stratechery.com ) , 2093 Philadelphia Pike #9930, Claymont DE 19703

---

## Links found in email

- https://stratechery.com/2026/ios-and-ai-the-app-inversion-ai-abstraction/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2lvcy1hbmQtYWktdGhlLWFwcC1pbnZlcnNpb24tYWktYWJzdHJhY3Rpb24vIl19LCJleHAiOjE3OTk0MDYxNDgsImlhdCI6MTc5NjgxNDE0OCwiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJmZWVkOnJlYWQgYXJ0aWNsZTpyZWFkIGFzc2V0OnJlYWQgY2F0ZWdvcnk6cmVhZCBlbnRpdGxlbWVudHMiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.mzNhOvmWvOAYYDjWc2fCtN6RlZwsMDYfC9qVzvttAB0T57BHdueII4TFjzrLnEFwovIaNSKLCXwcnsHNuCVwqQ
- https://stripe.com
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EFyMZ1679wYRuL1ZvwbQvB1M.f0uq0_7D-FvjdPdoRbwdBA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF5q6vJr_F6yHx6KrLUj0ngE.XU73SQh3tK3RPlEiJDjtFg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF5vFmfuchsfkVA6WqwKVhsE.Ko87i2a7Dpy67IGYdF8xhQ
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF8hA0KRPEqkXlALl6Bmsil8.WNkmJd-4LgATMkG4uEUrBw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF1wxs8Zfakt4OvpmmU8eh0U.xavonZXfTZnmjXgeXAM1JQ
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF_CfRoQivYQPtbDHdajOC08.NMI4NY4zCYpSeBLRj7rMow
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2s5dOxNBBfTJHkSpREMdso.KHV0dMhiu84ODHBt7Jm-UA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EFxA2M6yKbyV0rFKCUFve3Ac.5kzLe8ynXOLvkWClKkMBYg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF08USsbyU5HvLds0ImOSPuU.xAeQfGRtrFGnYwRyODfA2g
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EFwTr0tnHd4NxsWe6D1vxKVw.1pMT_1w5WjQkA4JPR_S25w
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF0wGMyKq_WK24h1m_xdVmT8.tvdbOw9VWFxF-_O2Uv57Zg
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF4rdE-DACPz4sh0_43JTrH4.PdF4Ta9htuz6OZ59-wRuvA
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF10VL3Ehhtyw__3OC0_IriA.0R_2mSCN3ZN0440Om7fwFA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF9-iRk_e8IXKkP9yRNwJkJ0.iQ72Ww8uYqwi-PzKP8ZkGw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EFyUb73AhMQJojlHrU2Xl42E.LpuI0izwOR8uDFChGEMy0g
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2h0dHBzOi8vc3RyYXRlY2hlcnkucGFzc3BvcnQub25saW5lL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.dP_KR4houoiUyt3-EQXRXQ
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2h0dHBzOi8vc2hhcnB0ZWNoLmZtL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnNoYXJwdGVjaC5mbSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.nlyEfv_4vQbFWCDN5IUsHg
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2h0dHBzOi8vZGl0aGVyaW5nLnBhc3Nwb3J0Lm9ubGluZS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZkaXRoZXJpbmcucGFzc3BvcnQub25saW5lJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.hoGmBSrgLGdKXpAjRqRcQQ
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2h0dHBzOi8vc2hhcnBjaGluYS5mbS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZzaGFycGNoaW5hLmZtJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.CK0j2JwqWSqV1zSlQzdAew
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2h0dHBzOi8vZ29hdC5wYXNzcG9ydC5vbmxpbmUvbWVtYmVyL3BvZGNhc3Q_dXJsPWh0dHBzJTNBJTJGJTJGZ29hdC5wYXNzcG9ydC5vbmxpbmUlMkZmZWVkJTJGcG9kY2FzdCUyRkNMS2pDekxKblhzSFJVRlBxWjJLOQ.OjGza6vlTQ3CbAc6t7latw
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2h0dHBzOi8vYXNpYW5vbWV0cnkucGFzc3BvcnQub25saW5lL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRmFzaWFub21ldHJ5LnBhc3Nwb3J0Lm9ubGluZSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.LHr8gZfF5XeSXfHdQBA_mQ
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EF2h0dHBzOi8vc3RyYXRlY2hlcnkucGFzc3BvcnQub25saW5lL21lbWJlci9sb2dpbj9lbWFpbD1jbWF0ZWN1biU0MGdtYWlsLmNvbQ.Nga6xCn9wqZxbMkba-YyLg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJaeBMzeS6TopfSDx4EFzPI94Jyxjp7mPpcC3d4CYk.iRa3MIE0A1wqVbWL8TuSnw
