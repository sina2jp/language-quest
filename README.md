# Language Quest — a Spanish + Farsi adventure

A calm, game-like learning app for a 9-year-old. Home shows ONE big **Continue** button (today's next step: the parent sets
the week's language mix; default Spanish every day + the Farsi bonus) and three big doors: **Spanish**, **Farsi** and **More**.
Spanish opens its path (First Steps, then a Hyrule Field map with 20 places) where one button starts a 15-20 minute daily
quest, speaking first:
**mentor greeting → review (≤12, mic-first) → Kaepora's owl story → new words → Kokiri sword training (movement) →
grammar / letters / writing → boss conversation → treasure chest + home mission**. If time runs out, the quest skips straight
to the boss and the chest, so every session ends on a win. Parent information lives only in the Parent corner.

## New in v8.1: Spanish | Farsi — pick today's language on Home
- A big two-option switch above Today (“Spanish | Farsi”, picture pills). It starts on today's scheduled language (Farsi on
  the grown-ups corner's Farsi days, else Spanish); one tap switches today's path at once. The pick holds for the rest of
  the local day; the next day starts on the schedule again.
- Today, Review and Play follow the picked language: Review = that language's due and missed words; Play = the Speed round
  with that language's words (Farsi: the words he learned, else the first Speak & understand lesson's words).
- Each language keeps its own path for the day: a half-done Today resumes at its step when he switches back. A Today done
  in either language counts as Today done (Play time counts after it). `langQuest.today.v1` keeps its v8 fields and adds
  `chosen` (the picked language) and `byLang` (each language's path). The Grown-up player has the same switch (its own
  `@gp` copy).

## New in v8: one focused 10-minute daily path (family modules: wallet 1.5.0 + sync 1.3.3)
- **Home = Today · Review · Play**, nothing else, with the same top bar (today chip, tokens counter, ⚙ grown-ups).
- **Today (10 min):** a story beat (Navi / Kaepora) → a warm-up (up to 3 due or missed words) → the lesson → a 4-of-5
  check (3 hear→picture, 1 word in a new context, 1 “why is this right?”; a miss means a second look, then the check
  again) → Done for today (“Tokens today”, Next up). Spanish by default: the First Steps lesson (3–4 new words with
  pictures, listening, speaking, review), later the unit quest with its owl story and exactly one typed sentence.
  **Farsi days** (default Tue, Thu, Sat; grown-ups corner → Settings): a short Spanish warm-up, then Farsi Speak &
  understand. Farsi reading & writing stay off until the parent turns them on there. Resuming returns to the same step;
  a new local day starts a fresh path (`langQuest.today.v1`, per player).
- **Review:** due memory checks first, then missed words, one per screen. **Play:** Speed round with a Play / Watch
  toggle (Watch is a demo that earns nothing and counts no time; play time counts only after Today is done).
- **Tokens only:** tokens come from learning time (wallet 1.5). Shards, rupees, the Triforce, the Market, cosmetics and
  Secret Treasures are gone from his screens; his old balances and tickets are never touched (wallet 1.5 converts them
  once). Dropped from his screens (code kept behind flags in `src/flags.js`): More, the AI villager, home missions, power
  and shop phrases, Hero Cards, songbook, ocarina, weekly challenge, I-can map, letters track, the Farsi menus.
- Tests: `node tests/v8.mjs` (flows, migration from live v7.6 storage, tokens only), `ONLY=v8tour node tests/e2e.mjs`
  (every kid screen at 1440 + 390: screenshots, controls table, crawl, dropped routes). Older suites run the dropped
  v7.6 screens through the test-only switch `window.__LQ_LEGACY__`.

