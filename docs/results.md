# Results across studies

Between May 2023 and February 2024, five studies used versions of this task. Studies 1 and 2 provided the first evidence for the inhibition of alternatives, and Studies 3 to 5 were designed to replicate the first studies' findings and rule out competing explanations for effects, such as word-to-word priming between the two words or priming from the picture's visual features rather than the scene. Because the later studies did not replicate the slower responses to words for the alternative interpretation, the studies were not published.

![For each study, the predicted and observed difference in reaction time between the second word and an unrelated control word, shown separately for words with the same interpretation as the first word and words for the alternative interpretation](predicted_vs_observed.png)

The top panel shows the predicted direction and relative size of each difference, based on the planning notes for the studies. With an irrelevant picture, the predicted pattern was a smaller version of the pattern with a relevant picture, and no difference was predicted with scrambled pictures. In the bottom panel, each point shows how much faster (below 0) or slower (above 0) participants responded to the second word than to an unrelated control word, with 95% confidence intervals. The left point of each pair is a word with the same interpretation as the first word, and the right point is a word for the alternative interpretation. The rows under the figure give the question participants answered for each word. Study 1 points include the correction from the original analysis, which shifted control trials 30 ms faster. In Study 1, control words required a "bad description" answer while the other words required "good," and the original analysis assumed that "bad" answers took about 30 ms longer (see the notes below). Lighter Study 1 points show the estimates without the correction. * p < .05, ** p < .01, *** p < .001.

## Initial evidence from Studies 1 and 2

### Study 1

Study 1 was run online with 88 UCLA undergraduates in May 2023, and each participant completed 180 trials. Participants saw a picture of an ambiguous action, judged whether a first word was a good or bad description of the picture, saw the picture again, and judged a second word the same way. Participants judged a second word with the same interpretation as the first word a good description 68 ms faster than a word for the alternative interpretation (SE = 7.2, p < .001), and both kinds of words required the same "good description" answer. Compared with unrelated control words, participants made 7.8 percentage points fewer errors on words with the same interpretation and 9.7 points more errors on words for the alternative interpretation (both p < .001). With the correction from the original analysis, which shifted control trials 30 ms faster, words with the same interpretation were judged 41 ms faster than control words and words for the alternative interpretation 27 ms more slowly (both p < .001).

### Study 2

Study 2 was run online with UCLA undergraduates in June 2023, and 86 participants were included in the analysis. Each participant completed 144 trials. In that version, participants judged whether each of the two words was a real word or a nonword, and the picture appeared again before the second word. In the trials analyzed here, the first word described one of two interpretations of the scene, and the second word was a word with the same interpretation as the first word, a word for the alternative interpretation, or an unrelated word.

Compared with unrelated words, participants recognized words with the same interpretation 15 ms faster (b = −15.2 ms, SE = 6.7, p = .023) and words with the alternative interpretation 18 ms slower (b = 18.2 ms, SE = 6.7, p = .007). The estimates come from a linear mixed model of reaction time to the second word with a random intercept for each participant, fit to 3,999 trials, and adding a naive realism composite as a covariate leaves both estimates unchanged.

## Later studies

Studies 3, 4 and 5, run from October 2023 to February 2024, used lexical decision versions of the task, and Study 5 is the version in this repository. The figure at the top of this page shows those studies alongside Studies 1 and 2.

## The studies

Participants in every study were undergraduates who completed the task online for course credit.

| Study | Dates | Participants analyzed | Task |
|---|---|---|---|
| Study 1 | May 2023 | 88 | Both words judged as good or bad descriptions of the picture, with the picture shown again before the second word |
| Study 2 | June 2023 | 86 | Both words judged as real words or nonwords, with the picture shown again before the second word |
| Study 3 | Oct 9–13, 2023 | 82 | Same task as Study 2, and on half of the trials an irrelevant picture showed a different scene that did not fit the first word |
| Study 4 | Oct 30 – Nov 9, 2023 | 118 with pictures, 119 with scrambled pictures | Same task as Study 2, and one group saw pictures cut into small shuffled squares so that no scene was recognizable |
| Study 5 (this repository) | Jan 31 – Feb 4, 2024 | 95 | First word judged as a good or bad description, second word judged as a real word or a nonword, with no second picture, and on half of the trials an irrelevant picture that did not fit the first word |

## Results by prediction

The hypothesis makes two predictions when the picture is relevant to the first word. Words with the same interpretation as the first word should be recognized faster than unrelated control words, and words for the alternative interpretation should be recognized more slowly. In the table, ✓ means a significant difference in the predicted direction (p < .05) and ✗ means no significant difference in the predicted direction. Conditions with irrelevant or scrambled pictures serve as comparisons and are not marked.

