---
title: "Advent of Sysadmin 2026"
date: 2026-12-04
tags:
  - aws
  - docker
  - linux
  - redis
  - troubleshooting
layout: layouts/post.njk
permalink: /advent-of-sysadmin-2026/
---
Welcome back to another year of Advent challenges!

For some reason I thought Advent of Sysadmin this year would start 12 days before Christmas, but I was hugely mistaken. So here I am, 4 days in, only now bringing us up to speed. If you've been waiting to solve yet another set of awesome challenges this year, welcome, and let's have fun together!

*Task from December 1 is now available!*

<!-- more -->

![Title image](/assets/solving-sad-servers-scenarios.webp)

## Los Algodones: App container cannot reach Redis

::: note Description

    Two Docker containers are running: a small web app (*app*) on port `:80` and a Redis cache (*redis*). The app is supposed to use Redis, but the page shows it cannot connect.
    
    `curl -s http://127.0.0.1/` returns:
    Error: cannot connect to Redis
    
    Redis itself is running. The app configures its Redis connection with the *REDIS_HOST* environment variable (see `/home/admin/algodones`).

:::

Just from the task description I have a *feeling* this is a network/DNS issue. Let's verify if my assumptions are correct. We have two containers running:

```bash
admin@i-0038af8637b48ed6b:~$ docker ps
CONTAINER ID   IMAGE                COMMAND                  CREATED       STATUS          PORTS                                         NAMES
8b860d451d91   algodones-app:1.0    "python /app/app.py"     2 weeks ago   Up 44 seconds   0.0.0.0:80->80/tcp, [::]:80->80/tcp           app
e4e4eb317a09   redis:7.4.2-alpine   "docker-entrypoint.s…"   2 weeks ago   Up 44 seconds   0.0.0.0:6379->6379/tcp, [::]:6379->6379/tcp   redis
```

Let's see if the containers are on the same network.

```bash
admin@i-0038af8637b48ed6b:~$ docker inspect app redis 
[
    {
        "Id": "8b860d451d91e9ede96928fb46f3860a4ecb82755eee9a33d7692e1c11948eb7",
        ...
        "NetworkSettings": {
          ...
            "Networks": {
                "bridge": {...}
            }
        },
        ...
    },
    {
        "Id": "e4e4eb317a09b6c7bebb8a9e554a49623df8bd7a500b15f1f0b86324840365b8",
        ...
        "NetworkSettings": {
          ...
            "Networks": {
                "bridge": {...}
            }
        },
        ...
    }
]
```

Well, they are connected to the same bridge interface, but that doesn't mean they can communicate directly via DNS names.

```bash
admin@i-0038af8637b48ed6b:~$ docker exec -ti redis /bin/sh
/data # cat /etc/hosts
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::  ip6-localnet
ff00::  ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
172.17.0.3      e4e4eb317a09
/data # traceroute app
traceroute: bad address 'app'
/data # traceroute 172.17.0.2
traceroute to 172.17.0.2 (172.17.0.2), 30 hops max, 46 byte packets
 1  ip-172-17-0-2.us-east-2.compute.internal (172.17.0.2)  0.008 ms  0.004 ms  0.005 ms
```

And the assumption was correct -- direct IP addresses are reachable, but DNS names are unresolvable. That's because the default bridge network Docker creates doesn't provide DNS resolution for containers. But we can be sly and crack the solution!

```bash
admin@i-0038af8637b48ed6b:~$ docker exec -ti app /bin/sh
/app # cd /etc/
/etc # vim hosts
/bin/sh: vim: not found # why no one ever has vim
/etc # cat hosts
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::  ip6-localnet
ff00::  ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
172.17.0.2      8b860d451d91
/etc # echo "172.17.0.3 e4e4eb317a09 redis" >> hosts
/etc # 
admin@i-0038af8637b48ed6b:~$ curl -s http://127.0.0.1/
OK
admin@i-0038af8637b48ed6b:~$ bash /home/admin/agent/check.sh
OK
```

What happens here: one of the ways hosts can discover each other's domain names is by assigning names directly in the `/etc/hosts` file. This is a solution, but it will last only as long as the container isn't restarted (unless the hosts file is mounted onto a persistent file system). The other way to reach the same result would be to create another network and attach both containers to that network:

```bash
admin@i-0038af8637b48ed6b:~$ docker network create sadservers
ab05bd8f8ce4befadf24a0d7fdb4f4b5255f3306a075c47da4319d0d005c581a
admin@i-0038af8637b48ed6b:~$ docker network ls
NETWORK ID     NAME         DRIVER    SCOPE
844715640ba0   bridge       bridge    local
28e384471931   host         host      local
6ce2f5bad1bf   none         null      local
ab05bd8f8ce4   sadservers   bridge    local
admin@i-0038af8637b48ed6b:~$ docker network connect sadservers app
admin@i-0038af8637b48ed6b:~$ docker network connect sadservers redis
admin@i-0038af8637b48ed6b:~$ curl -s http://127.0.0.1/
OK
admin@i-0038af8637b48ed6b:~$ bash agent/check.sh
OK
```

But where's the fun in that?

## Tromso: The pipeline keeps dying

::: note Description

    Your CI job on this host is `/home/admin/pipeline/run-pipeline`. It should print `pipeline completed` and leave */home/admin/pipeline/out/DONE*. Instead it is terminated before it finishes.
    
    Something on the box is sending it a fatal signal. There are many maintenance helpers and watchdogs running; most of them look guilty. Find the real culprit, stop it permanently (survive reboot), and make the pipeline succeed. 

:::

The task sounds like a real issue, which means it should be a lot of fun to explore! Right from the start, let's try to find the culprit the easy way:

```bash
admin@i-0ff283ce8b68bc7a3:~$ sudo strace ./pipeline/run-pipeline 
execve("./pipeline/run-pipeline", ["./pipeline/run-pipeline"], 0x7ffff6d6e220 /* 14 vars */) = 0
...
--- SIGUSR1 {si_signo=SIGUSR1, si_code=SI_USER, si_pid=829, si_uid=0} ---
--- SIGWINCH {si_signo=SIGWINCH, si_code=SI_USER, si_pid=829, si_uid=0} ---
restart_syscall(<... resuming interrupted clock_nanosleep ...>) = ?
+++ killed by SIGKILL +++
Killed
```

Here we have a pid of the process that killed our pipeline. Let's see what it is and if stopping it will help solve the task. (The task definition explicitly mentions that the solution must survive the reboot, so if the malicious actor is a systemd unit it should be not just stopped, but disabled.)

