# Results across studies

Between May 2023 and February 2024, six data collections used versions of this task. Studies 1 and 2 provided the first evidence for the inhibition of alternatives, and the later studies tested whether those results would appear again. The estimates on this page come from a reanalysis in December 2026 that applied the same model and exclusions to every study.

## Initial evidence from Studies 1 and 2

### Study 1

Study 1 was run online with 88 UCLA undergraduates in May 2023, and each participant completed 180 trials. Participants saw a picture of an ambiguous action, judged whether a first word was a good or bad description of the picture, saw the picture again, and judged a second word the same way. Participants accepted a second word with the same interpretation as the first word 68 ms faster than a word for the alternative interpretation (SE = 7.2, p < .001), and both kinds of words required the same "good description" answer. Compared with unrelated control words, participants made 7.8 percentage points fewer errors on words with the same interpretation and 9.7 points more errors on words for the alternative interpretation (both p < .001). With the correction from the original analysis, which shifted control trials 30 ms faster, words with the same interpretation were accepted 41 ms faster than control words and words for the alternative interpretation 27 ms more slowly (both p < .001).

### Study 2

Study 2 was run online with UCLA undergraduates in June 2023, and 86 participants were included in the analysis. Each participant completed 144 trials. In that version, participants judged whether each of the two words was a real word or a nonword, and the picture appeared again before the second word. In the trials analyzed here, the first word described one of two interpretations of the scene, and the second word was a word with the same interpretation as the first word, a word for the alternative interpretation, or an unrelated word.

![Reaction time to the second word was fastest for words with the same interpretation as the first word and slowest for words with the alternative interpretation, with unrelated words in between](results_earlier_version.png)

Compared with unrelated words, participants recognized words with the same interpretation 15 ms faster (b = −15.2 ms, SE = 6.7, p = .023) and words with the alternative interpretation 18 ms slower (b = 18.2 ms, SE = 6.7, p = .007). The estimates come from a linear mixed model of reaction time to the second word with a random intercept for each participant, fit to 3,999 trials, and adding a naive realism composite as a covariate leaves both estimates unchanged. Points in the figure show the model's estimated reaction times with 95% confidence intervals. The intervals include differences between participants, while the tests compare conditions within participants, so the intervals overlap even where the differences are significant (* p < .05, ** p < .01).

## Later studies

Three later studies, run from October 2023 to February 2024, used lexical decision versions of the task, including the version in this repository. The figure below compares those studies with Studies 1 and 2.

![For each study, the difference in reaction time between the second word and an unrelated control word, shown separately for words with the same interpretation as the first word and words for the alternative interpretation](results_all_studies.png)

Each point shows how much faster (below 0) or slower (above 0) participants responded to the second word than to an unrelated control word, with 95% confidence intervals. The left point of each pair is a word with the same interpretation as the first word, and the right point is a word for the alternative interpretation. The rows under the figure give the question participants answered for each word. Study 1 points include the correction from the original analysis, which shifted control trials 30 ms faster. In Study 1, control words required a "bad description" answer while the other words required "good," and the original analysis assumed that "bad" answers took about 30 ms longer (see the notes below). * p < .05, ** p < .01, *** p < .001.

## The studies

Participants in every study were undergraduates who completed the task online for course credit.

| Study | Dates | Participants analyzed | Task |
|---|---|---|---|
| Study 1 | May 2023 | 88 | Both words judged as good or bad descriptions of the picture, with the picture shown again before the second word |
| Study 2 | June 2023 | 86 | Both words judged as real words or nonwords, with the picture shown again before the second word |
| October 2023 | Oct 9–13, 2023 | 82 | Same task as Study 2, and on half of the trials an irrelevant picture showed a different scene that did not fit the first word |
| October–November 2023 | Oct 30 – Nov 9, 2023 | 118 with pictures, 119 with scrambled pictures | Same task as Study 2, and one group saw pictures cut into small shuffled squares so that no scene was recognizable |
| 2024 (this repository) | Jan 31 – Feb 4, 2024 | 95 | First word judged as a good or bad description, second word judged as a real word or a nonword, with no second picture, and on half of the trials an irrelevant picture that did not fit the first word |

## Results by prediction

The hypothesis makes two predictions when the picture is relevant to the first word. Words with the same interpretation as the first word should be recognized faster than unrelated control words, and words for the alternative interpretation should be recognized more slowly. In the table, ✓ means a significant difference in the predicted direction (p < .05) and ✗ means no significant difference in the predicted direction. Conditions with irrelevant or scrambled pictures serve as comparisons and are not marked.

| Study | Same interpretation faster | Alternative interpretation slower |
|---|---|---|
| Study 1 | ✓ with the 30 ms correction (41 ms faster) | ✓ with the 30 ms correction (27 ms slower) |
| Study 2 | ✓ (15 ms faster) | ✓ (18 ms slower) |
| October 2023, relevant picture | ✓ (23 ms faster) | ✗ (19 ms faster) |
| October–November 2023, pictures | ✓ (25 ms faster) | ✗ (8 ms faster) |
| 2024, relevant picture | ✗ (13 ms faster) | ✗ (2 ms slower) |

## Analysis

Each study was analyzed with a linear mixed model of reaction time to the second word, with condition (same interpretation, alternative interpretation, or unrelated control word) as a predictor and a random intercept for each participant. The models include only trials with correct answers to both words, reaction times between 0.2 and 2 s, and no key presses before a word appeared. Participants who failed attention checks or reported not paying attention were excluded, following each study's original analysis. The October 2023 analysis leaves out two pictures, as the original analysis did.

## Pattern across studies

- Words with the same interpretation as the first word were recognized faster than control words in Study 1, Study 2, both October 2023 conditions, and the October–November 2023 group with pictures. The difference was smaller and not significant with scrambled pictures and on 2024 trials with a relevant picture. On 2024 trials with an irrelevant picture, these words were recognized more slowly than control words (34 ms, p = .009).
- Words for the alternative interpretation were recognized more slowly than control words in Study 2 (18 ms, p = .007). In the other studies, the estimates ranged from 19 ms faster to 4 ms slower.
- Whether the picture was relevant changed the pattern in 2024 (interaction p = .012) but not in October 2023 (p = .47). Scrambling the pictures did not significantly change the pattern in October–November 2023 (p = .29).

## Notes for interpreting the results

- Words with the same interpretation are close synonyms of the first word (for example, "giving" and "donating"), so ordinary word-to-word priming may explain part of the speedup. The speedup with scrambled pictures fits this account.
- The picture may itself bring the alternative interpretation to mind. Any suppression of the alternative would then be offset by priming from the picture, while control words are unrelated to the picture.
- In Study 1, control words required a "bad description" answer and the other words required "good," so comparisons with control words mix the meaning of the word with the type of response. The original analysis subtracted 30 ms from control trials to correct for this. With that correction, the estimates are 41 ms faster for the same interpretation and 27 ms slower for the alternative interpretation. A correction estimated from each participant's own first-word responses points the other way, giving 107 ms and 37 ms faster. The figure and the table show Study 1 with the 30 ms correction. Comparing the two kinds of words directly avoids the problem, and words with the same interpretation were recognized 68 ms faster than words for the alternative interpretation (p < .001).
