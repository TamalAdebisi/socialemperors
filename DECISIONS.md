# Judgment calls

Calls made on the owner's behalf while building, newest first, so any of
them can be found and reversed. The big, agreed decisions are in
[ROADMAP.md](ROADMAP.md#decisions-so-far).

## 28 December 2026: collection pieces from the admin page

The owner asked to give a player, and themselves, the piece of the Bahamut
Heart they lacked. An empire's admin page now has "Give or take a
collection piece" beside the cash box: any piece of any collection, one at
a time, with how many the empire has. It changes the server's own copy, as
the cash box does, so it needs no restart and nobody has to stop playing;
the player's game shows it once reloaded. Each change goes in the server's
log. Who gets what stays the owner's click: nothing is given by the code.
Test: `e2e/tests/admin-cash.mjs`.

## 28 December 2026: the hard islands drop only the pieces still missing

A player had earned both Bahamuts and lacked one piece of the Bahamut
Heart, yet kept finding pieces of the two dragons, which can't be earned
twice. The owner agreed that pieces already collected should stop dropping.
This departs from the original, which dropped them all alike.

- **What stops.** On the hardcore and god islands, a piece the player holds
  doesn't drop again, and once a Bahamut is earned (exchanged or bought)
  none of its pieces do.
- **The odds of a roll stay the original's:** 1 in 100 a Golden or Red
  piece, 1 in 400 a Heart piece. But every Heart roll now gives a missing
  piece, so the last one comes 5 times sooner (1 kill in 400, was 1 in
  2,000). A roll for a Bahamut already earned gives nothing. Giving a Heart
  piece instead would have made that 1 in 80, too easy for the rarest thing
  in the game.
- **The Heart can still be found again:** exchanged, its pieces are missing
  once more. While all five wait to be exchanged, none drop, and a roll for
  one gives a missing Golden or Red piece, by the game's rule that a rarity
  with no pieces gives the next commoner one.
- **The other 20 collections are as they were:** they can be exchanged again
  and again, so a second piece is worth having.
- **The new client only.** The Flash client decides its own drops. Spare
  pieces found before stay in the save, harmless.

## 31 October 2026: cheating holes closed, the units book, the graveyard by strength

The owner found a player with two Supreme Bahamut Dragons and asked to
close the holes, take the dragon out of the units book, charge at least 51
cash for anything in it, and price bringing units back by their strength.

- **What the server stops believing.** It used to take the game's word in
  seven places a doctored request could use; now:
  - a purchase is paid in full or refused (before, it took whatever cash was
    left, even none);
  - something sold for cash, placed for free, must come from the nests
    (their current dragon or monster at ten steps), the temple (after twelve
    offerings and the last wait, once: the ritual starts over) or taming
    (the rider and dragon just taken out);
  - a unit sold for cash, bought, must be one a building of that town
    trains (no shop sells cash units; a few barracks train Ghosts and the
    like). Gold units can still be bought with their cash price, as the
    shop, the barracks and the Altar of Heroes offer;
  - a unit sold for cash goes into a building only from where it stands,
    and comes out only if it went in;
  - the graveyard takes only a unit that was on the map when it fell (it
    took any unit the game named, which then came back for its price: a
    Supreme Bahamut for 30,000 food and 15,000 gold until today), and
    "put_graveyard" only a phoenix whose egg stands in the town;
  - the Soul Mixer gives only what its two souls can reach, at the best of
    the client's roll, with a step up for each power-up paid just before
    (the wiki's table moves one unit a power-up). Two Valkyries can reach
    the Supreme Bahamut with all seven power-ups; two Spearmen can't.
- **What's still believed.** Free placements of things not sold for cash
  (camps' prisoners and pieces, trees, wild animals, the social buildings'
  recruits, the riders, the stables' mounts) and cheaper units taken out of
  a building the server didn't know held them: none is worth much, and each
  has a feature of its own the server doesn't follow yet.
- **Refusals show.** Each goes on the admin page's bug radar as "refused",
  with the player: a cheater, or a rule that misses a real feature. The
  browser tests' server only says it would refuse, as it already did for
  storage.
- **The units book:** no Supreme Bahamut (its category keeps the other four,
  so it's easier to complete), and every unit at least 51 cash, from 1 to 71
  before (the game's price shrunk, then raised to 51).
- **The graveyard by strength:** a food for each 8 points of a unit's health
  times attack, and half that in gold, whether it was bought with gold or
  cash. 8 is how the game prices its own gold units, at the median (0.124
  gold a point), so ordinary units cost about what they did: a Spearman 40
  food (was 30), a Lion Soul Gladiator 13,500 (was 15,000). The strong cost
  in proportion: a Furious Dragon 9,200 food (was 5,000), the Dark Shogun
  Epic Dragon 185,650 and 92,825 gold (was 5,000 and 2,500), the Supreme
  Bahamut 625,000 food. Units with no attack (eggs) count their health.
  Linear, so twice as strong costs twice as much; potions keep their counts.
  Heroes follow strength too, as the owner asked, in the Heroes' Graveyard:
  cheaper than the original's 500 gold a cash of theirs, as their health and
  attack are modest (Thor, the strongest, 1,875 food and 938 gold, was
  4,500 gold).

## 29 October 2026: speed-ups cost food, the graveyard gold and food

The owner's rule: speeding up a dragon's training or a rider's recovery
costs food, not cash, and bringing units back from the graveyard costs
food and gold, not cash. The numbers were left to us.

- **500 food for each cash.** Each speed-up keeps the original's price
  in cash and is paid in food at the game's own exchange: its bank gives
  2,500 gold for 5 cash, and its market sells food at a gold each. So
  the waits keep their weight against each other, and none is free.
  Dragon nest: 1,500 food (eggs) or 7,500 (the fed ones), was 3 or 15
  cash; monster nest 3,500, was 7; a rider's recovery 7,500, was 15.
- **Every wait, not just the two named.** For one rule across the game,
  the same goes for the Soul Mixer and the Chained buildings (500 food an
  hour left, was a cash), finishing a building's work now (1,000, was 2),
  an Allied Market's delivery early (1,000, was 2) and the temple's
  48-hour wait (2,500, was 5; only a server command, which the Flash
  client's admin panel used). Cash prices that aren't waits stay cash:
  land, the shop, the Soul Mixer's power-ups, hired helpers, the Altar's
  heroes, collections, the second town.
- **The graveyard:** a unit bought with cash counts 500 gold for each
  cash, as the heroes already did, and then comes back as a gold unit
  would, its whole price in food and half in gold: a 10-cash Furious
  Dragon is 5,000 food and 2,500 gold (it was 5 cash). That is dearer than
  half its cash was, as gold units always were. The potion pack's 100 cash
  becomes 25,000 gold and 25,000 food (the same 500 a cash, half of each).
- **The server decides.** It works out each price itself and refuses,
  taking nothing, when the town hasn't the food (or gold); it used to
  take whatever cash the client named. Prices come from the town that's
  open.
- **The classic Flash client** still sends the same commands, shows cash
  prices and checks cash before asking; our server takes food. A classic
  player short of food sees the wait skipped until the next reload, when
  it's back. The new client shows food (the carrot) and checks it.

## 28 October 2026: progressive loading

The owner asked for it after the repair below: big units come at half size
first and sharpen in place.

- **Which:** every big unit shown at full size whose pages have half-size
  files (made by the art workflow since 26 October). Light art and giants
  stay at half size: nothing to sharpen. Sheets of the old packing load as
  before, until the workflow makes them again.
- **When:** a copy is sharpened only once no other copy is being made,
  one at a time, so everything on screen comes first. Each page sent to the
  graphics chip again may cost a frame or two during a battle's first
  seconds.
- **No change to the look** once sharp: the same pictures, checked pixel
  by pixel against the sheet.

## 28 October 2026: the Soul Mixer uses up the two units it mixes

The owner found the mixer giving back both units after mixing ("you put
in 2 and you get back 3"); the game took their souls. Ours had copied the
later Flash client we have, which places both back beside the mixer when
the result is collected. Only the client survives, not the server that
decided, and the owner played the game, so it's the owner's rule: two
in, one out. Collecting empties the mixer; our server refuses to let a
used-up parent back out, so an old page still open can't bring one back.
A unit chosen and taken out again before mixing comes out as before.

## 27 October 2026: the art repaired after the second run, the biggest at half size unless asked

The owner's second run of "Make big units again" stopped in time, as
built, with 77 units made and 105 left; but much of the game stopped
drawing, a quest island showed nothing. Two of our calls caused it. Making
the 89 biggest units again at full size kept their page names, so their
pictures were overwritten while the JSON in use still described the old
ones (17 units, cut off part way, are broken until made again), and
caches kept a day-old JSON or picture beside the new. And at full size
the biggest came to 50 to 140 pages each, hundreds of MB for one unit in
a fight.

- **Names are never reused.** An item of several pages names its files by
  what they show; only `<item>.json` keeps its name, uploaded last with a
  cache of five minutes. The client asks the server for each JSON every
  time, and for pages named the old way; a page that isn't the size its
  JSON says counts as missing, so a unit is left out rather than drawn
  wrong.
- **The biggest units load at half size by default**: those whose fight
  pictures would take more than 128 MB on the graphics chip at full size
  (the Vulcano Dragon's take 91). Their full-size pages stay in the
  bucket: Light art switched off in the Menu shows them. Our call, so a
  battle starts in seconds rather than minutes; the owner can raise the
  line, or switch Light art off to see them sharp. Measured here, Necro
  Isle at 50 Mbit/s with three big dragons and the Fire Extreme Dragon (36
  pages at full size) in the army: 167 MB and 33 s before the battle
  starts, against 324 MB and 49 s with that one giant at full size.
- **The memory budget is now 512 MB, not 1.5 GB.** It also bounds the
  download: past it, a battle's big units come at half size. At 1.5 GB a
  battle could download 400 MB before starting; at 512 MB, about 130 MB
  (half a minute on an ordinary home connection), five or six big dragons
  at full size. Measured here: Necro Isle with three big dragons in the
  army downloaded 127 MB and started in 29 s at 50 Mbit/s.
- **The full-size giants stay as they are** (128 pages a unit): making
  them again smaller would take more runs, and their half-size files are
  the same as storing them at half size.

## 27 October 2026: the biggest dragons at the game's size too, and the art in more than one run

The owner ran "Make big units again". Seven of the workflow's eight
machines reached its limit of 5 hours before finishing, and its log showed
the biggest dragons (the Horror Ancient, Easter and Black Epic Dragons)
still stored at half size: at the game's size they need more than 24
pages.

- **A unit may take 128 pages.** Enough for every unit we've seen at the
  game's size: the Easter Dragon, the biggest, took 18 pages at half size,
  so about 70 at full. Only the pages of the moves shown are loaded, so
  the rest cost nothing until they're shown. Their downloads grow as the
  other dragons' did (a page at the game's size has four times the
  pixels); light art downloads what it did, and a page past the memory
  budget turns it on, as before.
- **A run that stops part way carries on.** Each machine stops making
  sheets at 325 minutes and sends what it has made, within GitHub's limit
  of 6 hours a job (the workflow's own limit was 5). A run that leaves
  some ends in red and says to run it again; the next one makes only
  what's left. Before, a machine that reached the limit didn't send the
  sheets of its last minute, and "Make big units again" would have made
  the half-size dragons again on every run.
- **What "Make big units again" makes again** is the packer's call
  (`pack_sheet.py --outdated`): items of several pages packed before,
  units stored smaller under a smaller budget of pages than today's, and
  any item whose other pages' JSONs are missing or still the old packing's.
  A building stored smaller isn't made again: it would come out the same.
- **JSON files go up after their pictures, whatever their size.** An item
  made again keeps its JSON files' names, and one may keep its size, which
  the upload by size missed: the first run may have left an item with an
  old page's JSON, and the next run makes it again.

## 26 October 2026: big units at the game's size

The owner found the big dragons blurry once light art was in. Two
halvings stacked up: their sheets were stored at half size (the old budget
of 4 pages an item), and light art halved them again on phones and past
the memory budget.

- **A unit may take 24 pages, at the game's size.** The game loads only
  the pages of the moves it shows, so more pages cost nothing until
  they're shown. Every big dragon we knew of fitted at full size (not the
  biggest, as it turned out: 27 October). A unit
  past 24 pages is stored smaller first, then held longer, as before;
  other items keep their 4 pages.
- **Each page also at half size, as KTX2**, for light art: a quarter of
  the download. With light art, big dragons now look as they did before
  today; without it, sharper than ever.
- **Bigger downloads without light art:** a page at full size has four
  times the pixels. The Infernal Dragon's map pages are 13.5 MB instead
  of 5, the Vulcano Dragon's 12.8 instead of 3.6; light art downloads
  what it did (4.9 and 3.6 MB).
- **Each other move on pages of its own** (working, the longer deaths,
  each special move), where they shared pages before, so a fight loads only
  the special moves it uses. A few more pages; nothing on screen changes.
- **New page names again** (`.m2.webp`), as with the change below: the
  cache never mixes old pages with new JSON files.
- **"Make big units again" also redoes every item stored smaller**, so a
  unit of one page at half size isn't missed. A building stored smaller
  comes out the same, for a few minutes' work.

## 26 October 2026: big units' art as the graphics chip keeps it

The owner's fix 6, after light art (below): the art made again for big
units, packed move by move and stored in the graphics chip's own format
(CLIENT.md, "Light art").

- **UASTC, not ETC1S.** Measured on a real page: UASTC looks the same as
  today's art (36 dB; nothing to see at twice the size), for about twice
  the download of those pages; ETC1S downloads less than today but is
  visibly blocky at edges (30 dB). The rule is the original art, so UASTC.
- **Only big units' sheets** (items of several pages: big units, bosses,
  the ground). Everything else is small already, and its download stays as
  it is.
- **Pages of at most 4096 x 3072**, in multiples of 64: the encoder we can
  run takes 12 Mpix a page, and WebGL takes these pictures only in whole
  blocks of 4. A few more pages per big unit, each smaller.
- **New page names** (`.moves.webp`), so the cache never serves an old
  picture with a new JSON file and nothing needs purging. The old pages
  stay in the bucket, unused (a few GB at most); deleting them is a later,
  separate step.
- **The owner runs it:** the Export art to R2 workflow, "Make big units
  again". Until then the game uses the sheets as they are (fixes 1 to 5).
- **A graphics chip reset pauses drawing** until the pictures are read
  again, rather than drawing empty pages for a moment.

## 26 October 2026: light art, for big units in fights and on phones

The owner saw a tournament take 11 to 12 GB of memory, their town slow
with its newer dragons, and a friend's empire fail to open on phones. The
cause was the newer big units' pictures: a battle loaded every page of
every fighter's sheet, and each was held three times (CLIENT.md, "Light
art"). The owner asked for all six fixes proposed; the first five are
here, the sixth (storing the art as the graphics chip keeps it) follows.

- **Pictures are kept on the graphics chip only.** The page lets go of
  its own decoded copy once a page is there. Nothing changes on the
  screen. Taps on a picture's see-through parts are answered from a map
  of them at half size: a tap within a pixel of a picture's edge may now
  count where before it just missed. A graphics chip that resets (phones
  do) gets its pictures made again from their files, which shows blank
  units for a moment.
- **Fights load what fighters do**: standing, walking, attacking, dying
  and the unit's own special moves from the specials table. A move left
  out (a boss's run, a monk's turning) loads when it first plays; for that
  moment the unit stands. Nothing else changes on the screen.
- **Light art: big units at half size**, a quarter of the memory, a
  little softer up close, on a phone or tablet, on a computer that says it
  has 4 GB or less, or when a page's big units would take more than 1.5 GB
  at full size (a tournament of 20 riders would take about 13 GB). Our
  call, since the alternative is a page that crawls or closes. Light art in
  the Menu switches it on or off for good; it holds from the next page.
  The 1.5 GB is our guess at what an ordinary laptop's graphics chip holds
  comfortably.
- **Fast drawing is on by default on phones and tablets** (the owner's
  pick, fix 5). Off in the Menu as before.
- **At most 60 drawings a second** (fix 3): the art moves at 30 pictures a
  second, so faster screens only spent battery.
- **The shop's and the units book's pictures** are cut straight from the
  sheet files, and nothing is kept: browsing the shop used to keep a whole
  sheet, or a big unit's map copy, for each picture. An extra in the same
  spirit.

## 21 October 2026: big units keep only their town pictures on the map

The owner's Blue Fire Djinn Dragon still showed only while moving, and
made the map unplayably slow. The first was the live game not having the
fix yet (Railway stopped deploying merges on 20 October, below). The
second is size: a newer big dragon's sheet is about 250 MB decoded, 330 MB
on the graphics card, against 1 or 2 for a knight (CLIENT.md, "Big units
in town").

- **The map keeps only a big unit's standing and walking pictures**,
  copied pixel for pixel out of its whole sheet: about a quarter of it
  (the Red Djinn Dragon Rider: 58 MB instead of 247). Nothing changes on
  the screen, so no rule or picture changes; it is our call on how the
  pictures are held.
- **A raid at home still loads whole sheets**, so the defenders attack,
  die and use their special moves as in the original, and lets them go
  when it's over. During a raid, a town with big dragons is as heavy as
  before.
- **Not done:** the units book's moving preview still loads a whole sheet
  while its card is open; storing the town pictures on pages of their own
  in the exports (which would save the copying) means remaking the art in
  the bucket.
- **Railway stopped deploying merges** after #133 (16:17 UTC, 20 October):
  #131, #134 (deployed by hand at 06:34 UTC the next morning), #135 and
  #136 started no deployment, and none was skipped. The owner found the
  cause on Railway's status page: a major outage, with builds paused in
  every region. Nothing to change on our side; once it's over, "Deploy
  Latest Commit" (Cmd+K in the dashboard) ships `main` if it hasn't.

## 21 October 2026: units found by number, not by label

The owner's new Red Djinn Dragon Rider didn't draw properly, and they
thought many newer units had the same trouble. They did: 87 units name
their animations in words the client didn't look for (CLIENT.md, "Units
by number").

- **A unit's animations are found by number, as the Flash client finds
  them**, never by label. Teaching the client each artist's words
  (`RESPIRAR`, `respira`, `quietorl`...) would have missed the next one;
  the number is what the game itself uses, and all 669 units' files keep
  its order.
- **The 15 units with no labels change too.** They showed one picture
  whatever they did; now they show the frame the game shows for what they
  do and the way they face. For the two eggs, which have two frames, that
  means facing one way shows the second.
- **A label used twice gets its frame in its name** in the packer
  (`ATAQUE@30`), so neither is lost. Only the client reads these names,
  and only for buildings and effects.
- **Not done: making the four affected sheets again in the bucket**
  (`2023_frostfire_bahamut`, `2026_frostfire_bahamut_rider`,
  `2336_cerberusAncientDragon`, `2338_cerberusAncientDragonRider`). It
  writes over live art, and last time the cache served old pictures with
  the new JSON until the owner purged them, so it waits for the owner's
  go-ahead. Until then those four stand, walk and die properly, but their
  normal attack shows a special move's pictures.
- **Not done: the Neon Epic Dragon Rider in the Flash client.** Its file's
  sprite has the plain dragon's name, so the Flash client most likely
  can't find it (the new client can). Fixing it means renaming the class
  inside an original file; left for a decision.

## 20 October 2026: gifts from storage, level ups, the warehouse, and a rollback

The owner gave a Bull Gladiator Barrack from storage and it seemed to stay
in their storage. The server had taken it out, but the game still showed
it until the town loaded again, and the server placed things "not in
storage" anyway, so the copy on screen could be built a second time. That
hole was closed earlier the same day (placing needs the item in storage,
below). The owner asked for the same with units, for anyone abusing it to
be rolled back, and for one player to be checked.

The logs showed no one else used the "placed anyway" hole. They showed a
different one: two accounts of one player passed the same buildings and
units back and forth from storage, six times in an hour. Each pass landed
in the gift box, and a gift gives its experience when placed, so every
pass paid the whole bundle's experience again (about 8,000), with the
level prizes on top. One account went from level 2 to 21, the other from
30 to 35, and the first spent its prize cash on an offer pack of units for
the second.

- **A thing given from storage lands in the friend's storage**, not their
  gift box, so placing it gives no experience: it paid its experience when
  it was built. Free gifts still go to the gift box and give theirs, as on
  Facebook. The original had no giving from storage; this is our feature,
  and in the original only the gift box gives experience (both clients
  follow that), so this is the smallest change that ends the loop. Gifts
  from storage already waiting in inboxes follow the new rule when taken.
- **The server gives a gift's experience only for what came out of the gift
  box**, so an edited `place_gift` for a stored thing pays nothing.
- **What is given leaves the giver first**, from the town on screen (the
  window used the home town, wrong for a player in their second town), and
  goes back into storage if the gift can't be sent.
- **Level ups are checked against the server's own experience.** The server
  took the game's word for a level and raised the experience to match, so
  an edited request (or a game still open on a town since rolled back)
  could claim any level and its prizes. Now a level up may be up to a tenth
  of that level's experience ahead of the server's count, which the server
  then takes on (an action whose experience it missed); further ahead is
  refused. The score the game sends as the town starts is the server's own
  number repeated, so it no longer changes the count. The browser tests'
  server still takes both, and logs "would refuse".
- **The warehouse lets out only units it holds, and takes in only units on
  the map.** Both were done anyway "so it is not lost", which could make
  units from nothing. The logs show no one did.
- **The rollback** (the owner: "let him keep the green bahamut but
  everything else take it back"), done on the live game before this change
  deployed (the owner wanted to play): written to the database while both
  empires were idle, each write guarded so a newer save would have been
  left alone, then the server restarted at once to load them, and the
  database read again afterwards. For each account: the experience every pass gave (counted from
  the server's log, placement by placement), the levels it bought, and
  those levels' prizes; the levels' paid mark goes back too, so real play
  pays them again. The offer pack's units go, but the Green Bahamut Dragon,
  and its buyer gets back the pack's price less the prize cash taken (4
  cash). Things passed along and still unplaced go to storage, where they
  give no experience. The buildings themselves stay where they are: they
  were bought honestly. A backup of both empires from before is kept off
  the repository.
- **Left alone:** the owner's own second Barrack from their gift on 19
  October (the hole above), which is theirs to keep or remove.

## 20 October 2026: A busy town drawn fast, and Fast drawing

The owner found the game slow with many units and chose all five fixes
offered (CLIENT.md, "A busy town"). Four change neither the rules nor the
look: the drawing order kept as a number, one tile's check for each step,
hovering that passes over what's far from the pointer, and pictures off
the screen left out of the drawing. The calls made along the way:

- **Fast drawing is ours, off unless chosen.** The Flash client had a
  quality switch whose code is empty, and always drew at "medium", so
  there was nothing to copy. On a screen with more pixels than the page (a
  Retina laptop, a phone) the map is drawn two by two each way, as before;
  Fast drawing draws one for one, a little softer. It's offered in the
  Menu only on such screens, where it changes something, and is
  remembered in the browser. It applies to the fights too, though only the
  town's Menu has the switch.
- **Culling leaves 200 screen pixels to spare** round the screen, so a
  unit's bars, rings and flames beside its picture never go missing. It
  looks at the walking units every frame and at everything else when the
  camera moves, when something is drawn anew, and twice a second as a
  safety net.
- **Battles cull too** (the owner asked straight after). Their fighters
  all move, so each is looked at every frame, not on a timer as in town.
  Life bars and selection rings are left drawn: few show at once. The
  shop's pictures stay sharp: they're drawn once, not every frame.

For the classic game in Ruffle, the advice given was the Flash browser
(FLASH.md): Adobe's own player usually runs the game's code much faster
than an emulator can. Or the Ruffle page's `?quality=low`. Nothing there
changed.

## 20 October 2026: the server checks what the client claims

The owner asked for the holes to be closed after a player's units looked
suspicious (they turned out to be fair: tournament prizes). The server took
the client's word in places where an edited request could get anything:

- **Boss islands' prizes**: only the island's own, as many as it gives, and
  only for a win. The list is the new client's `islands.json`.
- **Prizes put in storage** (`store_add_items`): a darts prize from the
  board of the day, sent with its throw; a troll camp's prize, no more of
  each than the camps give in all; or a hero bought with cash right after.
  Anything else is refused and logged.
- **Placing from storage**: refused when storage doesn't hold it. Before,
  the server placed it anyway "so it is not lost", which let anything be
  placed.
- **The merchant's deals**: only the buildings his window offers (cash
  buildings of 5 or more for humans and all races), for at least half
  their price. His haggling starts at 20% off and adds 5% a time, so half
  is more than he ever came down to.

Left for later: things the game places for free (dragons hatching, the
temple's dragons, riders, troll camps, trees growing back) all use the
same free `buy`, so one rule would break them; each needs a check in its
own feature (ROADMAP.md). The browser tests' server lets tests fill
storage in one step (`SE_E2E_SEEDING`) and logs what it would refuse.

## 20 October 2026: one Soul Mixer a town

The game's data allows one Soul Mixer a town (its `units_limit` is 1), but
neither the server nor the new client checked it, and one player bought
ten while the mixer did nothing. Now that it mixes, each mixer would mix
as fast as the others, so both refuse a second (`shop.py` `ONE_PER_TOWN`,
`rules/shop.ts`). Towns that already have several keep one, plus any that
is mixing or holds units, and the idle extras are taken away with their
gold price (2,000 each) paid back, when the save next loads (`version.py`
0.10a). Not a penalty: the game let them buy those.

## 20 October 2026: the Soul Mixer's tables, rebuilt from the wiki

The Soul Mixer's window, rules and commands were built, but the original's
four content tables were never preserved, and HANDOFF.md said never to
fill them from community guesses. **The owner overruled that** (19 October)
and saved the Social Empires Tips Wiki's "Soul Mixer Combinations" page for
us. `config/soulmixer_wiki.json` now holds the tables, with the source of
every value; `tools/soul_mixer_wiki.py` makes it. The server uses it only
when the config has no tables of its own.

From the wiki: 39 recipes (result, two parents, power-ups), the wait for
weak results (3 to 4 hours) and strong ones (5 days 10 hours), speeding up
at a cash an hour (as the original's rules already did), and power-ups
costing 1 cash, then 2.

Gaps the wiki leaves, and what we chose:

- **Which units mix:** every unit of the player's own kind (human or any
  race) except villagers, animals, settlers, carts, summons, bosses and a
  joke unit, one id per unit: 664 units.
- **Ranks (`breeding_order`)**, which decide what two units make: by
  strength (attack times life over attack interval), 10 to 399. The gods,
  colossi and newest dragon sets (Epic, Djinn, Armor, Ancient) rank 400 to
  520, where the original rolls a random result among them, so mixing two
  strong units can give a god or colossus, as the owner asked. Then a
  seeded search moved the units the recipes name until most recipes can
  give their result through the original's own rules, usually one try in
  six to twelve, as the wiki's lists of several results per pair suggest:
  37 of the 39. The two that can't hold with the others are Galaxy +
  Black Bahamut Dragon → 3-Head Primal Dragon, and Stormy + Furious Dragon
  → Orc Dragon (the wiki marks that one "hard to find" too).
- **Waits (`sm_training_time`)** between the wiki's two times, growing
  evenly with the rank, to 10 minutes.
- **Power-ups:** 1 to 7 cash (the wiki shows up to "+7"), each moving the
  result one unit up.
- **Opening level:** 8, the level the shop sells the mixer at. As in the
  original, a town at that level with no mixer gets one free.
- Left out of the recipes: the wiki's "Deadly Dragon" (only the boss
  exists in the game's data) and its notes on repeats ("NP 6th time").

## 20 October 2026: offer packs, mystery boxes and darts switched on

The owner's call after the units audit: switch these on, with prices worth
working towards rather than real money's.

- **Offers** (Build → Offers) shows every offer pack and mystery box the
  config holds, 65 of them, not only the few the original had switched on
  at the end: they are the only route to some units. Prices are
  `cash_price` of the game's; the super mystery box's three choices cost
  29, 40 and 60 cash (the game's 60, 100 and 200 shrunk), 19, 29 and 40 for
  the cheaper pack 19. The Flash client still shows the game's old super
  box prices in its own window; the server charges ours.
- A box the game has no picture for shows its prizes' pictures instead.
- Fixed on the way: the server refused the super box's four-prize choice
  (it expected three prizes for the dearest one; the original gives four).
- **Darts** run again: the config's last board was empty, so no round ever
  started. The server now plays the game's 32 boards with prizes, a new
  one every Monday from 19 October 2026, for ten years. A paid dart costs
  15 cash (the game's 20, shrunk).

## 20 October 2026: Chained prices halved

The owner asked whether the strength prices below could be earned. Gold
comes almost all from fighting: a quest island pays 4,000 to 25,000 a win
and can be played again after 4 hours, about 50,000 to 80,000 an hour of
questing, 100,000 to 200,000 a day for someone who plays an hour or two
(the live log, players of level 34 to 43). At 10 gold a point a Genesis
god took one and a half to two months of saving. The owner halved it: 5
gold for each point of health times attack, still rounded up to 10,000. A
Draggy costs 30,000, a Cyclops 330,000, a 3-Head Dragon 1.25 million (one
to two weeks), a Genesis god about 3 million and a god and colossus pair
3.6 to 4.2 million (about a month). Once per empire stays.

## 20 October 2026: Chained buildings cost far more, once each

The owner tried the Chained buildings and found them far too cheap for
what they give: a three-headed dragon for about 100,000 gold upsets the
economy. Two safeguards, as asked:

- **Priced by strength.** A Chained building now costs 10 gold for each
  point of its units' health times attack, rounded up to 10,000, instead of
  following the units book's price. The weakest stay within reach (a
  Draggy 50,000 gold, a Cyclops 660,000) and the strongest become long
  goals: a 3-Head Dragon about 2.5 million, a Genesis god about 6 million,
  a god and colossus pair 7 to 8 million. Gold can't be bought fast to
  skip this: the bank sells only a few cash' worth a day. The wait for
  the chains stays as it was.
- **Once per empire, ever.** Each Chained building can be bought once,
  across both towns, even after its units are freed or it is sold. The
  server keeps the list and refuses a second purchase; the shop shows
  "Bought already: one per empire". Different Chained buildings can still
  each be bought once. Players who already have one (on the map or in
  storage) have it counted as bought when their save is next loaded.
  Placing one from storage is not a purchase, so it isn't refused.

## 20 October 2026: Chained buildings free their units

The owner asked for the Chained god and colossus buildings to become a way
to get those units. In the original they were adverts for packs sold for
real money. We made every Chained building that shows a unit work, not
only the gods and colossi: 108 of them, freeing 114 units (dragons,
monsters, heroes, gods and colossi), so many more of the units book's
missing units can be earned. They are bought for **gold**, so the route is
earned by playing, not another cash purchase: 2,000 gold for each cash of
the units' units-book price (the bank's rate), from level 10, or 20 for
gods, colossi and other top units. The chains then take an hour for each
cash of that price (a god about two days, a god and colossus pair about
four), which a cash an hour speeds up, as every wait in the game. Freeing
needs room for the units, as training does. Units the book doesn't list
are valued at its most common price (51 cash). Left out: chests,
discounts and cash offers (no unit), names too vague to match a unit
("Chained Dragon", "Chained Troll", "Chained Balrogs", "Chained Dragon
Hunters"), those with no picture in the game's files, and repeats of the
same units. Storing one and placing it again starts its wait over.

## 20 October 2026: the shop sells the barracks the game kept back

The units-book audit found 58 units whose barracks are in the game's data
but were never sold in its shop (the original handed them out in events
and offers). With the owner's agreement, the shop sells 57 of those
barracks in New, Limited Edition, beside the premium barracks it already
sold, at their own price and level (level 8, as the original's other
premium barracks; most cost cash, some gold). Their units train for gold
as usual. Left out: the Zeus Barrack, Dwarf Axe Barrack and Dwarf Priest
Barrack, which train units another barracks here already trains (Ulises,
the Devil and Chariot Gladiators), and the Necro Shark Barracks, which has
no picture in the game's files, so the Necro Shark Monster stays book-only.
Their cash prices follow the price rule below (`cash_price`): 11 to 23 cash.

## 20 October 2026: cash prices and income rebalanced

The owner asked to balance the economy, since much of the game was pay to
win (the units-book audit: buying the 293 book units with no other source
would have cost about 34,000 cash, against about 150 earned by level 50).
The rule, in `economy.py` (`cash_price`): a cash price up to 10 stays the
game's; above that it shrinks along a curve, so a price ten times higher
costs about four times more (30 → 19, 120 → 44, 260 → 71, 450 → 98).
Applied to the units book (its dearest unit 71, the median about 44),
every item priced in cash (the Diamond Castle 98, the dearest barracks
about 25) and the Golden and Red Bahamut collections bought outright (91).
The offer packs, mystery boxes and darts will use the same rule when they
are switched on. Kept: speeding up a wait (about 1 cash an hour, since
waiting is free), the units' instant-buy prices (10 at most), and every
gold price.

Income rose a little, so that someone who plays daily earns about 10 cash
a day: the daily streak pays 3 and 10 (was 2 and 5), the Monday chest 15
(was 10), and the bank trades up to 10 cash a day (was 5). The best
units-book unit is then about a week of playing.

## 20 October 2026: the units book counts look-alikes

An audit of the units book (the owner's request) found that its troll
pages list the wild trolls' ids (Small Troll, Devious Troll, Big Troll, War
Troll, Ravager Troll, Axethrower, Boar Rider), while a troll empire
trains look-alikes with other ids, so they never ticked. The Scary Zombie
has two ids too. With the owner's agreement, a unit now counts for a book
unit with the same name and the same picture. That also covers other
duplicates of one unit: the Round Table's Wizard, the quests' T-Rex, the
collections' War Troll and so on. Enemy versions never count, because
only units of the town's own race do, as before.

## 20 October 2026: collection pieces from fights

The owner asked how to get the Golden and Red Bahamut. Their pieces (and
the Bahamut Heart's) drop only in fights on the hardcore and god islands,
and the new client dropped pieces only from harvests, so they couldn't be
found in it. The owner asked for battle drops, ahead of the rest of Beta
2's fights. They follow the original's table and its rolls (CLIENT.md,
"Pieces from fights"). The calls:

- **The player's at once, everywhere.** The original flew a fight's piece
  to the collection panel in quests and attacks, but dropped it to tap at
  home. Ours gives it at once with its picture and a message, as a harvest
  already does (the "Collection pieces" call), so none is lost by not
  tapping it before the raid ends.
- **Sent at once.** On the quest and attack pages, commands wait for the
  fight's end; a piece is sent when found, as a spell is, and as the
  original sent it, so it isn't lost if the fight is left.
- **The original's quirks kept:** of the islands' prizes only the plain
  Treasure Chest rolls; a human soldier on an island gives nothing; a
  boss's fall rolls even when it paid no gold; past an island's gold cap,
  kills stop rolling.
- Still missing: the Treasure Mine's daily piece, with the mine itself.

## 20 October 2026: villagers take no room

The owner asked for the population cap to apply to fighting units only:
villagers are needed at the farms, mines and building work, so they
shouldn't use up room meant for an army. The original counted them like
any other unit, so this is the owner's rule over the original's.

- **Done in the game config the server sends,** not in either client.
  Both the Flash client and ours count a town's people from each unit's
  `population` there, and only train or place a unit while it fits. The
  server gives the four workers (the human villager, man and woman, and
  Mr. and Mrs. Troll) a population of 0, so both clients stop counting
  them, and the Flash client needs no patch. Code:
  `get_game_config.villagers_take_no_room`.
- **Shown everywhere as before:** the top bar and the Army window count
  the soldiers only; a villager's card shows 0 population.
- **Our client never stops a villager for room,** even in a town over its
  room (a house burnt in a raid). The Flash client, which checks "people
  plus 0 within the room", stops one in that case only, until the house is
  repaired or a unit leaves. Rare, and fixing it would mean changing the
  Flash client's code.
- **No new limit takes the cap's place.** A town can now train as many
  villagers as its food pays for (50 each). Hundreds walking about could
  slow the game down; the owner can ask for a limit if that happens.
- **One goal gets harder.** "Have 40 people" (goal 56) counts the same
  people as the top bar, so villagers no longer help reach it. Both
  clients agree on it.
- Spells and specials that throw only small units (population under 4 or
  6) still throw villagers: 0 is as small as 1.

## 20 October 2026: a cash box on the admin page

The owner joined a tournament with more units than they meant to and asked
for 50 cash to make up for it, then for those 50 to be taken off again,
and for a way to do this themselves. The two changes to their empire were
made in the database, each followed at once by a server restart: the
server holds every empire in memory and writes its own copy back at the
next change, so an edit to the database alone is lost. The admin page now
does it on the server's copy instead, with no restart:

- **On the empire's admin page:** "Give or take cash", a number and two
  buttons, Give and Take. Cash belongs to an empire, not to an account, so
  it isn't on the account's page.
- **At once, even mid-game.** The games send what the player does ("buy
  this for 5 cash"), never a total, so the server's count stands. A game
  already open shows the old count until it's opened or reloaded.
- **From 1 to 10,000 cash at a time,** so a slip of the keyboard stays
  small; more takes several goes. Taking more than the empire has is
  refused rather than leaving it at 0, so the admin knows.
- **In the server's log,** like the other admin actions: who, how much,
  which empire, before and after.
- The browser tests' server names an admin (`e2eadmin` in `SE_ADMINS`), so
  a test can use the admin page. Test: `e2e/tests/admin-cash.mjs`.

## 19 October 2026: picking units in a battle, more finely

The owner asked to pick a kind of unit with a double click during quests,
and for finer control than "all, none or one". In every battle (islands,
home defence, attacks, tournaments, survival):

- **A double click (or double tap) on a unit picks every unit of the
  player's of that very item**, wherever it stands: Heavy Archers, not
  every archer. With a mouse it counts as a double click within half a
  second (the town's, as the original's, within a second), so
  Shift-clicking a unit on and off again quickly doesn't take its whole
  kind; a finger, with no Shift, keeps the original's second. The Flash client's double click picks a wider sort (all
  that shoot, say) within 10 tiles, at most 20; the owner asked for the
  exact kind. With Shift it adds that kind to those already picked. The
  town keeps the original's double click.
- **The bar shows one portrait per kind, with how many.** A click keeps
  only that kind; Shift-click, a right click or a long press (where the
  phone offers one) drops it. With one kind left, its portrait picks one
  of them to look at, as the portraits did before.
- **Shift-drag draws a box** whose units join those picked, as every
  Shift action adds. The town's box starts on one of its units instead;
  in a battle the army covers much of the ground, so a plain drag always
  moves the map there.
- **Groups:** Shift and a number (1 to 9) keep the units picked as a
  group, the number picks them again (those still standing), and pressed
  twice takes the camera to them. Ctrl isn't used because browsers keep
  Ctrl and a number for their tabs.

Nothing new is sent to the server: the original sends no command for
picking units. Code: `rules/group.ts` (`sameItem`, `byKind`, `pickWith`),
`battleControls.ts`, `ui/battleSelection.ts`, `view/battleView.ts`
(`showBox`, `unitsIn`). Tests: `e2e/tests/quest-selection.mjs`, and
`battle-selection.mjs` on a phone.

## 19 October 2026: mined-out rocks don't block the player's own land

The owner bought land with gold and stone rocks on it, mined them, and
couldn't build where they had been. In the Flash client a mined rock
leaves a "regenerating" one (items 80 and 81) that takes its tile for
three hours, then grows back into a rock; its bulldozer takes whole rocks
on the player's land but not those. Now, on land the player has bought
(not the wild ring or land not yet bought):

- a building bought, placed from storage or moved over a regenerating
  rock goes down there, and the rock is cleared first (`sell`, "BLDZE",
  as the bulldozer sends; it cost nothing, so nothing comes back);
- the bulldozer takes a regenerating rock at once, as it takes a whole
  one;
- its card adds, after the original's "wait" tip, how long it has left
  and that it can be built over or bulldozed.

Left alone, it still grows back into a rock to mine again, as in the
original, so rocks on the player's land stay a source of stone and gold.
A whole rock still has to be mined or bulldozed first, and units never
clear one. Code: `rules/editing.ts` (`isMinedOut`, `clearUnder`, `fits`),
`rules/shop.ts`, `rules/storage.ts`, `editor.ts`. Test:
`e2e/tests/mined-out.mjs`.

## 19 October 2026: weekly tournament prizes wait for the end of the week

The owner noticed that the weekly tournament paid its prize as soon as a
player finished the three bots, at the rank they held then: the week's
first player took the Vulcano Dragon with a weak army. The owner asked for
the prize to wait for the end of the week and everybody's scores. The
original agrees: the weekly card counts down to the end of the week ("Ends
in"), entering in the last ten minutes warns that the tournament is about
to end, and the help asks players to reach the worldwide top 10.

- **The week is the tournament.** At Monday 00:00 UTC the top 10 of the
  week's final ranking win the prize for their rank. A weekly room still
  being played then ends too: its unplayed matches are lost, as when a
  room's 24 hours run out. Someone entering late on Sunday has until
  midnight, which the game's own warning tells them.
- **Paid at the first town load after the week.** The server has no clock
  of its own that fires at midnight; it pays when a town loads or anybody
  opens the tournaments, whichever comes first. A winner's town carries
  the prize when it loads, without opening the tournaments.
- **Prizes already paid stay paid.** The owner chose not to take back the
  early dragons (the first player's and the owner's own, both rank 1 this
  week). Those rooms keep their place in this week's final ranking but
  aren't paid again; the other places are paid as usual, so a third
  Vulcano Dragon can go to whoever is first at the end of this week.
- **The new client says so.** A finished weekly room shows when the week
  ends, the live rank and the prize that place would win, instead of
  "prize awarded"; its deadline clock also stops at the week's end. The
  ranking carries two fields for it (`final`, `ends`), which Flash ignores.
- **Flash keeps its own message.** When a weekly room finishes, the Flash
  game judges the player by their place at that moment and, in the top 10,
  says "You won the tournament! Your reward will appear soon in your
  storage!". "Soon" now means the end of the week, and a player overtaken
  later gets the prize of their final place, or none. Holding the room
  open until Sunday would keep Flash quiet, but would also block everyday
  tournaments for the rest of the week, so the original text stays.
- **One Vulcano Dragon for everybody else.** To even things out, the owner
  asked to give every other player a Vulcano Dragon. It went into each
  account's gift inbox (the friends' gifts, Everybody page), 12 accounts
  in all, from the owner's account: one per account, and the player picks
  the empire to take it into. Marked as a gift from storage, so it doesn't
  use up the owner's daily free gifts. Done in the database directly, which
  is safe for the inbox: unlike empires, the server doesn't hold it in
  memory.

## 19 October 2026: a new Monster Nest raises monsters at once

The owner said the Monster Nest doesn't work. Played on a fresh account,
a nest bought for 6,000 gold opened on the closed window, "To get more
eggs and start again", asking another 100,000 gold or 50 cash before it
raised anything. Both the original clients and ours show that window
whenever the save's `monsterNestActive` isn't 1, and neither sets it when
the nest is bought, so the original's server must have started players
with it on. Ours copied a starting village with it off (the dragon nest
was on). So, on the server, which both clients share:

- New empires start with the monster nest on (`villages/initial.json`).
- Saves upgrade once (version 0.08a): a monster nest never used is
  switched on. "Never used" means every nest value is still the starting
  village's, its wait 0. The server writes -1 there when a nest finishes
  all four monsters, so a finished nest still costs its price to start
  again, as in the original.

The rest of the window already matched the original: the four monsters,
ten steps six hours apart, 7 cash to speed one up, the monster beside the
nest. A new browser test plays it from the shop to the second monster,
through storage and a reload.

## 19 October 2026: any colossus opens the God Isles

The owner has a colossus and still couldn't sail to the God Isles. The
islands want at least one god or colossus in the team (God Isle 3: five),
and the original decides that by the unit's `groups` alone: "god" or
"colossus". The game's data tags the Elemental and Genesis gods and
colossi that way, but not the **Rodas Colossus** (764, from the Rhodes
Colossus Barracks: "melee big normal") or the **Genesis Wind Colossus**
(2162: "ranged medium normal"). So the original turned them away too.
At the owner's request both now count, in both the team check and its
tests (`UNTAGGED_COLOSSI` in `rules/quest.ts`). The data itself is
unchanged, so they still fight as before and the tournaments' limits on
gods and colossi don't change.

Checked and left as they are: the god islands are open from level 6
whatever islands are won, as in the original; the server keeps any team
it's sent; and units of another race in a town are an enemy's, as in the
original, so they never join an army. Still to do (PARITY.md, Beta 2):
the original's team picker also takes units from buildings, the
warehouse and storage. Ours takes only units standing in town, so a
colossus kept in storage must be placed in town to sail.

## 17 October 2026: the repository no longer names the live game

The owner asked to keep the live game out of view: GitHub won't make a
public fork private, so the repository stays public but stops naming its
addresses. The README now says to fork or download the game and run it.
How-to steps (DEPLOY.md) use `example.com`, `assets.example.com`,
`STAGING.up.railway.app` and `PROJECT-ID` as stand-ins; the records of
the art repair use the same stand-ins, and other docs say "the live
site". The staging and Supabase addresses went too, since they lead to
the same game. Names that are no use without logging in (the Railway
project and services, the R2 bucket) stay, because the workflows need
them. The browser tests read the live art bucket's address from
`SE_E2E_LIVE_ASSETS`, which each agent's environment sets; without it, and
without `art/sheets/`, they stop at once and say why. CLAUDE.md and
AGENTS.md now say not to write the addresses back. Git history and old
pull requests still have them: only rewriting history, or detaching the
fork and making it private, would remove those.

## 17 October 2026: open shop and storage details explicitly

The owner asked to stop item details opening as the pointer crosses the
shop or Storage. Details now opens only through its button's click, tap
or keyboard activation, at every screen width; hover and focus leave it
closed. This supersedes the earlier wide-hover and narrow-only Details
choices below, whose entries remain as history.

Show the short label Details on each button so long item names do not
overflow narrow cards. Keep the full item name in its accessible label
so keyboard and screen-reader users can distinguish the buttons. The
existing buying, placing and selling actions and saved rules stay intact.

The resize checks exposed a unit-preview clock error. Clamp a delayed first
frame's earlier timestamp to zero elapsed time; retain the original pictures,
frame rate and animation order. A deterministic renderer test reproduces
the old crash and checks that the corrected preview advances and stops.

## 17 October 2026: acknowledge the warning in the no-hall fixture

The new original missing-hall notice is expected when the villager test
removes its hall. Click its OK button before selecting the covered worker;
retain every queue, glow, saved-tree and upgraded-villager assertion. This
is a test flow correction, with no gameplay or combat-control change.
Report the full 88/89 and corrected focus 1/1 separately; do not call them
one final-head 89/89 run. The merged game/art/tests match the corrected
focus, and the delivery closure changes documentation only.

## 17 October 2026 — count menu spending once

Record actual menu payments so buying and immediately claiming a cash
reward still counts as spending. The existing balance poll fills only
unrecorded decreases, rather than counting those same payments again.
Rewards remain rewards; no prices, payouts or cash supply change.

## 17 October 2026 — narrow shop previews use Details

Automatic hover/focus previews apply to the wide layout. A narrow layout
uses the explicit Details button, including when driven by a mouse, so a
preview cannot cover a purchase target as the pointer enters the card.
Tap and keyboard Details access remain available in both layouts.

## 17 October 2026: preserve unreadable training timestamps during time travel

- **A time jump cannot make malformed work valid.** Final integration
  review reproduced a false/boolean queue timestamp being refused by the
  Soul Mixer, then converted by the time machine into zero, the ready
  marker. Restrict only generic-queue shifting to finite, safe,
  nonnegative wire integers and shift only positive starts. Keep explicit
  zero and unreadable values exactly as saved; never repair them into
  claimable output. Text follows the Soul reader's exact bounded ASCII
  decimal-digit grammar: no signs, spaces, decimal points, exponents,
  underscores or Unicode digits. This also excludes underflow and rounding
  before they can create a ready marker. Existing building,
  PvP and other timer handling is unchanged. Focused server regressions
  retain malformed values, valid whole wire formats and zero markers;
  the combined integration also checks the real time-jump/claim sequence.

## 17 October 2026: preserve the Soul Mixer without inventing missing content

- **Require the later original data before enabling new mixes.** The 0926
  classic predates it. Local 1.4.07 research recovered behaviour, but all
  preserved/historical configs and the preservation upstream lack ranks,
  waits, power-up levels and the passive-grant level. Build original-art
  help/window, generic rules and queue commands with a safe unavailable
  state. No cash or units move and no replacement tables ship. This is
  an explicit content blocker, not completed playable mixing. Full
  validation gates ordinary map entry as well as the window and every
  cash-spending action, even with partially restored ranks/times. Known
  completed legacy work remains collectable without spending.
- **Refuse a power-up beyond the final eligible result before charging.**
  The later original could run past its list. Preserve weighted ranks,
  random ranges and current-price/next-increment ordering while bounding
  that terminal case. Synthetic content stays confined to tests.
- **Protect saved work and both surviving parents.** Use original
  `attrs.bq`/`barracksQueues` and queue commands. Finished work waits for
  Get unit; unknown waits remain unknown. Repeated output collection is
  ignored, malformed timestamps never become zero, and active work cannot
  discard its building or parents. Execution-time guards cover captured
  card/confirmation callbacks as well as their displayed button state;
  window actions recheck live building and current parents. Turning
  remains available as in the original. Queue identifiers remain globally
  reserved after collection and across towns, preventing new work from
  colliding with another building's original `bq`. No
  combat behaviour or later progression goal is added.
- **Parse saved integer text exactly, before conversion.** Floating-point
  conversion can turn fractional exponent text into zero or round a
  fractional amount into one. Require 1–16 ASCII digits within the safe
  integer range for text; numeric values must also be finite, nonnegative
  safe integers. Explicit numeric/text zero stays collectable. Signs,
  spaces, decimal points and exponents do not identify valid saved work.
  The independent Time Machine parser follows the same rule so it cannot
  make malformed queue text valid while advancing time.
- **A legacy Soul Mixer output must be a unit.** A known item id alone is
  insufficient: malformed saved work naming a building is refused before
  granting anything or returning parents. Existing unit outputs remain
  collectable without the missing later content tables.

## 17 October 2026: preserve the original rider adventures

- **Play the shipped mini-game unchanged.** Rider training and taming
  originally load a separate action platformer. Keep that asset and the
  existing pinned Ruffle runtime, connected to native windows by our own
  small loader. This preserves every adventure's original rules, art and
  words. The town pauses during play. Touch keys send the same game input
  and release on cancellation/focus loss; they are a phone convenience.
  Their pointer presses preserve keyboard focus, including WebKit's touch
  compatibility mouse event, while native Tab/Enter defaults remain.
- **Read both existing mounted-output spellings.** Later `DRAGONS` rows use
  `tamed_id`; the old window expects `tamedId`. Normalize both when reading
  the config so those intended pairings have their configured output.
  Pair eligibility, recovery prices and command formats do not change.
- **Use a renderer that supports the original collision checks.** The
  legacy Ruffle WebGL renderer drew the stage but failed its bitmap-reading
  operation, leaving the actor still while the wrapper clock advanced.
  Select Ruffle's bitmap-capable `wgpu-webgl` backend. Actual position and
  ordinary input, plus the runtime's error logger, are checked. Keep the
  shipped asset, game speed, drawing quality and frame rate unchanged.
- **Calibrate the new native-play fixture against its game clock.** Its
  initial, unmeasured 60-second journey limit failed on local software
  drawing measured around three frames per second. Replace that new limit
  with at most 600 original movie frames per adventure and 30-second wall
  liveness for each segment of at most 30 frames. Require actual gameplay
  progress beyond the wrapper clock, and retain all screen/save assertions.
  No established test is relaxed. The failed runs and interrupted retry
  remain in [the verification record](docs/verification-dragon-riders.md).
- **Bound the verification claim.** The focused fixture requires the real
  first-adventure win and eighth-adventure loss through ordinary input and
  the original end-screen buttons. Its phone success adapter checks the
  final transformation separately. Those checks do not claim a complete
  eight-adventure playthrough. The complete Chromium focus passed at
  `54a1ad0a`; cross-engine and combined results are recorded separately.
- **Keep rider reward and reset in one command batch.** The original
  queues its free unit and training reset together. Preserve that order
  in one retryable request, so leaving after a reward cannot strand a
  separate unsent reset. Reopening shows the picker and cannot claim twice.

## 17 October 2026: acknowledge the camp made due by time travel in its browser fixture

- **Keep the automatic camp and continue through its dialog.** The first
  machine browser run passed the purchase, panel-switch, cash/stock and
  saved timer assertions, then could not reselect the machine. Its failure
  screenshot shows the normal chapter-four camp notice covering the town;
  the server log confirms the time jump made that wait due and spawned the
  camp. The fixture now checks and acknowledges that notice before tapping
  the machine, including fresh phone contexts. All machine assertions and
  deadlines remain; no camp rule, timer or runtime code changes.
- **Wrap the full packet name.** The same screenshots showed the twelve-hour
  label truncated by the ordinary list-row style. Allow wrapping only in
  machine rows and check its full width on desktop and phone; prices and
  buttons remain alongside it.
- **Keep save recovery above the generic warning.** The successful focused
  run still showed the sender's central error covering part of the phone
  panel's local reload text. Raise only a machine panel with an active
  recovery button; the generic warning remains available when it closes.
  Check the button across its width, as well as performing the real reload.

## 17 October 2026: include generic training queues in time travel

- **Treat a queued unit's start as the same kind of wait as a building's.**
  The later original Soul Mixer keeps its start timestamp in
  `privateState.barracksQueues[id].ts`, with the unit and count alongside;
  a speed-up sets that timestamp to zero. The time-machine help promises
  building/training waits advance. Move positive generic-queue starts back
  with the other waits, preserving zero as already finished and retaining
  unit/count metadata. The original server is unavailable, so this is the
  narrow integration judgment between its restored command formats. A
  server regression covers waiting, ready, claimed and very early starts;
  no missing Soul Mixer content is invented or enabled.

## 17 October 2026: preserve the Supreme temple's ordinary wait

- **Keep the cash shortcut private.** The full local source reading found
  the 5-cash wait function bound only in Social Point's admin panel. Earlier
  index notes described it as a normal temple button. The modern temple
  preserves the ordinary 48-hour wait, including offering twelve, without
  exposing that admin control. Existing server command support remains.
- **Use the responsive panel with original artwork and words.** All
  twelve offerings remain freely selectable, with original information,
  help, confirmation, marks, illustration and controls. A phone uses the
  project's scrolling sheet. The original four-second cosmetic ritual
  playback is replaced by its still illustration and immediate saved
  progress; payment, command order and the 48-hour deadline stay the same.
- **Keep the original Heart timing and free reward.** The Heart is checked
  in the combined gift/store list at offering, retained until claim and
  consumed only if still present. The current town's store is used before
  shared gifts, matching the existing command. The free dragon has no
  extra population/limit gate or XP.
  Temple actions pause during a home fight so temporary or converted
  battle units cannot become sacrifices through the town panel.

## 17 October 2026: finish the Unit Warehouse in the shared panel

- **Keep eighteen slots on a page, arranged for the panel.** The original
  six columns do not fit its narrow desktop panel or a phone sheet. Use
  three columns with the same slot count, original slot/button pictures,
  original thumbnail art and visible names for touch. Static portraits
  replace the original eighteen animated portraits; their units and rules
  are unchanged. The stale help text's old 200-slot claim is not shown;
  purchases follow the current config's 1,000 maximum.
- **Refuse a full warehouse before a unit walks there.** The original
  walks the unit over and rejects it on arrival. Our ordinary admission
  check knows the separate box's current room and refuses the trip at
  once; arrival rechecks room for simultaneous units.
- **Follow the distinct storage and selling paths.** Locally reading all
  warehouse references showed `reset_warehouse` when the building goes
  into storage, including the collision tidy-up. Moving and ordinary
  selling do not send it. Preserve that behavior and retain bought room;
  correcting the old server comment needs no server runtime change.

## 17 October 2026: finish the time and weather machines

- **Preserve buying separately from using.** Time packets keep the config's
  six sizes/prices and saved counts; missing stock gives the original
  warning. First-open help uses the original `timeMachineHelp` key. Weather
  unlock immediately applies and reloads; grass and already-owned looks
  stay free, with the original gap at theme 3.
- **Save before travelling.** Wait for acknowledged commands instead of
  the original fixed half-second timeout. On failure, stop further writes
  on the uncertain balance and offer Reload saved town. Keep the original
  travelling words/duration but omit its extra three-second animation
  delay, following the existing panel/loading presentation.
- **Fill the advertised outgoing-PvP wait.** The original help explicitly
  says time travel speeds PvP. Our server already moved the other supported
  waits but omitted sent attack times; move those and their reset threshold
  together. Received attack history, spy visits and calendar-event dates
  retain their existing behavior. The original server is unavailable; this
  is a narrow judgment based on the shipped help and existing attack-counter
  calculation, covered by server tests.
- **Preserve ownership boundaries.** The weather build goal already works;
  no goal hooks, progression runtime, combat, menus or click controls change.
  Local source reading is summarized in `docs/original/rules/machines.md`.
## 17 October 2026: Bull Gladiator clicks and the attack pointer

- **Measure the visible frame, keeping the original artwork.** Bull
  Gladiator's exported canvas is 1060 by 745 pixels, with substantial
  transparent padding. The unit's forgiving click target now follows the
  current trimmed sprite, transformed with its mirror, zoom and camera.
  This applies to every unit in town and battle; the eight-pixel margin,
  44-pixel minimum and priority of exact picture hits remain.
- **Show the original sword for an available attack.** With an armed unit
  selected, hovering an enemy shows CursorMC's attack frame. Shared battle
  controls cover town defense, quests, player attacks, survival and
  tournaments. The pointer uses the current click target as units and the
  camera move, clears when selection ends or the mouse leaves, and yields
  to spell aiming and the existing repair bucket. This changes feedback,
  not attack rules or the saved army.

## 17 October 2026: profiles, basic notices and menu progression

- Put My profile in Army and Profile on each neighbour; reuse the same
  public fields/ranks inside the world map's existing menu. Keep the
  original honour badges and thresholds. Use initials for unavailable
  Facebook photos and leave unavailable country data blank.
- Show last seen as an accurate local date/time, rather than reproducing
  the original hours/seconds formatting bug. Do not collect new data or
  add Facebook messaging.
- Closed or replaced profile reads are ignored. Keep world profiles
  scrollable and let failed own/neighbour reads retry.
- Add only the own-town missing-hall notice here. It changes no save and
  resumes the existing welcome flow after OK; assault handling remains
  combat-owned. Pending tournament reopening waits for notices too.
- Credit original cash-spending progression when collection, units-book
  or paid-dart commands are queued. Free darts, exchanges and prizes
  never count as spending; social panels retain their existing separate
  cost callback, avoiding double counting.

## 17 October 2026: shop details without changing buying

- Preserve direct buying/placing. A separate Details button pins the
  original per-kind facts on phones and keyboards; desktop hover opens
  the same white bubble. Locked and unaffordable cards remain readable.
  Escape dismisses details before the shop.
- Reuse the original category icons with their actual category mapping,
  omitting the Flash placeholder caption. Retain the original New badge
  and date-based limited badge, including zero days after expiry.
- Keep base shop numbers distinct from current workers or map progress.
  Scout life is the eagle's configured tier value, not the building's HP.
  Early cash unlocking remains inactive; no new offers or boxes are shown.

## 17 October 2026: social-building windows and local friends

- Use the existing Open action and panel for the six repeatable social
  buildings. Keep ordinary buildings' existing server-side automatic
  opening; do not recreate their abandoned staff gates.
- Use Everybody's explicit help requests. The Round Table asks one person
  at a time and records its original invitation command/limit; answers
  appear after reloading, as in the existing help flow. Helpers use names
  or the existing Friend fallback rather than unavailable Facebook photos.
- Keep the original reward placement: allied troops and chosen recruits
  on the map, Round Table heroes in town Storage. The population wonder
  retains earlier staff across its five steps.
- Goals 104 and 115 follow the original latest completed staff count,
  rather than counting claims. Ordinary automatic-opening staff goals
  remain deferred. No combat controls or other special-building work is
  included.

- The help directory now includes each eligible account's empire ID.
  Round Table requests use the existing seat endpoint and record that
  empire ID in `assist_send_feed`, preserving classic shared-save keys.
  Accounts without an empire retain their disabled state.

## 17 October 2026: preserve the darts schedule

- The supplied schedule ends with an empty prize pool dated September
  2012. The original treats it as inactive. Keep that behavior; do not
  create a new prize rotation or free-dart economy. Active-round tests
  alter only the local browser fixture's dates, using original prizes.
- Keep the seeded prize distribution, local-calendar free days and the
  existing command order, including Storage before the throw is reported.
- Darts opens through Army on both layouts. Let the sheet close before a
  throw without charging cash, and keep prize text until the next Play
  rather than hiding it after three seconds. The completed throw still
  pays the original cash cost and prizes; neither convenience changes odds.

## 17 October 2026: units book in Army

- Keep the original category order, prices, acquisition recognition and
  once-only reward commands. A unit in Gifts/storage alone does not count
  as acquired unless bought through the book, matching the original.
- Expand details by tap or keyboard in the panel so phone users can read
  and buy without hover. Only one original-art animation plays at once;
  closing or paging stops it and ignores late loads.
- Preserve the configured overall denominator, including repeated
  entries in the served, patched configuration; category counters and reward eligibility use each category's list.

## 17 October 2026: collection window in the existing menus

- Put Collections under Army on desktop and phone, using the existing
  rail and dock rather than adding another phone dock button. Keep the
  original three sets per page and original piece/reward art.
- Keep cash completion distinct from exchanging a full set: the original
  checks existing non-decoration rewards only for exchanges. Preserve
  its one-time collections, fixed-price exceptions and exchange-only set.
- Show the reward arriving in Storage with the existing notice system;
  omit the original Facebook sharing prompt. No prices or drop odds change.
- Preserve the shared Piece/addPiece drop interface. Combat owns kill
  drop triggers; this slice updates live counts for existing harvests.

## 17 October 2026: preserve real visibility in background-play fixtures

- **Simulate hidden tabs without overriding actual page unloading.** A local
  WebKit probe kept native visibility for two reloads without errors, then
  reproduced two Friends polling errors with the tournament fixture's
  `document.hidden` override. At each error, native `visibilityState` was
  `hidden` while the override incorrectly said false. Preserve native hiding
  in both shared background-play fixtures, alongside their simulated flag.
  All background-progress, explicit-Pause and return-time assertions remain,
  with unchanged speeds and deadlines. This is a test-only correction;
  no polling error is suppressed and no game behavior changes.

## 17 October 2026: recover a partially damaged Safari atlas

- **Extend the narrow recovery only where the failure was reproduced.**
  `1479_chained_levelup-1.webp` sometimes decoded in a WebKit worker with
  visible but misplaced pixels, so the blank-bitmap check missed it. A
  repeated probe captured the same damaged shape on CPU and GPU; decoding
  the identical file on the page restored both. Always perform that second
  decode for this atlas in Safari. Other visible atlases retain workers,
  and all original images and mipmaps remain. No global loader preference
  or new public-art upload is introduced.
- **Check correctness as well as visibility.** Keep the original gallery
  assertions and add an exact alpha-grid fingerprint for the affected frame,
  independently measured from its source WebP. Retain the malformed capture
  and the earlier passing assertion result; a nonempty image was not enough.
- **Inspect a short production cycle before unrelated UI work.** Move the
  collection test's working-farm/ranch inspection ahead of mine setup and
  screenshots. Keep all assertions, production durations, collection times
  and saved-state checks. This is a fixture-order correction, with no game
  rule change. Preserve the failed full run and the siege timeout separately.

## 17 October 2026: deliver against the exact completed verification

- **Keep each result attached to its code.** Exact `f798788b` passed all
  required checks: 449 server tests (440 passed, nine existing skips),
  types, 393 client tests and 78/78 browser cases in 92m 33.33s. Final
  delivery edits are documentation only; the tested runtime, artwork and
  tests remain unchanged. PR #92 records the eventual delivery metadata.
- **A later pass does not erase an unexplained failure.** Scripted bosses
  passed in 144s, but the earlier 47 mummy-gem reload failure remains
  genuine history. Its forced baseline diagnostic established an ordering
  weakness, not the exact cause. No quest rule, assertion or deadline was
  changed; keep the separate save/read-boundary follow-up.
- **Describe the review limit accurately.** All 22 review threads were
  addressed/resolved and independent final source reviews found no new
  issue. Cubic returned NEUTRAL after exhausting its monthly line quota;
  Qodo's trial was paused. Neither performed a fresh automated re-review.
  No billing/settings change or required-check bypass was made.
## 17 October 2026: idle-pass verification fixtures

- Read screenshot pixels outside the game page, using the Pillow package
  already installed by setup and the same Python as the local test server.
  Keep the pixel comparisons exact without adding image decoding to the
  graphics context being measured. An isolated overlay check passed with
  this helper, but the normal runner still reproduced corrupt terrain;
  this is measurement isolation, not a demonstrated rendering repair.
  This changes tests, not game code.
- Close completed test towns, after flushing their saves, before the next
  scripted scenario. They otherwise keep competing for software drawing.
  Keep the same gameplay assertions, simulation speeds and deadlines.
- Keep the original construction test. A controlled-clock experiment
  changed browser timing as well as the construction deadline and produced
  new fixture failures; it is not part of the delivered change. The original
  WebKit timing failure also reproduces on previous main; retain both results.
- Wait for rendered frames before sampling outline colors and phone target
  coordinates. Check the full worker queue before screenshots can finish
  its first job; read the fading message atomically within the same deadline.
  Keep the original pixel thresholds, saved-tree checks and native near-miss tap.
  Retain visible-pixel checks for every gallery facing; no retry hides a
  blank picture. The apparent capture failure was traced to decoded art.
  For ground comparisons, require the textured ground to render before
  taking the baseline; all 2,800 before/after pixels still match exactly.
- Retain failed runs and unrelated old-main WebKit failures in
  [the verification record](docs/verification-96.md). Linux WebKit verifies
  the engine here, not the owner's Mac graphics driver.

## 17 October 2026: Safari texture recovery

- **Keep the ordinary worker path and recover only blank bitmaps.** A
  worker-created ImageBitmap could be entirely transparent despite valid
  source art. Sample its alpha before parsing the atlas. If it is empty,
  decode the same file on the page and replace the original only when that
  second decode contains pixels. Truly empty art stays empty. This preserves
  the original files, mipmaps and normal loading path, with a small check
  per Safari atlas. Other engines do not perform that check.
- **Withdraw global decoding and rendering workarounds.** Moving all Safari
  decoding onto the page, including through HTML images, reproduced corrupt
  town draws. Previous main and the new animation fixes using the original
  worker path pass the same strict scene checks. Disabling mipmaps, using
  WebGL 1, and uploading explicit grass pixels did not resolve the fault.
  None of those settings is retained. Viewport resets and forced re-uploads
  remain diagnostics only. Linux WebKit does not establish the owner's
  exact Mac graphics-driver behavior.
- **Load only the images used by the deliberately fixed pose.** That one
  incomplete export has 100 image pages, over 4 GB decoded. Loading all of
  them after the Safari decode repair exhausted the 8 GB test machine.
  Read its atlas indexes, preserve the first frame of each facing and the
  original bounds, and decode only their two image pages. This changes no
  displayed pose and needs no new public art. Other structures retain their
  full animations. The browser regression checks the actual image requests
  against the pages used by both rendered facings.

## 17 October 2026: hold each delayed test reply until its own release

- **Correct the request fixture, keep the runtime guard.** The first
  `97fb6e79` focus passed only lists: rooms failed the new busy-state
  assertion, then results found the public seat left by that failure.
  A traced replay showed Playwright continued the newer held request when
  the older one-use route handler finished. The application ignored the
  obsolete generation and correctly completed the actual newer reply.
  Keep each named test handler registered until its own release, retaining
  the pending-state assertion. Preserve runtime code, deadlines and every
  existing assertion for this fixture repair.
- **Preserve both failures and verify the repair.** The focus was 1/3 in
  171.2956s; its concurrent-entry case passed. The separate instrumented
  replay intentionally failed in 25.5596s, and temporary tracing was
  removed. The corrected test also detects the old 95 reopen bug at the
  original deadline (47s scenario, 53.6751s total). The corrected
  `60eba9ff` focus then passed all three cases in 502.9371s, with runtime
  unchanged from 97. Final full checks later passed at f798; neither the
  earlier failures nor the diagnostics are relabelled as passes.

## 17 October 2026: finish response validation and allow refresh recovery

- **Check the data the views consume.** Review of `95e098f3` found room
  and player validation incomplete; top-level weekly/reward record checks
  also do not establish that their nested entries are valid. Check the
  required room/player/match fields, optional winner/ranking fields and
  each weekly/reward entry before accepting typed state. Preserve the
  supported wire formats and weekly eligibility exception. Nine focused
  network tests and types pass; the first corrected browser focus had
  the fixture failures recorded above. No original command or fee rule changes.
- **Closing a pending refresh must permit reopening.** Invalidate that
  operation's busy state as well as its view generation, and keep a late
  completion from clearing a newer operation. Add a real delayed-response
  browser regression. Against unchanged 95 runtime, the new test failed
  exactly at reopening: the room remained hidden until the original
  30-second deadline (48s scenario, 55.1332s total). This intended negative
  diagnostic proves the old bug; the corrected candidate passed the 60
  focus and the final f798 full checks.
- **Recover the actual enrollment after an uncertain entry.** Another
  tab may have entered a different type or team. Display the authoritative
  room and balances without repeating the request or crediting the
  unconfirmed attempt as a confirmed fee spend. Keep this behavior; the
  added concurrent-entry regression passed in the 97 list scenario.
- **State retention and goals accurately.** Done remains an explicit
  acknowledgement, but the server can also remove a finished room after
  its existing 30-day retention. No tournament-specific goal exists in
  the shipped 227 missions; correct the older first-slice assumption
  directly rather than leave contradictory guidance.
- **Keep the successful focus separate from the interrupted full run.**
  Exact `95e098f3` passed rooms/results/list 3/3 in 7m 50.29s, with all
  30 images reviewed, and server/types/client checks passed. The full
  attempt stopped deliberately after five passes and no observed failure
  for the two runtime fixes above. The later 60 focus passed;
  final full checks passed at f798; the 47 baseline's quest failure stays recorded.

## 17 October 2026: acknowledge the displayed room and reject stale reads

- **Done acknowledges the room the player saw.** Add its captured room id
  to cleanup and atomically ignore a supplied mismatch, as for Leave and
  Cancel. This is an intentional backward-compatible safety extension:
  the original user-id-only request still works, and the service envelope,
  fee and prize rules stay unchanged. A repeated old Done cannot hide a
  newer finished room or affect its rewards.
- **Keep profile replies with their view.** Check window, room and request
  identity; invalidate pending reads on rendering another view or closing
  the profile. A slow answer cannot reopen a closed profile or overwrite
  the next player selected. Reject array-shaped weekly/reward records as
  malformed replies instead of treating them as empty data.
- **Preserve source-supported behavior and accurate history.** Collective
  healers' initial nonhealer fallback is distinct from their damage-driven
  retargeting, which can help an injured healer. Keep the runtime and add
  actual-healing coverage. External Leave excludes that entrant from
  current-room lookup, so the existing closed-room browser branch is
  valid. PARITY's explicitly historical deferral list already says the
  features are built; no status change is needed.
- **Retest the changed code.** The 47 run remains a completed 77/78
  baseline, with its quest reload follow-up. Its documentation-only
  identity ends at `e9765901`. The new browser regressions subsequently
  passed the `95e098f3` focus 3/3; its full attempt was interrupted for
  further review fixes, as recorded above. Do not attach the old result
  to changed code or weaken any assertion.

## 16 October 2026: retain the exact full-run result

- **Record 77/78 accurately.** Exact integrated `47db7f44` completed all
  78 cases in 90m 46.59s. All tournament checks passed; the sole failure
  is the mummy-gem immediate-reload assertion in `scripted-bosses`.
  Ordinary unchanged-main and tested-code repeats passed, as did two
  traced baseline runs; none naturally reproduced the exact failure.
  Fourteen relevant source/test blobs are unchanged. Keep the full-run
  failure and assertion intact, and do not call this an all-passing suite.
  The first baseline attempt ended in an execution-service disconnect,
  with no completed-case outcome. Successful traces show an aborted
  browser request can still reach the server, followed by a retry, so
  abort is not proof of lost saving. A one-request gate was bypassed by
  retry. The corrected cohort gate forced the assertion on unchanged
  main by holding all attempts until the reload read old progress. Late
  commands reached the server, unlike the full-run failure's missing gem
  commands. This proves an existing ordering weakness, not the original
  failure's exact cause or a natural baseline reproduction. No quest
  runtime, assertion or deadline changed; diagnostics stay outside the
  repository. No tournament regression was identified. Keep the quest
  save/read boundary as an explicit follow-up rather than invent a fix
  from incomplete evidence. Tournament implementation and verification
  were complete at that baseline. The later review corrections passed
  the final f798 checks recorded above.
  [The record](docs/verification-92.md) keeps the exact
  unit, browser, screenshot and log evidence alongside earlier histories.

## 16 October 2026: preserve #97 and correct the raid fixture

- **Keep main's Menu stacking fix.** Main #97 landed during the `cc218b7e`
  run and was merged at `36f61871`. Its top-bar stacking already keeps
  the Menu over the countdown, so remove our redundant countdown-hiding
  rule. Keep the hit-target regression, now checking all four destinations
  with Discord configured. Preserve #97's contact/sign-up choices below.
- **Open the test map's trapped edge, without changing raid rules.** The
  cc run's movement failure reproduced exactly on unchanged main
  `a3328da6`: packed fixture resources enclosed a 16-tile pocket. Moving
  one stone through the normal saved command preserves all resources
  and opens an exit; replay gives both attackers targets by frame 30.
  Exercise that edge on the first scheduled wave, retain later random
  entries and every movement/recovery/reward assertion, including the
  15-second movement deadline. This is a fixture correction, not a longer
  timeout or a runtime pathfinding repair.
- **Keep the interrupted evidence.** At cc, 19 cases passed and one
  failed; classic was interrupted. Unit checks and the earlier Menu focus
  passed, but no full 77-case pass occurred. The merged contact case
  brought the suite to 78. The later `47db7f44` focus passed 3/3 in
  3m 30.75s; Menu, contact and raids also passed in its full 77/78 run.
  The separate quest failure and final f798 result remain recorded above.

## 16 October 2026: getting in touch, and who can join

- **No in-game chat for now.** The original had none: players talked
  through Facebook. Free chat between strangers needs blocking, reporting,
  moderation and spam limits first. The owner chose an invite code for new
  players and Discord for getting in touch instead.
- **One setting, off until set.** `SE_DISCORD_URL` takes only `https://`
  links (anything else could run code on our pages). Set, it shows a line
  under the card on the pages around the game, a Discord button by Empires
  on the classic game's bar, Discord before Log out in the new client's
  Menu, "No code? Ask for one on Discord" under the invite code, and
  "Questions? Ask on Discord" when sign-ups are closed. Each opens a new
  tab, so the game plays on. Unset, the pages are as before.
- **The classic bar on phones.** With the extra button, the bar's buttons
  sit closer on phones so Log out still fits at 390 and 360 pixels. On
  phones narrower than 360 the bar hides its logo, which went to the same
  page as Empires; it already overflowed there before this change.
- **The open Menu goes over the countdown.** #95's camp and raid countdown
  sat on the open Menu on a computer and hid Empires. The top bar now goes
  over it while the Menu is open.
- **TAKTAK and Taka stay.** They are a real player who found the site
  before it was shared, not an agent or a test account. The owner keeps
  the accounts.

## 16 October 2026: the structure idle animation pass

- **Restore the original idle state across the structure library.** The
  lumber mill was alternating its finished art with scaffolding; towers
  could mix idle and attack pictures. Read all available visual timelines
  and use their state counts, preserving motion nested inside the selected
  state at its existing duration. Keep farm work, animal counts, tree
  skins and explicit quest states. Oil/water towers pour only at a target.
  The occupied altar retains its existing active sequence.
- **Repair hover at the same shared point.** Its eight outline copies
  follow the building's actual frame just before rendering, preventing a
  stale scaffold or moving part from becoming a large yellow silhouette.
  Walking offsets are applied once; a rendered movement check covers the
  shared unit outline too.
- **Measure clicks by input time, not rendering time.** The WebKit trace
  showed a 122 ms click rejected after its release handler was delayed
  1.86 seconds. Pointer and double-click timing now use the browser's
  event timestamps. The existing short-press and double-click limits stay
  the same; a genuine long press remains a long press. A browser regression
  deliberately stalls input handling for 650 ms and checks that selecting
  another villager still works without redirecting the first.
  Main #95's battle Shift selection remains a separate modifier when
  forwarding that input timestamp; neither control replaces the other.
- **Remove seven measured blank loop endings.** Only those exact art
  names and lengths are affected; legitimate motion and intentionally
  empty tree/terrain states remain. No new public art upload is needed.
- **Use a stable pose for one incomplete idle loop.** The floating-island
  promotion's export has only five idle samples, five seconds apart, and
  cuts off a longer nested timeline. Hold its original idle picture rather
  than introduce large periodic jumps. Restoring that one nested animation
  smoothly would need a new held-state art export. Other nested effects
  keep their available samples and timing.
- **Record the audit's limits.** All 1,010 configured structures were
  inventoried: 900 readable art files cover 941 entries; 69 names have no
  usable local source and return 404 publicly. They cannot be visually
  verified here. The pass covers all available timeline/atlas data and
  renders every stateful or blank-ending file plus motion controls in the
  browser. See [the audit](docs/structure-idle-audit.md).

## 16 October 2026: the home countdown must leave Menu usable

- **Check the visible control, not just its presence.** Screenshot review
  of the #95 integration at `3b5da9e9` found the persistent raid countdown
  covering the desktop Menu's Empires row, although the existing Menu
  browser assertions passed. The added hit-target assertion reproduced
  the obstruction at `28f0fa42`, whose runtime was unchanged from `3b`:
  0/1 in 53.96s. Hiding the home countdown only while Menu was open
  passed the unchanged regression and recurring-raids focus at cc:
  2/2 in 1m 35.91s. #97's later stacking solution supersedes this hiding
  rule, as recorded above. The twelve completed cases at 3b remain a
  partial run, not a 77-case pass. The interrupted attack scenario is
  not a completed test failure.

## 16 October 2026: visible dialogs keep battle shortcuts

- **A backdrop touch must not bypass a dialog.** The focused #95
  integration check at `6f7a5ae6` found that touching behind the phone
  surrender dialog moved focus to the body, so Escape cleared the paused
  army selection. The shared battle keyboard handler now also checks for
  a rendered dialog or alert dialog. Hidden mounted panels do not block
  shortcuts; existing modifier/form guards and dialog focus behavior stay
  unchanged. The unchanged assertion and shared selection passed a
  two-case focused rerun at `3b5da9e9` in 5m 31.79s. Final integration
  verification at `47db7f44` passed the tournament cases within the
  completed 77/78 suite after #97; the later f798 full suite passed 78/78.

## 16 October 2026: tournaments join Everybody

- **Use the community the owner requested in #95.** Tournament creation
  still requires three real player neighbours. These are now the eligible
  empires in Everybody, without accepted friend requests or the former
  neighbour cap. Invite remains guidance and the `/friends` link, whose
  page is now called Everybody. Host, room, fee and refund rules stay
  unchanged. Preserve the new shared battle inspection controls as well.
- **Keep each completed run attached to its code.** The 75/75 run at
  `5d220abf` is a completed pre-#95 baseline, alongside the earlier 67 and
  49 records. #95 changed runtime and added two cases; its later partial
  runs remain recorded. #97 added another case; all 78 ran at `47db7f44`,
  with the sole quest failure retained alongside the final f798 result above.

## 16 October 2026: playthrough feedback — active defense and everybody

- **Recurring pressure with recovery.** The owner asked for meaningful troll
  attacks. Enable them after lessons and the first rescue, even at low
  levels. Opening a rescued town gives five minutes to prepare. Use the
  original level/race soldier tables, at least two per band. After any
  completed fight, including the first camp, give seven minutes of recovery
  below level 10, five from level 10.
  Do not stack raids onto camp fights. Retreat after four minutes and remove
  blocked retreaters by five, so a town without troops can recover. Try
  reachable defenses when a protected unit cannot be reached. Continue
  across all buildings in batches of twenty route checks per second, and
  reject waiting spots outside weapon range. All automatically rolled first
  attacks allow five minutes; special sieges keep their combat stages.
  Raid timers remain local to the session;
  unit losses/rewards remain saved and buildings keep the original repair rules.
- **A ten-minute camp wait.** Replace the four-hour cooldown with ten minutes,
  using the existing saved chest timestamp. Show the next camp and raid on
  screen, and let the player look at the current camp. Pause new camps during
  lessons. Camp layouts, sequence and rewards keep their original rules.
- **Selection should be visible and escapable.** Add portraits, individual
  statistics and Deselect to the shared battle controls. Clicking one friendly
  unit always selects it; Shift changes the group, with the modifier passed
  directly from the pointer event. Neutral objects and friendly buildings are
  inspected without a move order; empty ground dismisses object inspection.
  Keep left-click ground movement for selected troops. Preserve #94's
  enlarged unit targets, with exact artwork hits taking priority. Dialogs
  keep their own Escape key while a battle is active.
- **Everybody is a neighbor.** All accounts appear in the directory, including
  those without an empire; all other accounts' empires appear in Neighbours,
  without the old limit or friend priority. Gifts and help use the same account
  eligibility. Exclude the viewer's other empires and unclaimed legacy imports;
  label Arthur as the game's guide. Select help recipients explicitly instead
  of preselecting every account in the community. Keep old friendship
  endpoints and existing pending requests compatible, but remove the
  add/remove-friend UI. Do not delete or rename TAKTAK: no built-in account by that name was found, and no
  live account inspection was performed.
- **Integrate the concurrent controls update.** Merge #94 without rebasing.
  Retain its click feedback, background simulation, explicit Pause, building
  previews and root-relative site assets. Everybody removes the Add Friend
  form; a fixture form retains coverage of the legacy nested POST response
  and its desktop/phone styling. Keep #94's raid-test acceleration and its
  unchanged completion deadline, with the requested new raid cadence.
- **Browser fixtures.** Existing feature checks explicitly hold automatic raids;
  a new check opts into the ordinary scheduler and verifies four waves and
  recovery. Other combat checks still force their chosen raids. No assertions
  are skipped; old cap/friend-gate assertions now check the requested community
  behavior and still check ownership, daily limits and saved rewards.
  WebKit checks wait for battle art/hover drawing before a click and for
  the upgraded building plus completed save batch. Click the visible unit
  center instead of a changing animation edge. Keep the same selection,
  replacement and resource-cost assertions, and retain the initial failures.

- **Review decisions.** Shift groups contain commandable units only; a form
  change refreshes group portraits; the threat button locates active raiders.
  Error-only help replies do not claim the community is empty. Strengthen
  daily-gift and Escape assertions. Keep own-eagle inspection consistent
  with other friendly units; destination taps still fly it. Keep tournaments
  on the all-account neighbor list: their existing rule already used neighbors,
  not explicit friendship records, and the owner asked for everyone to be a
  friend. Keep spell selection clearing the previous marker while preserving
  its aiming state; the new preview is drawn on pointer movement or touch.
  The new camp timing sentence follows the new client's English interface;
  this change does not introduce a translation framework or invented string IDs.

## 16 October 2026: tournaments use the shared background clock

- **Apply #94's owner-requested background behavior to tournaments too.**
  Use the same `GameLoop` as other battles so a hidden tab can keep the
  match advancing. Explicit Pause still stops simulation and excludes
  paused time. Army, scoring, spell and command rules stay unchanged.
  The integrated code at `5d220abf` passed all 75 cases. Later #95
  attempts and #97 integration are recorded above; the combined run at
  `47db7f44` completed 77/78 with all tournament checks passing.

## 16 October 2026: playthrough controls and site repairs

- **No auto-collect.** The owner withdrew it; collection and production
  rules stay as they were.
- **Bigger unit targets, original art sizes.** Exact visible picture hits
  keep priority. A near miss can select the closest unit within its
  picture plus eight screen pixels, with at least a 44-pixel target at
  every zoom, at home and in battles. Signs and buildings retain their
  existing hit tests. This avoids redirecting the previously selected
  villager when a click just misses another one.
- **A visible ground click.** Reuse the original gold unit ring, centred
  on the actual click, about 52 screen pixels wide, fading over 650 ms.
  It follows the map and never captures input. No extra order is sent.
- **Switching tabs no longer pauses the game.** Requested by the owner.
  A separate simulation timer advances walking and fights while drawing
  is suspended, replaying throttled time in steps of at most 100 ms.
  Long suspensions are processed in bounded batches; returning cannot
  count that time twice. Explicit Pause still stops simulation and
  drawing; its elapsed time is excluded. Work and training retain their
  existing server-clock behavior. Closing the browser does not run a
  client simulation; a browser that freezes the page catches up when it
  can run again.
- **Fix the Friends form's asset URLs at their source.** Shared site
  styles and page images use root paths, so nested form-result URLs
  cannot turn them into /friends/css or /settings/img requests.
- **Keep placement art on its footprint while loading.** Snapshot the
  preview's drawing origin before awaiting its art; pointer movement is
  already applied by the preview container and must not be applied twice.
  Clear old hover state on entering placement or Move, so its periodic
  refresh cannot erase the new footprint.
  Browser checks cover immediate selection of several buildings without
  distant ground changes, delayed loading of five preview types,
  cancellation and the save. The owner reports Safari on a Mac, so the
  runner also supports WebKit with separate results. This checks the
  engine locally; it does not claim to reproduce a Mac's GPU.
- **Browser checks wait for gameplay, not fixed sleeps.** The full run
  exposed slow-renderer waits for a summon, spy flight, neighbour delivery
  and a villager's repair. Wait for the same outcomes with bounded
  deadlines, and close independent fixture pages after their assertions.
  The raid check uses the existing siege check's four-times simulation
  setting for the long random approach, retaining its completion deadline
  and every kill/reward/repair/save assertion. WebKit screenshots wait for
  the canvas frame and on-demand card art before visual review. These are
  test-only changes.

## 16 October 2026: tournament review and original rule distinctions

- **Keep the weekly saved-team exception.** Local source reading confirms
  that weekly entry checks empty/short teams and its ending warning,
  while public entry also checks ownership and the complex-unit cap.
  Opening the list restores eligible copies; weekly entry can still use
  that saved selection after ownership changes. Refreshing balances does
  not add the public restriction. The existing rule test covers this
  deliberate original behavior.
- **Keep score order separate from winner eligibility.** The original
  results table retains abandoned entrants and sorts their completed
  scores by points and time. A departed high scorer can appear first
  while an eligible lower row wins. Keep that order and the departure
  label; the server's `winner_id` identifies who receives the prize.
- **Leave Engineers on their own siege-repair path.** The original
  tournament's four collective healers exclude Engineer 570. Its normal
  behavior repairs friendly siege units; repeated tournament attack
  orders must not overwrite that target. Check healing targets before
  each beat as well; whole patients remain selected.
- **Preserve LIMIT from attempted healing.** The original sends the
  positive healing amount to unit delegates before capping the patient's
  health. A healing unit can therefore build LIMIT with a whole patient.
  Correct the shared healing callback to report the positive rounded
  attempt, retaining the health cap and existing LIMIT cadence. Suppress
  only the visual `+0` event when no health is restored, not the callback.
- **Verify the revised runtime again.** The 73/73 run at `49b5685e` remains
  a passing pre-review record. Its documentation-only identity with
  `8dccab0d` does not cover subsequent review fixes. Keep those results
  intact. The corrected runtime at `67d2e02a` subsequently passed all 73
  browser cases. #94 changed runtime and added two cases during that run,
  so preserve it as the pre-#94 baseline and verify all 75 after merging.
- **Give each browser fixture its own funding and release its seat.** The
  ordinary-welcome case funds its extra fee through a normal command,
  then uses normal leave/refund after its return assertions. This keeps
  the shared server's next scenario from inheriting its public room.
  Screenshot capture waits for all twenty team images; saved-state and
  fee assertions remain unchanged. The interrupted and focused results
  remain in the delivery record.

## 16 October 2026: closing the public-art repair

- **Close this operational repair without a code change.** All 20 images
  match in plain and Origin requests; the nine-item cache was refreshed,
  then `team` passed alone and in the full browser suite. No further
  export, bucket deletion or purge is needed. #91 records the hashes,
  dimensions, cache headers, screenshots, test counts and memory.
- **Verify both merged slices with fresh art.** #87 merged while the
  pre-#87 61/65 result was being recorded. Preserve all of its work and
  #89's tournament slice, refresh the nine-item cache again, then run
  `team` before the full suite. The four earlier failing checks now pass.
  That suite was 66/67 in 79m 48.48s, with no memory-limit/OOM events.
  Both older verification records retain their original results.
- **Keep the tutorial failure as a separate historical observation.**
  `lessons` checked an absent arrow at step 3 while the villager was
  still training. The runtime and test are identical to main `6c2fa146`;
  this repair changes documentation only. Record the failure and the
  focused unchanged-test follow-up (1/1 passed; none of its 104 art
  requests used these nine items) without claiming the full suite was
  all green. #93 replaced the tutorial during verification and already
  records 69/69 with refreshed ordinary art plus its final focused checks.
  Preserve that work and check the final integration; do not describe the
  old failure as a #93 regression. Closing this art repair adds no
  gameplay, source-art or test-assertion changes.
- **Use #93's completed full-suite evidence for its new tutorial.** Its
  69/69 run used refreshed ordinary public art, and its final corrections
  passed all four affected checks. After the documentation-only merge,
  repeat the team and affected tutorial/tournament checks locally, plus
  current unit checks: all five browser checks passed, with 435 server
  tests run (9 existing skips), types and all 350 client tests passed.
  Attribute #93's results explicitly; keep our two full runs and their
  tested commits intact instead of relabelling them.

## 16 October 2026: wait for keyboard movement in the browser check

- **Measure the movement the test intended to exercise.** The complete
  tournament run passed 70 of 71 checks at `47471ff4`; the keyboard check
  failed its old 400ms arrow hold. The unchanged check also failed twice
  in three repeated runs on main `6c2fa146`, after an initial pass there.
  It now holds Right until the camera has moved the intended 360 screen
  pixels, bounded by 30 seconds. The original click-at-the-old-position
  assertion and both saved building-rotation assertions remain. Extra
  assertions check that Right neither zooms nor moves vertically. No
  gameplay timing or keyboard behavior changes.
- **Keep the tutorial return path consistent with #93.** A saved
  tournament return URL waits for resumed mandatory lessons and their
  welcome dialogs to finish. It then opens the tournament once, keeping
  the saved team. This prevents a tournament panel from opening over
  Arthur while the ordinary feature menus are locked. Ordinary returns
  also wait for the initial gifts read and visible welcome dialogs, even
  when no lessons are pending, before reopening the room once.

## 16 October 2026: mandatory tutorial and hiding the classic choices

- **The owner explicitly asked for a clearer tutorial over exact fidelity.**
  Keep Arthur, the game's pictures, the town actions and original reward.
  Rewrite instructions around one action at a time, remove repeated goal
  windows, pan smoothly, mark destinations and honour reduced motion.
  Leave room for the new building card and the site Menu on phones; pan
  when a trained unit appears, not just when its lesson starts.
  The tutorial is mandatory in the home town; there is no Skip choice.
  Other feature menus wait until the dragon is saved.
- **Save objectives on the server, including the final tree count.** A
  browser-local flag cannot complete an unsaved task. Step 32 is a pending
  dragon choice; step 33 means its whole gift was saved. Claim the nest and
  chosen dragon once in one server command, so a lost answer and retry do
  not duplicate either. Put gifts in storage if the map has no room.
  Preserve legacy reports and already completed old saves; old skipped or
  interrupted tutorials resume. New-client checkpoints are not inherited by
  another empire; legacy carry-over reports remain readable and resume in
  the new client so that empire can still receive its gift.
- **Recovery should not require starting over.** Restore selections and
  placement after reload, provide Show me, wait for construction, and
  advance the farming lesson only after its worker actually enters.
  Lost villagers can be trained again without repeating completed lessons
  or losing the current chapter and tree count.
  Only an enemy defeat advances combat. If the player has no soldier left
  during that lesson, offer one free training knight; villagers never
  qualify, existing soldiers prevent another, and later steps cannot claim
  it. Recovering an active fight reloads the saved town so the replacement
  joins normally; recorded losses remain. This small rule change prevents
  an impossible mandatory lesson.
- **Hide the classic choices, without removing its routes or save support.**
  Play on the empire page opens the new client. Remove classic links from
  its HUD and unfinished feature windows. Features still being built say
  so. Keep concurrent tournament and Menu work when integrating main.
- **Keep the existing trusted-client command contract.** Mandatory means the
  normal game flow cannot skip the lessons. Original Flash commands still
  accept client-reported progress and placement; comprehensive server-side
  action/footprint validation remains the existing later security work.
  This slice checks reward choices and bounds, uses the client's normal
  free-space/land rules, and prevents duplicate claims (including a nest
  already held in Gifts). It does not claim to prevent forged commands.
- **Fresh tutorial browser tests use real fresh towns.** Other feature
  tests explicitly start with a completed tutorial fixture, rather than
  relying on a Skip button that players no longer have.

## 16 October 2026: complete tournaments in the new client

- **Finish the whole tournament feature in one follow-up.** After the
  first list/team slice merged, the owner expanded the task to all four
  remaining parts. Entry, rooms, battles, results and friends' creation
  are integrated together, keeping the original services and shared saves.
  The owner's later #93 decision hides classic choices; its routes remain
  supported. #87 and #93 were delivered by their other chats and are
  preserved here; the other chat completed the separate public-art audit
  in #91.
- **Keep the waiting clock's actual meaning.** Its sixty seconds count
  down to a server refresh, as in Flash; they do not promise bots then.
  The panel explains the existing thirty-minute public and one-day
  friends' wait. A manual Refresh button is a convenience. Closing the
  panel neither leaves the room nor clears results.
- **Reuse our battle controls with two army life bars.** Armies are
  copies, spells keep their original tournament exclusions, and score
  uses the original cumulative-damage rule. An unfinished attempt
  restarts from the enrolled teams after reopening, including its start
  timestamp, as the original client/server did. This is not a health or
  position save. A finished result whose reply failed remains available
  for Retry and survives a reload in the same tab; a recorded server
  outcome takes precedence.
- **Keep finished results until Done or retention expiry.** This replaces
  Flash's delayed popup/OK with an explicit acknowledgement in the panel, so a player
  can still inspect matches and rankings. The server has already paid
  the prize; Done only cleans the viewed room. The server's existing
  30-day finished-room retention still applies. Unit prizes still appear
  in Storage. The weekly table may change after a prize is paid, so the
  panel explains that its awarded rank was fixed at completion.
- **Ask the server who won an exact tie.** Its existing seat-order rule
  resolves equal score and time, but each player's response puts them
  first. An additive `winner_id` supplies the actual winner instead of
  making the new client guess from that reordered list. Prize rules and
  request formats do not change.
- **An old Leave or Cancel cannot touch a new room.** A supplied room id
  must match the current enrollment before those services change it.
  Omitted ids keep the legacy behavior. This protects a player from a
  stale tab or late retry without changing ordinary leave/refund rules.
- **Invite follows the site's community-page policy.** The waiting
  host gets the same explanatory notice and `/friends` link as the
  classic page. Originally labelled Friends, that page is Everybody
  following #95. Neighbours join through Your own. No Facebook delivery,
  direct messages or new invitation ledger is added.
- **No tournament-specific mission count changes.** The complete local
  source/config review found no dedicated tournament goal among the
  227 missions. The first-slice note below is corrected to match this
  finding. Successful fees still count toward applicable ordinary
  resource-spending goals.

## 16 October 2026: verifying the building card and Menu

- **The phone card leaves a row for the pointer tools below it.** The
  taller parchment covered them in the browser screenshots. It now uses
  the available width and sits above the tools, keeping the owner's
  chosen card and dock layout.
- **Lifting a finger keeps the upgrade price open.** Touch sends a
  pointer-leave event before each click; clearing the preview there made
  every tap act like the first. The second tap now completes the upgrade,
  as the existing design intended, with a browser check of its saved cost.
- **The tutorial's progress count sits inside Arthur's instruction
  bubble.** Its fixed position crossed the taller card in a passing
  test's screenshot; keeping it with the instruction makes both readable.
- **Browser checks use the environment's proxy when configured.**
  Playwright does not pick it up itself; art requests otherwise fail in
  this cloud environment. The throwaway game server stays on localhost.
  No assertion or game rule changes for this setup.
- **Read-only responses do not renew the login cookie.** The Menu's
  logout check caught a late image response restoring the cookie after
  logout. It is now renewed when the session changes; the 30-day expiry
  runs from signing in or the last session change, not every image or
  news request. A server regression test reproduces the old behavior.
- **Map checks keep the card visible.** Test targets move into the open
  or use a visible part of the selected picture. They keep the other
  agent's selection checks without hiding controls to click through them.
- **Independent battle-test towns close after their checks finish.**
  Four towns drawing in software left the final fight at 124 of the 150
  quiet frames needed, with nobody attacking, after its 30-second limit.
  Closing completed towns preserves every screen/save assertion and that
  deadline while giving the next town the drawing time it needs.
- **The siege check waits for its game minute, with a 30-second limit,**
  then still requires the living siege engines to target buildings. Its
  fixed 17-second sleep could end before that minute on this machine.
  The sound and walking checks also use a destination above the card and
  verify that the canvas receives the click; all audio, path and saved
  position assertions stay in place. Walking waits for arrival, bounded
  at 15 seconds per destination, before checking the server's save;
  #89's separate main run also reproduced the old fixed-wait failure.
- **Keep the art follow-up separate from this delivery.** The owner's
  export completed during verification, and all nine public manifests
  now show the smaller page counts. The current run retains its cached
  76-page main bundle; no cache was changed mid-run. Even a pass does not
  close the image-consistency and refreshed-cache verification still due
  under #90. This delivery did not operate the live workflow or bucket.

## 16 October 2026: tournament list and team selection

- **This slice browses and prepares; entry stays in classic.** The list
  shows everyday tournaments, the weekly schedule and friends' rooms,
  with their original pictures, fees and advertised everyday prizes.
  Clear classic links preserve entry, existing rooms, matches, results,
  ranking prizes and creating friends' tournaments. No new-client entry
  or fee command is sent before the waiting-room slice exists.
- **Three list buttons and scrolling cards fit the agreed panel/sheet.**
  They replace Flash's three-card paging. The twenty team places use five
  columns for usable phone targets; Reset and Cancel are available.
  Cancel discards edits. Classic links wait for pending saves first.
  Friends' room cards use the tournament type's original picture instead
  of the former Facebook profile photo.
- **The team follows the original's ownership count:** standing units,
  units inside buildings, the warehouse and this town's storage, capped
  by each unit's limit and sorted by attack. Unplaced gifts do not count.
  Opening the list removes unavailable saved units and saves twenty
  places, as Flash does. Quest teams remain separate.
- **Keep the original distinction between editing and weekly entry.**
  The shared editor enforces the configured combined dragon/god/colossus
  limit (currently ten). Restoring a saved team does not trim that limit;
  weekly entry exempts it in the original card and on the server. Entry
  remains in classic, including its empty/short-team warnings.
- **No dedicated tournament goals ship with the game.** Corrected after
  the complete local source/config review: none of the 227 missions has
  a tournament-specific goal. This slice changes no mission counts;
  applicable ordinary spending goals still receive successful entry fees.
- **Keep unrelated browser repairs outside this slice.** The full run's
  four failures (`construction`, `scripted-bosses`, `siege`, `walk`) all
  reproduce on unchanged main. Record those results and preserve every
  assertion. The successful `team` run here does not close the separate
  art follow-up owned by #90.

## 16 October 2026: the team test's oversized art

- **Repair the stale exports with the existing exporter.** The public
  `2075_elemental_red_god` bundle predates the packing budget. Today's
  unchanged exporter makes two pages rather than 76. A guarded local check
  found eight more stale bundles loaded by the island, so the repair must
  include all nine. No new resolution policy, loader change, gameplay
  change or weaker test is justified by this failure. The original SWFs
  stay intact. The existing export policy stores smaller pictures; for
  two of these items it also holds each picture for two frames while
  retaining the original animation length.
- **The live export needs specific owner authorization.** The initial
  investigation left that step to the owner. The owner subsequently asked
  Codex to carry it out, authorizing targeted run
  [38885093455](https://github.com/TamalAdebisi/socialemperors/actions/runs/38885093455)
  on main `2918c71f`. This exception does not change AGENTS.md's general
  reservation. Use all nine names
  in **Make these again**, with **Make every sheet again** off. A local
  replacement test is separate from verifying the public repair; refresh
  the public files and local test cache, then run `team` and the full
  suite. [The repair notes](docs/art-loading-repair.md) record the evidence
  and exact steps. Do not repeat the known 76-page memory exhaustion just
  to establish the same baseline.
- **Verify image bytes as well as new manifests.** The authorized export
  succeeded, but Cloudflare kept old WebPs at all 20 ordinary image URLs
  while serving new JSON. Revalidation requests did not refresh them;
  cache-busted requests proved the uploaded images were correct. Recovery
  required a targeted purge of the documented URLs or cache expiry;
  ordinary-URL verification remained open until their bytes agreed. Tests using freshly downloaded, cache-busted images
  are identified separately. No Cloudflare access is available here; the
  owner confirmed purging only those 20 URLs. At 11:24 UTC, all 20
  ordinary images byte-matched their `?repair=38885093455` versions both
  without Origin and with the live site's `Origin`; actual
  dimensions match the new JSON. Per-response hashes and cache headers
  are recorded in the linked repair notes. No additional export, bucket
  deletion or purge is needed. Refresh the nine-item local test cache,
  then run `team` before the full suite, preserving every assertion.

## 16 October 2026: standing authorization to build and merge

- **The owner authorizes autonomous delivery of the agreed roadmap,**
  including merging any ready project pull request, whether written by
  Codex, Claude or another agent. No further merge confirmation is needed;
  the automatic deployment is authorized too.
- **Verification stays part of delivery.** Resolve conflicts, fix
  regressions, inspect screenshots and document results and accepted
  unrelated failures. A ready draft should be marked ready and merged.
- **Parallel checks use separate environments and the same commit.**
  One coordinator owns integration and merging. Browser runs share too
  little memory to overlap on the current 2-CPU, 8-GiB machine.
- **Existing explicit holds remain in place,** including task 6's final
  comparison against the Flash game.

## 16 October 2026: browser test waits

- **The owner requested merging #86 with the separate `team` failure
  documented.** Both changed tests pass. The oversized art bundle still
  needs the repair and verification recorded in HANDOFF.md; no test was
  skipped or weakened.
- **Survival waits for three seconds on the displayed game clock,** so
  the existing check for at least three seconds in the save still holds
  on a computer that draws slowly.
- **Market warnings wait for earlier messages to finish first.** Goal
  rewards use the same queue, which drops new messages when full. Both
  warning checks wait for an empty queue, each with a 30-second limit.

## 16 October 2026: the site's links in the new client

The owner left where they go to me ("whatever is optimal").

- **One gold Menu, after Full screen** (after Classic game on a phone),
  holding Friends, Empires and Log out: three more buttons would crowd the
  top bar on a phone, and these are used now and then, not while playing.
- **The Friends count shows on the Menu itself,** so a request or a gift
  is seen without opening it; Friends opens in a new tab, as on the
  classic page, so the game plays on.
- **Classic game and Full screen stay where they were.**

## 16 October 2026: the building card

- **The card is the original's info panel,** the owner's pick (mockup
  A): its parchment, frames, bars, buttons and words from the game's file.
- **No Sell on the card,** as in the original (its slot there was
  Upgrade): selling is the bulldozer's, in the pointer's menu, which asks
  first as before. Ours had added Sell to the card.
- **Upgrade on a touch screen:** the first tap shows the bubble with the
  next building and its level or price (a mouse sees it by hovering), the
  second upgrades. The original upgraded at once, its price shown only
  on hover.
- **Hurry up opens the game's hurry window** (Ask for help, or Buy for 2
  cash), as the original's; ours had both buttons on the card itself.
- **The time bar also shows training and building,** with the time left
  under it: the original showed those only on the map.
- **A wonder's tip has its numbers filled in** ("increases the 175
  population limit by 20"): the original's card left the blanks showing,
  its shop filled them.
- **A tap on a unit inside lets that one out,** as the original's
  portraits; the bar's single Let out button went with the old card.

## 16 October 2026: gifts

- **Gifts sits first in the Neighbours window,** as the original's Send
  gift sat on a neighbour's portrait; the window is the classic page's,
  in the panel.
- **One Gifts row, not Send gift on each neighbour:** the window lets
  the player pick the friend, as the classic page's does.
- **The site's bar (Empires, Friends, Log out) isn't in the new client
  yet:** where it goes on the owner's layout is theirs to say. (Since: a
  Menu, "the site's links in the new client" above.)

## 16 October 2026: the troll town

- **Towns has its own button,** on the rail from level 20 (on a phone,
  a row in World): the original's globe sat in its games menu, which our
  rail split into Quests and Battle.
- **Travelling opens the other town as a new page** (`?town=1`), the way
  an island trip does here; the original swapped the town in place. The
  page's address keeps the town, so reloading stays there.
- **The other town shows its name and race only,** not its level or
  resources: the original's window showed the two pictures alone.

## 16 October 2026: a goal's window

- **The goal card opens its goal's window,** as the original's goal
  badges did; until now it opened the list. The list is a tap further:
  the window's Goals button, in the place of the original's switched-off
  "pay to skip".
- **Opening a goal's window doesn't open the shop.** The original opened
  its build menu too for goals 1 to 10; here the shop would cover the
  window, so HELP! points at the Build menu instead.

## 16 October 2026: collection pieces

- **A piece is the player's at once,** as the wood and gold from a
  harvest already are here; the original dropped it on the ground to be
  tapped (and picked it up by itself when six things lay about).
- **A message names the piece and its collection** (the game's names),
  an extra: the original showed the name only with the mouse on the
  dropped piece, and there's no collections window here yet to see it in.

## 16 October 2026: survival

- **Each arena's prizes are listed on its card,** not only while the
  mouse is over it, so they read on a phone too (an extra).
- **Speed works in the arena** (an extra), and the time held is the
  game's own, so playing faster changes nothing but the wait: the waves
  come faster too, and pausing stops the clock, as in the original.
- **Every enemy keeps at the relic.** In the original, one could turn on
  whoever hit it, but its next thought sent it straight back to the
  relic, so in play they never left it.
- **Losing count of summoned enemies:** the original counted every enemy
  that fell, summoned ones too, towards the next wave; here only those
  the arena sent count.

## 16 October 2026: friends' help at a building

- **Ask friends sits on the card,** beside finishing the work for cash.
  The original showed both in a small hurry window; our card already
  offers the cash one directly, so the ask joined it.
- **A friend's picture is their initial on a colour,** as in the
  neighbours' list: the site keeps no pictures of players (the original
  showed their Facebook photo).

## 16 October 2026: the market

- **In the panel, not a window in the middle.** The original's market
  was a window over the town; ours opens in the panel like every other
  building's window (the menus' layout the owner picked), with the
  game's own trade cards and words inside.
- **The warning names the right good.** The game's line for selling
  more than the town has always said "wood" (the text had no place for
  the good); ours says food or stone when it's those.
- **Buying without the gold opens the bank,** with "Not enough gold: it
  takes ...", as every purchase here does; the original opened its own
  gold window.
- **A day's trades can start again while the window is open,** if 20
  hours pass since the last trade: the server already counts that way;
  the original waited for the next load.

## 16 October 2026: naming the empire

- **The way in is the level at the top.** The Flash client's top bar
  showed the town's name and opened the window when tapped; our top bar
  (the owner's pick) has no room for the name, so the level, whose tip
  names the town, opens it.
- **Save works.** In the original only Enter saved (the button's action
  was removed in that build); here both do.
- **30 letters at most,** so the name fits where it shows.

## 16 October 2026: spying

- **The continents keep counting up from 1** (the owner's call): the
  original counted down from 50 to 1, its "King of the World" at 1. So
  the map's first-time help, which says "Try to make it to Island 1",
  is left out.
- **The eagle sets off from the top-left corner,** with no corner to
  pick, as the original's spy start showed none.
- **Spying is offered from the world map only,** as in the original (the
  neighbour bar had Attack, not Spy); home after it opens the map at the
  continent spied on, as the Flash client went back to it.
- **Attacks on players of the same level, or higher, count when left
  early too,** as the original counted them; "attack a player" still
  needs the battle fought to the end.

## 15 October 2026: the world map

- **Each island shows its owner's name and level** under it, not only in
  its menu as in the original, so the map reads on a phone too (an
  extra).
- **The map is a panel beside the town,** like the quests' map, not a
  screen over everything; its pieces are the game's own.
- **The island menu explains itself in our words** ("Already attacked:
  wait 4 hours...", "You need an army..."); the original's own labels
  for these were drawn into its art, not in the game's texts.
- **Attack is the menu's link to the battle page,** so the attack is
  counted when the battle opens, as from Neighbours.
- **Islands and profiles show the player's username,** not the town's
  name ("My Empire" for nearly everyone): the original showed the
  Facebook name, and the username is ours.

## 15 October 2026: the defence plan and the battle results

- **The plan is a tab of the Army window** ("My Defensive Strategy"), as
  the Flash client's options window had the army and the plans side by
  side.
- **A defender's report shows no units lost for good,** since this
  server never takes them (see 15 October), even though the report the
  attacker's game sent counts some as lost.
- **"Attack a neighbour" counts any neighbour that's a player or one of
  the villages that ship with the game,** not only friends from the
  Friends page: the client can't tell those apart, and the original's
  "friends" were simply the people in the neighbour bar.
- **The attacker's username goes in the defender's history,** not
  "Emperor", so the defender knows who it was.

## 15 October 2026: attacking players in the new client

- **Attack is in the Neighbours window, from level 6.** The original's
  neighbour bar offered Attack at any level, but its Battle button
  stays locked until 6; the new client keeps both to 6.
- **Every attack counts, wherever it starts.** The original's neighbour
  bar didn't take one off its counter until the town reloaded; here the
  count is read fresh before each attack.
- **The defender's race comes from their saved town,** not the
  original's guess of "human" for neighbours, so a troll town keeps its
  trolls in the battle.
- **The report is sent as the results open,** not when the player
  presses OK, so nothing is lost if the page closes there (as the
  islands do).
- **Bought attack packs aren't offered:** the server has never sold
  them, so nothing opens that window.

## 15 October 2026: placing on a phone

- **A tap shows where it would go; a tap on it puts it there.** The Flash
  client never ran on phones: a mouse showed the building under the
  pointer before a click bought it. On a phone the first tap now does
  what the pointer did, and the prompt says "then tap it again". Moving a
  building works the same. A mouse still buys with one click.

## 15 October 2026: the level-up window

- **One button, OK.** The original's window had Share (posting to
  Facebook) and Skip, and both only closed it here; Facebook is gone.
- **The prizes are paid as the levels are reached,** then the windows
  follow one by one; the original paid each as its window opened. The
  totals and the save are the same.

## 15 October 2026: hovering and the collecting bar

- **The popup over what the mouse is on is drawn over the town.** The Flash
  client drew it on the ground, under the buildings, so a building's front
  could hide its own name and bar. Same for the collecting bar.
- **Fading what stands in front isn't built.** When the mouse is where
  several pictures overlap, the original lights one of them (not always
  the one a click picks) and fades the others; we light the one a tap
  would pick and fade nothing.
- **The bulldozer's hover shows the popup too,** as the original's does
  (its highlight is the same one), with the ground outlined in white.

## 15 October 2026: attacking players, the server's checks

- **A fourth attack in 6 hours is recorded but pays nothing,** rather
  than being refused: the Flash client's own checks happen in places the
  server can't see (the neighbour bar and Revenge don't count), so a
  refusal could break an attack the classic game allowed.
- **The defender still loses nothing** when attacked (no units, no
  gold), as `pvp.py` already chose; what Social Point's server did isn't
  known. They earn a tenth of each attacker their town killed, as before,
  now in the town that was attacked.
- **Honour comes from the armies, not the report,** so an empty report
  earns 1, the least any battle gives.

## 15 October 2026: the special units' counted beats

- **As the original played, slips included, where a player would have
  seen them:** Godzilla's small stamp throws every time (its code meant
  1 time in 10).
- **One slip not copied:** in the original, the Lythos Titan stopped
  making specials for the rest of a battle if it rolled its minions while
  they were still out. Here it rolls again next time.
- **The Tiny Water God's grab holds its victims for a while** (a web),
  rather than leaving them helpless and unseen on the field for good, as
  a slip in the original did.
- **Two more slips not copied:** the Evil Scorpion's plain hits on a
  building stopped the original's count (they hurt the building here),
  and the Elf Priest handed its converts back to the computer's side even
  when it was the player's.
- **Not built yet, so not decided yet:** Tornado Heaven, which in the
  original hit a thrown unit about 30 times while it flew. This and the
  other missing parts are listed per unit in
  `client/src/rules/specials.json` ("beats").
- **"Up close" is measured as the original measures it,** by the larger
  of the two tile gaps (a diagonal 2 tiles off counts as 2).
- **Hits the original repeated on a unit in the air are folded into
  one:** the original moved a thrown unit only when it landed, so a
  quick series of strikes kept finding it; ours moves it at once. Where
  that mattered, the readers wrote the total as one hit (the Eagle
  Rider's wing, the Red Bull's smash).
- **Burning hurts once a second,** as the original's "5 a second for 5
  seconds" reads.
## 15 October 2026: construction

- **Units bought from the shop stand in scaffolding too,** the 1x1 one, for
  the same 10 seconds. The rule book said buildings; the Flash client's
  code marks anything bought (a unit placed from storage comes as it is).
  Meanwhile the unit can't be sent anywhere: nothing in the original's
  code stops one walking off in its scaffolding, which we took for an
  accident.
- **The bar is drawn over the scaffolding,** at the same spot. The original
  drew it on the ground, under the building, where a scaffold's front
  posts can hide the percentage.
- **The scaffolding sheets keep every other frame** (15 a second instead of
  the game's 30), about a megabyte for all six, each fetched only when
  something of its kind is built. The troll town's scaffolds wait for the
  troll town.

## 15 October 2026: the nests' window

- **The nest's window opens in the panel,** like every window in the new
  client (the layout the owner picked), with the original window's parts
  stacked down it rather than its wide parchment popup.
- **Hire friends lists the friends here,** as the classic page's Ask
  friends window does; the original sent a Facebook request.
- **Friends' help is a short "Congratulations!!" with OK,** not the
  original's list of the friends' pictures.
- **The monster nest's window has no line under its button.** The
  original never filled it in for monsters (only the dragons have "Press
  take care every 6 hours...").
- **The step pictures live in the client** (1.7 MB, ten strips, each
  loaded only when its nest is opened), so they don't wait for an upload
  to the bucket.
## 15 October 2026: progress as the original keeps it

- **No more opening buildings early.** The original has a price for it
  but never wired the shop's "Level N" tag to it, so players couldn't; ours
  offered Unlock on every locked card. Unlocks already in a save still
  count.
- **Reaching level 35 stops the goals** and gives a free Wizardry Academy,
  with a short message of ours ("Your goals are done!...") where the
  original showed its notice about the spell book. **The spell box** that
  takes the goals' place from level 35 is still missing (it's missing on
  loading too).
- **Goal doings count only while a goal of their kind is open,** the
  working-time goals keep the last time chosen, and goal 18 counts the
  nearest 20 units within a 3-tile circle, as in the original. Island goals
  still read the stars from the save (a call kept from 15 October).

## 15 October 2026: units walk the whole map, trees grow in the wild

- **Units walk anywhere on the map but under buildings, as in the
  original.** This client kept them on the bought land; the map of the
  original showed its paths take the wild ring and land not yet bought
  too. It reverses "the player's own units still go only on their land"
  (wild animals, 15 October) and makes "A unit off the bought land may
  cross land that isn't bought to get back" (villagers getting stuck)
  simply true of every unit. Tapping land for sale with a unit selected
  sends it there, as in the original; without one, the land is offered.
- **Trees, rocks and animals grow in the wild ring and on land not yet
  bought, never aimed at the player's own,** and after the camp is up.
  Villagers walk out to them. A town's own land gets no new trees: as in
  the original.

## 15 October 2026: town rules from the map of the original

- **Moving a building now lets its units out, as in the Flash client.**
  This reverses "Moving a building keeps its units inside", further down:
  the map of the original showed it changes the save (their work stops),
  and PARITY.md asked for the original's rule.
- **A harbour still waiting for its crew isn't staffed by the client.**
  The original sends 20 free helpers to one; our server opens the harbour
  and the zeppelin tower on the next load without a crew list (social.py
  keeps staff only for the six that fill up again), so none ever waits.
- **The Nursery's own work is still missing** (with two of a kind inside,
  a copy comes out when it's collected). It wasn't on the parity list; it
  stays with the classic game for now.

## 15 October 2026: Arthur's lessons in the new client

- **Skipping the lessons gives no nest and no draggy**, as in the
  original, where they came only at the end. The question at the bottom
  says so before the player chooses.
- **Our own words in the second half.** The original's goals part (the
  farm, the villager into it, three trees) showed only an arrow; Arthur
  says a line at each step here, so a player knows what's wanted.
- **The wood is the player's as the tree falls**, so the step "pick up
  the wood" passes by itself: the new client has no wood token to tap.
- **Buildings go where they fit.** The original asked for the house and
  the farm on set tiles; if something stands there (a villager, say), the
  arrow shows the nearest free spot instead.
- **Nothing is frozen.** The original stopped other units during the
  lessons; here the town goes on as usual, and the camera follows the
  arrow (again if what it points at walks under Arthur).
- **The goals window is closed by the player** before the next step, with
  the arrow on its close button, so they get to read it.
- **The nest's gift steps have no wait.** The server now takes the seven
  free steps of the first egg without starting the care timer, as the
  original's gift did.
- **A reload carries on** from the start of the lesson it was in; the
  browser remembers "under way at step 15", because 15 alone is also what
  skipping sends.
- **Quiet while learning:** the camps' story window and the first
  villager's welcome wait until the lessons are over. The original's "new
  town" window is left out: the question at the bottom does its job.
## 15 October 2026: the map of the original

- **The notes name the original's classes and files** (and its server
  commands and config keys), so a reader can find the code again on their
  own computer. Nothing else of it: no code, no line-by-line translation,
  no long quotes of the game's text.
- **A rule only counts as a difference once a second reader has checked
  it.** Of 113 claimed, 110 held and are marked "(checked twice)"; the 3
  that didn't were corrected in place, not dropped.
- **"Already the same" in PARITY.md was wrong about opening buildings
  early:** it's switched off in the original. Corrected there, and added
  to the list of rules to fix with the others the map found.
- **The rules that change the save went to PARITY.md;** those that only
  look or feel different stay in the rule books for their slices.

## 15 October 2026: the pointer's tools

- **Collect all stays,** beside the original's glove: one press collects
  everything ready. The glove (Fast collect, in the pointer's menu) works
  as the original's, collecting what it's swept over.
- **On a phone the glove sweeps with a finger:** dragging collects what it
  passes instead of moving the map. The original only ran on computers.
- **The glove stays on until it's put down** (Cancel, Escape or the square
  tool). In the original, the first press on the map made it look put
  down while it went on collecting.
- **Escape puts a tool down,** as it does the square tool.

## 15 October 2026: villagers getting stuck

- **A unit off the bought land may cross land that isn't bought to get
  back.** Ours otherwise keep units on the land. The Flash client's path
  finder doesn't seem to look at the land at all (from reading its code),
  so its units could walk back from a fight at a camp.
- **A unit stopped short by something built in its way tries once more**
  from where it stopped, instead of working from there (the original
  checked it was close enough first).
- **The tidy-up keeps units on the land, and no longer leaves one standing
  on a gate,** where it couldn't move while the gate was shut.
- **Left as in the original:** trees growing back can still surround a
  villager (it can chop its way out), and a unit let out of a building or
  trained may still be put in a closed-off gap.

## 15 October 2026: selecting several units

- **A group sent to the ground only gets tiles it can walk to.** The
  original handed out any tile with nothing on it, so a unit could be
  given one off the bought land and stay where it was.
- **A unit choosing where to stand by a tree, a building or an animal skips
  tiles other units are already walking to,** so villagers sent together
  (or one after another) each get a tile of their own instead of stacking
  on one.
- **Escape puts the square tool down,** as it closes everything else here.
  The original had no Escape for it.
- **A portrait under the mouse glows,** but its unit on the map doesn't
  light up as in the original (there's no hover highlight on the map yet).

## 15 October 2026: Beta 2 checked against the original, the town and the islands

- **Island goals count the stars the save keeps.** The original counted
  only wins made in the same session; here the island and the town are
  separate pages, so that would never count. A player who already won an
  island gets its goal at once.
- **Kept ours: nothing counts after an island is decided.** In the
  original, deaths and pay went on being counted in the few seconds
  before the results, and on the hardcore, god and Hero islands each later
  fall paid the win bonus again (a bug).
- **Kept ours: the Arctic Isle counts its lent units rightly.** The
  original miscounted the lent Wizard and knights, and could call the
  battle lost too early.
- **Kept ours: units of any race on the border walk home** when a camp
  clears it. The original sold them (a Stone Golem, a Yeti, a ship...).
- **Kept ours: a unit sent where it can't reach is freed.** The original
  left it ignoring enemies until the next order.
- **Not yet: neutral things as enemies on some islands.** The original's
  rule would send units to chop trees and cows; it waits for a look in the
  Flash game (PARITY.md, Beta 2).
- **The browser tests hold back the siege a town may meet as it opens**
  (`seCalm`, set only by `e2e/lib.mjs`): it locked tests' towns at random.

## 15 October 2026: Beta 2 checked against the original, spells and special moves

- **The Ether Shield protects the square it shows.** In the original a
  slip in its code made it protect one size bigger than its marker at
  ranks 1 and 2, and nothing at all at rank 3. Ours protects the marker's
  5, 7 or 9 tiles, as the spell's picture promises.
- **Fire Havoc falls inside its marker.** In the original it fell two
  tiles up and to the left of it (the same slip: half the area taken off
  twice), sometimes on the player's own units.
- **A LIMIT clears the buttons' cooldown, as in the original.** It reads
  like a side effect of the original's code rather than a design, but
  players met it, so it stays.

## 15 October 2026: the welcome-back chest, in both games

- **Your call: the chest stays in both games.** The classic game has
  offered it since Phase 2 (we switched it on in our copy of the Flash
  client); the new client had removed it because the original had it off.
  It's back in the new client, so a new empire gets it whichever it plays.
- **As the classic game does it:** from level 4, on the empire's first
  three days, three chests to pick on the 2nd and 3rd day; on the first
  day (or once the 2nd day's is opened) the window says what tomorrow's
  holds. Our earlier version had no window on the first day and one chest
  instead of three.
- **Its button is the game's own "Reward" box** (exported from the Flash
  file), where Monday's chest uses the game bar's gift box.
- **The daily bonus is decided as the town opens,** as in the original:
  reaching level 5 mid-visit shows it on the next. The chest does show on
  reaching level 4, as the original's did.

## 15 October 2026: what's selected is marked

- **The glow is gone:** a selected thing is marked only as in the Flash
  client, a golden ring or outline under it and its life bar over it (the
  owner asked for the original's look). This reverses "Selected units
  glow", further down.

## 15 October 2026: Beta 2, the harbour, the zeppelin and pausing

- **The new client gives the harbour and the zeppelin tower,** as the
  Flash client does when the town opens, rather than the server. So a
  town played only here gets them too.
- **They're placed where they fit whole.** The original checked a 3 by 3
  space for these 4 by 4 buildings, so they could overlap something.
- **"Dock operative!" is a line at the top,** not a window with a
  picture, so it doesn't stand in front of the camp's window as the town
  opens.
- **A monk's turning lasts the fight at home.** When a fight in the town
  ends, a unit of the player's still turned is the player's again, and a
  turned enemy that isn't in the save (a raider) goes with the fight. The
  original kept them turned until the page was opened again.
- **Pausing pauses whatever is open.** The original didn't pause on
  losing focus while one of its windows was open; ours don't stop the
  town beside them, so the game pauses anyway.

## 15 October 2026: Beta 2, the graveyards

- **A list, not pages of six.** The Graveyard's units and the heroes show
  as rows in our side window, like every other window here, rather than
  six (or four) at a time with arrows.
- **In the shop's order.** The original listed the fallen in no set
  order; ours follow the shop.
- **The potion pack is 100 cash for one potion,** the price this server
  already used (from the project we forked). Social Point's real price
  isn't known.
- **Our own words when there isn't the cash for potions:** the game's
  text for it is missing from its files.
- **The original's quirks kept:** a unit brought back for gold costs its
  whole price in food too; a hero comes back, or is bought at the altar,
  without a check on room for people, and its experience comes again.
- **The Altar of Heroes needs the altar:** its window opens from the
  altar's card, so a hero always stands beside it (the original could
  also send one to storage).

## 15 October 2026: Beta 2, scripted camps (part 3)

- **A festival's steps show in order:** two keys taken show the first two
  steps, whichever keys they were. The original showed the step of each
  key taken (the second and third, say).
- **An opened festival goes, like any chest.** The original left it
  standing, still, until the town was opened again.
- **A troll town isn't given the fireworks camp's human helpers** (they
  would stand as enemies after a reload). Its prize, the Dragon Statue,
  still goes to storage, as in the original.
- **No camera flights:** when the dragon or Neptune gets away, or a door
  opens, the camera stays where the player put it.

## 15 October 2026: the server's message as the town opens

- **It shows in the bar at the bottom, with OK,** where the new client asks
  everything else, rather than in a window of the original's own look.
- **It comes before the carts and Arthur's lessons,** one after another,
  so one doesn't hide the other.

## 15 October 2026: Beta 2, scripted camps (part 2)

- **A camp's helpers stand by the town hall.** The original put them in
  the map's top-left corner (its search for a spot came back empty), from
  where they walked to the town hall.
- **A camp's progress is saved before it ends.** Three camps (the
  Atlantis treasure, the portals, the wizards) saved their last key after
  ending in the original; the server now ignores that too (part 1).
- **No messenger speech or camera flight** when a camp's window closes;
  the original flew the camera to a helper who said a line, or to the
  chest.
- **Kept from the original:** each time the town opens, a newer camp's
  corners are cleared and put back, its guards and boss whole again.

## 15 October 2026: Beta 2, scripted camps (part 1)

- **Camp 13 reloaded in its last stage keeps the chest shut** until the
  wave of skeletons has fallen. The original opened it at once on a
  reload, wave or not.
- **The camera doesn't fly to the chest** when the camp's window closes,
  as the original's did; the chest lights up when its turn comes.
- **A camp found in a muddle** (its chest gone with keys left) is put up
  afresh. The original cleared the border and ended it.
- **Left out, as in the original:** camp 7's food prize (always 0) and
  camp 13's two prize skeletons (never given).

## 15 October 2026: Beta 2, the rarer special moves

- **Ghost copies aren't drawn:** the Red Hot dragon's and the Ether
  Messiah's copies strike where the original's flew, but no see-through
  dragon flies there.
- **The Ether Messiah's copies do their slash as six small hits** (5
  each, once a second), as close as we could read the original's.
- **Who can be cursed or turned goes by the unit's kind:** under 500 life
  in the config, as the original decided when the unit was made.
- **The cursed werewolf pays nothing and isn't counted,** like a summoned
  unit; the unit it replaced counts as fallen.

## 15 October 2026: Beta 2, battle music and the alert

- **The "under attack" alert's words are ours** ("Your town is under
  attack!"): the original's were drawn into its picture. Its button keeps
  the game's own word, Help.

## 15 October 2026: the keyboard

- **The arrow keys move the map; WASD doesn't any more.** Both were our
  extras clashing (S, A and W also open Storage, Army and the World map);
  the original moved the map with the arrow keys only, and its letters were
  developer keys.
- **Space turns a building while it's placed or moved,** as in the
  original; elsewhere Space does nothing yet (the original's square tool
  for picking several units comes with "Selecting several units").

## 15 October 2026: tidying a town as it opens

- **Paths and other terrain take no tile** when tidying, as when placing
  here, so nothing built over a path is put away.
- **A building's footprint is the same whichever way it faces,** as when
  placing here; the original turned it for this check only.
- **The villager for a town with none** comes once Arthur's lessons are
  taken or skipped (the original waited for its tutorial to end).
- **The browser tests start each town with a villager** far off in the
  wild corner, so none appears near the middle where tests tap; one test
  checks the villager comes.

## 15 October 2026: Beta 2, the Rockdriller and the dragons

- **Kept from the original:** the Rockdriller goes back to 25,000 life when
  it gives up, whatever the stars (at 2 and 3 stars that's half its life).
- **The Crimson Scale's bombing runs follow the path finder,** so they're
  straight lines only where the arena is open, as in the original.
- **Its eggs hatch where they land without a flight on screen;** the
  original drew the egg flying.
- **The Dangerous Isle's sea isn't turned black.** The original darkened
  the background there; here the island looks like the others.
- **Each hit on the Rockdriller counts towards its grudge,** and the
  grudge list forgets the fallen at once (the original kept dead
  attackers on the list unless they were at the top).

## 15 October 2026: Beta 2, the Yeti and the Golem

- **The Stone Golem's life at levels 15 to 19 stays the original's 1,900**
  (3,800 at 2 and 3 stars), though it was surely meant to be 19,000. That's
  how those levels played it.
- **A lit key is collected the moment it's tapped.** The original filled
  a short bar first (two thirds of a second).
- **The last key's penguins count like the others:** they keep the battle
  going and aren't lost. The original forgot them, so it could call the
  battle lost while they still stood. Penguins that fall are never taken
  from the player's own.
- **The bosses think like the other fighters.** The original gave them a
  mind of their own that differs in small ways: it picked a new target a
  little later, and looked around only every two seconds.
- **The yeti's and golem's moves are close, not exact:** the rain of
  stones falls around its target (the original's fell in a square ahead
  of the boss), and the small yetis appear around it (the original's at
  four corners 3 tiles off).

## 15 October 2026: Beta 2, Hero Isle

- **Kept from the original:** an enemy that stands in none of the
  island's seven parts (the nine by the landing, and every copy at 2 and 3
  stars) counts against the first part, so its door can open before its
  own heroes are all dead.
- **Monks now turn units on every island** (4 each, 24 seconds apart, none
  with 500 life or more, no boss): an enemy turned counts as beaten and
  pays; one of the player's turned counts as lost. At home they don't
  turn anyone yet.
- **An enemy a monk turned that then falls isn't reported as the
  player's loss.** The original reported it, so the server took one of the
  player's own units of that kind (their own Warrior Princess, say).
- **An enemy counts towards the win once,** even if monks turn it back
  and forth. The original could count it twice and pay the win's bonus
  twice.

## 15 October 2026: Beta 2, troll camps

- **Ten of the thirty camps are built in the new client:** those the
  original lays out by its own code. The other twenty are scripted
  stories (with their own steps and bosses); while one is due, the new
  client leaves it to the classic game, which puts it up in the same
  empire. If the classic game has put one up, the new client leaves its
  chest alone too: those chests open by their story, not when the
  enemies are gone.
- **The server ignores a raid's progress sent before the raid has
  started.** Three scripted camps (the Atlantis treasure, the demon
  portals, the corrupted wizards) send their last progress just after
  their chest; kept, it made the next camp finish by itself on a reload,
  for free. This fixes it for the classic game too.
- **A chest at level 26 pays like level 27** (750 gold, 100 experience).
  The original's table skipped level 26, so its chest paid nothing.
- **Kept from the original:** a camp still standing is put up afresh,
  somewhere else, the first time the game opens in a session (its window
  shows again; a "session" here is a browser tab), not on coming home
  from an island or a visit (corrected after the Beta 2 check); the
  border is cleared for it, trees included; every enemy unit on the map
  must be beaten before the chest opens, the border's trolls included.
- **A fight with a camp starts when units are sent at it.** In the
  original, camp and border trolls also attacked anything that strayed
  within 10 tiles; here walking near them doesn't start a fight.
- **Each enemy unit killed at home pays 5 gold**, camp and border trolls
  too, kept by the server (the original showed it and never saved it), on
  top of the experience the server already gave for them.
- **A fight with no raid ends after 5 seconds without fighting;** enemies
  that chased the player's units stay where they stopped until the next
  visit, when they're back where the save has them (as in the original).

## 15 October 2026: what farms and ranches show

- **Only buildings laid out like a farm or a ranch** pick their picture by
  what's going on. The original does it for every ranch, but the Training
  Stables' picture is a long animation of its own (318 pictures), and
  stopping it on one would show nonsense; it plays as it is.
- **A farm with nobody named inside** (an old save) shows the man at work.

## 15 October 2026: wild animals

- **Caught animals walk in from the wild.** The original's paths go
  anywhere but through buildings, so an animal caught out in the wild walks
  to its ranch; the player's own units still go only on their land, as
  decided when units first walked here.
- **A wild animal's card says how it's caught** ("bring one of your units
  near"); the original said nothing.
- **Tapping a wild animal with a unit selected** sends the unit beside it
  (as near as it can get on the player's land), so it catches it; the
  original sent it to the animal's own tile.
- **The server starts the day's animal count again each day.** It never
  did, so a town got its animals once and never again.
- **"Captured!" is a little bigger** than the original's, to be read on the
  map at our zoom (64 pixels wide).
- **The browser tests start each town with its wild animals** in the
  corner, as with trees and rocks, so none walk about in a test's way.

## 15 October 2026: trees and rocks grow back

- **As the original, quirks too:** the fourth kind of stone and of gold
  rock isn't counted, so a town with many of them still gets more; a clump
  near a block's edge can spill onto land not bought yet.
- **Towns played only in the new client get their forest on the next
  open,** about 270 trees and a few dozen rocks for a new town, all at
  once, as the Flash client did on a town's first opening.
- **The browser tests start each town with enough trees and rocks,** in
  the wild corners at the top, so none grow where a test taps; one test
  (`nature.mjs`) lets them grow.

## 15 October 2026: the rules the original plays by

The parity check found rules the new client got wrong; these are fixed.
Calls made on the way:

- **Your calls:** the troll town and the market come into Beta 1; the
  Daily News window stays out (it showed Social Point's news and offers).
- **No welcome-back chest.** The Flash client has one, but it is switched
  off inside the game as it was built, by a setting nothing turns on, so
  players never saw it. The new client had offered it, giving prizes the
  game didn't: removed. (The server still knows the chest's command.) *Reversed 15 October 2026:* our classic game has it switched on, so
  the owner chose to keep it in both (above).
- **No skipping goals for cash,** for the same reason: the original's Pay
  button was switched off.
- **The Sacrifice Altar lets nobody in** from the new client for now,
  rather than taking a villager in to work it as a mine. It stays a
  classic-game building until its window is built.
- **A ranch's used-up animal** shows as "−1 Sheep" rising with the
  harvest, until the game's flying-sheep animation is exported.
- **Visits count for the goals back home** through the browser tab's own
  storage, since a visit is a page of its own here; it resets when the tab
  closes, much as the original's counts reset when the game reloaded.
- **Messages go below the top bar while visiting** on a computer, so they
  don't cover the neighbour's name and the help rays.
- **Villagers by town hall,** calls on the way: a tree tapped when the
  villager's line is full is selected, as in the original, and a message
  says how many it has lined up (the original said nothing); the selected
  villager's card says how many it can line up (the original showed it only
  in the barracks' unit details); a villager whose next tree another
  villager finished while it walked goes on to the one after, rather than
  standing still; tapping the tree a villager is already at doesn't start
  its work over; if a town somehow has two town halls, the better counts.
- **Kept as they were, written down now:** a farm harvested without enough
  wood is kept and says so (the original destroyed it); the bonus for extra
  workers uses the workers inside now (the original took the count at a
  building's first collect after the game loaded, and kept it until a
  reload, a quirk not copied).

## 15 October 2026: Beta 2, defending the town (raids)

- **Raiders pay what they showed.** The original showed 5 gold and some
  experience for each raider killed at home, but never told the server,
  so it was lost on the next visit. Now the server pays it when it hears
  the `kill` (the Flash client sends it too, so both clients get it), up
  to 300 raiders a day so it can't be farmed without end.
- **Building waits while raiders are in town.** The original let the
  player keep building during a raid; here the town becomes a
  battlefield until it's over. The stampede and the army never retreat
  (as in the original), so they have to be beaten.
- **Bandits appear when they attack.** In the original they stood at the
  map's edge from the moment the town opened, fighting anything that
  came within reach, and set off after 7 minutes; here they arrive at the
  edge then. They're rarely seen out there either way.
- **Kept from the original:** the village siege (levels 25 to 29) comes
  in the player's own race (humans besiege a human town); the stampede
  and the army never retreat; nothing about raids or burning is saved.
- **Retreating raiders leave from beside their edge tile,** not only
  from the exact tile, so they don't queue up there one by one.
- **Select all leaves villagers out** (they have an attack, but they're
  workers, and they should be able to repair).
- **No clickable gold and experience tokens:** what a raider pays rises
  from it and is counted at once.

## 15 October 2026: Beta 2, special moves

- **Each move is one of a few kinds** (a volley, a storm of hits, a
  whirlwind, a blast, a line, a hit, healing, eggs and minions,
  swallowing, freezing, poison, growing, a war cry, the three LIMITs),
  with its own numbers from our notes on the original
  (`rules/specials-table.json`). Most moves fit one exactly; some were
  simplified to the nearest kind: a move that hits and also burns or
  freezes keeps the hit, a burn ticks every 3 seconds like poison, a
  square area is a circle of the same reach, a volley at several targets
  goes at one, and moves that repeat "N times per loop" are timed by our
  best reading of the animation. The 15 rarest buttons (shape-shifting,
  shields, levitation, ghost copies, invisibility and the like) don't
  show yet.
- **The moves show the unit's own special animation.** The particles some
  moves add on top (fireballs, rays) aren't drawn yet; shots and beams use
  the game's projectiles.
- **Minions and area moves follow the caster's side.** In the original,
  minions always joined the player and units' area moves only ever hit
  the computer's side, which only went wrong when an enemy used them;
  here an enemy's minions fight for the enemy.
- **Enemy heroes use their moves too** (the ones that come by
  themselves); buttons are the player's alone, as in the original.
- **The buttons are a bar at the bottom** for the one special unit
  selected, with the seconds left on each, instead of the original's
  portrait panel.

## 15 October 2026: Beta 2, spells

Where the original had a bug, the spell does what it was plainly meant to:

- **Fire Havoc falls where the marker is.** The original's random square
  sat two tiles up and left of the marker (it took half the area off
  twice), and its aimed fireballs looked a tile off too.
- **Ether Shield covers the marker's square at every rank.** The original
  read the wrong area, so rank 1 covered 7 x 7, rank 2 covered 9 x 9 and
  rank 3 covered nothing at all.
- **2x Range works on units, with its timer.** The original tried towers
  too, stopped with an error at the first one, and left the units before
  it with doubled range for good.
- **Summoned units' life is their own.** The original wrote the spell's
  life into the item's shared data, which would also have changed your
  own Bahamut dragons of that kind.

And where it wasn't a bug, the original stands:

- **Poison doesn't spread,** as in the original (its spreading code never
  worked, so players never saw it), though the code meant it to at ranks
  2 and 3.
- **A freeze or knock-down lasts until the later of the two ends;** the
  original freed a unit when the first one ended. The original's 10-point
  hit when a freeze ended on a tile your unit shared is left out.
- **No "spell cast" banner:** the game's banner has one spell's name
  painted into it ("Age of Colossus"), so it can't show the others. The
  spell's name and its mana float up from the tile instead, as they also
  do in the original.
- **The spell book's spells are in one row** (all you know, up to 15)
  instead of the original's fan of three with arrows; it's quicker, and
  fits a phone.
- **Extras:** Escape cancels aiming; on a touch screen the first tap shows
  the marker and a second casts (the original needed a mouse); the
  Academy's window shows how many casts are left to the next rank.
- **The island's ground no longer shows a thin blue line** where its
  blocks meet: each block is drawn a few pixels bigger from its middle.

## 15 October 2026: the selected unit's pointers

- **On a computer, the original's pointers:** with a unit selected, the
  mouse pointer becomes the game's axe over a tree, pickaxe over a rock,
  and red arrow over a building it can go into, as in the Flash client.
- **On a phone (your pick):** there's no pointer, so the same picture pops
  up for a second over the tree, rock or building the unit was sent to.
  The other idea, an axe over every tree as soon as a villager is
  selected, would clutter a big town.

## 15 October 2026: Beta 2, the island map

- **The Quests window is the game's own island map,** in the panel on the
  right (a sheet on phones), scrolling sideways through its seven pages,
  rather than a list. On a wide screen this one panel is wider than the
  others (a whole page of the map, up to 740 pixels), so the islands'
  names can be read; on a phone a page is 560 pixels wide and scrolls
  within the sheet. It opens on the furthest island reached.
- **Tapping a locked or resting island says why** under the map (the
  original showed an alert window).
- **The team picker is part of the start window,** not a window of its
  own: the 20 places, then your units to tap; the god islands' rule and
  the "fewer than 20?" question are said in the window.

## 15 October 2026: Beta 2, battles and the first islands

- **Quests are played in the new client** from the Quests button: the
  troll islands, the civilization islands, and the hardcore and god
  islands. The boss islands and the Hero Isle (whose doors open as you
  clear each part) say "Played in the classic game for now", with a link,
  until their slices.
- **Extras, which change neither the rules nor the look:** a Speed button
  (1x, 2x, 3x), Select all (or Space) since the original's box tool needs
  a mouse, Shift to add a unit to the selection, and Escape to let go.
  Life bars also show for 3 seconds after a hit, not only on the selected
  or hovered unit, so you can see who's hurt.
- **The report is sent when the results show,** not when you press a
  button on them, so closing the page then loses nothing. The original
  waited for "Share" or "Skip".
- **The island waits behind the start window,** as in the original; the
  window shows the army sailing (with its pictures) and the game's own
  stars.
- **Same seed, same battle:** chance in battles comes from one function
  that tests can seed (the page still plays at random), and the battle's
  timers count its frames, so the Speed button speeds everything. Part of
  the plan for the server checking battles one day (CLIENT.md).
- **Quirks of the original kept:** the chest's prize isn't cut by the
  island's gold cap (it's paid outside a kill); a unit with no attack that
  falls isn't counted; walls give 1 experience.

## 15 October 2026: Beta 2, the last sprite sheets

- **The biggest pictures are stored at half size** (a quarter for the
  largest), and drawn back at full size. A picture bigger than 4,096
  pixels can't be loaded on most phones; at the game's usual zoom the
  difference hardly shows.
- **A budget of 4 sheet pages per item.** The chained water god (a giant
  animated decoration) would have needed 48 pages, more memory than a
  phone's graphics chip has. It is now stored at a quarter size and its
  animation shows each picture for 2 frames instead of 1 (15 a second
  instead of 30): a little softer and choppier, but it loads. Only items
  over the budget change; the 1,575 sheets already made stay as they are.
- **A stray part far away is cut off.** The medieval slayer has a part
  placed 15 million pixels from it (invisible in the game); the sheet keeps
  the 4,096 pixels around the slayer.
- **The projectiles and effects are exported too** (one small sheet per
  projectile), since battles need them; still the game's own pictures.

## 14 October 2026: the art export

- **11 sprite sheets wait for Beta 2.** The export made 1,575 of 1,587; the
  rest are top dragons, gods and bosses that need a change first (a picture
  too big for a sheet, too slow to draw, or a crash; CLIENT.md, Step 1).
  Nobody owns them in Beta 1's fresh start, and the likely fix for the big
  ones touches how the client lines pictures up, which Beta 1 was changing.
  They come first in Beta 2, where bosses matter.
- **Each item gets its own drawing process and two hours** (it was five
  items to one hour, which silently lost the biggest ones). An item stopped
  by the limit now says so in the log.

## 14 October 2026: Beta 1, launch preparation

- **Arthur's lessons are offered, not forced:** a new player in the new
  client is asked once a visit, until answered, whether to take Arthur's
  lessons in the classic game or skip them. The lessons are the original
  game's and are built around a fresh town, so the question comes first
  thing. Skipping sends the same report the Flash client sends when they
  end, which also puts the player on other players' world maps.
- **The live server's move to Supabase is yours to start,** because you
  sign up first to become the admin, and today's players would meet an
  empty game. DEPLOY.md 6.4 has the steps, with the new
  `SE_COPY_SQLITE=0`.
- **AcidCaos's village is gone,** as agreed. The tests that used it now use
  Arthur's first town, which players can also visit and help now.

## 14 October 2026: Beta 1, sound and speed

- **The music and sound buttons are in the top bar,** the Flash client's
  own pictures (it kept them in a small options panel). Both start on, as
  in the original; your choice is remembered in each browser.
- **The music waits for your first tap,** because browsers don't let a page
  make sound before then.
- **A sound for a building turning ready** plays while you're playing, not
  for everything already ready when the town opens (browsers would block
  those anyway).
- **Compression is on for everything the server sends as text,** the
  classic game included: browsers unpack it for Flash and Ruffle as well.

## 14 October 2026: Beta 1, neighbours

- **Arthur's portrait** is the game's own king picture, as in the Flash
  client (which showed a princess instead to players who said they were
  women; the server doesn't keep that, so it's always the king). The other
  neighbours keep their letter portraits.
- **Visiting shows your own numbers** in the top bar, with "Visiting
  <name>" beside them. *Corrected 15 October 2026:* this said the Flash
  client did the same; it didn't. It showed the neighbour's name, level and
  resources. To be fixed (PARITY.md).
- **The cart asks with a bar** at the bottom (Let it in / No thanks) rather
  than the Flash client's window; tapping a waiting cart asks again.
- **A server fix:** letting a cart in used to lose its help on the server,
  so nothing arrived. Fixed and tested.
- **AcidCaos's built-in village stays for now;** it goes at launch with
  the fresh start (the next slices), as ROADMAP.md says.

## 14 October 2026: Beta 1, missions and bonuses

- **Where the goals' requirements come from:** the config has the goals'
  titles and gold, but what each asks is only in the Flash client. Claude
  read that list on this computer and wrote it as our own data,
  `client/src/rules/goals.json` (our names for each kind, the numbers it
  needs), not the client's code. The decompiled client stays uncommitted.
  If you'd rather not have even that, the goals could be written out by
  hand from their texts instead.
- **The daily bonus waits for a tap:** a bobbing button at the top right,
  rather than opening by itself on load as the Flash client's did after
  its tutorial. Monday's and the welcome-back chests the same.
- **One goal card**, the next one, bottom left beside the rail; tapping it
  opens all 15. The Flash client showed a few on the left; here they'd
  cover the town.
- **Goals for battles, quests and the like** stay in the list and say
  they're played in the classic game for now.
- **A message per goal paid** ("Goal reached: … +10 gold"), not one when
  reached and another when paid, so they don't crowd out other messages.

## 14 October 2026: Beta 1, land and cash

- **Land is bought by tapping it** (the original also had an Expand tab in
  its shop that did the same); the offer shows both prices, and the gold
  one says how many neighbours it needs.
- **The bank opens from a + on the gold and cash pills,** a small green
  button in the game's style, rather than the game's wide "Add Cash"
  picture, which said cash on the gold pill too.
- **"Not enough gold" just says so;** the original also offered its
  payment page, which is the bank here, a tap away on the +.

## 14 October 2026: Beta 1, training and population

- **The Train button is the unit's picture with its price under it** on
  the selected building's card (the original showed the same picture on
  its info panel), and a cash button beside it.
- **The people count is in the top bar** as a sixth pill (people / room),
  and in the Army window.
- **Kept from the original:** wonders count twice towards the room for
  people, and a unit in training doesn't take room until it's out, so two
  buildings training at once can go one over.

## 14 October 2026: Beta 1, villagers at work

- **A server fix:** two villagers at one tree got a fifth more wood from
  the server than the Flash client showed. The server now gives what the
  client shows, for trees and rocks only.
- **A mine waiting for its working time** asks how long when tapped, as
  before; that question now also offers Let out, so a worker can be taken
  back out without choosing a time.
- **Let out** takes the last unit to go in, one per tap, from the
  building's card (the original showed each unit's portrait).
- **Moving a building keeps its units inside;** selling or storing it lets
  them out first.

## 14 October 2026: Beta 1, units walking

- **The path finder is a correct one.** The original's has a slip in its
  arithmetic, so it doesn't add up the length of the way so far and its
  paths can wander a little. Ours finds the shortest way, with the same
  rules for what blocks a unit and the same 8 directions. A unit gets to
  the same place; its path may be a little straighter.
- **A unit's stop is sent as it stops,** in the next batch, rather than on
  a separate 6-second timer: the same command, sooner.
- **Selected units glow** like selected buildings, instead of the
  original's mark under their feet.

## 14 October 2026: Beta 1, the menus

- **Neighbours' button picture:** the game has none of its own for it, so
  it's the villager portrait the site's Friends button already uses (from
  the game's art).
- **Neighbours' portraits:** their initial on a colour of their own, as in
  the mockup; the original showed Facebook pictures, which are gone.
- **Visiting shows the player's username**, as the neighbours list does,
  not "Emperor" (every empire's name in its save). A small server change
  (`get_neighbor_info`); the save itself is left as it is.
- **Where the phone layout starts:** below 720 pixels wide, or held upright
  up to 1000 wide, so a tablet held upright gets the dock.
- **The glove collects everything at once.** In the original it was a mode
  where each tap collected; here one press collects all that's ready, and
  it only shows when something is, with how many.
- **Pressing a lit menu button again closes its window**, besides the close
  button, Escape and (on phones) dragging the sheet down.
- **The Army window lists the town's units** until training comes; Quests,
  Battle and World open the classic game for every mode, as agreed.
- **Extras:** keyboard shortcuts (B, S, A, Q, W, N, C, Escape).
- **Browser tests fetch the art themselves:** the bucket only lets the
  game's own site read it, so the test windows fetch it and keep a copy in
  `.tools/art-cache/`.

## 14 October 2026: a fresh start at Beta 1

- **The built-in neighbours** (`villages/`, shown to players with fewer
  than seven neighbours): the owner keeps **Arthur's** villages, and would
  like Arthur's town to keep changing over time as it did in the original
  game; find out from the original how it did, and do the same (Beta 1's
  neighbours slice). **AcidCaos's** village (the first project's creator)
  goes at the launch, along with the tests that use it.

- **The owner's call:** when the live server moves to Supabase, at Beta
  1's launch, it starts empty. Today's accounts and empires (the first
  project's creator's, the test accounts) stay behind, and the owner and
  friends start from a clean slate.
- **Claude's suggestions, in the plan:** a setting to skip the automatic
  copy from SQLite (built as part of the launch); the owner signs up first
  and is made admin through `SE_ADMINS`, so no password passes through
  Claude; test accounts stay on staging and in the browser tests, so the
  live game holds real players only.

## 14 October 2026: the menus, and the servers

- **The owner picked option 3, the rail and dock**, after comparing it
  with option 1 with the menus open. CLIENT.md ("The menus: rail and
  dock") describes it for Beta 1's first slice. In the comparison, Claude
  added a Neighbours button to the rail and the dock, and the phone's dock
  has World (which holds Quests and the battle modes) in place of separate
  Quests and Battle buttons, so five fit.
- **The servers moved to Singapore**, nearer most players. Claude held
  off at first: the live server keeps every account and empire in SQLite
  on its own volume, neither volume had a backup, and backups can only be
  made from Railway's dashboard (DEPLOY.md 6.3 now starts with one). The
  owner made the move from the dashboard at 18:34 UTC. Checked afterwards:
  both volumes are in Singapore, and the live server loaded the same 4
  player empires as before the move, from the same database.

## 14 October 2026: tidying up, ground rules, browser tests

- **Removed what the fork left behind:** the Windows bundle's build scripts
  (`build/`, the PyInstaller part of `bundle.py`), two Flash Player
  installers (42 MB, `distr/`; FLASH.md links Adobe's archive instead), the
  old releases and Linux pages (their Linux steps are now in FLASH.md), two
  game settings files for other versions of the game that nothing read, a
  script for making settings patches whose input file was gone, and two
  pictures no page used. All of it is still in git's history.
- **Kept:** `mods/` (the server can still apply a mod to everyone's game;
  none is switched on), the built-in neighbours in `villages/`, and the
  import of single-player saves.
- **`bundle.py` is now `paths.py`:** it only says where the server's
  folders are, now that there's no bundle.
- **README:** rewritten for the live site. The original project's
  download and Discord badges went (they point at its releases and its
  community, not ours); it's credited instead, with the GPL's note that
  the code has been changed.
- **Browser tests:** each test player says it's a different visitor through
  a header that only the test server listens to, so the limit on new
  accounts doesn't block a run.
- **Home page:** the new client's description now says you can build and
  run your town in it, not just look.

## October 2026: the new client's look

- **Food is a carrot** (the owner asked for something vegetarian), drawn in
  the game's style, without a face. To undo: add `"food": ("IconResourcesMC", 2)`
  to `tools/art/export_ui.py` and remove `client/src/ui/art/food.svg`.
- **Icon files** are at most 160 pixels on their longest side, as WebP at
  quality 90: 220 KB for all of them instead of 552 KB, with no visible
  difference at the sizes they're shown.

## October 2026: shop, storage and editing

- **Cutting trees and mining rocks** stay in the classic game until units
  walk in the new client; selecting a tree says so.
- **Messages at the top** queue up, at most three waiting, each shown for
  2.5 seconds, so a quick run of taps doesn't flood the screen.
- **"Remove" instead of "Sell"** on anything that gives nothing back.
- **The shop's pictures** are the Flash client's own; when one is missing,
  the client draws the building itself instead.
