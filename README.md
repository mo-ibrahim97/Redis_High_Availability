# Redis high availability with Sentinel

A local lab for understanding replication, leader election and client discovery. The diagram shows the logical layout. All six processes in this exercise share one host, so the lab demonstrates process failure only.

![Redis, Sentinel and an optional HAProxy layer](architecture.png)

## Run an isolated lab

Use a disposable Linux machine with Bash, Redis Server, Sentinel support and redis-cli installed. Reserve ports 6379–6381 and 26379–26381 for the lab. Start with a fresh shell and keep it open for cleanup.

```bash
lab=$(mktemp -d)
for port in 6379 6380 6381; do
  mkdir "$lab/$port"
  cat > "$lab/$port/redis.conf" <<EOF
bind 127.0.0.1
port $port
dir $lab/$port
logfile $lab/$port/redis.log
appendonly yes
EOF
  if [ "$port" != 6379 ]; then
    echo "replicaof 127.0.0.1 6379" >> "$lab/$port/redis.conf"
  fi
  redis-server "$lab/$port/redis.conf" &
  echo $! > "$lab/$port/process.pid"
done
```

Check that the primary reports two connected replicas before continuing.

```bash
redis-cli -p 6379 INFO replication
```

Each Sentinel needs its own writable configuration. A quorum of two is required to declare the primary objectively down. A majority must authorize the failover.

```bash
for port in 26379 26380 26381; do
  mkdir "$lab/$port"
  cat > "$lab/$port/sentinel.conf" <<EOF
bind 127.0.0.1
port $port
dir $lab/$port
logfile $lab/$port/sentinel.log
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
EOF
  redis-server "$lab/$port/sentinel.conf" --sentinel &
  echo $! > "$lab/$port/process.pid"
done
```

## Check discovery

```bash
redis-cli -p 26379 SENTINEL ckquorum mymaster
redis-cli -p 26379 SENTINEL get-master-addr-by-name mymaster
redis-cli -p 26379 SENTINEL replicas mymaster
```

Expect quorum to become available, the initial primary on port 6379 and two replicas. During a planned lab failover, compare the discovered port before and after the election. Confirm the role on the new port with `INFO replication`. Replication is asynchronous, so an acknowledged write can be lost during failover.

## Cleanup

In the original shell, use `jobs -l` to identify the six lab processes. Stop only those jobs with Bash job identifiers, for example `kill %1` if job 1 belongs to this lab. The configuration and logs remain in `$lab` for inspection.

## Design notes

Use independent failure domains for a real deployment. Prefer Sentinel-aware clients. An optional HAProxy write endpoint must use a separate listener port and route only to the current primary. A successful PING alone cannot identify a writable primary.
