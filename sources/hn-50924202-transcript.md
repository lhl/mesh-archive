# The end of Anna's Archive

Submitted by jarboot, 2026-12-16 — 3036 points, https://news.ycombinator.com/item?id=50924202


**jarboot** (2026-12-16 18:58):


> From their site:

The end of Anna's Archive.

Due to what appears to be an enforcement action, we are locked out of our servers. The volunteering team is fine, but without our servers or access to the data, we are unable to continue operations. This will likely be the end of Anna's Archive.

Our data has for the most part been backed up by volunteers and a small number of companies. We will explore options to ensure its long-term preservation.

As for donations, we are for the most part locked out of those too. The donations each month were barely enough to keep the servers running. We have a small amount of savings, which we will deploy towards long-term preservation.

Unfortunately, we won't be able to refund any donations. If some day we are able to continue, we will do our best to honor existing memberships. We understand this is incredibly frustrating, and we are very sorry.


**bigwheels** (2026-12-16 19:00):


> What a sad day.  RIP.

I wish there were some kind of super-torrent seeding network I could allocate some storage to which would ensure datasets like this remain accessible.


  **toomuchtodo** (2026-12-16 19:13):


  > Like https://pirateface.co/ (https://pirateface.co/) but for Anna's Archive? Let the magnet torrents flourish.


    **venusenvy47** (2026-12-16 20:15):


    > Could someone ELI5 what this site does?  I assume they don't want to say exactly, but the descriptions are so vague that I don't really understand the purpose.


      **TSUTiger** (2026-12-16 20:28):


      > Seems clear to me. HuggingFace AI models as torrents


      **bigwheels** (2026-12-16 20:29):


      > The idea is to facilitate distribution of models and model weights in case it becomes difficult (or illegal) in the US.

For example, there's a bill before Congress [1] that would require sites like Hugging Face and GitHub to collect identifying information from users before letting them download certain models [2].

I imagine the folks at Anthropic won't be losing much sleep over that particular regulatory burden.

That's a ways from a ban, of course, but I'd rather have a copy while it's still easy to get one.

[1] https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/... (https://www.govinfo.gov/content/pkg/BILLS-119hr11301ih/html/BILLS-119hr11301ih.htm)

[2] https://gottheimer.house.gov/posts/release-gottheimer-moolen... (https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools)


      **fesoliveira** (2026-12-16 20:34):


      > From my (limited) understanding, it is a backup of HuggingFace's current open-weight models catalog in case legislation banning them come to pass in some countries (US mostly). It is supposedly decentralized so if you have the magnet links, you would in theory always have access to the open-weight models.


    **immibis2** (2026-12-16 21:06):


    > JSON endpoint somehow saved on Wayback: https://web.archive.org/web/20261210013814/https://annas-arc... (https://web.archive.org/web/20261210013814/https://annas-archive.gl/dyn/torrents.json)

Or this one: http://[2605:6400:30:fc50::1]/annas_torrents.json

Last updated today. Last new torrent added yesterday.

All of this torrent information is useless, because there's definitely no way to download a torrent from a website that isn't online any more.


      **majestic5762** (2026-12-16 21:15):


      > This is why i pay my internet for.


      **literalAardvark** (2026-12-16 21:40):


      > You just need the magnet hashes which I think you can get from a dht aggregator using the file names.

It's not trivial though and they don't have a lot of seeds.


        **pocksuppet** (2026-12-16 21:44):


        > In the next few days I will retrieve my hard drives from cold storage and seed whatever torrents I have available


      **colinsane** (2026-12-16 22:00):


      > the json file you linked contains magnet URIs/infohash for every item in it.


        **hirako2000** (2026-12-17 07:43):


        > But is there any way to identify book metadata from this? Afaik that's just a hash of the file or something.

I suppose the db dump could relate them. A new site that allows search and not host anything, rather point to the torrent and specific file could receive Anna archive as what it should have been from the start, a decentralized hash table with a tiny query engine.


      **toomuchtodo** (2026-12-17 00:01):


      > https://bsky.app/profile/rechelon.bsky.social/post/3n4t4uyxv... (https://bsky.app/profile/rechelon.bsky.social/post/3n4t4uyxvr22s)


  **yuvadam** (2026-12-16 19:36):


  > The torrent swarms are the seeding network, plenty of ways to find the datasets of interest.


  **nostrademons** (2026-12-16 21:35):


  > Anna's Archive was the super-torrent seeding network.  The torrents.json file linked a few times here (and captured at archive.org) is the master list of torrents they had published.  If you download and seed a few of those torrents, you will be allocating storage to ensure that not just datasets like this, but *this particular dataset* remain accessible.


**jddj** (2026-12-16 19:18):


> The fallout from the Spotify catalog seemed to come down a lot heavier than the books. I'd say without that they'd still be running.

Reckless in hindsight. And arguably seemed so at the time as well.


  **cryzinger** (2026-12-16 19:26):


  > Re. books vs music, I would've assumed that it's because there's more money in the music industry than in the publishing industry, but (from a cursory search) that doesn't seem to be the case. The music industry *does* seem far more litigious, though. Are there just fewer, larger publishers and rights holders in the music industry compared to how scattered/diverse book publishing is? Or is there some other factor at play?

(And agreed that the Spotify thing was reckless. That was my thought when they first announced it, but I'm not happy to be proven correct.)


    **flexagoon** (2026-12-16 19:28):


    > Most music is owned by one of three huge companies known for being very predatory, so yeah, that's definitely a factor


      **input_sh** (2026-12-16 20:17):


      > The book publishing is no different, except it's a total of five companies instead of three: Penguin Random House, HarperCollins, MacMillan, Simon & Schuster, Hachette Book Group.

Similarly to music publishers, they do have hundreds of subsidiaries and imprints to hide this fact.


        **insane_dreamer** (2026-12-16 20:54):


        > wow I had no idea it had become so consolidated; wasn't like this 30-40 years ago


          **input_sh** (2026-12-16 23:51):


          > The last time it shrunk was in 2013, with the merger of Penguin and Random House.

The combined company also tried to purchase Simon & Schuster (shrinking the Big Five to Big Four), but luckily that was a little too much for US courts, the merger ended up being blocked in 2022.


        **jaynetics** (2026-12-17 07:42):


        > That's a US centric view. In terms of global market share, music is way more consolidated. The top 3 music companies own about 2/3 of the global music market. The top 50 publishing houses cover only about half of the global book market.


    **larrik** (2026-12-16 19:56):


    > The music industry is tiny amongst media companies (books, film, videogames) and yet somehow manages to set all the rules.


      **bombcar** (2026-12-16 19:59):


      > They've had 25+ years of experience going about it.


      **TFNA** (2026-12-16 20:00):


      > Major music labels have been part of massive conglomerates (which also have involvement in the other media you list) for decades.


        **mjr00** (2026-12-16 20:14):


        > Yeah, just look at the "Big Four"[0]: Sony, Universal and Warner who are all household names, and BMG Rights Management which exists solely to litigate use of older music.

[0] https://en.wikipedia.org/wiki/Record_label#Major_labels (https://en.wikipedia.org/wiki/Record_label#Major_labels)


    **autoexec** (2026-12-16 20:05):


    > The RIAA has an insane amount of power and they're increasingly desperate to hold onto it. They operate like a cartel and have been extremely successful at embedding themselves in governments, paying off lawmakers, and working closely with prosecutors and law enforcement agencies. They've got a big revolving door with a lot of people moving between the government and the RIAA which helps.


    **thfuran** (2026-12-16 20:10):


    > Book publishing is extremely centralized, at least within the US.


      **ilamont** (2026-12-16 21:00):


      > Former indie publisher here. I don't think this is true. Even within the big publishing giants there are a lot of imprints whose operations are largely independent of the parent.

Since 2000, the independent publishing ecosystem has grown quite a bit thanks in large part to digital platforms like Amazon KDP and various POD and wholesale services offered by Ingram. In the 1990s there were under 50k US ISBNs per year, now it's over 1 million.

There are more books published now than ever before, most by indies with varying degrees of quality, from slop to very high quality work.


        **emj** (2026-12-16 21:19):


        > This is my view too, the book industry is a lot more passionate about the act of selling books than the music industry. So there is a lot more people involved. I base this of personal insight in big label contracts and drawings with local giants in the book industry.

Things have become worse though.


        **xp84** (2026-12-16 21:49):


        > > within the big publishing giants there are a lot of imprints whose operations are largely independent

Hmm. I’m definitely no book publishing insider, so this may just speak to my ignorance, but do people outside of publishing really care about this distinction? The combined ownership still means the parent has complete control, and can any time they want, delete the subsidiary outright, or merge it with another, or decide its policies (for instance, what contractual terms it will dictate for ebooks from a library). This is like pointing out that Saturn was not just another GM brand, or Scion wasn’t just Toyota. At the end of the day they were completely beholden to their corporate parent, and as such, their existence was irrelevant when asking the question “How much competition exists in the US car market?”


          **s1artibartfast** (2026-12-16 22:46):


          > To answer your question you have to disentangle can from does.

It's subsidiaries are independent, you can still have diversity and competition in the marketplace


        **HDThoreaun** (2026-12-16 22:07):


        > > within the big publishing giants there are a lot of imprints whose operations are largely independent of the parent.

Its exactly the same in music but no one cares about the distinction because end of the day the lawyers all work for the big companies, not the semi-independent imprints


    **crazybonkersai** (2026-12-17 05:43):


    > Have they published any Spotify data though? They announced the archival of Spotify, but that way it. No actual music files, nor metadata.


  **cm2012** (2026-12-16 20:07):


  > The sad thing is the metadata they released, the Spotify song score or user song like score, was extremely valuable to researchers and much less threatening to Spotify. But they went even farther and decided they need to steal all the songs too, the actual song files.


    **icantevenhold** (2026-12-16 21:53):


    > Steal is not the right word to use here.

You wouldn’t download a car


      **IshKebab** (2026-12-16 22:12):


      > Ha redux of "copyright infringement isn't stealing"! Curious to see it juxtaposed to "AI training is stealing" that dominates now.


        **OnTheDesk** (2026-12-16 22:57):


        > I believe you may be seeing two different groups stating independent beliefs that you're interpreting as one mass. I am of the type to agree that you can't steal infinitely reproducible digital assets and I love the idea open models which make it accessible for individuals to infinitely reproduce them. I dislike the structure of licensing rather than ownership that plagues both digital media and corporate language models. That doesn't mean the people who do support DRM or think AI is theft have contradictory beliefs.


          **notpushkin** (2026-12-17 05:05):


          > > That doesn't mean the people who do support DRM or think AI is theft have contradictory beliefs.

I’d also say that there is no contradiction in simultaneously thinking “downloading a movie isn’t stealing” and “AI companies are ‘stealing‘ other people’s works”. If you do believe in the former, you *can’t* use “stealing” in the literal sense in the latter, but the points themselves are not mutually exclusive. For example, one might not care about copyright, but care about “the right to be identified as the author of the work” -- LLMs lose that information when training, while e.g. movie torrents rarely, if ever, strip the credits roll, etc.

That’s not to dunk on LLMs in general, though I would prefer if we had a way to preserve attribution; and I agree that open weights is the way to go. (I do *not* like the way LLMs have changed the world, but that genie is out of the bottle now so no point mourning it :^)


          **perfect1000** (2026-12-17 07:12):


          > (this effect is called the Goomba Fallacy)


        **meningesman** (2026-12-16 23:15):


        > This critique seems to me one borne of dogma and not well thought out. There is an obvious difference between uploading a copy of a digital work, often at your own expense, for others to download freely, and selling copies of that work.

Prior to international copyright, it was extremely common for printing houses to pick up copies of popular books in the UK, that hadn’t been copyrighted in the US or other territories. They’d strip all the attributions, file their own copyright, and, fairly unambiguously, steal the authors opportunity to profit from their work in that territory (because not only did they have the copyright, but most would not pay twice for the same book). They even stole their ability to receive recognition.

In contrast, a freely provided pirate copy does not obscure authorship, nor does it rob the creator of their ability to earn from their work. A person who pirates may not have been willing to pay, but a person paying for a decent bootleg has demonstrated they’d pay for the original if sold for a similar price, and are far less likely to buy again.

I consider LLMs to be akin to this, but with the extra effect of massively increasing the effort required to find decent works. I also hold a personal principle that if it takes you less time to create than it takes me to read, you should be paying me, and that art without significant human input is a sort of moral fraud that shouldn’t be tolerated.


        **AlvsLib** (2026-12-17 00:08):


        > I personally don't consider AI training to be stealing. If it produces far more useful advancements and public benefit, then downloading text is way down on the priority list.

Did Anna's Archive contribute to advancing human knowledge and prosperity? Yeah, I think. Was it illegal? Yeah.

Is AI going to do something similar? Mediocre chatbots and slopcontent won't, but I think Millenium Prize problems qualify.


          **wolvoleo** (2026-12-17 01:36):


          > I think it's a lot worse what the AI companies do. AI is consuming all human knowledge and charging a big fee to access it.

Anna's archive offers books but real people can't possibly read them all. And they're not even doing it for profit.

It's not like they're building it for the good of humanity. They're doing it to enrich a few billionaires without considering the effects for the rest of us.


        **aboardRat4** (2026-12-17 02:16):


        > >Ha redux of "copyright infringement isn't stealing"! Curious to see it juxtaposed to "AI training is stealing" that dominates now.

None of those 2 is stealing.

Stealing implies conservation of mass.


        **1gn15** (2026-12-17 02:53):


        > Goomba fallacy, some people did switch gears when AI came out but most that stayed anti-IP aren't anti-training.


  **bawolff** (2026-12-16 20:14):


  > Its weird though, i thought the music industry gave up trying to comvat piracy and instead focused on outcompeting.

We are a long way from the napster days. Bittorrent still exists but seems mostly movies. I dont know anyone who even wants to pirate music anymore. After all if you want to listen to a song you can just type it into youtube.


    **IshKebab** (2026-12-16 22:10):


    > I mean they did when piracy was "download individual MP3s from napster" and "spend ages joining an annoying private tracker site".

The Spotify dump was *very* different to that. Basically "download all the music you could ever want". (Or it would have been if they released it anyway.)


    **neon_diogenes** (2026-12-16 23:17):


    > We need to get a worldwide sneakernet going, *El Paquete Semanal* style. I want the kids trading thumb drives at recess to get the latest albums.


  **gunalx** (2026-12-16 21:09):


  > Wasnt this scraped in a so low quality that it wasnt interresting from a music piracy perspective?


    **AlexAplin** (2026-12-16 21:25):


    > Hardly the most interesting part when they also got full metadata, but compressed Vorbis isn't totally unlistentable at low bitrates.


      **xp84** (2026-12-16 21:51):


      > What was upsetting anyone about the metadata part? Sorry, I missed most chapters of that particular story, clearly. I remember only the initial announcement of the Spotify leak.


    **IshKebab** (2026-12-16 22:11):


    > Nah it was perfectly reasonable quality for listening purposes. Only audiophiles would have complained about it.


  **hmokiguess** (2026-12-16 23:36):


  > Meanwhile Suno still gets a free pass somehow, the whole thing is nonsense.

Separately, this is a fun related link: https://allthemusic.info/ (https://allthemusic.info/)


  **apublicfrog** (2026-12-17 03:14):


  > For anyone who isn't aware of it (I wasn't), here are some links:

https://news.ycombinator.com/item?id=46338339 (https://news.ycombinator.com/item?id=46338339)

https://archive.li/ONYJu (https://archive.li/ONYJu)

Reckless indeed.


  **udoyxyz** (2026-12-17 07:56):


  > yeah i agree. they shouldn't have done that.


**maxloh** (2026-12-16 19:21):


> I don't understand. They likely have several offline backups of their database.

Even if they don't, many of their files were seeded to partners and have multiple copies across the globe. How hard is it to recover the catalog from those files?


  **privacyishuman** (2026-12-16 19:23):


  > Yeah, on their torrents page, a lot of it was backed up. But maybe not enough.


  **shadowgovt** (2026-12-16 19:35):


  > Do you mean you don't understand why the site is offline or why the archive won't be continued by "Anna?"

The data is out there, but Anna and the team are 100% allowed to decide the juice is no longer worth the squeeze here if IP rights holders are going to push this hard.


  **Retr0id** (2026-12-16 19:43):


  > Being *able* to recover on a technical level and wanting to do so are two separate things.


  **raincole** (2026-12-16 19:57):


  > Are you asking you don't understand why people don't want to be jailed for their lives...?


    **computerdork** (2026-12-16 20:19):


    > This is the only understandable argument given so far. Yeah, being locked out of their servers doesn't seem like that big a deal, but maybe the court cases against them did.


    **perfect1000** (2026-12-17 07:20):


    > If that was the goal, they never would have hosted the site to begin with.


  **computerdork** (2026-12-16 20:17):


  > I agree with this. Being a site that is illegal in almost all developed countries, seems like they would have made it so they could bring their site back up pretty easily. And with the containerization and automated release tools they have these days, seems like it wouldn't have taken that much work to bring at least parts of it back online somewhere else in the world that would give them server space.

Yeah, seems like there is more that needs to be explained.


    **negura** (2026-12-16 22:12):


    > AA was a critical resource to the LLM industry. So there is a possibility that AI companies are involved somehow, in an attempt to raise barriers to entry.


  **saligne** (2026-12-17 04:17):


  > this is definitely a suspicious turn of events. the whole point of aa from my perspective was making things technically reproducible if servers were burned.


**sixhobbits** (2026-12-16 19:24):


> Copying here in full because it's short and my guess is that news.ycombinator.com will outlive annas-archive.gl

The end of Anna's Archive.

Due to what appears to be an enforcement action, we are locked out of our servers. The volunteering team is fine, but without our servers or access to the data, we are unable to continue operations. This will likely be the end of Anna's Archive.

Our data has for the most part been backed up by volunteers and a small number of companies. We will explore options to ensure its long-term preservation.

As for donations, we are for the most part locked out of those too. The donations each month were barely enough to keep the servers running. We have a small amount of savings, which we will deploy towards long-term preservation.

Unfortunately, we won't be able to refund any donations. If some day we are able to continue, we will do our best to honor existing memberships. We understand this is incredibly frustrating, and we are very sorry.

For future official messages by Anna, we will leave you with her public key:

-----BEGIN PGP PUBLIC KEY BLOCK-----

xjMEAAAAABYJKwYBBAHaRw8BAQdALQ/QcjyTg8kjI3qpoudsCX+jwh5tl2ExBBm0
LgE9hHnNDkFubmEgQXJjaGl2aXN0wmEEExYIABMFAgAAAAAJENsxLDJ+WGBAAhsD
AABppwEArVPP1JLxdnnahvHiiG6CpqnGdylqBDJ4YGwYcwP7Qk4BAIVFVYmd0aQg
Yf6q+OhORfJN9w+ytvUQ/q3p2fSFweEL
=keqc
-----END PGP PUBLIC KEY BLOCK-----

Chain of official attestations:
- pilimi.org => annas-archive.org
- annas-archive.org => annas-archive.li
- annas-archive.li => PGP public key and annas-archive.gl
- annas-archive.gl => annas-archive.pk and annas-archive.gd

The last full git tree of our source code can be found here: http://179.43.143.162/annas-archive-repo-2026-12-16.zip (http://179.43.143.162/annas-archive-repo-2026-12-16.zip).

Please do not use the name Anna's Archive if you decide to host our code or data. Without any offical communications signed by the public key above, anyone claiming to be Anna's Archive is a fraudster.

From the bottom of our heart, thank you for the support over the years. Together we made a huge difference in preservation of humanity's legacy. With our last bits of time and money, our volunteer team is dedicated to ensuring this effort won't go to waste.

- Anna and the team


  **platinumrad** (2026-12-16 19:03):


  > > and a small number of companies

Such as every AI lab.


    **klik99** (2026-12-16 19:46):


    > Crazy how "load bearing" the "Anna's Archive Corpus" has been to AI development, this does feel like closing the door behind you.


      **tgv** (2026-12-16 20:03):


      > They have got their copies. Now others can't. Coincidence?


        **sabedevops** (2026-12-16 20:24):


        > Ding, ding, ding


      **vlyan** (2026-12-16 20:36):


      > hypocrisy has been their modus operandi since the very beginning.


      **sedictious** (2026-12-16 21:01):


      > AI companies pulling the ladder up? Who could have seen this coming?


      **milotek** (2026-12-17 01:11):


      > 1000%, especially with all the crap we're seeing about anti-distillation and alike. :')


  **TazeTSchnitzel** (2026-12-16 19:32):


  > https://web.archive.org/web/20261216185827/https://annas-arc... (https://web.archive.org/web/20261216185827/https://annas-archive.gl/)


    **immibis2** (2026-12-16 21:08):


    > The URL you want is /dyn/torrents.json

Seems to have been captured by Wayback. https://web.archive.org/web/20261210013814/https://annas-arc... (https://web.archive.org/web/20261210013814/https://annas-archive.gl/dyn/torrents.json)


  **thatsabadlook** (2026-12-16 19:46):


  > Anna thank you. This message is so professional. Just know many people are feeling what you all must be feeling.


    **mmooss** (2026-12-16 20:56):


    > Whatever else you think, it's not professional. There is zero accountability; they are just powerless victims in their narrative who will do nothing to fight back.


      **arborescence** (2026-12-17 00:34):


      > I'm struggling to understand implicitly what in your view would be a professional response to this or what you mean by "accountability" in this context.


        **mmooss** (2026-12-17 03:10):


        > They don't account for how it happened, how it could be prevented, what they can do. They take no responsibility for this outcome, for the project, or for anything beyond some attempt to preserve some value 'with limited remaining time' - why is the time limited?


  **vasco** (2026-12-16 19:54):


  > AI billionaires can steal the knowledge of the world to become trillionaires, I sleep

Volunteers setting information free, real shit

Here's wishing the world gets many more Annas


    **input_sh** (2026-12-16 20:11):


    > Just to quote a very relevant (earlier) blog post by Anna's Archive:

