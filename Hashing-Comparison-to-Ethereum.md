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