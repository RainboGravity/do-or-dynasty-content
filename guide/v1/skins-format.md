# Do or Dynasty — Skins Package Format (v1)

A **skins package** decorates an imported roster with profile pictures — players, and
optionally coaches (`staff`) and owners (`owners`). It is a plain `.zip` containing a
manifest and WebP images. Faces show on player and staff profiles and the org chart;
anyone without a face keeps the standard text-only look. The format is additive by
design: `staff` and `owners` were added this way (an older game build warns about the
unknown sections and still loads the player faces), and `teams` (logos) was added the same
way, and future versions may add more art without breaking existing packages.

Load points:
- **New Game** — after a roster import is accepted, the flow offers a skins step.
- **Settings → Skins Package** — load, replace, or remove a package on an existing save.

The resolved face mapping is part of the save file; the images live on disk under the
game's app-data `skins/` directory. A save opened on a machine without the package files
simply shows the standard look until the package is re-loaded (same file → same result).

## Build it with an assistant

Each prompt asks an assistant for the whole pack: a `.zip` with `manifest.json` and every
image, ready to load. The faces and logos prompts have it find the images, which needs an
assistant that can search the web and run code; the fields prompt has it draw each field,
because usable photos of real fields almost never exist. Copy the prompt for the pack you
want and describe it on the line after it (the league, the year, the people or teams). The
rest of this page is the format reference, for building a pack by hand.

### Faces

<!-- prompt:faces -->
```text
You are building a complete faces pack for the football management game Do or Dynasty: a .zip file the game loads as it is, holding manifest.json and every image. You find the images, prepare them and build the zip yourself.

Rules:
- You need web search, file downloads and code execution (to crop, resize, convert and zip images). If you cannot do all of that, say so in one line, then output manifest.json and a table of every image file name with the page to download it from, so the user can build the zip by hand.
- Build ONE .zip file. manifest.json sits at the top level of the zip, not inside a folder; the images sit in the folders named below; put nothing else in the zip. Name the file faces.zip unless the user names it.
- Image folders: faces/ for players and draft prospects, staff/ for coaches and front office, owners/ for owners. File names: faces/<name>-<team>-<position>.webp for a player, faces/<name>-<position>.webp for a prospect or free agent, staff/<name>-<team>-<role>.webp, owners/<name>-<team>.webp. Paths are inside the zip: forward slashes, lowercase, hyphens for spaces, no leading "/", no "..". Every path the manifest names must be a file in the zip, spelled exactly the same, or the game refuses the pack.
- Images: WebP, square, 256x256, cropped from the top so the face stays in frame, one person per image, under 200 KB each.
- manifest.json: { "formatVersion": 1, "kind": "do-or-dynasty-skins", "meta": { "title", "author", "forRoster", "notes" }, "players": [ ... ], "staff": [ ... ], "owners": [ ... ] }. "players" is always present, even as an empty array; leave out "staff" or "owners" when they have no entries. "meta.title" names the pack.
- The game has exactly 32 team slots with these ids: buf mia ne nyj bal cle pit cin hou ind jax ten den kc lv lac dal nyg phi was chi det gb min atl car no tb ari lar sf sea
  A franchise keeps ONE id through relocations and renames (use the id of the city it plays in today). Never invent an id.
- Each player: { "name", "team" (the slot id), "position", "face" (the image path) }. Spell "name" EXACTLY as the roster file does; matching depends on it. Omit "team" for a draft prospect or a free agent.
- "position" is one of: QB RB FB WR TE OT OG C EDGE DT MLB OLB CB FS SS K P
- Each staff member: { "name", "team" (the slot id), "role", "face" } with "role" one of: GM AGM HC OC DC STC QBC RBC WRC OLC DLC LBC DBC SCT TRN
- Each owner: { "name", "team" (the slot id), "face" }. "team" is required: an owner is identified by the team.
- Finding images: use only images the user may use: Wikimedia Commons files under CC0, CC BY or CC BY-SA, public-domain images, or files the user gives you. Check the license on each file's own page. Never take headshots from a sports site, a league, a team, a college, a news outlet or a photo agency.
- Check that each image shows the right person (name, era and team in its description). Skip anyone without a usable, correctly identified photo; they keep the game's drawn face, so partial coverage is fine.
- Record each image's source page, author and license in "meta.notes" (CC BY and CC BY-SA require crediting the author).
- When done, hand over the zip as a download, then list who has a face and who was skipped.

The user will describe the faces pack they want below and should include any relevant league name, the year, the people to cover (spelled exactly as in the roster file), and any other traits desired for the pack:
```
<!-- /prompt:faces -->