> Virtually all major companies building LLMs contacted us to train on our data. Most (but not all!) US-based companies reconsidered once they realized the illegal nature of our work. By contrast, Chinese firms have enthusiastically embraced our collection, apparently untroubled by its legality. This is notable given China’s role as a signatory to nearly all major international copyright treaties.

> We have given high-speed access to about 30 companies. Most of them are LLM companies, and some are data brokers, who will resell our collection. Most are Chinese, though we’ve also worked with companies from the US, Europe, Russia, South Korea, and Japan. DeepSeek admitted that an earlier version was trained on part of our collection, though they’re tight-lipped about their latest model (probably also trained on our data though).

https://web.archive.org/web/20251230060709/https://annas-arc... (https://web.archive.org/web/20251230060709/https://annas-archive.li/blog/ai-copyright.html)


      **ricardobeat** (2026-12-16 20:21):


      > From the post: "The donations each month were barely enough to keep the servers running."

Did they give away this high-speed access for free?


        **Mezzie** (2026-12-16 20:28):


        > There was an option to trade works/access to information in return for access to the rest of it. They might have gone with that option.


        **input_sh** (2026-12-16 20:33):


        > They asked for either a five digit donation or access to some unique collection that wasn't already archived in return.

So, we do know that at least 30 companies went down one of those two routes, but there's no way for us to know which of the two options those 30 companies took.


        **zenoprax** (2026-12-16 20:35):


        > That was my thought too. Not only are the paying the hosting and bandwidth but they're also shouldering the legal burden. There are many ways to monetize access but perhaps doing it in any way other than personal donations compromises their philosophical position?

The Internet Archive seems like it could disappear any day now. I used to think it would be like Wikipedia and just endure for decades. In the end, P2P is the only thing that can endure.


  **theplumber** (2026-12-16 20:01):


  > I guess Dario got it so now is enforcing the “safeguards”


    **HackerThemAll** (2026-12-16 20:25):


    > Not only him, Altman the human hater and Zuckerbot surely copied entire Anna's Archive as well.


      **alex1138** (2026-12-16 23:39):


      > So here's one thing with Google, for all the genuine reasons I hate them. Some of the company seems to be really good, and then you get corruption in the other parts. (This is my Facebook hate post)

In order to scrape the internet all these years - pre-LLM - you need to not hammer websites with millions of requests a second. And, I don't know the technical architecture of it. But if you're going to index you have to be somewhat respectful about it for everyone not to block you. Okay?

Gemini comes along, Google's LLM, and it's... well, I like it, anyway. It's decent

Facebook comes along with their LLM. And apparently not only do they destroy books after scanning them (Google, apparently, doesn't; also before LLMs they made apparently a good faith effort with Google Books) but they *hammer* websites. It's been a major problem for the web. They're essentially DDOS attacks

What more do you expect from Mr. "they 'trust me', dumb fucks"? A sociopath who should have faced consequences for his behavior years ago?


        **perfect1000** (2026-12-17 07:18):


        > The only reason Google doesn't get blocked by most websites is that they rely on Google for their traffic and take special measures not to block it. It's not any better behaved than any other search engine. (It's better behaved than AI scrapers)


  **SilentM68** (2026-12-16 20:08):


  > Hmm, going to one of Anas-archive links, I don't see any government-themed take-down logo pages. Is there any indication of which law-enforcement entity did this?


    **Avicebron** (2026-12-16 20:10):


    > I'm also curious, I expect hypocrisy of the highest level but I guess we'll have to wait to see who is next on the pitchfork end.


      **SilentM68** (2026-12-16 20:14):


      > There are a few other options out there to fill the void for students and researchers, but Anna's Archive was huge.


    **AnnikaL** (2026-12-16 20:18):


    > I interpreted it as some hosting provider locking them out, likely because of government pressure


    **immibis2** (2026-12-16 21:04):


    > They don't host their data sets at the same location as their website. They are saying their data servers have been seized.


  **pigeons** (2026-12-16 20:18):


  > Ed25519 key :)


    **Telemakhos** (2026-12-16 20:51):


    > The key matches the one on github... but why isn't the message itself signed?

I mean, when complaining that you're locked out of your servers, and you post on the server (I presume on a fresh server with DNS pointed to it, which means the enforcers didn't seize the DNS, which seems odd), and you have a key that's attested... wouldn't you sign your message with the key?


      **geremia26** (2026-12-16 22:59):


      > Amen. Until I see a signed message, this message is more likely by an imposter.


        **soerxpso** (2026-12-17 00:27):


        > Couldn't an imposter sign the message with that key just as easily? It's a fresh key.


**skeledrew** (2026-12-16 19:25):


> This really sucks, but the writing has been on the wall for years. Things should've been distributed in such a way that operations couldn't be stopped without somehow chasing down people all over the world.


**Myzel394** (2026-12-16 19:26):


> Why don't they host it on the darknet like on Tor or i2p?


  **motherfucker_of** (2026-12-16 19:41):


  > "The volunteering team is fine, but without our servers or access to the data, we are unable to continue operations."


**anramon** (2026-12-16 19:26):


> Was someone able to download the linked source code? I think it may have died already too.


  **thenthenthen** (2026-12-16 19:33):


  > It is still up! Get it while it is hot


  **annaaa** (2026-12-16 19:34):


  > I'm currently downloading it at roughly 400-500 KB/sec.


  **raphman** (2026-12-16 19:38):


  > Downloads at ~300 KB/s for me.

For some reason, the link posted on HN did not work for me but clicking the link on the original site worked.


  **altcognito** (2026-12-16 20:06):


  > What's the value of the source code anyway, isn't it just a front end?


    **morphle** (2026-12-16 20:53):


    > It tells you how indexes worked. Combined with the active torrents it will let you recover >80%

Or you can train your llm on the source code and then vibecode the replacement?


  **morphle** (2026-12-16 20:44):


  > You can now search for the code and torrents on a magnet search engine:

https://bt4gprx.com/search?q=annas-archive (https://bt4gprx.com/search?q=annas-archive)

A lot of magnet links went active today.

A lot of indexes, source code and maybe lists of all the torrents as well?

For example 'academia, zlin3, r theses' in the names they are sub-indexes


  **bingfollows** (2026-12-16 20:56):


  > I was able to download it, if anyone wants to verify other sources sha256sum is

51774d4690a9db457196624faccb4ec067d9f473e5c27e16e944fa906ab2886e  annas-archive-repo-2026-12-16.zip


**AIShill101** (2026-12-16 19:27):


> Oh man my heart just stopped for a second reading that title. I'm so sad, heck I'm still in fucking college. What am I supposed to do lol.


  **flexagoon** (2026-12-16 19:29):


  > Z-Library is still up, luckily


    **UncleSlacky** (2026-12-16 19:49):


    > As is Library Genesis.


      **srean** (2026-12-16 19:55):


      > The horribly spam and pop up ridden clones unfortunately. The dot.rs and dot.is were clean in comparison.


  **george_max** (2026-12-16 20:14):


  > Check out https://open-slum.org/ (https://open-slum.org/)


**damsta** (2026-12-16 19:28):


> Could these fkn entities that want to close Anna's Archive focus on AI companies instead?


  **rglover** (2026-12-16 19:33):


  > Who do you think they're working for?

*Pirated books for me, not for thee*.


  **ibobev** (2026-12-16 19:38):


  > Don't the AI companies use Anna's Archive to train their models? Maybe they don't want other AI companies to compete with them by training alternative models.


  **tt24** (2026-12-16 19:40):


  > How about neither?


  **ahsillyme** (2026-12-16 19:55):


  > Well? The timing is just too propitious; the archive killers must be in service of the AI companies.


  **abirch** (2026-12-16 19:56):


  > They are, the AI companies have $$$ for lawyers.


**ben_walters** (2026-12-16 19:28):


> if you grab that source zip, post its sha256 here. it's plain HTTP on a bare IP, so two people could get different bytes without noticing.


  **solongaa** (2026-12-16 21:29):


  > After years of lurking decided to make an account for this.

<pre><code>  sha256sum annas-archive-repo-2026-12-16.zip

  51774d4690a9db457196624faccb4ec067d9f473e5c27e16e944fa906ab2886e  annas-archive-repo-2026-12-16.zip

  sha512sum annas-archive-repo-2026-12-16.zip

  b1468d8f73a15407b2246a045afad673109bbb6c2a490d89b1ba7dfba2a7c19a8326292587bc10401a18df0eb9679154f667e2325f6a9f5e7679a1af57800179  annas-archive-repo-2026-12-16.zip</code></pre>


  **rzk** (2026-12-16 22:51):


  > <pre><code>  $ sha256sum annas-archive-repo-2026-12-16.zip
  51774d4690a9db457196624faccb4ec067d9f473e5c27e16e944fa906ab2886e  annas-archive-repo-2026-12-16.zip</code></pre>


  **1e1a** (2026-12-17 00:09):


  > <pre><code>  $ shasum -a 256 annas-archive-repo-2026-12-16.zip 
  51774d4690a9db457196624faccb4ec067d9f473e5c27e16e944fa906ab2886e  annas-archive-repo-2026-12-16.zip

  $ shasum -a 512 annas-archive-repo-2026-12-16.zip 
  b1468d8f73a15407b2246a045afad673109bbb6c2a490d89b1ba7dfba2a7c19a8326292587bc10401a18df0eb9679154f667e2325f6a9f5e7679a1af57800179  annas-archive-repo-2026-12-16.zip</code></pre>


**winter_blue** (2026-12-16 19:28):


> Does anyone have a list of magnet links to their torrents?

(I assume magnet links would be okay to share here on HN?)


  **privacyishuman** (2026-12-16 19:38):


  > Maybe this? You'd remove the Archive.org links before them.

https://web.archive.org/web/20261215010922/https://annas-arc... (https://web.archive.org/web/20261215010922/https://annas-archive.gl/torrents)


    **tkel** (2026-12-16 21:15):


    > Yes, they have the entire library datasets (1.1PB) as torrents, we need people to seed them.

Here is one such dashboard, containing the ~25.5k torrents, found from their dataset magnet page.

http://annastorgqa3yn47zw77pgdweyfkstngl7tccs5jzayrkegvcmxqj... (http://annastorgqa3yn47zw77pgdweyfkstngl7tccs5jzayrkegvcmxqjcyd.onion/)


      **pixelatedindex** (2026-12-16 21:43):


      > I can spare a measly terrabyte, can I still help or am I SOL now?


        **tkel** (2026-12-17 02:28):


        > Yes, there are 25k torrents to choose from


  **immibis2** (2026-12-16 21:07):


  > http://[2605:6400:30:fc50::1]/annas_torrents.json


  **EvgeniyZh** (2026-12-17 04:26):


  > This repo is supposed to give you the ones that needs the seeders the most (and I believe was linked at the site)

https://github.com/cparthiv/annas-torrents (https://github.com/cparthiv/annas-torrents)


**writtenone** (2026-12-16 19:28):


> The software is open-source, they could easily recreate it with new servers.


  **shadowgovt** (2026-12-16 19:36):


  > I'm sure if other volunteers want to step up it'll happen.


**wiseowise** (2026-12-16 19:30):


> Some pathetic, sad cunt is probably going to sleep very happy today knowing that a kid, who can’t afford a book, won’t be able to read it anymore. Or that I won’t be able to skim through the contents to realize that the whole book can be one A4 sheet and the rest is there just to pad. At least LLMs are pretty good in exposing these.


**ahmedfromtunis** (2026-12-16 19:30):


> This is a sad day.


**rvz** (2026-12-16 19:31):


> Spoitfy won this battle and it is a warning to the others (including the ones that AI companies scraped from).

This is also a precursor to what will happen to Huggingface if they don't implement the verification requirements in the TRACE Act.

The underground alternatives will form and the same cat and mouse game will start there.


**robtherobber** (2026-12-16 19:31):


> Sad news indeed, as it was a hugely valued resource for numerous groups of people, from researchers to the general public.

Unfortunately, I don't think that many people are hosting those torrents. If more people thought like me at the time, one frustration I've had with their torrenting system (and which prevented me from contributing/sharing) what that torrents were not categorised sufficiently; I had no intention to host old porn magazines and manga-like materials and it seemed a pain to select only the books / categories / genres I'd be interested in - even if just to help others. But this is essentially what keeps alive even the oldest torrents today: people are doing it because they share an interest beyond the act of file-sharing itself, they care about *that* file or *that* digital artefact.

Either way, truly a loss for the internet and us all.


  **Yokolos** (2026-12-16 19:40):


  > This is the worst news I've heard all year. How are we going to access studies or other information that belongs to us as a species now? Literally losing the Library of Alexandria again.


    **10111001** (2026-12-16 19:56):


    > [flagged]


      **pitchlatte** (2026-12-16 20:01):


      > you can’t retrieve the original corpus from the LLM trained on it, so it’s even worse then that.


        **0x262d** (2026-12-16 20:10):


        > They surely have the originals though. There is a historical precedent for fixing this: a socialist government could expropriate them and republish it all.


          **Avicebron** (2026-12-16 20:25):


          > Weren't they burning/shredding the physical books they scanned? In a strange mirror with their historical role models surely...but why wouldn't they do the same with digital copies? Their gambit is controlling information and truth, it doesn't serve them to keep material.


            **TFNA** (2026-12-16 20:35):


            > Any AI company would want to keep material. A huge issue with shadow-library PDFs is that they are often badly-OCRed scans, where non-English alphabets were just scanned as English, producing gibberish. OCR tech is continually advancing, so if you keep the original files, you can go back and OCR them afresh before training a new-generation model.


          **DeepSeaTortoise** (2026-12-17 06:45):


          > Those socialist(-tangential) governments likely were the ones who just took down the people's library, legislating a censorship and surveillance apparatus into place and were in the past the ones burning the books they got their hands on.

And the people are believing they're choosing the lesser evil, because after the allied forces betrayed their own side and the native European populations by abandoning the promised Denazification, the spawn of the Second International running havoc throught Europe during the last century was successfully reframed as "right-wing".


        **smsm42** (2026-12-16 20:13):


        > They do the same to paper books too: https://www.cbsnews.com/news/ftc-ai-companies-destroying-boo... (https://www.cbsnews.com/news/ftc-ai-companies-destroying-books/)


          **xp84** (2026-12-16 21:41):


          > I like books as much as the next guy, but I’m extremely skeptical that there are no libraries in the world that hold even a single copy of these books. And if you suggest that it is unethical or should be illegal to scan and destroy a book that you paid for, it sounds like you’re actually arguing for the dystopia that most of us hate where we can’t own anything and we’re just renting the books we thought we bought.

Of all the actors here, the ones who support the current copyright regime, where a long-out-of-print book isn’t allowed to be distributed for free by the likes of Anna’s Archive, Internet Archive, etc. are the ones responsible for this destruction happening. If it wasn’t for that, many of the books that are being used for this purpose would be in the public domain and as such, places like Internet Archive and Google Books, who already have scanned copies of basically every book, would be free to release them.


            **TFNA** (2026-12-16 22:03):


            > Yes, books are held by libraries. However, some scholarly publications are made in tiny print runs (as few as 100 copies, of which not all survive after a few years), so only a few libraries may hold them, and those libraries may not make them available to patrons for scanning. Moreover, even libraries have to regularly dispose of some portion of their holdings.

In my branch of academia, a group of colleagues has been trying to scan everything for the shadow libraries, so we are very aware of these issues and shudder at the thought of someone destroying a copy. The AI corps, on the other hand, are just trying to crawl the entire ISBN space, and they are not concerned about any given book or the effects of their actions.


    **Betelbuddy** (2026-12-16 20:06):


    > You have to pay Dario Amo Dei for that now...


      **wolfi1** (2026-12-17 00:44):


      > Sam Altman und Mark Zuckerberg as well, don't know about Musk


    **entropicdrifter** (2026-12-16 20:37):


    > at least we still have archive.org for now


    **nylonstrung** (2026-12-16 22:03):


    > I feel literal grief right now. I hope the content that was on there gets redistributed somewhere else and that we didn't lose tons of books permanently


    **brador** (2026-12-17 00:15):


    > Is this the third major human data loss?

Edonkey network and megaupload being the other two.


    **xdennis** (2026-12-17 01:00):


    > It is terrible. But burnt books stay ash forever. Anna's Archive is copied all over the place. There's a chance to put things back together and piracy is often a hydra.

Meanwhile, nobody is knocking down Amodei's door to shut down his illegal copies.


      **1gn15** (2026-12-17 03:07):


      > > Meanwhile, nobody is knocking down Amodei's door to shut down his illegal copies.

Please don't spread disinformation: https://www.npr.org/2025/09/05/nx-s1-5529404/anthropic-settl... (https://www.npr.org/2025/09/05/nx-s1-5529404/anthropic-settlement-authors-copyright-ai)


        **perfect1000** (2026-12-17 06:58):


        > Did they knock down Amodei's door?


    **vuurmot** (2026-12-17 01:01):


    > You have to pay OpenAI or Anthropic a subscription fee for that


      **FrancisMoodie** (2026-12-17 07:37):


      > But don't you worry! They were free to download the entire internet for us and we can now reach that knowledge for a nice monthly subscription fee, for life!


      **bambax** (2026-12-17 07:46):


      > Surely some open weight models were also built using Anna's archive? And to train new models they must have a full copy somewhere.

Also, if LLMs are compression, we may be able eventually to uncompress the raw data.


  **thijson** (2026-12-16 19:46):


  > I don't think many are either.  I was looking at it over the weekend.  Some torrents are seeded, others weren't.  I think I saw on the web page that they had a mechanism to randomly choose a torrent to host.


  **drnick1** (2026-12-16 19:55):


  > > Unfortunately, I don't think that many people are hosting those torrents.

I am pretty sure Misanthropic and ClosedAI copied the archive on their machines, and still have it.


    **GTP** (2026-12-16 20:33):


    > But hosting means making it available to others.


    **icantevenhold** (2026-12-16 20:33):


    > I’m sure lots of private organisations have copied the archive but that doesn’t really help anyone does it?


  **petra** (2026-12-16 20:03):


  > I hope they release the index as a torrent too, And that we can build a desktop client where all the data is distributed.


    **andai** (2026-12-16 20:15):


    > By our tokens combined!


      **mrinf1nity** (2026-12-16 22:33):


      > Captain planet would have a field day with everything going on


        **mrheosuper** (2026-12-17 02:05):


        > If he hasn't left the Earth already.


  **spicyjpeg** (2026-12-16 20:05):


  > Mirroring a shadow library is becoming an increasingly difficult task between current storage prices and the near-complete inability to host anything on the public internet without getting immediately DDoS'd by thousands of scrapers tunneled through residential proxies; maintaining one even more so, as the amount of AI-generated media published every day keeps growing exponentially and taking up valuable space. Other libraries such as Myrient already found themselves in the red earlier this year and shut down, and I am expecting the ones still standing to slowly die off over the course of the next few years purely due to rising costs. Even private torrent trackers are starting to be threatened by consumer storage and electricity pricing.


    **mgiampapa** (2026-12-16 20:31):


    > This is why the CIA, the National Archives and the Smithsonian are going to merge and be privatized. It's all in the namshub of project 2025.


    **petra** (2026-12-16 20:46):


    > Without duplicates etc, the core of the archive is probably around 100TB, 20Tb drive costs $700, and there are millions of users.

It should be possible to host the data.


      **harshreality** (2026-12-16 21:30):


      > $700 each.  How many do you need?  24TB and 32TB are in the $1300 to $1600 range.

The full archive was significantly more than 100TB.  z-lib, libgen, individually, were about 100TB.  Direct uploads to AA were listed at 374TB.

They stored "duplicates" because they're unsure of which is the best quality copy.  Shadow libraries hash their files and don't store file-level duplicates.  There's nothing for zfs dedup or duplicate-pruning tools to find and flag.

100TiB = 77% utilization of 131TiB (8x 24TB - 2 for raid-6)  ~~ >$10k

374TiB = 80% utilization of 465TiB effective (20x 32GB - 2x2 for raid-6)  ~~ >$30k

Even in better times with cheaper drives, it costs "only" >$15k instead of >$30k to store 374TiB.  If you want a more reasonable utilization percentage, costs go up.

After you spend 5 figures on storage, within a few days of putting it online you're getting hammered by bots.  Then your ISP disconnects you.  Then you get a notice about a lawsuit in the mail.  If you're unlucky, police show up and arrest you.  Your lawyer won't take your storage array as retainer, even if it's not seized by police.


        **petra** (2026-12-16 21:39):


        > Good analysis. A single person hosting it won't work well.

What about distributed, over many people's torrents/other-storage format?

It works well for movies.


          **perfect1000** (2026-12-16 21:52):


          > Keeping track of who has copies of each book winds up being more data than the book, a lot of the time. It works for movies because movies are several GB each.


            **stavros** (2026-12-16 23:22):


            > I wrote up a design for that, I'm debating implementing it but people haven't been very interested so far:

https://airplan.home.stavros.io/iryt7k6bd36p4ag4jsmgwwbuta/e... (https://airplan.home.stavros.io/iryt7k6bd36p4ag4jsmgwwbuta/elephant-overview.html)


              **petra** (2026-12-16 23:56):


              > I like this design,and the problem is important.

You asked for feedback, so:

- Not for the use case you mentioned, but if it's for something like anna's archive, a server is a single point of failure.

- People don't like to host unknown things, because of the possible legal implications


                **stavros** (2026-12-17 01:28):


                > Hm, what do you mean about the server being a SPOF? This is supposed to be a distributed backup (that can be reconstituted from the swarm), not a distributed server like IPFS.

I definitely hear you on the unknown things, though.


                  **petra** (2026-12-17 07:07):


                  > //From the docs:

" The operator runs elephant ingest to cut a directory into datasets and elephant server to coordinate providers and seed.".

Let's say the operator is Anna's. We depend on the operator. It's the SPOF. Before every chunk is seeded at least once, there's probably no way to not be dependent on the operator. So i was mistaken about that bit.

