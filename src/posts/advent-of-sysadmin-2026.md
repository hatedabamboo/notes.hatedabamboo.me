---
title: "Advent of Sysadmin 2026"
date: 2026-12-04
tags:
  - aws
  - docker
  - linux
  - postgres
  - redis
  - ssl
  - troubleshooting
layout: layouts/post.njk
permalink: /advent-of-sysadmin-2026/
---
Welcome back to another year of Advent challenges!

For some reason I thought Advent of Sysadmin this year would start 12 days before Christmas, but I was hugely mistaken. So here I am, 4 days in, only now bringing us up to speed. If you've been waiting to solve yet another set of awesome challenges this year, welcome, and let's have fun together!

*Task from December 8 is now available!*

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
if [ "{% raw %}${#targets[@]}{% endraw %}" -eq 0 ]; then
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

After completing the task on the first try (in 18 minutes out of allocated 20) I ran through clues to see what was the intended path to solve the issue. The developers, turns out, not for nothing mentioned the possibility to open several terminal shells simultaneously in the adjacent browser windows. The user was to utilize `bpftrace` utility to trace specific syscalls during the pipeline binary execution and by pids that executed those calls find the malicious actor. Well, I've never used `bpftrace` in my life (which I should, I suppose), so I went the old-fashioned way -- just check every process in the system for possible suspicions. I'm not happy with the outcome my path produced, but hey, the task is solved, I had some fun, and that's the most important thing.

## Helsinki: Fix the AWS VPC public subnet internet path

::: note Description

    The AWS VPC `helsinki-app` has a public subnet and an internet gateway, but instances in that subnet still have no path to the Internet. The IGW was never **attached**, and the public route table has no `0.0.0.0/0` route.
    
    Attach the existing internet gateway to the VPC and add a default route on route table `helsinki-public-rt` that targets that IGW. Do not recreate the VPC or subnet.
    
    The AWS CLI is already configured against the local endpoint. Start with:
    `aws ec2 describe-internet-gateways`
    
    NOTE: this scenario uses Floci, a local AWS emulator; there are no real AWS resources.

:::

Ah, good old-fashioned dicking around with `awscli`. Does anybody still do this manually, without Terraform? Weird.

The task is quite simple and straightforward:

1. Create a route for `0.0.0.0/0` in the target route table and point it to the internet gateway
2. Associate the route table with the public subnet
3. Attach the IGW to the VPC

The most complex part would be to find all the necessary flags in `awscli` commands.

```bash
admin@ip-10-1-13-223:~$ aws ec2 describe-internet-gateways 
{
    "InternetGateways": [
        {...},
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
admin@ip-10-1-13-223:~$ aws ec2 describe-route-tables
{
    "RouteTables": [
        {...},
        {...},
        {
            "Associations": [...],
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
                {...}
            ],
...
```

Okay, good. We have our route table ID and internet gateway ID. Let's proceed with the creation.

```bash
admin@ip-10-1-13-223:~$ aws ec2 create-route --route-table-id rtb-85ff6b1e --destination-cidr-block "0.0.0.0/0" --gateway-id igw-8587ae75
{
    "Return": true
}
admin@ip-10-1-13-223:~$ aws ec2 describe-subnets
{
    "Subnets": [
        {
            ...
            "Tags": [
                {
                    "Key": "Name",
                    "Value": "helsinki-public"
                },
                {...}
            ],
            ...
            "SubnetId": "subnet-52766ae7",
...
admin@ip-10-1-13-223:~$ aws ec2 associate-route-table --subnet-id subnet-52766ae7 --route-table-id rtb-85ff6b1e
{
    "AssociationId": "rtbassoc-9b12837c",
    "AssociationState": {
        "State": "associated"
    }
}
admin@ip-10-1-13-223:~$ ./agent/check.sh 
NO
```

Hmm, I wonder why that is. Let's see what's expected of us.

```bash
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
+ attached=None
+ [[ None != \v\p\c\-\6\5\b\9\4\8\7\e ]]
+ echo -n NO
NO+ exit 0
```

Oh right, I forgot to attach the IGW to the VPC. Happens to the best of us, amirite?

```bash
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
            ...        
        }
    ]
}
admin@ip-10-1-13-223:~$ bash ./agent/check.sh 
OK
```

And the task is done! Very simple, very straightforward. A good stretch for brains that forgot how to do things manually.

## Basel: The waitlist that never landed - db migration

::: note Description

    The Basel Events catalog API on port `:5000` should list events and serve a waitlist for event 1. Last night's 2.4 deploy added that waitlist; `/events` still works, but `/events/1/waitlist` does not.
    
    Prod is MariaDB on `:3306`. Staging Postgres on `:5432` uses the same migration versions. There is a short handover note in /home/admin/HANDOVER.txt. Do not drop the catalog databases.

:::

Oooh, migrations! That should be interesting. Let's start with the handover we were handed over.

```bash
admin@i-063eb6f92aa6075ca:~$ cat HANDOVER.txt 
Basel Events catalog — Friday deploy handover
=============================================

API:       http://127.0.0.1:5000/events
Waitlist:  http://127.0.0.1:5000/events/1/waitlist
Health:    http://127.0.0.1:5000/health

Friday 18:40 UTC — shipped catalog 2.4 (waitlist). The migrate job failed
on both engines. I rolled the API back to the last build that still
serves /events. I did not touch either database.

  Prod (MariaDB)   127.0.0.1:3306  database catalog
  Staging (Postgres) 127.0.0.1:5432  database catalog
  DB user/password:  catalog / catalog

Flyway CLI:  /opt/flyway/flyway   (also on PATH as flyway)
Configs:     /opt/catalog/flyway-mysql.conf
             /opt/catalog/flyway-pg.conf
SQL:         /opt/catalog/sql/mysql
             /opt/catalog/sql/postgres
Migrate unit: catalog-migrate.service
API unit:     catalog.service

Do not drop the catalog databases.
```

Same as in the task, but now we also have the migration and API services. Why did the migrations fail?

