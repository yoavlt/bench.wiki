## Clojure http-kit

```sh:
~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:4000/showdown"
Running 30s test @ http://127.0.0.1:4000/showdown
 20 threads and 100 connections
 Thread Stats   Avg      Stdev     Max   +/- Stdev
   Latency     1.22ms  505.57us  22.55ms   96.94%
   Req/Sec     4.18k   548.68     4.88k    88.64%
 2505861 requests in 30.10s, 353.69MB read
 Socket errors: connect 0, read 40, write 0, timeout 0
Requests/sec:  83246.76
Transfer/sec:     11.75MB

~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:4000/render/html"
Running 30s test @ http://127.0.0.1:4000/render/html
 20 threads and 100 connections
 Thread Stats   Avg      Stdev     Max   +/- Stdev
   Latency     1.51ms    1.17ms  53.37ms   98.52%
   Req/Sec     3.42k   515.13     4.62k    67.17%
 2047153 requests in 30.10s, 1.74GB read
 Socket errors: connect 0, read 41, write 0, timeout 0
Requests/sec:  68010.53
Transfer/sec:     59.22MB

~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:4000/render/json"
Running 30s test @ http://127.0.0.1:4000/render/json
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.18ms  170.65us  10.19ms   94.55%
    Req/Sec     4.26k   273.92     4.70k    89.42%
  2552330 requests in 30.10s, 411.36MB read
  Socket errors: connect 0, read 36, write 0, timeout 0
Requests/sec:  84790.73
Transfer/sec:     13.67MB
```

## Elixir Plug
```sh:
~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:3999/showdown"
Running 30s test @ http://127.0.0.1:3999/showdown
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     4.99ms    7.62ms 113.67ms   88.21%
    Req/Sec     2.19k   567.42     4.89k    70.28%
  1306456 requests in 30.02s, 197.09MB read
Requests/sec:  43521.26
Transfer/sec:      6.57MB

~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:3999/render/html"
Running 30s test @ http://127.0.0.1:3999/render/html
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     3.17ms    9.15ms 168.21ms   96.78%
    Req/Sec     2.57k   441.35     4.47k    80.40%
  1534224 requests in 30.09s, 1.30GB read
Requests/sec:  50984.77
Transfer/sec:     44.21MB

 ~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:3999/render/json"
Running 30s test @ http://127.0.0.1:3999/render/json
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     3.27ms    6.06ms 183.78ms   94.36%
    Req/Sec     2.26k   428.06     4.33k    74.46%
  1354094 requests in 30.10s, 302.42MB read
Requests/sec:  44990.22
Transfer/sec:     10.05MB
```

## go net/http

```sh:
~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:4001/body/showdown"
Running 30s test @ http://127.0.0.1:4001/body/showdown
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.14ms  372.79us  25.60ms   96.60%
    Req/Sec     4.45k   490.80    15.37k    89.68%
  2659079 requests in 30.10s, 337.27MB read
Requests/sec:  88345.61
Transfer/sec:     11.21MB

 ~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:4001/render/html"
Running 30s test @ http://127.0.0.1:4001/render/html
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     4.67ms    1.39ms  41.66ms   81.93%
    Req/Sec     1.08k    80.68     1.44k    86.70%
  646504 requests in 30.03s, 540.72MB read
Requests/sec:  21527.49
Transfer/sec:     18.00MB

 ~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:4001/render/json"
Running 30s test @ http://127.0.0.1:4001/render/json
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.10ms  224.73us  20.54ms   85.79%
    Req/Sec     4.56k   267.69     5.79k    66.71%
  2732226 requests in 30.10s, 393.45MB read
Requests/sec:  90770.84
Transfer/sec:     13.07MB
```

## Nodejs Express

```sh:
~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:3000/body/showdown"
Running 30s test @ http://127.0.0.1:3000/body/showdown
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    16.98ms    3.98ms 113.07ms   93.75%
    Req/Sec   298.07     40.39   626.00     62.54%
  178080 requests in 30.07s, 36.17MB read
Requests/sec:   5922.14
Transfer/sec:      1.20MB

~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:3000/render/html"
Running 30s test @ http://127.0.0.1:3000/render/html
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    20.71ms    2.52ms  90.22ms   95.61%
    Req/Sec   242.72     19.48   393.00     87.65%
  145374 requests in 30.10s, 135.31MB read
Requests/sec:   4829.73
Transfer/sec:      4.50MB

 ~  wrk -t20 -c100 -d30S --timeout 2000 "http://127.0.0.1:3000/render/json"
Running 30s test @ http://127.0.0.1:3000/render/json
  20 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    16.64ms    1.64ms  42.74ms   94.53%
    Req/Sec   301.99     32.30     2.04k    85.33%
  180588 requests in 30.10s, 43.23MB read
Requests/sec:   5999.56
Transfer/sec:      1.44MB
```