# Honest Alpha

### See every test behind an AI agent’s best trade

*Roshan Patel, Saul Richardson and Brandon Li · Harvard AC215*

[Watch the film](https://honestalpha.dev/demo) · [Try the app](https://honestalpha.dev) · [Download the interactive article (ZIP)](https://raw.githubusercontent.com/saulrichardson/AC215-Projects/honest-alpha-preview/honest-alpha.zip)

![What else did it try? Maya, a hedge fund analyst, studies a rising profit chart for winter retailers.](./cover.jpg)

Maya sends her boss, Daniel, a chart. According to her AI agent, their hedge fund could have made **$15 million** in ten years by betting against winter clothing retailers ahead of mild winters.

Daniel has one question.

> “How many other ideas did it try?”

Maya reads the agent’s report again. It doesn’t say.

## How lucky was the agent?

Imagine twenty independent ideas, all worthless. If each has a 5% chance of passing a statistical test by accident, the chance that at least one passes is about 64%. An agent that shows you only its best chart can make a lucky guess look like a discovery.

We built **Honest Alpha** to record every test an agent runs and check its best idea once on data the agent has never seen.

## Two stores, one winter

In [our demo](https://honestalpha.dev/demo), Maya starts again with fifteen years of data on 120 retailers. Honest Alpha sets aside the last four and a half years as a *holdout*. Maya supplies eight clues, including weather and inventory, and lets the agent make the predictions.

The agent suggests looking at how many coats a store gets stuck with.

Picture two stores in Minneapolis. Each ordered a thousand winter coats. By October, both expect to sell only six hundred.

![Ridgeway receives and sells 600 coats. Northline receives 1,000 and has 400 left over.](./shops.jpg)

Ridgeway can cancel the rest. Northline is stuck with four hundred coats it may have to sell at a discount.

The agent favors Ridgeway’s stock. But maybe Ridgeway just has a better manager.

To see whether the pattern holds, the agent ranks all 120 retailers by excess inventory each month. It compares the twelve with the least left over, like Ridgeway, to the twelve with the most, like Northline. Which group earns a higher stock return the following month?

## Watch what happens to weather

For each clue, Honest Alpha turns the monthly differences into a score called a *t-statistic*. The farther from zero, the stronger the evidence.

Weather goes first. Its score of 2.46 clears the usual bar of 1.96. But every new test gives the agent another chance to get lucky. To account for those chances, Honest Alpha raises the bar for **all** the ideas using the [Bonferroni correction](https://honestalpha.dev/docs/counting-rules.html).

![As the count rises from one to eleven, the cutoff climbs from 1.96 to 2.84. Weather scores 2.46 and drops out at four tests. Inventory scores 3.62 and stays above the cutoff.](./tests.gif)

By test four, weather falls short. Its score hasn’t moved.

After all eight tests, only inventory passes. Did the choice of twelve stores matter? The agent doubles each group to twenty-four, then checks the original rule in each half of the research period. Those three follow-ups count too. After eleven tests, the original inventory score of 3.62 still clears the bar.

## Why trust the count?

Could we just ask the AI to count? We [tested two models](https://honestalpha.dev/docs/benchmark-results.html). The larger one volunteered a count in just 37 of 280 searches. In 12 of those 37, it had seen far more results than its count suggested.

![Larger model, 280 searches. The agent reports a count in 37 searches on its own and 264 with written rules. Honest Alpha logs a count in all 280.](./log.png)

In Honest Alpha, the agent commits to its predictions and tests before seeing a single score. A separate service runs each test and records it in PostgreSQL. The app can add entries but can’t change or delete them. If the record fails to save, the agent never gets the score.

![Recording of Honest Alpha showing the investigation and the eleven tests, including the ones that failed.](./app.gif)

*Inside Honest Alpha. The log includes all eleven tests, even the ones that failed.*

Could the agent bypass the count? On our public demo, the agent runs in a container on Google Kubernetes Engine. It has no raw data. Network rules let it reach only the test service. We [check that on every release](https://honestalpha.dev/docs/deploy.html).

## One look at the missing years

The agent chose inventory using the very years that made it look good. Would it work in the four and a half years Maya saved?

Maya locks in the rule. The server [tests it once](https://honestalpha.dev/docs/held-back-check.html), then closes the dataset. A second try would turn those years into part of the search. In the holdout, retailers carrying less excess inventory came out ahead.

How much do these safeguards help? We built 280 datasets with [real financial predictors](https://www.openassetpricing.com/) and simulated returns so we knew which signals were genuine.

On 120 datasets with nothing to find, we [scored the same searches twice](https://honestalpha.dev/docs/benchmark-results.html#what-the-rising-bar-does) for the larger model. A fixed bar of 1.96 gave 47 false alarms. The rising bar gave nine.

The holdout caught more mistakes. Across all 280 datasets, it cut the number with a false discovery from 24 to two. It screened out some genuine signals too.

![Larger model, before and after the final check. Datasets with false discoveries fell from 24 to 2 out of 280. Datasets with every real signal found fell from 133 to 101 out of 160.](./proof.png)

[Full results for both models](https://honestalpha.dev/docs/benchmark-results.html#after-the-held-back-check)

Maya sends Daniel a new chart. This time she knows what to write.

> “I’d drop the weather trade. Inventory held up in the years we saved. I think it’s worth a closer look. I’ve attached all eleven tests.”

---

**Review copy** · [Course page source](https://github.com/saulrichardson/AC215-Projects/tree/honest-alpha/story/projects/ac215-fall-2026/honest-alpha) · [Changes from Roshan’s draft](https://github.com/saulrichardson/AC215-Projects/commit/0e83a4606c8d350e78214894dbd4d2d102e99290)

GitHub shows a replay of the chart. To move through the eleven tests yourself, [download the interactive article](https://raw.githubusercontent.com/saulrichardson/AC215-Projects/honest-alpha-preview/honest-alpha.zip), unzip it and open `Honest-Alpha.html` in a browser.
