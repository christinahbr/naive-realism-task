# Results across studies

Between May 2023 and February 2024, six data collections used versions of this task. The figure below compares reaction times to the second word across those studies. The estimates come from a reanalysis in December 2026 that applied the same model and exclusions to every study.

![For each study, the difference in reaction time between the second word and an unrelated control word, shown separately for words with the same interpretation as the first word and words for the alternative interpretation](results_all_studies.png)

Each point shows how much faster (below 0) or slower (above 0) participants responded to the second word than to an unrelated control word, with 95% confidence intervals. The left point of each pair is a word with the same interpretation as the first word, and the right point is a word for the alternative interpretation. The rows under the figure give the question participants answered for each word. * p < .05, ** p < .01, *** p < .001.

## The studies

Participants in every study were undergraduates who completed the task online for course credit.

| Study | Dates | Participants analyzed | Task |
|---|---|---|---|
| Study 1 | May 2023 | 88 | Both words judged as good or bad descriptions of the picture, with the picture shown again before the second word |
| Study 2 | June 2023 | 86 | Both words judged as real words or nonwords, with the picture shown again before the second word |
| October 2023 | Oct 9–13, 2023 | 82 | Same task as Study 2, and on half of the trials the picture showed a different scene that did not fit the first word |
| October–November 2023 | Oct 30 – Nov 9, 2023 | 118 with pictures, 119 with scrambled pictures | Same task as Study 2, and one group saw pictures cut into small shuffled squares so that no scene was recognizable |
| 2024 (this repository) | Jan 31 – Feb 4, 2024 | 95 | First word judged as a good or bad description, second word judged as a real word or a nonword, with no second picture, and on half of the trials a picture that did not fit the first word |

## Analysis

Each study was analyzed with a linear mixed model of reaction time to the second word, with condition (same interpretation, alternative interpretation, or unrelated control word) as a predictor and a random intercept for each participant. The models include only trials with correct answers to both words, reaction times between 0.2 and 2 s, and no key presses before a word appeared. Participants who failed attention checks or reported not paying attention were excluded, following each study's original analysis. The October 2023 analysis leaves out two pictures, as the original analysis did.

## Pattern across studies

- Words with the same interpretation as the first word were recognized faster than control words in Study 1, Study 2, both October 2023 conditions, and the October–November 2023 group with pictures. The difference was smaller and not significant with scrambled pictures and on 2024 trials where the picture fit the first word. On 2024 trials where the picture did not fit, these words were recognized more slowly than control words (34 ms, p = .009).
- Words for the alternative interpretation were recognized more slowly than control words in Study 2 (18 ms, p = .007). In the other studies, the estimates ranged from 19 ms faster to 4 ms slower.
- Whether the picture fit the first word changed the pattern in 2024 (interaction p = .012) but not in October 2023 (p = .47). Scrambling the pictures did not significantly change the pattern in October–November 2023 (p = .29).

## Notes for interpreting the results

- Words with the same interpretation are close synonyms of the first word (for example, "giving" and "donating"), so ordinary word-to-word priming may explain part of the speedup. The speedup with scrambled pictures fits this account.
- The picture may itself bring the alternative interpretation to mind. Any suppression of the alternative would then be offset by priming from the picture, while control words are unrelated to the picture.
- In Study 1, control words required a "bad description" answer and the other words required "good," so comparisons with control words mix the meaning of the word with the type of response. The original analysis subtracted 30 ms from control trials to correct for this. With that correction, the estimates are 41 ms faster for the same interpretation and 27 ms slower for the alternative interpretation. A correction estimated from each participant's own first-word responses points the other way, giving 107 ms and 37 ms faster. The figure shows the estimates without any correction. Comparing the two kinds of words directly avoids the problem, and words with the same interpretation were recognized 68 ms faster than words for the alternative interpretation (p < .001).