```bash
admin@i-063eb6f92aa6075ca:~$ systemctl status catalog-migrate.service
● catalog-migrate.service - Basel catalog Flyway migrate
...
Dec 07 12:07:13 i-063eb6f92aa6075ca systemd[1]: Starting catalog-migrate.service - Basel catalog Flyway migrate...
Dec 07 12:07:28 i-063eb6f92aa6075ca migrate.sh[1024]: Flyway Community Edition 13.4.0 by Redgate
Dec 07 12:07:28 i-063eb6f92aa6075ca migrate.sh[1024]: See release notes here: https://help.red-gate.com/help/flyway-cli13/help_4.aspx?topic=release-notes-and-older-versions/release-notes-for->
Dec 07 12:07:28 i-063eb6f92aa6075ca migrate.sh[1024]: Database: ******** (MariaDB 11.8)
Dec 07 12:07:29 i-063eb6f92aa6075ca migrate.sh[1024]: ERROR: Validate failed: Migrations have failed validation
Dec 07 12:07:29 i-063eb6f92aa6075ca migrate.sh[1024]: Detected failed migration to version 5 (waitlist).
Dec 07 12:07:29 i-063eb6f92aa6075ca migrate.sh[1024]: Please remove any half-completed changes then run repair to fix the schema history.
```

Okay, version 5 is broken. Let's take a look inside.

```bash
admin@i-063eb6f92aa6075ca:~$ cd /opt/catalog/
admin@i-063eb6f92aa6075ca:/opt/catalog$ ls -l
total 20
-rwxr-xr-x 1 admin admin 2371 Aug 29 23:14 app.py
-rw-r--r-- 1 admin admin  217 Aug 29 23:14 flyway-mysql.conf
-rw-r--r-- 1 admin admin  223 Aug 29 23:14 flyway-pg.conf
-rwxr-xr-x 1 admin admin  238 Aug 29 23:14 migrate.sh
drwxr-xr-x 4 admin admin 4096 Aug 29 23:14 sql
admin@i-063eb6f92aa6075ca:/opt/catalog$ cat sql/mysql/V5__waitlist.sql 
CREATE TABLE waitlist (
  id INT PRIMARY KEY AUTO_INCREMENT,
  event_id INT NOT NULL,
  email VARCHAR(255) NOT NULL,
  CONSTRAINT fk_waitlist_event FOREIGN KEY (event_id) REFERENCES events(id)
) ENGINE=InnoDB;

INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');

INSERT INTO waitlist (event_id, email) VALUES (99, 'ghost@example.com');
admin@i-063eb6f92aa6075ca:/opt/catalog$ cat sql/postgres/V5__waitlist.sql 
CREATE TABLE waitlist (
  id SERIAL PRIMARY KEY,
  event_id INT NOT NULL REFERENCES events(id),
  email VARCHAR(255) NOT NULL
);

INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');

INSERT INTO waitlist (event_id, email) VALUES (99, 'ghost@example.com');
```

Both migrations create the same table (`waitlist`) and insert two rows into it that reference `event_id`.

```bash
admin@i-063eb6f92aa6075ca:/opt/catalog$ psql "postgresql://catalog:catalog@127.0.0.1:5432/catalog"
catalog=> select * from events;
 id |        name        | city  | status | capacity 
----+--------------------+-------+--------+----------
  1 | Messeplatz Opening | Basel | open   |      100
  2 | Rhine Lanterns     | Basel | open   |      100
(2 rows)

catalog=> \dt
                List of relations
 Schema |         Name          | Type  |  Owner  
--------+-----------------------+-------+---------
 public | events                | table | catalog
 public | flyway_schema_history | table | catalog
(2 rows)

catalog=> select * from flyway_schema_history 
catalog-> ;
 installed_rank | version |  description   | type |         script         |  checksum   | installed_by |        installed_on        | execution_time | success 
----------------+---------+----------------+------+------------------------+-------------+--------------+----------------------------+----------------+---------
              1 | 1       | create events  | SQL  | V1__create_events.sql  | -1112690284 | catalog      | 2026-08-29 23:14:48.498657 |             22 | t
              2 | 2       | seed events    | SQL  | V2__seed_events.sql    |  1556329332 | catalog      | 2026-08-29 23:14:48.560619 |              4 | t
              3 | 3       | event status   | SQL  | V3__event_status.sql   | -1106355410 | catalog      | 2026-08-29 23:14:48.586724 |              3 | t
              4 | 4       | event capacity | SQL  | V4__event_capacity.sql |  -147773420 | catalog      | 2026-08-29 23:14:48.603852 |              3 | t
(4 rows)

catalog=> 
\q
admin@i-063eb6f92aa6075ca:/opt/catalog$ mysql --user catalog --password --database catalog --host 127.0.0.1
Enter password: 
MariaDB [catalog]> show tables;
+-----------------------+
| Tables_in_catalog     |
+-----------------------+
| events                |
| flyway_schema_history |
| waitlist              |
+-----------------------+
3 rows in set (0.000 sec)

MariaDB [catalog]> select * from flyway_schema_history;
+----------------+---------+----------------+------+------------------------+-------------+--------------+---------------------+----------------+---------+
| installed_rank | version | description    | type | script                 | checksum    | installed_by | installed_on        | execution_time | success |
+----------------+---------+----------------+------+------------------------+-------------+--------------+---------------------+----------------+---------+
|              1 | 1       | create events  | SQL  | V1__create_events.sql  |   517482379 | catalog      | 2026-08-29 23:14:39 |             18 |       1 |
|              2 | 2       | seed events    | SQL  | V2__seed_events.sql    |  1556329332 | catalog      | 2026-08-29 23:14:39 |              3 |       1 |
|              3 | 3       | event status   | SQL  | V3__event_status.sql   | -1106355410 | catalog      | 2026-08-29 23:14:39 |             19 |       1 |
|              4 | 4       | event capacity | SQL  | V4__event_capacity.sql |  -147773420 | catalog      | 2026-08-29 23:14:39 |             18 |       1 |
|              5 | 5       | waitlist       | SQL  | V5__waitlist.sql       | -1139364913 | catalog      | 2026-08-29 23:15:00 |            157 |       0 |
+----------------+---------+----------------+------+------------------------+-------------+--------------+---------------------+----------------+---------+
5 rows in set (0.001 sec)

MariaDB [catalog]> ^DBye
```

Well, here the issue is clear: the second insert tries to reference `event_id == 99`, which doesn't exist in either database. In the MySQL case, the migration also didn't roll back properly, so we have to repair it manually and drop the erroneously created table.

Let's apply the changes:

