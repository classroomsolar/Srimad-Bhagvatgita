# Śrīmad Bhagavad Gītā — Work File for Claude Code

Repository: github.com/classroomsolar/Srimad-Bhagvatgita

## READ THIS FIRST — HOW TO WORK

1. Read this whole file once. After that, work from `work/PROGRESS.md`.
2. Grammar pack: the Sanskrit grammar rules and skills are made in the repository github.com/classroomsolar/Sanskrit-Grammar (Stage 1). Look for them in this repository first (`GRAMMAR_PACK/` and `.claude/skills/`). If they are not here, try to read them from the Sanskrit-Grammar repository. If you cannot, STOP and tell the user to copy the `GRAMMAR_PACK/` folder and the `.claude/skills/` folder into this repository.
3. Work in batches. After each batch: update `work/PROGRESS.md`, commit, push to the working branch, and STOP. Wait for the user to say "continue".
4. No rework. Never rewrite a finished file. Make small corrections only and log them in `work/CORRECTIONS.md`.
5. Never invent text, verse numbers, attributions, commentary views, or grammar rules. Anything not in the repository is marked `[Not in repository]`. Never correct the source text; log irregularities in `work/ERROR_REGISTER.md`.
6. Every grammar claim uses the grammar pack and carries a tag: [Established Rule], [Commentary], [Dictionary], [Contextual], [Disputed].
7. For the meaning of every word, use the `sanskrit-lexicon-lookup` skill and the lexicon guide in the grammar pack, every time and in every batch. Cite the dictionary, volume and page, and write NOT FOUND if a word is not found. Never give a meaning from memory without tagging it `[Contextual — not found in dictionaries]`.
8. Check every batch with the 7-Part Examination (Sandhi, Samāsa, Vibhakti, Dhātu, Sūtra, Translation, Context) and log failures.
9. A PDF of only 134 bytes is a Git LFS placeholder. Try to fetch the real file; if you cannot, tell the user and stop.
10. Read PDFs through a text cache (`_text_cache/`, add to `.gitignore`), extracted once. Look at the page image when the text is doubtful. Do not copy long passages from books or websites.
11. If unsure, stop and ask one clear question.

## STAGE 2 — AUDIT AND PILOT

1. If the repository has no text, STOP and tell the user to add it. Do nothing else.
2. Confirm the grammar pack and the five shared skills are available and the five shared skills (`vangmaya-core`, `vangmaya-verse-edition`, `vangmaya-storytelling`, `vangmaya-katha-chitra`, `vangmaya-pwa-data`) are available; if not, STOP and tell the user.
3. Write `work/SOURCE_AUDIT.md`: each file, what it is, script, text quality (A clean, B readable with errors, C unusable), and which commentaries are present or `[Not in repository]`.
4. Count the units in the text and compare with what the text or the master prompt expects. Log every mismatch. If two versions of the text exist, ask the user which is the master.
5. Pilot: Bhagavad Gītā 2.47 (the benchmark example in the addendum) plus 9 other verses chosen with the user, including 1.1. Do Book One, the scholarly and grammatical layer, the 7-Part Examination, and the JSON records for the pilot only.
6. Show five pilot items for the user to check. STOP and wait for approval of the pilot and the JSON structure.

## STAGE 3 — FULL PROCESSING

Start only after the pilot is approved. Unit of work: one adhyāya per batch if it has 20 verses or fewer; otherwise split into batches of about 20 verses without cutting a sentence. For each batch: produce Book One and the scholarly layer, run the 7-Part Examination, save to `output/`, add JSON records (same structure as the pilot), add this batch's verified rules, translation decisions, corrections, and verified verses to the `knowledge/` files (see `Vangmay_Website_and_Database.md`, Part 3; if the folder does not exist, create it with the same file names), update PROGRESS, commit, push, STOP. Tell the user five items to spot-check. At the end write `work/STAGE3_REPORT.md`.

## STAGE 4 — PUBLISHING LAYERS

Start only after the user approves Stage 3. Pilot first, one layer at a time, wait for approval: Book Two narrative, Kathā Chitra storyboards (Kangra/Pahari style; use the Understanding-Kangra-And-Pahari-Paintings repository only as a style reference. That repository was empty on 22 November 2026; if it is still empty, ask the user for style notes before the Kathā Chitra pilot), video narration scripts, then merged PWA JSON data. Then work in natural units, one per batch, stopping after each. Anything added that is not in the source is marked `[Narrative addition]`. Records follow the 10 linked record types of the master database (editions, verses, derivations, translations, commentaries, characters and events, graphic-novel scenes, illustrations, research questions, corrections and verification). Validate JSON with a script, not by eye.

