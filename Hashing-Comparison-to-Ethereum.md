* Thinking

  For blockchain attacks like traditional 51% attack, it depend on hashing power, more likely to say hashes generate in an amount of time. To consider cost of an attack, the factors may look like following:
`f(cost to generate a hash, probability a hash be accepted)`.

  The first and second term is somehow independent, cost to generate a hash has no impact an the moment of probability hash accepted, however, if hashes generated too fast or too slow, then next time probability might be decreased or increased. But when seeing the moment of generating a hash, these two terms can be viewed as independent to each other.

  A hash outcome cannot be predicted, it is only known when finishes hash calculation, `difficulty` is an index to adjust how likely a hash can be accepted, which is the second term in function.

  The first term is about how much money it takes to generate a hash, it's a more complex situation. Once a machine and algorithm is decided, the time to generate a hash is probably within a range, averaging that range might give a number of how much it takes to generate a hash. If the machine is running on AWS or other cloud platform, then cost of generating each hash can be computed by average.

* Bitmark Hashing

   [reference code for hash generation](https://gist.github.com/jamieabc/e1e973a8b330e4f062e5f3f31939c7b7)

   | Type        | spec                  | cost $/s | 1000 hashes time(s) | cost of execution time (USD) |
   |-------------|-----------------------|----------|---------------------|------------------------------|
   | t2.xlarge   | 8 core 2.3G, 16G mem  |    0.073 |                 170 |                         12.4 |
   | c5d.4xlarge | 16 core 3.0G, 32G mem |   0.2863 |                  60 |                         17.2 |

* Ethereum 

   Refer from [this page](https://f-a.nz/gist/ethereum-gpu-mining-on-aws-ec2-in-2017/)

     AWS EC2 instance type: `p3.16xlarge`

     Date: 2018/1/31

     GPU: 8x Nvidia Tesla V100 (5,120 CUDA cores)

     Monthly cost: $ 17,625

     Monthly revenue: $ 2,009

     Hash Rate: 724.64 MH / second

* Comparison

    |                           | Bitmark | Ethereum |
    |---------------------------|---------|----------|
    | cost of 1000 hashes (USD) | 12 ~ 17 | 9.0E10-9 |