# Test mode: test split

Recipe `audio-simprints/0.2`. Settings {'window': 5.0, 'hop': 2.5, 'step': 0.1238}; match {'tolerance': 32, 'min_windows': 7, 'min_density': 0.75, 'max_speed': 0.05, 'segments': 1, 'stop_owners': 0}. fpcalc version 1.6.2 (FFmpeg Lavc62.11.100 Lavf62.3.100 SwR6.1.100); ffmpeg version 8.1.2-full_build-www.gyan.dev.
42 originals, 100 unrelated recordings, 20 look-alikes (other performances or readings of an original's piece), 12 episodes of a series (3 of them the series' reference, not queried); 25.07 h in all.
Found: the right recording, fitted offset within 2 s of the truth (for re-edits, of one segment).

Storage: 23.56 codes per minute, 377 bytes per minute as 128-bit codes (1519 as JSON); 25 silent and 25 constant windows skipped of 8442. Time, one process: creator 0.095 s per minute of audio, verifier 0.216 s per 30 s clip (decode and fpcalc included).

Runs: **fitted** (the settings above), **step 0.5 s** (coarser verifier step), **stop codes** (each series' reference episode indexed as shared material, labelled shared_branding, and stored windows near it or near 0 other originals left out), **speed passes** (the clip also rescaled by [0.96, 0.98, 1.02, 1.04]), **segments** (up to 3 lines per recording).

## Found per manipulation

| manipulation | fitted | step 0.5 s | stop codes | speed passes | segments | right relationship | median offset error (s) | median coverage | median bits at the true place |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| excerpt5 | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | – | – | – | – |
| excerpt10 | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | – | – | – | 5 |
| excerpt30 | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 100% (83/83) | 0.03 | 0.83 | 5 |
| excerpt60 | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 100% (83/83) | 0.01 | 0.92 | 4 |
| mp3-128 | 99% (83/84) | 99% (83/84) | 98% (82/84) | 99% (83/84) | 99% (83/84) | 100% (83/83) | 0.02 | 0.83 | 5 |
| mp3-64 | 99% (83/84) | 99% (83/84) | 98% (82/84) | 99% (83/84) | 99% (83/84) | 100% (83/83) | 0.03 | 0.83 | 5 |
| aac-128 | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 0.03 | 0.83 | 5 |
| opus-32 | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 0.03 | 0.83 | 6 |
| resample-22k | 100% (84/84) | 100% (84/84) | 98% (82/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 0.03 | 0.83 | 4 |
| mono | 100% (84/84) | 100% (84/84) | 98% (82/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 0.03 | 0.83 | 4 |
| volume+6 | 99% (83/84) | 99% (83/84) | 96% (81/84) | 99% (83/84) | 99% (83/84) | 99% (82/83) | 0.03 | 0.83 | 5 |
| volume-6 | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 0.02 | 0.83 | 4 |
| phone | 75% (63/84) | 73% (61/84) | 74% (62/84) | 75% (63/84) | 75% (63/84) | 94% (59/63) | 0.07 | 0.83 | 22 |
| noise-snr20 | 99% (83/84) | 99% (83/84) | 96% (81/84) | 99% (83/84) | 99% (83/84) | 100% (83/83) | 0.03 | 0.83 | 5 |
| noise-snr10 | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 100% (84/84) | 0.03 | 0.83 | 5 |
| speed+2 | 71% (60/84) | 63% (53/84) | 71% (60/84) | 98% (82/84) | 71% (60/84) | 97% (58/60) | 0.08 | 0.82 | 25 |
| speed-2 | 55% (46/84) | 49% (41/84) | 54% (45/84) | 100% (84/84) | 55% (46/84) | 98% (45/46) | 0.11 | 0.85 | 29 |
| speed+5 | 8.3% (7/84) | 3.6% (3/84) | 8.3% (7/84) | 88% (74/84) | 8.3% (7/84) | 57% (4/7) | 0.27 | 0.79 | 40 |
| speed-5 | 1.2% (1/84) | 0% (0/84) | 1.2% (1/84) | 67% (56/84) | 1.2% (1/84) | 100% (1/1) | 0.27 | 0.79 | 42 |
| tempo+5 | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 100% (83/83) | 0.16 | 0.87 | 14 |
| tempo-5 | 100% (84/84) | 100% (84/84) | 99% (83/84) | 100% (84/84) | 100% (84/84) | 98% (82/84) | 0.19 | 0.88 | 14 |
| under-speech-6 | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | – | – | – | 46 |
| under-speech-12 | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | – | – | – | 50 |
| under-music-6 | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | – | – | – | 48 |
| under-music-12 | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | 0% (0/84) | – | – | – | 57 |
| reedit | 89% (75/84) | 85% (71/84) | 88% (74/84) | 94% (79/84) | 89% (75/84) | 99% (74/75) | 0.03 | 1.00 | 4 |
| video | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 99% (83/84) | 100% (83/83) | 0.03 | 0.83 | 5 |

Right relationship: contained_in, or overlapping for re-edits. Relationship, offset, coverage and bits: fitted run. Coverage: share of the clip's stretch of the original inside the matched range. Bits: Hamming distance of each stored window to the clip's window at its true place (of 128; the tolerance is 32).

## False matches

| run | unrelated: excerpts with a match | unrelated: pairs | originals: pairs with another original | look-alike: excerpts | look-alike: pairs | series: excerpts matching their series | series: pairs | false matches, all queries |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| fitted | 1.0% (2/200) | 0.0% (2/4200) | 0.1% (2/1722) | 5.0% (2/40) | 5.0% (1/20) | 0% (0/18) | 0% (0/18) | 6 |
| step 0.5 s | 1.0% (2/200) | 0.0% (2/4200) | 0.1% (1/1722) | 5.0% (2/40) | 0% (0/20) | 0% (0/18) | 0% (0/18) | 5 |
| stop codes | 1.0% (2/200) | 0.0% (2/4200) | 0.1% (2/1722) | 5.0% (2/40) | 5.0% (1/20) | 0% (0/18) | 0% (0/18) | 6 |
| speed passes | 2.0% (4/200) | 0.1% (5/4200) | 0.1% (2/1722) | 5.0% (2/40) | 5.0% (1/20) | 0% (0/18) | 0% (0/18) | 12 |
| segments | 1.0% (2/200) | 0.0% (2/4200) | 0.1% (2/1722) | 5.0% (2/40) | 5.0% (1/20) | 0% (0/18) | 0% (0/18) | 6 |

Excerpts: two 30 s excerpts per recording. Pairs: each whole recording against every original (unrelated), every other original (originals), or the original(s) of its own set (look-alikes, series).

False and look-alike matches, fitted run (query: matched recording, windows, relationship, density):

- moonlight-sonata__excerpt30__0: ludwig-van-beethoven-sonata-no-14-in-c-sharp-minor-moonlight, 8, contained_in, 0.8
- moonlight-sonata__excerpt30__1: ludwig-van-beethoven-sonata-no-14-in-c-sharp-minor-moonlight, 9, contained_in, 0.9
- audionautix-com-ccby-furelise__whole: furelise, 8, overlapping, 0.8
- macho-alfa-el-pais-de-los-monos__whole: x-died-enroute-y-records-03-athenian-mercurypunctured-lung-s, 7, overlapping, 1.0
- x-died-enroute-y-records-03-athenian-mercurypunctured-lung-s__whole: macho-alfa-el-pais-de-los-monos, 7, overlapping, 0.875
- beat-doctor-tou269b__excerpt30__0: x-died-enroute-y-records-03-athenian-mercurypunctured-lung-s, 9, overlapping, 1.0
- beat-doctor-tou269b__excerpt30__1: x-died-enroute-y-records-03-athenian-mercurypunctured-lung-s, 10, contained_in, 1.0
- fm-dig019-04-fm-agrim-string-of-death-and-a-bitter-poison__whole: macho-alfa-el-pais-de-los-monos, 18, overlapping, 0.9
- second-thought-christmaspart1__whole: x-died-enroute-y-records-03-athenian-mercurypunctured-lung-s, 9, overlapping, 0.9

## Shared material (stop codes run)

References: jpl-whats-up-2025-08, nasa-moment-aleksey-ovchinin, nasa-s2g-2015-10-16. Stop windows left out of the index: 229. Queries with a shared_branding label: 0 (fitted run: 0). Series excerpts matching their series' originals: 0% (0/18) with stop codes, 0% (0/18) without.

## Re-edits, segments run

Segments found per re-edit (3 × 20 s, reordered; 84 queries): 0: 9, 1: 24, 2: 26, 3: 25. Reported segments at no true offset: 0 in re-edits, 1 in other queries.

## Speed passes

Each rescaled pass is another fpcalc run on the clip: median 1.501 s per 30 s clip against 1.37 s for the clip as it is (in the test pool, not one process), so 4 passes cost about 5× the verifier time; match time is in the next table.

## Match time

| run | median per query (ms) | per minute of clip (ms) |
| --- | --- | --- |
| fitted | 149.5 | 316.6 |
| step 0.5 s | 45.2 | 86.1 |
| stop codes | 150.7 | 320.9 |
| speed passes | 386.8 | 975.4 |
| segments | 71.6 | 156.7 |
