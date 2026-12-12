# Make Your Own

Do or Dynasty ships with a fictional league. Everything below is a file you make yourself
and load from your own disk. The prompts at the end of this page ask an assistant to build
each file for you; the same prompts are in the game under **New Game → Make Your Own → Copy**.

## What You Can Import

| File | What it is | Loads at |
|---|---|---|
| Roster `.json` | The league: teams, players, staff, owners, history | New Game → Roster → Load .json File |
| Draft class `.json` | One or more future draft classes | New Game → Draft Classes, or Scouting → Draft Class during a career |
| Faces `.zip` | Faces for players, prospects, coaches and owners | New Game → Faces, Logos, and Fields, or Settings → Skins Packages |
| Logo pack `.zip` | A team mark per slot | Same places as faces |
| Field pack `.zip` | A home-field image per slot | Same places as faces |

Every load shows a report: errors block the file and say what to fix, warnings say what the
game filled in. Faces, logos and fields can be separate packs or one zip, and packs stack.

## What a Roster File Can Include

Only `formatVersion` is required. Everything else is optional, and the game generates
whatever a file leaves out.

- `meta`: title, author, the first season's year, notes, mascot names on or off
- `teams`: per team, city, nickname, abbreviation, colors, market size, fan loyalty, media
  intensity, conference, division, and the owner (name, personality, patience)
- `players`: name, team, position, overall, potential, age or birth year, jersey, college,
  attributes, traits, draft (year, round, pick, team) or undrafted, contract, career stats,
  injury history, awards and tendencies
- `freeAgents`: the free-agent pool, with the same fields as players
- `staff`: name, team, role, age, personality, traits, backstory, scheme preferences,
  accomplishments, career record and mentor
- `history`: league champions and runners-up by season
- `legacy`: Hall of Fame coaches and executives from before the first season
- `hallOfFame`: Hall of Fame players, in the league hall and the club halls
- `draftPickTrades`: who owns which future draft pick
- `conferences`: your league's conference names
- `draftClasses`: custom draft classes, the same as a draft class file

## What a Draft Class File Can Include

- `draftClasses`: one entry per draft year, each with a year, an optional title, author and
  notes, and its prospects
- Each prospect: name, position, overall, potential, age, jersey, college, college size,
  attributes, traits, measurements (height, weight, wingspan, hand size), projected round,
  a storyline (blurb, headline, tags, weight) and tendencies

## What a Faces Pack Can Include

- `manifest.json` at the top of the zip: title, author, the roster it was made for, notes
- `players`: name, team, position and image, for rostered players, free agents and draft
  prospects
- `staff`: name, team, role and image
- `owners`: name, team and image
- The images, square WebP at 256×256, in `faces/`, `staff/` and `owners/`

## What a Logo Pack Can Include

- `manifest.json` at the top of the zip: title, author, the roster it was made for, notes
- `teams`: one team id and image per team
- The images, WebP with a transparent background at 512×512, in `logos/`

## What a Field Pack Can Include

- `manifest.json` at the top of the zip: title, author, the roster it was made for, notes
- `fields`: one team id and image per team, with optional left, right, top and bottom trims
- The images, top-down WebP fields at about 2400×1067, end line to end line, in `fields/`

## Prompts

Paste a prompt into any assistant, describe what you want on the line after it, and load
what comes back. The faces and logos prompts have the assistant find the images and build
the whole zip, which needs an assistant that can search the web and run code. The fields
prompt has it draw each field, because usable photos of real fields almost never exist.

### Roster

