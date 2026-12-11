# Ask, Verify, Teach: Deep RL

CSC173 — Intelligent Systems

- **Pair number:** Not provided
- **Partner 1:** Jan Atkinson Bolando — 2023-1021 — ChatGPT
- **Partner 2:** Kilmer Douglas Bernardo Danganan — 2023-1721 — ChatGPT and Gemini

**Work note:** The recorded experiment results and teach-back checks are based on the partners’ reports. Partner 1 received AI assistance with the warm-up and exit ticket; those answers do not meet the independent-work requirement. Some station wording and verification notes were AI-assisted; the AI log identifies reconstructed prompts and checks that could not be established from the slides.

## Warm-up (each partner, before comparing)

### Partner 1

- **W1.** An RL agent learns through trial and error by receiving rewards and penalties. It is like playing a video game without a tutorial, learning from mistakes and improving with each attempt until reaching the goal.
- **W2.** My estimate is γ ≈ 0.87. It depends on how much the agent values future rewards compared to immediate rewards, like saving money instead of spending it immediately.
- **W3.** I would choose the shortcut because I consider a 10% chance of slipping low enough and am willing to take that risk to reach the goal faster.

*These are Partner 1's stated ideas with AI-assisted wording and guidance; W2 was supplied after reviewing the demo rather than as an independent initial prediction.*

### Partner 2

- **W1.** A reinforcement learning agent gets feedback (rewards) after interacting with the environment.
- **W2.** 0.836
- **W3.** I would take a longer path through the middle because it would be a high risk, high reward when walking next to a cliff.

## Station A (Partner 1) — The RL problem (slides 3–8)

### Explore

**A1 — Slide 5.** The robot first reached the trophy at episode 9. It reached the trophy in 10 of the last 10 episodes by episode 24. Its final route took 16 steps, equal to the displayed shortest path. The final return was 8.5 and exploration ε = 0.09.

**A2 — Slide 6.** The episode ended at T = 5. The trajectory was:

`S₀, A₀, R₁, S₁, A₁, R₂, S₂, A₂, R₃, S₃, A₃, R₄, S₄, A₄, R₅, S₅`

Rewards: R₁ = 0, R₂ = +1, R₃ = +5, R₄ = 0, R₅ = +10. Total reward = 16. S₅ is the final state.

**A3 — Slide 8.**

| Discount factor | G(snack) | G(feast) | Preference |
|---|---:|---:|---|
| 0.8 | 2.00 | 1.34 | Snack now |
| 0.9 | 2.00 | 3.87 | Feast later |

The switch occurs at γ ≈ 0.836, where 2 = 10γ⁹.

### Verify

- ✅ **Markov property:** Slide 7 states that the future state depends only on the current state and action, not the complete history. A maze with all relevant information represented by the current state illustrates this; a motion problem that omits momentum from the state may fail to satisfy the property.
- ✅ **Discount factor:** Slides 7–8 show that future rewards matter more as γ approaches 1. The snack/feast results above demonstrate this. The AI compared receiving ₱200 today with receiving ₱1,000 in nine days; the analogy agrees with the demo because the value assigned to delayed rewards depends on γ.
- ✅ **Return calculation:** Using Slide 7's equation and the Slide 6 rewards, G₀ = 0 + 0.9(1) + 0.9²(5) + 0.9³(0) + 0.9⁴(10) = 0 + 0.9 + 4.05 + 0 + 6.561 = **11.511**. This matches the recorded calculation. Total undiscounted reward is 16, not 11.511.
- ✅ **Reward indexing:** Slide 6 defines Rₜ₊₁ as the feedback received after action Aₜ. The first reward is R₁ after A₀, as shown in A2.
- ✅ **Trial and error:** Slide 5 shows failures in early episodes and later successful routes; by episode 24, the robot reached the trophy in 16 steps and had ten consecutive successes. This supports learning through interaction and feedback.

### Summary (three bullets)

- The agent learns by acting in an environment and receiving feedback rather than being given the correct action.
- The Markov property allows the next-state distribution to depend on the present state and action instead of the entire history.
- The discount factor controls how much future rewards matter when an agent evaluates its choices.

### Quiz question for Partner 2

Why does an agent prefer the immediate reward at γ = 0.80 but the delayed reward at γ = 0.90?

## Station B (Partner 2) — Agent components (slides 10–13)

### Explore

**B1 — Slide 11.**

| Run | Right | Up |
|---|---:|---:|
| Deterministic, 100 samples | 100 | 0 |
| Stochastic, 100 samples, trial 1 | 61 | 39 |
| Stochastic, 100 samples, trial 2 | 80 | 20 |

