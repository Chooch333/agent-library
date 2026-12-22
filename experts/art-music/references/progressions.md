# Art and music: skill map and anchor records (light)

Read by the art-music seat; the anchor-record format is also read by history-geography, which places each anchor on the timeline and map. Checked 2026-11-30. Every line here is **field ·** practice from the sources at the end unless marked **Claude ·** (this seat's judgment) or **Charles ·**. Charles wants this corner light ("not a significant part of the app", 2026-11-30, quoted in team note EB-494), so the map is short on purpose: about a dozen skills for visual art and a dozen for music, mostly looking and listening (the National Core Arts Standards' Responding and Connecting processes), some making (Creating), none of performing for an audience.

## How the map works
- **Backbone.** The National Core Arts Standards (NCAS) give eleven anchor standards across four processes: Creating (1 to 3), Presenting/Performing/Producing (4 to 6), Responding (7 to 9) and Connecting (10 and 11). Grade-level wording (for example California's 5.VA:Re7.2, "Identify and analyze cultural associations suggested by visual imagery", and New York's music grid) only gives grade bands, not prerequisites.
- **How the gap is filled (Claude ·).** The order below is drawn from the way the grade-band wording grows (explore and describe, then demonstrate and describe, then explain, then compare and cite evidence) and, for musical form, from Open Music Theory's chapter order (phrase-level units first, large forms after). Each skill names the skills it builds on.
- **Charles's rules over all of it (Charles ·, Dean walk-through, 2026-11-30).** Easy start, no grade ceiling, interest leads, test-outs under the rule he sets for every subject. **Claude ·** no weekly floor for this subject (the walk-through's floors name only math, science, history and geography, storytelling and writing).
- **Entry point (Claude ·).** Skills open when an anchor on the history timeline calls for them, or when a boy asks; nothing here is pushed on a schedule.
- **Weighting.** Responding and Connecting carry the map; Creating appears only where trying it teaches the looking or listening skill. Presenting/Performing is left out for a light subject (Claude ·).

## Visual art
| ID | Skill | NCAS process (anchor) | Builds on |
|---|---|---|---|
| VA1 | Look closely and describe what is there before saying what it means | Responding (7) | — |
| VA2 | Name the elements he sees: line, shape, colour, value, texture, space | Responding (7) | VA1 |
| VA3 | Colour mixing: paint mixes from the painters' red, yellow and blue; light from red, green and blue; printing from cyan, magenta and yellow; know which system he is in | Responding (7); Creating (2) | VA2 |
| VA4 | Colour is relative: the same colour looks different beside different neighbours (Albers) | Responding (7) | VA3 |
| VA5 | Balance: symmetrical and asymmetrical, as the distribution of visual weight | Responding (7) | VA2 |
| VA6 | Emphasis and movement: find what catches the eye first, how the artist set it apart, and the path the eye takes | Responding (7) | VA5 |
| VA7 | Composition as a whole: pattern, repetition, rhythm, proportion, variety, unity working together | Responding (7) | VA6 |
| VA8 | Interpret: say what a work is about and support it from what he sees | Responding (8) | VA6 |
| VA9 | Context: place a work in its time, place and society, and say what in it tells him so | Connecting (11) | VA1; history-geography's timeline-reading skills |
| VA10 | Compare: two works from different lanes or periods, how and why they differ | Connecting (11); Responding (7) | VA7, VA9 |
| VA11 | Judge with criteria: give a judgment of a work with named criteria and evidence, not taste alone | Responding (9) | VA8 |
| VA-C1 | Make: a small composition that sets up a chosen balance and focal point | Creating (1 to 3) | VA5, VA6 |
| VA-C2 | Make: a colour study that makes one colour look like two | Creating (2) | VA4 |

