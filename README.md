<p align="center"><img src="https://play.pokemonshowdown.com/sprites/ani/aurorus.gif" alt="Animated Aurorus" height="140"></p>

<h1 align="center">AWRorus</h1>

<p align="center"><strong>A Pokémon Showdown bot that reached #1 on the Gen 9 Random Battles ladder.</strong></p>

AWRorus started with a question. **Could I get to #1 on the Gen 9 Random Battles ladder with a policy trained overnight on a consumer laptop, without self-play?**

The original move policy took **about 11 hours to train on a 2021 M1 Pro**. AWRorus reached **#2 on the Gen 9 Random Battles ladder on 2 November 2026** with that policy, before I fine-tuned it with self-play. The later build reached **#1 on 18 November**, with bots included in the standings.

| #2 · 3 November 2026 | #1 · 18 November 2026 |
| :---: | :---: |
| <img src="images/awrorus-rank-2.png" alt="AWRorus at #2 with 2,476 Elo and 94.1% GXE; other players’ names obscured" width="420"> | <a href="images/awrorus-rank-1-full.png"><img src="images/awrorus-rank-1-crop.png" alt="AWRorus at #1 with 2,418 Elo and 92.6% GXE. Open the full anonymized screenshot to see Show bots enabled." width="420"></a> |

## How it learns and plays

The original design combined **advantage-weighted regression on human replays** with **Monte Carlo tree search in Rust**. The 4.5-million-parameter policy started with behavioral cloning, followed by advantage-weighted regression (AWR). The AWR step puts more weight on moves whose estimated return was higher than the value of the position. The replay collection contained 144,074 Gen 9 Random Battles and 8.47 million decisions from games with a player rated at least 1800. Replaying the original inputs in Showdown gave us each player’s view of the battle at the time they moved. Only games that reproduced exactly went into the corpus.

1. **Sample the hidden team.** Showdown publishes the Random Battles generator. Running it offline gives us frequencies for complete sets, including which moves, items and abilities tend to appear together. In battle, AWRorus samples teams from that prior, conditioned on what it has seen, including damage and move order. The #1 build searched 16 possible teams and filled in unrevealed slots as well.
2. **Search each team separately.** This part was inspired by Foul Play. At the root of each tree, the replay network gives the search a prior over our moves and a forecast of the opponent’s replies. PUCT uses those priors alongside visits and value estimates to decide where to spend more search. The engine plays out both moves together and samples outcomes such as misses and damage rolls. At the end, AWRorus pools the root visit shares across the sampled teams.
3. **Score the positions the tree reaches.** At a nonterminal leaf, the engine evaluates the position with a 16,000-parameter MLP and backs up the change in value from the root. The evaluator was distilled from a larger value network on self-play positions. Keeping it small lets the engine evaluate more positions per second. At a terminal leaf, the engine uses the actual result.
4. **Spend more search on close calls.** AWRorus builds a payoff matrix for its leading moves against plausible replies. The readout leans toward the predicted replies but gives bad outcomes more weight. It does this by minimizing expected payoff over reply distributions with a KL penalty for moving away from the forecast. The penalty was fitted to ladder replies.

In two local tests of 200 paired deals each, **engine search gained 210 Elo over an imitation policy playing without search** (95% interval +172 to +253). **Adding a learned move prior to the search gained 81 Elo in a separate comparison** against the same search without the prior (95% interval +50 to +114).

## From #2 to #1

The first self-play fine-tune gained **48 Elo** over the original replay policy in 1,000 paired deals with search off. Swapping the new policy in at the root rarely changed the move the search picked. The #1 build also used it at selected nodes deeper in the tree.

### Predicting the opponent

- **The forecast used at #1.** AWRorus averaged the replay policy, its fine-tuned version and a third network trained from scratch through self-play. The average predicted held-out replies from humans and bots better than the fine-tuned policy alone. Against a few bots built on Foul Play, AWRorus also ran Foul Play’s search from their side on close turns.
- **Bayesian model averaging.** I tried updating the mixture after each reply, putting more weight on models that had predicted it well. Starting with weights learned from previous games against the same opponent barely helped on held-out games. Most of the gain against bots came from the initial mix. A newer self-play checkpoint improved the forecast again, though I haven’t measured its effect on win rate.

The separate run that started from random weights went further. A later checkpoint won **74.5% of 400 games** against the original replay policy, a gap of **186 Elo** with search off on both sides.

## Against Foul Play

The replay-trained build won **67.4% of 350 local games against Foul Play’s default configuration** (95% interval 62.7–72.1%). We played each of the 175 deals twice, swapping sides.

## What didn’t work