```bash
admin@i-0ff283ce8b68bc7a3:~$ ps auxf | grep 829
admin      25338  0.0  0.4   4064  2112 pts/0    S<+  10:59   0:00      \_ grep 829
root         829  1.2  0.3   2552  1484 ?        S    10:56   0:01  \_ /usr/local/libexec/noise-farm
admin@i-0ff283ce8b68bc7a3:~$ systemctl status noise-farm
● noise-farm.service - Background worker noise farm
     Loaded: loaded (/etc/systemd/system/noise-farm.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-05 10:56:49 UTC; 2min 54s ago
     ...

Dec 05 10:56:49 i-0ff283ce8b68bc7a3 systemd[1]: Started noise-farm.service - Background worker noise farm.
admin@i-0ff283ce8b68bc7a3:~$ sudo systemctl stop noise-farm
admin@i-0ff283ce8b68bc7a3:~$ sudo systemctl disable noise-farm
Removed '/etc/systemd/system/multi-user.target.wants/noise-farm.service'.
admin@i-0ff283ce8b68bc7a3:~$ sudo strace ./pipeline/run-pipeline 
execve("./pipeline/run-pipeline", ["./pipeline/run-pipeline"], 0x7ffe88f56530 /* 14 vars */) = 0
...
+++ killed by SIGKILL +++
Killed
```

And no, this was a false lead. Smort!

Okay. Let's have a look at which units are running in the system.

```bash
admin@i-0ff283ce8b68bc7a3:~$ systemctl status
● i-0ff283ce8b68bc7a3
...
   CGroup: /
           ├─init.scope
           │ └─1 /sbin/init
           └─system.slice
             ├─apt-daily-upgrade.service
             │ ├─48977 /bin/sh /usr/lib/apt/apt.systemd.daily install
             │ ├─48982 /bin/sh /usr/lib/apt/apt.systemd.daily lock_is_held install
             │ ├─49054 /usr/bin/python3 /usr/bin/unattended-upgrade
             │ ├─53038 /usr/lib/apt/methods/mirror+file
             │ ├─53044 /usr/lib/apt/methods/file
             │ └─53050 /usr/lib/apt/methods/https
             ├─build-watchdog.service
             │ ├─  751 /bin/bash /usr/local/libexec/decoy-loop build-watchdog stale-build orphan-job
             │ └─63750 sleep 0.4
             ├─cache-sync.service
             │ ├─  752 /bin/bash /usr/local/libexec/decoy-loop cache-sync builder-tmp ccache-agent
             │ └─63755 sleep 0.4
...
```

Hmm, that's a loot of daemons with the same suspicious executable name "decoy-loop". Most likely they are also false leads, but worth a try to check whether either of them is the actual daemon preventing us from running the pipeline executable.

```bash
admin@i-0ff283ce8b68bc7a3:~$ systemctl status | grep decoy-loop
             │ ├─  751 /bin/bash /usr/local/libexec/decoy-loop build-watchdog stale-build orphan-job
             │ ├─  752 /bin/bash /usr/local/libexec/decoy-loop cache-sync builder-tmp ccache-agent
             │ └─62960 grep decoy-loop
             │ ├─  776 /bin/bash /usr/local/libexec/decoy-loop oom-proxy memhog balloon
             │ ├─  778 /bin/bash /usr/local/libexec/decoy-loop pipeline-guard pipeline-helper run-pipeline.bak
             │ ├─  779 /bin/bash /usr/local/libexec/decoy-loop reaperd zombie-shim defunct-helper
             │ ├─  786 /bin/bash /usr/local/libexec/decoy-loop sig-broker maint-agent fleet-ctl
               ├─  838 /bin/bash /usr/local/libexec/decoy-loop task-janitor batch-old job-stale
admin@i-0ff283ce8b68bc7a3:~$ systemctl cat oom-proxy.service
# /etc/systemd/system/oom-proxy.service
[Unit]
Description=OOM proxy notifier (preemptive process reclaim)
After=local-fs.target

[Service]
Type=simple
ExecStart=/usr/local/libexec/decoy-loop oom-proxy memhog balloon
Restart=always
RestartSec=2

[Install]
WantedBy=multi-user.target
admin@i-0ff283ce8b68bc7a3:~$ file /usr/local/libexec/decoy-loop
/usr/local/libexec/decoy-loop: Bourne-Again shell script, Unicode text, UTF-8 text executable
admin@i-0ff283ce8b68bc7a3:~$ cat /usr/local/libexec/decoy-loop
#!/bin/bash
# Looks hostile in ps/systemd; only kills decoy names, never run-pipeline.
set -eu
me="${1:-decoy}"
shift || true
targets=("$@")
if [ "${#targets[@]}" -eq 0 ]; then
  targets=(stale-build orphan-job)
fi

# Rename process for a scarier ps listing
echo -n "$me" >/proc/self/comm 2>/dev/null || true

while true; do
  for t in "${targets[@]}"; do
    pkill -KILL -x "$t" 2>/dev/null || true
  done
  # Ephemeral child with a shared decoy name — adds BPF noise.
  (
    echo -n "sweep" >/proc/self/comm 2>/dev/null || true
    pkill -USR1 -x worker-00 2>/dev/null || true
    exit 0
  ) &
  sleep 0.4
done
```

Oh yes, the do seem to kill the processes running in the system. Worth exploring further!

```bash
admin@i-0ff283ce8b68bc7a3:~$ cd /etc/systemd//system/
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ grep -rl decoy-loop
oom-proxy.service
reaperd.service
task-janitor.service
pipeline-guard.service
sig-broker.service
cache-sync.service
build-watchdog.service
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ for i in $(grep -rl decoy-loop); do sudo systemctl stop $i && sudo systemctl disable $i && ~/pipeline/run-pipeline && echo "$i did it"; sudo systemctl enable $i && sudo systemctl start $i; done
Removed '/etc/systemd/system/multi-user.target.wants/oom-proxy.service'.
Killed
Created symlink '/etc/systemd/system/multi-user.target.wants/oom-proxy.service' → '/etc/systemd/system/oom-proxy.service'.
Removed '/etc/systemd/system/multi-user.target.wants/reaperd.service'.
Killed
Created symlink '/etc/systemd/system/multi-user.target.wants/reaperd.service' → '/etc/systemd/system/reaperd.service'.
Removed '/etc/systemd/system/multi-user.target.wants/task-janitor.service'.
Killed
Created symlink '/etc/systemd/system/multi-user.target.wants/task-janitor.service' → '/etc/systemd/system/task-janitor.service'.
Removed '/etc/systemd/system/multi-user.target.wants/pipeline-guard.service'.
Killed
Created symlink '/etc/systemd/system/multi-user.target.wants/pipeline-guard.service' → '/etc/systemd/system/pipeline-guard.service'.
Removed '/etc/systemd/system/multi-user.target.wants/sig-broker.service'.
Killed
Created symlink '/etc/systemd/system/multi-user.target.wants/sig-broker.service' → '/etc/systemd/system/sig-broker.service'.
Removed '/etc/systemd/system/multi-user.target.wants/cache-sync.service'.
Killed
Created symlink '/etc/systemd/system/multi-user.target.wants/cache-sync.service' → '/etc/systemd/system/cache-sync.service'.
Removed '/etc/systemd/system/multi-user.target.wants/build-watchdog.service'.
Killed
Created symlink '/etc/systemd/system/multi-user.target.wants/build-watchdog.service' → '/etc/systemd/system/build-watchdog.service'.
```

