No. of users | Mode(router/verifier) | No. of verifier instances(Only for the router mode) | No. of concurrent requests(workers) | Avg. response time(seconds) | Throughput(RPS) | Total time(seconds)
-- | -- | -- | -- | -- | -- | --
500 | router | 5 | 25 | 1.6137 | 14.64 | 34.16
500 | router | 3 | 50 | 4.1461 | 11.21 | 44.59
500 | verifier | - | 25 | 4.6826 | 4.63 | 108.01
10000 | router | 10 | 100 | 3.9456 | 21.55 | 464.09
10000 | verifier | - | 100 | 19.1944 | 4.21 | 2375.91
10000 | router | 10 | 250 | 9.4781 | 23.13 | 432.36
10000 | router | 20 | 250 | 8.2158 | 26.75 | 373.86

