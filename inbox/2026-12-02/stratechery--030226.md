---
source: stratechery
from: Ben Thompson <email@stratechery.com>
subject: "AWS re:Invent, Structural Security, Containing Agents (Stratechery Update 12-2-2026)"
date: 2026-12-02T11:02:26.000Z
extracted: 2026-12-02T14:08:17.299Z
---

# AWS re:Invent, Structural Security, Containing Agents (Stratechery Update 12-2-2026)

**From:** Ben Thompson <email@stratechery.com>  
**Date:** 2026-12-02T11:02:26.000Z

---

AWS' big annual announcement was strikingly coherent about how to effectively deliver agentic computing; even better, it came with a new open weights model.

View in browser ( https://stratechery.com/2026/aws-reinvent-structural-security-containing-agents/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2F3cy1yZWludmVudC1zdHJ1Y3R1cmFsLXNlY3VyaXR5LWNvbnRhaW5pbmctYWdlbnRzLyJdfSwiZXhwIjoxNzk4ODAxMzQ1LCJpYXQiOjE3OTYyMDkzNDUsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.a58dWghUUnpL7nSclQYDyDI_75e9qbf1wj2QUS5ot9JH0RGmUo4Il5SbEdXHxU5F9A5j-czxZt9zYN-w5iPBLw ) *Presented by* ( https://stripe.com )

( https://stratechery.com )

*****************************************************
AWS re:Invent, Structural Security, Containing Agents
*****************************************************

( https://stratechery.com/2026/aws-reinvent-structural-security-containing-agents/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2F3cy1yZWludmVudC1zdHJ1Y3R1cmFsLXNlY3VyaXR5LWNvbnRhaW5pbmctYWdlbnRzLyJdfSwiZXhwIjoxNzk4ODAxMzQ1LCJpYXQiOjE3OTYyMDkzNDUsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.CFu13WD3_wH0CZ4u8rFOyoYsPGV4y8Jy7rWsyye5sa4dgCPxq1yFqOvgCP6zwTAWWY0qbCjPvpnWu0i2A5Rfgw ) Wednesday, December 2, 2026

Good morning,

On Greatest of All Talk ( https://goat.passport.online/member/episode/okc-luka-and-point-nurk-the-cup-knockout-round-is-set-entering-the-darkness-in-d-c ) , Andrew and Adam discuss the sorry state of OKC, Luka Lakers drama, and preview the NBA Cup. Meanwhile, set your schedules for the next episode of Sharp China ( https://sharpchina.fm/member ) for a discussion about Nvidia CEO Jensen Huang’s appearance in front of Congress.

On to the Update:

AWS re:Invent
-------------

From ITPro ( https://www.itpro.com/artificial-intelligence/agentic-ai/trust-and-security-top-of-mind-as-aws-ceo-matt-garman-outlines-new-agentic-ai-strategy ) :

Amazon Web Services CEO Matt Garman thinks enterprises need a new “foundation for the agentic era” – and security is top of mind for the hyperscaler. During the opening keynote at AWS re:Invent 2026, Garman outlined a series of sweeping changes across the breadth of the company’s product estate. From the infrastructure and compute layer up to individual applications, AWS is very much all in on agentic AI…According to Garman, it’s AWS’ role and responsibility to help enterprises “understand and control” these issues before they burn money on dead-end projects or ending up in a sticky compliance-related situation.

First off, I will disclose that tomorrow’s Stratechery Interview is with Matt Garman; we actually recorded it last week, which you will definitely notice when it comes to one question in particular, which I’ll get to below. That noted, it is just as well that I recorded the interview early, because had I waited until after I watched the keynote ( https://www.youtube.com/watch?v=Q4zmoZfJdEs ) , it might have been overly fawning: I thought this was excellent, one of the best keynotes I’ve seen in a while.

Right off the top Garman hit on the same theme I wrote about yesterday ( https://stratechery.com/2026/eero-enterprise-the-ai-software-paradigm-the-middle-way-of-ai-software-disruption/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2Vlcm8tZW50ZXJwcmlzZS10aGUtYWktc29mdHdhcmUtcGFyYWRpZ20tdGhlLW1pZGRsZS13YXktb2YtYWktc29mdHdhcmUtZGlzcnVwdGlvbi8iXX0sImV4cCI6MTc5ODgwMTM0NSwiaWF0IjoxNzk2MjA5MzQ1LCJpc3MiOiJodHRwczovL2FwcC5wYXNzcG9ydC5vbmxpbmUvb2F1dGgiLCJzY29wZSI6ImZlZWQ6cmVhZCBhcnRpY2xlOnJlYWQgYXNzZXQ6cmVhZCBjYXRlZ29yeTpyZWFkIGVudGl0bGVtZW50cyIsInN1YiI6IjAxOTUxNmYxLWEzNDYtNzYxNC05ZTk2LWI2M2JkMTFmZTg1NiIsInVzZSI6ImFjY2VzcyJ9.wSmvPN0NSmWiiOV9Kzrrl55WZROWLbjzMD6306b-_dz2h0UT-t3RhqGjtgA13MSqtqw9VBpG1ZsAmrsBrcr_RA ) in terms of agents working fundamentally differently from humans:

VideoPress Video Player ( https://videopress.com/embed/W3sytRcP )

Until now, we’ve all designed and optimized technology primarily for one familiar interaction model, people interacting with software. But agents change that. They’re actually the new super users of our services, and they bring traffic patterns and load that our existing systems were just never built for. The implications of this are that the foundations of our software need to be re-architected for this future, and the tools and ways of working that we rely on need to be reinvented right along with those.

Just look at internet traffic. Most of the traffic on the public internet today is already agent driven, and that share is growing every single day. We’re not just predicting a world where infrastructure and agents are all intertwined, we’re actually already living it. Software, AI and cloud now all depend on one another. And questions like, how easily can an agent traverse my website and my docs and my application? Those have now emerged as critical design questions.

And this is why you want all of the systems to work together seamlessly, to be co-designed so that you can achieve the best outcomes. At AWS, we’re building the technological foundation for the agentic era, the foundation that allows you to build anything that you can imagine. It’s a platform that looks a little bit like the following.

Garman went on to describe AWS’s offering as a full stack, from chips to data to inference to agents to security; that, conveniently enough, was how the keynote was organized, and it was impressive how cohesive the whole thing felt, particularly as various announcements made callbacks to what was made possible through offering the entire stack. Of course Amazon needs to deliver, but this felt like an organization that is extremely aligned and building exactly what is necessary for a world of agents.

Presented by

This past weekend, agents participated in one of the biggest rituals of consumer commerce: Black Friday. Data from Link ( https://link.com/ ) , Stripe’s digital wallet for consumers and agents, reveals some familiar spending patterns and some new ones.

Consumer spending typically dips on Thanksgiving, but agentic spending didn’t. Agents, it turns out, don’t take breaks for holiday dinners.

On Black Friday, agentic spending through Link nearly doubled (+95%) compared with the previous Friday. Shopper numbers grew 49%, and one-third were making their first-ever agentic purchase.

Retail’s share of agentic spending was double its October average. Read the full analysis ( https://x.com/ernietedeschi/status/2126761033972727947 ) from Stripe’s Chief Economist.

Structural Security
-------------------

What was refreshing about Garman’s overall approach, particularly to security, was the absence of hysteria and an emphasis on old-fashioned problem solving. He established Amazon’s overall philosophy using one of AWS’s greatest innovations, Nitro, which offloads networking and hypervisor management to a dedicated chip, leaving the rest of a server available to customers. This is a big efficiency driver, as none of that needs to run on the host system, meaning AWS can house more customers per server; it’s also a win for security:

VideoPress Video Player ( https://videopress.com/embed/wtNpcSSa )

Security is not just something we talk about. It’s built into the core foundation of the technology that we deliver. Take for example, the AWS Nitro system. Nitro is a collection of hardware and software systems that offload key tasks from the hardware that’s running your workload to dedicated infrastructure. Nitro provides a high performance foundation that anchors all of our AWS infrastructure with industry leading security and it serves as our core root of trust. Nitro has been standard on every EC2 instance that we’ve launched since 2018.

Nitro has also shielded customers from some of the most extreme vulnerabilities the industry has seen, including things like hypervisor vulnerabilities or CPU side-channel attacks. And it enables us to mitigate any new issues that come up with little to no action required by you as the customer. This peace of mind is what Nitro provides to you, and it’s what we mean by secure by design.

In fact, one of the most important design principles that’s enabled by Nitro is one that I don’t actually think many people fully appreciate. Because of the unique isolation that Nitro provides, even Amazon employees don’t have access to customer data on a server. We call this Zero Operator Access, or ZOA. And we can provably attest that no other customers, not AI labs, not the AWS employees operating our services can access your data. And this isn’t just a policy we have. It’s something that we technically designed into the Nitro system. We simply cannot access your data. No other cloud provider has this capability.

Garman went on to announce a new version of Nitro that dramatically increased bandwidth in particular, addressing one of the longstanding concerns about Nitro in an AI environment; the part I want to highlight, however, is the concept of structural security. AWS’s guarantee of ZOA isn’t predicated on policy, but rather on the way the system is architected: Nitro, which AWS controls (and thus has access to), is outside of the system the customer uses, which is why AWS can credibly say they can’t access the system, in the way other cloud providers, who run a hypervisor on the system itself, cannot say.

Where this concept of structural security came up in terms of agents was the announcement of AWS Greenlight:

VideoPress Video Player ( https://videopress.com/embed/4xdMKQKx )

You want certainty around how your agents will behave when they run. You want to know that your agent will do exactly what it’s meant to do, but nothing else. That it will never move money without approval. That it will never share customers’ personal data, that it will never access data that it doesn’t have permission to. If you had this certainty, you could trust agents to do a lot more complex work. But it turns out that ensuring the certainty of agentic behavior while still allowing them to work dynamically is actually a really hard problem…With millions of combinatorial scenarios, a non-deterministic system makes it really hard to ensure that you get an outcome that meets all of your constraints.

Now, one technology that’s great at solving a really complicated system of constraints is called automated reasoning. Automated reasoning is a field of computer science and AI that uses mathematical logic and algorithms to prove, disprove, and analyze statements and systems of behavior with absolute certainty. Now this is different than reasoning by testing like you might do with traditional software tests or reasoning through statistical probability like you might do with an LLM. Let’s take for an example a simple math problem like x plus y equals y plus x. Now if you were to exhaustively test every possible value to see if this is always true, it would, of course, take forever. You’d actually never complete it on any computer, of course. But if you could reason over this like a logic puzzle, suddenly this is a problem that almost any high school math student could solve. Now, this is what automated reasoning can do. It creates these logical representations of problems, and then it verifies those properties at machine speed, but, of course, for much larger and more complicated problems than this one…

That is why today I’m excited to announce AWS Greenlight. Greenlight is the first of its kind automated reasoning service that keeps your agents definitively within bounds and on task…It looks across all of those rules that you’ve defined for your agent, and it understands how all those rules interact and where they might possibly contradict each other to find any possible scenarios in which rules could be broken. This allows you to determine if you have a set of rules that will get you the outcome you’re looking for or if you need to go make further refinement. Once you have all the rules defined, you need a way to enforce them. Greenlight deploys agent rules to an enforcement engine that runs outside of your agent’s harness, whether that’s attached to a gateway or a sandbox, so that the rules can’t be tampered with by your agent.

To return to yesterday’s Update, this is a compelling example of building down: instead of simply getting an agent to work, Amazon can examine every possible outcome of an agent’s behavior, given the rules in place, and ensure they are all permitted; critically, it enforces those rules deterministically outside of the agents’ sandbox. In other words, AWS isn’t pursuing a futile goal of “aligning” an agent to just magically have the right moral code ( https://stratechery.com/2026/write-things-down/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L3dyaXRlLXRoaW5ncy1kb3duLyJdfSwiZXhwIjoxNzk4ODAxMzQ1LCJpYXQiOjE3OTYyMDkzNDUsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.pGlrVz9ce0DmzziftlJYYV8XFI9ShplY60JiC9wCmhWz_UTsEwasOZaYb_k7SvBfqz4FHDtyXVbN_ZisYuMdVw ) , whatever that might be; rather, it is creating structural security that gives agents freedom to do what only LLMs can, while deterministically cutting off what they cannot do.

Ergo
----

This is the announcement that I wasn’t briefed on before my interview with Garman, which (hopefully) makes my question about Amazon ever building a compelling model feel completely out of place. From CNBC ( https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html ) :

Amazon will release a new open-weight artificial intelligence model that software developers can run anywhere, as businesses face a possible U.S. crackdown on the use of Chinese alternatives. The launch gives Amazon Web Services customers a U.S.-made open-weight option as the cloud giant battles Microsoft, Google and CoreWeave to provide computing power and services to companies building and running AI…

AWS customers are eager for open-weight models from the U.S., “given all the uncertainty around security and regulation and supply chain access,” said Peter DeSantis, a senior vice president leading the company’s artificial general intelligence unit. ”‘Will I even have access if I use a non-U.S. open-weight model in three months, six months?’ And so, certainly a bunch of angst with our customers.”

Ergo kind of came out of nowhere, particularly after reports this summer ( https://futurism.com/artificial-intelligence/amazon-ai-division-failure-nova ) that the company had “gutted” its frontier AI teams after its last model, Nova, was a flop. DeSantis, who introduced the model, made a compelling case that Ergo is pretty good, and not benchmaxxed, highlighting Ergo’s performance on non-public evaluations Amazon itself uses in its retail business to test model performance. Of course it’s worth taking such claims with a grain of salt, particularly given Nova, but initial X reaction seems positive.

And that’s the thing: there was reaction on X because you can simply go to Hugging Face ( https://huggingface.co/Amazon-FMR/Ergo ) and download the weights and try it out! That is definitely a departure from Amazon’s approach with Nova, and honestly, I felt an incredible sense of relief when DeSantis made the announcement. He wasn’t shy about the China factor, either:

VideoPress Video Player ( https://videopress.com/embed/5Fb4G79j )

We know there’s one more thing you’re looking for. You’re looking to control your AI. This is one of the reasons customers are increasingly excited about open-weight models. Whether you want to run it on your hardware or customize it with your own data, having access to the model weights puts you in control of AI. And increasingly, customers are looking to move their workloads to open-weight models.

But as we just saw, for the type of work most of our customers are doing, this really means moving to a small number of models provided by a small number of companies, most of which are based in China. And this creates some concerns for customers. Customers are worried about continuity of supply, security, new regulations. And customers have told us that they want a competitive open model from a partner they trust. And that’s why I’m excited to tell you Ergo is an open weights model.

It’s so important to have another U.S. open weights provider in the game. Indeed, the ripple effects of Ergo, particularly if it is in fact the best U.S. open model, could be big: maybe Meta makes Muse Wonder available sooner than it otherwise might have, for example.

More broadly, however, this very much does fit Amazon’s overall strategy. Right now compute is a market defined by scarcity, but Amazon is planning for a world defined by abundance, where compute is a commodity, which means that profit is not a function of differentiation but rather cost structure; to that end, the surest way to lock in a superior cost structure is to control your most costly inputs. Amazon has done that with chips, and now they are doing that with models; to circle back to the full stack argument, AWS is making the case that while you can run Ergo anywhere, it will run fastest and cheapest on Trainium. To that end, if Ergo is good, it’s great news for Amazon; it’s also great news for every company that isn’t a frontier lab, and, I strongly believe, for humanity generally.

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
Click here ( https://stratechery.passport.online/member/unsubscribe?unsub=https%3A%2F%2Fstratechery.passport.online%2Fapi%2F1.0.0%2Fusers%2FCLKjCtDhPT8bsKnDAgUcu%2FchannelOptOut%3Faccess_token%3DeyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZS9hcGkvMS4wLjAvdXNlcnMvQ0xLakN0RGhQVDhic0tuREFnVWN1L2NoYW5uZWxPcHRPdXQ_Y2hhbm5lbD1lbWFpbFx1MDAyNnJlZGlyZWN0X3VyaT1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRm1lbWJlciUyRnVuc3Vic2NyaWJlIl19LCJleHAiOjE3OTg4MDEzNDUsImlhdCI6MTc5NjIwOTM0NSwiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJtZW1iZXI6d3JpdGUiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.YBVtLQxuphMQJOWSSLTUk8uABAJBISTFKZZcQf9nTghQ4nblLehW1KYPO_nUiyjk8G1kpXQINsPSEo5_gMgakQ%26channel%3Demail%26redirect_uri%3Dhttps%253A%252F%252Fstratechery.passport.online%252Fmember%252Funsubscribe ) to unsubscribe.

© 2026 Stratechery LLC ( https://www.stratechery.com ) , 2093 Philadelphia Pike #9930, Claymont DE 19703

---

## Links found in email

- https://stratechery.com/2026/aws-reinvent-structural-security-containing-agents/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2F3cy1yZWludmVudC1zdHJ1Y3R1cmFsLXNlY3VyaXR5LWNvbnRhaW5pbmctYWdlbnRzLyJdfSwiZXhwIjoxNzk4ODAxMzQ1LCJpYXQiOjE3OTYyMDkzNDUsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.PbTGGG3PG2IvBMT1Gwrw1ruIX7QuaEC5f5HysTT2e-9lGgZ3fvtQ2dYyT0Oiykuc_Wn4MPczvAAjQI4D-RonQQ
- https://stripe.com
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFCI1fPORdt22awGwo8qMcbg.-vLPEld9PewmItciEM8QYw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFJq6vJr_F6yHx6KrLUj0ngE.pFQ7NPHY3eWDOlF4B382cA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFJvFmfuchsfkVA6WqwKVhsE.zDbSqZdz33AtM-i0pejIzA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFJnH5UwW-VO2Pb51l49ovTo.23D3jneVEm0kLO-DTtcutA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFNbJRHbb6Wqp4-TXlc_LDyA.cZvR4OK2WUo1eeuPxUfbHw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFAcOBDWOVxPt5u0fBNEh-cg.IOusdGIEGjEYE4Ddp_n9RA
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vd3d3LnlvdXR1YmUuY29tL3dhdGNoP3Y9UTR6bW9aZkpkRXM.DomnpqON_8fe_oiu8qpDsA
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFLAbQTfFiNrEpS6F_7PsxhA.Afs7RSz2pOoqkJtLYgMgEw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFMQIL4iBC2uHcGWJI_2uACE.tyNslKMIRiNYSlaSOwbyKw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFLejODrIerPm32eWhJUfNJE._CJd6GLitaT79Y0KRdcqkg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFOPdZhwwDUvOCHMFNk56Kh8.wAj5YOYwdc8sbaLsrTQOBw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFBXL6hpWLEAre4uFXgV4kyU.y2K8JztHxabKyaN3ctKCHg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFH1TDAz2TqqTPL7L5IpSaII.UN1NDLRNLkfC30FSLZHJ-w
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFBwXkiGFKlFubTi_xHPxGDg.XJcxSjcX0UmM1ysA2CWQOQ
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFIMb_R4kv_ygGQwChJ5_o3o.a9T9BIktv-FveijXWaRqfw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFKFwg9a9FB4tO73SK0iAmTo.zOj1TuqVxxSDL1T9ilgDwA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFMOIW_1WI0prvUH8tqsAFPY.3LV0HETu31qzG_5dXpgaaw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFCoG4EicNYnWYKqHLtEVw5Y.BoyDOGISvwKlfl5lcFfoWA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFCUb73AhMQJojlHrU2Xl42E.ExCCArd76iVES-HjXCP3gA
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vc3RyYXRlY2hlcnkucGFzc3BvcnQub25saW5lL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.q1tsnyL0v1uwU6-gQoyxsQ
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vc2hhcnB0ZWNoLmZtL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnNoYXJwdGVjaC5mbSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.NU6bmeExoRQ669abM5pPog
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vZGl0aGVyaW5nLnBhc3Nwb3J0Lm9ubGluZS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZkaXRoZXJpbmcucGFzc3BvcnQub25saW5lJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.JB-ygGOkqZxFruijzWpZ6g
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vc2hhcnBjaGluYS5mbS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZzaGFycGNoaW5hLmZtJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.NB8QOjyICJJgnTlabXwdXQ
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vZ29hdC5wYXNzcG9ydC5vbmxpbmUvbWVtYmVyL3BvZGNhc3Q_dXJsPWh0dHBzJTNBJTJGJTJGZ29hdC5wYXNzcG9ydC5vbmxpbmUlMkZmZWVkJTJGcG9kY2FzdCUyRkNMS2pDekxKblhzSFJVRlBxWjJLOQ.jrOvTGO_PWibwUdBcaL63g
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vYXNpYW5vbWV0cnkucGFzc3BvcnQub25saW5lL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRmFzaWFub21ldHJ5LnBhc3Nwb3J0Lm9ubGluZSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.cHM_T5wYrvxqcaEvHC-Srw
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFGh0dHBzOi8vc3RyYXRlY2hlcnkucGFzc3BvcnQub25saW5lL21lbWJlci9sb2dpbj9lbWFpbD1jbWF0ZWN1biU0MGdtYWlsLmNvbQ.u3uXVAqrxp40ymk_e5-hzw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaI2a4QDdOGsJ3lPmxtzFDPI94Jyxjp7mPpcC3d4CYk.I_5Aak9dl7kC7QbP1I5STg
