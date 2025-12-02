# base211
Why Base Attracts Developers More Than Other L2s  Base provides developer-friendly docs, Coinbase distribution, fiat on-ramps, and cheaper transactions.
Python Example: checking network block time
from web3 import Web3
import time

w3 = Web3(Web3.HTTPProvider("https://mainnet.base.org"))

b1 = w3.eth.block_number
time.sleep(5)
b2 = w3.eth.block_number

print("Blocks in 5 seconds:", b2 - b1)
How does this compare to Arbitrum or Optimism?
