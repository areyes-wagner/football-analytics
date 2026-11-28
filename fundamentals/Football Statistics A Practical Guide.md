# Football Statistics: A Practical Guide

By Alberto Reyes Wagner

A written guide to the statistics behind football analysis: what each number measures, how to read it, and how to avoid being fooled by noise.

# Part 1: The Basics

Central idea: **every statistic measures something very specific, and rarely what we assume it measures.**

## 1. Results and the table

- **Points:** 3 for a win, 1 for a draw. The only thing that matters for the table, but also the noisiest number.
- **Goal difference (GD):** goals for minus goals against. A better predictor of future results than points: a team that wins every game 1-0 piles up points on a fragile goal difference.
- **Points per game (PPG):** points divided by games played, to compare teams with different numbers of matches.

## 2. Attack

- **Goals:** the final outcome, and the scarcest and noisiest number in football (a typical match has 2 or 3).
- **Shots and shots on target:** measure volume of attempts. Not all shots are equal (a 30-metre effort is not a one-on-one), which xG fixes in Part 2.
- **Assists:** the last pass before a goal. They depend on a teammate finishing, so they are noisy.
- **Key passes:** passes that lead to a shot. More stable than assists.

## 3. Control of the game

- **Possession:** share of time on the ball. One of the most misread statistics: more possession does not mean playing better. Some teams win with 35% because they play on the counter-attack.
- **Passes and pass accuracy:** share of passes completed. A centre-back who plays short and safe will sit around 95%; a creator who takes risks may sit around 80%. High accuracy does not mean a better player; it depends on the role.

## 4. Defence

- **Tackles and interceptions:** actions to win the ball back. Many tackles can mean a good defender, or a team that defends the whole match. Without context they cannot be interpreted.
- **Duels won, clearances, blocks:** similar; they measure activity, not quality.
- **Goals conceded and clean sheets:** depend on the defence, the goalkeeper and the opponent.

## 5. Goalkeeper

- **Saves:** shots on target stopped. Many saves can mean a good keeper or a team that concedes many shots.
- **Save percentage:** saves divided by shots on target faced. Better than the raw count, but it does not separate easy shots from hard ones (again, what xG fixes).

## 6. Discipline and others

- **Fouls, cards, offsides, corners:** describe playing style, but rarely explain performance on their own.

## 7. The rule that ties it together: normalise

Comparing players on totals is unfair: someone who played 2,700 minutes will always have more goals than someone who played 900. That is why we use **per 90 minutes**:

> statistic per 90 = (total / minutes played) × 90

With few minutes, the per-90 figure is very unstable: 3 goals in 200 minutes is 1.35 goals per 90, but that almost certainly will not hold. This idea connects later to the Bayesian approach.

## Key takeaways

1. Each statistic measures an action, not quality.
2. Counts do not distinguish between easy and difficult actions.
3. Team context (style, opponent, possession) changes how almost everything is read.
4. Always normalise by minutes, and distrust small samples.

# Part 2: xG and Expected Metrics

Central idea: **xG measures the quality of chances, not the result.** It fixes the problem from Part 1: a 30-metre shot and a one-on-one both count as "one shot", but they are not worth the same.

## 1. What xG (expected goals) is

Every shot gets a number between 0 and 1: the **probability that the shot ends in a goal**, based on how that type of shot has historically turned out.

- A penalty is worth about 0.76 xG.
- A shot from around 27 metres drops to about 0.03 xG.
- A shot worth 0.30 xG scores 3 times out of 10.

**What it depends on:** distance to goal, angle, body part, type of play (open play, set piece, counter-attack) and type of previous pass. A statistical model learns these probabilities from thousands of shots.

**Match or season xG:** the xG of all shots is added up. A team with 1.8 xG in a match "should" have scored about 1.8 goals.

## 2. The family of expected metrics

- **xGF and xGA:** quality of chances created and conceded.
- **xG difference (xGD):** xGF minus xGA. The "clean" equivalent of goal difference, and usually a better predictor of the future than actual GD.
- **npxG:** xG excluding penalties. Used to measure a striker without the "gift" of penalties.
- **xA (expected assists):** the xG of the shots a player creates with a pass, whether or not they were scored.
- **PSxG (post-shot xG):** xG calculated after the shot is taken, including where it is placed. Used to evaluate goalkeepers: goals prevented = PSxG minus goals conceded.
- **xPts (expected points):** the shots of a match are simulated using their probabilities to estimate how many points each team "deserved".

## 3. How to read it

- **Goals minus xG:** if positive, the player or team is finishing better than expected. It can be skill, but over a small number of games it is usually luck, and it tends to return to the average (regression to the mean).
- **Actual points minus xPts:** the same for teams. A surplus of points over xPts can come from two different sources:
  - **Real skill:** finishes better than average, has an outstanding goalkeeper or a striker in top form. It can partly be sustained.
  - **Luck:** won tight matches by the minimum, opponents missed clear chances, goals from low-probability shots. It will not last.