Well, as I expected, these all turned out to be harmless units: I tried to disable each of them one-by-one and execute the pipeline, which didn't succeed in the end.

Let's dig further: explore the system's processes.

```bash
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ ps auxf
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           2  0.0  0.0      0     0 ?        S    10:56   0:00 [kthreadd]
...
root           1  0.7  3.2  24376 14908 ?        Ss   10:56   0:05 /sbin/init
root         267  0.0  3.6  51968 16500 ?        Ss   10:56   0:00 /usr/lib/systemd/systemd-journald
systemd+     314  0.0  3.2  23508 14824 ?        Ss   10:56   0:00 /usr/lib/systemd/systemd-resolved
systemd+     315  0.0  1.7 165600  8100 ?        Ssl  10:56   0:00 /usr/lib/systemd/systemd-timesyncd
root         325  0.0  2.1  32652  9572 ?        Ss   10:56   0:00 /usr/lib/systemd/systemd-udevd
systemd+     700  0.0  2.3  20992 10724 ?        Ss   10:56   0:00 /usr/lib/systemd/systemd-networkd
admin        749  0.1  2.5 1378508 11412 ?       S<sl 10:56   0:00 /usr/local/gotty --permit-write --reconnect --max-connection 5 bash -l
admin       3424  0.0  1.3   6704  5932 pts/0    S<s  10:57   0:00  \_ bash -l
admin      85649  0.0  0.9   6840  4100 pts/0    R<+  11:09   0:00      \_ ps auxf
admin        750  0.0  2.3 1080740 10424 ?       S<sl 10:56   0:00 /home/admin/agent/sadagent
message+     754  0.0  0.9   8064  4152 ?        Ss   10:56   0:00 /usr/bin/dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
root         782  0.0  1.1 219852  5004 ?        Ssl  10:56   0:00 /usr/sbin/rsyslogd -n -iNONE
root         819  0.0  1.7  18376  8152 ?        Ss   10:56   0:00 /usr/lib/systemd/systemd-logind
root         839  0.1  0.3   2420  1484 ?        SNs  10:56   0:00 /usr/local/libexec/pklogd
root         887  0.0  1.6  11764  7604 ?        Ss   10:56   0:00 sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups
root         893  0.0  0.6   5164  2720 tty1     Ss+  10:56   0:00 /sbin/agetty -o -- \u --noreset --noclear - linux
root         895  0.0  0.5   5208  2536 ttyS0    Ss+  10:56   0:00 /sbin/agetty -o -- \u --noreset --noclear --keep-baud 115200,57600,38400,9600 - vt220
root         902  0.0  9.0 1793140 41056 ?       Ssl  10:56   0:00 /usr/bin/containerd
polkitd      974  0.0  1.8 380424  8284 ?        Ssl  10:56   0:00 /usr/lib/polkit-1/polkitd --no-debug --log-level=notice
...
```

Hmm.

```bash
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ ps auxf | grep libexec
admin      89155  0.0  0.4   4064  2100 pts/0    S<+  11:09   0:00      \_ grep libexec
root         839  0.1  0.3   2420  1484 ?        SNs  10:56   0:00 /usr/local/libexec/pklogd
root       82423  0.2  0.7   4620  3488 ?        Ss   11:08   0:00 /bin/bash /usr/local/libexec/decoy-loop oom-proxy memhog balloon
root       82590  0.2  0.7   4620  3432 ?        Ss   11:08   0:00 /bin/bash /usr/local/libexec/decoy-loop reaperd zombie-shim defunct-helper
root       82765  0.2  0.7   4620  3484 ?        Ss   11:08   0:00 /bin/bash /usr/local/libexec/decoy-loop task-janitor batch-old job-stale
root       82930  0.2  0.7   4620  3552 ?        Ss   11:08   0:00 /bin/bash /usr/local/libexec/decoy-loop pipeline-guard pipeline-helper run-pipeline.bak
root       83093  0.2  0.7   4620  3576 ?        Ss   11:08   0:00 /bin/bash /usr/local/libexec/decoy-loop sig-broker maint-agent fleet-ctl
root       83258  0.2  0.7   4620  3476 ?        Ss   11:08   0:00 /bin/bash /usr/local/libexec/decoy-loop cache-sync builder-tmp ccache-agent
root       83422  0.2  0.7   4620  3612 ?        Ss   11:08   0:00 /bin/bash /usr/local/libexec/decoy-loop build-watchdog stale-build orphan-job
```
Among other units that were utilizing `/usr/local/libexec` path for executables there's also one process we didn't touch -- something called `pklogd`. The name doesn't ring a bell, let's take a closer look.

```bash
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ systemctl status pklogd
● pklogd.service - Process accounting helper
     Loaded: loaded (/etc/systemd/system/pklogd.service; enabled; preset: enabled)
     Active: active (running) since Sat 2026-12-05 10:56:49 UTC; 13min ago
...
     CGroup: /system.slice/pklogd.service
             └─839 /usr/local/libexec/pklogd

Dec 05 10:56:49 i-0ff283ce8b68bc7a3 systemd[1]: Started pklogd.service - Process accounting helper.
```

Oh yeah, why would you need to do accounting for your processes? Let's nuke it.

```bash
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ systemctl stop pklogd
Failed to stop pklogd.service: Interactive authentication required.
See system logs and 'systemctl status pklogd.service' for details.
# ah ffs
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ sudo !!
sudo systemctl stop pklogd
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ ~/pipeline/run-pipeline 
pipeline completed
admin@i-0ff283ce8b68bc7a3:/etc/systemd/system$ ~/agent/check.sh 
OK
```

Yay! The culprit has been found and the pipeline works! The task is successfully solved!

After completing the task on the first try (in 18 minutes of out allocated 20) I ran through clues to see what was the intended path to solve the issue. The developers, turns out, not for nothing mentioned the possibility to open several terminal shells simultaneously in the adjacent browser windows. The user was to utilize `bpftrace` utility to trace specific syscalls during the pipeline binary execution and by pids that executed those calls find the malicious actor. Well, I've never used `bpftrace` in my life (which I should, I suppose), so I went the old-fashioned way -- just check every process in the system for possible suspicions. I'm not happy with the outcome my path produced, but hey, the task is solved, I had some fun, and that's the most important thing.

## Helsinki: Fix the AWS VPC public subnet internet path

::: note Description

    The AWS VPC `helsinki-app` has a public subnet and an internet gateway, but instances in that subnet still have no path to the Internet. The IGW was never **attached**, and the public route table has no `0.0.0.0/0` route.
    
    Attach the existing internet gateway to the VPC and add a default route on route table `helsinki-public-rt` that targets that IGW. Do not recreate the VPC or subnet.
    
    The AWS CLI is already configured against the local endpoint. Start with:
    `aws ec2 describe-internet-gateways`
    
    NOTE: this scenario uses Floci, a local AWS emulator; there are no real AWS resources.

:::

