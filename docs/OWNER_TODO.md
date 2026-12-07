# With you: what needs the owner

Kept up to date with every milestone. Claude decides provisionally where asked, so work never
waits, and lists here what is still yours to review or do.

Status:
- **Waiting:** needs you.
- **Review:** Claude decided provisionally; please confirm or change.
- **Done**

| # | What | Why it needs you | Status | Since |
|---|---|---|---|---|
| 1 | **Music picks** | Taste: only you can judge if a cue feels right for the Ramayana | **Review**. Claude picked the cues below; the audition reel (5 scenes × 4 options) is in the session files | 2026-11-11 |
| 2 | **Pronunciation of Sanskrit names** | Needs a listener who knows how they should sound | **Review**. Claude fixed 7 names after checking the voice engine's phonetics (see below); new reel in the session files | 2026-11-11 |
| 3 | **Phone test** | Heat, smoothness and controls can only be felt on a real phone | **Waiting**. Play 10 min on *Balanced*: how warm? Any stutter? Controls comfortable? | 2026-11-10 |
| 4 | **Budget for talent** | Paid work: voice actors (or a paid AI voice service), a composer (Indian classical + orchestra + choir), a 3D character artist (Rama and the main cast, real faces) | **Waiting**. Placeholders are in place until then | 2026-11-11 |
| 5 | **Cultural consultant** | A sacred text: the script and the portrayal need an expert's review before release | **Waiting** | 2026-11-11 |
| 6 | **Store accounts** | Must be in your name: Google Play developer account ($25 one-time) now; Apple ($99/yr) later | **Waiting** (needed before release and in-app purchases) | 2026-11-11 |
| 7 | **Approve faces, close-ups and Rama's look** | Taste and reverence: how Rama and the sages look and act in close-up | **Review**. Sent: the expression sheet, Rama's portraits (new kireeta, luminous skin) and a video of *The Sage at the Gate*. Also in the APK (Mission 2 opening) | 2026-11-11 |
| 9 | **Music for the Sarayu road** | Taste | **Review**. Claude picked *The Parting* (the walk) and *River Flute* (the dusk camp); other options in the audition list: *On the Shore*, *Healing* | 2026-11-11 |
| 10 | **Review the Sarayu road's words** | New scenes: the departure, Bala and Atibala, the dawn verse, the widow and the boatman (`data/dialogue/part01/`, `kandas/01_bala/sarayu_road.gd`) | **Review** (and for the cultural consultant) | 2026-11-11 |
| 11 | **Review M3's new words** | Vasishtha's range lines, the forest's new lines (the scouts, the thorns, the shrine) and the shrine's lore leaf (an invented shrine, labelled as such) | **Review** | 2026-11-11 |
| 12 | **Hair** | Rama's hair is now gathered into the crown, face open (portraits sent) | **Review** | 2026-11-11 |
| 13 | **Ahalya's portrayal** | Reverence: the first woman on screen, and a sacred episode. Following Valmiki: she has lived unseen in penance and becomes visible, radiant, at Rama's coming; the brothers touch her feet; she receives them; flowers fall; Gautama returns. No retelling of the transgression in the scene; one neutral codex leaf (`data/lore/ahalya.tres`) | **Review** (and for the cultural consultant). Stills and a video of the scene sent | 2026-11-11 |
| 14 | **The woman's body** | Taste: sari, blouse and pallu as real geometry, hair gathered into a bun, ornaments (portraits and expression sheet sent) | **Review** | 2026-11-11 |
| 15 | **Review Vishala's and the ashram's words** | King Sumati's welcome, the churning of the ocean told by the sage, the weaver, the oil-seller, the priest, the ashram lines (`data/dialogue/part01/{vishala_welcome,churning,ahalya}.tres`, `kandas/01_bala/{vishala,gautama_ashram}.gd`) | **Review** | 2026-11-11 |
| 16 | **Music for Vishala and the ashram** | Taste | **Review**. Claude picked *Eastern Thought* (Vishala at evening) and *That Zen Moment* (the silent ashram); Ahalya's moment uses *Peaceful Desolation*. Options: *Dhaka*, *Mystery Bazaar*, *Tabuk*; *Ishikari Lore*, *Nu Flute*, *Healing* | 2026-11-11 |
| 17 | **The realistic cast** | Taste and reverence: the faces, complexions (Rama dusky blue-dark, as you chose), hair, beards and costumes of Rama, Lakshmana, Vishvamitra, Vasishtha and Dasharatha | **Review**. Portraits, the gate scene before/after video and the APK (Realistic look) | 2026-11-12 |
| 18 | **Open world?** | Design direction | **Review**. Claude recommends wide chapters with optional exploration and open hubs, plus a few larger open regions later (Dandaka forest, Panchavati, Kishkindha), rather than one open world | 2026-11-12 |
| 19 | **The Valmiki canon reference** | A written reference (`docs/canon/`, Bala Kanda complete) and a rule: every scene, quest, lore leaf and mission cites it or is marked invented (test enforced). You do not need to read it; it is for the cultural consultant (item 5) | **Done**; consultant review pending with item 5 | 2026-11-20 |
| 20 | **Canon audit decisions** | Three choices (`docs/canon/AUDIT_PART1.md`), decided by Claude as you asked: (1) keep the raids on Siddhashrama's first five nights, labelled invented; (2) keep Tataka's fight without the maiming, flagged for the consultant; (3) Rama's crown off on the road (done: topknot and side-locks on the road, crown in Ayodhya) | **Review**: change any of them by telling me | 2026-11-20 |
| 21 | **The illustrated look (trial in Mission 1)** | Taste: a clean, crystal-clear premium look on Mission 1 (and Mission 2, same courtyard): deep blue clear-day sky, warm ivory stone with crimson, teal and gold, soft real shadows, full-resolution render, no ink lines or grain. The Hanuman clip is Gemini-made and cannot be matched by an engine; Claude is aiming for Clash-of-Clans-style polish instead. Characters wear their stylised bodies there; every other mission is unchanged | **Review** on the phone: does it look right while playing? Smooth enough? If yes, it can spread mission by mission | 2026-11-20 |
| 22 | **Merge the build-storage fix** | Each Android build stored its ~100 MB APK as a GitHub artifact for 90 days (76 of them, ~7.7 GB, filled the account's 0.5 GB Actions storage; the old ones are deleted). The PR removes that upload; the APK is still published to the *android-dev* pre-release as before | **Waiting**: merge the PR | 2026-12-07 |
| 8 | **Review the expanded scenes** | The words put in Rama's, Dasharatha's and the sages' mouths | **Review**. *Sage at the Gate* now follows Valmiki in full; the trials, forest, Tataka, Siddhashrama and dawn scenes are deepened (`data/dialogue/part01/`). For the cultural consultant too (item 5) | 2026-11-11 |

## Provisional decisions to review

### Music (Kevin MacLeod, CC BY 4.0)
| Scene | Picked | Why |
|---|---|---|
| Journey menu | Tempting Secrets | Strings, flute and choir; epic and sombre |
| Ayodhya | Dhaka | Sarod, dilruba and drone; Indian colour, still, no groove |
| Trials fights | **Noble Race** (new) | Full orchestra; long and varied |
| Silent Forest | Oppressive Gloom | Eerie strings |
| Forest ambush | All This | Driving orchestral |
| Tataka | Final Battle of the Dark Wizards, then Hitman | Choir and percussion |
| Siddhashrama nights / fights | Night Vigil / The Descent | Choir and flute / brass |
| Maricha and Subahu | Black Vortex | Brass, aggressive |
| Bloom and dawn | **Peaceful Desolation** (new) | Calm, sombre, uplifting brass and strings |
| Stingers | Discovery Hit, Our Story Begins | |
| The road along the Sarayu | **The Parting** (new) | Leaving home: calm, sombre, uplifting strings and winds |
| The dusk camp (Bala and Atibala) | **River Flute** | Calm, meditative flute with the sound of the river |
| Vishala at evening | **Eastern Thought** (new) | Strings, metals and soft percussion: a city at lamp-time, mystical, relaxed |
| Gautama's silent ashram | **That Zen Moment** (new) | Strings and a bowl drum: hushed, calm; the bloom cue follows when Ahalya appears |

### Pronunciation (how the voice is told to say it; subtitles unchanged)
| Name | Now said as | Was |
|---|---|---|
| Lakshmana | LUK-shmaa-na | lak-SHMAA-na |
| Maricha | MAA-ree-cha | MAR-i-cha |
| Kodanda | KO-dun-da | ko-DAN-da |
| Ikshvaku | IKSH-vaa-ku | (similar) |
| Raghu | RAA-gu | RAG-hoo |
| Mithila | MI-ti-laa | mi-THI-la (English "th") |
| Ayodhya | uh-YODE-yah | EYE-uh-dee-uh |
| Ahalya, Gautama, Sumati, Vishala | uh-HUL-yaa, GOW-tuma, SU-muti, vi-SHAA-laa (new) | |
| Rama, Sita, dharma, Subahu, Vishvamitra, Vasishtha, Dasharatha, Tataka, the astras | unchanged (they already sound right) | |

## 22. Generated Rama body (Mission 1 only)
- Rama's Mission 1 body is the Tripo model (`characters/people/rama_g/`), skinned to the game skeleton by `tools/fit_gemini_body.py`; bare-headed with his own topknot (crown stays for court scenes later). Hands are rigid (no finger curl) because the model's fingers are fused.
- With you: confirm the commercial-use terms of your Tripo plan and Google's terms for the Gemini pictures it was made from. Send further character models (Bala Kanda list in the report).

## 23. Rig the cast in Mixamo (owner chose Mixamo)
- Upload files and steps: `mixamo_upload/HOW_TO.md` (16 FBX files, textures embedded). Rig each, download `*_rig.fbx`
  (Standard Skeleton 65, With Skin, T-pose); download the animation list once on Rama (Without Skin, In Place).
- Tataka: regenerate with a dark cloth across the chest before rigging.
- Then I integrate: full texture detail (colour, normal, gloss), weapons fitted to Mixamo hands, close-ups and trailer v2 for review.
