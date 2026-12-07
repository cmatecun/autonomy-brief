---
source: stratechery
from: Ben Thompson <email@stratechery.com>
subject: "Encryption and AI, Elliptic-Curve Cryptography, NSA Nationalization (Stratechery Update 12-7-2026)"
date: 2026-12-07T11:02:47.000Z
extracted: 2026-12-07T14:08:12.076Z
---

# Encryption and AI, Elliptic-Curve Cryptography, NSA Nationalization (Stratechery Update 12-7-2026)

**From:** Ben Thompson <email@stratechery.com>  
**Date:** 2026-12-07T11:02:47.000Z

---

A cryptography primer, including what we do and do not know about recent breakthroughs, and how the NSA's privileged position is fundamentally changing.

View in browser ( https://stratechery.com/2026/encryption-and-ai-elliptic-curve-cryptography-nsa-nationalization/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2VuY3J5cHRpb24tYW5kLWFpLWVsbGlwdGljLWN1cnZlLWNyeXB0b2dyYXBoeS1uc2EtbmF0aW9uYWxpemF0aW9uLyJdfSwiZXhwIjoxNzk5MjMzMzY3LCJpYXQiOjE3OTY2NDEzNjcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.2HUNjbhccZ1FRdQzFqrv5jLYTBUQWQblmj4vqIIQ2oMWtZWpa53VtdYzzchJrJ7-J4YvPTXbwQpWvEVXQ8LPyw ) *Presented by* ( https://stripe.com )

( https://stratechery.com )

*******************************************************************
Encryption and AI, Elliptic-Curve Cryptography, NSA Nationalization
*******************************************************************

( https://stratechery.com/2026/encryption-and-ai-elliptic-curve-cryptography-nsa-nationalization/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2VuY3J5cHRpb24tYW5kLWFpLWVsbGlwdGljLWN1cnZlLWNyeXB0b2dyYXBoeS1uc2EtbmF0aW9uYWxpemF0aW9uLyJdfSwiZXhwIjoxNzk5MjMzMzY3LCJpYXQiOjE3OTY2NDEzNjcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.IOlJHttAcPn9m1oNs9W4_I4r3bnrlW5SnQlmRRO9C6keUq65gJyBFCt6PslBmRKXwICmBrTrOLOOTPhZts3Ikw ) Monday, December 7, 2026

Good morning,

On last Thursday’s Sharp Tech ( https://sharptech.fm/member/episode/the-future-of-shopping-the-folly-of-imitating-amazon-q-a-on-cryptography-concerns-anthropic-advertising ) , we went deep on the future of e-commerce, cryptography, and whether or not Anthropic is sabotaging code. Then, on Sunday’s subscriber-only episode ( https://sharptech.fm/member/episode/subscriber-mail-neon-and-ergo-agent-only-websites-ai-and-cognition-disrupting-school-college-football ) , we discussed Neon and Ergo, and AI in education.

It’s the holiday season, which is a great time to remind you that you can give the gift of Stratechery ( https://stratechery.passport.online/member/gift ) ! There are one month, six month, and one year options, and we can deliver the gift on Christmas Day.

On to the Update:

Encryption and AI
-----------------

From NextGov ( https://www.nextgov.com/cybersecurity/2026/12/nsa-urges-faster-shift-quantum-resistant-encryption-national-security-systems/417516/ ) :

The National Security Agency on Wednesday urged federal agencies and the companies that supply national security systems to speed up their shift to quantum-resistant cryptography, warning that adversaries are already collecting encrypted information in hopes of one day being able to read it.

In a notice ( https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ ) to system owners, operators and vendors⁠, NSA said leading artificial intelligence companies had privately alerted the government to discoveries affecting some cryptographic systems in use today.

Anthropic and OpenAI released a joint statement ( https://www.anthropic.com/news/joint-statement-cryptography ) :

In recent months, while testing unreleased models, researchers at Anthropic and OpenAI separately found weaknesses in some of the cryptography that protects the internet. The weaknesses are in the underlying mathematics and have always existed. These findings do not affect NIST’s post-quantum standards and they aren’t an immediate threat to the public.

We promptly reported these weaknesses to the US government and have been working closely with them since then, including close consultation on what to disclose and when, while emphasizing the need to move responsibly and quickly. The government referred to these discoveries in its December 2 announcement ( https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/ ).

Encryption, broadly speaking, is about securing digital information such that it cannot be read without a cryptographic key. One way to send encrypted data is to use symmetric encryption with a key, ideally one that is randomly generated; for the recipient to read the data, they need that key, which is used for both encryption and decryption. This is extremely secure — although, when it comes to cryptography, what is notable is that it’s impossible to prove total security; measurements are based on how computationally difficult it is to break using all known algorithms, but there might be algorithms we don’t know about.

The problem with this form of encryption is the initial key exchange: how do you securely give someone a key, particularly if that someone is, say, an e-commerce store, or a friend in a group chat? You need a way to “insecurely” give your counterparty a key so that you can securely do a key exchange for symmetric encryption, or verify who owns a key, which is where RSA (Rivest-Shamir-Adleman) and ECC (elliptic-curve cryptography) come in.

With RSA, you create two keys, one private, and one public. The private key goes into an algorithm that produces the public key, which can be shared publicly; the sender then encrypts their communication with a symmetric key generated from the public key, and that encryption can only be unlocked by the private key. The reason this works is math. RSA is about integer factorization: two very large prime numbers are used to construct the private key, and then multiplied together to make part of the public key; that number is so large that it is very difficult to figure out what those factors are.

ECC works a bit differently: there are also private/public key pairs, but each party combines their private key with their counterpart’s public key to make a new key unique to their connection; given that both sets of keys are based on the same underlying elliptic curve, they will both produce the same shared secret, which is used to produce a symmetric key. As for the math, the private key specifies how many times a publicly known starting point on an elliptic curve is added to itself. Like with RSA, computing the public key is computationally trivial; backing out the private key is extraordinarily difficult. That’s why your phone can make a key, but the largest supercomputers on earth would need thousands of years to figure out what it is.

Elliptic-Curve Cryptography
---------------------------

Meanwhile, from Google Security ( https://blog.google/security/keeping-https-connections-safe-in-chrome/ ) :

Chrome has been making substantial progress towards advancing PQC across the web for over a decade, and is working to shift the ecosystem at a further accelerated pace to reflect increased urgency.

As of March 15, 2027, Chrome intends to stop trusting Certification Authority (CA) keys using ECDSA P-256 (secp256r1). Websites whose certificates chain to a P-256 CA will need a new certificate to stay trusted by default in Chrome. The new certificate must be issued by a CA that does not use an ECDSA P-256 key, ideally one that is CNSA 1.0 compliant. After that date, Chrome will display a full-page interstitial to users visiting sites using TLS certificates that chain to an ECDSA P-256 CA.

From an NSA Cybersecurity Advisory ( https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF ) that also came out late last week:

Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).

It is, frustratingly, very difficult to know exactly what is going on; what seems likely from these two items in particular is that the issue is centered in elliptic-curve cryptography: Chrome will no longer trust certificate authorities using P-256, and the NSA is recommending that organizations not use any ECC other than P-384 or P-521.

First, some explanation on those numbers: for P-256, 256 is the number of bits needed to represent the underlying prime field of the elliptic curve; P-384 and P-521 are much larger fields, which makes backing out the private key that much harder. The computation necessary to break ECC is thought to have O(n^1/2) complexity, which means that P-256 has 128-bit equivalent security, which is considered the gold standard.

To that end, one theory about the recent breakthrough is that an algorithm has been discovered that reduces that complexity to O(n^1/3), which reduces P-256 to ~85-bit security; given that every bit doubles the amount of computation necessary to compute a private key, this is a substantial decrease (seven trillion-fold, although the amount of compute required is still too large for anyone but nation-states). It was also proven to be theoretically possible in 2013, but it required O(n^2/3) precomputation, which means it would actually take longer than the known O(n^1/2) techniques. That also means that, if this theory is correct, P-384 is now the 128-bit security option.

The big unknown is the nature of this discovery. Specifically, does it apply to all elliptic curves? Different curves have different properties; Bitcoin uses a 256-bit elliptic curve (secp256k1), but that curve is different than P-256. Does this discovery affect its curve? And, given that the NSA is involved, there is a third possibility that has to be taken seriously: was P-256 always compromised, or alternatively, did the NSA actually figure out how to break it a long time ago?

These aren’t outlandish thoughts, above and beyond the NSA’s well-documented history of seeking to weaponize or compromise encryption. In the case of P-256, the curve is y^2 = x^3 – 3x + b; b is a coefficient that determines the mathematical shape of the curve, and the seed from which b was derived came from the NSA! Anthropic, interestingly enough, figured out where that seed came from earlier this year ( https://www.anthropic.com/research/ecdsa-curve-origins ) :

In under half an hour, Claude discovered the origins of the NIST P-192, P-224, P-256, P-384, and P-521 seeds. None of them were the results of any hash algorithm at all, but rather the output of the C library’s lrand48 random-number generator, seeded with a Unix timestamp…

This is not a cryptographic break, new attack, or weakness in the ECDSA curves. In fact, this makes us more confident the curves were chosen without any backdoors or intentional weaknesses. For many years, people have been suspicious of the origins of the NIST curve parameters. They were presented to NIST without any mention of how they were chosen, leaving people wondering if they may have been chosen to have deliberate backdoors in them. These findings make that much less plausible. The seeds were generated in a very simple way: a common pseudorandom number generator initialized from the clock, which anyone can now reproduce. That leaves much less room for subversion and that we can be confident the parameters are secure.

At the same time, as Anthropic notes, the seed that was chosen wasn’t the first viable one that was generated; the fact the seed came from a standard Unix function makes it less likely it was deliberately chosen to make the curve weak, but it can’t be ruled out.

What is perhaps more notable is that the NSA stopped using P-256 itself in 2015, citing quantum risk (which is real: quantum computing breaks both RSA and ECC); there was speculation at the time ( https://eprint.iacr.org/2015/1018 ) that the NSA actually broke P-256 then (or figured out how to reduce complexity without all of the pre-computation), but has been keeping the secret to itself, until the labs found the same weakness. Again, though, is that weakness unique to P-256, or to ECC generally? If it’s the latter, why shouldn’t we expect further algorithmic breakthroughs that make breaking P-256 trivial, and by extension threaten P-384? The long and short of it is we don’t know, but the uncertainty was enough to send Bitcoin crashing.

Presented by

Stripe Economics recently looked at the rise of the solopreneur ( https://www.stripeeconomics.com/p/the-age-of-the-solopreneur?utm_source=stratechery&utm_campaign=paid-newsletter ) and found that more than twice as many solopreneurs earned over $1 million in 2025 as in 2023 and three times as many crossed $5 million and $10 million.

Usually building a company requires figuring out what to build, coding it, pricing it, marketing it, selling it, and operating it. But give one person agents and suddenly it’s a viable business.

That doesn’t mean agents can run every part of a business, or that every solo founder is suddenly going to build a massive company. But it does suggest a meaningful change in what one person can plausibly attempt.

The Internet lowered the minimum viable size of a company. AI may be raising the maximum revenue of a one-person company.

You can read more about the workings of the Internet economy over at Stripe Economics ( https://www.stripeeconomics.com/?utm_source=stratechery&utm_campaign=paid-newsletter ) Substack.

NSA Nationalization
-------------------

From Reuters ( https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/ ) on Sunday:

The US National Security Agency is weighing sweeping restrictions on AI-powered cryptography research by AI companies, according to two people familiar with the matter, amid mounting concern over the ability of AI to find weaknesses in the encryption algorithms that underpin ​the digital economy.

The potential rules include requiring US government-issued security clearances for sensitive cryptography work by people in the AI industry and steps to limit the ability of commercial AI users to find weaknesses ‌in cryptographic algorithms, according to the sources, who spoke on condition of anonymity. As part of the effort, the NSA is considering a requirement that the spy agency get a first look at any significant findings in AI-backed code-breaking work, the sources said.

Alphabet’s Google, OpenAI and Anthropic already have paused AI-powered cryptography research at the request of the NSA, the sources said. Google effectively brought its cryptography research to a standstill in November, the sources said. Anthropic has been in a holding pattern on such work since October, according to one of the sources.

Christopher Soghoian, who worked for a decade in Senator Ron Wyden’s office on technological issues, including cryptography, wrote on his blog ( https://soghoian.net/blog/silence-at-nist-panic-on-x/ ) :

Only those with access to classified information can say whether NSA knew about these vulnerabilities ahead of time, and that is the question underneath all of this. NSA claims to be the largest U.S. employer of mathematicians. The last U.S. codebreaking successes documented in detail date from World War II. We have no idea what that army of mathematicians and cryptographers has done in the roughly eight decades since.

The Snowden disclosures revealed a lot about some of NSA’s activities: obtaining bulk access to global, unencrypted communications, hacking, and sneaking backdoors into hardware and standards. On codebreaking, they said very little. NSA’s codebreaking successes are the agency’s crown jewels and are among its most tightly guarded secrets, but presumably the hundreds of experts it employs to break codes have produced something over the decades.

If NSA previously discovered these vulnerabilities and kept them secret in order to exploit them, the rushed, expensive and potentially disruptive migration to post-quantum encryption now about to take place could have been avoided. While the migration was already underway, industry thought they had a lot more time. And given the impact on the U.S. and global economy, let alone global security if these vulnerabilities are exploited before they are fully patched, the decision to keep a vulnerability secret should involve people outside the intelligence agencies and the national security apparatus.

Again, we don’t know what the NSA knew, but this point touches on what I think is one of the more important big-picture takeaways from this news. I see no reason to doubt that the NSA employed the most mathematicians in the U.S., nor that they produced genuine exploits and backdoors. No matter how many mathematicians the NSA has, however, the numbers pale in comparison to how many mathematicians the frontier labs have — at least once you start considering AI as infinite mathematicians able to work and iterate endlessly. Moreover, those mathematicians have proven to be remarkably proficient in teasing out underlying structures in math problems thought to be impossible; that’s exactly how this sort of encryption is likely to be broken, as underlying relationships are uncovered which are themselves much more efficiently solvable. In short, the NSA used to have the most code-breaking resources; now it finds itself a mere “customer” of the frontier labs.

There is a historical precedent for this sort of shift in terms of the government’s relationship to technology. When the tech industry started ( https://stratechery.com/2026/obituaries/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L29iaXR1YXJpZXMvIl19LCJleHAiOjE3OTkyMzMzNjcsImlhdCI6MTc5NjY0MTM2NywiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJmZWVkOnJlYWQgYXJ0aWNsZTpyZWFkIGFzc2V0OnJlYWQgY2F0ZWdvcnk6cmVhZCBlbnRpdGxlbWVudHMiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.HFUQA0WZ_WMz0RrUih7RHU-loyrOvQEVUi76IUnmBIKFDe0kFuAh7ldf118tDjpQJg6LZez9t0-B07KoEMLB-g ) , its primary customer was the government; over time, however, it was the civilian market that was massively larger and which provided the scale to leverage the tech industry’s massive R&D costs. A huge part of the government’s successful defense modernization in the 1980s was about tapping into technology that was built for everyone, as opposed to being purpose-built for the government.

That was about demand; what is happening with AI is about supply. It used to be that the government cared the most about encryption, so they employed the most mathematicians; now the frontier labs can scale mathematical work with compute. The scale changes the relationship between these companies and the government completely.

The NSA, I think it’s safe to say, doesn’t like that very much, and while it doesn’t appear to have any statutory authority to restrict the labs, the labs seem unlikely to push back. The problem, however, is that at the end of the day, this is all math, and you can’t monopolize math (and encryption source code specifically is protected speech). What the frontier labs can do today, open source models, or non-public Chinese models, will be able to do in the future (whether this year or in five years, it will happen). That means that a freeze is actually a bad idea: this is an area where being aggressive is the best defense: the only way to a truly secure future is to understand the extent to which, as the Anthropic-OpenAI joint statement put it, “The weaknesses are in the underlying mathematics and have always existed.”

What does seem clear is that the NSA is determined that such work happen under its control, which is to say we seem to be on the verge of a soft nationalization of the labs, at least in terms of encryption work. I can’t say I’m super pleased about that, but it’s also an inevitability that I’ve been predicting ( https://stratechery.com/2026/anthropic-and-alignment/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2FudGhyb3BpYy1hbmQtYWxpZ25tZW50LyJdfSwiZXhwIjoxNzk5MjMzMzY3LCJpYXQiOjE3OTY2NDEzNjcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.EZzIGLkvxHqNeCgxeYsh9FWOU9siStYXuXWQxt5pfZSPKPXiMkrOUqnbZhpc54hCApXflZPTuH6RGFfWHlyLeg ).

What is discouraging is the quickly developing precedent that everyone is left in the dark about what exactly is going on. We are, without question, living in unprecedented times; transparency about that reality — even if it’s bad — will make it easier to adjust, and ultimately, by virtue of being open, make it more likely we find solutions that serve everyone, not just the spooks.

More importantly, however, the openness — or at least the dispersion — is inevitable, because compute — and math — are not monopolizable. You can make the case that the NSA has a role to play in managing the transition to this new reality; my worry is that the agency’s priority will be to preserve a privileged position that is no longer sustainable thanks to the commoditization of the intelligence it used to keep for itself.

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
Click here ( https://stratechery.passport.online/member/unsubscribe?unsub=https%3A%2F%2Fstratechery.passport.online%2Fapi%2F1.0.0%2Fusers%2FCLKjCtDhPT8bsKnDAgUcu%2FchannelOptOut%3Faccess_token%3DeyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZS9hcGkvMS4wLjAvdXNlcnMvQ0xLakN0RGhQVDhic0tuREFnVWN1L2NoYW5uZWxPcHRPdXQ_Y2hhbm5lbD1lbWFpbFx1MDAyNnJlZGlyZWN0X3VyaT1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRm1lbWJlciUyRnVuc3Vic2NyaWJlIl19LCJleHAiOjE3OTkyMzMzNjcsImlhdCI6MTc5NjY0MTM2NywiaXNzIjoiaHR0cHM6Ly9hcHAucGFzc3BvcnQub25saW5lL29hdXRoIiwic2NvcGUiOiJtZW1iZXI6d3JpdGUiLCJzdWIiOiIwMTk1MTZmMS1hMzQ2LTc2MTQtOWU5Ni1iNjNiZDExZmU4NTYiLCJ1c2UiOiJhY2Nlc3MifQ.RsFeJuivahobP3IsN4EY7NsuZEH3G1pf6tJOqjrBhotNFiOwNJuz7KeHGE6Onsqx5-uhcu4yICg0NWH15d3dsw%26channel%3Demail%26redirect_uri%3Dhttps%253A%252F%252Fstratechery.passport.online%252Fmember%252Funsubscribe ) to unsubscribe.

© 2026 Stratechery LLC ( https://www.stratechery.com ) , 2093 Philadelphia Pike #9930, Claymont DE 19703

---

## Links found in email

- https://stratechery.com/2026/encryption-and-ai-elliptic-curve-cryptography-nsa-nationalization/?access_token=eyJhbGciOiJFUzI1NiIsImtpZCI6IkxzanFRcEhoMUJUdmU0djJQUUVuejIiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJzdHJhdGVjaGVyeS5wYXNzcG9ydC5vbmxpbmUiLCJhenAiOiJIS0xjUzREd1Nod1AyWURLYmZQV00xIiwiZW50Ijp7InVyaSI6WyJodHRwczovL3N0cmF0ZWNoZXJ5LmNvbS8yMDI2L2VuY3J5cHRpb24tYW5kLWFpLWVsbGlwdGljLWN1cnZlLWNyeXB0b2dyYXBoeS1uc2EtbmF0aW9uYWxpemF0aW9uLyJdfSwiZXhwIjoxNzk5MjMzMzY3LCJpYXQiOjE3OTY2NDEzNjcsImlzcyI6Imh0dHBzOi8vYXBwLnBhc3Nwb3J0Lm9ubGluZS9vYXV0aCIsInNjb3BlIjoiZmVlZDpyZWFkIGFydGljbGU6cmVhZCBhc3NldDpyZWFkIGNhdGVnb3J5OnJlYWQgZW50aXRsZW1lbnRzIiwic3ViIjoiMDE5NTE2ZjEtYTM0Ni03NjE0LTllOTYtYjYzYmQxMWZlODU2IiwidXNlIjoiYWNjZXNzIn0.1a9wK-h6iUE488G8t8S6n5imj5tbJjFLoHVRNixoZ2PdB7eW01kaev240ihWEJ0M_JAe12rBJtI0wdSq4HWHvg
- https://stripe.com
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFqLi7bHtDysVotQhyfwA66k.MOdLX1eCxxX-wxjRfGqwjw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFpq6vJr_F6yHx6KrLUj0ngE.LKnCXB6UuCvPheJr1kfmpw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFpvFmfuchsfkVA6WqwKVhsE.Kh67nX3Mf6IlI-PEX8QYMg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFsMsDYPpQo3VT8KaWU8nB5Q.MsWE4JoGIg73GYtJeuc6Vw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFl615CyOfwffBydUkI44Z74.2vvvJ6hl-gsw98GNR_oEkQ
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFshA0KRPEqkXlALl6Bmsil8.9MHP99aXFkzyhu0nFGLiuA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmlYj6dFD3XRC8eip2HlqnI.oARUIqcWZBO1jSJsvvWiPA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFnpq2pfevP2gvoGUCcC97WU.b8h1Nap4T9aCB1sheLbxoA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFk3Bt6jAUI3gu9rYYME_ZLI.Zg501dXS2mQMXk33rfj7fg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFuXyRABV7KPSA--66rcByaQ.DLQdwW6XlSWNXr-sdz0DFA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFnJbnlMTGrUyUS4iR-c1TOU.-pBMTk2VbO1tsyR0wMltmA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFpGM3ZU-z_2gtnieJN278ck.2fd_c08WAeDkbfXorTmycA
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFt8z2p7fB_XI58_yPuIn8mo.GjQ6hRt1VQ--Xz7wTl1Idg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFk8USsbyU5HvLds0ImOSPuU.KCk3-lp61gx-svmnSEbLTQ
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFgTr0tnHd4NxsWe6D1vxKVw.CoA-0li-u3KVGCxzv4dbRg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFjG1Ool9vgrlVmAZjwNYcgs.G_mAHBs0my4eK9g00umSiw
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFngkpw5X3yEJO1G-N8nzpWI.IcoetY21PL24tkvIBhz3aA
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFt5T5KROFraPpwgtHhqyud4._a0y8S7HOoiExVgpzYM0_A
- https://stratechery.passport.online/c/AWGXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFs_yPXbc_Aua3Yf4Kiq_vRs.42O7f9PfoiNuolkq7KmZrg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFiUb73AhMQJojlHrU2Xl42E.8nYFbPcVYxGhOBYwQEZh9g
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmh0dHBzOi8vc3RyYXRlY2hlcnkucGFzc3BvcnQub25saW5lL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnN0cmF0ZWNoZXJ5LnBhc3Nwb3J0Lm9ubGluZSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.c9_EhatDPBBRLx_VWJ4BBg
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmh0dHBzOi8vc2hhcnB0ZWNoLmZtL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRnNoYXJwdGVjaC5mbSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.lft_bmVo4AO35qz91RJb-Q
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmh0dHBzOi8vZGl0aGVyaW5nLnBhc3Nwb3J0Lm9ubGluZS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZkaXRoZXJpbmcucGFzc3BvcnQub25saW5lJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.Os1vc2arQ4l3rg0JuYbE_Q
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmh0dHBzOi8vc2hhcnBjaGluYS5mbS9tZW1iZXIvcG9kY2FzdD91cmw9aHR0cHMlM0ElMkYlMkZzaGFycGNoaW5hLmZtJTJGZmVlZCUyRnBvZGNhc3QlMkZDTEtqQ3pMSm5Yc0hSVUZQcVoySzk.-OExsiRiXBX0Z99T9xqERA
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmh0dHBzOi8vZ29hdC5wYXNzcG9ydC5vbmxpbmUvbWVtYmVyL3BvZGNhc3Q_dXJsPWh0dHBzJTNBJTJGJTJGZ29hdC5wYXNzcG9ydC5vbmxpbmUlMkZmZWVkJTJGcG9kY2FzdCUyRkNMS2pDekxKblhzSFJVRlBxWjJLOQ.hqeuKB-8ZgQZJqrznttB8A
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmh0dHBzOi8vYXNpYW5vbWV0cnkucGFzc3BvcnQub25saW5lL21lbWJlci9wb2RjYXN0P3VybD1odHRwcyUzQSUyRiUyRmFzaWFub21ldHJ5LnBhc3Nwb3J0Lm9ubGluZSUyRmZlZWQlMkZwb2RjYXN0JTJGQ0xLakN6TEpuWHNIUlVGUHFaMks5.OWNG9vHXXeiICaSm4rLrbw
- https://stratechery.passport.online/c/AXWXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFmh0dHBzOi8vc3RyYXRlY2hlcnkucGFzc3BvcnQub25saW5lL21lbWJlci9sb2dpbj9lbWFpbD1jbWF0ZWN1biU0MGdtYWlsLmNvbQ.fZuBxZF_RdTn4W04tS2wxg
- https://stratechery.passport.online/c/AWOXFVDcfCRLGYaJYN8GubOwAaJQK6NmeOqIP9EpoLfcFjPI94Jyxjp7mPpcC3d4CYk.Hpkfb4FOq_ay9SJtay45Qw
