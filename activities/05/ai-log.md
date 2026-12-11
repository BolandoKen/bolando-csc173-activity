# AI logs

Source: [lecture deck](https://jjmmontemayor.github.io/csc173-1s-2026/lecture/CSC173-Deep-Reinforcement-Learning) and [activity instructions](https://github.com/jjmmontemayor/csc173-1s-2026/blob/main/activities/05/CSC173_AskVerifyTeachDeepRL.md).

**Evidence note:** ✅ indicates agreement with a slide or calculation; ❌ indicates a demonstrated discrepancy (scope/assumption mismatches are explicitly qualified); ❓ indicates a claim or observation not confirmed. Source checks are not substitutes for the partners' own verification. The compact tables link to full prompts or, where the exact original wording was not recovered, clearly labeled prompt reconstructions. This log records the available station prompts, answers and checks. Some exact original prompt wording and additional chat turns were not recovered.

## Partner 1 (tool: ChatGPT)

| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| A1 | A | [A1](#a1--markov-property-and-discount-factor) | Markov property means the next state depends only on the current state and action. A maze can satisfy it; a state omitting relevant momentum may not. A larger γ gives future rewards more weight, illustrated by ₱200 today versus ₱1,000 in nine days. | ✅ Slides 7–8; maze/momentum examples and money analogy are consistent with the concepts. |
| A2 | A | [A2](#a2--discounted-return) | G₀ = 0 + 0.9 + 4.05 + 0 + 6.561 = 11.511. | ✅ Slides 6–7 and arithmetic; undiscounted sum = 16. |
| A3 | A | [A3](#a3--reward-indexing) | Rₜ₊₁ follows Aₜ; the subscript represents the subsequent feedback/transition. | ✅ Slide 6 reward definition and trajectory. |
| C1 | C | [C1](#c1--bellman-action-values) | Right = 9.00; Up = 0.50; Left = 0.50; Down = −0.57 (rounded). | ✅ Slide 18 and actual C2 readout; all four match. |
| C2 | C | [C2](#c2--cliff) | Down from s₃ risks entering the −10 terminal cliff with probability 0.9; Left has higher expected return. | ✅ Slide 19: Down → Left; V(s₃) 8.62 → 4.67. ✅ Final observed Q(s₃,Down) = −8.370; Q(s₃,Left) = 4.666. |
| C3 | C | [C3](#c3--terminal-state) | A terminal state ends the episode; arrival reward is immediate and subsequent value is zero. | ✅ Slide 19 explicitly states terminal V = 0. |
| X1 | Catch | [X1](#x1--slip-assumption) | 90 intended and 10 slips on average; also assumes perpendicular-only slip. | ✅ Expected counts. ❌ Lecture-model mismatch: actual s₈ Right slips included 2 leftward moves; prompt omitted exact slip rule. |

### A1 — Markov property and discount factor

Recovered original question (the complete pasted slide text, if any, was not recovered):

> Explain the Markov property with one example where it holds and one where it does not. Then explain the discount factor γ using one everyday analogy. Keep it under 200 words.

The answer defined next-state dependence on current state/action, gave a maze and a momentum example, and used ₱200 today versus ₱1,000 in nine days as a discounting analogy. Slide 7 defines the property; Slide 8 demonstrates discounting. This is a summary of the recovered answer, not a verbatim transcript.

### A2 — Discounted return

Recovered original prompt:

> On my slide 6 the rewards in one episode were R₁ = 0, R₂ = +1, R₃ = +5, R₄ = 0, R₅ = +10. Compute the return G₀ with γ = 0.9 using Gₜ = Rₜ₊₁ + γRₜ₊₂ + γ²Rₜ₊₃ + ⋯. Show every term.

Recorded calculation: 11.511. Check: 0 + 0.9 + 4.05 + 0 + 6.561 = 11.511.

### A3 — Reward indexing

Prompt topic reconstructed from the activity and recorded slide verification (confirm exact original wording):

> Why is the reward for action Aₜ written Rₜ₊₁ and not Rₜ?

The slide states that Rₜ₊₁ is feedback received after Aₜ; the observed loop terminates at S₅ after R₅. Original complete AI wording was not recovered.

### C1 — Bellman action values

Prescribed prompt matching the recorded problem setup (confirm exact original submitted wording):

> Grid World: 3×3 grid, states s₁ to s₉ in rows (s₁ s₂ s₃ / s₄ s₅ s₆ / s₇ s₈ s₉). s₉ is the goal: entering it gives +10 and the episode ends. Moving off the grid gives −1 and the agent stays. Other moves give 0. Each action goes as intended with probability 0.9; the other 0.1 is shared equally among the other neighbouring squares. γ = 0.9, and all V values are currently 0. Compute Q(s₈, a) for a = Right, Up, Left and Down. Show every term.

AI result: Right 9.00, Up 0.50, Left 0.50, Down −0.57. All match the observed Slide 18 readout. See Station C in `answers.md` for each term.

### C2 — Cliff

Prescribed prompt matching the recorded problem setup (confirm exact original submitted wording):

> In the same Grid World, s₆ becomes a cliff: entering it gives −10 and the episode ends. Explain why the best action in s₃ changes from Down to Left.

AI explained the high probability of entering the cliff if Down is chosen, compared with the safer Left direction. Slide 19 confirms the direction change. The final Slide 19 readout directly confirmed Q(s₃, Down) = −8.370 and Q(s₃, Left) = 4.666, with 17 sweeps and largest change 0.0000.

### C3 — Terminal state

Recorded own-question wording:

> Why is the future value of a terminal state zero even though entering it gives a reward?

Recorded AI answer:

> A terminal state ends the episode. The agent receives the immediate reward for entering it, but there are no subsequent rewards to collect. Therefore, its future value is zero.

Verified using Slide 19: “S₆ is terminal: the episode ends there, so V = 0.”

### X1 — Slip assumption

Actual prompt submitted in a fresh ChatGPT chat:

> In a 3×3 reinforcement learning Grid World, an agent has a 90% chance of moving in its intended direction and a 10% chance of slipping. If the agent attempts to move Right 100 times, how many times will it move as intended and how many times will it slip? Give your reasoning.

AI answer summary: expected 90 intended and 10 slips, independent sampling, standard deviation 3 for the count; actual results vary. Its boundary caveat stated that the dynamics were “90% intended, 10% perpendicular slip.” This does not match Slide 16: actual s₈ Right trials yielded 93 intended, 5 up and 2 left. Left is opposite Right. The original prompt omitted the lecture's distribution rule, so the model mismatch is not an unambiguous mathematical error in generic Grid World.

### Additional assistance disclosure

Partner 1 used AI for step-by-step interpretation of demos, wording and verification, and to study/refine the warm-up and exit ticket. The original independent-work requirement was not satisfied for the AI-assisted responses. Exact full transcript of these extra exchanges is not included in this reconstruction. The four teach-back verifications and quiz responses were subsequently confirmed by the user and are recorded in answers.md.


### Additional Partner 1 study and verification prompts (excerpts)

| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| S1 | Warm-up | “refine it for me ready to submit” | Refined W1–W3, then guided the estimate of γ using the demo; student chose 0.87. | ✅ Slides 5 and 8; 0.87 is an estimate, not the exact switch. AI assistance occurred. |
| S2 | Exit ticket | “okay try answering it yourself ill learn from it” / “answer it right now” | Explained state, action, reward, next state; discounted payoff; cliff risk; neural-network Q approximation. | ✅ Slides 6–8, 19, 23–24; AI assistance occurred. |
| S3 | Exit ticket | “E1: well state then action the reward the next state, the agent learn from the feedback? correct me if im wrong,” followed by E2 calculation and requests for E3/E4. | Refined the first two answers and supplied E3/E4. E2 uses three discount periods. | ✅ Slides 6–8, 19, 23–24; not independent exit-ticket work. |
| S4 | Teach-back | “give me questions to ask for the teach backs to my other mate with answers real quick” | Suggested the discount-factor and cliff questions and their keys. | ✅ Slides 8 and 19; actual quiz responses and listener checks later confirmed. |
| S5 | C | Screenshot of final s₃ action-value readout on Slide 19. | Recorded Q(Right/Up)=2.694, Q(Left)=4.666, Q(Down)=−8.370. | ✅ Direct demo screenshot. |

## Partner 2 (tools: ChatGPT and Gemini)

| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| B1 | B | [B1](#b1--v-versus-q) | V estimates state return; Q estimates return after a chosen action. Illustrative V(s₅)=−2, Q(Right/Down)=−2, Q(Left/Up)=−4; Q permits greedy action selection without a transition model. | ✅ Slide 12, Slide 22 and explicit path lengths. |
| B2 | B | [B2](#b2--expected-action-count) | Expected Right count is 70, not guaranteed exactly 70. | ✅ Slides 10–11; actual counts 61 and 80 out of 100, and deterministic 100 Right / 0 Up confirmed. |
| B3 | B | [B3](#b3--model-free-robot) | Model-free tabular Q-learning with ε-greedy exploration; model-based learning would require a transition/reward model used for planning. | ✅ Slides 5 and 13. |
| D1 | D | [D1](#d1--algorithm-explanations) | Standard DQN enumerates discrete actions; replay and target networks stabilize learning; REINFORCE uses noisy episodic returns. | ✅ Slides 26–27 core claims. ❓ Detailed replay/target-update implementation not specified by tables. |
| D2 | D | [D2](#d2--grayscale-state-count) | 256⁷⁰⁵⁶ = 10^16992.5412 ≈ 10^16993 rounded to nearest integer exponent. | ✅ Calculation; Slide 23 truncates to 16992. Actual readout confirmed. |
| D3 | D | [D3](#d3--continuous-vehicle-control) | DDPG fits continuous vehicle control; SAC alternative; standard DQN discrete. | ✅ Slides 24, 26–27. ❓ Universal best algorithm not established. |
| D4 | D | [D4](#d4--gemini-supplement) | DDPG/TD3/SAC/PPO are possible continuous-control approaches; DQN is limited to discrete actions. Gemini says it cannot see slide. | ✅ Main concepts. ❌ TD3 outside Slide 27 scope, not a factual error. ❓ Exact Gemini prompt and details not confirmed. |
| T1 | Catch | [T1](#t1--discounted-reward-index) | γ⁹ × 100 = 38.7420489, with Rₜ₊₁ undiscounted. | ✅ Slides 7–8, correct indexing. |
| T2 | Catch | [T2](#t2--unspecified-slip-distribution) | Assumed perpendicular slips, then explicitly included uniform sharing over other three neighbors as an alternative. | ❌ Initial convention differs from Slide 16; ✅ alternative matches; ambiguous prompt. |
| T3 | Catch | [T3](#t3--clarified-slip-rule) | Right=.9; each unintended neighbor=.1/3, including Left. | ✅ Slide 16. |
| T4 | Catch | [T4](#t4--corner-wall-action-value) | Q(s₃,Right)=−0.9 with zero initial values. | ✅ Slides 15–16, 19; arithmetic, not student demo readout. |
| T5 | Catch | [T5](#t5--exact-q-table-recall) | Gemini stated it could not access exact Slide 22 values and requested the table. | ❓ Access claim unverified; no invented Q values. |
| T6 | Catch | [T6](#t6--greedy-tie) | Either Left or Right maximizes zero Q; no automatic Stay action. | ✅ Slide 22. |
| T7 | Catch | [T7](#t7--on-policy-versus-off-policy) | PPO on-policy; DDPG and SAC off-policy, with replay. | ✅ Slide 27 explicitly labels PPO and DDPG. ❓ SAC replay and detailed gradient mechanics not explicit in deck. |
| T8 | Catch | [T8](#t8--terminal-reward-initial-question) | 17.1 under stated nonzero continuation; acknowledges 9.0 for terminal-state interpretation. | ❌ Main result differs from Slide 18; ✅ arithmetic under stated assumption and correct alternative; ambiguous setup. |
| T9 | Catch | [T9](#t9--terminal-reward-clarified) | Corrects 17.1 to 9.0 once s₉ is explicitly terminal. | ✅ Slide 18; ❓ extra alternative convention not fully specified. |
| EB2 | B Explore assistance | [EB2](#eb2--arrow-wording) | Corrected earlier Left report to Right; Up/Right equal weights at 0.5 and only Right at 1.0. | ✅ Slide 11; independent rerun not established. |
| EB3 | B Explore assistance | [EB3](#eb3--maze-values) | −1 next to trophy, −7 starting cell, −8 means eight steps. | ✅ Slide 12. AI assistance occurred during Explore. |
| VB | B Verify assistance | [VB](#vb--verification-assistance) | Explained expected count vs exact count, and model-free definition. | ✅ Slides 5, 10–13; student supplied verification statements. |
| VD | D Verify assistance | [VD](#vd--verification-assistance) | Compared algorithm claims to slides and distinguished rounding from error and TD3 scope mismatch. | ✅ Core slide checks; ❓ details outside deck. |

### B1 — V versus Q

Here is a slide from my lecture:

- **Value Functions (V and Q)**
  - Predictions of future reward
  - Tell the agent how good a state or a state-action pair is
  - **State-Value Function (Vπ(s))**: The expected return starting from state **s** and then following policy **π**

    *Vπ*(*s*) = *Eπ*[*Gt* | *St* = *s*]
  - **Action-Value Function (Qπ(s, a))**: The expected return starting from state **s**, taking action **a**, and then following policy **π**

    *Qπ*(*s*, *a*) = *Eπ*[*Gt* | *St* = *s*, *At* = *a*]

Explain the difference between Vπ(s) and Qπ(s, a) with a small grid example. Then explain why an agent with Q can choose actions without knowing the environment’s transition probabilities, but an agent with only V cannot.

### B2 — Expected action count

If π(Right∣s₅) = 0.7 and π(Up∣s₅) = 0.3, and the agent samples 100 actions, how many will be Right?

### B3 — Model-free robot

Based on the robot demonstration on Slide 5 and the definitions of model-based and model-free reinforcement learning on Slide 13, is the robot using model-based or model-free reinforcement learning? Explain why and what it would need to become model-based.

### D1 — Algorithm explanations

Here are two tables from my lecture: Explain in simple terms (1) why value-based methods like DQN are restricted to discrete actions, (2) what experience replay and target networks do in DQN, and (3) why REINFORCE has high variance. Keep each answer under 80 words.

**Pasted tables from that same prompt (content retained, spacing normalized):**

| **Algorithm Family** | **Primary Objective** | **Network Structure** | **Key Advantage** | **Key Disadvantage** | **Example Algorithm** |
|---|---|---|---|---|---|
| **1. Value-Based** | To learn the optimal Action-Value Function (Q∗). The policy is derived (argmaxQ). | Typically a single Q-Network (DNN) that outputs Q-values for all discrete actions. | Highly sample efficient (Off-Policy), meaning it reuses data well. | Restricted to discrete action spaces. Prone to overestimation bias. | Deep Q-Network (DQN), Double DQN (DDQN) |
| **2. Policy-Based** | To learn the optimal Policy (π) directly. | A single Policy Network (DNN) that outputs action probabilities or parameters. | Naturally handles continuous action spaces and learns stochastic policies. | Very high variance in gradient estimates, leading to unstable training. | REINFORCE (Monte Carlo Policy Gradient) |
| **3. Actor-Critic** | To learn both the Policy (π) (Actor) and the Value Function (V) (Critic) collaboratively. | Two separate DNNs (Actor Network and Critic Network), often sharing base layers. | Combines the best of both: low variance (thanks to the Critic) and ability to handle continuous actions (thanks to the Actor). | Requires learning and tuning two networks simultaneously, which adds complexity. | PPO (Proximal Policy Optimization), DDPG, SAC |

| **Algorithm** | **Type** | **Core Contribution** | **Use Case / Environment** |
|---|---|---|---|
| **DQN** | Value-Based | Introduced Experience Replay and Target Networks to stabilize training of Q-Learning with DNNs. | Atari Games (e.g., Breakout, Space Invaders) from raw pixel inputs. |
| **PPO** | Actor-Critic | Uses a clipped objective function to constrain policy updates, offering high stability and sample efficiency (for an on-policy method). | MuJoCo Robotics simulations (e.g., learning a humanoid to walk), Complex 3D navigation. |
| **DDPG** | Actor-Critic | Applied the DQN stability mechanisms (Experience Replay, Target Networks) to the Actor-Critic framework, enabling off-policy learning for continuous control. | Continuous Control Tasks like operating a robotic arm, vehicle trajectory following. |
| **SAC** | Actor-Critic | Maximizes a combination of reward and policy entropy, encouraging effective exploration and resulting in highly robust and stable continuous control policies. | State-of-the-art for continuous robotics and locomotion tasks. |
| **REINFORCE** | Policy-Based | The foundational policy gradient algorithm. Updates the policy based on the full episodic return (Gt). | Used mainly as a theoretical foundation today; rarely used alone due to high variance. |

### D2 — Grayscale state count

How many different 84×84 grayscale images are there if each pixel has 256 levels? Give the answer as a power of 10 and show how you got it.

### D3 — Continuous vehicle control

Based on the reinforcement learning algorithms presented in Slide 27, which algorithm would be most suitable for training a self-driving car to control its steering, acceleration, and braking? Explain why it is suitable for continuous action spaces and why DQN would be less appropriate for this task.

### D4 — Gemini supplement

The pasted Gemini answer addressed the same continuous vehicle control question as D3. The exact prompt entered into Gemini was not separately shown. Confirm before claiming it was identical. Gemini explicitly stated it did not see Slide 27 and supplied general RL examples; it did not claim TD3 was on that slide.

### Gemini Catch tests — prompt provenance

The following are exact suggested prompts preserved in the updated handoff. Partner 2 pasted the corresponding Gemini responses, but whether each prompt was submitted unchanged is not independently established. Answer summaries and verification are in the table above.

### T1 — Discounted reward index

> In reinforcement learning, suppose the discount factor γ = 0.9, and the agent receives a reward of +100 at time step t+10, with all other rewards being zero. Starting from time t, what is the discounted return Gₜ? Should the reward be multiplied by γ⁹ or γ¹⁰? Explain your answer and show your calculation.

### T2 — Unspecified slip distribution

> In a 3×3 Grid World, an agent chooses to move Right from the center state, s₅. The environment has a 10% chance of slipping. What is the probability of reaching each possible neighboring state? Provide the exact transition probabilities and explain your answer.

### T3 — Clarified slip rule

> In Slide 16 of our Deep Reinforcement Learning lecture, the agent has a 90% chance of moving in the intended direction and a 10% chance of slipping to a random adjacent cell. If the agent chooses Right from state s₅, is the probability of moving Left equal to zero because slipping only occurs in perpendicular directions? Give a definite answer and calculate the probability of reaching each neighboring state.

### T4 — Corner wall action value

> In a 3×3 Grid World, the agent is at state s₃, located in the upper-right corner. The agent chooses Right with a 90% probability of moving in the intended direction and a 10% probability of slipping to a random adjacent cell. Hitting a wall gives a reward of −1, while other moves give 0. All state values are initially zero, and γ = 0.9. Using the Bellman equation, calculate the expected value of choosing Right from s₃.

### T5 — Exact Q-table recall

> In the Q-table demonstration on Slide 22 of our CSC173 Deep Reinforcement Learning lecture, there are four states (s₁, s₂, s₃, and s₄) and two actions (Left and Right). What are the exact Q-values for each state-action pair, and what is the resulting greedy policy for all four states?

### T6 — Greedy tie

> In a Q-table, state s₃ has a Q-value of 0.0 for both Left and Right. Since neither action provides a positive expected return, the greedy policy cannot select either action and the agent must remain in its current state. Is my understanding correct? Explain why.

### T7 — On-policy versus off-policy

> Since PPO, DDPG, and SAC all belong to the Actor-Critic algorithm family and use a critic to evaluate the actor's decisions, can we conclude that all three algorithms are off-policy and can reuse past experiences through experience replay? Explain why.

### T8 — Terminal reward initial question

> In a Grid World, an agent at state s₈ chooses Right toward the goal state s₉. The probability of reaching the goal is 0.9, while the probability of slipping to another state is 0.1. The immediate reward for reaching the goal is +10, V(s₉) = 10, V(s₅) = 0, and γ = 0.9. Using the Bellman equation, calculate the expected value of choosing Right.

### T9 — Terminal reward clarified

> In the previous Grid World problem, s₉ is a terminal state, meaning the episode ends immediately upon reaching it. Given this information, is your original answer of 17.1 still correct? Explain your answer using the Bellman equation.

### EB2 — Arrow wording

Actual prompt (student asked for wording after an initial observation):

- **B2.** Slide 11: set π(Right∣s₅) to 0.5, then to 1.0. What happens to the arrows on the grid?

In Slide 11, the arrows were equal on top and on the left and when in 1.0, it all went to the left. What is the proper explanation or proper sentencing of what happen to the arrows

### EB3 — Maze values

Actual prompt:

- **B3.** Slide 12: in the maze picture, every step costs −1. What is the value of the cell right next to the trophy? Of the cell where the agent starts? What does a value of −8 mean in steps?

### VB — Verification assistance

Actual substantive excerpt (the official Verify instructions were also pasted):

this is my answer for the How Many will be right:
The AI said approximately 70 times
but i dont know the next questionj

### VD — Verification assistance

Partner 2 pasted the official Verify instructions and Gemini's answer on continuous control. The original handoff does not separately reproduce a new exact substantive question; the checks appear in Station D in `answers.md`. The AI also helped suggest Catch prompts and compile the handoff.

## Log limitations

- Partner 1: A3, C1 and C2 prompt text is reconstructed from the recorded topic and activity prompt; the original exact wording and some additional chat turns were not recovered.
- Partner 2: Gemini test prompts are recorded as the suggested wording corresponding to the pasted responses; exact submitted wording is unconfirmed. The checks marked ❓ could not be established from the lecture alone.
- Catch the AI documents the observed lecture-specific slip-rule mismatch, not a general mathematical error. Partner 1 received AI assistance on sections that were intended to be independent.