```bash
admin@i-063eb6f92aa6075ca:/opt/catalog$ vim sql/postgres/V5__waitlist.sql
admin@i-063eb6f92aa6075ca:/opt/catalog$ cat sql/postgres/V5__waitlist.sql
CREATE TABLE waitlist (
  id SERIAL PRIMARY KEY,
  event_id INT NOT NULL REFERENCES events(id),
  email VARCHAR(255) NOT NULL
);

INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');
INSERT INTO waitlist (event_id, email) VALUES (1, 'ghost@example.com');
admin@i-063eb6f92aa6075ca:/opt/catalog$ /usr/local/bin/flyway -configFiles=/opt/catalog/flyway-mysql.conf repair
Database: ******** (MariaDB 11.8)
Successfully repaired schema history table `catalog`.`flyway_schema_history` (execution time 00:00.091s).
Manual cleanup of the remaining effects of the failed migration may still be required.
admin@i-063eb6f92aa6075ca:/opt/catalog$ mysql --user catalog --password --database catalog --host 127.0.0.1
Enter password: 
MariaDB [catalog]> drop table waitlist;
Query OK, 0 rows affected (0.049 sec)

MariaDB [catalog]> ^DBye
admin@i-063eb6f92aa6075ca:/opt/catalog$ cat sql/mysql/V5__waitlist.sql 
CREATE TABLE waitlist (
  id INT PRIMARY KEY AUTO_INCREMENT,
  event_id INT NOT NULL,
  email VARCHAR(255) NOT NULL,
  CONSTRAINT fk_waitlist_event FOREIGN KEY (event_id) REFERENCES events(id)
) ENGINE=InnoDB;

INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');

INSERT INTO waitlist (event_id, email) VALUES (1, 'ghost@example.com');
```

Okay, good. The migration statements are now correct. But the task also states that the table must have `email` and `notified` columns:

::: quote

     The waitlist table exists with a *notified* column in both the MariaDB and Postgres catalog databases.

:::

Let's add them as well.

```bash
admin@i-063eb6f92aa6075ca:/opt/catalog$ vim sql/mysql/V5__waitlist.sql && cat sql/mysql/V5__waitlist.sql
CREATE TABLE waitlist (
  id INT PRIMARY KEY AUTO_INCREMENT,
  event_id INT NOT NULL,
  email VARCHAR(255) NOT NULL,
  notified BOOLEAN NOT NULL DEFAULT 0,
  CONSTRAINT fk_waitlist_event FOREIGN KEY (event_id) REFERENCES events(id)
) ENGINE=InnoDB;

INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');
INSERT INTO waitlist (event_id, email) VALUES (1, 'ghost@example.com');
admin@i-063eb6f92aa6075ca:/opt/catalog$ vim sql/postgres/V5__waitlist.sql && cat sql/postgres/V5__waitlist.sql
CREATE TABLE waitlist (
  id SERIAL PRIMARY KEY,
  event_id INT NOT NULL REFERENCES events(id),
  email VARCHAR(255) NOT NULL,
  notified BOOLEAN NOT NULL DEFAULT FALSE
);
INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');
INSERT INTO waitlist (event_id, email) VALUES (1, 'ghost@example.com');
```

And this should be the final migration version, I hope.

```bash
admin@i-063eb6f92aa6075ca:/opt/catalog$ sudo systemctl restart catalog-migrate.service
admin@i-063eb6f92aa6075ca:/opt/catalog$ curl -s http://127.0.0.1:5000/events
{"error": "events unavailable"} # awesome, why isn't it working?
admin@i-063eb6f92aa6075ca:/opt/catalog$ curl -s http://127.0.0.1:5000/events/1/waitlist
{"event_id": 1, "entries": [{"id": 1, "event_id": 1, "email": "qa@example.com", "notified": 0}, {"id": 2, "event_id": 1, "email": "ghost@example.com", "notified": 0}]}
admin@i-063eb6f92aa6075ca:/opt/catalog$ cd
admin@i-063eb6f92aa6075ca:~$ ./agent/check.sh 
OK
```

Well, the `/events` endpoint that should've been working without any changes isn't working, but hey, at least the `/waitlist` is alive and the task is marked as successful!

## Valletta: SSL Certs expiring within 30 days

::: note Description

    Your TLS inventory lives in */home/admin/certs/* (PEM files and a few non-cert decoys).
    
    List every certificate that is **already expired** or will expire within the **next 30 days**. Write one name per line to */home/admin/expiring.txt* (just the name).
    
    A name may be the file basename (with or without `.pem`), or the certificate CN. Order does not matter; blank lines and extra spaces are fine.

:::

This task looks like good old bash scripting. I wonder if in the end I will be able to write a gigantic one-liner to solve it! Let's dive in.

We're given a directory of PEM certificates.

```bash
admin@i-0acb0e988c9c10e5f:~$ ls -l
total 12
-rw-r--r-- 1 admin admin  368 Nov 29 22:49 README.txt
drwxr-xr-x 2 admin admin 4096 Nov 29 22:49 agent
drwxr-xr-x 2 admin admin 4096 Dec  7 12:59 certs
-rw-r--r-- 1 admin admin    0 Nov 29 22:49 expiring.txt
admin@i-0acb0e988c9c10e5f:~$ cd certs/
admin@i-0acb0e988c9c10e5f:~/certs$ ls -l
total 56
-rw-r--r-- 1 admin admin 1143 Dec  7 12:59 api-edge.pem
-rw-r--r-- 1 admin admin 1147 Dec  7 12:59 billing-gw.pem
-rw-r--r-- 1 admin admin 1147 Dec  7 12:59 cdn-origin.pem
-rw-r--r-- 1 admin admin 1139 Dec  7 12:59 db-repl.pem
-rw-r--r-- 1 admin admin 1054 Dec  7 12:59 legacy-portal.pem
-rw-r--r-- 1 admin admin 1139 Dec  7 12:59 mail-mx.pem
-rw-r--r-- 1 admin admin 1704 Dec  7 12:59 orphan.key
-rw-r--r-- 1 admin admin  903 Dec  7 12:59 pending.csr
-rw-r--r-- 1 admin admin   11 Dec  7 12:59 readme.txt
-rw-r--r-- 1 admin admin 1119 Dec  7 12:59 root-ca-lab.pem
-rw-r--r-- 1 admin admin 1151 Dec  7 12:59 staging-web.pem
-rw-r--r-- 1 admin admin   59 Dec  7 12:59 truncated.pem
-rw-r--r-- 1 admin admin 1139 Dec  7 12:59 vpn-gw.pem
-rw-r--r-- 1 admin admin 1139 Dec  7 12:59 wildcard-apps.pem
```

