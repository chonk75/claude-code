
[2026-12-07 09:09] Daily AI Briefing
========================================

📅 Daily AI Briefing: December 7, 2026

🔥 Top Breaking Headlines

Cognition hits $78B valuation after a $3B+ raise — triple its May mark

F5 to buy Israeli AI-agent security startup Zenity for ~$700M

Baseten raises $3B at $30B as the AI inference market overheats

Eight tech giants issue a rare joint call to move to post-quantum cryptography

YouTube cuts fully AI-generated tracks from its music subscription royalty pool

🚀 Executive Summary

The money story dominates the day. Cognition, maker of the Devin coding agent, closed its third round of 2026 — more than $3B at a $78B valuation (הערכת שווי), per Bloomberg — up from $48B in September and $26B in May, with annualized revenue climbing from roughly $900M to over $1.4B in three months. Hours earlier, AI-inference firm Baseten raised $3B at $30B, 2.3x its June mark. Capital is pouring into the coding-agent and inference layers specifically, not the frontier labs — OpenAI reportedly had to cut a planned $30B raise to about $20B on weak demand.

Security and M&A form the second thread. F5 agreed to buy Zenity, a Tel Aviv- and New York-based AI-agent security firm founded by two ex-Unit 8200 engineers, for roughly $700M — its third AI-security acquisition in 15 months. It lands the same week eight of the largest tech firms (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle) jointly urged a faster move to post-quantum cryptography, with Anthropic disclosing it used unreleased Claude models to find real cryptographic weaknesses.

On the content front, YouTube began excluding fully AI-generated tracks from the shared pool that pays human artists — such tracks can still earn ad money — while Tidal prepares an outright ban from December 9. It's an early line in the sand over who gets paid when "nobody" made the song.



──────────────────────────────

🤖 New AI Models Spotlight

No new major frontier LLM was released or updated in the past 24 hours. The most notable recent model release is Amazon's Chronos-3.

Model: Chronos-3
Creator: Amazon (AWS / Amazon Science)
Released: Early December 2026
Capabilities: Time-series forecasting foundation model shipped in five sizes — Tiny, Mini, Small, Base and Large. It's the first Chronos version steerable with natural-language instructions. Amazon reports its Base and Large models top every compared model on three benchmarks (fev-bench, GIFT-Eval and TIME), and that even the smallest size beats Chronos-2. Available now on Hugging Face (amazon/chronos-3) and via the chronos-forecasting package; fine-tuning is marked "coming soon."

For context, the most recent frontier launches remain Google's Gemini 4 Live and Live Translate (Dec 2), OpenAI's GPT-6.2 Astra/Sol (Nov 17), and Anthropic's Claude Fable 5.2 and Mythos 5.2 (early-to-mid November).



──────────────────────────────

📰 Deep Dive: Verified News

━━━━━━━━━━━━━━━━━━━━
🔹 STORY 1
━━━━━━━━━━━━━━━━━━━━

📌 Headline: Cognition raises $3B+ at a $78B valuation, tripling its price in seven months

📝 Summary: Cognition, the startup behind the Devin coding agent, announced on December 3 that it raised more than $3 billion at a $78 billion valuation — 3x its $26B May round and up from $48B at its September Series E. The round was led by Avenir, Founders Fund, General Catalyst, Khosla Ventures and Lightspeed, its third raise of 2026, totaling over $6B for the year. CEO Scott Wu's company says annualized revenue run-rate jumped from nearly $900M in September to more than $1.4B now. It named NVIDIA, Goldman Sachs, Citi, NASA and the US Navy as customers. Bloomberg separately reported SpaceX had said it could acquire rival Cursor for $60B, underscoring how hot the coding-agent category has become.

🌐 Primary Source: Bloomberg (Dec 3, 2026)

✅ Verified Via: Dealroom, citybiz, Pulse2, FourWeekMBA, TechCrunch

━━━━━━━━━━━━━━━━━━━━
🔹 STORY 2
━━━━━━━━━━━━━━━━━━━━

📌 Headline: F5 to acquire Israeli AI-agent security firm Zenity for ~$700M

