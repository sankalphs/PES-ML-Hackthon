# Analysis Report

## Key Observations
The most challenging parts of this project were designing an effective reward structure for the RL agent and ensuring the agent could generalize across diverse word patterns. Balancing the agent's learning between penalizing repeated guesses and rewarding correct letter predictions required careful tuning. Insights gained include the importance of leveraging statistical information from the corpus (via HMM) to guide exploration and the impact of hyperparameter choices on learning stability and performance.

## Strategies
### HMM Design Choices
The HMM was designed to model letter probabilities at each position for words of different lengths. This allowed the agent to estimate which letters are most likely to appear in each blank, improving guess quality. Probabilities were normalized and stored for efficient lookup during gameplay.

### RL State and Reward Design
The RL state was encoded as the current word pattern and the set of guessed letters. The reward function was crafted to:
- Penalize repeated guesses (-4)
- Reward correct guesses (+12 plus a bonus for multiple occurrences)
- Penalize incorrect guesses (-10)
- Provide a large reward for winning (+150) and a penalty for losing (-100)
This structure encourages the agent to guess efficiently and avoid mistakes.

## Exploration vs. Exploitation
Exploration was managed using an epsilon-greedy strategy, where the agent initially explores randomly and gradually shifts towards exploiting learned Q-values and HMM probabilities. Epsilon decays over time, allowing the agent to rely more on its learned policy as training progresses. The integration of HMM probabilities into action selection further biases the agent towards statistically likely choices, balancing exploration with informed exploitation.

## Future Improvements
With another week, improvements would include:
- More sophisticated state encoding (e.g., tracking letter positions and frequencies)
- Advanced RL algorithms (e.g., Deep Q-Networks)
- Curriculum learning with progressively harder words
- Automated hyperparameter optimization
- Better handling of rare words and edge cases
- Visualization tools for agent decision-making and learning progress