| Study | Same interpretation faster | Alternative interpretation slower |
|---|---|---|
| Study 1 | ✓ with the 30 ms correction (41 ms faster) | ✓ with the 30 ms correction (27 ms slower) |
| Study 2 | ✓ (15 ms faster) | ✓ (18 ms slower) |
| Study 3, relevant picture | ✓ (23 ms faster) | ✗ (19 ms faster) |
| Study 4, pictures | ✓ (25 ms faster) | ✗ (8 ms faster) |
| Study 5, relevant picture | ✗ (13 ms faster) | ✗ (2 ms slower) |

## Analysis

Each study was analyzed with a linear mixed model of reaction time to the second word, with condition (same interpretation, alternative interpretation, or unrelated control word) as a predictor and a random intercept for each participant. The models include only trials with correct answers to both words, reaction times between 0.2 and 2 s, and no key presses before a word appeared. Participants who failed attention checks or reported not paying attention were excluded, following each study's original analysis. The Study 3 analysis leaves out two pictures, as the original analysis did.

## Pattern across studies

- Words with the same interpretation as the first word were recognized faster than control words in Study 1, Study 2, both Study 3 conditions, and the Study 4 group with pictures. The difference was smaller and not significant with scrambled pictures and on Study 5 trials with a relevant picture. On Study 5 trials with an irrelevant picture, these words were recognized more slowly than control words (34 ms, p = .009).
- Words for the alternative interpretation were recognized more slowly than control words in Study 2 (18 ms, p = .007). In the other studies, the estimates ranged from 19 ms faster to 4 ms slower.
- Whether the picture was relevant changed the pattern in Study 5 (interaction p = .012) but not in Study 3 (p = .47). Scrambling the pictures did not significantly change the pattern in Study 4 (p = .29).

## Notes for interpreting the results

- Words with the same interpretation are close synonyms of the first word (for example, "giving" and "donating"), so ordinary word-to-word priming may explain part of the speedup. The speedup with scrambled pictures fits this account.
- The picture may itself bring the alternative interpretation to mind. Any suppression of the alternative would then be offset by priming from the picture, while control words are unrelated to the picture.
- In Study 1, control words required a "bad description" answer and the other words required "good," so comparisons with control words mix the meaning of the word with the type of response. The original analysis subtracted 30 ms from control trials, following the general finding that people confirm that a description matches a picture faster than they reject one (Clark & Chase, 1972; Carpenter & Just, 1975). The size of the correction was an assumption and was not estimated from these studies. With that correction, the estimates are 41 ms faster for the same interpretation and 27 ms slower for the alternative interpretation. A later analysis estimated the correction from each participant's own first-word responses and found that "bad" answers were faster than "good" answers, not slower as predicted. With that correction, words with the same interpretation were 107 ms faster than control words and words for the alternative interpretation 37 ms faster. The table shows Study 1 with the 30 ms correction, and the figure shows Study 1 with and without the correction. Comparing the two kinds of words directly avoids the problem, and words with the same interpretation were judged good descriptions 68 ms faster than words for the alternative interpretation (p < .001).
- A stronger test would ask participants to form their own interpretation of each scene before seeing the second word. In these studies, the first word supplied the interpretation, which may not have required participants to adopt it. Recent work has participants write their own interpretations of ambiguous photographs in a fill-in-the-blank format and then shows them alternative interpretations that vary in similarity to their own (Sava-Segal & Finn, 2024; Sava-Segal, Benson, & Finn, 2026).

## References

Carpenter, P. A., & Just, M. A. (1975). Sentence comprehension: A psycholinguistic processing model of verification. *Psychological Review, 82*(1), 45–73.

Clark, H. H., & Chase, W. G. (1972). On the process of comparing sentences against pictures. *Cognitive Psychology, 3*(3), 472–517.

Sava-Segal, C. A., Benson, T. G., & Finn, E. S. (2026). Shifts in neural representations, not gaze, track how people reinterpret ambiguous social scenes. *bioRxiv*. https://doi.org/10.64898/2026.10.06.749912

Sava-Segal, C., & Finn, E. S. (2024). Self- versus other-generated interpretations of ambiguous social stimuli are asymmetrically remembered. *Conference on Cognitive Computational Neuroscience*. https://csavasegal.github.io/publications/papers/520_Paper_authored_CSS_CCN_2024_Final.pdf
