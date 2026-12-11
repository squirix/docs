# Leader Failover Example

Use a development cluster with three replicas and start the [RF3 Compose example](../../architecture/dynamic-cluster.md#run-the-rf3-example-in-compose).
Keep two data-group voters available while you stop the current leader. A connected client can then verify a previously acknowledged value
and confirm a new write after the surviving members elect a leader.

Follow [verify catch-up, promotion, and failover](../../architecture/dynamic-cluster.md#verify-catch-up-promotion-and-failover)
to identify the current leader, confirm the change, and restart the stopped node with its original volume.
