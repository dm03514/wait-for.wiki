```
$ ./bin/wait-for redis --help
NAME:
   wait-for redis -

USAGE:
   wait-for redis [command options] [arguments...]

OPTIONS:
   --address value, -a value   redis address and port "addr:port" (default: "localhost:6379")
   --password value, -p value  redis password
   --db value                  redis db to connect to (default: 0)
```

### Success

- Start waiting

```
```

- Start Redis

- Log Output when redis is initialized


### Timeout

```
$ ./bin/wait-for --poll-interval=250ms --timeout=1s redis --address=localhost:6379 --password="" --db=0
{"level":"info","msg":"polling","time":"2018-09-08T17:17:17Z"}
{"err":"dial tcp 127.0.0.1:6379: connect: connection refused","level":"debug","msg":"poll_result","ready":false,"time":"2018-09-08T17:17:17Z"}
{"level":"info","msg":"polling","time":"2018-09-08T17:17:17Z"}
{"err":"dial tcp 127.0.0.1:6379: connect: connection refused","level":"debug","msg":"poll_result","ready":false,"time":"2018-09-08T17:17:17Z"}
{"level":"info","msg":"polling","time":"2018-09-08T17:17:18Z"}
{"err":"dial tcp 127.0.0.1:6379: connect: connection refused","level":"debug","msg":"poll_result","ready":false,"time":"2018-09-08T17:17:18Z"}
{"level":"info","msg":"polling","time":"2018-09-08T17:17:18Z"}
{"err":"dial tcp 127.0.0.1:6379: connect: connection refused","level":"debug","msg":"poll_result","ready":false,"time":"2018-09-08T17:17:18Z"}
{"level":"info","msg":"polling","time":"2018-09-08T17:17:18Z"}
{"err":"dial tcp 127.0.0.1:6379: connect: connection refused","level":"debug","msg":"poll_result","ready":false,"time":"2018-09-08T17:17:18Z"}
{"level":"info","msg":"timeout_reached","time":"2018-09-08T17:17:18Z"}
{"level":"fatal","msg":"timeout reached: 1s","time":"2018-09-08T17:17:18Z"}
```

```
```