```bash
admin@ip-10-1-13-223:~$ aws ec2 describe-internet-gateways 
{
    "InternetGateways": [
        {
            "Attachments": [
                {
                    "State": "available",
                    "VpcId": "vpc-default-us-east-1"
                }
            ],
            "InternetGatewayId": "igw-default",
            "OwnerId": "000000000000",
            "Tags": []
        },
        {
            "Attachments": [],
            "InternetGatewayId": "igw-8587ae75",
            "OwnerId": "000000000000",
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-igw"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ]
        }
    ]
}
admin@ip-10-1-13-223:~$ aws ec2 help
admin@ip-10-1-13-223:~$ aws ec2 describe-route-tables
{
    "RouteTables": [
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-44d219f04b7406bbe",
                    "RouteTableId": "rtb-b990a68fc63f1582c",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "RouteTableId": "rtb-b990a68fc63f1582c",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.57.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [],
            "VpcId": "vpc-65b9487e",
            "OwnerId": "000000000000"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-ff181421",
                    "RouteTableId": "rtb-85ff6b1e",
                    "SubnetId": "subnet-52766ae7",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "RouteTableId": "rtb-85ff6b1e",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.57.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
            "OwnerId": "000000000000"
        },
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-ff181421",
                    "RouteTableId": "rtb-85ff6b1e",
                    "SubnetId": "subnet-52766ae7",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "RouteTableId": "rtb-85ff6b1e",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.57.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-public-rt"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ],
            "VpcId": "vpc-65b9487e",
            "OwnerId": "000000000000"
        },
        {
            "Associations": [
                {
                    "Main": true,
                    "RouteTableAssociationId": "rtbassoc-default",
                    "RouteTableId": "rtb-default",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "RouteTableId": "rtb-default",
admin@ip-10-1-13-223:~$ aws ec2 help
admin@ip-10-1-13-223:~$ aws ec2 help
admin@ip-10-1-13-223:~$ aws ec2 create-route help
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e

An error occurred (MissingParameter) when calling the CreateRoute operation: The request must include DestinationCidrBlock, DestinationIpv6CidrBlock or DestinationPrefixListId; routes are matched on their destination.
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e help
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/-"
{
    "Return": true
}
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0"
{
    "Return": true
}
admin@ip-10-1-13-223:~$ aws ec2 describe-route-tables --route-table-id rtb-85ff6b1e
{
    "RouteTables": [
        {
            "Associations": [
                {
                    "Main": false,
                    "RouteTableAssociationId": "rtbassoc-ff181421",
                    "RouteTableId": "rtb-85ff6b1e",
                    "SubnetId": "subnet-52766ae7",
                    "AssociationState": {
                        "State": "associated"
                    }
                }
            ],
            "RouteTableId": "rtb-85ff6b1e",
            "Routes": [
                {
                    "DestinationCidrBlock": "10.57.0.0/16",
                    "GatewayId": "local",
                    "Origin": "CreateRouteTable",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/-",
                    "Origin": "CreateRoute",
                    "State": "active"
                },
                {
                    "DestinationCidrBlock": "0.0.0.0/0",
                    "Origin": "CreateRoute",
                    "State": "active"
                }
            ],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-public-rt"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ],
            "VpcId": "vpc-65b9487e",
            "OwnerId": "000000000000"
        }
    ]
}
admin@ip-10-1-13-223:~$ aws ec2 describe-internet-gateways 
{
    "InternetGateways": [
        {
            "Attachments": [
                {
                    "State": "available",
                    "VpcId": "vpc-default-us-east-1"
                }
            ],
            "InternetGatewayId": "igw-default",
            "OwnerId": "000000000000",
            "Tags": []
        },
        {
            "Attachments": [],
            "InternetGatewayId": "igw-8587ae75",
            "OwnerId": "000000000000",
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-igw"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ]
        }
    ]
}
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0" --help

usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help

Unknown options: --help

admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0" help
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0" --gateway-id igw-8587ae75

An error occurred (RouteAlreadyExists) when calling the CreateRoute operation: The route identified by 0.0.0.0/0 already exists
admin@ip-10-1-13-223:~$ aws ec2 delete-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0"
admin@ip-10-1-13-223:~$ aws ec2 delete-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/-"
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0" --gateway-id igw-8587ae75
{
    "Return": true
}
admin@ip-10-1-13-223:~$ aws ec2 help
admin@ip-10-1-13-223:~$ aws ec2 associate-route-table help
admin@ip-10-1-13-223:~$ aws ec2 list-subnets

usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help

aws: error: argument operation: Invalid choice, valid choices are:

accept-address-transfer                  | accept-capacity-reservation-billing-ownership
accept-reserved-instances-exchange-quote | accept-transit-gateway-multicast-domain-associations
accept-transit-gateway-peering-attachment | accept-transit-gateway-vpc-attachment   
accept-vpc-endpoint-connections          | accept-vpc-peering-connection           
advertise-byoip-cidr                     | allocate-address                        
allocate-hosts                           | allocate-ipam-pool-cidr                 
apply-security-groups-to-client-vpn-target-network | assign-ipv6-addresses                   
assign-private-ip-addresses              | assign-private-nat-gateway-address      
associate-address                        | associate-capacity-reservation-billing-owner
associate-client-vpn-target-network      | associate-dhcp-options                  
associate-enclave-certificate-iam-role   | associate-iam-instance-profile          
associate-instance-event-window          | associate-ipam-byoasn                   
associate-ipam-resource-discovery        | associate-nat-gateway-address           
associate-route-table                    | associate-security-group-vpc            
associate-subnet-cidr-block              | associate-transit-gateway-multicast-domain
associate-transit-gateway-policy-table   | associate-transit-gateway-route-table   
associate-trunk-interface                | associate-vpc-cidr-block                
attach-classic-link-vpc                  | attach-internet-gateway                 
attach-network-interface                 | attach-verified-access-trust-provider   
attach-volume                            | attach-vpn-gateway                      
authorize-client-vpn-ingress             | authorize-security-group-egress         
authorize-security-group-ingress         | bundle-instance                         
cancel-bundle-task                       | cancel-capacity-reservation             
cancel-capacity-reservation-fleets       | cancel-conversion-task                  
cancel-declarative-policies-report       | cancel-export-task                      
cancel-image-launch-permission           | cancel-import-task                      
cancel-reserved-instances-listing        | cancel-spot-fleet-requests              
cancel-spot-instance-requests            | confirm-product-instance                
copy-fpga-image                          | copy-image                              
copy-snapshot                            | create-capacity-reservation             
create-capacity-reservation-by-splitting | create-capacity-reservation-fleet       
create-carrier-gateway                   | create-client-vpn-endpoint              
create-client-vpn-route                  | create-coip-cidr                        
create-coip-pool                         | create-customer-gateway                 
create-default-subnet                    | create-default-vpc                      
create-dhcp-options                      | create-egress-only-internet-gateway     
create-fleet                             | create-flow-logs                        
create-fpga-image                        | create-image                            
create-instance-connect-endpoint         | create-instance-event-window            
create-instance-export-task              | create-internet-gateway                 
create-ipam                              | create-ipam-external-resource-verification-token
create-ipam-pool                         | create-ipam-resource-discovery          
create-ipam-scope                        | create-key-pair                         
create-launch-template                   | create-launch-template-version          
create-local-gateway-route               | create-local-gateway-route-table        
create-local-gateway-route-table-virtual-interface-group-association | create-local-gateway-route-table-vpc-association
create-managed-prefix-list               | create-nat-gateway                      
create-network-acl                       | create-network-acl-entry                
create-network-insights-access-scope     | create-network-insights-path            
create-network-interface                 | create-network-interface-permission     
create-placement-group                   | create-public-ipv4-pool                 
create-replace-root-volume-task          | create-reserved-instances-listing       
create-restore-image-task                | create-route                            
create-route-table                       | create-security-group                   
create-snapshot                          | create-snapshots                        
create-spot-datafeed-subscription        | create-store-image-task                 
create-subnet                            | create-subnet-cidr-reservation          
create-tags                              | create-traffic-mirror-filter            
create-traffic-mirror-filter-rule        | create-traffic-mirror-session           
create-traffic-mirror-target             | create-transit-gateway                  
create-transit-gateway-connect           | create-transit-gateway-connect-peer     
create-transit-gateway-multicast-domain  | create-transit-gateway-peering-attachment
create-transit-gateway-policy-table      | create-transit-gateway-prefix-list-reference
create-transit-gateway-route             | create-transit-gateway-route-table      
create-transit-gateway-route-table-announcement | create-transit-gateway-vpc-attachment   
create-verified-access-endpoint          | create-verified-access-group            
create-verified-access-instance          | create-verified-access-trust-provider   
create-volume                            | create-vpc                              
create-vpc-block-public-access-exclusion | create-vpc-endpoint                     
create-vpc-endpoint-connection-notification | create-vpc-endpoint-service-configuration
create-vpc-peering-connection            | create-vpn-connection                   
create-vpn-connection-route              | create-vpn-gateway                      
delete-carrier-gateway                   | delete-client-vpn-endpoint              
delete-client-vpn-route                  | delete-coip-cidr                        
delete-coip-pool                         | delete-customer-gateway                 
delete-dhcp-options                      | delete-egress-only-internet-gateway     
delete-fleets                            | delete-flow-logs                        
delete-fpga-image                        | delete-instance-connect-endpoint        
delete-instance-event-window             | delete-internet-gateway                 
delete-ipam                              | delete-ipam-external-resource-verification-token
delete-ipam-pool                         | delete-ipam-resource-discovery          
delete-ipam-scope                        | delete-key-pair                         
delete-launch-template                   | delete-launch-template-versions         
delete-local-gateway-route               | delete-local-gateway-route-table        
delete-local-gateway-route-table-virtual-interface-group-association | delete-local-gateway-route-table-vpc-association
delete-managed-prefix-list               | delete-nat-gateway                      
delete-network-acl                       | delete-network-acl-entry                
delete-network-insights-access-scope     | delete-network-insights-access-scope-analysis
delete-network-insights-analysis         | delete-network-insights-path            
delete-network-interface                 | delete-network-interface-permission     
delete-placement-group                   | delete-public-ipv4-pool                 
delete-queued-reserved-instances         | delete-route                            
delete-route-table                       | delete-security-group                   
delete-snapshot                          | delete-spot-datafeed-subscription       
delete-subnet                            | delete-subnet-cidr-reservation          
delete-tags                              | delete-traffic-mirror-filter            
delete-traffic-mirror-filter-rule        | delete-traffic-mirror-session           
delete-traffic-mirror-target             | delete-transit-gateway                  
delete-transit-gateway-connect           | delete-transit-gateway-connect-peer     
delete-transit-gateway-multicast-domain  | delete-transit-gateway-peering-attachment
delete-transit-gateway-policy-table      | delete-transit-gateway-prefix-list-reference
delete-transit-gateway-route             | delete-transit-gateway-route-table      
delete-transit-gateway-route-table-announcement | delete-transit-gateway-vpc-attachment   
delete-verified-access-endpoint          | delete-verified-access-group            
delete-verified-access-instance          | delete-verified-access-trust-provider   
delete-volume                            | delete-vpc                              
delete-vpc-block-public-access-exclusion | delete-vpc-endpoint-connection-notifications
delete-vpc-endpoint-service-configurations | delete-vpc-endpoints                    
delete-vpc-peering-connection            | delete-vpn-connection                   
delete-vpn-connection-route              | delete-vpn-gateway                      
deprovision-byoip-cidr                   | deprovision-ipam-byoasn                 
deprovision-ipam-pool-cidr               | deprovision-public-ipv4-pool-cidr       
deregister-image                         | deregister-instance-event-notification-attributes
deregister-transit-gateway-multicast-group-members | deregister-transit-gateway-multicast-group-sources
describe-account-attributes              | describe-address-transfers              
describe-addresses                       | describe-addresses-attribute            
describe-aggregate-id-format             | describe-availability-zones             
describe-aws-network-performance-metric-subscriptions | describe-bundle-tasks                   
describe-byoip-cidrs                     | describe-capacity-block-extension-history
describe-capacity-block-extension-offerings | describe-capacity-block-offerings       
describe-capacity-reservation-billing-requests | describe-capacity-reservation-fleets    
describe-capacity-reservations           | describe-carrier-gateways               
describe-classic-link-instances          | describe-client-vpn-authorization-rules 
describe-client-vpn-connections          | describe-client-vpn-endpoints           
describe-client-vpn-routes               | describe-client-vpn-target-networks     
describe-coip-pools                      | describe-conversion-tasks               
describe-customer-gateways               | describe-declarative-policies-reports   
describe-dhcp-options                    | describe-egress-only-internet-gateways  
describe-elastic-gpus                    | describe-export-image-tasks             
describe-export-tasks                    | describe-fast-launch-images             
describe-fast-snapshot-restores          | describe-fleet-history                  
describe-fleet-instances                 | describe-fleets                         
describe-flow-logs                       | describe-fpga-image-attribute           
describe-fpga-images                     | describe-host-reservation-offerings     
describe-host-reservations               | describe-hosts                          
describe-iam-instance-profile-associations | describe-id-format                      
describe-identity-id-format              | describe-image-attribute                
describe-images                          | describe-import-image-tasks             
describe-import-snapshot-tasks           | describe-instance-attribute             
describe-instance-connect-endpoints      | describe-instance-credit-specifications 
describe-instance-event-notification-attributes | describe-instance-event-windows         
describe-instance-image-metadata         | describe-instance-status                
describe-instance-topology               | describe-instance-type-offerings        
describe-instance-types                  | describe-instances                      
describe-internet-gateways               | describe-ipam-byoasn                    
describe-ipam-external-resource-verification-tokens | describe-ipam-pools                     
describe-ipam-resource-discoveries       | describe-ipam-resource-discovery-associations
describe-ipam-scopes                     | describe-ipams                          
describe-ipv6-pools                      | describe-key-pairs                      
describe-launch-template-versions        | describe-launch-templates               
describe-local-gateway-route-table-virtual-interface-group-associations | describe-local-gateway-route-table-vpc-associations
describe-local-gateway-route-tables      | describe-local-gateway-virtual-interface-groups
describe-local-gateway-virtual-interfaces | describe-local-gateways                 
describe-locked-snapshots                | describe-mac-hosts                      
describe-managed-prefix-lists            | describe-moving-addresses               
describe-nat-gateways                    | describe-network-acls                   
describe-network-insights-access-scope-analyses | describe-network-insights-access-scopes 
describe-network-insights-analyses       | describe-network-insights-paths         
describe-network-interface-attribute     | describe-network-interface-permissions  
describe-network-interfaces              | describe-placement-groups               
describe-prefix-lists                    | describe-principal-id-format            
describe-public-ipv4-pools               | describe-regions                        
describe-replace-root-volume-tasks       | describe-reserved-instances             
describe-reserved-instances-listings     | describe-reserved-instances-modifications
describe-reserved-instances-offerings    | describe-route-tables                   
describe-scheduled-instance-availability | describe-scheduled-instances            
describe-security-group-references       | describe-security-group-rules           
describe-security-group-vpc-associations | describe-security-groups                
describe-snapshot-attribute              | describe-snapshot-tier-status           
describe-snapshots                       | describe-spot-datafeed-subscription     
describe-spot-fleet-instances            | describe-spot-fleet-request-history     
describe-spot-fleet-requests             | describe-spot-instance-requests         
describe-spot-price-history              | describe-stale-security-groups          
describe-store-image-tasks               | describe-subnets                        
describe-tags                            | describe-traffic-mirror-filter-rules    
describe-traffic-mirror-filters          | describe-traffic-mirror-sessions        
describe-traffic-mirror-targets          | describe-transit-gateway-attachments    
describe-transit-gateway-connect-peers   | describe-transit-gateway-connects       
describe-transit-gateway-multicast-domains | describe-transit-gateway-peering-attachments
describe-transit-gateway-policy-tables   | describe-transit-gateway-route-table-announcements
describe-transit-gateway-route-tables    | describe-transit-gateway-vpc-attachments
describe-transit-gateways                | describe-trunk-interface-associations   
describe-verified-access-endpoints       | describe-verified-access-groups         
describe-verified-access-instance-logging-configurations | describe-verified-access-instances      
describe-verified-access-trust-providers | describe-volume-attribute               
describe-volume-status                   | describe-volumes                        
describe-volumes-modifications           | describe-vpc-attribute                  
describe-vpc-block-public-access-exclusions | describe-vpc-block-public-access-options
describe-vpc-classic-link                | describe-vpc-classic-link-dns-support   
describe-vpc-endpoint-associations       | describe-vpc-endpoint-connection-notifications
describe-vpc-endpoint-connections        | describe-vpc-endpoint-service-configurations
describe-vpc-endpoint-service-permissions | describe-vpc-endpoint-services          
describe-vpc-endpoints                   | describe-vpc-peering-connections        
describe-vpcs                            | describe-vpn-connections                
describe-vpn-gateways                    | detach-classic-link-vpc                 
detach-internet-gateway                  | detach-network-interface                
detach-verified-access-trust-provider    | detach-volume                           
detach-vpn-gateway                       | disable-address-transfer                
disable-allowed-images-settings          | disable-aws-network-performance-metric-subscription
disable-ebs-encryption-by-default        | disable-fast-launch                     
disable-fast-snapshot-restores           | disable-image                           
disable-image-block-public-access        | disable-image-deprecation               
disable-image-deregistration-protection  | disable-ipam-organization-admin-account 
disable-serial-console-access            | disable-snapshot-block-public-access    
disable-transit-gateway-route-table-propagation | disable-vgw-route-propagation           
disable-vpc-classic-link                 | disable-vpc-classic-link-dns-support    
disassociate-address                     | disassociate-capacity-reservation-billing-owner
disassociate-client-vpn-target-network   | disassociate-enclave-certificate-iam-role
disassociate-iam-instance-profile        | disassociate-instance-event-window      
disassociate-ipam-byoasn                 | disassociate-ipam-resource-discovery    
disassociate-nat-gateway-address         | disassociate-route-table                
disassociate-security-group-vpc          | disassociate-subnet-cidr-block          
disassociate-transit-gateway-multicast-domain | disassociate-transit-gateway-policy-table
disassociate-transit-gateway-route-table | disassociate-trunk-interface            
disassociate-vpc-cidr-block              | enable-address-transfer                 
enable-allowed-images-settings           | enable-aws-network-performance-metric-subscription
enable-ebs-encryption-by-default         | enable-fast-launch                      
enable-fast-snapshot-restores            | enable-image                            
enable-image-block-public-access         | enable-image-deprecation                
enable-image-deregistration-protection   | enable-ipam-organization-admin-account  
enable-reachability-analyzer-organization-sharing | enable-serial-console-access            
enable-snapshot-block-public-access      | enable-transit-gateway-route-table-propagation
enable-vgw-route-propagation             | enable-volume-io                        
enable-vpc-classic-link                  | enable-vpc-classic-link-dns-support     
export-client-vpn-client-certificate-revocation-list | export-client-vpn-client-configuration  
export-image                             | export-transit-gateway-routes           
export-verified-access-instance-client-configuration | get-allowed-images-settings             
get-associated-enclave-certificate-iam-roles | get-associated-ipv6-pool-cidrs          
get-aws-network-performance-data         | get-capacity-reservation-usage          
get-coip-pool-usage                      | get-console-output                      
get-console-screenshot                   | get-declarative-policies-report-summary 
get-default-credit-specification         | get-ebs-default-kms-key-id              
get-ebs-encryption-by-default            | get-flow-logs-integration-template      
get-groups-for-capacity-reservation      | get-host-reservation-purchase-preview   
get-image-block-public-access-state      | get-instance-metadata-defaults          
get-instance-tpm-ek-pub                  | get-instance-types-from-instance-requirements
get-instance-uefi-data                   | get-ipam-address-history                
get-ipam-discovered-accounts             | get-ipam-discovered-public-addresses    
get-ipam-discovered-resource-cidrs       | get-ipam-pool-allocations               
get-ipam-pool-cidrs                      | get-ipam-resource-cidrs                 
get-launch-template-data                 | get-managed-prefix-list-associations    
get-managed-prefix-list-entries          | get-network-insights-access-scope-analysis-findings
get-network-insights-access-scope-content | get-password-data                       
get-reserved-instances-exchange-quote    | get-security-groups-for-vpc             
get-serial-console-access-status         | get-snapshot-block-public-access-state  
get-spot-placement-scores                | get-subnet-cidr-reservations            
get-transit-gateway-attachment-propagations | get-transit-gateway-multicast-domain-associations
get-transit-gateway-policy-table-associations | get-transit-gateway-policy-table-entries
get-transit-gateway-prefix-list-references | get-transit-gateway-route-table-associations
get-transit-gateway-route-table-propagations | get-verified-access-endpoint-policy     
get-verified-access-endpoint-targets     | get-verified-access-group-policy        
get-vpn-connection-device-sample-configuration | get-vpn-connection-device-types         
get-vpn-tunnel-replacement-status        | import-client-vpn-client-certificate-revocation-list
import-image                             | import-key-pair                         
import-snapshot                          | list-images-in-recycle-bin              
list-snapshots-in-recycle-bin            | lock-snapshot                           
modify-address-attribute                 | modify-availability-zone-group          
modify-capacity-reservation              | modify-capacity-reservation-fleet       
modify-client-vpn-endpoint               | modify-default-credit-specification     
modify-ebs-default-kms-key-id            | modify-fleet                            
modify-fpga-image-attribute              | modify-hosts                            
modify-id-format                         | modify-identity-id-format               
modify-image-attribute                   | modify-instance-attribute               
modify-instance-capacity-reservation-attributes | modify-instance-cpu-options             
modify-instance-credit-specification     | modify-instance-event-start-time        
modify-instance-event-window             | modify-instance-maintenance-options     
modify-instance-metadata-defaults        | modify-instance-metadata-options        
modify-instance-network-performance-options | modify-instance-placement               
modify-ipam                              | modify-ipam-pool                        
modify-ipam-resource-cidr                | modify-ipam-resource-discovery          
modify-ipam-scope                        | modify-launch-template                  
modify-local-gateway-route               | modify-managed-prefix-list              
modify-network-interface-attribute       | modify-private-dns-name-options         
modify-reserved-instances                | modify-security-group-rules             
modify-snapshot-attribute                | modify-snapshot-tier                    
modify-spot-fleet-request                | modify-subnet-attribute                 
modify-traffic-mirror-filter-network-services | modify-traffic-mirror-filter-rule       
modify-traffic-mirror-session            | modify-transit-gateway                  
modify-transit-gateway-prefix-list-reference | modify-transit-gateway-vpc-attachment   
modify-verified-access-endpoint          | modify-verified-access-endpoint-policy  
modify-verified-access-group             | modify-verified-access-group-policy     
modify-verified-access-instance          | modify-verified-access-instance-logging-configuration
modify-verified-access-trust-provider    | modify-volume                           
modify-volume-attribute                  | modify-vpc-attribute                    
modify-vpc-block-public-access-exclusion | modify-vpc-block-public-access-options  
modify-vpc-endpoint                      | modify-vpc-endpoint-connection-notification
modify-vpc-endpoint-service-configuration | modify-vpc-endpoint-service-payer-responsibility
modify-vpc-endpoint-service-permissions  | modify-vpc-peering-connection-options   
modify-vpc-tenancy                       | modify-vpn-connection                   
modify-vpn-connection-options            | modify-vpn-tunnel-certificate           
modify-vpn-tunnel-options                | monitor-instances                       
move-address-to-vpc                      | move-byoip-cidr-to-ipam                 
move-capacity-reservation-instances      | provision-byoip-cidr                    
provision-ipam-byoasn                    | provision-ipam-pool-cidr                
provision-public-ipv4-pool-cidr          | purchase-capacity-block                 
purchase-capacity-block-extension        | purchase-host-reservation               
purchase-reserved-instances-offering     | purchase-scheduled-instances            
reboot-instances                         | register-image                          
register-instance-event-notification-attributes | register-transit-gateway-multicast-group-members
register-transit-gateway-multicast-group-sources | reject-capacity-reservation-billing-ownership
reject-transit-gateway-multicast-domain-associations | reject-transit-gateway-peering-attachment
reject-transit-gateway-vpc-attachment    | reject-vpc-endpoint-connections         
reject-vpc-peering-connection            | release-address                         
release-hosts                            | release-ipam-pool-allocation            
replace-iam-instance-profile-association | replace-image-criteria-in-allowed-images-settings
replace-network-acl-association          | replace-network-acl-entry               
replace-route                            | replace-route-table-association         
replace-transit-gateway-route            | replace-vpn-tunnel                      
report-instance-status                   | request-spot-fleet                      
request-spot-instances                   | reset-address-attribute                 
reset-ebs-default-kms-key-id             | reset-fpga-image-attribute              
reset-image-attribute                    | reset-instance-attribute                
reset-network-interface-attribute        | reset-snapshot-attribute                
restore-address-to-classic               | restore-image-from-recycle-bin          
restore-managed-prefix-list-version      | restore-snapshot-from-recycle-bin       
restore-snapshot-tier                    | revoke-client-vpn-ingress               
revoke-security-group-egress             | revoke-security-group-ingress           
run-instances                            | run-scheduled-instances                 
search-local-gateway-routes              | search-transit-gateway-multicast-groups 
search-transit-gateway-routes            | send-diagnostic-interrupt               
start-declarative-policies-report        | start-instances                         
start-network-insights-access-scope-analysis | start-network-insights-analysis         
start-vpc-endpoint-service-private-dns-verification | stop-instances                          
terminate-client-vpn-connections         | terminate-instances                     
unassign-ipv6-addresses                  | unassign-private-ip-addresses           
unassign-private-nat-gateway-address     | unlock-snapshot                         
unmonitor-instances                      | update-security-group-rule-descriptions-egress
update-security-group-rule-descriptions-ingress | withdraw-byoip-cidr                     
wait                                     | help                                    

admin@ip-10-1-13-223:~$ aws ec2 help
admin@ip-10-1-13-223:~$ aws ec2 describe-subnets
{
    "Subnets": [
        {
            "AvailabilityZoneId": "us-east-1-az1",
            "MapCustomerOwnedIpOnLaunch": false,
            "OwnerId": "000000000000",
            "AssignIpv6AddressOnCreation": false,
            "Ipv6CidrBlockAssociationSet": [],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-public"
                },
                {
                    "Key": "Tier",
                    "Value": "public"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ],
            "SubnetArn": "arn:aws:ec2:us-east-1:000000000000:subnet/subnet-52766ae7",
            "EnableDns64": false,
            "SubnetId": "subnet-52766ae7",
            "State": "available",
            "VpcId": "vpc-65b9487e",
            "CidrBlock": "10.57.1.0/24",
            "AvailableIpAddressCount": 251,
            "AvailabilityZone": "us-east-1a",
            "DefaultForAz": false,
            "MapPublicIpOnLaunch": false
        },
        {
            "AvailabilityZoneId": "us-east-1-az3",
            "MapCustomerOwnedIpOnLaunch": false,
            "OwnerId": "000000000000",
            "AssignIpv6AddressOnCreation": false,
            "Ipv6CidrBlockAssociationSet": [],
            "Tags": [],
            "SubnetArn": "arn:aws:ec2:us-east-1:000000000000:subnet/subnet-default-us-east-1-c",
{
    "Subnets": [
        {
            "AvailabilityZoneId": "us-east-1-az1",
            "MapCustomerOwnedIpOnLaunch": false,
            "OwnerId": "000000000000",
            "AssignIpv6AddressOnCreation": false,
            "Ipv6CidrBlockAssociationSet": [],
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-public"
                },
                {
                    "Key": "Tier",
                    "Value": "public"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ],
            "SubnetArn": "arn:aws:ec2:us-east-1:000000000000:subnet/subnet-52766ae7",
            "EnableDns64": false,
            "SubnetId": "subnet-52766ae7",
            "State": "available",
            "VpcId": "vpc-65b9487e",
            "CidrBlock": "10.57.1.0/24",
            "AvailableIpAddressCount": 251,
            "AvailabilityZone": "us-east-1a",
            "DefaultForAz": false,
            "MapPublicIpOnLaunch": false
        },
        {
            "AvailabilityZoneId": "us-east-1-az3",
            "MapCustomerOwnedIpOnLaunch": false,
            "OwnerId": "000000000000",
            "AssignIpv6AddressOnCreation": false,
            "Ipv6CidrBlockAssociationSet": [],
            "Tags": [],
            "SubnetArn": "arn:aws:ec2:us-east-1:000000000000:subnet/subnet-default-us-east-1-c",
            "EnableDns64": false,
            "SubnetId": "subnet-default-us-east-1-c",
            "State": "available",
            "VpcId": "vpc-default-us-east-1",
            "CidrBlock": "172.31.32.0/20",
            "AvailableIpAddressCount": 4091,
            "AvailabilityZone": "us-east-1c",
admin@ip-10-1-13-223:~$ # subnet-52766ae7
admin@ip-10-1-13-223:~$ aws ec2 associate-route-table help
admin@ip-10-1-13-223:~$ # aws ec2 associate-route-table --subnet-id subnet-52766ae7 --route-table-id 
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0" --gateway-id igw-8587ae75^C
admin@ip-10-1-13-223:~$ aws ec2 associate-route-table --subnet-id subnet-52766ae7 --route-table-id rtb-85ff6b1e
{
    "AssociationId": "rtbassoc-9b12837c",
    "AssociationState": {
        "State": "associated"
    }
}
admin@ip-10-1-13-223:~$ ./agent/check.sh 
NOadmin@ip-10-1-13-223:~$ bash -x ./agent/check.sh 
+ export AWS_ACCESS_KEY_ID=test
+ AWS_ACCESS_KEY_ID=test
+ export AWS_SECRET_ACCESS_KEY=test
+ AWS_SECRET_ACCESS_KEY=test
+ export AWS_DEFAULT_REGION=us-east-1
+ AWS_DEFAULT_REGION=us-east-1
+ export AWS_EC2_METADATA_DISABLED=true
+ AWS_EC2_METADATA_DISABLED=true
+ ENDPOINT=http://127.0.0.1:4566
+ IDS=/home/admin/agent/helsinki.ids
+ [[ ! -r /home/admin/agent/helsinki.ids ]]
+ . /home/admin/agent/helsinki.ids
++ VPC=vpc-65b9487e
++ IGW=igw-8587ae75
++ RTB=rtb-85ff6b1e
+ [[ -z vpc-65b9487e ]]
+ [[ -z igw-8587ae75 ]]
+ [[ -z rtb-85ff6b1e ]]
++ aws ec2 --endpoint-url http://127.0.0.1:4566 describe-internet-gateways --internet-gateway-ids igw-8587ae75 --query 'InternetGateways[0].Attachments[0].VpcId' --output text
+ attached=None
+ [[ None != \v\p\c\-\6\5\b\9\4\8\7\e ]]
+ echo -n NO
NO+ exit 0
admin@ip-10-1-13-223:~$ aws ec2 associate-route-table help
admin@ip-10-1-13-223:~$ aws ec2 describe-internet-gateways --internet-gateway-ids igw-8587ae75
{
    "InternetGateways": [
        {
            "Attachments": [],
            "InternetGatewayId": "igw-8587ae75",
            "OwnerId": "000000000000",
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-igw"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ]
        }
    ]
}
admin@ip-10-1-13-223:~$ aws ec2 help
admin@ip-10-1-13-223:~$ aws ec2 attach-internet-gateway --internet-gateway-ids igw-8587ae75 --vpc-id vpc-65b9487e

usage: aws [options] <command> <subcommand> [<subcommand> ...] [parameters]
To see help text, you can run:

  aws help
  aws <command> help
  aws <command> <subcommand> help

aws: error: the following arguments are required: --internet-gateway-id

admin@ip-10-1-13-223:~$ aws ec2 attach-internet-gateway --internet-gateway-id igw-8587ae75 --vpc-id vpc-65b9487e
admin@ip-10-1-13-223:~$ aws ec2 describe-internet-gateways --internet-gateway-ids igw-8587ae75
{
    "InternetGateways": [
        {
            "Attachments": [
                {
                    "State": "available",
                    "VpcId": "vpc-65b9487e"
                }
            ],
            "InternetGatewayId": "igw-8587ae75",
            "OwnerId": "000000000000",
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-igw"
                },
                {
                    "Key": "Scenario",
                    "Value": "helsinki"
                }
            ]
        }
    ]
}
admin@ip-10-1-13-223:~$ bash -x ./agent/check.sh 
+ export AWS_ACCESS_KEY_ID=test
+ AWS_ACCESS_KEY_ID=test
+ export AWS_SECRET_ACCESS_KEY=test
+ AWS_SECRET_ACCESS_KEY=test
+ export AWS_DEFAULT_REGION=us-east-1
+ AWS_DEFAULT_REGION=us-east-1
+ export AWS_EC2_METADATA_DISABLED=true
+ AWS_EC2_METADATA_DISABLED=true
+ ENDPOINT=http://127.0.0.1:4566
+ IDS=/home/admin/agent/helsinki.ids
+ [[ ! -r /home/admin/agent/helsinki.ids ]]
+ . /home/admin/agent/helsinki.ids
++ VPC=vpc-65b9487e
++ IGW=igw-8587ae75
++ RTB=rtb-85ff6b1e
+ [[ -z vpc-65b9487e ]]
+ [[ -z igw-8587ae75 ]]
+ [[ -z rtb-85ff6b1e ]]
++ aws ec2 --endpoint-url http://127.0.0.1:4566 describe-internet-gateways --internet-gateway-ids igw-8587ae75 --query 'InternetGateways[0].Attachments[0].VpcId' --output text
+ attached=vpc-65b9487e
+ [[ vpc-65b9487e != \v\p\c\-\6\5\b\9\4\8\7\e ]]
++ aws ec2 --endpoint-url http://127.0.0.1:4566 describe-route-tables --route-table-ids rtb-85ff6b1e --query 'RouteTables[0].Routes[?DestinationCidrBlock=='\''0.0.0.0/0'\''].GatewayId | [0]' --output text
+ gw=igw-8587ae75
+ [[ igw-8587ae75 == \i\g\w\-\8\5\8\7\a\e\7\5 ]]
+ echo -n OK
OK+ exit 0
admin@ip-10-1-13-223:~$ bash ./agent/check.sh 
OKadmin@ip-10-1-13-223:~$ 
```

---

<p style="text-align: center; margin: 24px 0 24px 0;"><a href="mailto:reply@hatedabamboo.me?subject=Reply%20to%3A%20Advent%20of%20Sysadmin%202026">Reply to this post ✉️</a></p>
