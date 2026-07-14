# Friends Reboot Analysis 📺

A comprehensive data science analysis of all 10 seasons of *Friends* (1994–2004),
building a data-driven production plan for a hypothetical reboot.

## Project Overview

This project answers 7 key production questions using statistical analysis
and machine learning techniques applied to episode metadata, full dialogue
scripts, and sentiment-labeled lines.

## Sections

### Section 1 — The Pilot: Director & Writer Analysis
- Parsed complex multi-format writer credit strings
  (e.g. "Story by: X & Y Teleplay by: Z") using custom string parsing
- Identified directors and writers with 20+ episode credits
- Built reusable `count_episodes()` function for any staff role

### Section 2 — The Best Director
- Bootstrapped 5,000 estimates of mean episode rating for
  Gary Halvorson and Kevin S. Bright
- Computed 99% confidence intervals for both directors
- Ran a hypothesis test to determine if the difference in
  mean ratings was statistically significant (p < 0.01)
- Extended analysis to viewership using generalized `compare_gary_kevin()`

### Section 3 — Gender Balance
- Analyzed 30 randomly sampled episodes of dialogue
- Computed observed male/female line proportions
- Ran a hypothesis test (10,000 simulations) to determine
  if gender imbalance was statistically significant
- Conclusion: failed to reject null → equal line distribution in reboot

### Section 4 — Character Sentiment Profiling
- Analyzed 9,776 sentiment-labeled lines across 6 main characters
- Computed conditional probabilities P(emotion | speaker)
  and P(speaker | emotion) for all 7 emotions
- Built `rank_speakers_by_emotion()` and `emotions_by_speaker()`
- Created pie chart visualizations of each character's emotional range

### Section 5 — Permutation Testing
- Tested whether first-half seasons (1–5) vs second-half (6–10)
  had significantly different viewership (p < 0.05 → rejected null)
- Tested whether romantic storyline episodes had higher ratings
  (p < 0.05 → rejected null, positive association found)

### Section 6 — Episode Title Generation
- Built a bigram Markov chain title generator from 236 episode titles
- Computed conditional probability distributions P(word_n | word_{n-1})
- Generated 24 episode titles for a hypothetical Season 1 reboot
- Estimated ~X% probability of generating an existing Friends title

### Section 7 — Optimal Episode Count
- Built linear regression pipeline from scratch (standard units,
  correlation, slope, intercept, predictions)
- Modeled viewership as a function of episode number
- Identified the episode count at which viewership trend turns negative
- Recommendation: reboot should have ~80 episodes

## Key Techniques
- Bootstrapping & Confidence Intervals
- Hypothesis Testing (simulation-based)
- Permutation Testing
- Conditional Probability
- Markov Chain Text Generation
- Linear Regression (from scratch)

## Tools
Python · babypandas · NumPy · Matplotlib

## Dataset
[Friends Dataset — Kaggle](https://www.kaggle.com/datasets/sujaykapadnis/friends)
- 236 episodes across 10 seasons
- 12,600+ sentiment-labeled dialogue lines (Seasons 1–4)
- 30-episode dialogue sample with full scripts

## Course
DSC 10 — Principles of Data Science, UC San Diego (2025)

## Thanks Giving
Thank you my mentors, Teaching assistant, tutors for helping me out in the project. Thank you Claude for the Read Me file.