- The surplus does not come only from attack: it can also come from the defence or the goalkeeper (conceding less than the xGA suggests).
- Regression to the mean is usually **partial**: the team moves toward what its chances suggest, but not necessarily all the way, because part of the surplus may be skill. Separating how much is which is a Bayesian problem.
- A team with a high xGD and poor results is often being "punished" by bad luck and tends to improve.

## 4. Limitations

1. **There is no single xG.** Each provider (Opta, Understat, StatsBomb) has its own model and the numbers differ. Within one analysis, always use the same source and state which one.
2. **It does not see everything:** many models do not include defenders' positions or pressure on the shooter.
3. **It describes a process; it does not predict a match.** Its value shows when summed over many matches.
4. **Small samples:** with 12 matches the uncertainty is enormous, a couple of results change the picture, and the strength of the opposition matters. The honest conclusion is not "they are the best" or "they are not the best", but "these are the plausible ranges for their true level".

## Key takeaways

1. xG measures the quality of chances, not results.
2. The gap between actual and expected (goals minus xG, points minus xPts) is the signal of luck or efficiency.
3. xG is more useful summed over many matches than in a single one.
4. Always use a single xG source and state which one.

# Part 3: Player Statistics

Central idea: **a player can only be evaluated against players in the same position and role, with enough minutes.** A number on its own says nothing.

## 1. The problem of comparing players

A centre-back and a striker cannot be compared on goals or tackles: they do different things. Even within one position there are different roles: a full-back who pushes forward all game and one who stays back have opposite profiles, and both can be good. Before comparing, decide **who against whom**.

## 2. Steps for a fair comparison

1. **Filter by position** (or by a group of similar roles): centre-forwards, wingers, creative midfielders, defensive midfielders, full-backs, centre-backs, goalkeepers.
2. **Filter by minimum minutes.** Below a threshold (for example 900 minutes, about 10 full matches) the per-90 figure is too unstable.
3. **Normalise by 90 minutes** all accumulated statistics.
4. **Choose the metrics that matter for that position** (not all of them).
5. **Convert each metric into a percentile** within that group.

## 3. Percentiles

A percentile answers: **"how many players in the group does this player beat?"**

- 90th percentile in xG per 90: better than 90% of the league's strikers.
- 50th percentile: the median, "normal".
- 10th percentile: among the lowest.

**Why they are used:** they put every metric on the same scale (0 to 100), so goals, passes and duels can be compared in one chart. This is the radar chart or percentile bar chart used in scouting reports.

**Cautions:**

- A percentile always depends on the comparison group. The same player can be 85th percentile against their league and 40th against a top league. The group must be stated.
- A high percentile over few minutes is still unreliable.
- A percentile does not say how large the gap is: going from 95th to 99th can be a huge difference in the metric, and from 50th to 55th almost none.

## 4. Typical metrics by position

With the free data that remains (Understat) there are mostly attacking metrics. Defensive and passing metrics usually require paid providers or less complete sources, and an honest analysis should say so.

- **Strikers:** npxG per 90, shots per 90, xG per shot, goals minus xG, xA per 90.
- **Wingers and attacking midfielders:** xA per 90, key passes per 90, npxG per 90, xGChain and xGBuildup (involvement in possession chains that end in a shot).
- **Midfielders and defenders:** free information is more limited; this is where the loss of FBref's advanced statistics is most noticeable.
- **Goalkeepers:** PSxG minus goals conceded (goals prevented), if the source has it.

## 5. What the numbers do not capture

- **Tactical role:** a striker who drops deep to link play has lower xG but makes the team work.
- **Team quality:** a striker in a dominant team receives more chances; their numbers partly reflect the team, not only the player.
- **Age and trajectory:** a high percentile at 19 does not mean the same as at 32.
- **Intangibles:** leadership, off-the-ball pressing, movements that open space. Event data barely sees them.

## Key takeaways

1. Compare only within the same position and role.
2. Require a minimum number of minutes before drawing conclusions.
3. Percentiles put everything on the same scale, but always state the comparison group.
4. Data describes what is recorded, not everything a player does.

# Part 4: Not Being Fooled by Statistics

Central idea: **in football, almost everything seen in a small sample is a mix of talent and chance, and the analyst's job is to separate them honestly.**

## 1. Why football is so noisy

- Few goals per match (2 or 3 on average): a single goal changes the result.
- Few matches per season (38 in Serie A).
- A lot of chance in individual moments: deflections, posts, individual errors, penalties, red cards.

A very good team can lose and a poor one can win. Over 12 matches, the table contains a lot of chance.

## 2. Signal and noise