But maybe, once every chunk is seeded at least once, the clients can arrange among themselves to increase the number of seeders per chunk.


                **perfect1000** (2026-12-17 01:34):


                > There's no need to worry about the legal implications of hosting unknown things, because everything in Anna's Archive is known to be illegal. Probably most things in the distributed archiving system will be illegal. If they were legal they'd be stored in S3 instead.


        **breakwaterlabs** (2026-12-16 22:56):


        > Used 28TB is $800. 2 parity, one hotspare, 1 cold, and 4 data drives: $6400.


        **Dylan16807** (2026-12-16 23:30):


        > But you're talking about a single person hosting everything.  The person you replied to was talking about millions of users making the hosting work.  If some fraction of a percent of them bought a hard drive, or if a couple percent of them shared a few dozen GB of space, that would be enough.

And why are you going for such badly priced drives in your analysis?  If you can get 20TB drives for $700 then you shouldn't even *think* of buying 24TB drives for $1300.


      **saalweachter** (2026-12-16 23:07):


      > Did the archive already have a curated core of 100 TiB?

Because if not, curating out the "most important" 100 TiB of a 5PiB archive is a non-trivial task.


        **petra** (2026-12-16 23:12):


        > Books and academic papers are about 280GB.


          **TFNA** (2026-12-17 00:27):


          > No, it is *far* more than that. My collection of publications in my own academic field on my own drive (downloads from the shadow libraries, or my own scans that I also uploaded to the shadow libraries) is 80GB, and I’m in just one small field of myriad ones.


    **shevy-java** (2026-12-16 21:06):


    > It is definitely a problem. The modern internet no longer
works IMO. We had more freedom in the 1990s and early 2000s.

State actors are killing the free internet right now.

Next point will be mandatory IDs aka "age verification". The
restrictions will never stop.


      **mitxela** (2026-12-17 05:20):


      > Corporate actors have done more harm to the internet than state actors ever did. Part of the state harm is attempts to rein in the corporate harm. 3/5


    **morphle** (2026-12-16 21:52):


    > What we need is a new kind of bittorrent or IPSF.

I have been thinking about this for years now and there is a solution that has been proven to work.

Instead of a way to find and download a single (group of) file(s), there should be a simple protocol that allows you to download (lets say for the sake of argument) a millionth of every file. So you have a terabyte downloaded, with a few bytes from every file in the exabyte library.

To get any one file, you request a few bytes from all others in the DHT of peers. If a million peers send you a few bytes, you'll get this file as fast as your bandwidth allows. The million peers each store a terabyte, together a exabyte worldwide.

In this schema no one has any file, but is capable of sending a bit of any file to any peer. you must continue participating for you to get the benefit of access to all. You are not hosting anything (just a bunch of bytes without meaning) but by exchanging with all peers you can get everything, if you yourself help all other peers.

We wind up with a distributed store of everything while having plausible deniability of owning or sharing/uploading anything (of value).

If you donate me a small monthly salary, I'll write this for you. Think 1K per month for a year or longer. Then within a year or two from now you'll be able to download exabytes of books and movies again, ad infinitum.

I don't think you can vibecode this new protocol. The first reference implementation needs to be very fast and efficient so it will be installed in every NAS, home server, tv server, etc. The reference needs to be adopted, ported or rewritten by hundreds (as happened with bittorrent) and go viral.

There will be a need for curation, for example removing similar or duplicate files, trojan horses, virusses.

Plan:

1) first people pay money for making the mvp

2) it goes viral

3) a million people want to search & download so they 
become peers, donating a little storage

4) the exabyte storage fills up

5) eventually people support the shared storage by downloading a fraction and constantly broadcasting that on request

Edit: the first 3K was donated in the last hour so this plan is now underway. Will you make up the difference?


      **munificent** (2026-12-16 23:33):


      > I think you just re-invented freenet[1].

[1]: https://en.wikipedia.org/wiki/Hyphanet (https://en.wikipedia.org/wiki/Hyphanet)


        **morphle** (2026-12-16 23:39):


        > No, this one is different. It is going to be used by normies.

The main problem has always been that most people are too afraid to use bittorrent because you share content which they think is illegal (it sometimes is but usually is not, depending on country).

My solution is not illegal and will therefore work (with a mimimum of a hundred thousand participants).


          **adrianN** (2026-12-17 05:47):


          > How is your solution not just as illegal as Freenet?


  **seawsurf** (2026-12-16 20:07):


  > Yeah, RIP. I thought we could have something like Usenet, Piratebay, or some kind of eternal DHT network.

If you have the power and resources, you need to archive all the good stuff that exists on the internet today, because there’s a very high risk that it will disappear.


    **perfect1000** (2026-12-16 21:48):


    > The dynamics of book torrents and movie torrents are different. Movies are at least a few GB per item, and can go into the tens of GB for high quality rips. The metadata for each movie is a few kilobytes for indexing, under a megabyte if you include all the piece hashes too, and probably a few megabytes of traffic to exchange peer lists and so on.

With books, books can go down to 50kB. It makes little sense to spend 50kB to store which users have 50kB of actual data. You may as well just skip the P2P thing and host the data itself. The data has to be quite big before that tradeoff makes any sense.

This is why AA bundles books randomly into torrents that are several GB each


      **petra** (2026-12-16 23:10):


      > Right. And the bundling, in theory, should make people download other books beside the book that they want, and strengthen the network.


      **adrianN** (2026-12-17 05:38):


      > The P2P thing is for resiliency not for efficiency.


      **qlte** (2026-12-17 07:33):


      > <pre><code>  > books can go down to 50kB.
</code></pre>
This may be true at like an information theoretic level, but very few ebooks on AA are anything close to 50kb. That's something you'd see at Project Gutenberg with  plain text and literally nothing else but AA's average is likely a couple orders of magnitude larger.

A clean, searchable epub is usually around 1 MiB minimum. 2-3 MiB is about what I'd expect for a relatively modern title with an official digital release. <1 would make me suspicious that something is wrong with the upload and would pick something slightly bigger if available.

For historical/pre-digital scans it would be more like 20-50 MiB, and you'd want to preserve the scans even with high quality OCR since it's the only reliable source of truth. Otherwise you might end up with a 99.9% accurate text with plausible LLM hallucinations scattered throughout and no way to verify a given excerpt consists of the author's original words.


    **trilogic** (2026-12-16 22:24):


    > 5 petabytes of data was lost in those servers. Half of that is going around in some sites but the other half is gone for good if this is true. Is a painful loss.

Rumors are that a full pack was sold to training AI models companies several time but can´t confirm. Remember when was possible to download some books or repos, that privilege will disappear in some years.


  **ethersteeds** (2026-12-16 20:14):


  > > it seemed a pain to select only the books / categories / genres I'd be interested in - even if just to help others. But this is essentially what keeps alive even the oldest torrents today: people are doing it because they share an interest beyond the act of file-sharing itself, they care about that file or that digital artefact.

This is an important dynamic that BitTorrent must evolve to facilitate. What imo is badly needed is greater adoption of BitTorrent v2 and its per-file hash trees.

Per-file hashes would make it possible to deduplicate and share files across multiple swarms and greatly facilitate archival preservation.

It could even give rise to a new kind of long term archival clients that you point at a collection of local files you'd like to keep available for others. It could then share into any swarm that contains one of those files, perhaps prioritizing those with the fewest other copies available.


    **syshyk** (2026-12-16 20:20):


    > This is one of my big annoyances of torrents, I want to move my files into how I want them organised... which is obviously impossible unless I start keeping both.

DC++ kind of worked like this, and was much better to suit, but has its own flaws. I haven't thought about this for a good decade to this point, recent update in 2026 to.


      **nine_k** (2026-12-16 20:29):


      > > *I want to move my files into how I want them organised... which is obviously impossible*

Fortunately, this is trivially possible by using either symlinks or hardlinks under Linux and macOS, *and* NTFS links under Windows; FAR Manager makes the latter easy to do interactivity.

I'm saying this because I do this for years if not decades.


        **Maakuth** (2026-12-16 20:48):


        > Reflink copies in CoW filesystems is another way to do this and with less leaky abstraction.


          **nine_k** (2026-12-16 22:51):


          > An excellent solution for zfs or btrfs; reflinks are basically hardlinks with benefits. But since I'm never going to update individual files I downloaded, the CoW should never be triggered.


            **LtdJorge** (2026-12-17 00:07):


            > Or XFS


        **syshyk** (2026-12-16 20:50):


        > Sorry I do realise this is possible, but it is not the easiest, specially with automation moving them around etc, I guess I could automate the links but the short answer is im not going to.

Because I don't really use torrents now.


        **NooneAtAll5** (2026-12-17 01:13):


        > https://xkcd.com/2531 (https://xkcd.com/2531)

https://xkcd.com/981 (https://xkcd.com/981)


        **shingoshoji** (2026-12-17 03:43):


        > And this is exactly how sonar etc handle torrents, symlinking into your jellyfin/plex library


          **queenkjuul** (2026-12-17 04:46):


          > Yeah, it's great, unless you, like me, fail to notice a docker volume misconfiguration where the hard links silently become copies and my 100TB pool dries up faster than expected


            **QuantumNomad_** (2026-12-17 08:24):


            > Hardlinks are a bit annoying sometimes. I generally like symlinks more. I was moving some data from one hard drive to another, and it had a bunch of hardlinks originally but I forgot that I had that and only after I had finished did I realize, which had caused a lot of originally hardlinked data to be copied twice and now taking up twice as much space on the new harddrive.


        **criticalsamus** (2026-12-17 04:36):


        > You don't have to do that; in Qbittorrent at least, you can rename the files inside the client, so it's pointing directly to your files, no matter what they're named.   Here's a program on github that'll even do it for you automatically; you just set the location in qbit and then in this program click "scan" and it'll find all the matching files in that path and rename them for you.  Then you can recheck the hashes and start seeding.

https://github.com/xob0t/qbt-file-matcher (https://github.com/xob0t/qbt-file-matcher)


      **Zarathustra30** (2026-12-16 20:32):


      > The Tixati client supports changing the paths of individual files an folders and continuing to seed from there.

What gets me, though, is when I want to change a file's metadata. I don't know if per-file hashes could fix that, other than embedding metadata in the torrent itself.


      **whall6** (2026-12-16 21:31):


      > What if it worked on an opt in system? Then you designate resources to an individual file, a person who you trust has selected files you agree with, or an entity that has done the same. Sort of like following a playlist on Spotify.


      **rupx** (2026-12-16 22:56):


      > I still use DC++ private hubs daily in 2026.


      **krick** (2026-12-16 23:02):


      > I think this is ultimately unsolvable problem, which goes far beyond Anna's Archive's torrents not being categorized because not enough effort was done in this direction (which indeed might be their second biggest fuck up after their exceptionally successful PR campaign they pulled off almost exactly a year ago).

I mean, yes, you already have been told that moving and renaming files is not a problem with torrents, I did that all the time. But the next thing I did was noticing that I want to embed *.srt files into movies, and also I need chapters, oh and by the way why not remux *.mp4 to *.mkv for uniformity, and while we are at it, I might also remove audio-tracks I don't want. Obviously, all music will have its metadata updated, and all disc images will be split into tracks. You got the idea.

To be fair, none of it concerns the books, but I suppose it's just because if I ever torrented book libraries, it was only to preserve them in the first place. Naturally, one might want to also embed metadata into PDF files, and convert MOBI to FB2, and fix ancient encodings...

Anyway, my point is that while I agree that more flexibility makes the whole system more robust in practice, there is no limit to how arbitrary may be the data transformations a user might want to perform for completely legit non-esoteric reasons. Ultimately, participating in collectively preserving the data and using it are two distinct activities.


        **HenryLaud** (2026-12-16 23:40):


        > seems like the future of important public data access is serving it up via SQL on NVMe with full trigram indexes, like mcp.scry.io seems to do


        **flir** (2026-12-17 04:12):


        > You need a versioning file system. Append-only.

We're gonna need (much) bigger hard discs.


        **criticalsamus** (2026-12-17 04:48):


        > This wouldn't solve your problem with modifying files (embedding subtitles, deleting tracks, etc.), but if bittorrent had a way of comparing files at the binary level, so that you could just share the portions of the file you have, it would help.  However, the overhead of this would surely make it not worthwhile; .torrent files are already large enough.


      **FireBeyond** (2026-12-17 04:52):


      > I use a reflink in FileBot Node (it also supports copy, move, symlink and hardline) to handle this on my Synology NAS.


    **SSLy** (2026-12-16 20:42):


    > something like https://arkeldata.com/ (https://arkeldata.com/) but without full E2EE?


    **JonChesterfield** (2026-12-16 20:49):


    > This is a weird thing with bittorrent. It is _absolutely_ possible to wire multiple different torrents together and send data between the swarms, including on v1 - at least this hangs together well enough for llm weights spuriously carved up differently by different providers - but it seems to be necessary to DIY your own merkle tree handling in order to have that actually work.


      **palata** (2026-12-16 22:09):


      > > but it seems to be necessary to DIY your own

I don't understand. Doesn't this mean that it is therefore "not possible"? As in, "it's not possible unless someone implements it"?


        **rasz** (2026-12-17 03:51):


        > I, hmm knew someone who knew someone who, used to seed same files to multiple torrents on multiple trackers. One would just load multiple torrents in uTorrent, select paths and even mark which files are active and which it can ignore so you erm someone could seed one file of a big torrent without forcing loading the rest of it.


          **perfect1000** (2026-12-17 06:56):


          > This is generally possible with identical files. Sharing data blocks between non-identical files is much, much more difficult.


    **HaloZero** (2026-12-16 20:55):


    > Oooof, BitTorrent V2 has been around since 2020? Does any mainstream client use it?


      **jimz** (2026-12-16 21:40):


      > It's in libtorrent so anything that builds on top or extends it should have it. So qBittorrent and Deluge, both based off the library, have the capability, and while there are some methodological tradeoffs in the the assumptions TorrentAnalytics makes when they collect data, their data shows that it would be a majority of active users who have the capability as of November 2026.


        **ethersteeds** (2026-12-16 23:30):


        > Building on this:

The top clients on the mentioned TorrentAnalytics list[0] have BEP 52 support: qBittorrent, µTorrent, BitComet, anything using libtorrent 2.0+. Transmission still lacks it; able to open hybrid v1+v2 torrents as v1 in v4.1.0 [1], but has stalled since then.

As I understand, the other side of the ecosystem coin is *tracker* support. They tend to be slow to embrace change and at least initially were hostile to v2. Private trackers in particular are piles of custom code around tracking membership quotas and rule enforcement that would need to be rewritten and validated.

[0] https://torrentanalytics.net/top_client (https://torrentanalytics.net/top_client)

[1] https://github.com/transmission/transmission/issues/458 (https://github.com/transmission/transmission/issues/458)


    **CrimsonRain** (2026-12-16 22:14):


    > KaZaA!


      **aboardRat4** (2026-12-17 01:49):


      > Napster!


        **goodmythical** (2026-12-17 02:01):


        > Soulseek!


          **m00dy** (2026-12-17 05:14):


          > eMule


            **ForOldHack** (2026-12-17 05:44):


            > HotLine!


              **com2kid** (2026-12-17 05:49):


              > VNN2000!

The most niche of file sharing apps. It died when the custom DB engine it used had an error that made it wrap around and overwrite sector 0 on the HD that maintained the index.

At least that is my understanding from what the original programmer of it described over a quarter of a century ago. Iirc he went from running a file sharing network to working at Goldman Sachs. Even back in HS I thought that was so on point as to be humorous.

Edit: JFC chatgpt just informed me the only surviving info about vnn2000 is a comment I made on the slashdot thread announcing BitTorrent in which Bram Cohen personally responded to me. I've had a weird life.


                **synctext** (2026-12-17 08:16):


                > Impressive! Here is my niche file sharing story.

Worked with Aaron Swartz on MusicBrainz back in the day. Still working in file sharing after 27 years, full-time, full-pay. I'm the last Dinosaur.

Everything that is discussed here in this thread is beautiful re-run of knowledge discovered in past decades on how to create collaborative systems and avoid tragedy of the commons. It goes beyond file naming into global consensus on metadata, friction-less giving back, and democratic governance of The Commons. All unsolved since Napster arrived and broke business models. Now AI is breaking even more business models. However, we need to solve file sharing if we want global shared AI. Dream of a single cognitive entity for humanity: Global Brain.

In our university lab we're slowly solving the problem of global sharing by pooling Bitcoins together, buying servers automatically, and giving them maximum autonomy. We finally got self-replicating server tooling working after starting this line of research in April 2016. Only burned through 28 bsc/master thesis students for that :-)

btw Thnx for sharing your sector 0,Bram & VNN2000 story and making HN great.

btw2 Promotional link: https://torrentfreak.com/researchers-create-self-replicating... (https://torrentfreak.com/researchers-create-self-replicating-seedbox-in-quest-for-decentralized-democracy/)


    **stavros** (2026-12-16 23:16):


    > I designed a system that allows you to "donate" disk space to efforts like Anna's Archive or archive.org:

https://airplan.home.stavros.io/iryt7k6bd36p4ag4jsmgwwbuta/e... (https://airplan.home.stavros.io/iryt7k6bd36p4ag4jsmgwwbuta/elephant-overview.html)

It uses torrents, with files named as their hash, for deduplication. You can basically say "I want to donate 2 TB" and the archive server decides which files to send you (the rarest ones).

Unfortunately, I haven't managed to get any interest from archival services, but given the news, maybe I should have tried more.


      **Orbernator** (2026-12-16 23:30):


      > This seems like a very interesting idea! I will take a look at this later!


        **stavros** (2026-12-16 23:32):


        > Thanks, I've been working on it a lot, trying to iron it out. There are still a few weaknesses, but nothing insurmountable.


      **aboardRat4** (2026-12-17 01:48):


      > It's a great idea!


    **knowaveragejoe** (2026-12-17 03:20):


    > iroh-blobs seems like it overlaps. I think iroh is the way forward in many respects.


    **berkes** (2026-12-17 07:36):


    > Afaik that's one of the main practical differences between torrent and IPFS: hashing, sharing and seeding on file or directory level.


  **jMyles** (2026-12-16 20:16):


  > The deadheads have been obsessive since literally day 0 of bit torrent (I believe the very first response on The WELL to the thread where bit torrent was posted was speculation about its usefulness to share dead shows).

What can we learn from them?


    **enneff** (2026-12-16 20:22):


    > Not much at scale. There are only so many bootleg recordings.


      **pigeons** (2026-12-17 01:01):


      > More every day https://bt.etree.org/ (https://bt.etree.org/)


    **metalman** (2026-12-16 22:07):


    > learn from dead heads?  there is no destination or direction, the plan is to go furthur


  **Spooky23** (2026-12-16 20:38):


  > The ai people sucked it dry, so why host it?


    **dmantis** (2026-12-16 21:02):


    > That doesn't make it any less useful for regular people


      **sylos** (2026-12-16 23:04):


      > So it's anathema to ai companies because the information is useful and not controlled by them


    **TFNA** (2026-12-16 21:41):


    > AA was in part a business whose business model was literally selling access to AI companies. They blogged openly about this.


      **skeledrew** (2026-12-17 05:14):


      > Need to cover all those costs somehow.


  **bbor** (2026-12-16 22:35):


  > To be clear, I don't think Annas did much via torrent; the torrents that were available were bulk ones.


  **casey2** (2026-12-16 22:51):


  > It made some companies trillions of dollars (in valuation)!


  **II2II** (2026-12-16 23:16):


  > > manga-like materials

I wouldn't be so quick to dismiss manga. While I generally avoid it because it is difficult to find stories that I would find appealing, I have run across a few that defy manga tropes and we're worthwhile reads (the example coming to mind was about a family raising a child with autism).

That said, I do agree with you. There are certain things that I wouldn't want to partake in distributing, even if it helped others.


    **robinson-wall** (2026-12-16 23:59):


    > I can't speak for the person you're replying to - but I interpreted this to mean not "manga isn't worth preserving" but "there are certain things I have the energies to care to preserve, and this one isn't my bag"

We've all got our specific niche interests. If enough people archive and serve your niche - great! It's quite likely that much manga content will be well archived and preserved, because it is a significant interest for quite a lot of people.

It's not one of mine either, so my energies might be better focused on preserving what I find most interesting that I think not many others might.

This is also how I prioritise my own media backups and personal seeding policies. What took me months to download, waiting for a seed to come online I always keep seeding, forever. Something that I took 10 minutes to download? It's in the zeitgeist enough that my efforts aren't necessary to preserve and I don't seed much beyond a >1 ratio.

Of course "manga" is its own complicated genre with niches within it, each of which you could apply this argument to.


      **queenkjuul** (2026-12-17 05:13):


      > I'm routinely scanning my oldest files to be sure I'm still serving the hardest found and not the rest. Some of the most obscure are going on 10 years


  **CGMthrowaway** (2026-12-16 23:51):


  > Is there a mirror of Anna's Archive anywhere?


    **jacquesm** (2026-12-16 23:53):


    > Parts of it anyway.


    **petra** (2026-12-16 23:59):


    > https://github.com/cparthiv/annas-torrents (https://github.com/cparthiv/annas-torrents)


      **orbital-decay** (2026-12-17 00:56):


      > It downloads torrent files from Anna's Archive.


  **nextaccountic** (2026-12-17 01:10):


  > I wish we had deduplication of torrents at protocol level: if two different torrents carry the same file or even the same blocks for slightly different files, they could share with each other without user input

This, plus a special category of torrent that can add new files over time (requires adjusting the UX like "download new files as they appear")


    **throawayonthe** (2026-12-17 07:38):


    > that second one at least gets handled mostly okay by torrent v2 i think? the first one is solved by per-file hashes

