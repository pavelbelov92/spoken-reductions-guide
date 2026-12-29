# Spoken Reductions & Connected Speech Guide (FR, ES, DE, JA, EN)

[![DOI](https://zenodo.org/badge/github/1516774307.svg)](https://doi.org/10.5281/zenodo.25759268)

**Connected speech reductions** are the sound changes (dropped vowels, elided consonants, and fused syllables) that happen when native speakers talk at everyday speed. They explain why learners who can read at B1 or B2 still miss common phrases in podcasts, films, and YouTube clips.

This open reference (**CC BY 4.0**) collects high-frequency spoken reductions across **French, Spanish, German, Japanese, and English**, a machine-readable CSV dataset (`data/reductions.csv`), and a repeatable 10-minute shadowing and self-dictation routine.

---

## Quick Navigation

- [1. French spoken reductions](#1-french-everyday-spoken-reductions)
- [2. Spanish sinalefa & dropped consonants](#2-spanish-sinalefa--dropped-consonants)
- [3. German enclitic pronouns & dropped endings](#3-german-enclitic-pronouns--dropped-endings)
- [4. Japanese casual contractions](#4-japanese-casual-contractions)
- [5. English weak forms, assimilation & flap T](#5-english-weak-forms-assimilation--flap-t)
- [The 10-minute connected speech routine](#the-10-minute-connected-speech-routine)
- [Dataset (`data/reductions.csv`)](#dataset)
- [FAQ](#faq)
- [Tools that support this workflow](#tools-that-support-this-workflow)

---

## 1. French (Everyday Spoken Reductions)

In casual spoken French, *ne* disappears from negation, mute *e* (*e caduc*) drops inside words, and subject pronouns fuse with common verbs.

| Written | Heard in fast speech | Meaning | What changed |
| :--- | :--- | :--- | :--- |
| Je ne sais pas | *Chépa / Chais pas* | I don't know | *ne* dropped; *je sais* merged into /ʃɛ/ |
| Je suis | *Chuis* | I am | Mute *e* dropped; /ʒ/ devoiced to /ʃ/ before /s/ |
| Il y a | *Ya* | There is / there are | *il* dropped; *y a* merged into one syllable |
| Tu as vu ? | *T'as vu ?* | Did you see? | Vowel *u* elided before *a* |
| Qu'est-ce qu'il se passe ? | *Skispass ?* | What's going on? | Vowel reduction + *il* elided before *se* |
| Il faut que j'y aille | *Faut qu'j'y aille* | I have to go | Impersonal *il* and mute *e* dropped |
| Pas de souci | *Pas d'souci* | No problem | Unstressed *e* in *de* dropped |

Practice with native clips: [French shadowing practice](https://shadowsub.com/shadowing/french) · [French dictation practice](https://shadowsub.com/dictation/french)

---

## 2. Spanish (Sinalefa & Dropped Consonants)

Spoken Spanish merges final and initial vowels across word boundaries (*sinalefa*) and weakens intervocalic *-d-* and syllable-final *-s-* across many dialects.

| Written | Heard in fast speech | Meaning | What changed |
| :--- | :--- | :--- | :--- |
| ¿Qué vas a hacer? | *¿Qué vas'acer?* | What are you going to do? | *a + ha* merged into one vowel (*sinalefa*) |
| Para comer | *Pa' comer* | To eat / for eating | *para* reduced to *pa'* in casual speech |
| Estoy cansado | *'Toy cansao* | I'm tired | Initial *es-* and intervocalic *-d-* dropped |
| Todo bien | *To' bien* | All good | Intervocalic *-d-* and final *-o* compressed |
| Nada más | *Na' más* | Nothing else / just | Intervocalic *-d-* dropped in *nada* |
| ¿Está bien así? | *¿'Tá bien así?* | Is this fine? | Unstressed initial *es-* dropped |
| Mi amigo | *M'iamigo* | My friend | Adjacent vowels glide into one syllable |

Practice with native clips: [Spanish shadowing practice](https://shadowsub.com/shadowing/spanish) · [Spanish dictation practice](https://shadowsub.com/dictation/spanish)

---

## 3. German (Enclitic Pronouns & Dropped Endings)

Everyday spoken German (*Umgangssprache*) drops final *-e* on first-person verbs, shortens *-en* endings to syllabic *-n*, and fuses pronouns onto verbs and prepositions.

| Written | Heard in fast speech | Meaning | What changed |
| :--- | :--- | :--- | :--- |
| Ich habe | *Ich hab* | I have | Final unstressed *-e* dropped |
| Gehen wir | *Gemma / Geh'n wir* | Let's go | *-en + wir* assimilated into one fused form |
| Haben wir | *Hamwa / Ham wir* | Do we have / we have | *-ben* assimilated to /m/; *wir* reduced to /va/ |
| Kannst du mal | *Kannste mal* | Can you just... | *du* reduced to unstressed *-te* |
| Ich weiß es nicht | *Ich weiß's nich* | I don't know | *es* cliticized; final *-t* in *nicht* dropped |
| Auf jeden Fall | *Auf jed'n Fall* | Definitely | Unstressed *e* in *-en* dropped |
| Ein bisschen | *'n bisschen* | A little bit | Indefinite article *ein* reduced to syllabic *n* |

Practice with native clips: [German shadowing practice](https://shadowsub.com/shadowing/german) · [German dictation practice](https://shadowsub.com/dictation/german)

---

## 4. Japanese (Casual Contractions)

Conversational Japanese (*kōgo*) contracts *te-form* auxiliaries and common particles so quickly that textbook parsing falls behind by two clauses.

| Written / Standard | Heard in casual speech | Meaning | What changed |
| :--- | :--- | :--- | :--- |
| 食べている (*tabete iru*) | 食べてる (*tabeteru*) | Eating / is eating | *i* in *iru* dropped |
| 食べてしまう (*tabete shimau*) | 食べちゃう (*tabechau*) | End up eating | *te shimau* contracted to *chau* |
| 飲んでしまう (*nonde shimau*) | 飲んじゃう (*nonjau*) | End up drinking | *de shimau* contracted to *jau* |
| しておいて (*shite oite*) | しといて (*shitoite*) | Do it in advance | *te o-* merged into *to-* |
| 行かなければ (*ikanakereba*) | 行かなきゃ (*ikanakya*) | Have to go | *kereba* contracted to *kya* |
| というのは (*to iu no wa*) | ってのは / っていうのは (*ttenowa*) | As for / what is called | *to iu* reduced to *tte* |
| ではない (*de wa nai*) | じゃない (*janai*) | Is not | *de wa* contracted to *ja* |

Practice with native clips: [Japanese shadowing practice](https://shadowsub.com/shadowing/japanese) · [Japanese sentence mining](https://shadowsub.com/sentence-mining/japanese)

---

## 5. English (Weak Forms, Assimilation & Flap T)

English is stress-timed: function words shrink toward a schwa (/ə/), *t/d* before *y* palatalize, and intervocalic *t* turns into a quick flap in North American speech.

| Written | Heard in fast speech | Meaning | What changed |
| :--- | :--- | :--- | :--- |
| Did you eat yet? | *Didja eat yet?* | Did you eat yet? | /d/ + /j/ assimilated into /dʒ/; *you* reduced |
| What are you doing? | *Whatcha doing?* | What are you doing? | *what are you* compressed into two syllables |
| Going to | *Gonna* | Going to (future) | *-ing to* reduced before a verb |
| Want to | *Wanna* | Want to | *t* elided between /n/ and unstressed *to* |
| Let me see | *Lemme see* | Let me see | /t/ assimilated to following /m/ |
| Kind of / Sort of | *Kinda / Sorta* | Kind of / sort of | Final /v/ in *of* dropped before consonants |
| Water / Better (US) | *Wader / Bedder* | Water / better | Intervocalic /t/ pronounced as alveolar flap /ɾ/ |

Practice with native clips: [English dictation practice](https://shadowsub.com/dictation/english) · [English shadowing practice](https://shadowsub.com/shadowing/english)

---

## The 10-Minute Connected Speech Routine

You do not need graded audio to train these patterns. Any 60-to-90-second clip of natural conversation with accurate target-language captions works.

1. **Blind pass (2 min):** Listen to a 60-second segment without subtitles. Note the 3 to 5 lines where words blurred together.
2. **Self-dictation check (3 min):** Replay one missed line twice and type or write what you actually heard, then reveal the target-language caption. Mark the exact sound that vanished or merged (for example, *je suis* -> *chuis* or *para* -> *pa'*).
3. **Line-by-line shadowing (4 min):** Pause after each line, speak it aloud matching the speaker's rhythm and reductions, and record yourself on the tricky lines. Play the speaker's audio right next to your recording to hear timing and intonation gaps.
4. **Full re-listen (1 min):** Play the whole 60-second clip again without captions. Lines that sounded like a single blur five minutes earlier now separate cleanly into words.

Further reading: [Shadowing technique guide](https://shadowsub.com/guides/shadowing-technique) · [Shadowing vs. chorusing](https://shadowsub.com/guides/chorusing-language-learning)

---

## Dataset

All 35 reduction pairs are available in UTF-8 CSV format at [`data/reductions.csv`](data/reductions.csv) with columns:

`language,written,spoken_heard,meaning_en,phonetic_process,category`

Teachers and learners can import `data/reductions.csv` directly into Anki, spreadsheets, or classroom handouts under **CC BY 4.0**.

---

## FAQ

### Why can I read at B2 but still miss everyday spoken language?
Reading trains visual word recognition with spaces between words. Real speech removes word boundaries through elision, assimilation, and weak forms, so your ear searches for textbook shapes that the speaker never pronounced. Short dictation checks on 3-to-5-second clauses isolate connected-speech gaps from vocabulary gaps.

### How long should a daily shadowing session be?
10 to 15 minutes of focused work on a single 60-to-90-second clip beats an hour of passive repeating. Shadowing taxes phonological working memory and articulation, so stopping before fatigue keeps rhythm and intonation accurate.

### What is the difference between shadowing and chorusing?
In **shadowing**, you speak a fraction of a second behind a continuous clip (or repeat one short line right after hearing it) to train listening-to-speaking fluency. In **chorusing**, you loop one 2-to-4-second sentence 20 to 40 times in exact sync with the speaker to lock in pitch and cadence. Full comparison: [Shadowing vs. chorusing](https://shadowsub.com/guides/chorusing-language-learning).

### Can you practice shadowing with regular YouTube videos?
Yes. Conversational vlogs, street interviews, and comedy dialogues with human-checked captions (rather than unedited auto-captions) give you real reductions, overlapping speech, and natural tempo.

---

## Tools That Support This Workflow

You can run the 10-minute loop with several setups depending on how much manual audio editing you want to do:

- **Manual desktop setup:** Slice clips and insert silent gaps in [Audacity](https://www.audacityteam.org/), or use A-B loop in VLC alongside a transcript.
- **Spaced repetition:** Save lines you missed into [Anki](https://apps.ankiweb.net/) with audio so the same reduction comes back a week later.
- **Browser and web workflow:** [ShadowSub](https://shadowsub.com/) *(disclosure: I build it)* pauses YouTube videos, podcasts, or your own audio/video files after each phrase for shadowing and dictation, records your voice next to the speaker, and exports saved lines to Anki ([YouTube to Anki](https://shadowsub.com/tools/youtube-to-anki)). The free tier covers 60 minutes per month of new practice across library videos and your own videos, plus Anki export up to 40 cards per deck, without creating an account.

---

## References & Sources

- **French phonology:** Grevisse, M. *Le Bon Usage* (accounts of French *e caduc* deletion and *ne* omission in spoken corpora).
- **Spanish connected speech:** Real Academia Española / ASALE, *Nueva gramática de la lengua española* (*sinalefa* and lenition of intervocalic */d/*).
- **German reductions:** *Duden Band 6: Das Aussprachewörterbuch* (conversational reductions and enclitic pronouns).
- **Japanese contractions:** Standard spoken Japanese (*kōgo*) grammar references on *te-form* contractions (*-teru*, *-chau*, *-toite*).
- **English connected speech:** Roach, P. *English Phonetics and Phonology* (weak forms, elision, assimilation).

## License

This guide and [`data/reductions.csv`](data/reductions.csv) are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE) license.
