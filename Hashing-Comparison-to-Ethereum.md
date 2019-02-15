* Thinking

  For blockchain attacks like common 51% attack, it depend on hashing power, more likely to say hashes generate in an amount of time. To consider cost of an attack, the factors may look like following:
`f(cost to generate a hash, probability a hash be accepted)`.

  The first and second term is somehow independent, cost to generate a hash has no impact an the moment of probability hash accepted, however, if hashes generated too fast or too slow, then next time probability might be decreased or increased. But when seeing the moment of generating a hash, these two terms can be viewed as independent to each other.

  A hash outcome cannot be predicted, it is only known after hash is calculated, `difficulty` is an index to adjust how likely a hash can be accepted, which is the second term in function.

  The first term is about how much money it takes to generate a hash, it's a more complex situation. Once a machine and algorithm is decided, the time to generate a hash is probably within a small a range. If the machine is running on AWS or other cloud platform, then cost of generating each hash can be computed.

* Comparison

  Use this [website](https://www.nicehash.com) as open market price benchmark.

  Since there's no hashing algorithm as argon2, use Monero's memory intensive algorithm as calculation. The website uses BTC as a payment, and price changes everyday, below table is a summarization on 2/15/2019.


   |          | Price (BTC) | Hash (per day) | Cost / Hash |
   |----------|-------------|----------------|-------------|
   | Ethereum |        3.18 | 0.0737 TH      | 4.31 E-11   |
   | Monero   |       0.049 | 0.2808 MH      | 1.7 E-7     |

  hashing cost of Monero vs Ethereum = 3944 times.