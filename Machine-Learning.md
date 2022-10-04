Typical Machine learning does not apply well to trading.  If you are looking into Machine Learning for trading, you need to look for approaches that are good for Time Series.  RRN and LSTM are typically approaches used.

Most youtube videos take an LSTM approach for predicting the next bar.  That is a difficult and not productive approach.

What is needed is an approach that takes in the observations (features) plus feedback of the current trade position and then delays the reward until some future time when the trade exits.  The future reward is then evaluated to influence the current decision.

Therefore, new ML approaches that may have better application are:  
* Reinforcement learning with delayed rewards
* Long Term Credit Assignment

Some experiments in this area are:
* Reconstructive Memory Agents
* Temporal Value Transport
* Temporal Reward Transport

There are a number of ML frameworks making it easier to bring data and ML together:
* Tensor Trade
* FreqAI
* FinRL

It would be great if some members with ML experience could team with some with charting / Technical Indicators / Trading experience to implement a delayed rewards ML approach with advance indicators, price normalization and reward schemes.

DM me if you want to contribute.