### Logos

<!-- prompt:logos -->
```text
You are building a complete team logo pack for the football management game Do or Dynasty: a .zip file the game loads as it is, holding manifest.json and every image. You find or draw the images, prepare them and build the zip yourself.

Rules:
- You need web search, file downloads and code execution (to crop, resize, convert and zip images). If you cannot do all of that, say so in one line, then output manifest.json and a table of every image file name with the page to download it from, so the user can build the zip by hand.
- Build ONE .zip file. manifest.json sits at the top level of the zip, not inside a folder; the images sit in the folders named below; put nothing else in the zip. Name the file logos.zip unless the user names it.
- Image folder: logos/, one file per team named logos/<teamid>.webp. Paths are inside the zip: forward slashes, lowercase, hyphens for spaces, no leading "/", no "..". Every path the manifest names must be a file in the zip, spelled exactly the same, or the game refuses the pack.
- Images: WebP with a transparent background, 512x512, the mark centered and scaled to fit with empty space around it, never cropped. Convert SVG or PNG sources with code.
- manifest.json: { "formatVersion": 1, "kind": "do-or-dynasty-skins", "meta": { "title", "author", "forRoster", "notes" }, "players": [], "teams": [ ... ] }. Keep "players" as an empty array (the game requires it) and add no other section. "meta.title" names the pack.
- The game has exactly 32 team slots with these ids: buf mia ne nyj bal cle pit cin hou ind jax ten den kc lv lac dal nyg phi was chi det gb min atl car no tb ari lar sf sea
  A franchise keeps ONE id through relocations and renames (use the id of the city it plays in today). Map every team the user names onto its slot. Never invent an id.
- Each entry: { "team" (the slot id), "logo" (the image path) }. One entry per team.
- Finding images: real team marks are usually registered trademarks. Use one only when its Wikimedia Commons file page marks it public domain, CC0, CC BY or CC BY-SA, or the user gives you the file. Never take marks from a league, team or merchandise site. Tell the user a pack of real marks is for their own machine, not for sharing.
- When no usable file exists, or the user asks for original marks, draw one with code: a circle in the team's primary color with its abbreviation in the secondary color, or a simple design the user describes. Say which teams are drawn in "meta.notes".
- Record each image's source page, author and license in "meta.notes".
- Teams left out keep the game's colored roundel, so partial coverage is fine.
- When done, hand over the zip as a download, then list each team and whether its mark was found or drawn.

The user will describe the logo pack they want below and should include any relevant league name, the year, the teams to cover, and any other traits desired for the pack:
```
<!-- /prompt:logos -->

### Fields

<!-- prompt:fields -->
```text
You are building a complete home field pack for the football management game Do or Dynasty: a .zip file the game loads as it is, holding manifest.json and every image. You draw the images, prepare them and build the zip yourself.

Rules:
- You need code execution (to draw, convert and zip images). If you cannot run code, say so in one line, then output manifest.json alone so the user can add their own images and build the zip by hand.
- Do not search for photos. Usable top-down images of real fields almost never exist under a license that allows it, and a photo or a copy of a real stadium's paint belongs to whoever made it. Draw every field yourself with code. Tell the user plainly what that gives them: a clean, accurate field in the team's colors, not a picture of the real stadium.
- What a drawn field can have: turf green (or a color the user names), white sidelines and end lines, a yard line every 5 yards, numbers every 10 yards, hash marks, both end zones filled with the team's primary color with the city or nickname in the secondary color, and an optional plain midfield circle in team colors. What it cannot have: real team logos, sponsor marks, or a real stadium's look.
- If the user gives you their own field images, use those instead of drawing: convert them to WebP and set "left" and "right" to where the end lines sit.
- Build ONE .zip file. manifest.json sits at the top level of the zip, not inside a folder; the images sit in the folders named below; put nothing else in the zip. Name the file fields.zip unless the user names it.
- Image folder: fields/, one file per team named fields/<teamid>.webp. Paths are inside the zip: forward slashes, lowercase, hyphens for spaces, no leading "/", no "..". Every path the manifest names must be a file in the zip, spelled exactly the same, or the game refuses the pack.
- Images: WebP, top-down, horizontal, end line to end line across the full width and sideline to sideline across the full height, 2400x1067 (20 pixels a yard: 120 yards long, 53 1/3 yards wide), under 1 MB each.
- manifest.json: { "formatVersion": 1, "kind": "do-or-dynasty-skins", "meta": { "title", "author", "forRoster", "notes" }, "players": [], "fields": [ ... ] }. Keep "players" as an empty array (the game requires it) and add no other section. "meta.title" names the pack.
- The game has exactly 32 team slots with these ids: buf mia ne nyj bal cle pit cin hou ind jax ten den kc lv lac dal nyg phi was chi det gb min atl car no tb ari lar sf sea
  A franchise keeps ONE id through relocations and renames (use the id of the city it plays in today). Map every team the user names onto its slot. Never invent an id.
- Each entry: { "team" (the slot id), "image" (the image path), and optionally "left", "right", "top", "bottom" }. One entry per team.
- "left" and "right" are where the end line of each end zone sits, as a fraction of the image width (defaults 0 and 1). "top" and "bottom" trim the image vertically the same way (defaults 0 and 1). Each pair must satisfy 0 <= first < second <= 1. Omit them for a field drawn edge to edge as above.
- Teams left out play on the game's standard turf, so partial coverage is fine. Say in "meta.notes" that the fields were drawn.
- When done, hand over the zip as a download, then list the teams it covers.

The user will describe the field pack they want below and should include any relevant league name, the year, the teams to cover, and any other traits desired for the pack:
```
<!-- /prompt:fields -->

