# Spanish vocab

A local web app for logging Spanish words while learning them. Runs on your own machine; the data lives in a plain JSON file you own.

Open it at **http://localhost:8787**

## How it works

- `server.js` — a small Node server (no dependencies, nothing to install). Serves the page, reads and writes the data file, and proxies translation requests.
- `public/index.html` — the page layout.
- `public/style.css` — the look.
- `public/views.js` — draws each tab, the word cards and the flashcards.
- `public/app.js` — what every button does, saving, and start-up.
- `public/store.js` — the data: words, sentences, the links between them, loading and saving.
- `public/text.js` — small text helpers (ignoring case and accents, splitting sentences into words).
- `lib/dictionary.js` — looks words up in the dictionary; `tools/build-dictionary.js` builds it (see **Dictionary**).
- `data/dictionary.sqlite` — the dictionary: Spanish from English Wiktionary. Rebuildable, not your data.
- `data/vocab.json` — **the data.** Plain, readable JSON. Edit it by hand, copy it, commit it, back it up.
- `data/vocab.v1.json` — your file as it was before words and sentences were split apart. Kept for good; nothing writes to it.
- `data/backups/` — a snapshot taken before every write. The 20 most recent are kept.
- `test/run.js` — checks the dictionary lookups, the linking and the conversion, using `test/fixtures/dict-sample.jsonl` (a few real Wiktionary entries). Run `node test/run.js`; it only reads `data/`, never writes.
- `start-hidden.vbs` — launches the server with no console window.

The server starts automatically at logon via a shortcut in the Windows Startup folder (`Spanish vocab server.lnk`). Delete that shortcut to stop it starting.

## Using it

Type a word, press Enter. The app looks it up in the dictionary first:

- **One clear answer** — it's saved under its dictionary headword, with its meanings. Type `celosa` and you get `celoso`, and the notice says `celosa` is its feminine form, with **keep celosa** beside it if you meant the literal word. Verbs are saved as the infinitive, and nouns keep the article you typed, corrected if it was wrong (`los ganancias` → `la ganancia`).
- **Several answers** — nothing is saved until you pick one. `sueño` offers the noun *(dream, sleep)* and the verb `soñar`, because it's also "I dream".
- **A spelling slip** — *did you mean* `cómoda` for `comoda`, or `placer` for `palcer`.
- **Nothing** — it's saved as typed and translated by machine, as before, marked with an `auto` badge.

Rare verb forms aren't offered when a common reading exists: `cosa` is also a subjunctive of *coser*, but you'll never be asked about it.

The meaning shown on a word is your own gloss if you wrote one, otherwise the dictionary's, otherwise the machine translation. Press **edit** to write your own; nothing ever overwrites it.

Adding a word you already have does not create a duplicate: typing `celosas` next month tells you `celoso` is already saved, and in which tab.

No button moves you to another tab or scrolls the page on its own. Opening a card keeps it where you clicked it, and a word that leaves the list (moved, restored, added to a group, given its first sentence) just disappears from it. The notice floating at the bottom of the screen says where it went, with **Show it** to go there; × closes it. Only clicking a word's name, **Show it**, the tabs and **Study** take you somewhere.

**Check against dictionary** (bottom of the page) goes through every saved word. It fills in meanings, gender, forms and verb tables straight away, since that only adds information and never touches your own gloss, notes or corrected tables. Anything that would rename or merge a word goes on a review list, one row each, which you accept or skip: respellings (`comoda → cómoda`), typos (`el palcer → placer`, merging into the `placer` you already have), headwords (`maniobras → maniobra`), wrong articles. Skipped words aren't asked about again.

## Learning

Every word is **new**, **learning** or **learned**, and each has its own tab.

- **New** is the inbox: words you saved but haven't started. A new word nobody opens for 7 active days moves to the **archive** tab. Nothing is deleted; **restore** brings it back to new.
- A word starts **learning** the moment it gets its first sentence, or when you press **start learning**. In the learning tab each word is a card with its meanings, every sentence, and the sentence box always open.
- Flashcards move a word to **learned**: answer it correctly on 3 different active days in a row. A miss on a learned word sends it back to learning. Words in a confusing group are the exception: they move to learned only when you mark their group learned.
- You can move any word by hand with the buttons on it: **mark learned**, **back to new** or **archive** on a learning card, **back to learning** or **archive** on a learned one.

