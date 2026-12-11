# Leader Failover Example

<!-- description: Stop the leader of a three-node group and verify that the same client can still read and write. -->

Start a three-node group and stop its current leader while a client is connected. Verify that the two surviving
nodes can serve an existing value and accept a new write through the same client session.

## Run

Use Docker with Linux containers, Compose 2.17 or newer, and the SDK in the product checkout's
[global.json](https://github.com/squirix/squirix/blob/develop/global.json). Run from the repository root:

```text
dotnet run --file tools/sqr-docker-failover.cs --
```

The controller creates an isolated three-node project with fresh volumes and loopback ports. It waits for all groups,
writes and verifies 96 distinct values, then finds a leader with two ready followers. It verifies that the selected
container belongs to the exercise before stopping it abruptly. Once the group has a new leader, the original SDK
session reads the old values, writes updates, and verifies them.

```text
READY: 96 values written and verified; waiting for leader termination
KILL: node B, leader of group B
PASS: 96 old values read; 96 updates written and verified; batchMs=9211
VERIFIED: group B moved from B to C
```

The run fails on a missing or wrong value, a deadline, or failure to verify leadership change. The SDK can retry
within its normal operation budget. The controller also bounds image builds, Docker commands, and evidence collection
so that failures do not keep the exercise running indefinitely.

## Evidence and Limits

Read the printed evidence directory under `artifacts/docker-failover/`. The before and after readiness files identify
the group leaders. Client and server logs record the operation and process outcomes. `result.json` records successful
verification. On a leader, `copies` shows follower readiness and lag.

The exercise covers one abrupt process loss with a majority still reachable. It does not exercise partitions, majority
disk loss, or recovery of the former leader. The development credentials and diagnostic TLS exceptions belong to the
isolated Compose project.

The controller cleans up its own containers, network, and disposable volumes. If it was forcibly stopped before cleanup,
use exactly the project name and generated file it printed:

```text
docker compose -p <printed-project> -f <printed-evidence-directory>/compose.json down --volumes
```
