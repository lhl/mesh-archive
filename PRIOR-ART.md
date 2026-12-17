# What has been tried

Companion to the [Mesh Archive proposal](README.md) · 2026-12-17

People have been trying to keep large collections alive on many machines for
more than 25 years. This is a survey of what worked, what didn't, and what each
attempt suggests for a volunteer archive. Each entry links to its source. Where
a lesson is our reading and not the source's, it says so.

## The short version

1. **Institutions that keep full copies and compare them have lasted.** They
   are slow and narrow in scope, and they need steady funding.
2. **Volunteers turn out fast for a rescue and drift away afterwards.** No
   project below shows volunteer storage holding up for a decade.
3. **Systems that keep what's popular lose what isn't.** This happens whether
   popularity works through caches, swarms or credits.
4. **Being paid to store something doesn't mean it can be fetched.** Someone
   has to keep asking for it back.
5. **Getting material in, and describing it, costs more than disks.**
6. **A catalog held in one place can vanish in a day,** even when the files are
   on thousands of other machines.

## What has lasted

### LOCKSS: libraries that check each other's copies

[LOCKSS](https://www.lockss.org/) ("lots of copies keep stuff safe") has served
libraries for over two decades. Each library keeps its own copy. The machines
hold regular polls: each one [checks that its content agrees with the consensus](https://arxiv.org/abs/cs/0405111)
of the others and, if it doesn't, fetches a repair. The protocol is deliberately
slow, so an attacker can't quickly corrupt or exhaust the network.

- **Why it worked:** every participant wanted the material for its own readers.
  The designers also chose cheap hardware and more copies over staff time.
- **Limits:** its Global LOCKSS Network has about 80 libraries, and the peers
  are institutions with a reason to stay. Home computers are less dependable.
- **For us:** comparing and repairing copies matters as much as making them.

### CLOCKSS: preserve now, open later

[CLOCKSS](https://clockss.org/about/) is run jointly by libraries and
publishers. It holds journals and books privately. When something disappears
from the web, it "triggers" the content and
[makes it open access](https://clockss.org/triggered-content/).

- **Why it worked:** separating *keeping* from *showing* got publishers to
  cooperate in preserving material they still sell.
- **Limits:** it needs publishers' agreement, so it can't cover material whose
  owners refuse, can't be found or no longer exist.
- **For us:** a copy nobody can read today is still worth having.

### The Internet Archive: one institution, enormous reach

It is the most useful open archive there is, and also a concentration of risk.
Asked in 2016 about guarding against corruption or accidental deletion, its
infrastructure lead said backing up large parts of the corpus was
["not a regular practice for us at this time"](sources/hn-50924202-transcript.md#L2174-L2178).
That may have changed since. It already offers
[over a million items as torrents](https://help.archive.org/help/archive-bittorrents/),
but nobody coordinates who holds which.

- **For us:** strengthen institutions like this one. Don't try to replace them.

## Volunteer rescues

### INTERNETARCHIVE.BAK: our closest precedent

In April 2015, Archive Team set out to back up the Internet Archive onto
volunteers' disks. [The plan](https://wiki.archiveteam.org/index.php/INTERNETARCHIVE.BAK)
was three outside copies in different places, checked every two weeks, with
unverified copies expiring after 30 days. It assumed there were "petabytes of
volunteer disk space available."

It attracted dozens of contributors and stored terabytes, against roughly 14
petabytes of public data. The wiki says it has been broken and unmaintained
since about December 2016.

- **Why it ended:** the published post-mortem is short and gives no cause.
  **Asking the people who ran it is the cheapest research available to us.**
- **For us (our reading):** a sensible verification design didn't save it.
  Maintainers and volunteers leaving is the risk to plan for.

### The LibGen and Sci-Hub torrent drives

In 2019, volunteers [torrented 33 TB of Library Genesis](https://www.vice.com/en/article/activist-archivists-are-trying-to-save-the-pirate-bay-of-science).
In 2021, the same community set out to seed Sci-Hub: 77 TB in 850 torrents of
100,000 papers each.

- **Why it got going:** the request was concrete. Take a few numbered torrents
  and keep them running.
- **Limits:** we found no follow-up on how many torrents stayed seeded.
- **For us:** small, numbered, finite jobs recruit people. Retention is unknown.

### SUCHO: saving Ukrainian cultural sites

[SUCHO](https://sucho.org/about) began on 1 March 2022 and had about 1,000
volunteers within a week. By June they had archived over 50 TB from more than
5,000 websites. It describes itself as "data-sitting" until the material can go
back to Ukrainian institutions.

- **Why it worked:** a clear emergency, tasks suited to different skills, and
  partners who paid for storage.
- **For us:** volunteers were best at finding, choosing and describing. The
  long-term plan was an institution.

### Anna's Archive

It published its collection as bulk torrents, which is why much of it may
survive. In August 2025, [39% of the 1.1 PB collection](https://www.gigazine.net/gsc_news/en/20250819-annas-archive-increased-attacks)
was reported to have at least four copies, so most of it had fewer. The torrents
were large and [hard to choose between by subject](sources/hn-50924202-transcript.md#L1031-L1037).

- **For us:** publishing the data before the emergency was the right call.
  Making it easy to adopt a part you care about was the missing step.

## What fell short

### Digital Preservation Network: good engineering, no demand

DPN replicated university collections across established repositories. It wound
down in 2018. [Membership had dropped from 62 to 31](https://www.infodocket.com/2018/12/04/sunsetting-of-digital-preservation-network-dpn-announced/),
and only 27 institutions had ever deposited anything.
[David Rosenthal's analysis](https://blog.dshr.org/2019/04/the-demise-of-digital-preservation.html)
of its final report found that most of the cost per terabyte was overhead.
Members had said repeatedly that they lacked a workflow for getting material in.

- **For us:** if contributing takes work, people won't do it, even people who
  have already paid to.

### Freenet: built to resist censorship, not to archive

Freenet, now Hyphanet, spreads encrypted pieces across its users' machines. By
design, the [least accessed information is discarded](https://hyphanet.org/pages/about.html)
to make room. A [2014 measurement](https://www.petsymposium.org/2014/papers/Roos.pdf)
found long delays and low success rates when retrieving content.

- **For us:** censorship resistance and preservation are different goals. A
  cache that drops unpopular items does the opposite of what an archive needs.

### Mojo Nation: pricing everything

This early peer-to-peer network charged for every operation in its own currency.
[One insider's account](https://www.financialcryptography.com/mt/archives/000571.html)
blames lost funding, tedious manual metadata, and instability that forced users
to keep republishing until they tired of it. He says the economics were never
properly tested. Bram Cohen, who worked there, went on to write BitTorrent.

- **For us:** it isn't proof that payments fail. It does show that the
  housekeeping wore people out first.

### Filecoin: paid storage that often couldn't be fetched

Filecoin pays providers and requires cryptographic proof that they hold data.
In April 2024, the [Spark project measured](https://space-meridian.github.io/docs/Space%20Meridian%20HQ/11dcb769012e43298262c73facac0052/Super%20Sites/Public/Space%20Meridian/blog-db/Spark%20sees%2010x%20improvement%20in%20Filecoin%20retrievabil%20176cdd5cccdb817db4f3e0ed57ed740b.html)
a 1.22% success rate for fetching data back. By September it was 12.8%. Spark,
itself a Filecoin project, credits the rise to its scores being used to decide
which providers got further rewards.

- **For us:** measure retrieval by retrieving, and make the result count.

### What.CD: the catalog was the treasure

When this music tracker closed in 2016, its operators announced that
["all site and user data has been destroyed"](https://www.billboard.com/?p=7581243).
Members still had their music files. The [descriptions and groupings](https://www.vice.com/en/article/whatcd-shut-down-interviews-former-members)
they had built together were, one former member said, what set it apart.

- **For us:** everyone who holds files should also hold the catalog. Keep
  private user data out of it, so there's never a reason to destroy it.

## What the research says

- **Availability fades quickly.** In a study of 46,000 torrents,
  [38% became unavailable within a month](https://arxiv.org/abs/0912.0625).
- **Bundling helps rare files.** [Menasche and colleagues](https://people.cs.umass.edu/~arun/papers/bundlingTR.pdf)
  found that even modest bundling cuts unavailability exponentially. The gain
  relies on people taking the whole bundle, so it shrinks if they deselect files.
- **Credits can steer people away from old material.** On a concert-recording
  tracker, [seeding old files earned less](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/P2PCommunities_Netecon11.pdf).
  When downloads were briefly free, members turned to older files. The interest
  was there, and the pricing had suppressed it.
- **Most volunteers leave.** As of April 2010, [nearly five in six](https://www.dhi.ac.uk/san/waysofbeing/data/health-jones-darch-2010.pdf)
  people registered with BOINC computing projects no longer took part.
- **Independence beats raw copy count.** [Baker and colleagues](https://arxiv.org/abs/cs/0508130)
  conclude that the best strategies are finding hidden damage quickly,
  automating repair, and making copies more independent of each other.
- **Ordinary neglect is already losing things.** One study found
  [174 open-access journals](https://arxiv.org/abs/2008.11933) that had vanished
  from the web between 2000 and 2019. Another sampled 7.4 million articles and
  found [about 28% seemingly unpreserved](https://doi.org/10.31274/jlsc.16288).
  No raid was needed.

## Elephant: the design closest to ours

Stavros, who [described it in the thread](sources/hn-50924202-transcript.md#L1759-L1768),
has published [a detailed design](https://airplan.home.stavros.io/iryt7k6bd36p4ag4jsmgwwbuta/elephant-overview.html)
called Elephant. The archive cuts its collection into torrents of up to 10 GB. A
server assigns the rarest to volunteers and spot-checks them by downloading a
random piece. If the server disappears, everything can be rebuilt with an
ordinary BitTorrent client. It also guards volunteers' disks: a hacked server
can't order their files deleted.

It already answers much of what our second draft left open. The differences:

| Question | Elephant | Mesh Archive |
| --- | --- | --- |
| Who chooses what a volunteer holds? | The archive | The volunteer picks subjects; placement works within them |
| What if the archive never cooperates, or is gone? | Existing data is recoverable, but nobody assigns new copies | Anyone with the catalog can take over |
| Does a volunteer's existing library count? | No, it uses its own storage directory | Yes, where files match exactly |
| Are copies spread across countries and networks? | No, listed as a known weakness | A goal, based on what volunteers declare |
| Does it exist? | A detailed design; we haven't tested any code | A proposal |

Our recommendation is to talk to its author before writing a placement engine.
Choice by subject and a succession plan could be additions to Elephant.

## Not yet examined

Tahoe-LAFS, IPFS and Arweave; Software Heritage; HathiTrust; Project Gutenberg
and its mirrors; Kiwix; Academic Torrents; Usenet; and DC++ and Soulseek, which
commenters still use. Physical precedents also deserve a look, including legal
deposit libraries, microfilm and samizdat.
