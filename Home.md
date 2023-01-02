Welcome to the forge wiki!

This page describes the forge chess engine. This chess engine is implemented in C++. The goal of this project is to develop a new and powerful chess engine which can compete with engines including Stockfish, LC0, and SlowChess. It is a project that can be used to practice AI, ML and high performance computing topics. A unique feature of this engine is its ability to use different search algorithms and evaluation functions. It can make decisions using these search algorithms: MiniMax, and Monte-Carlo Tree Search (MCTS) and a Random Search used for testing and comparisons. The evaluation functions used in this engine are: materialistic, random-rollout, and neural network (MLP).

https://drive.google.com/file/d/1sFAeyKVDGzrGkf6Aubf8ivdEwgzUnpOj/view?usp=share_link
![Forge Self Play](https://drive.google.com/file/d/1sFAeyKVDGzrGkf6Aubf8ivdEwgzUnpOj/view?usp=share_link)

Current Features:
Terminal Interface for human-vs-human, human-vs-machine, and machine-vs-machine game play.
MiniMax Search Agent
MCTS Search Agent
Concurrent MCTS Search Agent (does not scale passed 3 threads)
Materialistic Evaluation Function
Neural Network Evaluation Function
Minimal UCI protocol for playing with other UCI-compatible chess engines
Compatible with Windows and Linux

Current Development:
ML trainer to train the Neural Network using GPU driven machine learning. This uses supervised learning and a dataset generated from evaluations taken from the Stockfish engine. 
More scalable concurrent MCTS Search

Future Development:
RL trainer to train the engine using nothing but the engines self play.
Full UCI protocol 
NNUE for faster forward passes on CPU driven evaluations.
Concurrent MiniMax Search
Command Line Interface

Big thanks to creators of these third party libraries and software tools:
* Boost
* PyTorch
* XLNT
* C++ itself

Here is an older demo of the engine in self play using the MCTS and the Materialistic evaluation function.
Here the engine's decision making is purely based on exchanging pieces and winning. The search is limited by to a few seconds. The engine struggles when it can't find opportunities to get an advantage by capture opponents pieces or win withing its search space. 

[Demo of current progress](https://youtu.be/SBHe5fJVbHY)

A few bugs which were fixed in later commits were shown in significantly improve the engines search performance. In previous commits, the MCTS implementation was idly search the same trajectory contributing no meaningful work. After the bug fix, the engine consistently searches more nodes per second. It still struggles with piece placement because it has no notion of where pieces should be. It only considers winning and capturing opponents.

[Better Demo. Monte Carlo Tree Search self play. Optimized with bug fixes.](https://youtu.be/-K6fJgHVSGQ)

Current development will support a Neural Network evaluation function. Once trained this will allow the engine to perform better moves even if captures or checkmates are not discovered in the limited search space. The NN and training is done using the C++ front end of PyTorch. 

Also the concurrent MCTS is being fixed to increase the number of moves the algorithm search's leading to better and better decision making.