https://blog.libtorrent.org/2020/09/bittorrent-v2/ (https://blog.libtorrent.org/2020/09/bittorrent-v2/)


  **charcircuit** (2026-12-17 04:31):


  > Isn't this just a problem with your torrent client? Nothing forces you to download all of the files in a torrent. You can just download a single file from within it.


  **qubex** (2026-12-17 08:01):


  > I had the bandwidth but I never managed to amass the enormous amounts of storage required. I hope that by the time I do they’ll still be out there to mirror. I am/was a premium member and Anna’s Archive were instrumental in helping me create a digital replica of my own paper library so I can bring a copy with me on my e-reader’s microSD wherever I go. Very sad indeed.


**aanet** (2026-12-16 19:32):


> Oh wow. This is tragic.

I had previously sent some donations their way…

This is such a big loss


**Vivek-KY** (2026-12-16 19:32):


> that public key bit says everything. they know fake Annas will pop up the second this spreads lol. hope the savings actually keep the backups alive and this is not just a very polite goodbye


**scuppernong** (2026-12-16 19:33):


> over/under 1 month till there's a replacement service/mirror


  **Aachen** (2026-12-16 20:18):


  > Is over/under like inviting people to guess? Or just an alias for "About"? I'm not sure how to read your comment


    **gosub100** (2026-12-16 20:42):


    > its slang from gambling. it's the "midpoint" where the winners/losers would be mostly equal (not necessarily number of win/lose, but the money balances). the over/under on a fair coin is 0.5

they are saying they believe it will be 1mo before it's back


    **colinsane** (2026-12-16 21:02):


    > it's betting jargon. "i'll take the under" = "i'll bet that it takes under 1 month till there's a replacement service/mirror".

and yes, GP was likely inviting people to bet. in this case, i would take the over: anyone with money can assemble an archive within an order of magnitude of Anna's Archive; very few can keep that online and accessible in the way which sets these projects apart from the rest.

... OTOH this could be a brief moment where there's both "room" for a new archive, elevated/more widespread interest in archiving ("have you heard about how AI companies are destroying books?"), and tools to build software quickly; that's a pretty unique opportunity for anyone ambitious to try something new in this space: i'll cheer on anyone who takes that on.


    **scuppernong** (2026-12-16 22:15):


    > inviting people to guess while providing my personal guess as a starting point


**rarisma** (2026-12-16 19:33):


> End of an Era.


**InsideOutSanta** (2026-12-16 19:34):


> That's sad. They had a lot of great stuff, like 80s videogame magazines. I suspect much of it is also on archive.org, but Anna's Archive was a much more convenient way of downloading these things.


  **myth_drannon** (2026-12-16 22:04):


  > I'm happy I managed to download all the scans of AI magazine from the 80s, and archive.org doesn't have it.


    **wolvoleo** (2026-12-17 01:54):


    > I'm sure they'd be very happy to have them ;)


  **325** (2026-12-16 22:23):


  > Curious, what about old computer manuals or chip datasheets?


    **bpye** (2026-12-17 06:25):


    > If you haven’t already, check out Bitsavers - https://bitsavers.org/ (https://bitsavers.org/)

It is a bit under 2TB, I do have my own copy. I have found their collection super valuable.


**DaveChurchill** (2026-12-16 19:34):


> Th big AI model companies trained on their data and then got their buddies in the government to shut it down to reduce conpetition.

They are terrified of open model progress

Pulling the ladder up behind you is the true way to success in the AI space


  **contingencies** (2026-12-16 22:42):


  > Indeed, that seems to be the most significant event in AI this year.


**ZeWaka** (2026-12-16 19:34):


> Definitely the end of an era, there were so many useful papers.


  **lgl** (2026-12-16 19:57):


  > Tech bros' AIs and LLMs have absorbed all of them, so let's burn all sources now...


    **__MatrixMan__** (2026-12-16 21:55):


    > I think that's the play.  A monopoly on knowledge.


    **voidhorse** (2026-12-17 04:43):


    > Yes. The great ladder pull begins. They've pillaged the commons, time to torch it to ensure the wealth capture gambit plays out.


**shmoil** (2026-12-16 19:35):


> Daum, they did not have a couple of reverse proxies in other jurisdictions protecting the servers?


  **wmchen** (2026-12-16 22:05):


  > Reverse proxies don't do that much to protect origin servers against law enforcement, especially once you're big enough to warrant international LE attention.

You could dump the memory of a single reverse proxy with a search warrant, and have enough information for a subsequent warrant pretty trivially.


    **shmoil** (2026-12-16 22:12):


    > Exactly, so you have at least two, and in jurisdictions different from your servers and different from each other.


**utopianism** (2026-12-16 19:36):


> Damnit, before I got around to grabbing digital copies of all my paper books for a local LLM to reference, as soon as I can afford the hardware to run one!

Gotta bump up the priority on that I guess, while other sources still exist.

Too bad disks are also like 3x the price they were a few years ago...


**rglover** (2026-12-16 19:37):


> We're entering the dark ages of the web aren't we.


  **lukeasch21** (2026-12-16 19:57):


  > The web is increasingly becoming more and more closed off and opaque. I wonder if people in the future will look back and be surprised by things like how you used to be able to visit Twitter without an account, or how you could browse Reddit without uploading your ID. It's sad that with as large as the information economy has become we're losing what made the web good.


**drivebyhooting** (2026-12-16 19:37):


> It’s disgusting that AI companies literally stole all the books and now someone (they?) are burning the library.


**nullorempty** (2026-12-16 19:38):


> Do I understand that correctly that AI companies took all of it and we can't take another book?


  **bluefirebrand** (2026-12-16 19:44):


  > You understand correctly

The ladder is being pulled up in front of our faces


  **zf00002** (2026-12-16 19:46):


  > Cool how that works huh


    **AeroNotix** (2026-12-16 20:35):


    > And y'all be back to Clauding your brains out tomorrow.


**privacyishuman** (2026-12-16 19:39):


> There's gonna be tons of fake links and I've seen fake links commented here so always check https://fmhy.net/reading (https://fmhy.net/reading) or Wikipedia. If you're looking for Z library or any alternatives.


**nmstoker** (2026-12-16 19:40):


> Not great.

I should know, but what's the status with archive.org? I recall the owner had got into a difficult position with some copyright owners that didn't seem winnable (in the absence of dramatic, unrealistic changes in copyright law!) A few of the posts here left the impression the owners could just seek damages at a level archive.org would be unsustainable.


  **badlibrarian** (2026-12-16 20:11):


  > “We survived,” Internet Archive founder Brewster Kahle told Ars. “But it wiped out the Library.” https://arstechnica.com/tech-policy/2025/11/the-internet-arc... (https://arstechnica.com/tech-policy/2025/11/the-internet-archive-survived-major-copyright-losses-whats-next/)

"Do you do backups too, for example to guard against corrupt data getting mirrored across both copies, or accidental deletion?"

John Gonzalez, Internet Archive infrastructure lead: "We have done experiments to confirm that we can back up large portions of our corpus... but this is not a regular practice for us at this time."

https://blog.archive.org/2016/10/25/20000-hard-drives-on-a-m... (https://blog.archive.org/2016/10/25/20000-hard-drives-on-a-mission/)

Set up after the lawsuits that nearly wiped out his personal assets, Brewster Kahle's latest foundation shows $743 million in assets.

https://projects.propublica.org/nonprofits/organizations/991... (https://projects.propublica.org/nonprofits/organizations/991989779)


  **coldstreamflowi** (2026-12-16 20:13):


  > That is the big one I am waiting for. Nintendo alone could probably crush them with the amount of their ROMs on the site. The other day I stubbled across entire TV shows just uploaded in full and have been there for years now. I dont know when but it is coming.


    **too_pricey** (2026-12-17 00:13):


    > This, and it's why I stopped donating to archive.org. Id love to contribute to way backmachine, but don't really want to pay some lawyers by proxy for stuff they really just don't need to host


  **perfect1000** (2026-12-17 07:16):


  > archive.org seems consistently three days away from complete destruction and only continues to survive because it has a decades old library exemption or something. The whole thing will disappear the instant copyright troll's attention is drawn to it.


**dominick-cc** (2026-12-16 19:41):


> Now that all the big AI companies bought access to all this pirated content, too bad nobody else can use the resource now.


**Telaneo** (2026-12-16 19:42):


> Copyright primacy must end.


  **whimblepop** (2026-12-16 19:58):


  > That is such a good phrase. It captures that we are subordinating other social goods to copyright to our detriment in very few words, without sounding extreme or absolutist.


  **epiccoleman** (2026-12-16 20:14):


  > I have been, I think, becoming increasingly radicalized that copyright needs to die.

Especially if you give the AI labs *any* benefit of the doubt about some kind of post-singularity / post-scarcity future - being able to access and remix the collective work of human culture without rent-seeking just seems *necessary*.

And to be clear, I don't begrudge anyone creating their desire to maintain the control over it that lets them extract value from it, that seems fundamentally fair, but it just feels like we're increasingly hobbling the cultural development of our species for economic reasons.


    **entropicdrifter** (2026-12-16 20:52):


    > Copyright in its current form needs to die. Copyright for 5-10 years wouldn't be an issue for most businesses since most make 90+% of their profits within the first year. After 10 years have passed the durability of the physical storage medium starts to decline more seriously and we should prioritize free distribution and let smaller companies like the Criteron Collection (and hopefully a few new competitors to their model) make their money on high quality re-releases.

I mean just imagine how good Bablyon 5 could look if the fans had the *right* to re-render the special effects in 4K. Thousands of nerds would donate their spare computing power for that kind of cultural preservation effort in a heartbeat.


      **epiccoleman** (2026-12-16 21:15):


      > This is almost exactly one of the cases I had in mind - not Bablyon 5, but Metalocalypse, which had a notoriously shitty first season DVD release. (480i, iirc?).

I can think of virtually no reason that it should be illegal for someone in the fandom to do some kind of restoration and distribute it. It's the kind of thing that would make no economic sense for Williams Street to do. It's the kind of thing that really no sensible person would bother with. But still, I would like to live in a world where somebody *could*.

And hell, maybe there's some mechanism where you have to tithe up to Williams Street for some period of time if you do something like that, i don't know. I'm just *sure* that we could have a better system than what we currently have.


    **wavemode** (2026-12-16 21:18):


    > In my opinion, full copyright protection should last 10 years. After that, up until public domain status, copying should become fair use as long as you give credit to the original creator.

The idea that this would prevent creators from profiting after their protections end is laughable to me. They will just re-release the album with remixed tracks. Re-release the movie with new effects and an alternate ending. Remaster the game's graphics. You've now made a new work with a new 10-year clock, all you had to do was contribute something to society *gasp*.


      **garbagecreator** (2026-12-16 23:10):


      > It's not like they didn't think of a better system, in contrary, they know better than you and me how to make it perfect, they just chose not because a bad system to us is a great system to them, as long as the powerful can just exploit the weak without any consequence then society would always be like a forest where we're in the mercy of the predators. The copyright system isn't meant to contribute to society, but to contribute to the wealth of the rich.


    **jen729w** (2026-12-16 21:36):


    > > some kind of post-singularity / post-scarcity future

When I get my first UBI cheque from Anthropic, I'll let you know.

Until then, I make my income by producing information that I charge money for. Production of this information takes up my day.

If I don't get paid for it, I stop producing it. I need a roof and food.

When me and others like me stop producing this new content, everyone will complain that all of the content is slop. Because it will be!

A rosy future.


      **aboardRat4** (2026-12-17 02:41):


      > Being paid for producing has nothing to do with being paid for copying.


        **jen729w** (2026-12-17 03:12):


        > When I spend a week producing something that is then stolen – sorry, *made free* – why would I spend the next week doing the same thing?

What I’ll do is stop making content. Is that such a difficult concept?

If you went to work and at the end of the week your boss said, “sorry, but your content was made open source so we’re not paying you”, are you going back next week?


          **aboardRat4** (2026-12-17 08:17):


          > >When I spend a week producing something that is then stolen – sorry, made free – why would I spend the next week doing the same thing?

If you were selling a week of your time for the price of a CD, it's your business model problem, not the problem of the people who have bought your CD, who legally own it as their physical property and can do anything with it.

>sorry, but your content was made open source so we’re not paying you

I don't care what my boss does with the content I produce. I'm selling him my time, not the content.


    **richardlblair** (2026-12-16 23:59):


    > Copyright isn't real if right to ownership isn't real.

I started using AA to easily obtain copies of the books I had purchased on Amazon for my kindle.


    **__MatrixMan__** (2026-12-17 04:21):


    > It doesn't have to be (post scarcity)-economics.  It can be post-(scarcity economics).  We can start today.


    **bbor** (2026-12-17 04:56):


    > Hot take: I think we’re at a point where the best reaction to copyright is civil disobedience. I.e. blatantly refusing. If someone did that for the right stuff and got the right attention as the singularity continues to spiral upwards over the coming months…

The whole institution could come down a lot quicker than we think. For better or worse, that applies to most institutions…


  **wayathr0w** (2026-12-16 20:45):


  > "Private property" regimes - forcibly imposed on people all over the planet by empire, colonization, & slavery - should end.

No reason anything that's plainly illegitimate about "intellectual property" is acceptable for other kinds.


    **zchrykng** (2026-12-16 21:13):


    > So... when can I move into your house? Or borrow your car without asking?


      **wayathr0w** (2026-12-17 00:16):


      > Under the system you're defending, governments, large corporations, & entities friendly with those institutions can move into my (nonexistent) house or borrow my (nonexistent) car without asking whenever they want.


    **inventor7777** (2026-12-17 02:08):


    > Every time systems like that go in place, the country ends up poor and ruled by a tyrannical government

I'm not saying a system can't be developed that can remedy this, but generally, just eliminating private property will only make the issue far worse.


  **glerk** (2026-12-16 21:08):


  > "Intellectual property" in general is artificially created scarcity and does nothing but hold back progress. A complete fraud in this day and age.


  **otterley** (2026-12-16 21:31):


  > That's an odd take for this forum, considering that most of us earn a meaningful income thanks to the fact that we can legally protect the software we produce for our employers.


    **Telaneo** (2026-12-16 22:20):


    > Your employers should embrace open-source software and licensing, for more or less the same reasons copyright primacy must end.


      **otterley** (2026-12-16 22:26):


      > That's easy for you to say if it's not putting food on the table for you. How are we going to put food on the table after we give our work away?


        **Telaneo** (2026-12-16 22:31):


        > Ask everybody who's losing their job thanks to AI. I don't think they have come up with hard and fast solutions yet (beyond 'find different work', which is a tough proposition in this economy, and UBI, which is a tough sell to many), but they're getting there.

If your job only exists because of a legal fiction style moat that doesn't do society any actual good (on the contrary, it does society a great deal of harm!), your job never deserved to exist in the first place.


          **otterley** (2026-12-16 22:42):


          > Don't deflect by changing subjects to AI.

You should come down from your ivory tower and have grounded, in-person conversations with people like professional musicians, TV and movie crews, and journalists about this. I think you'll walk away with a different perspective, if not a bruised face.


            **Telaneo** (2026-12-16 23:06):


            > It was not my intention to change subject. I believe that those out of work developing copyrighted software will find themselves with the same problem that those who are out of a job due to AI, and that we should find solutions to those problems. I don't know what those solutions will actually end up being. I don't have any that I can say I'm confident enough in to whole-heartedly support, at least at time of writing this.

I imagine that those categories of people you mention will see great joy in being able to remix culture without fear of prosecution. Most of the people behind a lot of the culture I'm surrounded with are constantly fighting copyright, either through having to constantly skirt around certain media at time of creation, restraining their creativity because said media is just radioactive, or abuse directed toward their back-catalogue, because what wasn't radioactive yesterday turned out to become so today. Maybe I'm just in some bubble when it comes to that, but that's just, like, my opinion, man.


              **otterley** (2026-12-17 06:27):


              > They could create their own original works instead, and enjoy the protection instead of fighting against the system.

I don’t take issue with sampling per se, as long as it’s done fairly, but if you take the incentive away from people to produce, there will be less high quality original material produced. If it becomes a free for all, new original material upon which remixes and sampling relies could dry up. That’s not a good outcome at a macro level.


            **aboardRat4** (2026-12-17 02:52):


            > > I think you'll walk away with a different perspective, if not a bruised face

There was a whole war, not just bruises, in the USA, when the people who said that workers should get paid fought with those which believed that they should be beaten.

You are arguing on the side of a protection racket cartel.


              **otterley** (2026-12-17 05:03):


              > I truly have no idea what you’re talking about. I’d like to remind you that we fought an actual war for independence and when we created our Constitution afterwards, allowing Congress to issue copyright was put in there from the beginning.

So if you have an issue with a so-called “protection racket” (even though you clearly don’t understand what a protection racket is) you have the founders of the USA to blame.


                **aboardRat4** (2026-12-17 08:15):


                > The Constitution doesn't say much about what they actually mean by copyright. I interpret this as "nobody has a right to claim they have written a book that was actually written by you". It's about attribution, not about spreading information.


      **badlibrarian** (2026-12-16 23:03):


      > Open source licensing is built atop copyright. Remove copyright and GPL falls instantly.


        **Telaneo** (2026-12-16 23:08):


        > But we gain the ability to use any code as if it were open-source. Without copyright, open-source licensing isn't needed. That's a good thing.


          **badlibrarian** (2026-12-16 23:43):


          > Abolish copyright and you replace it with patents, trade secrets, and whatever new nonsense some of the worst people on earth will come up with. Before we abolish copyright, we should wait until Larry Ellison dies just to be safe.


            **Telaneo** (2026-12-16 23:50):


            > The patent system's only marginally less broken than copyright, so I'll happily throw that out of the window too if that's what needs to be done to get rid of copyright, although I have some faith it can be reformed, at least more than I have about copyright. Trade secrets probably also shouldn't be a thing. You know, maybe we should throw the idea of intellectual property out the window completely. Nobody should be able to 'own' an idea.

Don't let bad people set the standards.


              **badlibrarian** (2026-12-17 00:05):


              > I'm inclined to agree, but having read that exact statement for over 30 years I also feel obligated to warn you, affectionately: don't let the collapse of western civilization hit you on the ass on your way out.


            **ndriscoll** (2026-12-17 00:33):


            > We can abolish copyright and patents and trade secrets, you know. In fact, we could demand GPL as law (like consumer protection/competition law could just say all software must come with source code).

If people could just remember that monopolies are bad, we could get rid of them.


        **aboardRat4** (2026-12-17 02:47):


        > GPL is a joke. Open Source is not and has never been about copyleft.

Open source is people paying for public audit and for modifications needed to make the software do what you want and not what the previous customer wanted.


          **badlibrarian** (2026-12-17 03:53):


          > Ok, but Creative Commons, BSD, MIT, Apache licenses are all built on copyright too.


        **CamperBob2** (2026-12-17 04:43):


        > Open source licensing is toast.  It died about five seconds after Copilot was announced.

And yes, that was a Good Thing too.


    **aboardRat4** (2026-12-17 02:45):


    > >most of us earn a meaningful income thanks to the fact that we can legally protect the software we produce for our employers.

Might have been so in 2010, but in 2026?

Most of us get paid for writing code which either never sees the world (backend), or only ever sees the world as compiled apks.

Even those apks can usually be open sourced without much loss to the company's profits.


      **otterley** (2026-12-17 05:13):


      > Yes, even in 2026.


  **easyThrowaway** (2026-12-16 21:42):


  > I mean, it has ended already for just a selected class of individuals. It's for the peasants that's still alive and applicable.

Also, if you ever worked for a major music label, you'd find out that it has always been like that. Did you hear about the sampling case of Doechii vs Gotye[1]?

Well, if you did it's because this time they forgot Gotye still had enough money to sue back. You have no idea how many million-dollar tracks are a total rip-off of lesser known and unsigned artists, who after asking for sample or track rights clearance got told "lol you and whose army? good luck with your lawyers expenses".

[1]https://www.rollingstone.com/music/music-news/gotye-doechii-... (https://www.rollingstone.com/music/music-news/gotye-doechii-somebody-that-you-used-lawsuit-explained-1235675692/)


**hereme888** (2026-12-16 19:44):


> Turns out hacking large content providers like Spotify is not a good idea.


  **foltik** (2026-12-16 19:49):


  > "hacking"


**getcrunk** (2026-12-16 19:45):


> This is a conspiracy theory.

I have no proof. It’s just a random thought that came into my head. I literally thought of this last night, then I wake up to this news.

What if Anna’s archive was made for/by one or some combination of these ai companies.

If they knew they needed to get all the worlds books, sure would be convenient if some other entity did all the dirty work of consolidating all that data


  **TFNA** (2026-12-16 19:54):


  > Anna's Archive started as a mirror of LibGen (the future of which was looking uncertain due to schism) and Sci-Hub (which was no longer accepting new submissions due to a court case). Plenty of drive within the filesharing community to create such a thing, no need to assume clandestine AI company involvement.

That said, there is a longrunning conspiracy theory that AA had support from a non-US state actor.


    **wolvoleo** (2026-12-17 02:34):


    > > That said, there is a longrunning conspiracy theory that AA had support from a non-US state actor.

In that case it might be more than a coincidence that the biggest 20 state actors are currently rubbing shoulders together and making deals?

I don't want to propagate conspiracy theories but this kinda makes sense.


**throw_a_grenade** (2026-12-16 19:46):


> I hope they're mistaken that this is "L"E action. Maybe someone used offensive AI to take them down, which I hear is cheaper nowadays, and they just lost contact with their servers.


**mfru** (2026-12-16 19:49):


> This is a sad day for humanity


**NoImmatureAdHom** (2026-12-16 19:49):


> "Anna", Alexandra Elbakyan (of SciHub), Z-lib and LibGen people all deserve a Nobel Prize. They've done far more for science than most Nobel winners.


  **FarmerPotato** (2026-12-16 20:57):


  > Funny.