## Music
| ID | Skill | NCAS process (anchor) | Builds on |
|---|---|---|---|
| MU1 | Beat and tempo: find the steady beat and say whether it is fast or slow | Responding (7) | — |
| MU2 | Rhythm: long and short sounds against the beat; patterns that repeat | Responding (7); Creating (1) | MU1 |
| MU3 | Melody: direction (up, down, same), step and leap | Responding (7) | MU1 |
| MU4 | Expressive qualities: dynamics, tempo, timbre, articulation, and what they do to the feeling | Responding (8) | MU1 |
| MU5 | Phrase and cadence: hear where a musical thought ends | Responding (7) | MU2, MU3 |
| MU6 | Same and different: label sections by letter (A, B) from repetition and contrast | Responding (7) | MU5 |
| MU7 | Song forms: strophic, AABA, verse-chorus; core sections (verse, chorus, bridge) and framing ones (intro, outro); hear a boundary from lyrics, an arrival, a change in instruments or volume, or a return | Responding (7) | MU6 |
| MU8 | Larger forms: binary, ternary, rondo; sonata as a stretch only | Responding (7) | MU6 |
| MU9 | Phrase shapes, stretch only: sentence and period | Responding (7) | MU5 |
| MU10 | Context: the music's role and meaning in its culture, time and place | Connecting (11) | MU4; history-geography's timeline-reading skills |
| MU11 | Judge with criteria: evaluate a piece or performance with named criteria, citing evidence | Responding (9) | MU4, MU6 |
| MU-C1 | Make: a short rhythm or tune with a clear repeat and a contrast | Creating (1 to 3) | MU2, MU6 |

Blues-based schemas appear in Open Music Theory's popular-music part (7.8) but were not opened in this run; add them only after the seat reads that chapter.

## Anchor records (the hand-off to history-geography)
One record per anchor work, kept once and read by both seats (Claude ·). art-music owns the maker, work, attribution, date, date certainty, place made, why it matters and media fields; history-geography owns timeline_lane and where the record sits on the timeline and map, and reads the date and place from the record. art-music proposes a lane or writes "none fits"; history-geography decides it. Where either seat doubts a date or place, the cited source decides and the record is corrected, never copied (Claude ·, team note EB-494 fit flag).

**Fixed format** (every field required unless marked optional):

```yaml
id: <short-slug>
maker: <name as the holding museum or source gives it>
attribution: secure | attributed | workshop-of | follower-of | anonymous
work: <title as the holding museum or source gives it>
kind: painting | print | sculpture | building | object | song | instrumental | other
date: <as the source gives it, e.g. "ca. 1830-32">
date_from: <year, negative for BC>
date_to: <year>
date_certainty: exact | circa | range | debated
place_made: <place as the source gives it>
region_now: <modern country or region>
timeline_lane: <one of history-geography's lanes, or "none fits" with a note>
why_it_matters: <one sentence: what he should see or hear in it, in plain words>
skills: [<skill IDs from this file>]
media:
  url: <page of the image or recording>
  licence: CC0 | public-domain | CC-BY | other (name it)
  holder: <museum, library or archive>
  credit_line: <required if the licence asks for one; optional otherwise>
  recording_performer: <for a recording; optional for an image>
  recording_date: <for a recording; optional for an image>
sources: [<each source opened for this record, with URL>]
worldview_flag: yes | no   # yes = a work Charles should see before the boys do
checked: <date> by <which check: the second read against sources>
```

