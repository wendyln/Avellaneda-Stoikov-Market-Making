# ORIE-4999
OR, Data Science, Statistics for Finance - Market Making  

Model_v1.ipynb replicates Avellaneda-Stoikov's results described in their paper by generating stock data according to Brownian Motion, setting bid and ask prices satisfying the equations in the paper, and simulating bid and ask prices being executed with a probability (requires smaller timesteps to ensure the probability of multiple orders is low)

Model_v2.ipynb replicates the results in the same way as Model_v1, but allows for higher-variance brownian data generation by changing the sigma parameter.

MarketDataModel.ipynb reads data from AAPL_1min_sample.csv, which is a dataset of Apple stock updated every minute, and performs the Avellaneda-Stoikov market making strategy on this data. This frequency of data is extremely low, so the model is adjusted to simulate execution of bid and ask prices with a Poisson distribution.

LiveDataModel.ipynb is a work-in-progress attempting to use an API to simulate Avellaneda-Stoikov on live market data.