The two stochastic trials together produced 141 Right and 59 Up actions (70.5% Right). The deterministic counts (100 Right and 0 Up) were personally observed, as confirmed by Partner 1 during consolidation.

**B2 — Slide 11.** At π(Right∣s₅) = 0.5, the Up and Right arrows have equal probability weights. At 1.0, the Up arrow disappears and only Right remains. This represents deterministic action selection. 

**B3 — Slide 12.** The cell beside the trophy has value −1. The starting cell has value −7. A value of −8 means eight steps to reach the trophy, with cumulative reward −8 under the slide's step-cost convention.

### Verify

- ✅ **V versus Q:** Slide 12 defines Vπ(s) as the expected return from a state following π, and Qπ(s,a) as the expected return after taking a specified action and then following π. In the AI's deterministic illustrative grid, V(s₅) = −2, Q(Right/Down) = −2, and Q(Left/Up) = −4, given cost −1 and γ = 1; these follow from path lengths and are not the stochastic lecture grid values.
- ✅ **Action selection:** Slides 12 and 22 support directly comparing Q-values. V alone does not rank actions without knowledge of their consequences, such as a transition/reward model. Greedy action selection with Qπ improves a policy but does not necessarily yield a globally optimal policy unless Q is optimal.
- ✅ **Stochastic counts:** Slides 10–11 give expected Right count 100 × 0.7 = 70, not a guaranteed exact count. Actual results were 61 and 80; their combined proportion was 70.5%, consistent with the probability.
- ✅ **Model-free robot:** Slide 5 uses tabular Q-learning with ε-greedy exploration. Slide 13 distinguishes model-free learning through direct interaction from model-based learning using transition and reward models for planning. The AI's recommendation that the robot would need such models and planning is consistent with the slide.

### Summary (three bullets)

- A deterministic policy always chooses the same action from a given state, while a stochastic policy samples from a probability distribution.
- V estimates the return of a state, whereas Q estimates the return of a state-action pair and allows direct greedy action selection.
- Model-free agents learn from experience, whereas model-based agents use transition and reward models to predict outcomes and plan.

### Quiz question for Partner 1

If π(Right∣s₅) = 0.7, must exactly 70 of 100 samples be Right? What happens when the probability becomes 1.0?

## Station C (Partner 1) — Grid World by hand (slides 15–20)

### Explore

**C1 — Slide 16.**

| State and action | Intended | Slipped | Average reward |
|---|---:|---:|---:|
| s₈, Right toward goal | 93 (s₉) | 7 (5 to s₅, 2 to s₇) | 9.30 |
| s₃, Right into wall | 91 (stay at s₃) | 9 (6 to s₆, 3 to s₂) | −0.91 |

The second average is negative because intended moves hit the wall and give −1, while the successful slips to adjacent cells give 0. Each trial has 100 samples.

**C2 — Slide 18.** Initial V values are zero, γ = 0.9 and slip = 10%.

| Action from s₈ | Observed Q-value |
|---|---:|
| Right | 9.00 |
| Up | 0.50 |
| Left | 0.50 |
| Down | −0.57 |

**C3 — Slide 19.** At γ = 0.9 and slip = 10%, the value iteration demo converged (one recorded run: 20 sweeps, largest change 0.0000).

| Condition | State | Value | Best action |
|---|---|---:|---|
| No cliff | s₁ | 6.96 | Right/Down |
| No cliff | s₅ | 8.68 | Right/Down |
| No cliff | s₈ | 9.78 | Right |
| No cliff | s₃ | 8.62 | Down |
| s₆ cliff | s₃ | 4.67 | Left |

With the cliff on, the recorded demo converged after 17 sweeps, with largest change 0.0000. The goal gives +10, and the cliff gives −10; both are terminal. The final readout after selecting s₃ was:

| Action from s₃ (cliff enabled) | Q-value |
|---|---:|
| Right | 2.694 |
| Up | 2.694 |
| Left | 4.666 |
| Down | −8.370 |

### Verify

- ✅ **Bellman action values:** Slide 18 matches all four AI calculations. With zero continuation values, Right = 0.9(10) + 0.05(0) + 0.05(0) = 9.00; Up = 0.9(0) + 0.05(10) + 0.05(0) = 0.50; Left = 0.9(0) + 0.05(10) + 0.05(0) = 0.50; Down = 0.9(−1) + (0.1/3)(10) + (0.1/3)(0) + (0.1/3)(0) = −0.5667 ≈ −0.57.
- ✅ **Cliff avoidance:** Slide 19 shows that s₃ changes from Down to Left after s₆ becomes a cliff. Moving Down has a 90% probability of entering the −10 terminal cliff; Left offers a safer expected outcome.
- ✅ **Q(s₃, Down), cliff on:** The final Slide 19 readout was −8.370 for Down and 4.666 for Left, confirming the AI’s prediction that Left is preferable. Using the rounded V(s₂) = 7.00, the Down value is approximately 0.9(−10 + 0) + 0.1(0 + 0.9 × 7.00) = −8.37, matching the observed result.
- ✅ **Terminal value:** Slide 19 explicitly states that s₆ is terminal, the episode ends there, and V = 0. The arrival reward is received once; no future reward follows. Slide 18's setup label V(s₉) = 10 refers to a confusing representation of the goal payoff; its actual calculation uses zero continuation.