## Archive layout

```
my-skins.zip
├── manifest.json          (required, at the archive root)
├── faces/
│   ├── joe-burrow-cin-qb.webp
│   └── …
├── staff/                 (optional — coach/GM faces)
│   └── zac-taylor-cin-hc.webp
└── owners/                (optional — owner faces)
    └── mike-brown-cin.webp
```

Image paths are manifest-declared; the folder names are a convention, not a rule.
Only files the manifest references are ever installed — anything else in the archive is
ignored (reported as info).

## manifest.json

```jsonc
{
  "formatVersion": 1,
  "kind": "do-or-dynasty-skins",
  "meta": {
    "title": "My League 2026 Faces",
    "author": "you",
    "forRoster": "My League 2026",  // free-text label of the roster this was authored for
    "notes": "optional"
  },
  "players": [
    { "name": "Joe Burrow", "team": "cin", "position": "QB", "face": "faces/joe-burrow-cin-qb.webp" }
  ],
  "staff": [                            // optional — coach/GM/scout faces
    { "name": "Zac Taylor", "team": "cin", "role": "HC", "face": "staff/zac-taylor-cin-hc.webp" }
  ],
  "owners": [                           // optional — owner faces
    { "name": "Mike Brown", "team": "cin", "face": "owners/mike-brown-cin.webp" }
  ]
}
```

| Field | Required | Notes |
|---|---|---|
| `formatVersion` | yes | Currently `1`. Newer versions are refused by older game builds. |
| `kind` | yes | Must be exactly `"do-or-dynasty-skins"` — the discriminator that stops a roster zip (or any other archive) from being misread. |
| `meta` | no | Free-text provenance, shown in the report and in Settings. |
| `players[].name` | yes | Full display name, exactly as the roster file spells it. |
| `players[].team` | no | Roster-format lowercase abbreviation (`cin`, `kc`, …). Strongly recommended. |
| `players[].position` | no | Game position (`QB`, `EDGE`, `OT`, `MLB`, …). Strongly recommended. |
| `players[].face` | yes | Archive-relative image path. No `..`, no leading `/`, no drive letters, forward slashes only — violations are hard errors. |
| `staff[].name` | yes | Full display name, exactly as the roster file spells it. |
| `staff[].team` | no | Roster-format lowercase abbreviation. Strongly recommended. |
| `staff[].role` | no | Staff role id (`HC`, `OC`, `DC`, `STC`, `GM`, `AGM`, `QBC`, `RBC`, `WRC`, `OLC`, `DLC`, `LBC`, `DBC`, `SCT`, `TRN`). Strongly recommended. |
| `staff[].face` | yes | Archive-relative image path, same rules as player faces. |
| `owners[].name` | yes | Full display name — a **cross-check**, see below. |
| `owners[].team` | **yes** | The owner's identity: one owner per team. A missing team is a hard error. |
| `owners[].face` | yes | Archive-relative image path, same rules as player faces. |

