# Experiment Code: How Initial Interpretations Shape Alternative Meanings

## Project summary

People often experience their own interpretation of a situation as “the obvious truth,” even when other interpretations are equally valid. This project studies how that happens by testing whether forming one interpretation makes alternative interpretations harder to access. Using a reaction-time task, the study examines how initial context shapes what meanings come to mind and which ones are suppressed. These processes help explain why people can feel confident in their views while struggling to see alternatives, especially in ambiguous or socially complex situations.

Understanding how people form and hold interpretations helps explain disagreement, conflict, and resistance to alternative perspectives. These dynamics are relevant for designing tools that support collaboration, learning, and decision-making in ambiguous situations.

## Naive realism

Think of a time you disagreed with someone, maybe a colleague, a family member or a romantic partner, and felt sure that you were right and they were wrong. Social life is full of moments like these. A relative on the other side of the political spectrum seems unwilling to see what is obvious, or a friend's choice of partner seems plainly wrong. In each case, we feel that we are simply seeing things the way they are, and that anyone who disagrees must be ignorant, biased or unable to handle the truth.

Social psychologists call this conviction naive realism. Naive realists experience their own understanding of the world as objective and assume that anyone who disagrees must be biased or uninformed (Ross & Ward, 1996; Ross, 2018). For individuals, naive realism can lead to cognitive biases (Pronin et al., 2002). For societies, naive realism can feed long-standing, intractable conflict, such as political polarization in the United States.

Despite this theoretical and practical importance, the causes of naive realism are not well understood. Work in social psychology suggests that naive realism arises when people fail to recognize the subjectivity of their own experience of a situation and its meaning, which Ross and Nisbett (1991) called a subjective construal. Theories from cognitive neuroscience suggest a mechanism. As a person settles on one coherent construal, competing interpretations may be suppressed (McClelland & Rumelhart, 1981; Usher & McClelland, 2001), a process I call the inhibition of alternatives (Lieberman, 2022). Along with motivational factors, the inhibition of alternatives may make a construal hard to move away from once the construal has formed.

Picture a girl playing a guitar. She might be practicing to get better at the instrument, or she might be playing to put off other work. Both readings are plausible, but people usually settle on one of them, and when one reading comes to mind easily, the other seems less reasonable.

This project tests the inhibition of alternatives with reaction times, building on Marcel's (1980, 1983) semantic priming studies with words that have more than one meaning. After reading "wrist" and then "palm", people recognize "hand" faster than an unrelated word such as "sky", and recognize "tree" more slowly, which suggests that the meaning of "palm" that did not fit was suppressed. The task in this repository applies the same logic to scenes. A first word sets up one reading of an ambiguous picture, and the speed of recognizing a second word shows whether a different reading has become harder to access.

## Task

![One trial shows a fixation cross, then a picture, then a first word to judge against the picture, then a second word to judge as a real word or a nonword](docs/trial_sequence.png)

Each trial starts with a fixation cross and a picture of an ambiguous action. A first word, shown in blue, then appears, and participants press a key to say whether the word is a good or bad description of the picture. A second word, shown in orange, follows, and participants press a key to say whether the second word is a real English word or a nonword. Reaction times and accuracy on the second word measure how easy each meaning is to access.

![In the design, the picture either fits or does not fit the first word, and the second word has the same meaning as the first word (congruent), an alternative meaning (incongruent), an unrelated meaning, or is a nonword](docs/design.png)

Each of the 20 scenes has two pictures. In one picture the first word describes the action, and in the other picture the first word does not apply. The second word is a word with the same meaning as the first word, a word for an alternative reading of the scene, an unrelated word, or a nonword.

## Technical summary (for researchers)

This project investigates the neurocognitive basis of naïve realism—the tendency to experience one’s own interpretation of the world as objective,
while viewing alternative interpretations as biased or uninformed. Building on social psychological theories of subjective construal, the project 
proposes the inhibition of alternative construals as a candidate mechanism through which naïve realism may arise. Under this account, forming a 
coherent interpretation of a situation may involve suppressing competing interpretations, making alternatives feel less plausible or accessible.