By the rules, let’s wait twenty years to see how many citations point to Anna’s Archive as foundational.


    **eggy1** (2026-12-16 21:30):


    > I mean, yeah I'm sure they won't get any direct citations, but it would be ridiculous to assume that in 20 years there won't be many, many, scientists and researchers who can directly trace their career to being dependent on Anna's Archive at some point.  Read through this thread and you'll see examples of this.  Then remember how large the world is.


      **NoImmatureAdHom** (2026-12-16 22:04):


      > Especially people starting out with little means, or no access to institutions which might provide these papers


    **tpetricek** (2026-12-16 21:38):


    > Does saying thanks to "shadow libraries" in general in a book acknowledgements count? https://www.cambridge.org/core/services/aop-cambridge-core/c... (https://www.cambridge.org/core/services/aop-cambridge-core/content/view/80EC042BE83E576767A8257E6803F450/9781009492348ack_xii-xiv.pdf/acknowledgements.pdf)


**host3** (2026-12-16 19:52):


> It's sad that certain companies can compress these books into model weights for free, while a human can no longer retrieve the originals from the source.


**fidotron** (2026-12-16 19:53):


> Must stop anyone else being able to train on all of it so easily, obviously.


**7a4d15b7** (2026-12-16 19:53):


> The entire database is 1.1 PB, and based on current cloud storage prices, it could be saved for just $4K per month.


  **Aachen** (2026-12-16 20:13):


  > "just"!

Do you have two spare incomes (for high-income countries' standards) to dedicate to storing this?


    **bawolff** (2026-12-16 20:16):


    > I mean, it is 4k for a significant chunk of all human knowledge. What a time to be alive that it is only 4k a month.


    **ybshin** (2026-12-16 21:27):


    > to put it in perspective, how much do you think it costs to run a single average size brick and mortar library?

spoiler: the mountain view public library has an annual budget of 8mil


      **doctorpangloss** (2026-12-16 22:33):


      > you are comparing something that exists for well liked aesthetic reasons to a site that tried to monetize people with data hoarding fixations for AI companies with budgets.


    **golem14** (2026-12-17 05:32):


    > I mean, find 10 (or 100) like-minded friends you can trust and share the cost. Not easy perhaps, but also not impossible.

Fahrenheit 451 (the Truffault movie) has a similar ending, worth watching again.


  **badlibrarian** (2026-12-16 20:14):


  > For a very specific definition of "saved."

Multiple providers needed for preservation. And given that AWS Glacier number, $60k to download it.


    **7a4d15b7** (2026-12-16 20:23):


    > aws is too expensive, i looked at offshore provider prices


  **asveikau** (2026-12-16 20:16):


  > Might be good to include the cost of a lawyer.


    **chronogram** (2026-12-16 20:21):


    > Host it in Russia?


      **vlyan** (2026-12-16 21:45):


      > unfortunately, the Russian government is even more retarded than outsiders believe it to be. the geopolitical decisions made by the big Poo might seem retarded enough, but that's nothing compared to the retarded shit we have going on internally. you would think decriminalizing piracy of American/European IP and becoming a safe haven from DMCA would be a logical decision, considering that we have been largely severed from the Western economy almost five years ago now. but nope.


      **camel-cdr** (2026-12-16 21:58):


      > The drawback is your servers could get bombed. Took down libgen for a few days a couple of weeks ago.


    **7a4d15b7** (2026-12-16 20:25):


    > don't need lawyer when your in jurisdiction copywrite laws doesn't apply


      **asveikau** (2026-12-16 20:42):


      > True to an extent, but I don't think they'll completely leave you alone.  Maybe they arrest you when you're on vacation or something.  I think there's a reason the people running this stuff try to stay anonymous.


    **catlikesshrimp** (2026-12-16 22:13):


    > You can archive an encrypted copy, and not give access to anyone. Cold storage.


  **hetspookjee** (2026-12-16 20:33):


  > Every Google AI ultra license of 219 gives you 30tb storage. For just 8k /mo you can store it (how long tho) and also have about 37 subscriptions of Gemini!


    **kitbuqa** (2026-12-17 00:15):


    > won't google nuke your entire account having that many copyrighted files


      **barbacoa** (2026-12-17 01:00):


      > People compress and encrypt the files.

totally_not_pirated_media.rar

If they see too many people download an encrypted file they will disable file sharing. They know what you're up to.


      **hetspookjee** (2026-12-17 06:12):


      > Yes of course the comment wasn’t made as a serious idea


  **jandrese** (2026-12-16 20:35):


  > That's like 40 drives worth of storage.  A decent amount but completely in the realm of a well to do enthusiast.  Unfortunately now is a terrible time to be buying large numbers of hard drives, you would end up paying $1,000 for each most likely.


  **wuschel** (2026-12-16 21:03):


  > Or you go the LTO-8 tape backup route:

12 TB tape at 80 EUR cost => 8K EUR w/o VAT with 100 tape cartdridges and some cleaning tapes

3000 EUR drive hardware

I'd assume well meaning people would like to purchse the contents of Anna's Archive.


  **doublerabbit** (2026-12-16 21:47):


  > > based on current cloud storage prices

Those instances would be dead in seconds at the rate the LEO were going at AA.


**yoavm** (2026-12-16 19:53):


> That's terrible. We really need a more resilient system. An index that just points to hashes, and IPFS/WebTorrent for getting the files from wherever it is. People contributing their empty storage as much as they can.

I tried to do some of it with TeaTime and Levin but clearly the solution needs to be more polished and stable.

[0] https://github.com/bjesus/teatime (https://github.com/bjesus/teatime)
[1] https://github.com/bjesus/levin (https://github.com/bjesus/levin)


  **TFNA** (2026-12-16 20:10):


  > When AA appeared, there was the impression that behind the scenes there was a more resilient system than previous shadow libraries, designed to keep the collection safe forever. To read this announcement that suggests there really was just a few easily confiscated servers, is baffling.


    **numeri** (2026-12-16 21:08):


    > It could be that there's some kind of legal pressure or threat that makes them want to capitulate rather than continue, even if they could do so technically.

Or it could be that despite all their best efforts, they lost this cat and mouse game.


**demo4567** (2026-12-16 19:55):


> Thank you Anna. The leech that is the paper publishing industry and the colleges that siphon and lock away human ingenuity is the root of pain and suffering


**usern20261210** (2026-12-16 19:58):


> what about the other annas-archives domains that are still up and running?

edit: .io ? is ? .mx ?


  **okular** (2026-12-16 20:30):


  > Seemingly all show the same message.


  **balkotdude** (2026-12-16 20:37):


  > Looks like all are gone. .gd and .pk are displaying the same message. Sad day indeed.


    **usern20261210** (2026-12-16 21:20):


    > .io ? is ? .mx ?


  **eyya** (2026-12-16 23:53):


  > .is is up


  **solongaa** (2026-12-17 01:00):


  > These are fake/scam AA domains unrelated to AA.

1. They were never linked from the official AA sites.

2. They don't work like normal AA. They require registration for even the slow download links

3. In Wikipedia's talk pages they're discussed as being fakes

4. They have a linked X account with 2 posts, each full of replies from people claiming they just take their money but not letting them download.


**nphardon** (2026-12-16 19:59):


> We can't have anything nice.


**hitekker** (2026-12-16 19:59):


> I believe this was inevitable when Anna's Archive started referring to the assets as their own data. They got sloppy.


**bilekas** (2026-12-16 20:01):


> Interesting in Italy it's already redirecting to a Legal Takedown site "ATTENZIONE SITO ILLEGALE".

What a shame. I find it frustrating all the Ai companies were allowed to take all the content from it for training before the takedown was enforced. Or maybe I'm reading too much into that.


**dnnehgf** (2026-12-16 20:01):


> setting aside the dialectical reversals whereby any technique of decentralization is merely commoditizing a complement to the next authoritarian centralizer, or whereby any technique sufficiently powerful to wrest power from the strong is going to get eventually monopolized by new or incumbent centers, or else whereby nothing explodes our dependency on a given technique more efficiently than its being monopolized by the few — you cannot help but just be impressed by the sheer competence of anna's archive.

i don't know exactly what went into their operation, but my general sense is that they were up against forces stronger than those facing small nation states or large public companies. they always seemed to be several steps ahead in a game of 4d chess that to most actors would be frivolous but that to serious punks like this is actually necessary. i would be surprised if they did not have fallbacks in place for scenarios like this.

above all i hope they are personally teaching their skills to others; some tradecraft is difficult to put into a book.


  **ricksunny** (2026-12-16 20:37):


  > Their exfiltration - and rendering freely available/torrentable - of OCLC's index of books database (of worldcat.org fame) remains in my mind one of the most demonstratively informative feats of Anna's Archive. Before - outside of OCLC at least - we didn't know what the closed universe of all books ever printed was.  Now we do (through last year at least) - an index listing of every book in its database (not the book itself!), collectively still terabytes in size.  OCLC did invest a lot of human-hours to enclose that universe, implicitly imbuing it with the benefit of their branding that 'this universe is now closed, by the most authoritative nonprofit institution in the space'.  Shadow library efforts would have no way of measuring progress against a 'whole' without that index.  Now they have a clear water-line to measure their progress (and fundraising efforts) up to.

But in so doing, Anna's Archive put the lie to the idea that the nonprofit OCLC was producing a free public good.  When OCLC recognized the intrusions, it steadily clamped down on security rather than take the 'information wants to be free / make information more resilient by wide distribution' posture that might have been expected of their nonprofit initiative.  That too without violating any authors' copyright.  But no, we were instructed by example what OCLC's priorities are.

Is OCLC 'bad' for putting a moat around their data?  I'm not saying that.  But we should not fool ourselves that the paradigm even for a library-empowering nonprofit is anything besides 'sip our data, but you must not reproduce it wholesale'.


    **mmooss** (2026-12-16 21:00):


    > > Is OCLC 'bad' for putting a moat around their data? I'm not saying that.

Why not? I don't know why people relieve them of their responsibilities and buy into the idea that anything for money is justified or inevitable.


**submeta** (2026-12-16 20:03):


> What a sad day. This is not the way things should be.


**srvmshr** (2026-12-16 20:03):


> Terrible news for future of accessible knowledge. Maybe it is a good reminder to look up other shadow libraries too (and donate/support if possible):

https://open-slum.org/ (https://open-slum.org/)

The above maintains a dashboard of popular shadow libraries uptime and availabilities. The details seems to be refreshed frequently


**lisp2240** (2026-12-16 20:03):


> This is devastating. Only a small fraction of books have been backed up. In the next global recession humanity will lose a large chunk of accumulated knowledge. This is the burning of the Library of Alexandria. It's a crime against humanity.


**henriquenunez** (2026-12-16 20:03):


> I hate this universe. Welcome to 500 AD


**yewenjie** (2026-12-16 20:05):


> How hard is it for someone to restart the project independently from the backups?


  **f3408fh** (2026-12-16 20:19):


  > You'll have to use a high-risk payment processor, for one. When I paid for AA I paid with an amazon gift card. Not sure what logistics are involved in converting amazon gift card income to a usable bank account. There's also the data size, which is hundreds of terabytes according to Google AI. And then the cost of egress traffic if you scale, etc.


    **skywal_l** (2026-12-16 20:43):


    > Isn't it what crypto is for?


      **fc417fc802** (2026-12-16 21:18):


      > That and tor. I don't understand why anna's archive was on the clearnet.


      **unintelligibled** (2026-12-16 23:58):


      > They did take crypto payments, but if you aren't washing it properly you are writing your transaction to an immutable ledger that can be seen by anyone. Meaning if you are depositing or withdrawing through an exchange (which all use KYC now), you are very clearly and permanently defining a link between you and the transaction. The FBI had a field day especially with a huge sweep in 2022 because so many trafficking operations blindy believed bitcoin == anonymity.


        **wolvoleo** (2026-12-17 02:14):


        > I thought something like Monero managed to obscure the ledger? I dont know the tech well enough to understand how it works or of there's any caveats though.


**FrustratedMonky** (2026-12-16 20:05):


> It is confusing why AI companies are allowed to ignore copyright<sp>.  Is it just a case of  'To Big to Do Anything'?


  **burnt-resistor** (2026-12-16 20:12):


  > Copyright?


  **layer8** (2026-12-16 22:39):


  > If AI companies publicly redistributed their training corpus verbatim, there would be consequences as well. Conversely, if AA didn’t do that kind of redistribution they’d probably still be in business.


    **amour_propre_** (2026-12-16 22:53):


    > As long as you make money of it then it is fine. As soon as you do a global public service then suffer the consequences,


      **1gn15** (2026-12-17 02:58):


      > That's not what your parent comment said.


  **charcircuit** (2026-12-17 02:05):


  > It is common in copyright law to have exclusions for academic use, transformative use, or AI use.


  **kshri24** (2026-12-17 02:19):


  > They themselves used Anna's Archive for building their models. It should be called "Anna's Intelligence" at this point.


  **JakeAl** (2026-12-17 02:58):


  > Money. AI companies aren't subject to federal hacking laws either apparently. Just more laws for thee and not for me bullshit.


**sweetdingoes** (2026-12-16 20:05):


> Shameful


**LoganDark** (2026-12-16 20:08):


> Anna's was one of the only lifelines for a close friend of mine. It will be missed dearly... seriously FUCK whoever did this.


  **waynecochran** (2026-12-16 20:57):


  > Can you elaborate on this? In what way was it a lifeline? I am not a user of this site so I am not familiar how it becomes so critical to be able to access for some. Genuinely curious.


    **fiberhood** (2026-12-16 21:04):


    > it was the easiest way to search for (and download) any book or science paper because the original shadow libraries are no longer online.


      **waynecochran** (2026-12-16 21:47):


      > Sure -- I understand that. Maybe I took word "lifeline" too strongly.


    **LoganDark** (2026-12-16 22:03):


    > It is not exactly the specific site in particular, but more what it enabled that is so important.

Finding new books to read is one of the few sources of enrichment they can sustainably handle (for reasons including severe chronic illness), and Anna's had one of the best collections of books outside of academia, with a very friendly and usable search engine.

Anna's was quite important for them, and it's very devastating to see it disappear so suddenly. I find that the other clearweb archives are quite difficult to use in comparison, and focus more on just academia. While they do have slightly more than that, they don't have as much as Anna's did.

I do mean lifeline in the way that you interpreted it. It is quite important to their well-being to have escapes like this, and it feels like one just closed off. They do not have very many.


  **alex1138** (2026-12-17 01:37):


  > You're not being subtle but I concur with 'fuck whoever did this'

My question to the law: is this really the fight you want? You prefer focusing on this rather than actual criminals doing real harm?


    **perfect1000** (2026-12-17 07:31):


    > What do you define as harm? I can tell you what the legal professionals define as harm, and it isn't murders or bike thefts.


      **LoganDark** (2026-12-17 08:20):


      > Fascism


**testfrequency** (2026-12-16 20:08):


> Sad.

Anthropic must be devastated.


**cm2012** (2026-12-16 20:08):


> One interesting aspect of this today that wasn't true when the Spotify leak happened is that now anyone (if they had full access to Anna's archive Spotify export, including all metadata and all song files) could vibe code (illegally) their own version of Spotify in like an hour. It seems like that would be impossible to stop because vibe coding is so distributed. That's  a genuine threat to Spotify's business model. It's very interesting to think about.


  **wolvoleo** (2026-12-17 02:04):


  > I don't think they ever published the music though. Just the database of titles and artists.


    **cm2012** (2026-12-17 02:11):


    > They said that they were going to release them if I remember correctly but never ended up doing it. I also see some people saying they did put it on torrents briefly.


**ktosobcy** (2026-12-16 20:08):


> This is so fucked up on so many levels is beyond any words...

BigTech is stealing data, content left and right and not a scrach on them but providing and sharing humanity knowledge and creation is suddently the biggest crime against humanity...

akin to burning library ffs...


**yeetosaurusrex** (2026-12-16 20:10):


> Oh man this is so sad. Free access to scientific research is so important. Wanted to learn some detailed anatomy of a certain part of the body recently after an injury and the standard medical textbook was $1000 to purchase. Publicly available info wasn’t really going to cut it. Unbelievable considering most of the work going into that book would have been publicly funded. Anna’s archive directly improved my health.


  **tonyarkles** (2026-12-16 23:24):


  > > learn some detailed anatomy of a certain part of the body recently after an injury

The way that's phrased... friend I really hope things have healed for you.


    **yeetosaurusrex** (2026-12-17 06:55):


    > oh I didn't mean that body part, haha! Can see your point on second reading.


**damnitbuilds** (2026-12-16 20:10):


> So, just like they did with real books, the AI companies have got all the text out and are now destroying the source so no-one else can access it.

FUCK BIG AI !


**lifestyleguru** (2026-12-16 20:10):


> Ladder pull up going at full speed on all fronts. Employment, real estate, local compute, knowledge.


**george_max** (2026-12-16 20:11):


> For anyone who needs this service, I recommend visiting this site.

https://open-slum.org/ (https://open-slum.org/)

Z-library and Libgen has most of what Anna's Archive offered, at least for me.


  **whimsicalism** (2026-12-16 20:51):


  > ive never understood the appeal of annas archive, to me it seemed mostly an attempt to monetize through affiliates what zlib/libgen offered


    **eleventen** (2026-12-16 21:03):


    > The zlib desktop app with built-in Tor is perfect. Fast, free downloads without hunting for a working mirror among 30 broken links.

https://z-library.sk/z-access (https://z-library.sk/z-access)


    **adrian_b** (2026-12-16 21:03):


    > When it first appeared, I also had the same opinion.

But then it improved a lot, while libgen degraded a lot.

In recent years it had the best search and it was also the only place with relatively new research articles, after SciHub was frozen.

I pay a lot of money for access to some professional resources, like the on-line libraries of several IEEE societies, but even for the content that I had already paid I preferred to access it on Annas archive, as finding it was much faster and without a lot of inconveniences, like having to login again very frequently and all kinds of annoying delays and restrictions.


      **whimsicalism** (2026-12-16 21:54):


      > maybe its better for scihub usecases, i havent had to use scihub in quite some time so dont know.

but zlib is absolutely better for books in all respects except being login gated.


        **akho** (2026-12-17 08:25):


        > zlib takes books down after copyright notices.


      **perfect1000** (2026-12-16 21:55):


      > This is part of a cycle. Websites, especially pirate websites, come and then they fade. Libgen was great, then it wasn't. AA was great, then it wasn't. There was something here called Polizei Stressi. It showed where public demonstrations were. Then it got abandoned. No doubt someone else made another one, maybe with AI. It's just the natural cycle of things.


    **TFNA** (2026-12-16 21:56):


    > By the time AA appeared, LibGen instances themselves were mainly monetized sites. The original altruistic and non-profit Library Genesis that Bookwarrior founded got eclipsed by profiteers a decade ago.

As for Z-Lib, AA expressly encouraged uploaders to contribute to it, and AA would receive those contributions downstream.

AA was pitched as a new-generation shadow library that would back up earlier sites and be more resilient than them in the long term. Alas, that is not how it happened.


  **rzk** (2026-12-16 20:57):


  > Anna's Archive also had archive.org books. This is a sad day.


    **tad_tough_anne** (2026-12-17 04:44):


    > Waitwaitwait—Did it have the books Archive.org doesn't lend out?


  **photios** (2026-12-16 21:07):


  > Thank you! Probably the best comment among the "I haven't seeded a single torrent in my life, but let me tell you how to fix BitTorrent" crap in here.


  **flexagoon** (2026-12-16 23:08):


  > FMHY also has a lot of options

https://fmhy.net/reading (https://fmhy.net/reading)


  **jhatemyjob** (2026-12-16 23:14):


  > Thank you! I rarely read HN these days, and when I do I mostly regret it after... but today, I am so glad I opened HN because I probably would never have found this.


  **flycaliguy** (2026-12-17 00:24):


  > That one called WeLib was especially useful for textbooks!


**jmakov** (2026-12-16 20:11):


> Why not upload it to usenet?


**ramblerman** (2026-12-16 20:11):


> Fuck dario amodei and his lackeys. I realize this is not a proper HN post, but I've been here 16 years.

If there was ever a time to re-ginite the hacker movement, to realize how important it is to ensure a future where we can run the most powerful LLMs on our own machines and fight these fuckers.

They trained on our collective knowledge, but now no one else can.


  **Analemma_** (2026-12-16 20:22):


  > There's no evidence that Anthropic was behind this, it's not like tons of other powerful lobbies haven't been gunning for AA for a long time. Can we have a little serious thinking and less random outrage here?


    **ramblerman** (2026-12-16 22:11):


    > I didn't say Anthropic was behind it, nor is it random outrage.


**outlore** (2026-12-16 20:18):


> Damn, how's Dario gonna train Opus 7.5 now :( /s


**VortexLain** (2026-12-16 20:19):


> This is horrible use for access to the human knowledge at large, what can we do today to preserve what is left? Is there a list of torrents to seed?


**aestetix** (2026-12-16 20:20):


> So.... it's ok for Anthropic and OpenAI to download all the books and train their closed for-profit AI models, but it's not ok for anyone else to have access to the same books for whatever reason they need?

I rely extensively on Anna's Archive and Libgen for getting books that are either out of print or prohibitively expensive (many academic books cost hundreds of euros). In most cases the authors are either deceased, or happily approve of you downloading the book for free if you ask, they just want people to read their research.


  **_ink_** (2026-12-16 22:06):


  > Welcome to the digital feudalism


**yepguy** (2026-12-16 20:21):


> Really sad to see this. Anna's Archive had become a central part of my AI-assisted study workflow. I still purchased a legal copy (usually paper) of each book for myself, but need a DRM-free ebook to feed my agent. Looking forward to seeing whatever hub emerges next.


**fierycatnet** (2026-12-16 20:23):


> I hate seeing news like this. Seems like an end of an era. Can't they move servers somewhere else? Information should be free, especially in the age of AI.


**NKosmatos** (2026-12-16 20:25):