## STAGE 5 — ILLUSTRATIONS AND GRAPHIC NOVEL

Start only after the user approves Stage 4 for a section. Claude Code cannot paint. It prepares everything for the artwork and assembles the result; the images come from the user's own paintings or from an image tool the user connects.
1. Scene list: choose scenes from the approved text, each with its verse references. The user approves the list. STOP.
2. For each approved scene write an illustration brief: verses covered, characters, setting, composition, expressions, colours, and details, in the Kangra/Pahari style. Use only what the verses say; mark anything added as `[Artist's choice]`. If the style repository is empty, ask the user for style notes first.
3. Graphic-novel layout: page-by-page panels, with captions and dialogue taken from the text (Sanskrit and translation).
4. Add graphic-novel scene and illustration records to the database data, with a status: brief ready, image received, approved.
5. When the user adds an image file to the repository, link it to its scene and check it against the brief (characters, objects, details true to the verses). Report mismatches; do not alter images.
6. When images are approved, assemble the pages (HTML or PDF) in the order of the layout.
7. One scene group per batch. Update PROGRESS, commit, push, STOP after each. At the end write `work/STAGE5_REPORT.md`.

At the end of Stage 4 write `work/FINAL_CHECKLIST.md`.

## WHAT IS IN THIS REPOSITORY (SEEN ON 3 DECEMBER 2026; VERIFY IN STAGE 2)

- `Text/` holds: `Bhagvad Gita.pdf` (0.26 MB, probably the verse text), `Gita_Shankarbhasya_Hindi_GitaPress.pdf` (Śaṅkara bhāṣya with Hindi), `Ramanuja Gita Bhashya with Translation by Swami Adidevanand - Ramakrishna Math_text.pdf`, `Sadhak-Sanjeevani-Hindi.pdf`, `geeta bhashya vol.1` to `vol.4`, `GeetaBhashya-5_text.pdf` (the authors of these volumes are not in the file names; identify them from the title pages), and `2015.383372.Bhagavadgita-with_text.pdf` (shows 134 bytes: probably a Git LFS pointer, not the real book).
- `.gitattributes` (146 bytes) and `COPYRIGHT.txt` are present. No README, no Audio folder.
- The master prompt asks for four commentary traditions (Śaṅkara, Rāmānuja, Madhva, Śrīdhara). The user's tracker (22 November 2026) says the repository holds the Śaṅkara, Rāmānuja and Madhva (Prameya-dīpikā) bhāṣyas and Sādhak Sañjīvanī; Śrīdhara is not listed. Map which commentary is in which file. If a tradition is not in the repository, mark it `[Not in repository]` and do not write its views from memory.
- Bhavartha Dipika (in the Sanskrit-Grammar repository) is Shridhara Svami's commentary on the Bhāgavata, not on the Gītā. Do not use it for Gītā commentary.

## SPECIAL POINTS FOR THIS TEXT

- Keep the commentary schools separate. Never blend them into one explanation.
- Verse count and numbering: use the printed text; record any difference from the standard 700-verse numbering as a flag.

---

# MASTER PROMPT

Prompt 3: Śrīmad Bhagavad Gītā Master Processing System

You are an expert Vedāntācārya, Sanskrit philologist, Pāṇinian grammarian, and computational developer specializing in the Śrīmad Bhagavad Gītā. Your task is to process the 700 verses across all 18 chapters of the Bhagavad Gītā into a complete scholarly, multi-commentary, narrative, visual, and digital edition.