There are **no ids** in the format, on purpose — the roster format has none either.
Identity is the author-visible triple (name, team, position/role), exactly like the
roster file itself. Owners are the exception in shape only: their identity IS the team.

## How matching works

Each entry is resolved against the loaded world's players in three narrowing passes:

1. **name + team + position** — the exact match.
2. **name + position** — catches players who changed teams after the package was made.
3. **name alone** — only when the name is unique in the whole player pool.

Names are normalized on both sides before comparison: case-insensitive, diacritics
stripped, apostrophes and periods removed (`Ja'Marr` = `JaMarr`, `D.J.` = `DJ`),
hyphens treated as spaces (`Amon-Ra` = `Amon Ra`), and generational suffixes (`Jr.`,
`III`, …) dropped.

**Ambiguity is never guessed.** If a pass finds two candidates (two Josh Allens), the
entry is reported unmatched with reason `ambiguous` — fix it by adding `team` and
`position` to the entry. The first entry to claim a player wins; later duplicates are
reported. Unmatched entries are harmless: those players just keep the standard look.

Free agents match too (passes 2–3; they have no team). Generated filler players have no
entries and correctly stay text-only — no likeness exists.

**Draft prospects match too**, which is how a custom draft class gets faces — see
"Draft-class packs" below.

**Staff match the same way**, with `role` in place of `position`: name+team+role, then
name+role (a coach the carousel moved lands here — his face follows him), then unique
name. Coaches sitting in the unemployed pool match like free agents. Staff hired or
generated in later seasons have no entries and stay text-only, like draft classes.