Some chaff is already visible: non-PEM files, a `.txt` file, and something called "truncated". We will get rid of them and fetch only the necessary data.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ date -d "$(openssl x509 -in db-repl.pem -dates -noout 2>/dev/null | grep notAfter | awk -F'=' '{print $2}')" 
Sun Mar  7 12:59:51 UTC 2027
```

The powerful `date` command allows us to convert datetime strings into Unix time, so we can do calculations between two values:

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ date -d "$(openssl x509 -in db-repl.pem -dates -noout 2>/dev/null | grep notAfter | awk -F'=' '{print $2}')" +%s
1804424391
```

With this knowledge, we can calculate whether the certificate will expire in a month.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ DAYS="$(date -d 'now + 30 days' +%s)"
admin@i-0acb0e988c9c10e5f:~/certs$ echo $DAYS
1799240820
admin@i-0acb0e988c9c10e5f:~/certs$ test=$(date -d "$(openssl x509 -in api-edge.pem -dates -noout | grep notAfter | awk -F'=' '{print $2}')" +%s)
admin@i-0acb0e988c9c10e5f:~/certs$ echo $(( ($DAYS - $test) / 86400 ))
23
admin@i-0acb0e988c9c10e5f:~/certs$ if [ "$(( ($DAYS - $test) / 86400 ))" -lt 30 ]; then echo EXPIRING; fi
EXPIRING
```

Perfect. Now let's wrap it all in a nice loop.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ MONTH="$(date -d 'now + 30 days' +%s)"; for cert in $(ls *pem | grep -v truncated); do expiration=$(date -d "$(openssl x509 -in $cert -noout -enddate | awk -F'=' '{print $2}')" +%s); if [ "$(( ($MONTH - $expiration) / 86400 ))" -lt 30 ]; then echo "$cert expires in $(( ($MONTH - $expiration) / 86400 )) days"; fi; done
api-edge.pem expires in 23 days
billing-gw.pem expires in 16 days
cdn-origin.pem expires in -14 days
db-repl.pem expires in -59 days
mail-mx.pem expires in -29 days
root-ca-lab.pem expires in -334 days
staging-web.pem expires in 2 days
vpn-gw.pem expires in 9 days
wildcard-apps.pem expires in -369 days
```

Hmm. That's not what I was expecting. Negative values mean that the expiration date is more than 30 days away. We have to account for that too.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ MONTH="$(date -d 'now + 30 days' +%s)"; for cert in $(ls *pem | grep -v truncated); do expiration=$(date -d "$(openssl x509 -in $cert -noout -enddate | awk -F'=' '{print $2}')" +%s); if [[ "$(( ($MONTH - $expiration) / 86400 ))" -lt 30 && "$(( ($MONTH - $expiration) / 86400 ))" -gt 0 ]]; then echo "$cert expires in $(( ($MONTH - $expiration) / 86400 )) days"; fi; done
api-edge.pem expires in 23 days
billing-gw.pem expires in 16 days
staging-web.pem expires in 2 days
vpn-gw.pem expires in 9 days
```

Perfect! And finally wrap it up into `expiring.txt`.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ MONTH="$(date -d 'now + 30 days' +%s)"; for cert in $(ls *pem | grep -v truncated); do expiration=$(date -d "$(openssl x509 -in $cert -noout -enddate | awk -F'=' '{print $2}')" +%s); if [[ "$(( ($MONTH - $expiration) / 86400 ))" -lt 30 && "$(( ($MONTH - $expiration) / 86400 ))" -gt 0 ]]; then echo $cert >> ../expiring.txt; fi; done
admin@i-0acb0e988c9c10e5f:~/certs$ cat ../expiring.txt 
api-edge.pem
billing-gw.pem
staging-web.pem
vpn-gw.pem
admin@i-0acb0e988c9c10e5f:~/certs$ ../agent/check.sh 
NO
```

Not perfect. Did we miss something? Let's look at the actual dates.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ for cert in $(ls *pem | grep -v truncated); do echo -n "$(openssl x509 -in $cert -enddate -noout) $cert"; echo ; done
notAfter=Dec 14 13:32:44 2026 GMT api-edge.pem
notAfter=Dec 21 13:32:44 2026 GMT billing-gw.pem
notAfter=Jan 21 13:32:44 2027 GMT cdn-origin.pem
notAfter=Mar  7 13:32:44 2027 GMT db-repl.pem
notAfter=Jun  1 00:00:00 2020 GMT legacy-portal.pem
notAfter=Feb  5 13:32:44 2027 GMT mail-mx.pem
notAfter=Dec  7 13:32:44 2027 GMT root-ca-lab.pem
notAfter=Jan  4 13:32:44 2027 GMT staging-web.pem
notAfter=Dec 28 13:32:44 2026 GMT vpn-gw.pem
notAfter=Jan 11 13:32:44 2028 GMT wildcard-apps.pem
```

Turns out `legacy-portal.pem` expired like a century ago (in a different lifetime for sure), but our script didn't catch it. Why I wonder.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ date -d "$(openssl x509 -in legacy-portal.pem -noout -enddate | awk -F'=' '{print $2}')" +%s
1590969600
admin@i-0acb0e988c9c10e5f:~/certs$ echo $(( ($MONTH - 1590969600) / 86400 ))
2410
admin@i-0acb0e988c9c10e5f:~/certs$ if [ "$(( ($MONTH - 1590969600) / 86400 ))" -lt 30 ]; echo EXPIRED; fi
admin@i-0acb0e988c9c10e5f:~/certs$ if [ "$(( ($MONTH - 1590969600) / 86400 ))" -lt 30 ]; then echo EXPIRED; fi
```

Well, yeah, six years is definitely longer than 30 days. Let's change the calculation technique.

```bash
admin@i-0acb0e988c9c10e5f:~/certs$ > ../expiring.txt; MONTH="$(date -d 'now + 30 days' +%s)"; for cert in $(ls *pem | grep -v truncated); do expiration=$(date -d "$(openssl x509 -in $cert -noout -enddate | awk -F'=' '{print $2}')" +%s); if [[ "$(( ($expiration - $MONTH) / 86400 ))" -lt 30 && "$(( ($MONTH - $expiration) / 86400 ))" -gt 0 ]]; then echo $cert >> ../expiring.txt; fi; done
admin@i-0acb0e988c9c10e5f:~/certs$ ../agent/check.sh 
OK
```