**Active days** are days you used the site: the first click or key press of a day counts it. Days away count for nothing, so a week off doesn't archive anything or pile up reviews. (Days from before this feature are reconstructed from when you added words and sentences.)

**Flashcards** (the Study button in the learning and learned tabs) show what's due: think of the answer, press **show answer**, then **knew it** or **didn't know**. Keys: space shows the answer, 1 = didn't know, 2 = knew it, Esc ends. Each word cycles through four cards: Spanish → meaning, meaning → Spanish, one of its own sentences with the word blanked out, and **Write it in Spanish**. A correct answer schedules the next review 1, 3, 7, 21, 60, then 150 active days later; a miss starts the ladder again and makes the word due straight away, so it's back in your next session. Each word comes up once per session, and a session holds at most 80 words (`sessionSize` under Data shape), the most overdue first; the rest wait for the next one. Only one correct answer per day counts toward learned. When nothing is due, **Practice** runs the learning words anyway, and those answers count.

**Write it in Spanish** shows the meaning and a box: type the word and press Enter (or **check**), and the app grades it itself, with no knew it / didn't know. The spelling has to be right, accents and ñ included, but case, extra spaces and a leading el/la/los/las don't matter. Buttons under the box type á é í ó ú ñ ü for keyboards without them. **I don't know** shows the answer and counts as a miss. When the check gets it wrong (you wrote `celoso` for `celosa`, or a synonym), **mark as correct** under the answer counts it as right, and nothing is reset. Keys: Enter checks, then space or Enter continues.

Under each flashcard, **mark learned** and **archive** move the word straight away and skip the card without grading it. Mark learned isn't offered for words in a group.

## Conjugation practice

**Practice conjugation** (top of the page) asks for verb forms: the tense on top, then `yo ______ (to speak)`, and you type `hablo`. The hint is only the meaning, so you also have to recall which verb it is; the answer shows the verb and the tense. Questions come from your learning and learned verbs that have a conjugation table, every tense each one has, mixed, with each verb asked before any comes up again. A practice is 20 questions (`conjugationSize` under Data shape).

The spelling is checked the same way as **Write it in Spanish**: accents and ñ count, case doesn't. **Mark as correct** counts a wrong answer as right, **I don't know** shows the answer, and the end screen lists what you missed. It's practice only: nothing here changes a word's flashcard progress. Keys: Enter checks, space or Enter continues, Esc ends.

Verbs saved before the dictionary existed have only present, imperfect, future and conditional. **Check against dictionary** fills in the rest (preterite, subjunctives, imperative).

## Pronunciation

The speaker button next to a word reads it aloud, in word rows, on word cards and on the answer side of a flashcard. It uses the browser's own voices: in Chrome those are Google's Spanish voices, which need internet. The accent is Spain by default (see `speechLang` under Data shape). If the browser has no Spanish voice at all, the button doesn't show.

## Confusing words

The **confusing** tab holds groups of words you mix up, like `llegar` / `llevar`. Type a word and press Enter: it's checked against the dictionary the same way as the Add box, shown as a chip, and the box is ready for the next one. Add a note if you like, then **Create group** (or Enter on the empty box). Anything left in the box counts too. Nothing is saved until the group is created. A word can be in several groups, and being in a group doesn't replace its state: `llegar` stays in learning and keeps its progress.

- Adding a word to a group means you're learning it: a new or archived word moves to learning. A learned word stays learned.
- A word you haven't saved goes through the dictionary first, the same way as the Add box.
- Open a word to see what it's confused with, leave a group, or start a new one with **+ confused with**. Closed cards show a small `vs llevar` line.
- A group needs two words. Removing one from a pair deletes the group, after asking.
- Groups are listed smallest first (newest first among the same size). Groups whose words are all learned go to the end, folded under **Show learned groups**.
- **Mark group learned**, on the group or under "Confused with" on its words, moves every word in it to learned. It's the only way a word in a group gets there: a streak of right answers never promotes it. A word in two groups moves with whichever group you mark.

