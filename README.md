# Redis Docker Environment

## Overview

This repository provides a production-ready, containerized Redis deployment with RedisInsight web interface using Docker Compose. The setup emphasizes security, maintainability, and operational simplicity while following industry best practices for caching and data store containerization.

### Key Features

- **Security-First Architecture**: Password authentication enabled with environment-based credential management
- **Data Persistence**: Configured with Docker volumes for reliable data retention
- **Network Isolation**: Dedicated Docker network for secure inter-container communication
- **Web Administration**: RedisInsight for visual data exploration and monitoring
- **Operational Simplicity**: Streamlined management through standard Docker Compose commands
- **Production-Ready**: Scalable configuration suitable for development and production environments

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [RedisInsight Access](#redis insight-access)
- [Database Operations](#database-operations)
- [Connection Management](#connection-management)
- [Python Integration](#python-integration)
- [Redis Command Examples](#redis-command-examples)
- [Backup and Recovery](#backup-and-recovery)
- [Monitoring and Logging](#monitoring-and-logging)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [Architecture](#architecture)
- [Contributing](#contributing)
- [License](#license)

---

## Prerequisites

### Required Software

- **Docker Desktop**: Version 20.10 or higher
- **Docker Compose**: Version 2.0 or higher
- **Operating System**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 20.04+)
- **PowerShell**: 5.1 or higher (Windows) or Bash (Linux/macOS)

### System Requirements

- **Memory**: Minimum 2GB RAM allocated to Docker
- **Storage**: At least 5GB available disk space
- **Network Ports**: 6379 (Redis), 8008 (RedisInsight)

---

## Installation

### Initial Setup

1. **Clone or Navigate to Repository**

   ```powershell
   cd /path/to/Redis-docker
   ```

2. **Configure Environment Variables**

   Edit the `.env` file with your desired configuration:

   ```env
   # Redis Configuration
   REDIS_PASSWORD=redispassword
   REDIS_PORT=6379

   # RedisInsight Configuration
   REDISINSIGHT_PORT=8008
   ```

   > **Security Note**: Replace default passwords with strong, randomly generated passwords for production use.

3. **Start the Redis and RedisInsight Containers**

   ```powershell
   docker-compose up -d
   ```

4. **Verify Deployment**

   ```powershell
   docker-compose ps
   ```

   Expected output should show both `redis` and `redisinsight` containers in `Up` state.

### Post-Installation Verification

Test connectivity using redis-cli:

```powershell
docker exec -it redis redis-cli -a redispassword PING
# Response: PONG
```

If successful, you should see `PONG` response.

---

## Configuration

### Environment Variables

The deployment uses environment variables for configuration management. All sensitive data should be stored in the `.env` file.

#### Available Configuration Options

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `REDIS_PASSWORD` | Redis password | `redispassword` | Yes |
| `REDIS_PORT` | Redis port mapping | `6379` | Yes |
| `REDISINSIGHT_PORT` | RedisInsight web port | `8008` | Yes |

> **Note**: Redis uses numbered databases (0-15 by default). No manual database creation needed.

#### Configuration File Example

```env
# Redis Configuration
REDIS_PASSWORD=your_secure_password_here
REDIS_PORT=6379

# RedisInsight Configuration
REDISINSIGHT_PORT=8008

# Connection String Reference
# redis://:your_secure_password_here@localhost:6379
```

### Important Configuration Notes

1. **Password Security**: Use passwords that meet these criteria:
   - Minimum 12 characters
   - Include uppercase, lowercase, numbers, and special characters
   - Avoid dictionary words or predictable patterns

2. **Credential Rotation**: To change password:
   ```powershell
   docker-compose down
   # Update .env file
   docker-compose up -d
   ```

3. **Port Configuration**: If ports are in use, modify the corresponding variables in `.env` and restart

---

## RedisInsight Access

### Accessing RedisInsight

1. **Open RedisInsight Web Interface**

   Navigate to: `http://localhost:8008`

2. **Add Redis Database (First Time)**

   - Click "Add Redis Database"
   - **Host**: `redis` (container name) or `host.docker.internal`
   - **Port**: `6379`
   - **Database Alias**: `Redis Docker`
   - **Username**: (leave empty)
   - **Password**: `redispassword`
   - Click "Add Redis Database"

3. **RedisInsight Features**

   After connection, you can:
   - Browse keys with visual interface
   - Execute Redis commands
   - View memory usage and statistics
   - Analyze slow queries
   - Monitor real-time metrics
   - Use Redis profiler

---

## Database Operations

### Container Lifecycle Management

#### Starting the Database

```powershell
# Start in detached mode
docker-compose up -d

# Start with log output
docker-compose up
```

#### Stopping the Database

```powershell
# Graceful shutdown (preserves data)
docker-compose down

# Force shutdown with data removal (⚠️ destructive)
docker-compose down -v
```

#### Restarting the Database

```powershell
docker-compose restart
```

### Database Selection

Redis has numbered databases (0-15 by default):

```powershell
# Access Redis CLI
docker exec -it redis redis-cli -a redispassword

# Select database
SELECT 1

# Get current database
SELECT

# Exit
EXIT
```

### Key Management

#### Set and Get Keys

```powershell
# Access Redis CLI
docker exec -it redis redis-cli -a redispassword

# Set string value
SET mykey "Hello World"

# Get value
GET mykey

# Set with expiration (seconds)
SETEX tempkey 60 "Expires in 60 seconds"

# Delete key
DEL mykey
```

#### List All Keys

```powershell
# List all keys (⚠️ avoid in production with many keys)
docker exec -it redis redis-cli -a redispassword KEYS '*'

# Count all keys
docker exec -it redis redis-cli -a redispassword DBSIZE
```

---

## Connection Management

### Connection String Formats

Redis uses simple connection URIs.

#### Basic Connection

```
redis://:redispassword@localhost:6379
```

#### With Database Number

```
redis://:redispassword@localhost:6379/0
```

### Connection String Components

| Component | Description | Example |
|-----------|-------------|---------|
| Protocol | Redis protocol identifier | `redis://` |
| Password | Authentication password | `:redispassword` |
| Host | Server hostname or IP | `localhost` |
| Port | Redis port | `6379` |
| Database | Database number (0-15) | `/0` |

---

## Python Integration

### Installation

```bash
# Install redis-py (recommended)
pip install redis

# Alternative: Install redis-om for object mapping
pip install redis-om
```

### Example 1: Basic Connection (redis-py)

```python
import redis

# Connect to Redis
r = redis.Redis(
    host='localhost',
    port=6379,
    password='redispassword',
    decode_responses=True  # Return strings instead of bytes
)

# Test connection
response = r.ping()
print(f"Redis PING: {response}")  # True

# Set and get value
r.set('name', 'Alice')
name = r.get('name')
print(f"Name: {name}")  # Alice

# Close connection
r.close()
```

### Example 2: CRUD Operations

```python
import redis

# Connection
r = redis.Redis(
    host='localhost',
    port=6379,
    password='redispassword',
    decode_responses=True
)

# String operations
r.set('user:1:name', 'John Doe')
r.set('user:1:email', 'john@example.com')
r.set('user:1:age', 30)

# Get values
name = r.get('user:1:name')
email = r.get('user:1:email')
age = r.get('user:1:age')

print(f"User: {name}, Email: {email}, Age: {age}")

# Hash operations (better for objects)
r.hset('user:2', mapping={
    'name': 'Jane Smith',
    'email': 'jane@example.com',
    'age': 28
})

# Get all hash fields
user = r.hgetall('user:2')
print(f"User 2: {user}")

# List operations
r.lpush('tasks', 'Task 1')
r.lpush('tasks', 'Task 2')
r.lpush('tasks', 'Task 3')

# Get all list elements
tasks = r.lrange('tasks', 0, -1)
print(f"Tasks: {tasks}")

# Set operations
r.sadd('tags', 'python', 'redis', 'docker')
tags = r.smembers('tags')
print(f"Tags: {tags}")

# Delete key
r.delete('user:1:name')

# Cleanup
r.close()
```

### Example 3: Connection Pool

```python
import redis

# Create connection pool
pool = redis.ConnectionPool(
    host='localhost',
    port=6379,
    password='redispassword',
    max_connections=10,
    decode_responses=True
)

# Get connection from pool
r = redis.Redis(connection_pool=pool)

# Use connection
r.set('pooled_key', 'value')
value = r.get('pooled_key')
print(f"Value: {value}")

# Connection returns to pool automatically
```

### Example 4: Expiring Keys (Caching)

```python
import redis
import time

r = redis.Redis(
    host='localhost',
    port=6379,
    password='redispassword',
    decode_responses=True
)

# Set key with expiration (10 seconds)
r.setex('cache_key', 10, 'Cached value')

# Check TTL (Time To Live)
ttl = r.ttl('cache_key')
print(f"TTL: {ttl} seconds")

# Wait and check if key exists
time.sleep(11)
exists = r.exists('cache_key')
print(f"Key exists: {exists}")  # 0 (False)

r.close()
```

### Example 5: Pub/Sub Pattern

```python
import redis
import threading
import time

# Subscriber function
def subscriber():
    r = redis.Redis(host='localhost', port=6379, password='redispassword')
    pubsub = r.pubsub()
    pubsub.subscribe('notifications')
    
    print("Subscriber: Waiting for messages...")
    for message in pubsub.listen():
        if message['type'] == 'message':
            print(f"Received: {message['data'].decode()}")
            if message['data'].decode() == 'STOP':
                break
    
    pubsub.unsubscribe()
    r.close()

# Publisher function
def publisher():
    r = redis.Redis(host='localhost', port=6379, password='redispassword')
    time.sleep(1)  # Wait for subscriber
    
    r.publish('notifications', 'Hello from publisher')
    r.publish('notifications', 'Another message')
    r.publish('notifications', 'STOP')
    
    r.close()

# Run subscriber in thread
sub_thread = threading.Thread(target=subscriber)
sub_thread.start()

# Run publisher
publisher()

# Wait for subscriber to finish
sub_thread.join()
```

### Example 6: Redis with Context Manager

```python
import redis
from contextlib import contextmanager

@contextmanager
def get_redis_connection():
    """Context manager for Redis connections"""
    r = redis.Redis(
        host='localhost',
        port=6379,
        password='redispassword',
        decode_responses=True
    )
    try:
        yield r
    finally:
        r.close()

# Usage
with get_redis_connection() as r:
    r.set('context_key', 'value')
    value = r.get('context_key')
    print(f"Value: {value}")
```

### Connection String Quick Reference

| Scenario | Connection String |
|----------|-------------------|
| **Local (password)** | `redis://:redispassword@localhost:6379` |
| **Local DB 1** | `redis://:redispassword@localhost:6379/1` |
| **Remote connection** | `redis://:password@192.168.1.100:6379` |
| **No password (dev only)** | `redis://localhost:6379` |

---

## Redis Command Examples

### String Operations

```bash
# Set and get
SET key value
GET key

# Set with expiration
SETEX key 60 value  # Expires in 60 seconds

# Increment/Decrement
SET counter 10
INCR counter  # 11
DECR counter  # 10
INCRBY counter 5  # 15
```

### Hash Operations

```bash
# Set hash fields
HSET user:1 name "John Doe"
HSET user:1 email "john@example.com"
HSET user:1 age 30

# Get hash field
HGET user:1 name

# Get all fields
HGETALL user:1

# Delete field
HDEL user:1 age
```

### List Operations

```bash
# Push to list
LPUSH tasks "Task 1"
LPUSH tasks "Task 2"
RPUSH tasks "Task 3"

# Get list elements
LRANGE tasks 0 -1

# Pop from list
LPOP tasks
RPOP tasks

# List length
LLEN tasks
```

### Set Operations

```bash
# Add members
SADD tags "python" "redis" "docker"

# Get all members
SMEMBERS tags

# Check membership
SISMEMBER tags "python"  # 1 (true)

# Set operations
SADD set1 "a" "b" "c"
SADD set2 "b" "c" "d"
SINTER set1 set2  # Intersection: b, c
SUNION set1 set2  # Union: a, b, c, d
```

### Sorted Set Operations

```bash
# Add members with scores
ZADD leaderboard 100 "Alice"
ZADD leaderboard 85 "Bob"
ZADD leaderboard 95 "Charlie"

# Get top scores
ZRANGE leaderboard 0 -1 WITHSCORES

# Get rank
ZRANK leaderboard "Alice"
```

---

## Backup and Recovery

### Backup Strategies

#### RDB Snapshot Backup

```powershell
# Trigger manual save
docker exec -it redis redis-cli -a redispassword SAVE

# Copy RDB file from container
docker cp redis:/data/dump.rdb ./backups/dump_$(Get-Date -Format "yyyyMMdd_HHmmss").rdb
```

#### AOF (Append-Only File) Backup

```powershell
# Copy AOF file
docker cp redis:/data/appendonly.aof ./backups/appendonly_$(Get-Date -Format "yyyyMMdd_HHmmss").aof
```

### Data Recovery

#### Restore from RDB

```powershell
# Stop Redis
docker-compose down

# Copy backup to volume
docker run --rm -v redis-docker_redis_data:/data -v D:\backups:/backup \
  alpine cp /backup/dump.rdb /data/dump.rdb

# Start Redis
docker-compose up -d
```

### Automated Backup Script

```powershell
# backup-redis.ps1
$timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
$backupPath = "D:\backups\redis\$timestamp"

# Create backup directory
New-Item -ItemType Directory -Path $backupPath -Force

# Trigger save
docker exec -it redis redis-cli -a redispassword SAVE

# Copy RDB file
docker cp redis:/data/dump.rdb "$backupPath\dump.rdb"

# Retain only last 7 days
Get-ChildItem "D:\backups\redis" | 
    Where-Object {$_.CreationTime -lt (Get-Date).AddDays(-7)} | 
    Remove-Item -Recurse -Force

Write-Host "Backup completed: $backupPath"
```

---

## Monitoring and Logging

### Container Health Monitoring

```powershell
# Check container status
docker-compose ps

# View resource usage
docker stats redis redisinsight

# Container inspection
docker inspect redis
```

### Log Management

```powershell
# View Redis logs
docker-compose logs -f redis

# View RedisInsight logs
docker-compose logs -f redisinsight

# View last 100 lines
docker-compose logs --tail=100 redis

# Export logs
docker-compose logs redis > redis-logs.txt
```

### Redis Statistics

```bash
# Redis CLI
docker exec -it redis redis-cli -a redispassword

# Server info
INFO

# Memory statistics
INFO memory

# Stats
INFO stats

# Connected clients
CLIENT LIST

# Monitor commands in real-time
MONITOR
```

---

## Security Considerations

### Authentication Best Practices

1. **Use Strong Passwords**: Never use default passwords in production
2. **Disable Dangerous Commands**: Rename or disable FLUSHDB, FLUSHALL, CONFIG
3. **Network Isolation**: Bind to localhost only for local applications
4. **Regular Password Rotation**: Implement quarterly password changes

### Network Security

#### Localhost Binding

For local-only access, modify `docker-compose.yml`:

```yaml
ports:
  - "127.0.0.1:6379:6379"
```

### Command Renaming

Modify redis configuration to rename dangerous commands:

```yaml
command: redis-server --requirepass ${REDIS_PASSWORD} --rename-command FLUSHDB "" --rename-command FLUSHALL ""
```

---

## Troubleshooting

### Common Issues

#### Container Fails to Start

**Symptoms**: Container status shows `Exited`

**Diagnosis:**
```powershell
docker-compose logs redis
```

**Resolution:**
```powershell
# Check port availability
netstat -ano | findstr :6379

# Clean restart
docker-compose down -v
docker-compose up -d
```

#### Connection Refused

**Symptoms**: Cannot connect to Redis

**Diagnosis:**
```powershell
docker-compose ps
docker port redis
```

**Resolution:**
```powershell
# Restart container
docker-compose restart

# Test connection
docker exec -it redis redis-cli -a redispassword PING
```

#### Authentication Failed

**Symptoms**: "NOAUTH Authentication required"

**Diagnosis:**
```powershell
docker exec redis env | Select-String REDIS
```

**Resolution:**
```powershell
# Always include password
docker exec -it redis redis-cli -a redispassword
```

---

## Architecture

### System Architecture

The following diagram illustrates the complete system architecture.

```mermaid
graph TB
    subgraph Clients["Client Layer"]
        A1[RedisInsight UI<br/>Web Interface]
        A2[Python Application<br/>redis-py]
        A3[redis-cli<br/>Command Line]
    end
    
    subgraph DockerHost["Docker Host Environment"]
        subgraph Network["Docker Network: redis_network"]
            B[Port Mapping<br/>6379:6379, 8008:5540]
            
            subgraph RedisContainer["Redis Container"]
                C[Redis Server<br/>redis:7-alpine]
                D[Authentication<br/>requirepass]
            end
            
            subgraph InsightContainer["RedisInsight Container"]
                E[RedisInsight Web<br/>Port 5540]
            end
        end
        
        subgraph Storage["Persistent Storage Volumes"]
            F[(redis_data<br/>RDB/AOF Files)]
            G[(redisinsight_data<br/>UI Config)]
        end
    end
    
    A1 -->|HTTP| B
    A2 -->|Redis Protocol| B
    A3 -->|Redis  Protocol| B
    
    B -->|Port 8008| E
    B -->|Port 6379| D
    
    E -.->|Monitor| D
    D -->|Authenticated| C
    
    C -->|Read/Write| F
    E -->|Store Config| G
    
    style Clients fill:#e1f5ff
    style DockerHost fill:#f0f0f0
    style Network fill:#fff4e6
    style RedisContainer fill:#e8f5e9
    style InsightContainer fill:#e8f5e9
    style Storage fill:#fce4ec
    style C fill:#DC382D,color:#fff
    style E fill:#00D1B2,color:#fff
    style F fill:#2196f3,color:#fff
    style G fill:#ff9800,color:#fff
```

### Directory Structure

```
redis-docker/
├── .env                      # Environment variables
├── .gitignore                # Git exclusions
├── docker-compose.yml        # Container orchestration
└── README.md                 # This documentation
```

### Data Volumes

| Volume Name | Mount Point | Purpose |
|-------------|-------------|---------|
| `redis_data` | `/data` | RDB snapshots and AOF logs |
| `redisinsight_data` | `/data` | RedisInsight configuration |

---

## Performance Tuning

### Memory Configuration

Redis is an in-memory database. Configure max memory in `docker-compose.yml`:

```yaml
command: redis-server --requirepass ${REDIS_PASSWORD} --maxmemory 2gb --maxmemory-policy allkeys-lru
```

### Eviction Policies

- `noeviction`: Return errors when memory limit reached
- `allkeys-lru`: Remove least recently used keys
- `volatile-lru`: Remove LRU keys with expiration set
- `allkeys-random`: Remove random keys
- `volatile-ttl`: Remove keys with shortest TTL

---

## Contributing

Contributions are welcome! Please submit pull requests or open issues for bugs and feature requests.

---

## License

MIT License - See LICENSE file for details

---

## Quick Reference

### Essential Commands

```powershell
# Lifecycle Management
docker-compose up -d              # Start Redis and RedisInsight
docker-compose down               # Stop (keep data)
docker-compose down -v            # Stop and remove data
docker-compose restart            # Restart containers

# Monitoring
docker-compose ps                 # Check status
docker-compose logs -f redis      # View logs

# Database Access
docker exec -it redis redis-cli -a redispassword

# Common Operations
SET key value                     # Set value
GET key                           # Get value
KEYS *                            # List all keys
DBSIZE                            # Count keys
```

### Connection Templates

```bash
# RedisInsight UI
http://localhost:8008

# Redis Connection
redis://:PASSWORD@localhost:6379

# Python (redis-py)
import redis
r = redis.Redis(host='localhost', port=6379, password='PASSWORD')
```

### Common Redis Commands

```bash
# String
SET key "value"
GET key

# Hash
HSET user:1 name "Alice"
HGETALL user:1

# List
LPUSH tasks "item"
LRANGE tasks 0 -1

# Set
SADD tags "python"
SMEMBERS tags
```

---

**Version**: 1.0.0  
**Last Updated**: 2025-12-30  
**Redis Version**: 7 (Alpine)  
**RedisInsight Version**: Latest
