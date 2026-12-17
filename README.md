# Mesh Archive: keeping human knowledge alive through the people who care about it

Design proposal · Third draft · 2026-12-17

Suppose you have a shelf of digitized mathematics books and 200 GB to spare.
You'd like to keep your books available to other readers. With the space left
over, you'd take whatever old mathematics scans most need another copy. You'd
like this to keep working even if the site where you found them goes away.

Many people keep collections like that. This proposal asks whether their
interests can be joined into something that protects the whole record, including
the parts nobody is asking for today.

## Why this matters

A statement from Anna's Archive, [posted to Hacker News](sources/hn-50924202-transcript.md#L6-L18)
on 16 December 2026, said its team had lost access to its servers after an
apparent enforcement action. It said most of the data had been backed up. We
don't know which files a reader could still retrieve.

Seizure is only the dramatic way to lose things. One study found
[174 open-access journals](https://arxiv.org/abs/2008.11933) that had quietly
vanished from the web between 2000 and 2019.

We start from one position: **losing a work is permanent, and every other
problem with it can be fixed later.** Copyright expires, owners change their
minds, and bad scans can be redone from good ones. None of that helps if the
last copy is gone. Whether a work should survive is a separate question from who
may read it today.

## The central tension

People look after what they love. That's the most dependable motive available,
and it has an obvious hole: some things have no one who loves them yet. The
1932 regional crop survey matters enormously to whoever needs it in 2090.

The thread contains the best case on each side.
[robtherobber](sources/hn-50924202-transcript.md#L1031-L1037) wanted to help but
gave up because the torrents couldn't be chosen by subject.
[petra](sources/hn-50924202-transcript.md#L1463-L1466) pointed out that bundling
makes people carry books they didn't choose.
[\_\_MatrixMan\_\_](sources/hn-50924202-transcript.md#L4706-L4713) would prefer to
donate drives and never choose at all.

| Approach | What it does well | What it costs |
| --- | --- | --- |
| **Choose individual files** | Strongest motivation; you know what you're hosting | Unloved works get nothing; tracking every file is expensive |
| **Take random bundles** | Even coverage; little to track | People won't host [things they can't identify](sources/hn-50924202-transcript.md#L1294-L1301); little reason to stay |
| **Let an archive assign the rarest** | Puts each donated disk where it's needed | Depends on the archive, and on trusting its choices |
| **A few institutions keep everything** | Reliable; simple to restore from | Few targets to sue, defund or hack |

Each fails differently, so we'd combine them:

- **Shelves.** You pick subjects. Each shelf is divided into packs of about
  10 GB that deliberately mix well-known titles with obscure ones from the same
  field. Choosing *geometry* means carrying some geometry nobody asked for.
- **A commons share.** A visible, adjustable part of your space, perhaps 20%,
  goes to whatever is most at risk in any subject you haven't excluded.
- **Keepers.** A small number of libraries, societies or well-equipped
  individuals hold entire collections, some of them offline.

Packs rely on an effect [measured in BitTorrent](https://people.cs.umass.edu/~arun/papers/bundlingTR.pdf):
bundling makes rare files much more likely to be available, provided people take
the whole bundle. The client should therefore treat a pack as the normal unit, while
listing its contents and letting you refuse it. Readers can still download a
single book.

## What has already been learned

[PRIOR-ART.md](PRIOR-ART.md) surveys what has been tried. These findings shaped
this draft most:

- **Volunteer backup has been tried and lapsed.** Archive Team began copying the
  Internet Archive to volunteers' disks in 2015, with sensible rules for checking
  copies. By the end of 2016 it was unmaintained.
- **Peer-checked copies have lasted.** The LOCKSS library network has compared
  and repaired copies for over two decades.
- **Popularity-driven storage drops the long tail.** Freenet discards whatever
  is least requested. That's the opposite of an archive.
- **Much of the placement design exists.** Stavros's
  [Elephant](https://airplan.home.stavros.io/iryt7k6bd36p4ag4jsmgwwbuta/elephant-overview.html)
  already assigns rare chunks to volunteers over ordinary BitTorrent.

The protocols are mostly solved. Attention, upkeep and succession aren't, so
this proposal spends its effort there.

## Follow one scan through the mesh

Take a 1932 geometry textbook. One scan is complete, with a foldout diagram.
Another lacks the foldout. The author, title and year are identical, and a
historian needs the complete one.

**The catalog tells them apart.** It's a signed snapshot that anyone can copy,
carry on a drive or check offline. It holds three kinds of record:

| Record | Contains | Lets a reader |
| --- | --- | --- |
| Description | Edition, subjects, source, rights statement, a note about the foldout | Choose between scans and see who made each claim |
| File | Length, SHA-256 digest and BitTorrent v2 `pieces root` | Recognize an exact copy under any name |
| Location | Pack and path, torrent info-hash, mirror address | Try another source |

The `pieces root` earns its place because
[BitTorrent v2](https://www.bittorrent.org/beps/bep_0052.html) gives identical
files the same root in every torrent. A client can match books across v2
torrents from their metadata alone. Older torrents lack it, and computing it
requires the file.

**A volunteer's library counts.** The client scans a folder you choose and finds
exact matches under any filename. It shows what would be shared and waits for
your approval. Changing a file's embedded title or cover changes its bytes, so
an edited copy no longer matches. Keep an untouched original if you can.

**The reader recovers it without the publisher.** They get the catalog from any
holder, check the signature, search on their own machine and request the file
from the swarm. If nobody answers, the result is *not reached*, with the date
last seen. A drive in a cupboard and a lost book look the same from outside.

New packs should be hybrid torrents that work with both v1 and v2 clients. v1 is
still what [some popular software](sources/hn-50924202-transcript.md#L1689-L1692)
understands. Hybrids also align files so that one book can be checked without
its neighbours.

## Knowing what's at risk

Placement is only as good as the count of surviving copies, and the two possible
errors aren't equally bad. Missing a real copy wastes some disk. Believing in a
copy that doesn't exist can lose a book. That gives a simple rule:

> **A claimed copy is a lead when you're searching, and counts for nothing when
> you're deciding that something is safe.**

A copy counts as safe only after someone has recently fetched a random piece of
it and checked the result. This costs volunteers no extra privacy, because
seeding is already visible to other peers. Anyone who prefers to hold copies
quietly can; we'll undercount them and make a spare.

Some limits remain. A cheat can pass the test by fetching the piece from someone
else. Volunteers behind home routers may be untestable. One person can pose as
several. Volunteers known to a keeper or a local group therefore count for more
than anonymous ones.

Tracking packs keeps this affordable. 1.1 PB makes about 110,000 packs of
10 GB, so a volunteer's whole inventory fits in a 14 KB list of yes/no marks.

### How many people would it take?

The thread puts the torrented collection at [1.1 PB](sources/hn-50924202-transcript.md#L962-L967).
Other comments say 1.7 PB or 5 PB, and none of these figures is verified. For
four copies of 1.1 PB:

| Average contribution | Volunteers needed |
| --- | --- |
| 1 TB | 4,400 |
| 200 GB | 22,000 |
| A 20% commons share of 200 GB | 110,000 |

The last row shows that a commons share can't carry the collection by itself. If
shelves and keepers left a tenth uncovered, it would take about 11,000 people.
The earlier Internet Archive effort had dozens. Keepers are therefore essential,
and the first collection should be small.

Four copies is a starting point. If each has a 20% chance of disappearing in a
year, independently and without repair, about 0.16% of packs would be lost: 176
of 110,000. Prompt repair improves that greatly. One event that takes out half
the copies at once makes it far worse, so it matters that copies sit in
different countries, on different networks and with different people.

## Removing single points of failure

| If this disappears | What carries on | What remains fragile |
| --- | --- | --- |
| The website | Every volunteer has the catalog and can search it | New readers need to find a volunteer |
| The publisher's servers | Packs are ordinary torrents | Anything never copied elsewhere |
| The coordinator that suggests packs | Another can start from the public catalog; clients fall back to a random pack from your shelves | Placement gets less precise |
| The signing key or its holder | Several named successors, published in advance | Readers must decide whom to trust |
| The client software | Plain-text manifests and any BitTorrent program | Convenience |
| The internet connection | Catalogs and packs on drives or tape | Someone has to carry them |
| Funding | Volunteers pay for their own disks | Curation and keepers still cost money |
| The core maintainers | Documented formats and more than one operator | **The likeliest failure, judging by precedent** |

Succession has already come up. One commenter asked why the
[shutdown message wasn't signed](sources/hn-50924202-transcript.md#L4980-L4995),
since that left room to doubt who wrote it. A catalog should name who may speak
for it, and who takes over, long before anyone needs to know.

## Why would anyone stay?

A rescue draws a crowd. Keeping one is harder: as of 2010, nearly five in six
people who had joined BOINC's volunteer computing projects had stopped.

What might help:

- **It's useful to you first.** You get offline search of your own library,
  damage detection, and replacements for corrupted files.
- **It's specific.** "You hold one of two known copies of this crop survey"
  means more than a bar showing terabytes.
- **It belongs to a group.** A maths society or a local history club can look
  after a shelf, notice gaps and welcome new people.
- **It takes no upkeep.** Disk and bandwidth limits are yours. The client never
  deletes your own files, and leaving politely gives others time to take over.

We'd avoid credits and tokens at first. On one concert-recording site, the
credit system [paid less for seeding old recordings](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/P2PCommunities_Netecon11.pdf),
the reverse of what an archive wants. Rewards can also crowd out the people who
came because they cared. Simple recognition for holding rare material is worth
testing.

## Thinking in decades

- **Check, then repair.** Disks fail silently. Reread everything on a schedule
  and replace bad copies from good ones.
- **Keep some copies out of reach.** An offline copy survives a bad update, an
  attack or a mistaken deletion. Commenters worked out that 1.1 PB fits on
  [37 tapes for about $11,000](sources/hn-50924202-transcript.md#L4555-L4582),
  plus $20,000 for the drive.
- **Assume the software is gone.** Each pack carries a plain-text list of its
  contents and a page explaining how to read it.
- **Keep original scans.** Text recognition improves, and errors or invented
  passages can only be caught [against the page image](sources/hn-50924202-transcript.md#L1484).
- **Preserve the context.** Who scanned it, what's missing and which edition it
  is can be harder to recreate than the file.
- **Rehearse the recovery.** Once a year, rebuild a shelf from volunteers alone.

Nobody can promise a century. The realistic aim is that each generation of
keepers can hand over to the next without needing permission from the last.

## Law, risk and disagreement

Much of what's most at risk is still in copyright, out of print and unavailable
at any price. Preservation law recognizes the problem, mostly for institutions.
[US law](https://www.law.cornell.edu/uscode/text/17/108) lets libraries make up
to three replacement copies in certain cases, but digital ones can't be made
available outside the building. The EU requires an exception for
[cultural heritage institutions](https://www.legislation.gov.uk/eudr/2019/790/article/6)
to copy works in their permanent collections. Neither covers someone sharing
from home.

So the design has to be honest with volunteers:

- **Sharing in-copyright works can carry legal risk for the person sharing.**
  BitTorrent shows your IP address to other peers. Decentralizing spreads that
  risk across people and doesn't remove it. The client should say so before
  sharing begins.
- **Keeping and publishing are separate choices.** Institutions can hold
  restricted material privately and open it when the law allows or the work
  disappears elsewhere. [CLOCKSS](https://clockss.org/triggered-content/) does
  this now with publishers' consent.
- **You can refuse anything.** Rights status, subject and sensitivity are all
  grounds for declining a pack. Some material, such as private records or images
  of abuse, shouldn't be in the collection at all.

There's a real argument on the other side. Authors and publishers need income,
and free copies can reduce it. That bears on access to works still being sold.
It's a weak reason to let the last copy of an unavailable work disappear. The
lasting answer is legal reform, and a working archive helps make that case.

## Choices and their costs

| Choice | For | Against | Starting point |
| --- | --- | --- | --- |
| Full copies or coded fragments | Any full copy is readable by itself | Fragments survive more losses for the same space | Full copies; consider fragments among keepers |
| Volunteer's choice or assigned | Choice motivates | Assignment covers gaps | Shelves plus a commons share |
| Coordinator or none | Better placement and simpler software | A target, and a thing to maintain | Several replaceable ones |
| Open or approved volunteers | Openness scales | Anonymous claims are weak evidence | Open to all, counted differently |
| One catalog or many | One is easier to search | Many survive disputes and bad curators | Many signed catalogs, searched together |
| Keep every scan or only the best | Keeping all avoids bad judgments | Near-duplicates use a lot of space | Keep all; copy the best most widely |

## What to do first

1. **Ask the people who've tried.** Talk to the IA.BAK maintainers about why it
   stopped and to Stavros about working together. Either conversation could
   change this plan.
2. **Choose a small, freely shareable collection,** about 1 TB that a specific
   community cares about. The risk and legal questions stay manageable, and a
   few dozen volunteers are enough.
3. **Turn off the publisher.** Give a second operator only the catalog, the
   format description and a trusted key. Measure which files a newcomer can find,
   fetch and verify.
4. **Compare ways to place copies.** Simulate the same volunteers and outages
   with free choice, random packs, and shelves plus a commons share. Report the
   least popular tenth of files separately; that's where the designs differ.
5. **Run it for a year.** Offer some volunteers shelves and others assigned
   packs. Track who joins, who remains after 3, 6 and 12 months, and what they
   hold. This tests the central idea, which no simulation can.

We should drop or rethink the idea if volunteers who choose subjects don't stay
longer than those who are assigned packs, or if their choices leave gaps that
the commons share and keepers can't fill. In that case, supporting institutions
directly would be the better use of everyone's effort.

## Open questions

- What should we protect: this exact file, any good scan of this edition, or the
  work in any form? The answer changes what counts as a spare copy.
- Who decides that a neglected subject deserves space, and how do we notice
  languages and regions that are missing from the catalog altogether?
- Do mixed packs still feel like *your* subject, or do people start refusing
  them?
- Which institutions would act as keepers, and what would they need from us?
- How does a catalog recover when a trusted curator turns careless or hostile?

## Sources

The [transcript](sources/hn-50924202-transcript.md),
[API response](sources/hn-50924202-algolia.json) and
[page capture](sources/hn-50924202-page.html) are three records of one Hacker
News discussion. They show what commenters said, and they don't independently
confirm what happened to Anna's Archive. Research and earlier projects are
cited in [PRIOR-ART.md](PRIOR-ART.md).

## License

The proposal and the prior-art survey, © 2026 lhl, are licensed under
[CC BY 4.0](LICENSE). You're free to share and adapt them, including
commercially, if you give credit and note your changes. You don't need a license
to build something from the ideas.

The Hacker News captures in `sources/` aren't covered. Those comments belong to
the people who wrote them and are kept here as the record this proposal cites.
