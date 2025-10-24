# Redis High Availability: 3-Node Cluster with Sentinel and Priority-Based Master Election

## Architecture Overview
- 3 Redis instances (master + replicas)
- 3 Sentinel instances (monitoring + failover)
- HAProxy for load balancing
- Priority-based failover using Sentinel priority

![Architecture](architecture.png)

---

## Installation Steps

### 1. System Preparation (All Redis nodes)

```bash
sudo apt update
sudo apt install build-essential tcl wget -y
sudo adduser --system --group --no-create-home redis
sudo mkdir /etc/redis
sudo mkdir /var/lib/redis
sudo chown redis:redis /var/lib/redis
sudo chmod 770 /var/lib/redis
```

---

### 2. Redis Installation

```bash
cd /tmp
wget http://download.redis.io/releases/redis-6.2.6.tar.gz
tar xzf redis-6.2.6.tar.gz
cd redis-6.2.6
make
make test
sudo make install
```

---

### 3. Configure Redis (All nodes)

**Example redis.conf (Node1, Master)**

```conf
bind 127.0.0.1
port 6379
dir /var/lib/redis
protected-mode yes
appendonly yes
```

**Node2 (Replica)**

```conf
bind 127.0.0.1
port 6380
dir /var/lib/redis
replicaof 127.0.0.1 6379
```

**Node3 (Replica)**

```conf
bind 127.0.0.1
port 6381
dir /var/lib/redis
replicaof 127.0.0.1 6379
```

---

### 4. Configure Sentinel (All nodes)

**Example sentinel.conf**

```conf
port 26379
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 10000
sentinel parallel-syncs mymaster 1
```

---

### 5. Start All (All nodes)

```bash
redis-server /etc/redis/redis.conf
redis-sentinel /etc/redis/sentinel.conf
```

---

### 6. Verify Configuration

```bash
redis-cli -p 6379 info replication
```

Expected output:
```
role:master
connected_slaves:2
slave0:ip=127.0.0.1,port=6380,state=online
slave1:ip=127.0.0.1,port=6381,state=online
```

---

### 7. HAProxy Setup (Optional)

**haproxy.cfg**

```conf
frontend redis_front
   bind *:6379
   default_backend redis_back

backend redis_back
   option tcp-check
   tcp-check connect
   tcp-check send PING

   tcp-check expect string +PONG
   tcp-check send info\ replication

   tcp-check expect string role:master
   tcp-check send QUIT

   tcp-check expect string +OK
   server redis1 127.0.0.1:6379 check inter 1s
   server redis2 127.0.0.1:6380 check inter 1s
   server redis3 127.0.0.1:6381 check inter 1s
```

---

## Notes
- Adjust IPs/ports based on your environment.
- Use systemd service files for Redis/Sentinel in production.
- Tune `appendonly`, `maxmemory`, and persistence based on workload.