Words in a group get a fifth flashcard, **Which one?**: it shows a meaning and a button for each word in the group. Keys: a number picks, space continues. The app grades this card itself. A right answer moves up only that word. **Picking the wrong word resets both**, the one asked and the one you picked, since those are the two you mixed up; a learned one drops back to learning. Both are due again straight away, in your next session. **Writing** another word from one of the word's groups on a Write it in Spanish card counts the same way and resets both. A miss on any other card only resets that one word.

## Verbs

Expand a verb and its conjugation sits above its sentences. The present tense shows first, with the gerund and past participle; **more tenses** opens the preterite, imperfect, future, conditional, present and imperfect subjunctive, and the imperative. All of them come from Wiktionary, so irregular verbs are right: `hacer → hice, hizo, hecho`.

```
PRESENT  dictionary
yo       hago     nosotros  hacemos
tú       haces    vosotros  hacéis
él/ella  hace     ellos     hacen
gerund   haciendo participle hecho
```

Each table can be corrected on its own with **edit**; once you do, it's marked `yours` and the dictionary never overwrites it. **reset** puts the dictionary's version back, after asking. Tables marked `irregular` or `generated` come from the rules engine the app used before the dictionary; **Check against dictionary** replaces them.

Sentences match through every stored form, in every tense: `Ayer hice la comida` reaches `hacer` on its own, and the matched form is highlighted. Nouns and adjectives link through their real plurals and feminines (`cosas`, `celosas`). Words the dictionary doesn't know fall back to guessing plurals.

`ñ` counts as its own letter: `sueño` is never mistaken for `sueno`, a form of `sonar`.

## Example sentences

A word on its own is the weakest kind of flashcard, so words and the sentences you met them in live side by side and link to each other.

Words and sentences are **separate things**. A sentence exists once, however many words it belongs to, and it stays when a word is deleted. The `sentences` tab lists all of them; opening a word shows the ones linked to it.

**Links are worked out from the text, all the time.** A sentence links to every saved word it contains — including plurals (`cosas` → `cosa`) and any stored verb form (`hago` → `hacer`, `veremos` → `ver`). Because nothing is frozen at the moment you add a sentence:

- save a new word and every older sentence containing it links up immediately
- edit a sentence and its links follow the new text
- correct a verb form and sentences using that form attach to the verb

The words found are highlighted inside the sentence.

**You can overrule the matcher either way.** Each linked word shows as a chip with an **×** — press it and that word stays unlinked from that sentence, even though it's in the text. **+ word** on a sentence pins a word the matcher can't see, like a typo or a preterite form (`hice` → `hacer`). Pinned words show in italics. Adding a sentence from a word's own row pins it to that word if the text alone wouldn't.

**Edit** on a sentence changes its text and source in place. Pasting a sentence you already have — even with different capitals or without the full stop — opens the one you have instead of making a copy. A sentence with none of your words in it is still saved, and links up as you add them.

Sentences are never machine-translated. They are context to work out, and translating every one would burn the free quota in a day.

Search filters as you type across the Spanish word, both translations, your notes, and your sentences — accents optional. Press `/` anywhere to jump to the search box.

The footer shows whether your changes have reached the file: `saved`, `saving…`, or a red `unsaved — retrying`. If the server is not running, the app holds your changes in the browser and keeps retrying, then saves them as soon as the server is back.

Each tab remembers when the file last changed. A save from a tab older than the file is refused, because it would wipe whatever was saved since. The tab asks you to reload from the saved data, and the change that triggered it isn't saved. If you decline, the footer shows `not saved — this tab is out of date` and every later save asks again. A hand edit of `vocab.json` counts as a change too. Unsaved changes held in the browser are only offered back if the file hasn't changed since.

## Running it by hand

```
node D:\agent\spanish-vocab\server.js
```

Add `--lan` to reach it from your phone on the same Wi-Fi at `http://<your-pc-ip>:8787`. Without that flag the server only listens on localhost.

To stop the background instance, find and kill it:

```
netstat -ano | findstr :8787
taskkill /PID <pid> /F
```

## Data shape

One file, four lists — like four tables in a database:

```json
{
  "version": 2,
  "words": [
    {
      "id": "uuid",
      "es": "hacer",
      "key": "hacer",
      "pos": "verb",
      "dict": { "headword": "hacer", "pos": "verb", "senses": ["to do, perform, execute, carry out", "to make"] },
      "conj": {
        "gerund": "haciendo",
        "participle": "hecho",
        "present": { "source": "dictionary", "forms": ["hago", "haces", "hace", "hacemos", "hacéis", "hacen"] },
        "preterite": { "source": "dictionary", "forms": ["hice", "hiciste", "hizo", "hicimos", "hicisteis", "hicieron"] },
        "…": "imperfect, future, conditional, subjunctive, imperfectSubjunctive, imperative"
      },
      "auto": "do",
      "autoState": "ok",
      "gloss": "",
      "notes": "",
      "createdAt": 1789587435481,
      "updatedAt": 1789587447527
    }
  ],
  "sentences": [
    { "id": "uuid", "text": "No puedo hacer nada.", "source": "podcast ep. 12", "createdAt": 1789591190464, "updatedAt": 1789591190464 }
  ],
  "links": [
    { "wordId": "uuid", "sentenceId": "uuid", "kind": "manual" },
    { "wordId": "uuid", "sentenceId": "uuid", "kind": "blocked" }
  ],
  "groups": [
    { "id": "uuid", "note": "g vs v", "createdAt": 1793000000000, "updatedAt": 1793000000000 }
  ]
}
```

A word in a group lists it in its own `groupIds` field; a group doesn't list its words, so the two can't disagree.

`settings` holds anything you changed from the defaults, and is empty until then. There's no settings screen yet, so edit the file by hand (with the page closed) to change one:

- `conjugationSize` — the number of questions in one conjugation practice. Default `20`.
- `sessionSize` — the most words in one flashcard session. Default `80`.
- `speechLang` — the accent of the speaker buttons. Default `"es-ES"` (Spain); for example `"es-MX"` or `"es-US"` for Latin American Spanish. If the browser has no voice for it, any Spanish voice is used.

`links` holds **only your decisions** — words you pinned (`manual`) and matches you rejected (`blocked`). The links you see are:

```
(matched from the text  +  manual)  −  blocked
```

The matched ones are never stored, so they can never go stale. Rows point at ids, so renaming a word or editing a sentence doesn't break them.

`dict` is the copy of what the dictionary said when the word was saved. Nouns also get `gender` (`m`, `f` or `mf`), and nouns and adjectives get `forms` (plurals, feminines). `conj` is only present on verbs, and is plain enough to fix by hand. To add a sentence by hand, append it to `sentences` with any unique `id`; it links itself on the next load.

## Translation source

Meanings come from **Wiktionary** (English edition), via the extraction published at kaikki.org. Wiktionary text is licensed CC BY-SA.

For phrases and anything the dictionary doesn't have, MyMemory (`api.mymemory.translated.net`) fills in, with no API key and roughly 5000 characters per day. Requests go through the local server. If the quota runs out or the network is down the entry is marked `no translation` and gets a **retranslate** button.

## Dictionary

The dictionary is built once from Wiktionary's full data dump and stored in `data/dictionary.sqlite`, a normal SQLite file you can open in DBeaver or any SQLite tool:

```
entries(word, pos, gender, senses, forms, conj)   -- one row per headword and part of speech
forms  (form, lemma, pos, tags)                   -- every inflected form → its headword
```

For example, `SELECT * FROM forms WHERE form = 'hice'` shows it is the yo preterite of `hacer`.

To rebuild it, for example to pick up Wiktionary's weekly updates:

1. Download `https://kaikki.org/dictionary/raw-wiktextract-data.jsonl.gz` (about 2.9 GB) into `dictionary-source/`.
2. Run `node tools/build-dictionary.js dictionary-source/raw-wiktextract-data.jsonl.gz`. This takes a while and prints its progress.
3. Restart the server so it opens the new file. On Windows the build can't replace a file the running server has open; if it says so, stop the server, rename `dictionary.sqlite.tmp` to `dictionary.sqlite`, and start it again.

Your words keep their own copy of what the dictionary said when they were saved, so a rebuild changes nothing until you run **Check against dictionary** again. The download can be deleted after the build.

Without the dictionary file the app still works: words are saved as typed and translated by machine.