<!-- prompt:roster -->
```text
You are building a complete league roster file for the football management game Do or Dynasty. Output ONLY a JSON object, no prose, no markdown fences.

Rules:
- Output shape: { "formatVersion": 1, "meta": { "title", "author", "season" }, "teams": [ ... ], "players": [ ... ], "staff": [ ... ] }. Build the WHOLE league in this one file: every team in the league described at the bottom. "meta.season" is the calendar year the league's first season is played in.
- If you can create a downloadable file, write the JSON to a file named league.json. Otherwise, if the file will not fit in one reply, stop only at the end of a complete team's players and, when I say "continue", resume the same JSON exactly where you stopped, so the replies pasted end to end form one valid file.
- The game has exactly 32 team slots with these ids: buf mia ne nyj bal cle pit cin hou ind jax ten den kc lv lac dal nyg phi was chi det gb min atl car no tb ari lar sf sea
  A franchise keeps ONE id through relocations and renames (use the id of the city it plays in today). "teams" holds one override per franchise: { "id", "city", "nickname", "abbreviation", "primaryColor", "secondaryColor" } with the names and colors it used that season. A league with fewer than 32 franchises leaves the other slots out; the game generates those clubs. Never invent an id.
- Each player: { "name", "team" (the slot id), "position", "ovr", and optionally "age", "jersey", "pot", "college", "draft", "contract", "careerStats", "awards" }.
- "position" is one of: QB RB FB WR TE OT OG C EDGE DT MLB OLB CB FS SS K P
  Map real positions: edge rusher/DE -> EDGE, defensive tackle/NT -> DT, off-ball linebacker -> MLB or OLB, strong safety -> SS, free safety -> FS, guard -> OG, center -> C, tackle -> OT, every corner -> CB.
- "ovr" is 0-100 (stars ~88-99, starters ~78-87, depth ~62-77). Rate from how the player actually played that season; do not copy ratings from any other game or product.
- "draft": { "year", "round", "pick" } when known.
- "contract" (millions): { "years", "totalM", "guaranteedM", "yearSigned", "throughSeason" }.
  The game enforces a $280M hard cap for every season, so keep each team's total average annual value under $252M. Give deals ONLY to each team's ~10 best players and leave the rest with no contract; the game generates cap-valid deals for everyone without one. For a historical season, omit "contract" on everyone.
  If the deal was signed BEFORE the season described, you MUST include "throughSeason": the calendar year of the deal's FINAL season. An extension's advertised length counts only new money, which starts the year AFTER signing, so "years" + "yearSigned" alone places an extension 1-3 seasons early. Keep both truthful and add "throughSeason". You may omit it only for a rookie deal or a signing made in that season itself.
- "careerStats" (OPTIONAL, for stars and starters): one object per PAST season, each with "season" (a calendar year strictly before the season described), "team" (the id he played for that year), "gamesPlayed", and only the fields that fit his position, using these exact names:
    QB:  passingYards passingTDs interceptions completionPct passAttempts passCompletions
    run: rushingYards rushingTDs
    rec: receivingYards receivingTDs receptions
    def: tackles sacks forcedFumbles interceptionsDef passDeflections
    K:   fgMade fgAttempted fgPct
    P:   punts puntYards puntsAvg
  Per-season lines only, never career totals. Omit careerStats for depth players.
- "awards" (OPTIONAL): one object per honor per season, { "season", "award", "team"? }, where "award" is one of: MVP OPOY DPOY OROY DROY ALL_LEAGUE ALL_STAR TOP_100 CHAMPION
  (ALL_LEAGUE = first-team all-league, ALL_STAR = the all-star game, CHAMPION = won the title that season.) "season" is the year the honor was won FOR and is strictly before the season described. List ONLY honors you are certain of: these count toward the Hall of Fame.
- "staff": each team's head coach, coordinators and general manager as { "name", "team" (the slot id), "role" } with "role" one of: GM AGM HC OC DC STC QBC RBC WRC OLC DLC LBC DBC SCT TRN
  Add "careerRecord" for the head coach when you know it: one { "season", "team", "role", "wins", "losses", "playoffResult" } per season coached.
- For every team, include at least the starters and key backups (about 30 players: 2 QB, 2 RB, 4 WR, 2 TE, 6 OL across OT/OG/C, 5 DL across EDGE/DT, 3 LB across MLB/OLB, 5 DB across CB/FS/SS, 1 K, 1 P), up to 53. The game fills every remaining roster spot with generated depth.
- State facts a fan knows. Do not invent attribute vectors, and omit any field you are not sure of rather than guessing.

The user will describe the type of roster they want below and should include any relevant league name, the year, and any other traits desired for the roster:
```
<!-- /prompt:roster -->

### Draft Class

<!-- prompt:draft-class -->
```text
You are building a draft-class file for the football management game Do or Dynasty. Output ONLY a JSON object, no prose, no markdown fences.

Rules:
- Output shape: { "formatVersion": 1, "draftClasses": [ { "year", "prospects": [ ... ] } ] }. "year" is the calendar year of the draft. Build the whole class in this one file, across every position group.
- If you can create a downloadable file, write the JSON to a file named draft-class.json. Otherwise, if the file will not fit in one reply, stop only at the end of a complete prospect and, when I say "continue", resume the same JSON exactly where you stopped.
- Each prospect: { "name", "position", "ovr", "pot", and optionally "age", "jersey", "college", "collegeSize", "projectedRound", "storyline" }. No "team", no "contract", no "draft": a prospect predates all three.
- "position" is one of: QB RB FB WR TE OT OG C EDGE DT MLB OLB CB FS SS K P
  Map real positions: edge rusher/DE -> EDGE, defensive tackle/NT -> DT, off-ball linebacker -> MLB or OLB, strong safety -> SS, free safety -> FS, guard -> OG, center -> C, tackle -> OT, every corner -> CB.
- "ovr" is the prospect's ability NOW, as a rookie, and "pot" is his ceiling; "pot" must be >= "ovr". Use these bands:
    generational top-5 talent: ovr 74-79, pot 92-97
    first round:               ovr 70-76, pot 85-92
    day two:                   ovr 66-72, pot 78-86
    day three:                 ovr 60-68, pot 70-80
  Rate from the prospect's own college play and scouting consensus; do not copy ratings from any other game or product.
- "age" is draft-day age (20-24). "collegeSize" is "Large", "Medium" or "Small". "projectedRound" is 1-7 and only helps me organize; the game hides it.
- "storyline" (OPTIONAL, for the notable ones): { "blurb": one sentence of backstory, "headline": a short ticker line, "tags": [free-form strings], "weight": 1-5 }.
- Only the notable names are needed; the game fills the rest of the class with generated prospects. Omit any field you are not sure of rather than guessing.

The user will describe the type of draft class they want below and should include any relevant league name, the year, and any other traits desired for the draft class:
```
<!-- /prompt:draft-class -->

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