Study 2 examines whether forming an initial interpretation of an ambiguous scene strengthens facilitation of congruent interpretations and 
inhibition of competing alternatives. Building on classic semantic priming work by Marcel, the study adapts a lexical decision paradigm to test 
a proposed mechanism of inhibition of alternatives at the scene level. Participants view word–image–word sequences depicting ambiguous actions 
(e.g., a person playing a guitar), where an initial priming word suggests a subjective construal of the image and a subsequent target word is either 
congruent or competitive with that construal.

Critically, Study 2 manipulates whether the image meaningfully integrates with the initial priming word (relevant vs. irrelevant), allowing a test of 
whether successful integration of a scene and construal amplifies facilitation of congruent interpretations and inhibition of competing ones. Participants 
complete a lexical decision task on the target word, enabling reaction-time measures of facilitation and inhibition. By crossing relevance (integration present  vs. absent) with congruence (congruent vs. competitive), the study isolates how initial construal formation shapes downstream processing of alternative interpretations. The code in this repository implements the Study 2 task.

## Results from an earlier version

An earlier version of this task was run online with UCLA undergraduates in June 2023, and 86 participants were included in the analysis. Each participant completed 144 trials. In the trials analyzed here, the first word described one of two readings of the scene, and the second word was a word with the same reading as the first word, a word for the alternative reading, or an unrelated word.

![Reaction time to the second word was fastest for words with the same reading as the first word and slowest for words with the alternative reading, with unrelated words in between](docs/results_earlier_version.png)

Compared with unrelated words, participants recognized words with the same reading 15 ms faster (b = −15.2 ms, SE = 6.7, p = .023) and words with the alternative reading 18 ms slower (b = 18.2 ms, SE = 6.7, p = .007). The estimates come from a linear mixed model of reaction time to the second word with a random intercept for each participant, fit to 3,999 trials, and adding a naive realism composite as a covariate leaves both estimates unchanged. Points in the figure show the model's estimated reaction times with 95% confidence intervals. The intervals include differences between participants, while the tests compare conditions within participants, so the intervals overlap even where the differences are significant (* p < .05, ** p < .01).

Study 1 used an interpretation task with one word per picture, in which participants judged whether the word was a good or bad description of the picture. The figure below shows how the Study 1 task was presented in a June 2023 talk. The first two rows step through the slides, and the last row shows frames from a screen recording of the task.

![Slides from a June 2023 talk that build up one Study 1 trial step by step, and frames from a screen recording of the Study 1 task showing a fixation cross, a picture, and a word with key reminders](docs/study1_task_storyboard.png)

The version in this repository differs from the earlier version, and data from this version have not been analyzed yet. These results and Study 1 appear in the [SPSP 2024 poster](docs/spsp_2024_poster.pdf).

## Running the task

The task was built in PsychoPy Builder (version 2022.2.5) and exported to PsychoJS so that participants could complete the task online. Opening `task.psyexp` in PsychoPy shows the full experiment flow, and the task can be run in a browser from PsychoPy or uploaded to Pavlovia. The task asks for a numeric participant ID at the start.

Each participant completes one of 12 trial lists, split into nine runs of 10 trials, after 12 practice trials. The participant ID sets which trial list is used and whether the 'A' or 'L' key means "good description" and "real word", so odd and even IDs get opposite key assignments.

## Files

- `task.psyexp` is the PsychoPy Builder file, `task.js` is the PsychoJS export that runs online, and `task-legacy-browsers.js` is the same export for older browsers.
- `stims/runs/images/` holds the 20 scene pictures, each with an `-alt` picture that the first word does not describe.
- `stims/runs/runs_all.csv` lists every trial, and `unique_subset_1.csv` through `unique_subset_12.csv` are the 12 trial lists. In the `condition` column, the first letter is D when the picture fits the first word and I when the picture does not fit, and the second letter marks the second word (D for same meaning, N for alternative meaning, I for unrelated, C for nonword).
- `stims/practice/` and `stims/runs/run_practice.csv` hold the practice trials.
- `stims/instructions/` holds the instruction screens for each key assignment (`task.js` uses versions A and D), and `stims/counterbalance/` holds the example screens that show which key to press.
- `docs/` holds the figures in this README and the SPSP 2024 poster. The analysis code is not included.