Rules for the record (Claude ·, after the Explore doc's battle-animator rule): every field comes from an opened source, never the model's memory; an uncertain date is a range with `date_certainty` set, never one number; a recording's licence is checked separately from the composition's, since a public-domain piece can have a copyrighted recording (Musopen article); an image is used only when the holder marks it public domain or open access (Met policy).

**Worked example** (from the Met's object page, opened 2026-11-30):

```yaml
id: hokusai-great-wave
maker: Katsushika Hokusai
attribution: secure
work: Under the Wave off Kanagawa (Kanagawa oki nami ura), also known as The Great Wave, from the series Thirty-six Views of Mount Fuji
kind: print
date: ca. 1830-32
date_from: 1830
date_to: 1832
date_certainty: circa
place_made: Japan, Edo period (1615-1868)
region_now: Japan
timeline_lane: none fits   # the Explore doc's lanes are China, India, the Middle East and Africa, Europe, the Americas
why_it_matters: a huge wave framing a small, still Mount Fuji; look for how the curve leads the eye and how the big shape is balanced by the small one
skills: [VA5, VA6, VA9]
media:
  url: https://www.metmuseum.org/art/collection/search/45434
  licence: public-domain   # Met policy: public-domain images released under CC0
  holder: The Metropolitan Museum of Art
sources: [https://www.metmuseum.org/art/collection/search/45434]
worldview_flag: no
checked: 2026-11-30 by the art-music research run (a second check is still owed)
```

The `why_it_matters` line above is this seat's reading of the print (Claude ·), not the Met's.

## What mastery means for a light subject (Claude ·, on the mastery-assessment model)
- **Same gate, fewer skills.** A skill here counts as mastered by mastery-assessment's model: the practice bar, then clean passes on separate days without hints. Light means fewer skills and no floor, not a lower bar.
- **Shown on a work he has not seen.** Every check uses a new public-domain work or recording: find the focal point and say how the maker set it apart (VA6); say whether two colour patches are the same colour (VA4); clap back the rhythm and mark where the phrase ends (MU2, MU5); name the form of a new song and point to the boundary that told him (MU7); place a new work in its period and lane and say what in it gave it away (VA9, MU10).
- **Producing, not picking.** He says or shows the answer; matching a painter's name to a picture he has already seen is not a check (mastery-assessment's recall-over-recognition line).
- **Making is checked by the skill, not by taste.** VA-C1 passes when the chosen balance and focal point read to a viewer; MU-C1 passes when the repeat and contrast can be heard. No quality score on his own art.
- **Test-outs** follow Charles's rule for every subject: three clean, no-hint passes, which may all come in one session (Dean mandate, Objectives; mastery-assessment holds it).
- **Cross-subject notes.** A history answer that shows VA9 or MU10 may be noted against this map under the Dean walk-through's rule; the note never counts toward this subject's gate, it only prompts a proper check.

## Sources (opened 2026-11-30)
- National Core Arts Standards, anchor standards: https://nationalartsstandards.org/index.php/node/425
- California Department of Education, 5.VA:Re7.2: https://www2.cde.ca.gov/cacs/id/web/31181
- New York State, Music Standards at a Glance (NCAS-based grade bands; its grade 4 and 5 Connecting wording read unclearly in this run): https://www.nysed.gov/sites/default/files/programs/standards-instruction/nys-music-at-a-glance-final-8.2.2017-high-res-v2.pdf
- J. Paul Getty Museum, Principles of Design (balance, emphasis, movement): https://www.getty.edu/education/teachers/building_lessons/formal_analysis2.html and the full list (pattern, repetition, proportion, rhythm, variety, unity): https://www.getty.edu/education/teachers/building_lessons/principles_design.pdf
- Britannica, primary colour (RGB light, CMY print, RYB "widely taught"): https://britannica.com/science/primary-color
- Albers, Interaction of Color: MIT List Visual Arts Center, https://listart.mit.edu/node/1124; Princeton University Art Museum, https://artmuseum.princeton.edu/art/stories-perspectives/teach-collections-josef-albers-folder-5-formulation-articulation-volume-1
- Open Music Theory, Form (phrase-level forms first, then binary, ternary, sonata, rondo): https://viva.pressbooks.pub/openmusictheory/part/form/ and 2nd edition, https://human.libretexts.org/Bookshelves/Music/Music_Theory/Open_Music_Theory_2e_(Gotham_et_al.)/03%3A_Form
- Open Music Theory 2e, Introduction to Form in Popular Music: https://human.libretexts.org/Bookshelves/Music/Music_Theory/Open_Music_Theory_2e_(Gotham_et_al.)/07%3A_Popular_Music/7.04%3A_Introduction_to_Form_in_Popular_Music
- Sala and Gobet (2020), Cognitive and academic benefits of music training with children: a multilevel meta-analysis, Memory and Cognition: https://pmc.ncbi.nlm.nih.gov/articles/PMC7683441
- OECD (2013), Art for Art's Sake? overview: https://epale.ec.europa.eu/en/resource-centre/content/art-arts-sake-overview and publication page https://www.oecd.org/en/publications/2013/06/art-for-art-s-sake_g1g21e09.html
- Myers, Art History and World Art History (LibreTexts): https://human.libretexts.org/Bookshelves/Art/Art_History_and_Theory/Introduction_to_Art_History_I_(Myers)/02%3A_Introduction_to_Art_History_and_Art_Historical_Analysis/2.02%3A_Art_History_and_World_Art_History
- The Met, Image and Data Resources (Open Access, CC0): https://www.metmuseum.org/en/policies/image-resources
- The Met, Under the Wave off Kanagawa: https://www.metmuseum.org/art/collection/search/45434
- Musopen (Wikipedia; caveat that most recordings are copyrighted): https://en.wikipedia.org/wiki/Musopen