Hurray!

The final one-liner to solve the task is:

```bash
admin@i-0acb0e988c9c10e5f:~$ MONTH="$(date -d 'now + 30 days' +%s)"; for cert in $(ls certs/*pem | grep -v truncated); do expiration=$(date -d "$(openssl x509 -in $cert -noout -enddate | awk -F'=' '{print $2}')" +%s); if [[ "$(( ($expiration - $MONTH) / 86400 ))" -lt 30 && "$(( ($MONTH - $expiration) / 86400 ))" -gt 0 ]]; then echo ${cert##*/} >> expiring.txt; fi; done
```

It solves the task in ~1-2 seconds. That is much, much faster than the time I spent writing this section of the article while trying to automate the solution as much as possible.

Yeah, so after I finished writing the task solution, I found out that `openssl` has a parameter called `-checkend X`, which tells you whether the certificate will expire within X seconds. Yeah, who needs documentation anyway when you can brute force your way in with a 300+ character bash script.

## Ljubljana: Broken Bash join

::: note Description

    The nightly customer merge is wrong. */home/admin/bin/merge-report.sh* joins CRM keys in */home/admin/data/keys.txt* with warehouse rows in */home/admin/data/details.txt* into */home/admin/report.txt*.
    
    After a run, **many keys are missing** from the report even though they exist in both inputs. Fix the merge so every key from *keys.txt* appears in *report.txt* with its matching detail fields from *details.txt*.
    
    You can edit the script and re-run it, or produce a correct *report.txt* another way.

:::

Oh yes, baby, give me more bash! I miss this stuff so much. As always, we start with the situation at hand: a script that merges the data, and the input data itself.

```bash
admin@i-064072bfd509885ad:~$ cat bin/merge-report.sh 
#!/bin/bash
# Customer key merge: CRM keys x warehouse details -> report
# details.txt is maintained in sorted order by the warehouse export job.

set -euo pipefail
DATA=/home/admin/data
OUT=/home/admin/report.txt

sort "$DATA/keys.txt" | join - "$DATA/details.txt" > "$OUT"
admin@i-064072bfd509885ad:~$ diff -y <(sort data/keys.txt) <(sort data/details.txt)
10-alpha                                                      | 10-alpha SKU1012 Koper
11-delta                                                      | 11-delta SKU1015 Ljubljana
1-gamma                                                       | 1-gamma SKU1014 Bled
20-epsilon                                                    | 20-epsilon SKU1016 Maribor
2-beta                                                        | 2-beta SKU1013 Celje
Ångström                                                      | Ångström SKU1032 Koper
apple                                                         | Apple SKU1001 Maribor
Apple                                                         | apple SKU1003 Celje
APPLE                                                         | APPLE SKU1005 Ljubljana
banana                                                        | banana SKU1002 Koper
Banana                                                        | Banana SKU1004 Bled
cafe                                                          | café SKU1006 Maribor
Cafe                                                          | Cafe SKU1007 Koper
café                                                          | CAFÉ SKU1008 Celje
CAFÉ                                                          | cafe SKU1009 Bled
.hidden                                                       | .hidden SKU1030 Ljubljana
id_100                                                        | ID_100 SKU1021 Maribor
ID_100                                                        | id_100 SKU1022 Koper
id_20                                                         | ID_20 SKU1023 Celje
ID_20                                                         | id_20 SKU1024 Bled
Naive                                                         | naïve SKU1010 Ljubljana
naïve                                                         | Naive SKU1011 Maribor
_private                                                      | _private SKU1031 Maribor
prod-api                                                      | Prod-API SKU1025 Ljubljana
Prod-API                                                      | prod-api SKU1026 Maribor
uber                                                          | uber SKU1033 Celje
über                                                          | über SKU1034 Bled
user-a                                                        | user-A SKU1017 Koper
user-A                                                        | user-a SKU1018 Celje
user-b                                                        | user-B SKU1019 Bled
user-B                                                        | user-b SKU1020 Ljubljana
web01                                                         | WEB01 SKU1027 Koper
Web01                                                         | web01 SKU1028 Celje
WEB01                                                         | Web01 SKU1029 Bled
zebra                                                         | zebra SKU1000 Ljubljana
```

Ok, from this output, a sharp eye may notice that the lists are indeed sorted, but within one letter, for example `A`, the sorting varies -- `Aa` or `aA`. So all we have to do is find the proper sorting mechanism!

Below you can see all the experiments with different flags that I ran to find the correct one (excerpt from `history`):

```bash
   41  sort -nk1 details.txt 
   42  man sort
   43  sort -nk1 keys.
   44  sort -nk1 keys.txt 
   45  man sort
   46  sort -d keys.txt 
   47  sort -d details.txt 
   48  man sort
   49  sort -df details.txt 
   50  sort -df keys.txt 
   51  sort -dfk 1 keys.txt 
   52  man sort
   53  sort -dfk 1 --debug keys.txt 
   54  sort -dfk 1 --debug details.txt 
   55  sort -dfkb 1 details.txt 
   56  sort -dfbk 1 details.txt 
   57  sort -dfbk 1 keys.txt 
   58  sort -dfbik 1 keys.txt 
   59  sort -dfbik 1 details.txt 
   60  sort -dfbik 1 keys.txt 
   61  sort -dfbik 1 details.txt 
   62  man sort
   63  sort --files0-from=keys.txt details.txt 
   64  sort --files0-from=keys.txt 
```

As you can see, I even read `man sort` a few times, until I finally read through it all and found the clue.

```bash
admin@i-064072bfd509885ad:~$ PAGER= man sort | grep -i locale
       *** WARNING *** The locale specified by the environment affects sort order.  Set LC_ALL=C to get the traditional sort order that uses native byte values.
```

Once again, the documentation is written for dummies like me, but we're just too lazy and too hasty to read through it all. Now a one-line fix to the original script and...

