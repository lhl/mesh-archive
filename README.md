# Mesh Archive: keeping the books you care about in circulation

Design proposal · Second draft · 2026-12-17

Suppose you have a shelf of digitized mathematics books and 200 GB to spare.
You'd like to keep your books available to other readers. With the space left
over, you'd take whatever pre-1950 mathematics scans most need another copy.
You'd like to keep doing this even if the site where you found them goes away.

Mesh Archive would let you make that offer to a collection. A curator publishes
a portable catalog, volunteers keep overlapping parts of the collection, and
readers can rebuild search from any copy of the catalog. The test is whether a
new reader can find and recover a particular scan after the original publisher
goes offline.

## What has to survive

In the [Hacker News discussion of Anna's Archive](https://news.ycombinator.com/item?id=50924202),
[jarboot reproduced a statement](sources/hn-50924202-transcript.md#L6-L18)
reporting that the team had lost access to its servers following what appeared
to be an enforcement action. The same statement said volunteers and companies
had backed up most of the data. It didn't say which files a reader could still
retrieve. We don't know the extent of any permanent loss.

The thread captures a problem that predates the reported lockout.
[robtherobber](sources/hn-50924202-transcript.md#L1032-L1037) wanted to help
but found it hard to pick out the books they cared about. [ethersteeds](sources/hn-50924202-transcript.md#L1495-L1504)
suggested a client that could put an existing personal library back into
circulation. [stavros](sources/hn-50924202-transcript.md#L1759-L1768) described
a system where an archive assigns rare files to donated disk space.

Combine those ideas and let the volunteer's machine make the assignment.
That requires preserving a connection that's easy to lose in a backup:
**which bytes correspond to which edition, and where can a reader ask for them?**
A directory of hash-named files and a list of torrent links can both survive
without anyone being able to answer that question.

## Follow one scan through the mesh

Imagine a 1932 geometry textbook. A university has scanned a complete copy,
including a foldout diagram. Another scan lacks the foldout. A historian wants
the complete one. Both scans have the same author, title and publication year.

### Publish a catalog that travels with the collection

The university exports a signed snapshot: a manifest listing the catalog files
and their checksums, the records themselves and the torrent metadata needed to
fetch the scans. Anyone can mirror the package or carry it on a drive. A reader
who already trusts the university's signing key can verify it offline.

| Record | Example | What it lets a reader do |
| --- | --- | --- |
| Description | Edition, year, subjects, source library, rights statement and curator's note about the foldout | Choose between scans and see who made the claim |
| File | SHA-256 digest of the complete file and byte length | Recognize an exact copy under a different name |
| Location | Torrent info-hash and path within that torrent, or a mirror URL | Try another source for the same file |

Each description links to its files; each file can have many locations. The
foldout note belongs to the particular scan. A checksum can confirm that the
reader got the scan the curator described. Only someone inspecting the scan
can confirm the foldout is there.

A client imports selected collections into a local SQLite search index. A
search for geometry works offline and shows which snapshot the results cover.
The database is disposable: a new implementation can rebuild it from the
records. The snapshot format and an example importer belong in every release.

### Match a volunteer's library

With permission, the client scans a local directory and compares file lengths
and digests with the catalog. It recognizes the complete scan even if the
volunteer renamed it. Embedding a new cover changes the bytes, so the edited
copy won't pass verification. Keep personal annotations in a separate file if
you want to continue sharing the original.

A match gives the client a list of known ways to serve the file. It still has
to map the local path into each selected torrent and pass the torrent client's
checks. It should show the volunteer exactly what would be shared before
joining any swarm (the peers exchanging a particular torrent).

### Recover the scan after the university goes offline

A reader gets the snapshot from a mathematics society and checks its signature
against a key obtained independently. The reader searches by title, selects the
scan with the foldout and opens the bundled torrent metadata. The client looks
for peers, requests the file and checks the result against the catalog digest.
The volunteer's copy can satisfy the request even if the university's website,
search service and original seed are all gone.

If no peer responds, the reader can still take the digest to a library with an
offline backup. The catalog should say *not reached* and record when the client
last tried. It can't distinguish a drive in a cupboard from a lost file.

## What BitTorrent supplies

Use existing torrents where they work. For new collections, prefer BitTorrent
v2 bundles so a volunteer can serve individual files without adjacent data.
The catalog provides the link between file identity and transfer:

- [BitTorrent v1 (BEP 3)](https://www.bittorrent.org/beps/bep_0003.html)
  hashes pieces of a concatenated byte stream. A piece can span two files.
  A volunteer with only the textbook may lack the bytes needed to verify a
  boundary piece. Keep the original torrent metadata and flag such cases;
  don't silently download or share an unrelated file to fill the gap.
- [BitTorrent v2 (BEP 52)](https://www.bittorrent.org/beps/bep_0052.html)
  aligns nonempty files to piece boundaries. Each has a `pieces root`, a hash
  derived from a tree of file blocks. The torrent's **info-hash** identifies
  its encoded `info` dictionary. Two bundles can share a file root and have
  different info-hashes. Neither the file root nor the catalog's whole-file
  digest tells a client which bundles contain the file.
- The [distributed hash table (BEP 5)](https://www.bittorrent.org/beps/bep_0005.html)
  helps clients find peers for a known torrent. A peer may have only parts of
  it. Saving the torrent metadata avoids needing a live peer to supply that
  metadata, but a fresh client still needs a way into the network.

For a legacy import, start with the [torrent inventory discussed in the thread](sources/hn-50924202-transcript.md#L125-L131)
and look for records linking individual files to descriptions. Report unmatched
records separately. Computing a missing whole-file digest or v2 tree requires
the bytes; a v1 info-hash alone won't do. If a torrent contains a single large
compressed archive, extracting a book and publishing it separately creates a
new distribution that needs its own sources.

## Spending the next 200 GB

There are two different offers a volunteer can make. **Share my library** uses
existing files without deleting them. **Donate space** lets the
client download files into a separate, bounded store. Both can use the same
subject filter. The second also needs a rule for what to fetch next.

Start with a small group of known mirrors. Each periodically signs a dated
inventory of the files it has checked locally, batched by collection. A client
keeps recent reports from mirrors it trusts. The signature tells us who made
the report. It can't tell us whether two mirrors rent the same disk or whether
either will answer tomorrow.

Consider a volunteer with room for one more scan:

| Scan | Recent evidence | Action |
| --- | --- | --- |
| Geometry, complete | One mirror reports it and responds | Copy it while the source is reachable |
| Geometry, missing foldout | Several mirrors have served it recently | Defer it |
| Algebra | Last report expired; no response | Queue a retry and list it for an offline search |

The first policy to test is to copy reachable files with the fewest recent
mirror reports first. Randomize ties so volunteers don't all start with the same
book. Reserve time to retry unknowns. Verify downloads before announcing them,
periodically recheck stored files, and stop advertising corrupt copies. If the
store fills, pause and show the volunteer what would need to be dropped. A
burst of new reports should never trigger automatic deletion.

This policy favors books with at least one advocate. To cover books nobody
chooses, a library could reserve space for all titles with no reported copies
outside the publisher. Publish a list of gaps so that decision is
explicit. Without a commitment like that, the mesh can reproduce the same gaps
in every volunteer's library.

## Who maintains the catalog

A society that spots a missing page can publish a correction referencing the
old record and its snapshot. Readers can subscribe to the society's updates
alongside the university's. If the university disappears, its last signature
remains verifiable; readers must decide whether to trust the society as a
successor. Keep conflicting descriptions attributed rather than silently
letting the newest timestamp win.

Mirrors choose what to distribute and how to handle removal requests. They can
withdraw a listing or stop serving a file, but can't recall copies already
exported. Operators still have legal responsibilities. A rights statement is a
claim to evaluate, not automatic permission to redistribute.

Local search keeps queries on the reader's machine. Public torrent participation
can reveal an IP address and an interest in a collection. Publishing an inventory
can reveal much more. Leave both off until the volunteer opts in separately.

Someone still has to inspect scans, resolve disputed descriptions, maintain
keys and pay for long-term storage. A society taking over a catalog needs a
plan for that work as well as a copy of the data.

## First experiment: turn off the publisher

Start with a redistributable collection small enough to audit file by file.
Include duplicate files under different names, distinct scans of one edition,
a v1 boundary case and titles outside every volunteer's chosen subjects.

1. **Build the catalog exporter and offline reader first.** Give a second
   operator only the snapshot, the format description and a trusted key.
   Check that they can rebuild search and distinguish the two scans without
   contacting the publisher. Reject a modified snapshot.
2. **Test recovery with ordinary mirrors.** Take the publisher offline. From a
   fresh machine, attempt every file using the remaining mirrors. Record which
   descriptions resolve, which transfers finish within a fixed time limit and
   which files pass the digest check. Include a deliberately unavailable file
   to test how the client reports failure.
3. **Test volunteer placement.** Replay the same outages, starting holdings,
   interests, storage and bandwidth budgets with random selection and then
   with the rarity policy. Include stale reports and mirrors that fail
   together. Keep the recovery time limit identical across runs.

Compare the fraction of all cataloged files recovered and verified, then break
it down by subject and by files with no subscribers. Report bytes recovered
separately so a few large scans don't hide losses among small books. Measure
inventory traffic, catalog size and volunteer upload costs alongside recovery.

If independent mirrors can hold the whole collection, publish the snapshots
and use those mirrors. Add the scheduler only where partial copies are necessary
and it recovers more files than random selection at a cost volunteers accept.

The [saved transcript](sources/hn-50924202-transcript.md), [Algolia response](sources/hn-50924202-algolia.json)
and [page capture](sources/hn-50924202-page.html) preserve the discussion that
motivated this proposal. They are captures of the same conversation, not
independent confirmation of the reported incident.
