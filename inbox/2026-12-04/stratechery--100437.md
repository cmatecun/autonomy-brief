---
source: stratechery
from: Ben Thompson <email@stratechery.com>
subject: "Agent Questions (This Week in Stratechery)"
date: 2026-12-04T18:04:37.000Z
extracted: 2026-12-05T14:08:21.962Z
---

# Agent Questions (This Week in Stratechery)

**From:** Ben Thompson <email@stratechery.com>  
**Date:** 2026-12-04T18:04:37.000Z

---

The best Stratechery content from the week of November 30, 2026, including commerce and definitions, Amazon's full stack approach, and purges and politics.

View in browser ( https://stratechery.com/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8_cD0yMTUyNyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.yIUQtzAqwJCtyA7naExy7zNpQg6ifzzYoqqYpywHodPP112KAlcDZh09j7WNcEfTxa5ILSaijP7neTdNHEVGkA&p=21527 ) *Presented by* ( https://stripe.com )

( https://stratechery.com )

************************
2026.49: Agent Questions
************************

( https://stratechery.com/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8_cD0yMTUyNyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.XrF4daab4DApnaGNYrAnhI9BBQYF06aHARICi3Agz00ECf9e4wUf7tJYeT7zOtJ7d8YNsKTNDWrR2bkHR-u5iw&p=21527 ) Friday, December 4, 2026

(Photo by Noah Berger/Getty Images for Amazon Web Services)

Welcome back to This Week in Stratechery!

As a reminder, each week, every Friday, we’re sending out this overview of content in the Stratechery bundle; highlighted links are free for everyone. Additionally, you have complete control over what we send to you. If you don’t want to receive This Week in Stratechery emails (there is no podcast), please uncheck the box in your delivery settings ( https://stratechery.passport.online/member/account/delivery ).

On that note, here were a few of our favorites this week.

The Future of Shopping, Amazon’s Edge, and Cryptography Concerns | Sharp Tech with Ben Thompson ( https://www.youtube.com/watch?v=GwiK-LkJGv4 )

* *Commerce and Definitions.* One of my favorite Stratechery posts ever was 2022’s Data and Definitions ( https://stratechery.com/2022/data-and-definitions/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDIyL2RhdGEtYW5kLWRlZmluaXRpb25zLyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.SqyznVMiIyjmD2Qd4gupP_nt_p77yH7SqOHoq1tJCFlPjjmckVdjOLEDlK5HlfXJJV4oY0Q7SOBXe6sEAudcgw ) , where Ben explored the broad implications of Apple’s ATT changes by parsing the precise language in the company’s advertising policy. In contrast to that exercise in 2022, this week’s Stratechery Article ( https://stratechery.com/2026/agentic-commerce-and-cart-construction/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2FnZW50aWMtY29tbWVyY2UtYW5kLWNhcnQtY29uc3RydWN0aW9uLyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.Xcf4RRLRP3PnzAydpJ5AU8nePWU3ocOSAG8Ywbne8W_TbD8RZoI2RidtOM3a8QBlo-rDMaJ8vpEJF7CyEOpN3A ) embraces a different challenge: how should we understand consumer behavior in an “agentic commerce” category where all the language is imperfect? Ben’s argues that current definitions are too narrow, and reliance on contemporary metrics is myopic. We discussed all of it for the first hour of this week’s Sharp Tech ( https://sharptech.fm/member/episode/the-future-of-shopping-the-folly-of-imitating-amazon-q-a-on-cryptography-concerns-anthropic-advertising ) —including a variety of institutions, analysts, and listeners who are skeptical that “agentic commerce” is, or will be, a big deal. — Andrew Sharp

* *Amazon’s Full Stack Approach*. This week’s Stratechery Interview with AWS CEO Matt Garman ( https://stratechery.com/2026/an-interview-with-aws-ceo-matt-garman-about-awss-past-and-future/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2FuLWludGVydmlldy13aXRoLWF3cy1jZW8tbWF0dC1nYXJtYW4tYWJvdXQtYXdzcy1wYXN0LWFuZC1mdXR1cmUvIl19LCJleHAiOjE3OTg5OTk0NzcsImlhdCI6MTc5NjQwNzQ3NywiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJmZWVkOnJlYWQgYXJ0aWNsZTpyZWFkIGFzc2V0OnJlYWQgY2F0ZWdvcnk6cmVhZCBlbnRpdGxlbWVudHMiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.aA56q3Y-0Hu7Oi4UR80QITGMNMLGQTea5cTx-w5G-0jsBLd70jCh9OpEhaLGBSYKKZx9hqjAAc3H8HQwaBO2kw ) was recorded one week early, which meant it hit on every component of Amazon’s approach to agentic infrastructure except one: this week’s surprise release of Ergo, a new open weights model that appears to be very capable. Wednesday’s Update closed that loop ( https://stratechery.com/2026/aws-reinvent-structural-security-containing-agents/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2F3cy1yZWludmVudC1zdHJ1Y3R1cmFsLXNlY3VyaXR5LWNvbnRhaW5pbmctYWdlbnRzLyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.a-8z6CGVDHZ6nYcuf428cijXlk2gpXwueRx2sqcZF5IKiPZPLHKW2kl3yABl0_-dm4gVgmJVDC0j8wd4W3k2Fw ) with coverage of not only Ergo’s arrival, but also the coherence of the AWS strategic logic generally. If serving compute ultimately becomes a commodity business, that’s not altogether different from the business that AWS has dominated for the past 20 years, and the company is already working to deploy a similar playbook for the decades to come. — AS

* *Purges and Politics.* We were outside the paywall for a busy episode of Sharp China this week ( https://sharpchina.fm/member/episode/purges-unseen-in-a-half-century-stock-market-rescue-jensen-goes-to-washington-us-warns-companies-doing-business-in-china ) , where Bill and I began with a window into the continued purges throughout all levels of the CCP. In parallel to stories of prolonged economic malaise, the Chinese bureaucracy may be paralyzed, feedback loops may be broken, and cadre corruption crackdowns definitely call back to Mao’s reign 50 years ago. Then: upheaval in the United States, where Jensen Huang’s recollection (or lack thereof) was the star of the show this week, and bipartisan chip furor may spur geopolitical instability as loopholes are abruptly closed, Chinese AI progress is kneecapped, and the PRC may be left with no choice but to deploy policy escalations of its own. — AS

Presented by

Technology has a habit of commoditizing incumbents’ advantages.

The Internet made access to consumers nearly free, shifting power away from publishers and retailers  toward platforms like Google and Amazon. Cloud computing made massive computing infrastructure available to startups with a credit card. AI is making specialist capabilities available to almost anyone.

It turns out this pattern is thousands of years old.

Stripe’s Works in Progress, a publication about discoveries that drive human progress,  followed it back to the Bronze Age ( https://worksinprogress.co/issue/weapons-of-mass-decentralization/?utm_source=stratechery&utm_campaign=paid-newsletter ). Bronze weapons required scarce tin and sprawling trade networks, giving empires a competitive advantage. That is, until communities realized iron, while not materially better, was abundant enough to arm themselves without needing access to imperial supply chains.

Works in Progress argues that this helped shift the balance of power and made large empires harder to sustain.  AI is making yet another scarce capability abundant. History suggests the balance of power will shift; the question is where it shifts to.

Explore more ideas about progress and technology at worksinprogress.co ( http://worksinprogress.co?utm_source=stratechery&utm_campaign=paid-newsletter ).

Stratechery Articles and Updates
--------------------------------

* Agentic Commerce and Cart Construction ( https://stratechery.com/2026/agentic-commerce-and-cart-construction/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2FnZW50aWMtY29tbWVyY2UtYW5kLWNhcnQtY29uc3RydWN0aW9uLyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.T3edNpHfGRwL6WSByDFWSkA_vVLQDrNB_fiauGsPaw0IqFiIQGMgNTsNAx_kloL3dKo9wLuDiQuFIOPFx3uHSg ) — Agentic commerce is misunderstood: the purchase isn’t the point; having a partner who solves problems — and constructs carts — is the future, and Meta’s big opportunity.
* Eero Enterprise, The AI Software Paradigm, The Middle Way of AI Software Disruption ( https://stratechery.com/2026/eero-enterprise-the-ai-software-paradigm-the-middle-way-of-ai-software-disruption/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2Vlcm8tZW50ZXJwcmlzZS10aGUtYWktc29mdHdhcmUtcGFyYWRpZ20tdGhlLW1pZGRsZS13YXktb2YtYWktc29mdHdhcmUtZGlzcnVwdGlvbi8iXX0sImV4cCI6MTc5ODk5OTQ3NywiaWF0IjoxNzk2NDA3NDc3LCJpc3MiOiJodHRwczovL2FwcC5wYXNzcG9ydC5vbmxpbmUvb2F1dGgiLCJzY29wZSI6ImZlZWQ6cmVhZCBhcnRpY2xlOnJlYWQgYXNzZXQ6cmVhZCBjYXRlZ29yeTpyZWFkIGVudGl0bGVtZW50cyIsInN1YiI6IjAxOTUxNmYxLWEzNDYtNzYxNC05ZTk2LWI2M2JkMTFmZTg1NiIsInVzZSI6ImFjY2VzcyJ9.BxJppX2Giw6xRWukhDCW8p047ngmhdUsVeb1Uta1dcq24U2wMlnRFZm1tqj5ZQFnyzp_Cyw35JijqLTCBdjtmQ ) — AI software will be fundamentally different than human-written software; the real market opportunity for the frontier labs is in being the first to deliver it.
* AWS re:Invent, Structural Security, Ergo ( https://stratechery.com/2026/aws-reinvent-structural-security-containing-agents/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2F3cy1yZWludmVudC1zdHJ1Y3R1cmFsLXNlY3VyaXR5LWNvbnRhaW5pbmctYWdlbnRzLyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.Q6RrLI4Wr_t4oXMxPfH6nrbLYxXdFPcV0lLRihEA4gtE7_PnpCVYEZbKh7-1LjjVzuE4-UaQwGKQPbPH8FqijQ ) — AWS’ big annual announcement was strikingly coherent about how to effectively deliver agentic computing; even better, it came with a new open weights model.
* An Interview With AWS CEO Matt Garman About AWS’s Past and Future ( https://stratechery.com/2026/an-interview-with-aws-ceo-matt-garman-about-awss-past-and-future/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2FuLWludGVydmlldy13aXRoLWF3cy1jZW8tbWF0dC1nYXJtYW4tYWJvdXQtYXdzcy1wYXN0LWFuZC1mdXR1cmUvIl19LCJleHAiOjE3OTg5OTk0NzcsImlhdCI6MTc5NjQwNzQ3NywiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJmZWVkOnJlYWQgYXJ0aWNsZTpyZWFkIGFzc2V0OnJlYWQgY2F0ZWdvcnk6cmVhZCBlbnRpdGxlbWVudHMiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.fY4zbWII8HobiJyw6BU0W4qG9wYgBFjOf5Ktf4UlnPWGU9Aczfxf44oAAIuPeebJ0dxmq4q_oHfexakP06hOxw ) — An interview with AWS CEO Matt Garman about building AWS, and building AWS for AI.

Dithering with Ben Thompson and Daring Fireball’s John Gruber
-------------------------------------------------------------

* Agent Shopping ( https://dithering.passport.online/member/episode/agent-shopping )
* Encryption at Risk ( https://dithering.passport.online/member/episode/encryption-at-risk )

Asianometry with Jon Yu
-----------------------

* Hollow Core: Breakthrough Optical Fiber ( https://asianometry.passport.online/member/episode/hollow-core-breakthrough-optical-fiber )
* Austria Revolutionized Steelmaking with Pure Oxygen ( https://asianometry.passport.online/member/episode/austria-revolutionized-steelmaking-with-pure-oxygen )

Sharp China with Andrew Sharp and Sinocism’s Bill Bishop
--------------------------------------------------------

* Purges Unseen in a Half-Century; Stock Market Rescue; Jensen Goes to Washington; US Warns Companies Doing Business in China ( https://sharpchina.fm/member/episode/purges-unseen-in-a-half-century-stock-market-rescue-jensen-goes-to-washington-us-warns-companies-doing-business-in-china )

Greatest of All Talk
--------------------

* OKC, Luka, and POINT NURK, The Cup Knockout Round Is Set, Entering the Darkness in D.C. ( https://goat.passport.online/member/episode/okc-luka-and-point-nurk-the-cup-knockout-round-is-set-entering-the-darkness-in-d-c )

Sharp Tech with Andrew Sharp and Ben Thompson
---------------------------------------------

* Jensen’s Resurrection and Thanksgiving Mail on Android, Music, Muse, Parenting, and More ( https://sharptech.fm/member/episode/jensens-resurrection-and-thanksgiving-mail-on-android-music-muse-parenting-and-more )
* The Future of Shopping, The Folly of Imitating Amazon, Q&A on Cryptography Concerns, Anthropic, Advertising ( https://sharptech.fm/member/episode/the-future-of-shopping-the-folly-of-imitating-amazon-q-a-on-cryptography-concerns-anthropic-advertising )

This week’s Stratechery video is on The Individual Exception ( https://stratechery.com/2026/the-individual-exception/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L3RoZS1pbmRpdmlkdWFsLWV4Y2VwdGlvbi8iXX0sImV4cCI6MTc5ODk5OTQ3NywiaWF0IjoxNzk2NDA3NDc3LCJpc3MiOiJodHRwczovL2FwcC5wYXNzcG9ydC5vbmxpbmUvb2F1dGgiLCJzY29wZSI6ImZlZWQ6cmVhZCBhcnRpY2xlOnJlYWQgYXNzZXQ6cmVhZCBjYXRlZ29yeTpyZWFkIGVudGl0bGVtZW50cyIsInN1YiI6IjAxOTUxNmYxLWEzNDYtNzYxNC05ZTk2LWI2M2JkMTFmZTg1NiIsInVzZSI6ImFjY2VzcyJ9.Ytwo1Oechh1kvHEo0w3QLfecpzCtWacViDvfwuYNJP6nX0icDEbxcCPqzvqsMZf208SR7A0sPuDJPr9s6bvqQQ ).

The Individual Exception | Stratechery by Ben Thompson ( https://www.youtube.com/watch?v=xfYTZX8HNPc )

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
Click here ( https://stratechery.passport.online/member/unsubscribe?unsub=https%3A%2F%2Fstratechery.passport.online%2Fapi%2F1.0.0%2Fusers%2FCLKjCtDhPT8bsKnDAgUcu%2FchannelOptOut%3Faccess_token%3DeyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZS9hcGkvMS4wLjAvdXNlcnMvQ0xLakN0RGhQVDhic0tuREFnVWN1L2NoYW5uZWxPcHRPdXQ_Y2hhbm5lbD1lbWFpbFx1MDAyNnJlZGlyZWN0X3VyaT1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRm1lbWJlciUyRnVuc3Vic2NyaWJlIl19LCJleHAiOjE3OTg5OTk0NzcsImlhdCI6MTc5NjQwNzQ3NywiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJtZW1iZXI6d3JpdGUiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.NjpNyBZcFwWlVoR6oXWSnogExwt8gv25ZWlgq9-c09gKNW4FNvclRU529N0h6jRw-8HaWDboy1uQWuiT4CHgxA%26channel%3Demail%26redirect_uri%3Dhttps%253A%252F%252Fstratechery.passport.online%252Fmember%252Funsubscribe ) to unsubscribe.

© 2026 Stratechery LLC ( https://www.stratechery.com ) , 2093 Philadelphia Pike #9930, Claymont DE 19703

---

## Links found in email

- https://stratechery.com/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8_cD0yMTUyNyJdfSwiZXhwIjoxNzk4OTk5NDc3LCJpYXQiOjE3OTY0MDc0NzcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0._VVc7UmdRNneE6mzAQuyZWnc6rtQ5k-kOQTa3B8TAvKq42C0rxaGS9CPhyohTdRApogZR32sgBqABt5SCrplXg&amp;p=21527
- https://stripe.com
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vc3RyYXRlY2hlcnkuY29tLz9hY2Nlc3NfdG9rZW49ZXlKaGJHY2lPaUpGVXpJMU5pSXNJbXRwWkNJNklreHphbkZSY0Vob01VSlVkbVUwZGpKUVVVVnVlaklpTENKMGVYQWlPaUpLVjFRaWZRLmV5SmhkV1FpT2lKemRISmhkR1ZqYUdWeWVTNXdZWE56Y0c5eWRDNXZibXhwYm1VaUxDSmhlbkFpT2lKSVMweGpVelJFZDFOb2QxQXlXVVJMWW1aUVYwMHhJaXdpWlc1MElqcDdJblZ5YVNJNld5Sm9kSFJ3Y3pvdkwzTjBjbUYwWldOb1pYSjVMbU52YlM4X2NEMHlNVFV5TnlKZGZTd2laWGh3SWpveE56azRPVGs1TkRjM0xDSnBZWFFpT2pFM09UWTBNRGMwTnpjc0ltbHpjeUk2SW1oMGRIQnpPaTh2WVhCd0xuQmhjM053YjNKMExtOXViR2x1WlM5dllYVjBhQ0lzSW5OamIzQmxJam9pWm1WbFpEcHlaV0ZrSUdGeWRHbGpiR1U2Y21WaFpDQmhjM05sZERweVpXRmtJR05oZEdWbmIzSjVPbkpsWVdRZ1pXNTBhWFJzWlcxbGJuUnpJaXdpYzNWaUlqb2lNREU1TlRFMlpqRXRZVE0wTmkwM05qRTBMVGxsT1RZdFlqWXpZbVF4TVdabE9EVTJJaXdpZFhObElqb2lZV05qWlhOekluMC55SVVRdHpBcXdKQ3R5QTduYUV4eTd6TnBRZzZpZnp6WW9xcVlweXdIb2RQUDExMktBbGNEWmgwOWo3V05jRWZUeGE1SUxTYWlqUDduZVRkTkhFVkdrQSZwPTIxNTI3.X1b0ynuiBDw5qg91MJjuFA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYJq6vJr_F6yHx6KrLUj0ngE.LJ1I2PhpytlxczFCcK3-Rw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYJvFmfuchsfkVA6WqwKVhsE.4PIFPNmRnUSv4WT9Qg3i_w
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vc3RyYXRlY2hlcnkuY29tLz9hY2Nlc3NfdG9rZW49ZXlKaGJHY2lPaUpGVXpJMU5pSXNJbXRwWkNJNklreHphbkZSY0Vob01VSlVkbVUwZGpKUVVVVnVlaklpTENKMGVYQWlPaUpLVjFRaWZRLmV5SmhkV1FpT2lKemRISmhkR1ZqYUdWeWVTNXdZWE56Y0c5eWRDNXZibXhwYm1VaUxDSmhlbkFpT2lKSVMweGpVelJFZDFOb2QxQXlXVVJMWW1aUVYwMHhJaXdpWlc1MElqcDdJblZ5YVNJNld5Sm9kSFJ3Y3pvdkwzTjBjbUYwWldOb1pYSjVMbU52YlM4X2NEMHlNVFV5TnlKZGZTd2laWGh3SWpveE56azRPVGs1TkRjM0xDSnBZWFFpT2pFM09UWTBNRGMwTnpjc0ltbHpjeUk2SW1oMGRIQnpPaTh2WVhCd0xuQmhjM053YjNKMExtOXViR2x1WlM5dllYVjBhQ0lzSW5OamIzQmxJam9pWm1WbFpEcHlaV0ZrSUdGeWRHbGpiR1U2Y21WaFpDQmhjM05sZERweVpXRmtJR05oZEdWbmIzSjVPbkpsWVdRZ1pXNTBhWFJzWlcxbGJuUnpJaXdpYzNWaUlqb2lNREU1TlRFMlpqRXRZVE0wTmkwM05qRTBMVGxsT1RZdFlqWXpZbVF4TVdabE9EVTJJaXdpZFhObElqb2lZV05qWlhOekluMC5YckY0ZGFhYjREQXBuYUdOWXJBbmhJOUJCUVlGMDZhSEFSSUNpM0FnejAwRUNmOWU0d1VmN3RKWWVUN3pPdEo3ZDhZTnNLVE5EV3JSMmJrSFItdTVpdyZwPTIxNTI3.1_g_eEdyEB2JNFBT9Tfhvw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYBXkQ3YM9BFJRPkh9X5BHHY.lJkZ4N0dVo0dL_M3SeJsiQ
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vd3d3LnlvdXR1YmUuY29tL3dhdGNoP3Y9R3dpSy1Ma0pHdjQ.wxt_brQTPHSc3zJQqXsw-w
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYEtZGWqQNRq6iPVhuhhZCRA.M58C_8EKT9mnnHPaK28qGg
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYF0VL3Ehhtyw__3OC0_IriA.Sz5YAl8tKCMLRbeBcK9LwA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYMMsDYPpQo3VT8KaWU8nB5Q.jsSNT6MD95x_nDqaRdW0aA
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYB95GUiaS5HFLtwg34LyZ7c.kW-Foy7yEVKcwJPN17CJWg
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYCI1fPORdt22awGwo8qMcbg.j-awD2UgV9HsbugM-faakw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYLOFsjfka-6inkLjgd07wew.P8z3DN3CVmUO-59z_Vmuzg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGSqdgFqzTVE8PwABTMycxQ.14fQbfyyTd5Ae3EsheGOOA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYHQmrbDKcdVrLuAi-eDOvhQ.NZZOwWNu03Pzr70fFQUSLQ
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYLAbQTfFiNrEpS6F_7PsxhA.GJwEDQlPgo6OU0jI3ZUDtA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYDwTmFgtwuxP7WSPxGaB8os.p2-ekqq39gcrJBUVwvQP5g
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYLZNeVHxnwstn14B-Li90zE.GclsBqyHrXvLKIvyg3Ndxw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYLchjPwi69lwXBj2ljJaNjY.pU3_tD3zpD21InhP0C0lgQ
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYBxbb5BjwGyHvE1kYQ7OSBM.GevndRx9ylXdZ7xljbQ3Xw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYJnH5UwW-VO2Pb51l49ovTo.PoLItITAQ7NXo8hylwXFHg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGlqYvfGkqlXxkHp6IS0Lio.2zSU0TE-tBZOjxvaQqv8Rg
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYNBpuuCAOT7g02wS98eYKaQ.RXO2f0Es3id12B945dQTNg
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vd3d3LnlvdXR1YmUuY29tL3dhdGNoP3Y9eGZZVFpYOEhOUGM.bup0rIxUni9Ogy8gpfPFPQ
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vc3RyYXRlY2hlcnkucGFzc3BvcnQub25saW5lL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.7gDgX-okvAQJxPMlIepw2A
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vc2hhcnB0ZWNoLmZtL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnNoYXJwdGVjaC5mbSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.eC4bP4lpjFZvkbBaujbgQA
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vZGl0aGVyaW5nLnBhc3Nwb3J0Lm9ubGluZS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZkaXRoZXJpbmcucGFzc3BvcnQub25saW5lJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.x-b7O5uFM0xoLpEzVXGY0g
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vc2hhcnBjaGluYS5mbS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZzaGFycGNoaW5hLmZtJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.-hi-IoUgfkHz_aBZnIb07Q
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJCOsJQdWi1RXhprTmIYGh0dHBzOi8vZ29hdC5wYXNzcG9ydC5vbmxpbmUvbWVtYmVyL3BvZGNhc3Q_dXJsPWh0dHBzJTNBJTJGJTJGZ29hdC5wYXNzcG9ydC5vbmxpbmUlMkZmZWVkJTJGcG9kY2FzdCUyRkNMS2pDekxKblhzSFJVRlBxWjJLOQ.Fcr-wT1twg7hbeHva_dZJA