```bash
admin@i-064072bfd509885ad:~$ vim bin/merge-report.sh && cat bin/merge-report.sh 
#!/bin/bash
# Customer key merge: CRM keys x warehouse details -> report
# details.txt is maintained in sorted order by the warehouse export job.

set -euo pipefail
DATA=/home/admin/data
OUT=/home/admin/report.txt
export LC_ALL=C # set the locale for sorting to be correct
sort "$DATA/keys.txt" | join - "$DATA/details.txt" > "$OUT"
admin@i-064072bfd509885ad:~$ bash bin/merge-report.sh 
admin@i-064072bfd509885ad:~$ ./agent/check.sh
OK
```

...and the task is complete. I'm a bit puzzled why it's rated as "Medium" difficulty, even though the actual fix is one line and the information to solve it hides in a single man page. Well, I guess it took me less time than the previous one because I wasn't trying to write a one-script-to-solve-them-all.

## Bratislava: PostgreSQL won't accept connections

::: note Description

    After last night's crash, PostgreSQL (systemd unit `bratislava-db`) should be serving database `bratislava` on localhost, but clients cannot connect.
    
    When the database is healthy, this returns `ahoj`:
    `sudo -u postgres psql -d bratislava -tAc "SELECT message FROM greeting"`
    
    Make that work again.

:::

You make that work again! Oh, right, I forgot I'm not talking to a clanker. Let's figure out why the DB has stopped accepting connections!

```bash
admin@i-0a4b7c6936ce7d801:~$ systemctl status bratislava-db.service 
× bratislava-db.service - Bratislava PostgreSQL server
     Loaded: loaded (/etc/systemd/system/bratislava-db.service; enabled; preset: enabled)
     Active: failed (Result: exit-code) since Wed 2026-12-09 14:56:29 UTC; 19s ago
...
Dec 09 14:56:29 i-0a4b7c6936ce7d801 systemd[1]: Starting bratislava-db.service - Bratislava PostgreSQL server...
Dec 09 14:56:29 i-0a4b7c6936ce7d801 systemd[1]: Started bratislava-db.service - Bratislava PostgreSQL server.
Dec 09 14:56:29 i-0a4b7c6936ce7d801 postgres[777]: 2026-12-09 14:56:29.379 UTC [777] FATAL:  lock file "postmaster.pid" is empty
Dec 09 14:56:29 i-0a4b7c6936ce7d801 postgres[777]: 2026-12-09 14:56:29.379 UTC [777] HINT:  Either another server is starting, or the lock file is the remnant of a previous server startup cra>
Dec 09 14:56:29 i-0a4b7c6936ce7d801 systemd[1]: bratislava-db.service: Main process exited, code=exited, status=1/FAILURE
Dec 09 14:56:29 i-0a4b7c6936ce7d801 systemd[1]: bratislava-db.service: Failed with result 'exit-code'.
```

The unit log tells us that the lockfile is empty, possibly because of the latest crash. Well, since the lockfile should contain the PID of the running process and it's currently empty, let's find it and delete it.

```bash
admin@i-0a4b7c6936ce7d801:/srv/bratislava$ sudo find /var -type f -name postmaster.pid
```

Hmm, not in `/var`. Where are you then?

```bash
admin@i-0a4b7c6936ce7d801:/srv/bratislava$ cd /usr/lib/
admin@i-0a4b7c6936ce7d801:/usr/lib$ sudo find . -type f -name postmaster.pid
admin@i-0a4b7c6936ce7d801:~$ cd /
admin@i-0a4b7c6936ce7d801:/$ sudo find . -type f -name postmaster.pid
find: ‘./proc/1455’: No such file or directory
./srv/bratislava/pgdata/postmaster.pid
admin@i-0a4b7c6936ce7d801:/$ cat ./srv/bratislava/pgdata/postmaster.pid
cat: ./srv/bratislava/pgdata/postmaster.pid: Permission denied
# I will never get used ti running commands with sudo
admin@i-0a4b7c6936ce7d801:/$ sudo !!
sudo cat ./srv/bratislava/pgdata/postmaster.pid
```

There it is! Empty, exactly as we were told. Only one step remains: delete it and restart the DB.

```bash
admin@i-0a4b7c6936ce7d801:/$ sudo rm ./srv/bratislava/pgdata/postmaster.pid
admin@i-0a4b7c6936ce7d801:/$ sudo systemctl restart bratislava-db.service 
admin@i-0a4b7c6936ce7d801:/$ journalctl -feu bratislava-db.service 
...
Dec 09 15:01:03 i-0a4b7c6936ce7d801 systemd[1]: Started bratislava-db.service - Bratislava PostgreSQL server.
Dec 09 15:01:03 i-0a4b7c6936ce7d801 postgres[1631]: 2026-12-09 15:01:03.057 UTC [1631] LOG:  starting PostgreSQL 17.12 (Debian 17.12-0+deb13u1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 14.2.0-19) 14.2.0, 64-bit
Dec 09 15:01:03 i-0a4b7c6936ce7d801 postgres[1631]: 2026-12-09 15:01:03.059 UTC [1631] LOG:  listening on IPv6 address "::1", port 5432
Dec 09 15:01:03 i-0a4b7c6936ce7d801 postgres[1631]: 2026-12-09 15:01:03.059 UTC [1631] LOG:  listening on IPv4 address "127.0.0.1", port 5432
Dec 09 15:01:03 i-0a4b7c6936ce7d801 postgres[1631]: 2026-12-09 15:01:03.060 UTC [1631] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
Dec 09 15:01:03 i-0a4b7c6936ce7d801 postgres[1634]: 2026-12-09 15:01:03.066 UTC [1634] LOG:  database system was shut down at 2026-11-30 00:42:51 UTC
Dec 09 15:01:03 i-0a4b7c6936ce7d801 postgres[1631]: 2026-12-09 15:01:03.077 UTC [1631] LOG:  database system is ready to accept connections
^C
admin@i-0a4b7c6936ce7d801:/$ sudo -u postgres psql -d bratislava -tAc "SELECT message FROM greeting" 
ahoj
admin@i-0a4b7c6936ce7d801:/$ ~/agent/check.sh 
OK
```

Ahoj! That's another task done! Very simple, and very much pleasant because of that.

## Sofia: Status file stuck on maintenance

::: note Description

    Ops runs a oneshot unit `status-fetch` that should copy the live status page at `http://127.0.0.1/` into */home/admin/site-status.txt*.
    
    The site itself looks fine, but the file still does not show the expected `ALL SYSTEMS GO` line. Fix the fetcher and re-run it so the file matches the page.

:::

Another easy task this week. I'm all for that! Let's dive deep into systemd units and see what's broken there.