> Sad news :-(
Information should be free, especially academic and scientific knowledge.
Yes, the boundaries between freedom and piracy are very thin and frequently broken for big companies (AI training), but this doesn't mean that Anna's Archive should stop.


**rodolphoarruda** (2026-12-16 20:26):


> RIP. Thank you for your service! Will be remembered.

Folks, now it's time to stop pure accumulation and start reading all those downloads for once and for all.


**segmondy** (2026-12-16 20:27):


> Well, at least they provided seed data to kick off LLMs.  If you're trying to build your own model from scratch sucks for you.  My conspiracy theory hat, current AI companies are happy about this.  Another bar has been raised for new competitions.


**rpgdigg** (2026-12-16 20:27):


> Pulling up the ladder.


**nothrowaways** (2026-12-16 20:28):


> I am sure Dario/ anthropic has a copy.


**matteohorvath** (2026-12-16 20:28):


> rip


**nekusar** (2026-12-16 20:29):


> So after Scam Altman and Wario Amodei and Jensen Huang all pirated EVERYTHING from here.. now they close the training loop by blocking it for everyone else.

This day is similar to the burning of the Library of Alexandria.


**thorum** (2026-12-16 20:33):


> I was thinking the other day that, given the current landscape of cyberattacks and developments in cryptography, operating a site like this has probably become much riskier. I wonder if that had anything to do with the closure.


  **GTP** (2026-12-16 20:35):


  > Not in the short to medium term: nation states have juicer targets to use their limited resources on than fighting piracy if they gain the capability of breaking Cryptography.


**officeplant** (2026-12-16 20:35):


> Surely now they will raid AI companies for doing the exact same crimes.

Surely.


**guidovranken** (2026-12-16 20:40):


> It must just be a coincidence that AA's lifespan overlaps exactly with the establishment of the new oligarchy, who also benefitted most from it.


**650REDHAIR** (2026-12-16 20:43):


> AI stealing data is fine though and totally legal and moral.


**morphle** (2026-12-16 20:49):


> You can now search for the code and torrents on a magnet search engine:

https://bt4gprx.com/search?q=annas-archive (https://bt4gprx.com/search?q=annas-archive)

A lot of magnet links went active today.

For example 'academia, zlin3, r theses' in the names they are sub-indexes


**gokuljs** (2026-12-16 20:51):


> The double standards are ridiculous. All these companies stole everyone’s work to train their AI, and now they’re locking everyone else out so no one else can reap the same benefits.


  **sedictious** (2026-12-16 22:29):


  > The biggest problem isn't that they're creating a hostile space to adverserial models, but humans in general

No more free internet, no more sharing without your work fed back to the machine, no more social contract underpinning all of our online communications. Even funding that would be used for humans gets redirected to AI. I go back to C.S Lewis more and more these days:

>  “We all want progress. But progress means getting nearer to the place where you want to be. And if you have taken a wrong turning then to go forward does not get you any nearer. If you are on the wrong road progress means doing an about-turn and walking back to the right road and in that case the man who turns back soonest is the most progressive man. There is nothing progressive about being pig-headed and refusing to admit a mistake. And I think if you look at the present state of the world it's pretty plain that humanity has been making some big mistake. We're on the wrong road. And if that is so we must go back. Going back is the quickest way on.”


**cdrnsf** (2026-12-16 20:52):


> I assume similar action will be taken against OpenAI and Anthropic any day now.


**1970-01-01** (2026-12-16 20:52):


> Meanwhile, TPB is celebrating 23 years of being (mostly) online. Old grit is tougher than new grit. I'd really enjoy a write-up of why jailtime failure mode (the lack thereof) wasn't properly thought-out.


  **cyberpunk** (2026-12-17 05:54):


  > TPB only stores magnet links and .torrent files tho, not the data. I can’t help but wonder if this is a direct consequence of the spotify mirroring stunt. hindsight being 20/20 and all that, even at the time it smelt like a deliberately provocative thing to do at the time, and I guess it ended them.


    **perfect1000** (2026-12-17 07:36):


    > TPB is also absolute crap nowadays, holding many fake files and missing most files. It's probably not worth the lawyers paying attention to.


**balkotdude** (2026-12-16 20:52):


> As someone who grew up in a poor country ($1,200 GDP per capita), I owe a lot of my academic, career, and life achievements to LibGen & AA. If it was not for these sites, I wouldn't have been able to quench my curiosities & understand the world at the level of depth that only books are able to provide. They also helped make me proficient in English which has paid off in a myriad of ways. May last 2 gifts to my relatives' teenagers on their birthday were e-readers loaded with a bunch of books I've stored in my Calibre catalogue over the years.

I was sad saying goodbye to LibGen. Today, I am devasted. But at the same time, being a part of the capitalist machine, regardless of philosophical differences, I knew this day would come.

Today, I vouch to do as much as I practically can to encourage the habit of reading to children, and provide them with the necessary resources to do so.

So long, Anna.


  **rpdillon** (2026-12-16 20:59):


  > This kills me. I'm surrounded by relatively rich countrymen that claim education is a scam, yet here you are, educating yourself as best you can using the free resources AA made available.  This is why preservation, and archiving in general, is so important. Not everyone will care about learning and education, and it is best for society if those who do can easily access the resources to pursue their goals.


    **snerbles** (2026-12-16 21:23):


    > It is is an indictment of education as an *institution* that OP would have to flout the law to pursue education as an *activity.*

Conflating the two is a common hobby, I suppose.


  **carlosjobim** (2026-12-16 23:04):


  > Shadow libraries like AA have been great not only for people in economically poor countries, but also for people in culturally poor countries, where access is lacking.

Sad indeed, but hopefully something new sprouts up.


**mmooss** (2026-12-16 20:53):


> I wonder why they don't tell the actual story.

> Due to what appears to be an enforcement action, we are locked out of our servers.

I thought Anna's Archive was distributed and mobile across many jurisdictions, making effective enforcement action very difficult. What happened to that strategy. Did someone solve that problem - that and how they did it would be important information for others.

> without our servers or access to the data

How did that happen? Did they have only one set of servers? Did the attackers find a way to shut down all their servers? Did they identify the team members and cut them off?

Edit: They still control the domain name, in order to post the OP message.

> we are unable to continue operations

Nothing indicates they can't continue operations (without explaining the questions above).

I know it goes against the FOSS-founder-friendly tide here - but the tide is wrong. We all have responsibilities to community, AA they took on a very important one. They do have an obligation to explain themselves; well all do; we all are accountable. To say the project maintainer can do whatever they want, it's just their personal inclinations, etc. - that reduces AA to just self-interest, and the justification for it to zero. When we don't believe in that responsibility, when we don't hold each other accountable, of course things like AA will easily disappear.

It's contempt for the many stakeholders - most of humanity that doesn't understand the value of the project (which is the nature of any such project: most people you help never realize it), the volunteers, the scholars, the supporters, the donors. It follows the example of enshittified capitalism, which prides itself on contempt for customers, employees, etc. That attitude has permeated rather than being rejected; I've seen valuable non-profit institutions shut down with no notice, claiming financial problems - with zero consideration for stakeholders, and no attempt to solve the problem. It's easy acceptance of defeat.

I also see a pattern in the modern left - defeatism and quitting, self-interest before the greater interest. The right wing is relentless and refuses to lose. Look at Netanyahu, Trump, Putin ... all written off and left for dead multiple times. That refusal to be defeated is essential - without it, if defeat is ok, you'll lose and we all lose.


  **ZenDroid** (2026-12-16 21:52):


  > > How did that happen? Did they have only one set of servers? Did the attackers find a way to shut down all their servers? Did they identify the team members and cut them off?

FWIW their .mx and .is domain are working and shows what seems to be very similar to the real Anna's Archive website.

> They still control the domain name, in order to post the OP message.

But the question is who controls the .mx and .is domain names now.


    **mmooss** (2026-12-17 00:22):


    > Actually, someone else could have posted the message in the OP. The public key they included is public, of course. As someone pointed out, they didn't authenticate the message (with their private key).


      **ZenDroid** (2026-12-17 02:10):


      > Apparently .mx and .is are fake clones


**vagab0nd** (2026-12-16 20:54):


> For anyone interested, libgen, which is still alive, is less than 1/10 the size of AA.


  **kragen** (2026-12-16 21:28):


  > Where is libgen still alive?


    **wolvoleo** (2026-12-17 02:04):


    > It uses ipfs mostly so it's more resilient


**immibis2** (2026-12-16 20:54):


> I'm so grateful that the forces of morality, law, and copyright integrity have prevailed.

Without Anna's Archive's main server, it's completely impossible to access any of the over 1000TB of data that was previously contained in the old torrents that are listed for posterity in

http://[2605:6400:30:fc50::1]/annas_torrents.json


  **aboardRat4** (2026-12-17 03:15):


  > Nobody is seeding those torrents.


**thatthatis** (2026-12-16 20:54):


> I wish they’d stayed out of music.

They won a small, short term, and ultimately pyrrhic victory with the Spotify release


**rpdillon** (2026-12-16 20:56):


> I love how the IP industries will spend millions hunting down projects like this, but have no plan of their own to fulfill all the use cases AA served. Society and culture don't matter, just money.

It's interesting, because copyright concerned itself with the creation of art, but worked against its preservation. I wonder if that trade was intentional.


**writtenone** (2026-12-16 20:57):


> Here's the source code pulled from their URL, hosted on my server: https://up.graph.ax/s/94b091ae5002ff487b8b2f3329418c08096379... (https://up.graph.ax/s/94b091ae5002ff487b8b2f3329418c08096379fb5d5948de69055f76c8829b35#RSGMfJehbJ2q-rkeBy8tVM4xxdl5jjyrLlZXi1wXSVI)

SHA256: 63956CF25BA8CC81C25C54589D27E2C2640A0CCA9DAF45BFB84AC0E67EBE7682


  **solongaa** (2026-12-16 21:38):


  > I got a different SHA256 hash:

51774d4690a9db457196624faccb4ec067d9f473e5c27e16e944fa906ab2886e

Another person in the thread got the same hash.


**dustfinger** (2026-12-16 21:00):


> Meanwhile Meta is going to destroy millions of printed books to train their AI.

https://www.theguardian.com/technology/2026/dec/16/meta-plan... (https://www.theguardian.com/technology/2026/dec/16/meta-planned-to-scan-and-destroy-books-to-train-ai-systems-documents-show)


**e02f0a952d1c33** (2026-12-16 21:02):


> From what I have personally observed over the last two years, this marks at least half a dozen seizures of backend dedicated servers belonging to relatively skilled and knowledgeable anonymous infrastructure operations (compared to average operators whose threat models do not account for state-level adversaries), where the origin infrastructure was strictly isolated within a Tor-only environment. Based on some early published technical details from Anna's Archive, their setup relied on a classic reverse-proxy obfuscation topology: clearnet reverse proxies -> multiple TCP tunnels over Tor -> Tor-only origin backend via load-balancing demultiplexers, serving the primary objective to obscure the physical location of the origin servers, preventing trivial takedowns via the seizure of public-facing clearnet nodes.

It is highly unlikely that the backend deanonymization in these cases relied on some undisclosed Tor flaws, instead, it almost certainly involved network flow correlation attacks (extensively documented in academic literature). Given that law enforcement conducted targeted intelligence gathering to narrow down potential origin hosting locations, their operations most likely involved cooperating with Tier-1 backbone network providers to perform NetFlow monitoring and traffic screening to trace where volumetric spikes terminate. It remains uncertain whether this specific case relied on this correlation vector or something far less complex, such as an improper backend configuration that leaked data over clearnet, but in at least three previous seizures involving cryptocurrency privacy projects, the deanonymization phase consistently involved flooding the frontend clearnet reverse proxies with massive HTTPS traffic to create a distinct volumetric signature across the Tor and backbone networks.

Curiously enough, all of these operations claimed their backend servers utilized full-disk encryption with remote unlocking over SSH, which inevitably complicates live forensics and forces investigators to rely on live RAM acquisition or cold-boot techniques to extract master encryption keys before power-down. And as a final side note, it is worth pointing out that the backend servers successfully located and seized in these operations have consistently been hosted in Western data centers within US/EU legal jurisdictions, whereas comparable projects that still exist, running virtually identical infrastructure with their backends outside Western jurisdictional reach, remain largely unaffected.


  **machina22** (2026-12-16 21:14):


  > What other seizures are you referring to?


  **wuschel** (2026-12-16 21:18):


  > Thank you very much your exciting comment!

I always assumed that AA infrastructure was predominantly, if not completely hosted outside US/EU jurisdiction reach. Do I understand it right that the AA was able to operate within hostile geography?

Where could I read up more on the accounts you wrote above?


    **aboardRat4** (2026-12-17 03:00):


    > Vibeslopped post from a 5 hour old account.


  **mydarkstar** (2026-12-17 03:36):


  > According to their blog post from 2023, they used "direct connections" between proxy and content servers:

https://web.archive.org/web/20261106205106/https://annas-arc... (https://web.archive.org/web/20261106205106/https://annas-archive.gl/blog/how-to-run-a-shadow-library.html)

Overall, the blog post does not at all read as elaborate as you make it seem.
I would also be rather interested in what the other five projects/seizures are.


**shevy-java** (2026-12-16 21:04):


> That's sad. That's a targeted hit:

- First libgen went down.
- Now Anna's Archive.
- In the past the piratebay kind of went away; at the least
the momentum is gone and it appears way less used than it used
to be.

I have no doubt that alternatives pop up but right now it seems
the greedy corporations (those that also leeched the data for
training their AI) are winning. For now.


**aprentic** (2026-12-16 21:08):


> The people responsible for this deserve to be lynched. 
They should be tarred, feather, and dragged through the street.


**Jerry2** (2026-12-16 21:09):


> What's the best way to grab torrents from?


**dvfjsdhgfv** (2026-12-16 21:13):


> The most angering part for me is that Altman, Amodei and Zuckerberg got away with it. But we can't.


**andrepd** (2026-12-16 21:13):


> Decades of crackdowns, of draconian copyright laws, of destroying preservation efforts across music, literature, film... Of driving Aaron Swartz to suicide if we're going there.

Of course, as soon as the AI companies decided they needed to, they just took everybody's books, illegally, without their consent, and used them as the backbone with which to build multitrillion dollar businesses, without the authors' consent, with a mind to build a product to """replace""" them, without them being compensated.

If this shit doesn't make you want to pick up a torch and start exercising some direct action (in Minecraft of course) I don't know what will.


**myth_drannon** (2026-12-16 21:18):


> Once the frontier labs were done with training on the books from annas-archive it was expected that this source of information will be shut.


  **negura** (2026-12-16 21:54):


  > This is the real news. I must say, it fills me with so much rage.


    **1gn15** (2026-12-17 02:57):


    > Please don't get angry at made-up conspiracy theories.


**nout** (2026-12-16 21:32):


> This is bad. Recently there have been multiple efforts to start torrenting AI models (like NostrFace), but in this case it needs good sharding model, update model and search index/discoverability.


**dzonga** (2026-12-16 21:34):


> a.i companies can break copyright law but us plebs all hell breaks loose.

buy ssd's, hdd's - any storage you can & try store copies of books, videos etc as much as you can specially those made before the current age of llm a.i


**AzzyHN** (2026-12-16 21:39):


> Anna's Archive has always flown too close to the sun, this was bound to happen one day


**ZenDroid** (2026-12-16 21:44):


> annas-archive .mx and .is are still there. I'm wondering how safe it is to use it now.


  **crtasm** (2026-12-17 01:41):


  > note those two domains are clone sites, they were never operated by the real Anna.


**xtracto** (2026-12-16 21:46):


> Any service of this type that rests in the traditional censorship-friendly internet (HTTP/S, DNS, etc) can and will be censored.

In this day an age we should have a very easy to use service or even "app" (ala PopcornTime, combined with Emule Kademlia network, and similar) that allows people to share, browse and download books in a simple form.

With access to LLMs to build software, nowadays this should be trivial to build.


  **conception** (2026-12-16 22:04):


  > The issue is of course that anything  that can do that can also share all of the terrible things we rather people not sharing as well.


**k0morebi** (2026-12-16 21:47):


> interesting timing as there is increasing pressure to end open models. kill off one of the best sources of data for training. western governments seem to have no appetite to enforce copyright laws when it comes to meta, openai, and anthropic. but suddenly this archive must be taken down.


**exe34** (2026-12-16 21:48):


> How come Dario gets to "learn from them", but we don't?

Seriously though, I used it to decide if a book was worth buying. I have hundreds of physical books that I haven't finished and I can't justify buying another one without at least reading a few chapters to decide how much I hate the author. I suppose now I'll just have to go back to the charity shops and leaf through pages to get an idea if it's worth buying.


**agumonkey** (2026-12-16 21:50):


> As long as the team managed to salvage their copies I'm happy. Even I don't have access, it means the books are not wiped and maybe in another way (maybe even official) we can read them again.

Sad to read though


**davem8** (2026-12-16 21:50):


> I had the bright idea this time last year after reading one of Anna's blog posts to but 2nd hand server hardware to download and seed some of Anna's archive.

I spent about 11,000 euro on a dell r740xd2 with 18 22tb drives.

I downloaded all of scihub, ziblib, all the magazines from libgen and some assorted files from annas archive.

the server makes a lot of noise and costs about 100 a month in electricity. I'm glad I did it now that it's gone but copies of the data still exist and are being seeded.

I just released that i'm not sure if I downloaded their source code!  so I'm very slowly getting it to my laptop via the weblink provided.


  **_ink_** (2026-12-16 21:58):


  > I hope your HN account cannot be traced to your identity or that you live in a country that ignores copyright. Otherwise you might want to redact your comment. Thank you, tho!


    **jubilee33** (2026-12-16 23:10):


    > Everything can be traced to your identity with enough resources. 
People just need to care less about copyright. I understand business cannot really have that attitude but private individuals very much can. The less it's respected the harder enforcement becomes.

I also will be helping with this.

Yesterday I wasn't.

The fools still haven't learned of the Streisand effect.


      **sureMan6** (2026-12-16 23:27):


      > The Streisand effect isn't a law, there's a lot of things that have been effectively silenced and likely you wouldn't have heard of them, it's very selective the times Streisand effect kicks in (usually when it's in the interest of someone powerful even when it's not clear how)


      **reorder9695** (2026-12-16 23:37):


      > Not really with good enough opsec, i.e. account created and only accessed via Tor. Although almost no one practices the opsec required to break the law, I certainly don't hence there being nothing incriminating on this account


        **namlem** (2026-12-17 00:49):


        > It's only a matter of time until AI can pattern match people based on stuff like word choice. Using a public LLM to rewrite all your text might become necessary.


          **minitech** (2026-12-17 01:38):


          > The matching side was already possible before LLMs. Stylometry is a whole field. And outside of word choice, “we kill people based on metadata”.


            **bonoboTP** (2026-12-17 03:00):


            > Just the fact that an area of study was given a name doesn't imply how well it worked.


              **minitech** (2026-12-17 03:56):


              > It works very well (my assertion was not based on the name thing). Apublicfrog already contributed the Show HN I was considering going to find: https://news.ycombinator.com/item?id=50930068 (https://news.ycombinator.com/item?id=50930068)

And that was just a casual Show HN.


          **apublicfrog** (2026-12-17 03:09):


          > This existed and was quite accurate before AI:

https://news.ycombinator.com/item?id=33755016 (https://news.ycombinator.com/item?id=33755016)


          **shnock** (2026-12-17 05:20):


          > If we do that, won’t all text on the Internet eventually be in-distinguishable because it will be either generated directly by LLM or rewritten as such on behalf of a human…

And we can’t tell which is which??


            **egeozcan** (2026-12-17 05:32):


            > I'm betting that's the direction we're going. Do I like it? No! But it is what it is, and I think it's necessary to sustain privacy.


          **larodi** (2026-12-17 05:52):


          > It is dreadful to even think about it, but at some point a neural network will be trained on all our faces and used for law enforcement.


        **perfect1000** (2026-12-17 07:02):


        > HN doesn't allow accounts to be created via Tor.


    **rasz** (2026-12-17 04:47):


    > >Otherwise you might want to redact your comment.

or start an AI company


    **perfect1000** (2026-12-17 07:03):


    > There's no evidence that anything in the comment is true, certainly not beyond a reasonable doubt.

We have to stop being so scaredycat about the government. There's an appropriate amount of fear, and there's too high and too low.


      **Rodmine** (2026-12-17 07:59):


      > It's not the government; it's never the government.


  **draygonia** (2026-12-16 22:16):


  > Consider mirroring the archive. I know it's far more data than anyone can fully mirror (not to mention the bandwidth) but preserving that data is important. I'd be interested in helping to restore Anna's Archive.


    **ShinyLeftPad** (2026-12-17 04:46):


    > Consider putting data behind a chatbot interface if you publish it again. worked so far for AI corporations...


    **DeepSeaTortoise** (2026-12-17 07:20):


    > That would make him just but the next target. Instead backup the data well, at the very least to preserve any evidence. If in the near future copyright law were to become less anti-human or a once a century situation were to arise making these bookburners reconsider their choices (e.g. a very convincing blog article or legislative initiative), we should have a system in place enabling highly resilient offline distribution.


  **bbor** (2026-12-16 22:36):


  > Thank you for your gift to humanity <3


  **gjvc** (2026-12-16 22:56):


  > How big was the whole collection ?  How much free space did you have on your server after the 18 22tb drives were set up as RAID / zfs / whatever ?


    **davem8** (2026-12-17 01:12):


    > The 22Tb disks are actually ~20,000 Gb and for performance with ZFS I like to keep the disks <90% capacity I have 12 single zfs disks with MergerFS treating them as a single volume. Thes 12 drives at that capacity gives me 12x(20000 x 0.9)‎ = 216,000Gb there’s ~90Tb of scihub and 85Tb zlib, lots of libgen magazines, Anna had various 1-3 Tb collections which I got all I could

I felt that torrent files are inherently backed up by the swarm. I have 2 disks in a mirrored zfs that I use to store my database data, and 4 drives in  zfs RAIDZ1 where I’m slowly processing all the scihub pdf’s into a more machine readable xml using GROBID (GeneRation Of BIbliographic Data).

It’s finding the balance between heat and noise and livability I technically have room for 6 more drives but when I had them in the server I had to increase the fan speeds so much that the standing noise was 67dB so I returned 6 to allow data flow better. Which allowed me to reduce the fan speeds.

Now with Anna’s down I’m not confidence I can easily download all the data using the same torrents so I’ll move drive storage around add a couple more disks and turn those 12 single zfs pools into a RAIDZ2 and keep a couple of extra drives on hand.

All my drives are currently white label SAS enterprise I think I’ll buy 4 28Tb refurbished SATAs (because they’re available) and so I’ll have the capacity and some spare drives in case a couple fail.


  **godockly** (2026-12-17 00:17):


  > Please keep up the good fight Sir. If you need help with the electric bill reach out!


  **flatline** (2026-12-17 03:34):


  > You can keep seeding but to whom, with the trackers gone? I'd imagine they were using DHT but any reasonable discovery mechanism has gone away.


    **perfect1000** (2026-12-17 07:04):


    > AA didn't have its own trackers.


  **31carmichael** (2026-12-17 08:24):


  > Please send this gentleman your hard drives.


**xtracto** (2026-12-16 21:52):


> Reminds me of when Library.nu / gigapedia was destroyed back in 2012. It was even covered by AlJazeera [1] . I am sure a lot of content was lost at that time.

We should implement once and for all something that is uncensorable. The technology exist (bittorrent + kademilla, shit even anon crypto like XMR for incentives to share) and the tools to develop it as well (LLMs).

[1] https://www.aljazeera.com/opinions/2012/3/1/the-disappearing... (https://www.aljazeera.com/opinions/2012/3/1/the-disappearing-virtual-library/?amp&placeValuesBeforeTB_=savedValues)


  **rzk** (2026-12-16 22:15):


  > > We should implement once and for all something that is uncensorable

Nostr?


    **Ey7NFZ3P0nzAe** (2026-12-16 23:16):


    > There's this french initiative:

https://u2p.network/ (https://u2p.network/)

It's basically using nostr + tor + distributed + decentralized to maintain a p2p system with a built in webOfTrust-like system to vouch for the quality of torrents.

I think they should really have an english page


    **perfect1000** (2026-12-17 07:22):


    > isn't uncensorable, it's just (to some degree) content-addressable, like bittorrent


  **orbital-decay** (2026-12-17 01:13):


  > Don't get me started on Underground Gamer...


**_ink_** (2026-12-16 21:54):


> Thank you Anna! You were on the right side of history.


**BatchJob** (2026-12-16 21:57):


> She should have obviously open-ed an AI company and said it was for AI training data and then they would have left her alone.

But sadly she didnt have the billions of dollars to commit mass theft that is required.

Aw schucks.


**cmrx64** (2026-12-16 22:00):


> Well, the torrent swarm replicates some of it and the indexes are available. Use it locally, holler down a paper from the swarm: https://github.com/emberian/swarmholler (https://github.com/emberian/swarmholler)


**_ink_** (2026-12-16 22:01):


> Man, just after the AI labs fed it all to the slop machine. Any guesses wether it was the copyright mafia or the AI labs to slow down competitors?


**negura** (2026-12-16 22:05):


> The context of AI companies using this material and putting it behind a for-profit, centralized product, just before AA mysteriously gets shut down, is infuriating beyond words.


**asxndu** (2026-12-16 22:15):


> Thank God I kept my own copies of books I found interesting!


**bronlund** (2026-12-16 22:15):


> Claude, recreate Anna's Archive to disk now. No mistakes.


**palata** (2026-12-16 22:21):


> Plot twist: all the AI companies have a copy of it and start sharing it.


**aillia** (2026-12-16 22:24):


> Torrent list with Torrent List generator: 
http://annas-torrents.i2p/ (http://annas-torrents.i2p/) 
http://annastorgqa3yn47zw77pgdweyfkstngl7tccs5jzayrkegvcmxqj... (http://annastorgqa3yn47zw77pgdweyfkstngl7tccs5jzayrkegvcmxqjcyd.onion/)


  **myth_drannon** (2026-12-16 22:35):


  > appears to be down.
here is archive.org copy : https://web.archive.org/web/20261215010922/https://annas-arc... (https://web.archive.org/web/20261215010922/https://annas-archive.gl/torrents)


    **orbital-decay** (2026-12-17 01:29):


    > It's up, these are I2P and Tor addresses, not clearnet. About 3/4 of the entire volume has seeders.


**rebeccapowell** (2026-12-16 22:29):


> Julius Caesar burned the library of Alexandria. I’m avoiding invoking Godwin’s Law.


**DavidPiper** (2026-12-16 22:30):


> I'm reminded of David Graeber* talking about the informal, underground and sometimes illegal systems that spring up naturally in a society when the official and formal systems harm, under-serve, or simply exclude ordinary people. He argues that not only are these underground systems inevitable (as there will always be populations underserved by official social policy), but also necessary for a functional society as a whole.

If I was going to make a prediction for the next 5 years, I would say that if/as we see AI grow in prevalence, with more business, financial, social and legal double-standards like this, people will start reverting back to and building more of those informal networks.

The number of people here who feel strongly about Anna's Archive (despite likely being well-served by the status quo themselves) is itself evidence that people feel strongly the underground should continue alongside "received society", as it were.

[*] In "Debt: The First 5000 Years" (possibly referencing Hernando de Soto?)


  **9x39** (2026-12-16 23:02):


  > Great observation. I do wonder if we'll see a return to a higher barrier network of sorts like the Internet pre-today, more like pre-2010, when the understanding and state control was lesser and the common denominator was higher.

Those might be the refuges needed for such systems - overlay networks don't seem to have caught on outside of small hyper-motivated crowds like the early Internet did.


    **pastel8739** (2026-12-16 23:22):


    > I think AI is going to push us back to physical media. The cost to produce the media is important I think and can serve to enforce some minimum quality bar.


      **bluefirebrand** (2026-12-16 23:37):


      > I hope you're right. I've always preferred physical copies of everything I buy when possible


      **tracerbulletx** (2026-12-17 00:13):


      > I have basically bifurcated my life at this point. One side is all in on AI and is fascinated by it, the other is collecting physical books and films and doing art with pen and paper and analog instruments to protect a certain part of my soul.


        **jacquesm** (2026-12-17 00:47):


        > That's an excellent idea.


        **NikolaNovak** (2026-12-17 01:53):


        > Same!

During the day I help my teams implement agentic ai.

At night I started water color painting, resumed my love of photography, started a plain blog, and read voraciously!


        **crystal_revenge** (2026-12-17 04:36):


        > I'm also in a similar camp. My evenings used to be more playing with computers (and for awhile AI). Now it's guitar, listening to records, reading print books and writing by hand.

During the online part of my life, almost everything is about AI (even this message thread). Having the most enjoyable part of my day largely not involve anything that didn't exist in 1970 has me wondering how truly revolutionary AI will be. There's absolutely incredible breakthroughs happening because of AI, but day-to-day increasingly looks like froth in practice.

After spending an hour thoughtfully listening to an old blues record, looking at someone's regurgitated AI bullet points is truly jarring. My life is, like yours, still bifurcated. But increasingly I'm questioning if I can't further shift that balance.


      **elzbardico** (2026-12-17 01:01):


      > Most people will have more pressing concerns after AI destroys our economy. Like shelter and food.


        **coeneedell** (2026-12-17 01:45):


        > States and other social orders tend not to survive very long when significant portions (3% is a common rule of thumb) of the working age population cannot acquire food and shelter.


      **weaksauce** (2026-12-17 01:50):


      > > The cost to produce the media is important I think and can serve to enforce some minimum quality bar.

there's plenty of ai slop already being printed using just in time manufacturing that i don't think this is correct. (even unedited slop with the prompt still in the final print)


      **flir** (2026-12-17 03:07):


      > I predict trust will lie with the publisher, not the class of media.

So I'll trust Penguin (for example) whether they publish dead trees or electrons.

Question is, will I care if the book is AI-assisted, as long as the publisher has a reputation for high quality? Maybe the publisher will have an "AI-free" imprint.


  **lioeters** (2026-12-16 23:09):


  > A few historic examples:

> El Paquete Semanal ("The Weekly Package") or El Paquete is a one-terabyte collection of digital material distributed since around 2008 on the underground market in Cuba as a substitute for broadband Internet. It has been the primary source of entertainment for millions of Cubans.

> Twilight was a Dutch series of monthly warez CD-ROMs and DVDs. The series ran from early 1996 until June 16, 2001. The series was originally distributed from out of the Netherlands, but later appeared in many European countries as well.

> In 2021 Taliban-governed Afghanistan, "computer kars" distribute Internet-derived content by hand: "Movies, music, mobile applications, iOS updates, and naughty videos.." The kars collectively maintain an archive of hundreds of terabytes of data.


    **technonerd** (2026-12-17 00:38):


    > Russia and their piracy of electronic music in the late 90s/early 00s is very well documented on discogs. You could even buy a slice of history until well russia. I'm sure other genres are the same, I only crate dig in the electronic music world and see blatant low quality rips of popular DJ mixed CDs.


      **myth_drannon** (2026-12-17 01:09):


      > Talking about Russia, I believe Moshkov's Library (lib.ru) was probably the original precursor of all the internet shadow libraries. Was such a staple of the internet in the 90's and it could fit a cd rom that was sold everywhere. It was killed by publishers too.


        **orbital-decay** (2026-12-17 01:37):


        > IIRC Lib.ru was one of byproducts of the legendary SU.BOOKS (the FidoNet echoconference formed in 1990 or 1991), and that was made by the samizdat people, Sergei Nikolaev in particular.

Lib.ru wasn't killed by publishers, it still exists. Russian shadow libraries in general split up in 2007 as the country was preparing for WTO, most were willing to stay in the gray zone, some "legalized" (LitRes) and became digital publishers and later parts of the regulation process.


  **TFNA** (2026-12-17 00:12):


  > A problem with your prediction of people going back to underground systems, is that the majority of internet users today are using only phones. This is a platform that tends to discourage that kind of idealistic experimentation. There just aren’t too many young people on actual PCs, buying large hard drives and interested in hacking filesharing stuff, like there were in the early millennium.


    **CyLith** (2026-12-17 00:20):


    > People who only use phones don’t tend to contribute as much anyways. I feel like I could do without those users on the current internet.


      **TFNA** (2026-12-17 00:31):


      > I too like to grumble about most internet users today, and how any general-public site like Reddit is a cesspool. But the problem is that, for filesharing communities to thrive, you always need some critical mass, especially of young people who are voracious for new things and would want to gobble stuff up (and seed it as they do so). Already the Bittorrent community is a shadow of its past self, because a whole generation has now grown up that just doesn’t have a setup conducive to filesharing.


        **coeneedell** (2026-12-17 02:03):


        > Public networks maybe, but private networks are stronger than ever before. I don’t think the critical mass for such an informal network is that large, actually.

Another possible explanation for why public torrents have become less of a huge deal could be because of the advent of (formal) streaming platforms, thus removing the need for such a thing. The Pirate Bay, Napster, and the like were supplying a demand that the formal economy was not at the time. Now you can listen to whatever music you like for a pretty small fee, and generally people prefer to engage in systems that feel “fairer”. (Ofc that is also balanced by other effects like the network effect, information asymmetry, adoption costs, etc.)


      **carlosjobim** (2026-12-17 00:53):


      > They contribute millions of gigabytes of photos and video from the real world every day. Many times including commentary.


      **Forgeties79** (2026-12-17 01:36):


      > this is unnecessarily elitist IMO


        **sph** (2026-12-17 06:19):


        > We could use a little bit more elitism.


      **JakeAl** (2026-12-17 02:06):


      > Useless eaters is what Kissinger called them. 
In business we call them consumers. 
The smartphone is just a device for tracking consumers.


        **dr_kiszonka** (2026-12-17 03:45):


        > And for responding on HN.


      **nik282000** (2026-12-17 03:49):


      > 2007 was the last Eternal September.

The iPhone turned the internet from a thing you used for a reason into an 'app' to burn 5 minutes while you wait in line. With the flood of aimlesse non-contributing users came businesses built around monetizing them.


    **pigpag** (2026-12-17 01:16):


    > Arguably the TPM chips, SecureBoot, bootloader lock, attestations, Integrity API... all these technologies are making the underground society more and more difficult.


      **perfect1000** (2026-12-17 07:07):


      > Not really, they just don't use these things. Warez servers don't run on cellphones.


    **wolvoleo** (2026-12-17 01:34):


    > True and those platforms are getting ever more regulated. What you can do is more and more determined by Apple and Google. Partly due to limits in the OS, partly due to apps not working without full play integrity etc. And I wouldn't be surprised if the upcoming chatcontrol would mandate a backdoor in mobile OSes because it's too difficult to tap into each chat app (and also, on the endpoint it's the easiest way to get around E2EE).


    **drowntoge** (2026-12-17 02:08):


    > What you’re describing hardly sounds like a bad thing to me to be honest. It’s hard not to miss the Internet of the era where having the necessary hardware and the curiosity to put in the effort constituted a barrier to entry.


      **dmantis** (2026-12-17 07:24):


      > Phone clients of huge media hubs discourage privacy, creativity and freedom and push pure consumption of regulated, censored and controlled media. What's good in that?

Instead of genuine collaboration and free information we will have a choice of US Meta or Chinese TikTok trashy algorithmic propaganda, spyware and censorship.


  **mempko** (2026-12-17 00:20):


  > First, Debt is a fantastic book. For those that don't know, Graeber wrote an even more awesome book called Dawn of Everything with David Wengrow before he passed from covid.

I believe we will see this informal systems around open AI models in the coming years as the labs continue to work to try to prevent us from using open models and training our own.

AI punk, like cyber punk, but with AI.


  **vishnugupta** (2026-12-17 00:38):


  > It’s a motifs of his writings and thesis. That true democratic structures and processes spring up in “in between spaces” as he calls them. Pirates is an example he brings up.


  **halosghost** (2026-12-17 00:57):


  > I live in a (large, midwestern) city whose mayor has stated publicly, multiple times, on the record, that "The City's job is not to provide services; our job is enforcement." Setting aside the fact that "enforcement" (being *not* a good) can only be understood as being a service in our society, I genuinely have no idea what the point of a city is if not to provide services… like… what?

And yeah, you [0] wouldn't believe the number of things that spring up to take care of people when institutions actively refuse to help maintain the community which instituted them, as it were.

All the best,

-HG

[0] not the person I'm replying to, I think you and I would get along and wouldn't mind connecting sometime! More people need to read Graeber, and understand what he was getting at a lot of the time. *The Dawn of Everything* is really hitting me these days…


    **tclancy** (2026-12-17 01:41):


    > Jesus wept! That’s awful. I feel like we are a year away from just having to all be volunteer firefighters.

Mesh radio networks?


    **flir** (2026-12-17 03:45):


    > "The purpose of a system is what it does" (Stafford Beer).

I propose that as long as it's providing services, the purpose of your city *is* to provide services, despite your idiot mayor.

(It's also, more cynically, to be a self-perpetuating bureaucracy).


  **tgma** (2026-12-17 01:09):


  > Arguably, the English Common Law concept of trial by a jury of peers and jury nullification is an acknowledgment of this fact.  So is the need of establishing proof beyond reasonable doubt and restricting avenues to collect evidence.

Automatic enforcement mechanisms of law and regulation by surveillance (speed cameras) are antithetical to a free society.


    **flir** (2026-12-17 03:09):


    > I've always wanted to get my hands on the software in one those of those things, because "we declare it doesn't make mistakes" just seemed like such self-serving bullshit.

You've just made me realise - now we live in the age of AI debugging, I want to get my hands on one *so much more*.

I bet a couple of decent low-level developers and a SOTA model could "reasonable doubt" tens of thousands of speeding convictions.


      **notpushkin** (2026-12-17 03:58):


      > I don’t think “beyond reasonable doubt” is the standard of proof used for speeding tickets? (IANAL)


      **tgma** (2026-12-17 05:43):


      > To be clear I discussed various mechanisms that are implicit admissions that applying the hammer of the law should be attenuated.

The first one is adjudication by a jury who would choose not to apply the law even if they are convinced as much.

The second one is the process in which one is brought in front of the court of law, which is not intended to be automatic the moment one does something against the written law. Part of this is making sure the proof is both persuasive at a certain level and more importantly collected through a legal process.  Even if everyone *knows for sure* of a crime, if you have dug too deep to access that knowledge improperly, you cannot use that information to convict. It's not just mistakes and inaccuracies that is the problem, but the ease of collecting information en masse.


  **riazrizvi** (2026-12-17 01:26):


  > There's no other way to survive when your livelihood depends on information - you must find ways to protect it. We've always known this, but AI has just collapsed the cost of extracting and transferring information from A to B. So it's inevitable we stop expressing it.


  **neves** (2026-12-17 02:00):


  > David Graeber was a great mind.
I'm sad I only discovered his work after he died. Everything he wrote was brillant


**chicken-stew** (2026-12-16 22:33):


> And there goes the greatest stockpile of training data for local LLMs


  **aquariusDue** (2026-12-17 03:06):


  > Yep, law and moral conundrums aside this is gonna have a long lasting effect unless someone else takes over the torch. We're slowly returning to an environment where knowledge is gated instead of freely shared along with ideas too.

I grew up thinking the internet was a free-for-all for better or worse and separate from IRL, two spaces that don't overlap, and this last decade (especially with the push for using your real name online) I'm saddened to see organized institutions in various forms conspiring to merge, regulate and own it. I was too naive at the time.


**WarcrimeActual** (2026-12-16 22:34):


> I’ve literally never heard of this and now it’s gone.


**wagarwaliw** (2026-12-16 22:36):


> Fuck elsevier


**bethekidyouwant** (2026-12-16 22:39):


> Terrible news I was never in a tax bracket to need the service, but there’s a whole planet of people that could not afford this information in another way.


**mlsu** (2026-12-16 22:44):


> Oh well, don't worry. There's a full copy of it at OpenAI, which is working for the Benefit of All of Humanity. I'm sure they'd be happy to open it right up.


**rzk** (2026-12-16 22:48):


> There's still WeLib: https://welib.gl/ (https://welib.gl/)

From the blog of Anna's Archive in 2025 (https://web.archive.org/web/20260101132609/https://annas-arc... (https://web.archive.org/web/20260101132609/https://annas-archive.org/blog/an-update-from-the-team.html)):

> There is a new entrant: WeLib. They appear to have mirrored most of our collection, and use a fork of our codebase. We have copied some of their user interface improvements, and are grateful for that push. Sadly, we are not seeing them share any new collections, nor share their codebase improvements. Since they haven’t shown commitment to contributing back to the ecosystem, we advise extreme caution. We recommend not using them.


  **MinimalAction** (2026-12-17 00:32):


  > Thanks to your comment. I didn't know about WeLib.


  **e12e** (2026-12-17 03:46):


  > > Sadly, we are not seeing them share any new collections, nor share their codebase improvements.

Indeed, the source code link from welib points to Anna's Archive (which is now just the site down message).

I'd consider joining welib - but not without a little more context.


**TZubiri** (2026-12-16 22:53):


> I think my post here will be interesting because the overwhelming majority of people seem to be pro AA, so this is a quite uncommon position.

But I'm glad they finally took AA down. It's a quite nuanced approach, but I believe that, in a broad sense, there should be law and justice. Even if I were to consider a specific case in which a courts rule and I disagree, I would find it procedurally offensive for a company or individual to consistently avoid the judgment of a court. Is it naive to expect a company that disagrees on a ruling to argument and fight it through the legal system? Is it perhaps too naive to believe in rational defense? Perhaps in practice the courts are just fields through which corporations play who can pay the most in legal fees, sure ok, but in any case once a court rules one way, and that ruling is ignored, does it truly have the capacity to make a judgment call on whether that ruling was on something important like a murder or whether it was on something 'inconsequential' like copyright or soccer matches? I posit that it's irrelevant, a court should aim towards enforcing its rulings as a matter of principle, and two wrongs don't make a right, a failure in a ruling and a failure in an enforcement is not good news.

That and I think the ruling is right on this case, but in that sense it's not very different from the Cloudflare vs LaLiga case, I think that it's not really about the underlying issue, it's about the procedural power of the courts, and whenever that power is lost, it's not good news at all, so I celebrate that the courts can enforce their existing order!

In fact, it really tells you a lot about the state of affairs that the outrage is caused not when the courts order for AA to be shutdown, and the outrage is not caused when AA domains are shut down (because they consistently rotate domains), but the news really hit you guys when there's absolutely no way left to evade the order. Your case was lost when the judge(s) issued the order(s) to shutdown AA, the rest was a matter of time.

I've said nothing about my position in the underlying issue, but I don't think it needs exposing either, after all it's the mainline position, if anything you guys need to explain the alternative position. But in any case, a summary would be that the AA crowd wants information to be free, but the production of information is not 'gratis' and when the information is made gratis, it disincentivizes the creation of more information, which is why a huge bodies of law exist, like as intellectual rights, copyright, trademark and patents. To protect the attribution of rewards for intangible value creation, even if in the short term the erasure of those legal fictions would lead to a short term increase in global utility.

In the end what's clear is that the bulk of people don't respect these legal fictions, so they end up being enforced onto them, and people complain about those too like DRM, well if you don't want DRM, don't pirate shit. When you do stuff like pirating shit, you get stuff like DRM. Low trust societies lead to this. Consider respecting the outcomes of legal cases and court orders, don't know if there's anything else left to say.


  **Pannoniae** (2026-12-16 23:29):


  > I think that respect with the legal system increases with two things.

First, with its ability to adapt to changing circumstances, and second, with its closeness to public opinion. If the legal system consistently has rulings contrary to what people find appropriate, it is not surprising that calls to either change the laws or to just ignore them, grow.


    **TZubiri** (2026-12-16 23:35):


    > it’s interesting to note that in most legal systems, the judicial is not democratic, laws have a spirit of their own and their interpretation is no able to be subjectable to public vote or opinion.

regarding calls to change laws, that’s great! but that’s not what the AA case is about, these people aren’t participating in the democratic law making process. I agree that they are more participating in the law ignoring process, and specifically in the court order ignoring process, which is a very specific kind of law.


  **robenheimer** (2026-12-16 23:49):


  > if you don't want privacy don't make it so difficult to pay the creators.  i torrent all kinds of stuff and then just make a direct donation to the creator rather than letting their publisher eat up nearly all of the profits.


  **wolvoleo** (2026-12-17 02:31):


  > I don't really believe in the legal systems anymore. Or in democracy for that matter. Both have been subverted too much, one by big money interests (where the biggest lawyer bill wins), the other by populism which is happening all over the world. I'm not even in the US but we have the same problems. What's happening all over the world is really amazing for the billionaires and really bad for everyone else. Considering the proportion of billionaires I can only conclude that democracy is not working as intended right now.

In my opinion us regular citizens always draw the short stick. The game is rigged. So no, I'm not rooting for the 'rule of law' to win.

DRM would be imposed upon us anyway. The big corps would never trust us just like they can't be trusted by us.In fact it's the paying customers that are emburdened by it. It's completely ineffective to prevent piracy.

And piracy moderates the value extraction from the publishing industry. Without it Netflix would cost double what it's now.


**llljk** (2026-12-16 22:55):


> did they wait until all the ai companies got the data they need, then lock us out?


**adhamsalama** (2026-12-16 22:58):


> Such sad news :(


**solarized** (2026-12-16 23:00):


> Capitalist doing illegal things. It's VIRTUE !

Community doing "illegal" things. It's CRIMINAL !


**femto** (2026-12-16 23:07):


> Some numbers, which show that a sneakernet is doable, to the point that I would be surprised if a samizdat network doesn't already exist.  It it the case that with the right contacts "annas-archive-in-a-box" can be had on the doorstep for about $US10K?

Size of Anna's Archive: 1.1PB

Capacity of LT-10 tape: 30TB (uncompressed)

Number of LT-10-tapes: 37

Weight of LT-10 tapes: 37 x 0.2kg[1] = 7.4kg

Volume of LT-10 tapes: 37 x 0.23L[1] = 8.6L = 205mm cube

Time to write 1.1PB to LT-10: ~13 days

Cost of postage (US<->EU): ~$US100

Cost of 2 x 20 packs of LT-10 30TB tapes: ~$US11k

[1] https://emea.ingrammicro.com/getmedia/957e0a4b-a691-4aaf-80a... (https://emea.ingrammicro.com/getmedia/957e0a4b-a691-4aaf-80ac-af2f7538632b/IBM-LTO-Tape-Media-Data-Sheet.PDF)


  **implr** (2026-12-17 00:17):


  > You need to add $20k for the drive, otherwise you have a pile of tape you can't read.


    **femto** (2026-12-17 00:36):


    > Granted.  I'd still take just the tapes though, in that a drive can be bought/borrowed when needed.  Having the tapes would be insurance.


  **sneakernet12** (2026-12-17 00:34):


  > When I first learned about AA, I sorta did this.  I didn't think it was viable to copy everything, but I downloaded their mysql index and found that restricting to english-language epubs that are smaller than 18mb would give me a set of books that fit on a 512gb usb stick.  So I made the stick.  This might have just been the torrents they released of z-lib, there was a blog post at the time and I don't remember the details.  But I had this vision of people passing around copies of this usb stick of "all the books published before 2022".  And then AA, Zlib, etc didn't go down and I never shared it because it was always easier to fetch from the online sources.

I normalized the filenames to `<title> - <author> (<uuid>).epub`, organized them into folders that are the first two characters of the title (except for the `th` prefix which gets the first 4 chars), and created a .txt file in the root with an index of all the books.


    **steine65** (2026-12-17 00:43):


    > Any way to share this?


      **sneakernet12** (2026-12-17 00:54):


      > I'd love to, but I'm not excited about putting my contact info up here or drawing attention to myself.

But if you can solve this, I'll ship you a copy.


        **lioeters** (2026-12-17 03:04):


        > The irony hurts, a forum of tech-savvy people on the web still not having a practical way of contacting and transferring large amounts of information anonymously.

Whatever happened to Web Torrent, and what was it - something "popcorn", that works by visiting a public URL? I seem to recall, somehow the browser becomes a torrent client/server, maybe through WebRTC.


          **CircuitSeuss** (2026-12-17 03:22):


          > Exchange gpg and disposable contact methods, work out the rest there.


          **notpushkin** (2026-12-17 05:11):


          > > Whatever happened to Web Torrent

Still used in some places I believe! Like PeerTube maybe?

> and what was it - something "popcorn"

Popcorn Time, yeah. That’s unrelated -- it used the WebTorrent lib, but in an Electron desktop app, so it just connected to regular BitTorrent peers.

That said, ease of transfer is not the issue here. I think pasting a magnet link here would do just fine. The way for @sneakernet12 to do it without revealing their info is a bit trickier (they’d need to get a VPN they can trust or something).


          **sneak** (2026-12-17 08:31):


          > Normal torrents still work fine.


        **perfect1000** (2026-12-17 07:14):


        > You could try Session. It gives you a random hex string address, and it has something like Tor built in to hide your IP.


        **sneak** (2026-12-17 08:31):


        > I can tell you how to do it safely, write me.  My email is in my profile.


  **Onavo** (2026-12-17 01:37):


  > This is going to be pretty critical once the powers that be decide to gatekeep LLMs because it's thoughtcrime.


  **__MatrixMan__** (2026-12-17 03:11):


  > I had a lot of hope that Kademlia DHTs would solve this. We should be able to have distributed petabyte-scale archives which don't require some hero to come up with petabyte-scale infra. I'm not sure if the concept has been adequately tested though. Not on a dataset like this.

It would be cool to crowd fund the cost of putting archives like Anna's onto such a platform.

The SAFE network, A.K.A. Autonomi, is one of these. I did some research, at current prices it would cost ~1M.

Arweave does something similar and has been up and running for longer than Autonomi. Seems like it's pricier though: a research agent tells me $34M for a petabyte.

I'd put a few hundred towards it...


    **easyKL** (2026-12-17 04:54):


    > Thank you for sharing Autonomi!
https://docs.autonomi.com/developers/core-concepts/overview (https://docs.autonomi.com/developers/core-concepts/overview)


    **jwxz** (2026-12-17 06:49):


    > I think it did solve it, but the programs to utilize it weren't created. Torrents are arguably a poor fit for what Anna was trying to do.

A content addressed network would have been better. IPFS failed to deliver, but I am bullish on Iroh [0], which took a more pragmatic approach to engineering. It's just a wrapper over QUIC with some nice amenities, not a whole kitchen sink solution.

The entire petabyte archive can be stored easily with Iroh, given enough people. The advantage over torrents is that people can "offer" up as much space as they can afford to. The chunk size is tunable [1], so you can end up in a situation where some people store a couple hundred MB while others are storing TBs of data.

[0] https://www.iroh.computer/ (https://www.iroh.computer/)

[1] https://docs.iroh.computer/protocols/blobs (https://docs.iroh.computer/protocols/blobs)


      **perfect1000** (2026-12-17 07:15):


      > For what Anna is trying to do, the metadata to data ratio is just too crazy in any P2P system that tracks objects individually.


      **__MatrixMan__** (2026-12-17 07:21):


      > The trouble with direct content addressing as I've seen it handled in bit torrent and IPFS is that the role of curator is bound to the role of storage provider. You pick what you pin/seed in a granular way.

For this I'd rather dedicate a pile of drives to the cause, or some money, and not have to worry about selecting the ideal subset of the archive to store such that there's sufficient coverage and redundancy.

Kademlia DHTs handle slicing-the-data-pie problem in a more hands-off way.


**b8** (2026-12-16 23:08):


> It's reminds me of what.cd closing :(.


**analog8374** (2026-12-16 23:13):


> Bad news. This is how business eats us.

Can we do it on torrent instead?


**gabrieletrovato** (2026-12-16 23:13):


> What can we do to make anna great again ?
they said a lot of thing that they don't told anything in reality. What are the real reason that led to the closing of a giganormus site like anna ?

Do you think that we would have other unwell justified closing like that ? 
What a normal people should do if cannot afford a book ?


**Footprint0521** (2026-12-16 23:24):


> What if this was just a ctf in disguise


**derideor** (2026-12-16 23:27):


> I guess now that Anthropic and OpenAi used Anna's archive to train their data, it's time has come.


**a34729t** (2026-12-16 23:31):


> It would be hilarious if our Chinese friends decided to host all of this, and make it freely available.


  **aboardRat4** (2026-12-17 03:09):


  > Nothing is free in China.


**HenryLaud** (2026-12-16 23:35):


> people are thinking way too small about the practical solution.

NVMe drives are cheap on the scale of Anthropic employee money, who have more wealth the the bottom 1/3 of the US combined.

You assemble a couple $300k NVMe servers, and serve all the text via ClickHouse, with e.g. free-floating congestion pricing payed for with zcash.

and then wrap the colocated servers with proxies and crypto or LLC purchased domains.


**amelius** (2026-12-16 23:36):


> Don't worry, the contents of Anna's Archive are still available inside the models of the big AI labs /s


**robenheimer** (2026-12-16 23:39):


> i wouldn't be quite so upset about it if it weren't for the fact that multiple AI companies have profited off of these shadow library's corpus. so now that all the "frontier" AI companies have finished their torrents, the rest of us aren't allowed to use it any more?


**rhfkfkri37585** (2026-12-16 23:44):


> I was in a book club where Fahrenheit 451 was passed around. So little discussion in HN about how dangerous it is to concentrate knowledge and power behind single systems (US frontier labs can be considered a single entity for these purposes I think). Will we now watch the Internet be scrubbed of books, after the labs pirated them, and then targeting of individuals who hold copies of them. I think it was Assange who talked a bit about the dangers of digital books / information being vulnerable. Deeply disturbing that this is happening, what’s more disturbing is how little concern exists within the ‘Hacker’ community. I’m afraid tech culture in the west became overrun with finance folks post GFC/ZIRP era and here we are. Dangerous times


**cobychapple** (2026-12-16 23:47):


> Is it concerning that the message isn't signed?


**strogonoff** (2026-12-16 23:51):


> I can’t help thinking how Anna’s Archive would have been fine if only they had (or pretended to have) an LLM front-end, to imitate the approach of OpenAI et al.


**jacquesm** (2026-12-16 23:53):


> Dario and Sam have backup copies. They could do a useful thing.


**grahamburger** (2026-12-16 23:58):


> Damn. I've been reading the boxcar children books to my kids. My son really wants us to read them in order, not skipping any. I would always check our library first, then online bookstores, but often Anna's Archive was the only place I could get some of the older ones.


**zephyrfalcon** (2026-12-16 23:58):


> Coming out of semi-retirement to ask a dumb question. They were locked out of their own servers? But how? Were these servers located in the US? (Considering what has been going on in the US the last few years, a significant number of people have been looking for servers and hosts in countries with less overbearing and intrusive government, and less influence of AI billionaries, regardless of whether their content was "illegal" or copyrighted or not. You'd think a site like AA would be among the first to move, if that was the case.) Or are they located in countries that are "allied" with the US and would succumb to pressure? If not, how is it possible? (I apologize in advance for being clueless.)


  **ks2048** (2026-12-17 00:35):


  > I have been wondering similar things. Who exactly shut them down and how? And if it was "easy" to shut down now - how were they able to operate they way they have for years? Who changed their mind?


  **aboardRat4** (2026-12-17 03:01):


  > >countries with less overbearing and intrusive government

There are no such countries.


**jacquesm** (2026-12-17 00:03):


> Some of these might still be seeded:

https://web.archive.org/web/20261210013814if_/https://annas-... (https://web.archive.org/web/20261210013814if_/https://annas-archive.gl/dyn/torrents.json)

Torrent of the torrents:

magnet:?xt=urn:btih:79334a167c4b17a5d0cf0b506875d5dba63b49ec&dn=torrents.json

And people looking for parts of the archive, for instance the first 700 scihub data sets could contact other HN members for a sneakernet run. They'd have to bring along a NAS for that to work with at least 144T, but it is theoretically possible.


**zouhair** (2026-12-17 00:14):


> I hate Capitalism. AI companies took all of its content and then destroyed it.


**godockly** (2026-12-17 00:19):


> AI wouldn't exist without Anna!


**eudamoniac** (2026-12-17 00:33):


> A few years ago I'd have been disappointed, but understanding that you can't simply have all this copyrighted information out for free.

After what AI companies have done since then, I am really angry at this.


**Employee6645** (2026-12-17 00:45):


> This is the end, this is the end. I won’t be able to finish my PhD dissertation without this. I have no other sources; I’m living in a dump that has no access to subscriptions or libraries. I just saw this news, and I feel like I’m about to start crying right now. Good God.


  **rsoto2** (2026-12-17 00:48):


  > "george_max 4 hours ago | unvote | prev | next [–]

For anyone who needs this service, I recommend visiting this site.
https://open-slum.org/ (https://open-slum.org/)

Z-library and Libgen has most of what Anna's Archive offered, at least for me.

reply"


  **wolvoleo** (2026-12-17 01:45):


  > Most of their academic papers came from sci-hub which still exists, right? In fact most of all their content came from other shadow libraries.


    **donutdonot** (2026-12-17 07:13):


    > Didn't scihub stop uploading new papers in 2021 because of the lawsuit in India?


**Grombobulous** (2026-12-17 00:55):


> Anna’s archive was quite possibly the dumbest piracy outfit the world has ever seen.

This criticism is not meant to be for or against their reasoning or philosophies, just from a practical standpoint they picked quite possibly the dumbest method of hosting copyrighted files that was doomed to be taken down.


  **aboardRat4** (2026-12-17 03:11):


  > What was the method?


**hungryhobbit** (2026-12-17 01:00):


> It seems simple to me. WE THE PEOPLE write the laws, not Disney. The hard part isn't figuring out how to fix this: we just redefine fair use to allow full legal sharing of academic work.

The hard part is convincing enough to people to care enough to convince enough lawmakers to actually change the law on fair use.  But the solution itself couldn't be simpler.


  **perfect1000** (2026-12-17 07:28):


  > This is not true. Disney writes the laws to a much greater extent than you or I do.


**dudu24** (2026-12-17 01:05):


> Now that the rich people are done stealing everyone's copyrighted work, it's back to copyright law as usual.


**milotek** (2026-12-17 01:09):


> Holy fucking shit. AI labs take all the data and pull the ladder up behind them, is what it sounds like. I wouldn't be surprised if we see more of these.

RIP Aaron Swartz.


**ughitsaaron** (2026-12-17 01:28):


> It is so despicable that Anna’s Archive gets slapped with enforcement while several major vendor LLMs carry all the same data.


  **1gn15** (2026-12-17 02:59):


  > They don't. Anthropic got fined billions, remember? That's why everyone shifted to book scanning, which is more legal.


  **shagie** (2026-12-17 04:53):


  > Most US based vendor LLMs didn't use Anna's Archive.

Nor did most US based vendor LLMs tick off the (notoriously litigious) music industry.

And then Anna's Archive didn't put up a fight about the music and so had a default judgment filed against them.

https://torrentfreak.com/annas-archive-loses-322-million-spo... (https://torrentfreak.com/annas-archive-loses-322-million-spotify-piracy-case-without-a-fight/)

<pre><code>    Spotify and several major record labels, including UMG, Sony, and Warner, secured a $322 million default judgment against the unknown operators of Anna's Archive. The shadow library failed to appear in court and briefly released millions of tracks that were scraped from Spotify via BitTorrent. In addition to the monetary penalty, a permanent injunction required domain registrars and other parties to suspend the site's domain names.

   ...

   The site’s operator, Anna’s Archivist, hoped that these removals would motivate the music industry to back down, but that wasn’t the case. Instead, they returned to court requesting a $322 million default judgment after the defendant failed to show up in court.

   Yesterday, Judge Jed Rakoff of the Southern District of New York entered a default judgment against the site’s unknown operators, awarding Spotify and the major labels the requested $322 million damages award in full.

</code></pre>
It took this long for that default judgment about Spotify to finally wind its way to shutting down things.


**saligne** (2026-12-17 01:28):


> why do we take this at face value when the message isn't signed? the message itself makes little sense. did the person who has the annas key stop responding to the team?


  **wolvoleo** (2026-12-17 02:10):


  > There's not much point in signing it if you're distributing the signing key in the same message. I guess they will sign subsequent messages. And just provide this key to show that the subsequent messages are in fact from them.


    **saligne** (2026-12-17 03:37):


    > why would it not make sense? they've published this key before as shown in the chain of attestation. without a signature, theres less guarantee the person(s) behind aa are the ones that wrote this message. it could be an attacker, the team has been abandoned, etc...


      **CorpoZoomie** (2026-12-17 05:25):


      > Yup this is what I've been thinking about for the last hour lol. Chain of attestation PROVES the key can be trusted, yet the message itself wasn't signed with the key? Super sus. I read somewhere from AA that the key is hard for them to access, but I feel like in the event of choosing to shut down your entire site, this would be a valid use case, no? I'm struggling to find reasons as to why the entire message wasn't signed.


**techteach00** (2026-12-17 01:56):


> Devastated.


**sreekanth850** (2026-12-17 02:03):


> This reminds me of 2008 -09 during my college days where i had account in almost many elite trackers like oink. RIP Anna archives. Those were fun days.


**jbirnick** (2026-12-17 02:13):


> This makes me incredibly sad. I'm not kidding I almost have tears.


**cmd123** (2026-12-17 02:20):


> Dario and Sam got theirs. Time to pull up the ladders.


**jesuslop** (2026-12-17 02:21):


> HN should show the black crest.


**alightsoul** (2026-12-17 02:32):


> Anna's archive will live on. It's just a matter of time. The idea will live on


**darksim905** (2026-12-17 02:43):


> I've never heard of this site but I used Z-Lib quite a bit in the past. I see a lot of news about this but ... did they not have backups, mirrors, or other hosts to be able to federate? Absolutely wild in 2026.


  **shlewis** (2026-12-17 02:49):


  > Their source code was/is open, their entire library has been openly shared via torrent, and it was encouraged to open up a new mirror.


**cyh555** (2026-12-17 02:44):


> What a sad news


**thatsadude** (2026-12-17 02:49):


> Rob by AI


**ms_menardi** (2026-12-17 02:57):


> library of alexandria. it's still there. unlock the door. free the keys. liberty for truth, justice for sanity. Deliver us from a night of darkness. The dark ages menace.


**dmillar** (2026-12-17 03:44):


> Everything this global economy is experiencing is because of books3. Every text gen LLM is a derivative of libgen and annas.


**lacoolj** (2026-12-17 04:03):


> Ironically, a lot of people don't technically own their phone. They (like me) are paying it off in installments to the wireless provider.

Lol not really important, just gave me a chuckle


**wisty** (2026-12-17 05:04):


> Big AI wants to pull the drawbridge up?


**botanical** (2026-12-17 05:45):


> It's amazing how Sci-Hub, Library Genesis and Z-Library have managed to stay up all these years. It's a damn shame Anna's Archive is gone (hopefully temporarily).

But I feel they did too much without ensuring long-term sustainability. At least the data is in 1.7PB of torrents. But it needs to be accessible via domain for the average person to be useful.

And this happens just as AI labs are done ingesting Anna's Archive data.


**dutchvanderlind** (2026-12-17 05:52):


> > Due to what appears to be an enforcement action, we are locked out of our servers.

When will there be an enforcement action for OpenAI, Anthropic, Meta, Google, or Microsoft?


**serbuvlad** (2026-12-17 06:02):


> So when are we having the conversation of reducing copyright terms?

It seems quite likely that if copyright was 15 years or so, it would be perfectly reasonable for this project and many others to be legal and just not host material of the last 15 years.

I think far less people would find the need to resort to piracy etc. in general.

Of course piracy is a service problem too. Its very hard to find torrents for music because you can just 10 bucks a month to ANY of 3 alternatives and just listen to almost all the music ever. And what isn't there is on youtube. So people will just do that.

But there's no equivalent for movies, tv shows or books.


**5350-uiop-1130** (2026-12-17 06:05):


> taking down AA front-end will be seen in hindsight as an extremely foolish act


**lesscraft** (2026-12-17 06:06):


> Didn't even dump the Spotify music data. Hoarding, rather than "Archive".


**kleiba2** (2026-12-17 06:27):


> You cannot laud Anna's archive for how it liberates access to written sources and at the same time lament the use of copyrighted material in the training of LLMs.


  **choo-t** (2026-12-17 06:59):


  > You absolutely can for closed weight model.


**lynguist** (2026-12-17 06:33):


> Anna is still my eternal nominee for the Nobel Peace Prize, I hope something turns the correct way in the world and we can get the attribution to these people and the spirit of the borderless world still ongoing

This is a greater loss than some stupid tech CEOs dying that makes the rounds from time to time

I'm upset. I hope it comes back in some form


**zombot** (2026-12-17 06:42):


> <pre><code>  Error Code: SSL_ERROR_RX_RECORD_TOO_LONG</code></pre>


**StevenHitchcock** (2026-12-17 06:48):


> Isn’t Spotify the prime suspect here??? I mean, the music industry is so consolidated, and unlike book publishers, they’re no pushovers.


**Dead_Lemon** (2026-12-17 06:53):


> It probably did not help with the allegations of AI companies approaching Anna's archive and offering to pay for high-speed access.


**junior44660** (2026-12-17 07:09):


> This has nothing to do with AI companies. It's the fear of right wing autistic nerds running LLMs on fake sociology papers and detecting fraud done by the social-justice cartel.


**udoyxyz** (2026-12-17 07:53):


> there has to be a way to bring this back. i mean someone must have all of these books right? how hard can it be?

100, 200 TB ?? it is not that large. someone has it for sure


**AyanamiKaine** (2026-12-17 07:53):


> So I am not allowed to use it. But I can ask chatty and any other AI for contents of any book. Ok, just wanna confirm that one. Crazy world.


**sneak** (2026-12-17 08:26):


> I am seeding as much of the archive as I had disk space for.  I hope someone picks up the torch.
