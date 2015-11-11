## Clojure http-kit 

```sh:
~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:4000/showdown"
Running 30s test @ http://127.0.0.1:4000/showdown
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.16ms  473.03us  21.18ms   94.99%
    Req/Sec    21.79k     3.00k   27.62k    87.83%
  2601785 requests in 30.00s, 367.23MB read
  Socket errors: connect 0, read 44, write 0, timeout 0
Requests/sec:  86719.21
Transfer/sec:     12.24MB


 ~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:4000/render/html"
Running 30s test @ http://127.0.0.1:4000/render/html
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.85ms  795.23us  41.63ms   96.72%
    Req/Sec    13.72k     1.27k   26.74k    93.68%
  1641310 requests in 30.10s, 1.40GB read
  Socket errors: connect 0, read 49, write 0, timeout 0
Requests/sec:  54524.84
Transfer/sec:     47.48MB
```

## Elixir Plug

```sh:
 ~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:3999/showdown"
Running 30s test @ http://127.0.0.1:3999/showdown
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.98ms    4.33ms 114.93ms   91.84%
    Req/Sec    11.32k     1.48k   17.03k    73.50%
  1351763 requests in 30.01s, 203.93MB read
Requests/sec:  45045.26
Transfer/sec:      6.80MB
 ~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:3999/render/html"
Running 30s test @ http://127.0.0.1:3999/render/html
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.83ms    7.23ms  94.17ms   97.19%
    Req/Sec    12.44k     2.18k   17.40k    81.42%
  1486911 requests in 30.08s, 1.26GB read
Requests/sec:  49436.17
Transfer/sec:     42.86MB
```

## Go net/http

```sh:
 ~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:4001/body/showcase"
Running 30s test @ http://127.0.0.1:4001/body/showcase
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.81ms    2.02ms  64.36ms   96.07%
    Req/Sec     9.34k     1.57k   12.12k    75.58%
  1115042 requests in 30.05s, 141.43MB read
Requests/sec:  37111.70
Transfer/sec:      4.71MB

 ~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:4001/render/html"
Running 30s test @ http://127.0.0.1:4001/render/html
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    14.44ms    3.11ms  40.29ms   70.64%
    Req/Sec     1.74k   112.06     1.95k    83.17%
  207810 requests in 30.02s, 173.81MB read
Requests/sec:   6921.87
Transfer/sec:      5.79MB
```

## Nodejs express

```sh:
 ~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:3000/body/showdown"
Running 30s test @ http://127.0.0.1:3000/body/showdown
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    35.69ms    5.65ms 109.60ms   74.68%
    Req/Sec   703.90    101.18     0.98k    72.17%
  84168 requests in 30.06s, 17.10MB read
Requests/sec:   2800.43
Transfer/sec:    582.51KB
 ~  wrk -t4 -c100 -d30S --timeout 2000 "http://127.0.0.1:3000/render/html"
Running 30s test @ http://127.0.0.1:3000/render/html
  4 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    42.02ms    8.26ms 103.74ms   78.80%
    Req/Sec   597.77    100.35   838.00     69.08%
  71482 requests in 30.04s, 66.53MB read
Requests/sec:   2379.25
Transfer/sec:      2.21MB
```