> observed result = true level (signal) + chance (noise)

Signal is what persists over time; noise is what does not. The goal is to estimate the signal without being misled by the noise.

**How to tell whether a metric has much signal:** if it stays similar between one half of the season and the other, it is stable (xG, shots). If it changes a lot (goals, assists, save percentage), it is noisy.

## 3. Regression to the mean

When something extreme is observed, the next measurement is most likely to be less extreme, not because the team "gets tired", but because part of the extreme result was luck, and luck does not repeat.

- A striker with 8 goals in 6 matches: expect a drop.
- A team with many more points than its xPts: expect it to move toward what its chances suggest.

**It is partial** because an extreme result mixes luck and skill: luck disappears, skill stays. How much regresses depends on how much of the metric is skill and on how much data there is.

**Common mistakes:**

- Attributing the change to a cause ("the coach scolded them", "they are on a bad run") when it is regression.
- Assuming it regresses fully.

## 4. Small samples and uncertainty

With little data, an estimate is not a number but a **range**: "the team's true level is probably between X and Y", not "they are the best".

**The Bayesian approach:**

- Start from a **prior belief** (the league average, or the average for the player's position).
- Update it with the new data.
- With little data, the result stays close to the prior; with more data, it moves toward what was observed (shrinkage).
- A striker with 3 goals in 200 minutes does not end up at 1.35 goals per 90, but at a much more moderate value with a wide uncertainty band.

## 5. Common biases and traps

1. **Narrative:** looking for a story to explain what was chance ("he has a winning mentality").
2. **Cherry-picking:** looking only at the last 5 matches because they support the conclusion I want.
3. **Survivorship bias:** analysing only those who reached professional level and concluding that a given trait explains success.
4. **Correlation versus causation:** high possession and more wins does not mean possession causes winning.
5. **Ignoring context:** opponent, home or away, injuries, fixture list.
6. **False precision:** many decimals when the uncertainty is large.

## 6. How to write honestly

- Always say how many matches or minutes are behind a number.
- Show ranges or uncertainty, not just averages.
- State the data source and its limitations.
- Separate "what the data says" from "my interpretation".
- Avoid categorical verdicts on small samples.

## Key takeaways

1. Every data point is signal plus noise; with few matches, noise dominates.
2. Extremes tend to regress toward the mean, usually partially.
3. Estimates from small samples are ranges, not single numbers.
4. Honesty about uncertainty is what separates a good analysis from an eye-catching one.

# Glossary

## Results and the table

- **GD** (goal difference): goals for minus goals against.
- **PPG** (points per game): points obtained divided by matches played.
- **xPts** (expected points): points a team "deserved" based on the quality of chances in each match.

## Expected metrics

- **xG** (expected goals): probability that a shot ends in a goal, from 0 to 1. The sum of the xG of the shots is the xG of the match or season.
- **xGF** (xG for): quality of chances a team creates.
- **xGA** (xG against): quality of chances a team concedes.
- **xGD** (xG difference): xGF minus xGA. The "clean" equivalent of GD.
- **npxG** (non-penalty xG): xG excluding penalties.
- **xA** (expected assists): xG of the shots a player creates with a pass, whether or not they were scored.
- **xAG** (expected assisted goals): variant of xA used by some providers.
- **PSxG** (post-shot xG): xG calculated after the shot, including where it is placed. Used to evaluate goalkeepers.
- **G − xG** (goals minus xG): difference between goals scored and expected. Positive means finishing better than expected (skill or luck).
- **xG/Sh** (xG per shot): average quality of the chances a player takes.
- **xGChain:** xG of every possession chain a player took part in, with or without a shot. An Understat metric.
- **xGBuildup:** like xGChain but excluding the player's own shots and key passes. Measures contribution to build-up play.

## Normalisation and context

- **p90** or **/90** (per 90 minutes): statistic divided by minutes played, times 90.
- **Min** (minutes played): the basis for filtering small samples.
- **Percentile:** percentage of players in the group that a player outperforms.

## Other abbreviations common in data sources

- **KP** (key passes): passes that lead to a shot.
- **SoT** (shots on target).
- **PPDA** (passes allowed per defensive action): how many passes the opponent is allowed before the team presses. Lower means more intense pressing.
- **xT** (expected threat): value added by each pass or carry for moving the ball into more dangerous areas.
- **SCA** and **GCA** (shot-creating actions / goal-creating actions): actions that lead to a shot or a goal.
- **GK** (goalkeeper).

## Method terms

- **Regression to the mean:** the tendency of extreme values to move toward the average on the next measurement.
- **Shrinkage:** an adjustment that pulls the estimate for a player or team with little data toward the average of their group.
- **Prior:** what is expected of a player or team before seeing their data; the starting point of the Bayesian approach.
- **Uncertainty interval:** range of plausible values for the true level.