### Summary (three bullets)

- In a stochastic environment, the action chosen by the agent is not always the move that happens.
- The Bellman equation combines transition probabilities, immediate rewards and discounted future values to estimate expected returns.
- Value iteration updates state values until they converge, and the best policy can change when new risks or penalties are introduced.

### Quiz question for Partner 2

Why does s₃ prefer Left instead of Down when s₆ becomes a cliff on Slide 19?

## Station D (Partner 2) — Going deep (slides 22–27)

### Explore

**D1 — Slide 22.**

| State | Q(Left) | Q(Right) | Greedy action |
|---|---:|---:|---|
| s₁ | 0.5 | 0.2 | Left |
| s₂ | −0.1 | 0.8 | Right |
| s₃ | 0.0 | 0.0 | Tie (either) |
| s₄ | 1.0 | −0.5 | Left |

**D2 — Slide 23.** A 100 × 100 grid has 10,000 states and 40,000 Q-values with four actions (156.3 KB as displayed, using 32-bit floats). An 84 × 84 grayscale image with 256 levels per pixel has 256⁷⁰⁵⁶ possible states. The demo displays approximately 10^16992.

**D3 — Slide 24.** The critic outputs a single value estimate, and the actor outputs a probability for each action in the demonstration.

**D4 — Slide 27.** Highlighting Actor-Critic identifies PPO, DDPG and SAC.

### Verify

- ✅ **DQN discrete actions:** Slides 22 and 26 show that standard DQN outputs Q-values for a finite set of actions and selects the maximum. Enumerating infinitely many continuous actions is impractical for standard DQN.
- ✅ **Replay and target networks:** Slides 26–27 support reusing data and stabilizing training. ❓ Specific implementation details (random sampling to reduce correlation and slower/gradual target updates) are consistent with standard DQN but not explicitly established by the tables; these details could not be verified from the deck alone.
- ✅ **REINFORCE:** Slides 26–27 identify high gradient variance and full episodic returns. The AI's explanation that varied sampled outcomes produce noisy estimates is consistent with this; slower convergence is a possible consequence, not a measured result.
- ✅ **Grayscale state count:** 84 × 84 = 7056; log₁₀(256⁷⁰⁵⁶) = 7056 log₁₀(256) ≈ 16992.5412. The AI rounded the exponent to 16993; Slide 23 truncates it to 16992. Both use the same underlying count, so the AI's nearest-exponent approximation is not a mistake.
- ✅ **Continuous control:** Slides 24, 26 and 27 support Actor-Critic methods for continuous actions. DDPG specifically matches vehicle trajectory following; SAC is another suitable option. Standard DQN would require discretization. ❓ No slide establishes DDPG as universally best for real vehicles.
- ❌ **Gemini lecture scope only:** Gemini also listed TD3, which is not among the five algorithms on Slide 27. It explicitly stated it could not see the slide and was giving general examples, so this is not a factual error. Its general claims about continuous actor outputs and DQN's discrete argmax agree with the deck. The 20³ = 8000 illustrative discretization is correct. ❓ Detailed parameterizations and driving effects are outside the slide evidence.

### Summary (three bullets)

- Q-tables become impractically large for high-dimensional observations, so deep RL uses neural networks to approximate values and policies.
- The actor proposes actions and the critic evaluates expected returns; actor-critic approaches can handle continuous controls, unlike standard DQN.
- Experience replay and target networks stabilize DQN; REINFORCE uses noisy full-episode returns; PPO, DDPG and SAC are actor-critic approaches.

### Quiz question for Partner 1

In Slide 22, both Left and Right have Q = 0.0 in s₃. Which action can a greedy policy choose, and why?

## Teach-backs

Both partners confirmed the four listener checks and actual quiz answers.