📝 Summary: Networking and security vendor F5 said it has agreed to acquire Zenity, an AI-agent security company with operations in Tel Aviv and New York, for roughly $700 million, disclosed via an 8-K filing. Zenity, founded in 2021 by ex-Unit 8200 engineers Ben Kliger (CEO) and Michael Bargury (CTO), tracks what each AI agent is authorized to do and what it can access, then blocks actions that drift from that task. F5 plans to fold it into a single AI-security platform spanning users, models and the agents enterprises build. It's F5's third AI-security buy in about 15 months, after CalypsoAI ($180M) and SurePath AI (~$50M). The move follows an October in which F5 stock had its worst day in 13+ years, falling ~20% on a weaker growth forecast as it spends to chase AI security.

🌐 Primary Source: F5 press release / SEC 8-K (Dec 2026)

✅ Verified Via: SecurityWeek, GeekWire, CyberScoop

━━━━━━━━━━━━━━━━━━━━
🔹 STORY 3
━━━━━━━━━━━━━━━━━━━━

📌 Headline: Nvidia-backed Baseten raises $3B at a $30B valuation as inference demand surges

📝 Summary: AI inference infrastructure startup Baseten announced a $3 billion Series G on December 3, valuing it at $30 billion. The round, co-led by Sands Capital and Altimeter Capital with Nvidia participating, was structured across two tranches at $26B and $30B valuations. That's roughly 2.3x the $13B it was worth at its June Series F, and the company says its annualized revenue run-rate has tripled since. Total capital raised now exceeds $5B; Baseten had raised $300M at a $5B valuation back in January. The deal, alongside Cognition's the same day, signals investors are betting hardest on the layer that runs AI models in production (היסק).

🌐 Primary Source: Bloomberg (Dec 3, 2026)

✅ Verified Via: Dealroom, citybiz, AIWeekly, FourWeekMBA



──────────────────────────────

📰 Deep Dive: Verified News (cont.)

━━━━━━━━━━━━━━━━━━━━
🔹 STORY 4
━━━━━━━━━━━━━━━━━━━━

📌 Headline: Eight tech giants issue rare joint statement urging a shift to post-quantum cryptography

📝 Summary: On December 2, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle published a rare joint statement backing the US government's push to adopt NIST post-quantum cryptography standards faster. The timing is pointed: Anthropic disclosed it used unreleased Claude models to find genuine cryptographic weaknesses, building on earlier research in which a Claude model broke a weakened 7-round version of AES and found a flaw in HAWK, an experimental post-quantum signature candidate. Outside cryptographers and Anthropic agree deployed systems don't yet need to change key sizes, but the labs are signaling that AI is now a real tool for probing encryption. AP-syndicated coverage framed it as industry lining up behind a federal call to upgrade encryption as quantum and AI risks mount.

🌐 Primary Source: OpenAI.com joint statement (Dec 2, 2026)

✅ Verified Via: Associated Press (via CTV News, Spectrum News), Anthropic, LiveScience

━━━━━━━━━━━━━━━━━━━━
🔹 STORY 5
━━━━━━━━━━━━━━━━━━━━

📌 Headline: YouTube to exclude fully AI-generated tracks from music subscription payouts

📝 Summary: YouTube began rolling out a change on December 4 that excludes fully AI-generated tracks from the shared subscription pool that pays human artists, per its own blog post and Axios. YouTube's Waleed Diab said such tracks can still potentially earn ad revenue, but won't draw from the royalty pool funded by paid subscriptions. The policy keeps AI-assisted ("partly AI") work eligible — AI involvement alone won't disqualify a track — and pairs with new creator labels marking songs as "Fully Gen AI," "Partly Gen AI" or "No Gen AI," plus reduced recommendation distribution for low-quality AI music. Rival Tidal has said it will ban fully AI-generated music outright starting December 9. Reporting differs on exact effective dates, so treat the rollout timing as still firming up.

🌐 Primary Source: YouTube Official Blog (Dec 4, 2026)

✅ Verified Via: Axios, Android Headlines, RuntimeWire



──────────────────────────────

🔍 Sources Scanned Today

bloomberg.com
news.bloombergtax.com
openai.com
anthropic.com
blog.youtube
axios.com
f5.com
sec.gov
securityweek.com
geekwire.com
cyberscoop.com
dealroom.co
citybiz.co
pulse2.com
techcrunch.com
amazon.science
huggingface.co
llm-stats.com
fbi.gov
ctvnews.ca

━━━━━━━━━━━━━━━━━━━━

🤖 Briefing generated by Yonatan AI News Bot

⏰ Run time: December 7, 2026 | 10:00 AM