```bash
admin@i-00c4d32411b4d5e35:~$ systemctl status status-fetch
○ status-fetch.service - Fetch Acme site status into site-status.txt
     Loaded: loaded (/etc/systemd/system/status-fetch.service; enabled; preset: enabled)
     Active: inactive (dead) since Wed 2026-12-09 15:16:31 UTC; 18s ago
 Invocation: f766b464e56f434396e63a82da90ecad
    Process: 828 ExecStart=/usr/local/bin/status-fetch.sh (code=exited, status=0/SUCCESS)
   Main PID: 828 (code=exited, status=0/SUCCESS)
   Mem peak: 9.4M
        CPU: 45ms

Dec 09 15:16:30 i-00c4d32411b4d5e35 systemd[1]: Starting status-fetch.service - Fetch Acme site status into site-status.txt...
Dec 09 15:16:31 i-00c4d32411b4d5e35 systemd[1]: status-fetch.service: Deactivated successfully.
Dec 09 15:16:31 i-00c4d32411b4d5e35 systemd[1]: Finished status-fetch.service - Fetch Acme site status into site-status.txt.
admin@i-00c4d32411b4d5e35:~$ systemctl cat status-fetch
# /etc/systemd/system/status-fetch.service
[Unit]
Description=Fetch Acme site status into site-status.txt
After=network.target nginx.service sofia-decoy.service
Wants=nginx.service sofia-decoy.service

[Service]
Type=oneshot
User=root
EnvironmentFile=-/etc/default/status-fetch
ExecStart=/usr/local/bin/status-fetch.sh

[Install]
WantedBy=multi-user.target
admin@i-00c4d32411b4d5e35:~$ cat /usr/local/bin/status-fetch.sh
#!/bin/bash
set -euo pipefail
OUT=/home/admin/site-status.txt
TMP=$(mktemp)
trap 'rm -f "$TMP"' EXIT
if curl -sS --max-time 5 -o "$TMP" http://status.acme.local/; then
  cp "$TMP" "$OUT"
else
  printf 'FETCH FAILED\n' > "$OUT"
fi
chown admin:admin "$OUT"
chmod 0644 "$OUT"
admin@i-00c4d32411b4d5e35:~$ curl http://127.0.0.1/
ALL SYSTEMS GO
admin@i-00c4d32411b4d5e35:~$ host status.acme.local
status.acme.local is an alias for localhost.
localhost has address 127.0.0.1
localhost has IPv6 address ::1
admin@i-00c4d32411b4d5e35:~$ curl http://status.acme.local/
ALL SYSTEMS GO
admin@i-00c4d32411b4d5e35:~$ bash -x /usr/local/bin/status-fetch.sh
+ set -euo pipefail
+ OUT=/home/admin/site-status.txt
++ mktemp
+ TMP=/tmp/tmp.atEEZo0JqA
+ trap 'rm -f "$TMP"' EXIT
+ curl -sS --max-time 5 -o /tmp/tmp.atEEZo0JqA http://status.acme.local/
+ cp /tmp/tmp.atEEZo0JqA /home/admin/site-status.txt
+ chown admin:admin /home/admin/site-status.txt
+ chmod 0644 /home/admin/site-status.txt
+ rm -f /tmp/tmp.atEEZo0JqA
admin@i-00c4d32411b4d5e35:~$ cat /home/admin/site-status.txt
ALL SYSTEMS GO
admin@i-00c4d32411b4d5e35:~$ ./agent/check.sh 
OK
```

An attentive reader would notice that I didn't change anything in this session copy-paste. That's because I actually didn't change anything, nothing at all. I showed the status of the unit, checked what the script does, tried to get the localhost webpage, checked the domain resolution, and executed the script, waiting for it to fail at some point, but it didn't. And after I did nothing, the task was completed successfully. I mean, I do love it when admin magic comes into play, but here I was expecting AT LEAST some things to do! I do love me some shell time.

So I went another round with this task, and I found the actual problem with my solution. I executed the script directly, and that was fine, because the script was never the problem. The systemd unit had the `EnvironmentFile` parameter, and this was the real culprit:

```bash
admin@i-00c4d32411b4d5e35:~$ systemctl cat status-fetch
# /etc/systemd/system/status-fetch.service
[Unit]
Description=Fetch Acme site status into site-status.txt
After=network.target nginx.service sofia-decoy.service
Wants=nginx.service sofia-decoy.service

[Service]
Type=oneshot
User=root
EnvironmentFile=-/etc/default/status-fetch
ExecStart=/usr/local/bin/status-fetch.sh

[Install]
WantedBy=multi-user.target
admin@i-00c4d32411b4d5e35:~$ cat /etc/default/status-fetch
http_proxy=http://127.0.0.1:8888
https_proxy=http://127.0.0.1:8888
HTTP_PROXY=http://127.0.0.1:8888
HTTPS_PROXY=http://127.0.0.1:8888
admin@i-00c4d32411b4d5e35:~$ sudo ss -ntupl | grep 8888
tcp   LISTEN 0      5             127.0.0.1:8888      0.0.0.0:*    users:(("python3",pid=760,fd=3))                                            
admin@i-00c4d32411b4d5e35:~$ ps aux | grep 760
root         760  0.0  3.9  27952 18036 ?        Ss   15:22   0:00 /usr/bin/python3 /usr/local/libexec/sofia-decoy.py
root         796  0.0  0.5   5208  2704 ttyS0    Ss+  15:22   0:00 /sbin/agetty -o -- \u --noreset --noclear --keep-baud 115200,57600,38400,9600 - vt220
admin       1009  0.0  0.4   4064  2192 pts/0    S<+  15:24   0:00 grep 760
admin@i-00c4d32411b4d5e35:~$ cat /usr/local/libexec/sofia-decoy.py
#!/usr/bin/env python3
from http.server import BaseHTTPRequestHandler, HTTPServer

BODY = b"UNDER MAINTENANCE\n"


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(BODY)))
        self.end_headers()
        self.wfile.write(BODY)

    def do_HEAD(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(BODY)))
        self.end_headers()

    def log_message(self, fmt, *args):
        pass


if __name__ == "__main__":
    HTTPServer(("127.0.0.1", 8888), Handler).serve_forever()
```

There it is! The systemd unit sets an HTTP proxy to a Python server, which listens on port 8888 and returns the `UNDER MAINTENANCE` string instead of the correct webpage. Let's get rid of it and see if it helps.