## New in v7.6: the Grown-up player (family modules 1.4: wallet 1.4.1 + sync 1.3.3)
- **Two players per app: the kid (default) and Grown-up.** Parent corner → **Who's playing?** (the card at the top) holds
  the switch. On his laptop the switch to Grown-up needs the family PIN (or the app's own PIN when no family PIN is set);
  back to him is one tap, and after 30 idle minutes his laptop returns to him by itself. A **👤 Grown-up** badge replaces
  the Today chip and the wallet counter while the grown-up plays (tap: the grown-up's stats and "Back to …").
- **A grown-up device** (Family Sync role grownup) opens as Grown-up; his run is **view-only** there ("Viewing …'s run ·
  view only": nothing saved, nothing earned, no time counted).
- **Separate runs.** The grown-up keeps its own copy of `langQuest.state`, `langQuest.once` and `langQuest.oncePending`
  (`<key>@gp`, this device only, never synced); his keys are never touched or migrated. Shared: the PIN, the look, the AI
  key, switch, cap, model and meter, the backup reminder, the family voice recordings (IndexedDB `langQuest.voices`; the
  grown-up's own speaking clip is `clip:latest@gp`), `hyruleKit.skin`, `hyruleKit.audio` and every `familyApps.*` key.
  All app storage goes through `src/player.js`.
- **No rewards for the grown-up**: no shards, rupees, tokens, chests, tickets or Market purchases, nothing in his time,
  tokens, mastery, graduation, Secret Treasures or Hub reports. The grown-up sees its own time today, lessons done and
  mastery (Who's playing? card and the module's stats sheet).
- **Everything open**: first visit asks "Start at: Beginner / Middle / Advanced" (or the placement test); every First
  Steps step opens with ⚡ Test out, any Spanish or Farsi place opens from the map, and both Farsi paths open every node.
- Backup/import is per player (the grown-up's file holds only its `@gp` keys). Tests: `node tests/grownup.mjs`.

## New in v7.5: Farsi with or without the alphabet, and a simpler screen everywhere
- **Farsi = two clear paths.** The Farsi door shows one Continue and two cards:
  - 🗣 **Speak & understand** (recommended, shown first) needs **no alphabet at all**: audio, pictures, an optional
    Latin "Finglish" line (on by default; Parent corner → Settings) and English on request. Persian letters stay hidden
    unless he taps **Show letters**. It is one ordered path of 84 short lessons made from the existing material: daily
    phrases and greetings, the 12 spoken-word themes with pictures (6 words a lesson), "Do what I say" movement games,
    the 10 dialogues (Play all / Slower, then a question), 5 role-plays and 5 "answer the question" talks (mic or
    👍 "I said it"), the 13 stories read aloud with a picture for every sentence, two bosses that need no reading
    (the Simorgh's riddles, the Nowruz party), and the daily "Speak to family" mission (PIN). Each lesson passed with 80%
    without help graduates 🎓 and pays 1 shard once (a boss 3).
  - ✍️ **Read & write** is the v7.4 alphabet path, content unchanged, shown as ONE ordered list: the 40 lessons with
    tracing, each look-alike family (and its Shahnameh Hero Card) right after its letters, each decodable story after its
    lesson, "Write your nickname" after the 10th letter, then the finale (same-sound spelling, hidden vowels, real-life
    texts, the "Read the sign" boss).
  - Continue opens the next Speak & understand lesson. Once he has started the alphabet, it mixes in ONE Read & write
    step a day (after a Speak & understand lesson). Read & write is always one tap away. All progress is kept: the alphabet
    progress is the Read & write path, and words learned count in both paths (Speak & understand also counts the
    dialogues, stories and movement games he already passed).
- **Family UI rules (the same in all 4 apps):** one top bar on every screen (← Back · title · ⏱ Today chip · wallet ·
  ⚙ grown-ups); Home = Continue + 3 doors; every screen has one main button and at most 5 other tappable things (a
  uniform list counts as one); short instruction lines (≤12 words); body text ≥20 px (Farsi reading ≥30 px); buttons
  ≥48 px. Everything else moved, not removed: **More** is one list in labelled groups (Treasures, Spanish, Farsi, Play,
  Grown-ups) and every feature is at most 2 taps from Home. Old screens and progress keys are unchanged.
- **Learning time → tokens (family wallet 1.3):** the top bar shows the wallet's Today chip ("⏱ 23/60 min · 🪙 2").
  Minutes count only on learning screens (lessons, practice, reviews, quizzes, games), never on Home, More, maps, the
  Market or the Parent corner, and only while he is active (mic activity counts while he speaks).

## For Sina (parent quick start)
1. **First visit to the Parent corner** (⚙ in the top bar): type 0000, then choose your own 4-digit PIN (this can't be skipped).
   A short setup follows:
   - **Allow the microphone** (one tap). Your son answers by talking; if the mic is ever blocked, he simply taps answers, and
     the fix is in Parent corner → Install & help → Microphone.
   - **Which language when?** Spanish every day + Farsi bonus (default), alternate days, Farsi every day + Spanish bonus,
     or choose per weekday. Home shows one big door for today's language (Spanish by default) and a smaller "Bonus: Farsi"
     door below it. The Farsi placement runs the first time he opens the Farsi bonus.
   - Daily quest length (10 / 15 / 20 minutes).
2. **Week mix later:** Parent corner → Settings → "Language of the day" (pick "Choose per weekday" to set Sun–Sat).
3. **Farsi recording queue:** Parent corner → Family voices → "Record the most-used Farsi lines". Each tap records one line and
   stops by itself when you pause; 20 lines per batch (about 300 lines in all). Your recordings replace the computer voice and are
   included in backups.
4. **Ear check:** Family voices → "Ear check (30 clips)": listen, thumbs up or down; every thumbs-down goes into your recording queue.
5. **Weekly card:** Parent corner → This week (minutes, new "I can" goals, a clip of his voice, a phrase for dinner).
6. **Backups:** Parent corner → Backup (download weekly; import asks before replacing).
7. **Farsi spot-check sheet** (for a native speaker; a separate file, not part of this site). Tick rows, add notes, then
   "Export my notes".

**Opening it:** use the GitHub Pages site, or double-click `index.html` in the downloaded folder (everything, including
pictures and Farsi audio, also works from a file on disk; only "install as an app" and offline caching need the website).
**If something looks wrong:** Parent corner → Install & help → Diagnostics lists any file that failed to load. Adding
`?debug=1` to the address shows the same list on screen. The kid's screens never show error messages.
**AI partner:** Parent corner → AI partner → Save key or **Test key** picks the newest available fast (Haiku) model and shows it.

**First Steps (Primeros pasos), new in v7:** the Spanish door now starts with "🌱 It's new to me" (the default) or
"🧭 Test me". First Steps is one learning path of 16 tiny lessons (about 5 minutes, 3–4 new words or one chunk each) in
6 mini-units with "I can" goals: greetings, please/thank you, how are you, my name, numbers 1–10, colors, pets, family,
school things, food, me gusta, tengo ___ años, a review chat, and a champion celebration. Each lesson: 2 quick review
items, meet the words (picture, audio, 🐢 slow, a gesture to do), listen and tap, match, say it (the mic is optional,
Skip is always there), build it (type with letter tiles or tap "Choose instead"), a mini chat, and stars. The big
**🧚 Help** button is always visible (hear it slowly → English → first letter or fewer choices → Type/Choose → the
answer); after 2 misses the answer appears, and that counts as practice. The test can skip ahead; the Hyrule Field map
and the units come after First Steps.

**Graduation and fair treasure (new in v7.3): "New words = treasure. Repeats = practice."** A lesson, quest or level
counts as PASSED at 80% or more without help (no misses, no Help button). Passing graduates it 🎓, and a graduated
First Steps step can't be replayed from the path; its words come back in short, mixed reviews when they are due
(the "⭐ Review time" button). Treasure is paid once per thing learned: 2 Courage shards when a whole First Steps
group is graduated (not per 5-minute step), 1 per third of a unit's words learned in a passing quest, 3 for beating a
boss the first time (the boss can only be beaten in a passing quest), 1 for a finished owl story and 1 for each due
review passed. Rupees come from the first correct answer per word (once in 30 days). The Family Hub's daily lesson-shard
cap (default 6 per app) applies; extra shards are saved for the next day, never lost. Not-yet-started First Steps steps
have a "⚡ Test out" link (80% graduates the step without the lesson). To let him replay graduated lessons for practice
(no treasure), turn on Parent corner → Settings → "Practice replays".

**Family Wallet (shared with Math Arena, Code Quest and Music Quest on this browser):** Language Quest earns Courage
shards (time spent learning, passed lessons and quests, first boss wins, due reviews, hero challenges) and shared rupees. A
reward costs a full Triforce (by default 3 shards from each app); claim it in the Treasure Wallet (the mini Triforce in
the top bar) and approve it with your PIN. Spend rupees in the Hyrule Market (the Shop button). Parent corner → Rewards
has the wallet settings, costs, ledger, weekly report and tickets. The shared module is `src/family-wallet.js`
(copied unchanged; its own tests are in `tests/wallet/`).

**Family Sync (optional, v7.2; several laptops since v7.3):** set things up once in the Family Hub on the grown-up's laptop (PIN, rewards
and costs, look, AI key); his laptop connects once (the family link, or Parent corner → Settings → Family sync → the
6-character code) and then gets those settings and sends his progress and a weekly summary. When connected, the family
PIN opens the Parent corner, and Rewards, Look, PIN and the AI key show "Set in the Family Hub". A tiny "☁ synced" dot
sits in the Parent corner header. Family voice recordings stay on his laptop. Not connected = exactly the app as
before. The shared module is `src/family-sync.js` (copied unchanged; its tests and mock backend are in `tests/sync/`).

**Secret Treasures:** 18 hidden Gold Skulltula tokens (golden beetles in the Starlit Grove look): 6 hidden things to find
and 12 hero challenges (most of them in Spanish, including "Finish First Steps" and "Use Help and still finish a lesson").
Each hero challenge gives +1 Courage shard once; a hidden find gives 10 rupees (finding things isn't learning, so no
shards). The House of Skulltula is the wallet's second tab.

## Farsi: Read & write «راه فارسی» (v7.4; in v7.5 it is the Read & write path)

The Farsi bonus door now opens ONE simple path — **Alphabet → Words → Read → Listen & Speak** — with one big
**Continue** button that says exactly what it opens (the next letter, a memory check, a look-alike family, a story, a
words set or a listening game). Everything from before is still there: "More Farsi: Hyrule Field quests" opens the
Farsi map, units, placement, songs and the old letters track. It is built for a heritage learner: he understands
spoken Farsi from home, so everything is **audio first with a picture**, and English shows only when he taps "English?".

- **Alphabet «الفبا» (the centerpiece):** 40 short lessons (about 5 minutes, 1–2 signs each) in the order of the current
  Iranian first-grade book «فارسی اول دبستان» (آ, ب, ـَ, د, م, س, او, ت, ر, ن, ای, ز, ـِ with final ـه, ش, ی, ـُ, ک, و,
  پ, گ, ف, خ, ق, ل, ج, و as "o", ه, چ, ژ, خوا, ـّ, ص, ذ, ع, ث, ح, ض, ط, غ, ظ). Each letter: its sound and Persian name
  (be, pe, te, se, jim …), a keyword he knows from home with a picture, a funny shape story, the **letter train** (alone /
  start / middle / end, how letters hold hands, the 7 stop letters ا د ذ ر ز ژ و), the dots game, **tracing** with a finger
  or the mouse (right to left, in stroke order, forgiving; "Show me" animates it), tap the letter you hear, say it, build a
  word from tiles, and read 3–5 decodable words that use only letters taught so far. Short and long vowels come at the
  textbook's points; a **hidden vowels** unit moves him from marked to normal text; 10 **look-alike family** reviews
  (ب پ ت ث · ج چ ح خ · د ذ · ر ز ژ · س ش · ص ض · ط ظ · ع غ · ف ق · ک گ); a **same-sound spelling** unit (ت/ط, س/ص/ث,
  ز/ذ/ض/ظ, ه/ح, ق/غ); the **alphabet chart** fills in; an **alphabet map** with regions ends with the boss
  **"Read the sign!"**; milestones "First word I can read!", "10 letters", "All 32 letters!" and "Write your nickname in
  Farsi letters" (it uses the nickname typed on this laptop).
- **Read:** 13 decodable mini-stories (marks fade: full marks → no zabar → none), tap any word to hear it, karaoke
  highlighting while it's read, one question; then real-life texts: a kids' menu, a birthday card, a Nowruz card.
- **Words:** 12 heritage themes (family, home, food with Persian dishes, body, animals, colors, numbers 1–20, greetings,
  feelings, school, everyday verbs, Nowruz/Yalda), 192 words in the spoken Tehran form; hear → pick, see → say,
  picture → spell (only with letters he can read), spaced repetition with short mixed reviews.
- **Listen & Speak:** hear it and find it, "Do what I say" (TPR), 10 short dialogues with questions (🐢 slower, 🔁
  replay), say the word, answer a question, 5 role-plays, and the daily **"Speak to family"** challenge.
- **Speaking:** Chrome's Persian (fa-IR) speech recognition where it works; otherwise **record → listen back → compare
  with the model**, with an optional grown-up check (PIN). It is never required ("Skip for now" is always there).
- **Family voices:** Parent corner → Family voices → "Farsi Path: letters, keywords, words" lets you record any letter or
  word; your recording plays instead of the computer voice.
- **Kid screens talk to him** ("This is the first word you can read all by yourself!"); short teaching notes for you
  sit behind a small "For grown-ups" line on the letter screens. Farsi inside English sentences is set in the Farsi
  font, larger, and kept right-to-left; beginner reading text is at least 30 px with extra line height so the vowel
  marks are clear. Hero Cards are reading text, so they use the written (book) form, like Read.

**Fair treasure ("New letters = treasure. Repeats = practice."):** a lesson passes at 80% or more without help and
graduates 🎓 (then it is locked; "Practice replays" in Settings unlocks it for practice with no treasure). Memory checks
come back 1, 3 and 7 days later. Courage shards are paid ONCE (family wallet 1.2 `earnOnce`, so two laptops can't pay
twice): +1 per letter lesson graduated, +2 per look-alike family (and a **Shahnameh Hero Card**: Rostam, Rakhsh,
Simorgh, Zal, Kaveh, Fereydun, Sohrab, Siavash, Tahmineh, Arash — each with a 3-sentence story in easy Farsi with audio),
+1 per story's first pass, +1 per due review or memory check, +3 for the boss, +1 per words set, and +1 for the daily
family talk (a grown-up confirms with the PIN; once a day). The family's daily cap still applies; extra shards are saved
for the next day. The grown-up's summary (and Parent corner → This week) adds letters mastered (x/32), Farsi words,
stories, reading level, speaking tries, family-talk days and the Farsi streak.

**Which program each piece follows:** the letter order, vowel points and picture words follow the current Iranian
Grade-1 book [1–3]; one sign at a time, taught explicitly, follows the National Reading Panel's systematic-phonics
findings [7]; practice words and stories are decodable (only taught letters) [8]; shape stories follow embedded picture
mnemonics [9]; memory checks at +1/+3/+7 days follow spacing research [10]; the hidden-vowels step follows research on
Persian vowelled vs unvowelled reading [11–12]; audio first with home words and a family "speak to Maman or Baba"
challenge follow heritage-language literacy practice [13] and US Persian heritage schools (short, fun lessons; points and
streaks; family involvement) [4–6]. See-hear-say-trace combines [9] with the book's read-plus-write pairing; no source
tests it directly.

**Quality checks:** every Farsi line has audio (Piper fa_IR voice; 1,197 new lines). An independent reviewer checked
every Farsi item: 1,488 strings in the alphabet and reading content (17 fixes: 3 spelling, 4 vowel marks, 6 translation,
1 transliteration, 3 teaching tips) and 839 strings in words, listening, speaking and hero cards (3 fixes); all applied.
`tests/fplint.mjs` checks Persian ی/ک only (never Arabic ي/ك), ZWNJ, decodability, Persian letter names and audio for
every line. The bundled OFL font Vazirmatn makes letters join correctly; Farsi areas are right-to-left.

**Research sources:**
1. «فارسی اول دبستان», Ministry of Education (current edition), https://dl.mahdamoz.com/ketab/1/farsi.pdf
2. Mahdamoz, lessons 1–15 sign list, https://mahdamoz.com (Grade 1 Farsi, part 2)
3. Gama, Grade-1 Farsi lesson worksheets, https://staging-front-n3.gama.ir/papers/108770
4. CAL Heritage Profiles: Khayam Persian School, https://www.cal.org/heritage/profiles/programs/KhayamPersianSchool.html
5. Coalition of Heritage Language Schools: Iranian School of San Diego, https://heritagelanguageschools.org/coalition/article/273702
6. Online Persian School, classes for kids, https://en.onlinepersianschool.com/best-online-persian-classes-for-kids-in-2025/
7. Ehri et al. (2001), NRP systematic phonics meta-analysis, https://psycnet.apa.org/record/2002-18026-002
8. Cheatham & Allor (2012), decodable text, https://link.springer.com/article/10.1007/s11145-011-9355-2
9. Shmidman & Ehri (2010), embedded picture mnemonics for letters, https://www.tandfonline.com/doi/abs/10.1080/10888430903117492
10. Carpenter et al. (2012), spacing and learning, https://link.springer.com/article/10.1007/s10648-012-9205-z
11. Rahbari & Sénéchal (2010), learning to read and spell in Persian, https://pubmed.ncbi.nlm.nih.gov/20677856/
12. Gholamain & Geva (1999), English and Persian reading in bilingual children, https://psycnet.apa.org/record/2000-07575-001
13. Chevalier, Heritage Language Literacy: Theory and Practice, https://www.academia.edu/89213523/Heritage_Language_Literacy_Theory_and_Practice

## What it teaches
- **Spanish** (new language, Latin American by default, Spain optional): 20 units, 904 words + 300 phrases,
  ACTFL Novice Mid → Novice High (California World Languages Standards). Grammar sequence: estar for feelings, hay,
  gender/articles, plurals, adjective agreement, ser vs estar, -ar / -er / -ir verbs (singular), tener expressions, gustar,
  hacer for weather, question words, ir a + infinitive, ir, poder, querer; stretch: reflexive routines, preterite, comparatives.
- **Farsi** (understands some, can't read yet): spoken Tehrani first, then standard written forms. 20 units, 705 words +
  260 phrases. Every item has Persian script + transliteration, and the written form whenever it differs from speech
  (mikhâm / mikhâham, khune / khâne). Grammar sequence: pronouns, "is" (-e / ast / hast), personal endings, counting with tâ,
  SOV, present tense with mi-, negation, ezafe, plurals -hâ/-ân, possessive endings, question words; stretch: simple past.
- **Persian letters track**: 13 lessons grouped by shape family (alef/be/pe/te/se, the "lonely" non-connecting letters,
  sin/shin, the cup letters…), positional forms (alone/start/middle/end), which letters connect, optional short-vowel
  marks, tracing with a finger or mouse, reading words he already knows by ear, typing on an on-screen Persian keyboard.
- Levels: Sprout (K-2, units 1-5), Explorer (grade 3, 6-10), Grade 4 core (11-16), Grade 4+ stretch (17-20).
  A 5-minute game-like placement recommends the start; the parent can change it.

## Speaking first, scored kindly
- He answers out loud by default (Chrome speech recognition; hold Space to talk on a Mac). "Tap instead" is always there.
- Kind matching: digits = number words, accents/capitals/¿¡ ignored, every alternative Chrome returns is checked, Farsi
  ی/ي, ک/ك and half-space are normalized, and both the spoken and the written form are accepted.
- A miss is "Navi heard 'X'. Once more?" (choices appear). After 2 misses: "Sounds close! Listen and compare" (Navi, then his own
  recording) and the quest moves on with no penalty. The recognizer never makes him fail.
- Owl story: one story per unit that grows each day (yesterday's part retold + 1-2 new sentences with 2-3 new words, pictures),
  then 3 voice questions (yes/no, either/or, one word) and "Want to hear that again?".
- Farsi as a home language: new words are tested first ("You already knew this one ⭐"), placement celebrates the words he
  already knows, spoken and written forms are both right, Persian script appears only for words made of letters he has
  learned ("You can read 14 words!"), with short-vowel marks while he learns the letters.

## Teaching rules built in
Why? reason chips on about 1 grammar item in 3, and "What was the clue?" after a miss · hints: Navi's question and clue, then one
wrong choice disappears, then Navi plays the answer · after 2 misses the answer is shown with its one-line reason and the item
comes back later as a "comeback" for bonus rupees · Navi says one sentence at a time (tap to skip) · keys 1-4 answer, Enter = next,
tap play twice for 0.7× speed · mistake types tallied for the parent (gender,
verb ending, word order, spelling/accent, wrong word, listening, pronunciation) · adaptive difficulty that moves both ways
(no ratchet) · spaced repetition (Leitner boxes; missed items come back) · a boss per unit (temple bosses give spiritual
stones and medallions) · "I can" map with 3 stars per unit · a certificate per level · weekly "show your family" task ·
a parent report after every quest.

## More to play (on the More screen)
Rupee shop (the keeper speaks only the target language: he buys by saying "Quiero el escudo, por favor" / "separ ro mikhâm,
lotfan"), Ocarina songbook (each unit's key phrase has its own original 5-8 note tune; play it on the keys, then sing the line to
open the temple door), call-and-response chants with one gesture per line, the free-play ocarina (it recognizes, but never plays,
a few classic songs he may know), power phrases (core chunks like quiero un / me gusta el / mikhâm / dâram recycled with 6-10
hand-picked concrete objects per unit from one shared whitelist in `src/nouns.js`; Spanish uses un/una with want/have/need
and el/la with like/where/look/love), seasonal quests (Shab-e Yalda in December, Nowruz in March), and a weekly "show your family" task.

## Audio
- Spanish: the browser's voices (Chrome on Mac: Google es-US/es-MX; iPhone: Paulina/Mónica; Spain option uses es-ES).
- Farsi: about 3,900 pre-generated clips (every Farsi word, phrase, example sentence, grammar/boss/role-play/song line, owl story,
  greeting, movement command, shop line, power phrase and letter name) with the Piper `fa_IR-ganji-medium` voice, packed into
  MP3 packs of at most 3.3 MB (32 kbps mono).
- Parent tools: a guided recording queue for the ~300 most-used Farsi lines (20 at a time, one tap per line: it stops by itself
  when you pause) and an "ear check" (30 clips, thumbs up/down; thumbs-down lines go into the recording queue).
- Family voices (Parent corner): record any word or phrase; recordings play instead of the computer voice and are included
  in backups.
- Speaking: Chrome speech recognition (es-MX / es-ES / fa-IR) with scoring; elsewhere (e.g. Farsi on iPhone) record-and-compare
  with a self-check.

## Pictures
About 270 painted vocabulary pictures (the team's picture pack, keyed by item) replace emoji for those concepts; emoji stay as the
fallback, and two pictures of the same concept never share a choice set.

## Theme
Zelda: Ocarina of Time remake look from the team's Hyrule kit (Link, Navi, the Great Deku Tree, Saria, Zelda, Impa, Darunia,
Ruto, Malon, Kaepora Gaebora, the temple bosses and Ganondorf; Kokiri Forest hub, Hyrule Field map; rupees, heart containers,
chests, the ocarina). All music is original; the 5-note ocarina is a reward toy with two original secret songs.
The Parent corner "Look" setting switches to the kit's original "Starlit Grove" skin.
*Fan art inspired by The Legend of Zelda: Ocarina of Time. Not affiliated with or endorsed by Nintendo.*

## Install
- iPhone (Safari): Share → Add to Home Screen. Mac (Chrome): install icon in the address bar → Install.
- Works offline after the first load (service worker precaches the app, the kit pack and the Farsi audio packs).

## Data and privacy
All progress stays in this browser: localStorage keys `langQuest.*` (schema version 3, with migrations) and IndexedDB
`langQuest.voices` for family recordings. Save failures show a warning. Parent corner: PIN (the first-visit PIN 0000 must be
changed), reports, settings, family voices, backup download (weekly reminder) and import with confirmation.
The optional AI villager (off by default) uses the shared family key `familyApps.anthropicKey.v1` (plain string), a daily cap
and a usage meter; it calls Anthropic directly from the browser with a kid-safe system prompt. Everything works without it.
In a sandboxed preview frame (no storage) the app runs from memory and says "Preview mode".

## Files
`index.html`, `app.js`, `app.css`, `manifest.webmanifest`, `sw.js`, `icons/`, `fonts/` (OFL fonts from the kit),
`kit/kitpack-1.bin`, `kit/kitpack-2.bin` + `kit/kitpack.json` (kit images), `audio/fa-1..4.mp3pack` + `audio/fa-index.json`
(Farsi audio), `vocabpics/vocabpics_pack1-3.js` (painted vocabulary pictures), `fpath.js` (the Farsi paths, loaded after Home), `README.md`,
`source.zip` (full source, unit and story JSON, `fpcontent/` = the reviewed Farsi Path content sources, build script, tests,
TTS/content tools, translation reviews). 30 files, every file at most 3,400,000 bytes (v7.6: the kit and audio packs are split at 2,500,000 raw bytes). The build also writes a separate light "preview" variant for the Meta artifact viewer
(static script-tag copies of a smaller kit pack and of the units 1-2 audio, fonts inlined); it is not part of this folder.

## Build from source
```
npm install esbuild react@18 react-dom@18 playwright-core @sparticuz/chromium @fontsource/noto-color-emoji
node build.mjs                      # dist/ (GitHub Pages) + /tmp/lq/preview (artifact-viewer preview build)
node tests/e2e.mjs dist shots/      # headless Chromium walkthrough at 1440x900 and 390x844, screenshots + results.json
ONLY=v75 node tests/e2e.mjs dist shots/     # both Farsi paths, Spanish Continue, ≤2-tap reachability, Today chip, top-bar fit
ONLY=uitour TAG=after node tests/e2e.mjs dist ui/   # screen tour: controls / words / text and button sizes per screen
python3 tools/fp_content.py         # fpcontent/*.json → src/fpath/content.json (lints ی/ک, ZWNJ, required fields)
python3 tools/build_audio.py --items items_fa.json --out audio/fa   # Farsi audio packs (Piper fa_IR-ganji-medium)
```