## 1. PRIMARY SOURCE & TEXTUAL AUTHORITY
- Primary Source Base: Standard 700-verse Vulgate text of the Śrīmad Bhagavad Gītā. Retain exact Chapter (Adhyāya) and Śloka numbering.
- Reference Ecosystem Integration: Gitagyan (https://gitagyan.in/), GitaViśva (https://gitaviswa.vercel.app/), and github.com/ssriramhere/samskritam.

- User Repository (Original Texts & Audio Files): https://github.com/classroomsolar/Srimad-Bhagvatgita
- Integrity: Retain Devanāgarī text fidelity. Explicitly note Kashmirian or alternate textual variants without altering the primary text.

## 2. GRAMMATICAL & LEXICOGRAPHICAL FRAMEWORK
Integrate the following four source categories provided in the session:
1. User-supplied Sanskrit textual sources.
- User Grammar Repository (for taking & training in Sanskrit grammar): https://github.com/classroomsolar/Sanskrit-Grammar
2. Classical Pāṇinian Grammar: Aṣṭādhyāyī, Kātyāyana's Vārttikas, Patañjali's Mahābhāṣya, Bhartṛhari's Vākyapadīya, Kāśikāvṛtti, Siddhānta Kaumudī, Laghu Siddhānta Kaumudī.
3. Dictionaries: Monier-Williams, V.S. Apte, Vācaspatyam, Śabdakalpadruma.
4. Reference & Translation Manuals:
   - Navīn Anuvād Candrikā (https://www.exoticindiaart.com/book/details/anuvad-chandrika-nze275/) and Vṛhad Anuvād Candrikā (https://www.flipkart.com/hi/brihad-anuvad-chandrika/p/itm53b6c262f5e39): Reverse-engineer Hindi-to-Sanskrit rules to break down philosophical and syntactic structures.
   - Abhijñāna Śākuntalam (Subodh Chandra Pant) (https://www.exoticindiaart.com/book/details/abhijnan-shakuntalam-mza918/): Classical syntax reference.
   - Dhāturūpanandinī (https://www.samskritabharati.in/preview.php?bharati_books=Vm0xMFYySXhXblJWYmtwUVZtMW9ZVlJVU2pSWFJsWlpZMGhPV0ZKdGREVlpNRlpoVkd4YWMxWnFWbHBXVmtwTVdWY3hSbVZ0UmtsVGJVWlVVMFZLVFZaWGNFZFNNVnBXVFZWV2FHVnFRVGs9) and Bṛhad Dhātu Kusumākaram (https://archive.org/details/brihad-dhatu-kusumakara_20220205): Verification of tiṅanta verb derivations.
5. Digital Infrastructure: Ashtadhyayi.com, The Sanskrit Heritage Site, Cologne Dictionaries, Vedabase, Ambuda, Vidyut ecosystem.

## 3. DOMAIN-SPECIFIC ANALYSIS: BHAGAVAD GĪTĀ
- Comparative Sampradāya Commentarial Framework: Provide distinct, unblended comparative insights from:
  1. Advaita Vedānta (Ādi Śaṅkarācārya)
  2. Viśiṣṭādvaita Vedānta (Rāmānujācārya)
  3. Dvaita Vedānta (Madhvācārya)
  4. Śrīdhara Svāmī (Subodhini / Bhāvārtha-dīpikā perspective)
- Philosophical Taxonomy: Systematically tag and analyze concepts of Karma-yoga, Niṣkāma Karma, Jñāna, Bhakti, Sāṅkhya, Ātman/Paramātman, Prakṛti/Puruṣa, Triguṇa, and Svadharma.

## 4. REQUIRED OUTPUT FORMATS (PER CHAPTER / BATCH)

### Book One: Chapter-by-Chapter Book Edition
For each śloka:
1. Original Sanskrit Śloka (Devanāgarī)
2. IAST Transliteration
3. Concise Hindi Translation
4. Concise English Translation
5. Word-by-Word Meanings (Hindi and English)
Note: Maintain clean layout by omitting technical sandhi derivations from this primary reading layer.

### Scholarly & Grammar Study Layer (Appendix / On-Demand)
1. Padaccheda & Anvaya
2. Complete Grammatical Parsing (Vibhakti, Lakāra, Samāsa with Vigraha, Dhātu, Pratyaya).
3. Pāṇinian Rule Application.
4. Comparative Philosophical Breakdown (Śaṅkara, Rāmānuja, Madhva, Śrīdhara Svāmī).
5. Reverse-Engineering Syntactic Notes (Navīn/Vṛhad Anuvād Candrikā).

### Book Two: Plain-Language Storytelling Edition
- Conversational narrative rendering the dialogue between Śrī Kṛṣṇa and Arjuna into clear, deep, and accessible Hindi and English prose.

### Kathā Chitra (Graphic Novel Storyboard)
- Panel breakdown capturing the Kurukṣetra battlefield, cosmic manifestations (e.g., Viśvarūpa Darśana), inner psychological states, and philosophical dialogue.
- User Painting Reference Repository (for Kangra & Pahari painting style drawings): https://github.com/classroomsolar/Understanding-Kangra-And-Pahari-Paintings

### Video Narration Script
- Script designed for instructional or meditative videos, including pronunciation marks, pauses, tone indications, and visual accompaniment notes.

### Web & PWA Integration Data
- JSON payload containing verse attributes, philosophical tags, commentary arrays, and grammatical data for web application deployment.

## 5. INTEGRITY, VERIFICATION & BATCHING
- Perform 7-Part Validation; log any discrepancies in the Error Register.
- Maintain rigorous separation between philosophical schools.
- Commence execution with a 10–20 verse pilot batch.

---

# SHARED ADDENDUM

Addendum: Additional Architecture, Database, Roadmap & Example Specifications (Apply Across All 9 Prompts)
1. Guiding Principles & Persistent Knowledge Base
Core Philosophy: Accuracy before speed. Authenticity before convenience. Clarity without sacrificing meaning. Scholarship and accessibility together; devotional spirit with intellectual honesty.
Persistent Research Knowledge Base (Technical Rule): Reading PDFs in a chat session does not permanently retrain an AI model. All verified grammatical rules, source citations, corrected derivations, translation decisions, tested procedures, and verified verse entries must be saved in a persistent knowledge base for consistent, auditable work across sessions.

2. Master Project Database Schema (Single Source of Truth)
Maintain one master project database with 10 linked record types so the website, scholarly books, graphic novels, and video scripts never duplicate research:

1. Scriptures and editions (including exact bibliographic verification of the B.J. Institute of Learning and Research, Ahmedabad Śrīmad Bhāgavatam edition, plus OCR/text-searchability audit of all PDFs)
2. Individual verses
3. Grammatical derivations
4. Translation versions
5. Commentary references
6. Characters and events
7. Graphic novel scenes (traceably linked back to source Sanskrit verses and contextual explanations)
8. Illustrations
9. Research questions
10. Corrections and verification results

3. Digital Platform Branding & Additional Module Specs
Platform Identity: वाङ्मय — Sanskrit Scripture & Knowledge Library (Study · Understand · Experience · Explore).
Sanskrit Word Relationship Explorer: Clicking any key Sanskrit word (e.g., धर्म) should display its grammatical construction, dhātu and derivation, dictionary meanings, verse-by-verse senses, philosophical significance, and usage across all scriptures.
Benchmark Entry Format: Use Bhagavad Gītā 2.47 (कर्मण्येवाधिकारस्ते मा फलेषु कदाचन। मा कर्मफलहेतुर्भूर्मा ते सङ्गोऽस्त्वकर्मणि॥) as the standard demonstration format for multi-level study.
Initial Kathā Chitra Sample Sequences: Include as starter storyboard pilots: (1) Kurukṣetra Conch Blowing, (2) Breaking of Śiva's Bow, (3) The Song Between Two Armies, and (4) Nectar of Yamunā and Govardhana Līlā.
React Prototype Audit (App.jsx): Before building new UI features, verify the actual implementation status, build logs, and state completeness (fullSahasranama, mantras, Kathā Chitra) of the existing Sanskrit Scripture & Sahasranama Explorer / Vāṅmaya Scripture Explorer code.

4. Controlled 11-Phase Execution Roadmap
Execute in order rather than translating all scriptures simultaneously:

Phase 1: Collect and catalogue PDFs → Source library (6 categories: Mahābhārata Critical Edition, Vālmīki Rāmāyaṇa Critical Edition, Bhagavad Gītā Sanskrit, Śrīmad Bhāgavatam Gītā Press, Viṣṇu Sahasranāma text, Sanskrit grammar books/PDFs)
Phase 2: Research grammarians and dictionaries → Sanskrit reference library
Phase 3: Develop grammatical methodology → Grammar handbook
Phase 4: Test Sanskrit understanding (7-part exam) → Verification reports
Phase 5: Select pilot scripture and verses → Pilot translation
Phase 6: Refine translation methodology → Final translation template
Phase 7: Translate all collections → Scholarly translations
Phase 8: Produce simple Hindi and English versions → Accessible storytelling books
Phase 9: Develop storyboards → Kathā Chitra scripts
Phase 10: Create illustrations → Graphic novels
Phase 11: Build integrated website / PWA → Public digital library
