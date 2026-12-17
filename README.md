# Mesh Archive: a mesh-network version of Anna's Archive

Design doc, 2026-12-17. Triggered by the end of Anna's Archive (HN thread
[item 50924202](https://news.ycombinator.com/item?id=50924202)): an enforcement
action locked the team out of their servers, and the archive — ~5 PB of books,
papers, magazines, music, and datasets — now depends on whatever volunteers and
companies happened to back it up. The full thread is saved locally in
`sources/` (raw Algolia JSON, raw page HTML, and a readable transcript).

The goal: an archive where **no single operator can end it**, and where people
keep alive the things *they* care about, without having to care about
"the archive" in the abstract.

## 1. What actually failed

Anna's Archive was a centralized index + centralized servers + a torrent
network as the distribution layer. The failure modes were:

1. **Single point of legal failure.** One host, one domain, one team. Seized or
   locked out, the index and the website die together.
2. **Interest-free seeding.** Torrents were multi-GB bundles with no
   categorization, so people who cared about, say, mathematics papers had no
   easy way to seed *those* files. Seeding persisted only for people who cared
   about the whole.
3. **No per-file identity.** v1 torrents hash whole files in one torrent; two
   torrents sharing a file can't dedup or cross-seed. Renaming/reorganizing a
   library breaks the link to the swarm.
4. **The index was a website.** The metadata (the genuinely irreplaceable part)
   lived on the same fragile infrastructure as the files.

The mesh version fixes each of these.

## 2. Core architecture

Three layers, each independently survivable:

```
┌─────────────────────────────────────────────────────┐
│  L3  INDEX     metadata, search, curation           │  replicated, append-only
├─────────────────────────────────────────────────────┤
│  L2  REPLICATION  who holds what, rarity, scheduling│  DHT + gossip
├─────────────────────────────────────────────────────┤
│  L1  CONTENT  bytes, addressed by hash              │  BitTorrent v2 / DHT
└─────────────────────────────────────────────────────┘
```

### L1 — Content layer: BitTorrent v2, per-file, interest-addressed

- **BitTorrent v2 (BEP 52) everywhere.** Every file gets its own SHA-256
  merkle tree. A file's identity is its v2 info-hash, independent of which
  torrent, directory, or collection it lives in. This gives us:
  - **Cross-collection dedup:** the same book in ten bundles is one object,
    seeded once, referenced many times.
  - **Partial seeding:** you can seed one 3 MiB book from a 4 GB bundle
    without downloading the bundle.
  - **Reorganization without breakage:** users arrange files however they like
    (symlinks/hardlinks/reflinks into their own library); the mesh still
    recognizes the bytes.
- **Hybrid v1+v2 torrents** for bootstrapping, since v1 swarms still dominate
  and the existing Anna's Archive torrents are v1. The mesh client maps
  v1 info-hashes to v2 file hashes where possible.
- **Transport is DHT-only by default.** No trackers required. Trackers become
  optional accelerators, not prerequisites. Clients: anything on libtorrent
  2.0+ (qBittorrent, Deluge, Transmission-once-458-lands), plus a dedicated
  lightweight daemon (§5).

### L2 — Replication layer: rarity-weighted, interest-driven seeding

This is the layer that answers "how do people keep alive the things they were
interested in".

- **Interest subscriptions.** A user declares interests as *sets of content
  hashes and hash-ranges* — e.g. "all files tagged `math` published before
  1950", "this author's complete works", "this one 40 MB scan". An interest is
  a filter over the index (L3), resolved to a concrete set of hashes on the
  local node.
- **A seed daemon that serves interests.** Point it at a directory of files
  you already have; it joins every swarm containing a match, and — crucially —
  **prioritizes the rarest pieces first**. This is stavros's "donate 2 TB,
  get the rarest files" idea inverted: you don't receive files, you *donate
  uptime* to the rarest things you care about.
- **Rarity is measured, not assumed.** Each node periodically publishes
  signed announcements ("I hold hashes X, Y, Z, verified by piece-hash
  check") into a gossip layer keyed by content hash. The mesh maintains, per
  file, an estimated replica count. Replication targets:
  - rare files (replicas < 3): actively sought; any node holding one gets a
    "please also seed" nudge and peers volunteer.
  - common files: seeding is best-effort, interest-driven only.
- **Anti-freeloading, softly.** No quotas (that's the tragedy of the commons
  Anna's Archive already suffered). Instead: reputation. Nodes that verify and
  serve their announced holdings accumulate credit; credit buys priority in
  peer selection. A node that lies about holdings loses credit. Cheap to run,
  no accounts required (keys are identities).

### L3 — Index layer: a decentralized hash table with a tiny query engine

hirako2000's framing in the thread is the right one: *the archive should have
been a decentralized hash table with a small query engine from the start.*

- **The index is data, not a website.** One append-only log of records:
  `{content_hash, metadata (title, author, language, tags, source provenance,
  license/claims), torrent/bundle membership, timestamp, signature}`.
- **Replication via CRDT.** The log is a grow-only set; merges are trivial, so
  every mirror is eventually identical and no mirror is authoritative.
  Mirrors are cheap: the whole AA-scale index is gigabytes, not petabytes.
  Seed it from the preserved `torrents.json` (Wayback capture
  `20261210013814/annas-archive.gl/dyn/torrents.json`) plus the released
  metadata dumps.
- **Query engine is tiny and local.** Each node runs the same embedded
  query engine (SQLite + trigram/F/tsvector indexes over the log — cf.
  HenryLaud's "SQL on NVMe with trigram indexes" comment). Search is a local
  query against your local replica; no central search server to seize.
- **No hosting of index = no takedown target.** The index contains hashes and
  metadata, not files. A takedown removes *claims*, and claims are just
  records; the bytes remain addressable by anyone who holds them.

## 3. Discovery and access

- **Local-first clients.** The desktop/mobile client embeds the query engine
  and a libtorrent core. Search returns results with: replica count, fastest
  known peers, and a one-click "add to my interests / seed this".
- **Magnet links remain the universal currency.** Every file and bundle has a
  magnet; the index is a resolver from human queries to magnets. If the whole
  index layer dies, magnets + DHT still work — that's the floor.
- **Sneakernet / offline exchange** is a first-class sync channel for the
  index log (El Paquete Semanal style, per neon_diogenes): a USB stick of
  signed index deltas is just another peer.
- **Optional hubs.** For the DC++/Soulseek crowd: a thin hub protocol that
  announces interests and live peer availability on top of the same hashes.
  Hubs are ephemeral and replaceable; they hold no data.

## 4. Legal and social durability

The mesh doesn't make you immortal, it makes *ending* expensive:

- **No central defendant.** There is no "the archive" to sue or seize; there
  are nodes. Curation and takedown requests target index *records* (claims),
  which mirrors can choose to honor or ignore — divergence is visible, not
  fatal.
- **Provenance on every record.** Where a file came from, when, under what
  claim. This is what lets a future revival reconcile mirrors.
- **Governance by mirror, not by board.** Changes to the shared index
  (merges, corrections, takedown honors) propagate via the CRDT; a
  "constitution" file in the log records which mirrors accept which
  curation rules. Splitting is allowed and cheap — that's the point.
- **Donations map to storage, not to a company.** The money Anna's Archive
  couldn't survive on becomes a standing instruction: donate N TB → daemon
  seeds the rarest N TB of your interests. No refunds needed because there's
  no company to refund you.

## 5. Reference implementation sketch

Minimal viable mesh, in order of build:

1. **`meshd`** — a daemon: libtorrent 2.0 session, DHT bootstrap list,
   interest engine (filter → hash set), rarity gossip (signed announcements,
   ~1 KB each, flooded on a content-hash DHT), CRDT index log (append +
   anti-entropy sync between known mirrors).
2. **Index bootstrap tool** — ingest `torrents.json` + metadata dumps into
   the CRDT log; emit v2 re-hashes where bundles can be split.
3. **CLI/client** — `mesh search "…"` (local SQLite query), `mesh seed
   <interest>`, `mesh status` (replica counts, credit).
4. **Rarity scheduler** — the piece that makes it an archive rather than a
   file locker: continuously computes rarest-first seeding targets and moves
   disk budget toward them.

Storage budget note from the thread: books are small (epubs ~1–3 MiB, scans
20–50 MiB), so per-file peer bookkeeping is disproportionately expensive for
tiny files — the mesh should batch rarity gossip by collection and let
interest-based seeding, not per-file protocols, carry the long tail.

## 6. What we'd still lose

Honesty section. A mesh archive is not a drop-in replacement:

- **Instant full-catalog download** is gone; you get what's seeded, and cold
  files may take hours to find peers for. Mitigation: professional seedboxes
  as credited peers.
- **Curated quality** (dedup of bad scans, format normalization) was free-
  ridden on central servers; the mesh needs credited curators or it rots.
- **The team.** Anna's Archive's volunteers did real work. The mesh pays them
  in credit and storage donations, not salary — slower, but it can't be
  locked out.

## 7. One-paragraph version

Store every artifact as a BitTorrent v2 object addressed by its own hash;
replicate the *index* as a signed, CRDT-replicated log that any node can query
locally; let people seed by *interest* — "the rarest math books I can afford"
— with rarity-weighted gossip deciding what the network protects; and make
takedown, seizure, and even disagreement cheap, because nothing in the system
is singular except the bytes themselves, and those live wherever people
choose to keep them.