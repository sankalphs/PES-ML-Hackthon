# Hangman RL + HMM Project

## Overview
This project implements a Hangman game-solving agent using a combination of Hidden Markov Models (HMM) for letter probability estimation and Q-learning for reinforcement learning. The agent is trained on a word corpus and evaluated on a test set.

## Structure
- `h.ipynb`: Main notebook with HMM training, RL agent training, evaluation, and hyperparameter search.
- `corpus.txt`, `test.txt`: Training and test word lists.
- `trained_data/`: Stores trained HMM and RL agent models.

## How It Works
1. **HMM Training**: Learns letter probabilities for each position in words of different lengths.
2. **RL Agent Training**: Q-learning agent learns to guess letters efficiently, using HMM probabilities to guide choices.
3. **Evaluation**: Agent is tested on unseen words, with accuracy and score reported.
4. **Hyperparameter Search**: Grid search for optimal learning rate, discount factor, and epsilon decay.

## How to Clone and Run

1. **Clone the Repository**
	- Open a terminal and run:
	  ```cmd
	  git clone <repository-url>
	  cd "ML Hackthon"
	  ```

2. **Install Requirements**
	- Make sure you have Python 3.x installed.
	- Install required packages:
	  ```cmd
	  pip install numpy matplotlib
	  ```

3. **Run the Project**
	- Open `main.ipynb` in Jupyter Notebook or VS Code.
	- Run all cells sequentially to train models and evaluate performance.
	- Results and models will be saved in the `trained_data/` directory.

## Requirements

## Requirements
- Python 3.x
- numpy
- matplotlib
- Jupyter Notebook or VS Code

## Files
- `Analysis_Report.md`: Project analysis and insights.
- `README.md`: This file.

## Contributors
- [Sankalp H S](https://github.com/sankalphs)
- [Sharvari V Ram](https://github.com/sharram)
- [Ruthu H Kumar](https://github.com/RuthuHK)
- [Shraddha Rao](https://github.com/sh051)

## Contact
For questions, contact the project owner.