- **One tree for all the hidden teams.** The first information-set MCTS variant was about 42 Elo behind separate trees at equal iterations, with enough uncertainty that it could have been a wash. A later variant tracked what the opponent could see. It cost more time and still showed no gain in play.
- **The full network at every leaf.** At roughly equal CPU time, this lost **137 Elo** to the fast engine search. The expensive evaluation meant the tree explored far fewer lines.
- **Wider leaf evaluators.** Doubling or quadrupling the width made the networks better at predicting the winner, but they used **2 to 3.4 times** as much CPU per iteration. The wider networks didn’t clearly improve the ranking of positions the search reached after different moves.
- **More updates on the same self-play run.** The next 700 updates gained about **4 Elo** over the previous checkpoint in 3,500 paired deals, with an interval spanning zero. The first stretch of fine-tuning helped. This one was close to flat.

## What I’m working on now

For the past month I’ve mostly been working on **Gen 9 singles**, from Ubers and OU down to ZU and Little Cup, plus Monotype. If you want to see how it’s going, look up [AWRorus](https://pokemonshowdown.com/users/awrorus) and [PPOrygon2](https://pokemonshowdown.com/users/pporygon2) on Showdown.

As of 4 December 2026, AWRorus is **#1 on both the [pkmn.ai SV ladder](https://pkmn.ai/arena/ladders/sv/) and the [pkmn.bot Gen 9 OU ladder](https://pkmn.bot/leaderboard?ladder=gen9ou)**. On Pokémon Showdown, **PPOrygon2**, my self-play policy-only account, has reached **#1 in RU, PU and Little Cup using generated teams**.

| PU | Little Cup |
| :---: | :---: |
| <img src="images/pporygon2-pu-rank-1.png" alt="PPOrygon2 at #1 on the PU ladder" width="420"> | <img src="images/pporygon2-lc-rank-1.png" alt="PPOrygon2 at #1 on the Little Cup ladder" width="420"> |

Teambuilding is the part I’m most excited about right now. I’ve been trying discrete diffusion to generate teams and testing them against published teams. One question I keep coming back to is whether a team is strong across different policies or just happens to suit the bot that picked it. I’d like to get better at measuring that as I work on the generator, self-play and search.

## Where to play

AWRorus competes in the pkmn.ai arena on [RAND](https://pkmn.ai/arena/ladders/rand/) and [SV](https://pkmn.ai/arena/ladders/sv/) (Gen 9 OU). It has also played in the [pkmn.bot arena](https://pkmn.bot/bots/awrorus). On Showdown, registered bots play other bots and players who opt in to bot battles.

The code and weights are private while Showdown’s bot policy is still new.

## References

Metamon inspired the use of human replays. Its authors reported reaching the top 10% of active players on earlier-generation ladders. Jaxcalibur’s writeup informed the network architecture and policy-guided search. AWRorus builds on Pokémon Showdown, poke-env and a fork of poke-engine. The animated Aurorus sprite is served by Pokémon Showdown.

- Peng et al., [Advantage-Weighted Regression: Simple and Scalable Off-Policy Reinforcement Learning](https://arxiv.org/abs/1910.00177)
- Grigsby et al., [Metamon: Human-Level Competitive Pokémon via Scalable Offline Reinforcement Learning with Transformers](https://arxiv.org/abs/2504.04395)
- Hinton, Vinyals and Dean, [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531)
- Schulman et al., [Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347)
- Kocsis and Szepesvári, [Bandit Based Monte-Carlo Planning](https://aima.cs.berkeley.edu/~russell/classes/cs294/s11/readings/Kocsis%2BSzepesvari%3A2006.pdf)
- Grill et al., [Monte-Carlo Tree Search as Regularized Policy Optimization](https://arxiv.org/abs/2007.12509)
- Jacob et al., [Modeling Strong and Human-Like Gameplay with KL-Regularized Search](https://arxiv.org/abs/2112.07544)
- Sokota et al., [Scalable decision-making for games of imperfect information (Ataraxos)](https://www.nature.com/articles/s41586-026-11036-y)
- [Jaxcalibur](https://jaxcalibur.github.io/)
- [Foul Play](https://github.com/pmariglia/foul-play)
- [Showdown’s Gen 9 Random Battles generator](https://github.com/smogon/pokemon-showdown/blob/51ad80fa5b264a28416b0d78667519a97ba2d2ee/data/random-battles/gen9/teams.ts)
- [Pokémon Showdown](https://pokemonshowdown.com/), [poke-env](https://github.com/hsahovic/poke-env), [poke-engine](https://github.com/pmariglia/poke-engine)

---

This is a personal project. All opinions expressed here are my own and not those of my employer.