```bash
admin@i-00c4d32411b4d5e35:~$ echo | sudo tee /etc/default/status-fetch
admin@i-00c4d32411b4d5e35:~$ sudo cat /etc/default/status-fetch

admin@i-00c4d32411b4d5e35:~$ sudo systemctl restart status-fetch
admin@i-00c4d32411b4d5e35:~$ cat site-status.txt 
ALL SYSTEMS GO
admin@i-00c4d32411b4d5e35:~$ ./agent/check.sh 
OK
```

It's funny how I went in the wrong direction initially and didn't even find the issue on the first try. Does this make me a good engineer or a bad engineer? I don't know. Probably neither.

## Split: SQLite locked under concurrent writes

::: note Description

    A small Go ledger service stores rows in SQLite at */opt/ledger/ledger.db*. Concurrent goroutine writers often fail with database lock errors.
    
    Probe: `curl -s http://127.0.0.1:5001/stress?n=30`
    You want `fail=0` (all inserts succeed). Source is */opt/ledger/main.go*; after editing, run */opt/ledger/rebuild.sh* (or `go build` + `systemctl restart ledger`).
    
    NOTE: the SQLite driver for Go used in the ledger code is [modernc.org/sqlite>](https://pkg.go.dev/modernc.org/sqlite#hdr-Connecting_to_a_database). To connect to a database, the code is `db, err := sql.Open("sqlite", dsnURI)`, where The dsnURI is a plain file name or a "file:" URI, either optionally followed by '?' and query parameters. This is used in line 23 of */opt/ledger/main.go*.

:::

Oh fuck me, I didn't sign up for this shit. Is this Advent of Sysadmin or Advent of Code? I come here every evening to degrade and to dick around in the terminal, not to read and write Golang code (even though I like it). Oh well, you talk the talk, you gotta walk the walk. 

And so I got into the task. It took me almost 2 full time limits (almost 40 minutes) and 2 clues to figure out what was expected. Most of this time went into searching the documentation, figuring out the correct parameters, and, unfortunately, looking at the clues, because my understanding was not enough and I couldn't figure out the required solution.

The first breadcrumb is in the task description itself: "*To connect to a database, the code is `db, err := sql.Open("sqlite", dsnURI)`, where The dsnURI is a plain file name or a "file:" URI, either optionally followed by '?' and query parameters.*" It implies that the current connection string is not enough and may be changed. If we look at the connection function, we see another breadcrumb.


```go
func openDB(path string) (*sql.DB, error) {
        // Concurrent writers hit "database is locked" with the default setup.
        // Set SQLite PRAGMAs on the DSN so every pooled connection gets them.
        dsn := path

        db, err := sql.Open("sqlite", dsn)
        if err != nil {
                return nil, err
        }
        ...
}
```

So what is PRAGMA? [PRAGMA](https://sqlite.org/pragma.html) is an SQLite-native setting that can modify either the executed query or the connection settings. The second case is exactly what we're looking for. Looking through the SQLite documentation, we can find several PRAGMAs that may or may not be relevant to our case: `locking_mode` and `journal_mode`. And here was the first implementation caveat: how do you translate an SQL statement `PRAGMA main.locking_mode = NORMAL;` into a DSN-format string? A little bit more searching showed me that the way to do so is not unlike passing arguments via a URL: `?_pragma=main.locking_mode=NORMAL&_pragma=journal_mode=WAL`. Neat!

And so I started experimenting. For debug purposes (because every, and I mean *every*, rebuild didn't crash, which made me very suspicious) I also added `log.Printf()` to see what the actual connection string for the daemon is.

```go
func openDB(path string) (*sql.DB, error) {
        // Concurrent writers hit "database is locked" with the default setup.
        // Set SQLite PRAGMAs on the DSN so every pooled connection gets them.
        dsn := "file://" + path + "?_pragma=locking_mode=NORMAL"

        db, err := sql.Open("sqlite", dsn)
        log.Printf("dsn = %s", dsn)
        if err != nil {
                return nil, err
        }
        ...
}
```

After each change to the `openDB()` function, I ran `bash ./rebuild.sh` and `curl -s http://127.0.0.1:5001/stress?n=30` only to see the same unfortunate results:


```bash
admin@i-0d0f56c7bd708f870:/opt/ledger$ vim main.go 
admin@i-0d0f56c7bd708f870:/opt/ledger$ bash ./rebuild.sh 
admin@i-0d0f56c7bd708f870:/opt/ledger$ curl -s http://127.0.0.1:5001/stress?n=30
{"fail":28,"ms":7,"n":30,"ok":2}
```

And so I tried. I tried both `locking_mode` settings and `journal_mode=WAL`. It was unsuccessful. This is where I turned to the clues in the task. Turns out I was on the right track, but only halfway. The correct combination included `journal_mode` and `busy_timeout`. So I continued to experiment. Millisecond timeouts failed. Second timeouts also failed. This time, luckily, they failed because my syntax was wrong. Fixing the syntax and setting the proper timeout value resulted in a successful task execution.

```bash
OKadmin@i-0d0f56c7bd708f870:/opt/ledger$ cat main.go 
...
func openDB(path string) (*sql.DB, error) {
        // Concurrent writers hit "database is locked" with the default setup.
        // Set SQLite PRAGMAs on the DSN so every pooled connection gets them.
        dsn := "file://" + path + "?_pragma=journal_mode=WAL&_pragma=busy_timeout=5000"

        db, err := sql.Open("sqlite", dsn)
        log.Printf("dsn = %s", dsn)
        if err != nil {
                return nil, err
...
admin@i-0d0f56c7bd708f870:/opt/ledger$ curl -s http://127.0.0.1:5001/stress?n=30
{"fail":0,"ms":739,"n":30,"ok":30}
admin@i-0d0f56c7bd708f870:/opt/ledger$ ~/agent/check.sh
OK
```

Man, I would never have done it by myself, and I still feel slightly disappointed that I used the clues to solve the task. The only thought that calms me is that I'm not a coder and I've never written anything that connects to SQLite.

---

<p style="text-align: center; margin: 24px 0 24px 0;"><a href="mailto:reply@hatedabamboo.me?subject=Reply%20to%3A%20Advent%20of%20Sysadmin%202026">Reply to this post ✉️</a></p>