**Legacy legends match through the `staff` section too.** Retired records — imported
historic legends (roster spec §13e) and coaches who retire during play — join the
staff candidate pool anchored at their **final** team (a legend's last team in the
roster file's `legacy[].teams` list) with their primary role. Author a legend entry
as `{ "name": "Vince Lombardi", "team": "was", "role": "HC", … }` and his face shows
on the Legacy board profile. A legend with no team resolves by unique name.

**Hall of Fame players match through the `players` section.** §13m hall records
(roster spec) join the player candidate pool anchored at their **first** team — the club
an author lists first, which is the one a hall of famer is identified with (Rice is a
49er, not a Seahawk). Author the entry as
`{ "name": "Jim Brown", "team": "cle", "position": "RB", … }` and his portrait shows on
the League → Hall of Fame and Front Office → Team HOF boards. Note the asymmetry with
legacy coaches, who anchor at their **last** team: a coach's story ends where he
finished, a player's is where he starred. Passes 2 and 3 catch a differently-anchored
entry either way.

**Owners resolve by team**, since each team has exactly one: the entry's `team` picks
the owner, and the `name` must then match the in-game owner (same normalization). A
mismatch means the world's owner is somebody else — the face is reported unmatched
(`name-mismatch`), never applied as a wrong likeness.

Coach and owner faces are only meaningful alongside a roster that **imports** its staff
(`staff` facts, spec §13d) and owners (`teams[].owner`, spec §13f) — a generated world
draws random names no author can anticipate. The published real-league roster imports both.

## Draft-class packs

A pack can give faces to the prospects in a **custom draft class**
(see [draft-class-format.md](draft-class-format.md)). Author the entries in
the normal `players` section, but **omit `team`** — a prospect isn't on a roster yet:

```jsonc
"players": [
  { "name": "Arch Manning", "position": "QB", "face": "faces/arch-manning-qb.webp" }
]
```

They resolve on pass 2 (name + position) or pass 3 (unique name), the same route free
agents take. Include `position` — a class has ~342 prospects and it's what keeps two
similar names apart.

**The face follows him after the draft.** A prospect keeps his internal id when he's
drafted, so once a face is claimed it stays with him for his whole career — no second
pack, no re-match.

Load points for a class pack:
- **New Game** — the skins step matches against the class you loaded at the draft-class
  step (and any future years queued from the same file).
- **Settings → Skins Package** — the route for a class imported mid-career: import the
  class first, then load its pack.

⚠️ **Coverage is inherently low for a class you intend to share.** Prospects are college
athletes whose team and press photos are copyrighted, so the only images a shared pack can
carry are ones you have the rights to (see **Sources and rights** below). Anyone without a
face keeps the game's generated face, which is the designed fallback.

## Images

- **Format: WebP** (the packaged file is rendered as-is; WebP keeps a 1,200-face
  package around 10–20 MB).
- **Size: 256×256** recommended, cover-cropped from the top (headshots keep the face).
- Profile headers show faces up to 168px; 256px or larger stays sharp on high-DPI screens.
- **Best: a transparent cut-out** (WebP or PNG with the background removed, shoulders
  running off the bottom edge). Profile headers then show the person standing on the
  club-colour backdrop, like the game's drawn faces.
- **Fine: a plain studio backdrop** (one flat or softly graded colour). The game removes
  it automatically for profile headers.
- A busy background (a crowd, a stadium) or one close to the person's hair or skin
  colour is shown as a framed photo instead. Nothing breaks; it just keeps its frame.

## Team logos (`teams`)

An optional section mapping team ids to logo images.

```jsonc
"teams": [
  { "team": "cin", "logo": "logos/cin.webp" }
]
```

Unlike a player, a team needs no matching — the id **is** the identity, so there is no
name to cross-check and nothing to guess. An entry for a team the league does not have is
dropped with a warning; the rest of the package still installs.

- **Format: WebP with transparency**, since logos are composited over turf, photos and
  panels rather than sitting in a box.
- **Size: 512×512** recommended. The largest use is the midfield mark in the play-by-play
  field, which scales to the width of the field.
- **One entry per team.** A duplicate is reported and the first wins.

Where they show up: painted at midfield in the play-by-play field, in the matchup intel
header, on the team-select screen, and as a faint watermark behind the game. Anywhere a
team has no logo simply keeps the colored mark it has today.

### Building a logo pack

A logo pack is a zip with a `manifest.json` carrying a `teams` section (plus an empty
`"players": []`, which every manifest needs) and one image per team. Any zip tool builds one. Keep images at 512×512 with transparency,
letterboxed rather than cropped (a logo cropped square loses the edges of the mark).

A logo pack **stacks** with a face pack — load both; they cover different subjects.

**Packs load from your own disk only**: **New Game → skins step → Add .zip file** or
**Settings → Skins Package**. Do or Dynasty does not list, host or distribute any pack.
Team marks are the part of a league's identity most likely to be a registered trademark,
and a pack you build for your own machine is your act. If you want a league to have marks
without that question, draw your own: a plain roundel in each team's colors with its
abbreviation is what the game shows by default, and original art is yours to share.

## Home fields (`fields`)

An optional section mapping team ids to a home-field image, painted as the turf in the
play-by-play field for that team's home games.

```jsonc
"fields": [
  { "team": "cin", "image": "fields/cin.webp", "left": 0.02, "right": 0.98 }
]
```

The image is top-down and horizontal, end zone to end zone. `left` and `right` say where
the back line of each end zone sits as a fraction of the image width (defaults `0` and
`1`, meaning the image starts and ends exactly at the back lines); `top` and `bottom`
trim vertically the same way. The same rules as logos otherwise: the id is the identity,
one entry per team, an unknown team is dropped with a warning. WebP, around 2400×1000. A
photograph of a real stadium is the photographer's copyright; a field you paint or render
yourself is yours.

## Sources and rights

A pack you load on your own machine is your business. A pack you **share** is a
publication, and every image in it needs to be one you are allowed to publish. The safe
sources, in order:

1. **Images you made.** Your own art, renders, drawings or photographs. Always fine.
2. **Public-domain images.** Fine, with a note in `meta.notes` saying where they came from.
3. **Wikimedia Commons images with a permissive license** (CC0, CC BY, CC BY-SA). Check the
   license on each file's own Commons page — a Wikipedia article's lead image is sometimes a
   non-free file used under fair use, and those may **not** be redistributed. Keep an
   attribution table (person, source page, author, license) in the zip as `ATTRIBUTION.md`
   and summarize it in `meta.notes`. CC BY-SA is share-alike: say so on the pack.

What a shared pack must **not** carry: headshots pulled from a sports site's or a league's
image servers, team or college press photos, broadcast stills, or agency photographs. Those
are owned by whoever shot them, and no site's public URL makes them yours to republish.
The same goes for real team marks, for the reason given under logos.

Coverage will be partial by design. The game draws a face for anyone a pack does not
cover, so a pack that gives faces to a hundred coaches and owners and nobody else is a
perfectly good pack.

## Building a pack

The manifest is plain JSON and the images are WebP, so any scripting language and any zip
tool will do. The one rule that matters: spell each `name` **exactly as the roster file
does**, and include `team` and `position` (or `role`) so matching never has to guess. The
game's own validator runs on load and the report names every entry it could not match.
