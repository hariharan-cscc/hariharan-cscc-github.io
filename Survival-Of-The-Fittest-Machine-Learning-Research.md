# Survival of the Best Fit: Machine Learning and Hiring

*GitHub Learning Portfolio entry. Game: [Survival of the Best Fit](https://www.survivalofthebestfit.com/game/)*

## a. Why did the game move to a machine learning resume review?
As the startup owner, I first reviewed resumes by hand. My investor wanted faster growth, and the engineer's email began, "You asked us how we can hire faster." Reading every CV took too much time, so the engineer built an algorithm to "hire like you, but way faster" by learning from past hiring decisions. My own data was too small, so I merged it with a big tech company's applicant data. The drivers were investor pressure, speed, manual effort, and trust that more data would be more accurate.

## b. What "good" situations existed?
- **Speed and scale:** the algorithm screened far faster than I could.
- **Visibility into results:** the Dataset Inspector and group breakdowns showed that more "blue" applicants were rejected even though blue and orange applicants performed about the same.
- **Feedback:** a candidate complaint triggered the investigation.
- **Learning together:** the engineer and I traced the cause to my decisions and the dataset.

## c. What "bad" situations existed?
- **Copied bias:** the model learned from my own hiring, which had favored orange applicants.
- **Unchecked data:** the large dataset came mostly from "Orange Valley," where more people had historically been allowed to work in tech, and no one reviewed it.
- **Proxies:** resumes had no color, but colleges, communities and organizations can stand in for it.
- **Communication gap:** I could not explain hiring decisions to the engineer, and the engineer could not read them as a recruiter.
- **Blind trust:** I assumed "automated" meant objective. The game says it does not.
- **Harm:** qualified candidates were rejected and the startup failed.

## d. My advice to the business leader
**When:** use ML for high-volume, repetitive screening with enough clean data. Keep a person responsible for final decisions, and fix a biased manual process first.

**How:**
1. Define the goal and measures, including fairness.
2. Audit the data for gaps, past bias and proxy features.
3. Test selection and error rates by group before launch (for example, the four-fifths rule of thumb).
4. Pilot with recruiters reviewing results.
5. Make decisions explainable, tell candidates automation is used, and offer human review.
6. Monitor for data drift and retrain on a schedule.
7. Involve HR, engineering and legal together, and check local rules on automated hiring tools.


## Resources
- [Survival of the Best Fit (game)](https://www.survivalofthebestfit.com/game/)
- [TechTalks: This online game wants to teach the public about AI bias](https://bdtechtalks.com/2019/07/08/ai-bias-survival-of-the-best-fit/)
- [ProPublica: Machine Bias](https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing)
