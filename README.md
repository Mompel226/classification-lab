<div align="center">

<h1>🌳 &nbsp;Classification Lab</h1>

**Cambridge IGCSE Biology 0610 · Topic 1 — Characteristics and classification**

[![Open the lab](https://img.shields.io/badge/▶_Open_the_lab-0969DA?style=for-the-badge&logoColor=white)](https://nlcsbiology.com/classification-lab/)

![10 stations](https://img.shields.io/badge/10-stations-3D7A54)
![64 questions](https://img.shields.io/badge/64-questions-8F5D09)
![Marks itself](https://img.shields.io/badge/questions-mark_themselves-0B6A8C)
![No sign-up](https://img.shields.io/badge/students-no_sign--up_needed-6FA287)

by **Dr Daniel Mompel Riera**

</div>

![The Classification Lab: the tree of life on the left, a station open on the right](docs/img/screen.jpg)

---

## What a student does

Click a branch of the tree and work through that group: the features that put an organism
there, in the wording the exam wants, and questions that say right or wrong — never the answer.

|  |  |
|---|---|
| 🌳 **10 stations** | alive? · naming and grouping · DNA and the tree · keys · the five kingdoms · vertebrates · arthropods · plants · viruses · the drawings |
| 🔑 **Dichotomous keys** | use one to name an organism, then **build** one — a Paper 6 skill you can practise nowhere else |
| ✍️ **64 questions** | fill the gaps · drag & drop · multiple choice · put in order · match up · sort into groups · **tick a grid** · **click the picture** |
| ✏️ **Biological drawing** | pairs of drawings of the same specimen, one that scores and one that does not — decide which, and why |
| 🐛 **Real organisms** | photographs to look at and count from: limbs, wings, antennae, body sections |
| 📖 **A shared glossary** | one wording per term, the same in every lab; press 한국어, 中文 or 日本語 to see each word's name in Korean, Chinese or Japanese (the definitions stay in English) |
| 🗣 **Command phrases** | a button beside the glossary: what the words after the command word ask for (*State why* wants a reason, *Describe the results* none), one line a phrase, each with a real exam question |
| 🎓 **IB and beyond, your choice** | a switch at the top of every station's Learn tab, *Show IB and beyond the syllabus*: on the first time a pupil opens the lab; turned off, it hides the IB lines and the ideas beyond the IGCSE syllabus, and the lab remembers the choice |
| ✏️ **Typed answers** | hyphens and spaces do not count (*semi-permeable* = *semipermeable*); the right word with another ending or a small spelling slip counts as right, shown in amber with a short note so the pupil puts it right; a word that could be another term is never accepted by its sound |

> [!NOTE]
> **The right answers are stored only as scrambled fingerprints.** The lab can tell a student they
> are wrong, but its questions cannot show what *right* is. The explanations of the multiple-choice
> options are published with the lab, scrambled, for the pupils whose teacher gives them the Accommodation:
> each sees an explanation after a second wrong try. Someone who unscrambles them could learn an
> answer. How that works is explained below.

## Where it sits

Behind the [Life on Earth Hub](https://nlcsbiology.com/life-on-earth-hub/), one shelf of the
[Biology Hub](https://nlcsbiology.com/biology-hub/) — the front door to every Biology app
here. The **← Life on Earth** button goes back up, and a group on that hub's tree opens the
matching station here.

> [!TIP]
> **Want your students' scores in a spreadsheet of your own?**
> Set it up once, for every lab at the same time:
> **[Would you like to see how your students are doing?](https://github.com/Mompel226/biology-hub#-would-you-like-to-see-how-your-students-are-doing)**

<details>
<summary><b>Behind the scenes</b> — how this lab works, in plain English</summary>

<br>

**One tree, two places.** The tree of life is not a picture — it is drawn by the page from a
single written description of the groups: what belongs under what, and the features of each.
That same description is used by the [Life on Earth Hub](https://nlcsbiology.com/life-on-earth-hub/),
so both draw exactly the same tree and correcting it once corrects it in both. The little animal
silhouettes come from PhyloPic, are free to use, and are built into the page so it opens without
fetching anything.

**Why the right answers are not in the page.** This is the part worth understanding.

Anything a web page can show, a student can find by digging around in it. So the answers are
never sent to the student at all. Instead, each question carries a *scrambled fingerprint* of
its answer. When a student answers, the page scrambles what they did in exactly the same way and
compares the two fingerprints. The same answer always makes the same fingerprint, so a match
means they were right.

Scrambling only works one way — you cannot start from a fingerprint and work back to the answer.
So no fingerprint can say what the right answer is. It can only ever say *not that one*.

The real answers live in one file on my own computer, which is never published.

**The one exception: the explanations (since 8 October 2026).** For a pupil whose teacher has
switched on the Accommodation, the page fetches `js/data/whys.js` and, after a second, different
wrong try at a multiple-choice question, shows the explanation of each option they chose. That file
is public like every file here and scrambled with a key the page itself carries, so it is not a
secret: no other pupil's page fetches it, but someone who unscrambles it by hand could learn which
options are right.

**Two kinds of question that only this lab has.** Ticking a grid of features, and clicking the
right part of a photograph. The machinery that runs questions is shared with every other lab, so
rather than making a private copy of it (which would then need fixing twice for ever), this lab
*adds* its two new kinds onto the shared machinery when it loads. Any future lab can add its own
the same way.

**The answers for teachers (since 18 November 2026).** `js/data/answers.lock.json` holds this lab's answers and
explanations, **locked** (AES-256 encryption). The lab's pages never load it. Only the Biology Hub's teacher page opens it,
when a teacher presses **Show the answers** on Homework analysis, with a key kept in the labs script's settings and on the
author's computer, never in this repository. Without that key the file cannot be read. How it works, and what it means for a
school running its own copy: the Biology Hub's README, *Teacher mode, and the teacher page*.

**What is shared with the other labs.** Drawing a question, handling the dragging, the marking,
the glossary and the tree are all kept in one place and copied in whenever a lab is rebuilt, so
a fix reaches every lab at once. What belongs to this lab alone is its content: the 10 stations,
the 64 questions, and the pictures.

**Rebuilding it** (only needed if you change the content). One command reads the master file
with the answers in it and writes out the published version with only the fingerprints. It
refuses to finish unless every answer still marks correctly.

The `tools/` named here stay on Daniel's computer: they are not in this repository (since 18 Oct 2026).

```
node tools/build.mjs
```

**Copying it for your own school.** Everything the page needs is in this repository, so a copy
runs straight away. You cannot change the questions, because the file with the answers was never
published. If you just want to use the lab, send your students the link — there is nothing to
copy.

Picture credits: [`assets/photos/CREDITS.md`](assets/photos/CREDITS.md) and
[`assets/silhouettes/manifest.json`](assets/silhouettes/manifest.json).

Pronunciation: the 🔊 UK and 🔊 US buttons beside the hard words play the Cambridge Dictionary's own recordings from its website (© Cambridge University Press & Assessment; nothing of theirs is stored here), with Wikimedia Commons recordings as the backup: [`assets/say/CREDITS.md`](assets/say/CREDITS.md).

</details>

Made by **Dr Daniel Mompel Riera** ·
[dmompelriera@nlcsjeju.kr](mailto:dmompelriera@nlcsjeju.kr)

## Licence

| What | Licence |
|---|---|
| **The software** — everything that runs: JavaScript, Apps Script, Python, Swift, HTML structure, CSS, build tools | [AGPL-3.0](LICENSE) |
| **The teaching material** — question text, explanations, diagrams and images I made, wherever they are stored | [CC BY-NC-SA 4.0](LICENSE-CONTENT) |

**In plain English.** Use it, change it, run it for your students — free, and you never need to ask.
If you change the software and let anyone else use it, *including over a network*, you have to publish
your source under the same licence. You may not sell the teaching material or use it commercially, and
the credit has to stay.

**Not covered:** third-party images and media keep their own licences — see the picture credits.

© 2026 Dr Daniel Mompel Riera. I hold the copyright, so I can grant other terms: if you want to use any of
this commercially, ask me at <dmompelriera@nlcsjeju.kr>.