| Station | Claim checked by listener | Slide | ✅/❌ | Listener initials | Actual quiz answer | Right? |
|---|---|---:|---|---|---|---|
| A | At γ = 0.80 the agent prefers the immediate reward; at γ = 0.90 it prefers the delayed reward. | 8 | ✅ | KDBD | A higher discount factor makes future rewards more valuable, while a lower discount factor makes immediate rewards more desirable. | ✅ |
| B | At probability 0.7, the policy does not guarantee exactly 70 Right actions out of 100; at 1.0 it always chooses Right. | 11 | ✅ | JAB | No. 70 is the expected count, not a guarantee. At probability 1.0 the agent always selects Right; all 100 samples are Right and only the Right arrow remains. | ✅ |
| C | With the cliff enabled, Q(s₃, Left) = 4.666 and Q(s₃, Down) = −8.370. | 19 | ✅ | KDBD | Moving Down has a high probability of entering the cliff and receiving a −10 reward. Moving Left provides a safer route with a higher expected return. | ✅ |
| D | Left and Right are both greedy actions at s₃ because their Q-values tie at 0.0. | 22 | ✅ | JAB | Either Left or Right. Both maximize Q at 0.0, so either is greedy; a positive Q-value is not required. | ✅ |

## Catch the AI

| Your prompt | What the AI said | Why it’s wrong (slide + numbers) |
|---|---|---|
| In a 3×3 reinforcement learning Grid World, an agent has a 90% chance of moving in its intended direction and a 10% chance of slipping. If the agent attempts to move Right 100 times, how many times will it move as intended and how many times will it slip? Give your reasoning. | ChatGPT correctly predicted 90 intended moves and 10 slips on average, but described the transition rule as “90% intended, 10% perpendicular slip.” | Slide 16 distributes the 10% slip probability among the other valid neighbouring squares. From s₈, choosing Right gives P(s₉) = 0.90, P(s₅) = 0.05 and P(s₇) = 0.05. Our 100-sample demo produced 93 intended moves, 5 slips Up and 2 slips Left. Left is opposite Right, not perpendicular; a perpendicular-only model would assign probability zero to those two observed outcomes. |

The expected counts themselves were correct; the incorrect part for our lecture was the assumed slip distribution. The prompt did not specify the demo’s slip rule, so this is a demonstrated mismatch with the lecture’s environment rather than a general mathematical error. The activity explicitly suggests testing Grid World without providing the slip rule.

## Exit ticket (each partner alone, no AI)

### Partner 1

*AI-assisted responses; E1 and E2 were refined with assistance, and E3 and E4 were supplied as reference answers. These cannot be claimed as independent no-AI work.*

- **E1.** The four elements are the current state, action, reward and next state. The reward is the agent's only learning signal because it provides feedback on the action taken.
- **E2.** 10 × 0.9 × 0.9 × 0.9 = 7.29. The future reward is worth less than the immediate reward of 8, so receiving 8 now is preferable.
- **E3.** Based on our experiment on Slide 19, the agent preferred the longer and safer route because taking the shortcut introduced the risk of slipping into the cliff and receiving a negative reward.
- **E4.** An Atari game played from pixels has too many possible states to store in a Q-table. Instead, a deep neural network is used to approximate Q-values.

### Partner 2

- **E1.** State (S<sub>t</sub>), Action (A<sub>t</sub>), Reward (R<sub>t+1</sub>), Transition Probabilities. The agent's only learning signal is Reward (R<sub>t+1</sub>).
- **E2.** 10 × γ<sup>3</sup> = 10 × (0.9)<sup>3</sup> = 10 × 0.729 = 7.29. Since 7.29 < 8, receiving +10 three steps from now is worth less than receiving +8 right now.
- **E3.** The agent avoids the shorter path near the cliff because the risk of slipping and receiving a large negative reward makes the longer, safer path more rewarding in terms of expected return.
- **E4.** A Q-table is impractical for Atari games because pixel-based images create an enormous number of possible states, making it impossible to store a Q-value for every state-action pair in practice. It is replaced by a Deep Neural Network (DNN) that approximates Q-values and generalizes across similar states.

## References

- [Deep Reinforcement Learning lecture deck](https://jjmmontemayor.github.io/csc173-1s-2026/lecture/CSC173-Deep-Reinforcement-Learning)
- [Activity instructions](https://github.com/jjmmontemayor/csc173-1s-2026/blob/main/activities/05/CSC173_AskVerifyTeachDeepRL.md)
- [AI logs](ai-log.md)

## Quiz answers

- **A:** At γ = 0.9 the feast is worth 3.87, exceeding the snack's 2.00. At γ = 0.8 the feast is worth 1.34, so the snack is preferred.
- **B:** No. 70 is the expected count; actual stochastic samples vary. At 1.0 the policy chooses Right every time, so all 100 samples are Right.
- **C:** Down has a 90% chance of entering the −10 terminal cliff; Left offers a better expected return and avoids the immediate intended cliff transition.
- **D:** Either Left or Right, since both maximize Q at zero. A greedy action does not have to have a positive value.
