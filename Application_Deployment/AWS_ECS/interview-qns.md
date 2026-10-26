### Interview-Level Summary

`Scaling`: ECS uses Service Auto Scaling with CloudWatch metrics (CPU, Memory, Request Count) to automatically increase or decrease the number of running tasks based on load.

`Deployment`: ECS performs rolling updates by starting new tasks first, validating health checks, and then stopping old tasks, ensuring zero or minimal downtime.

`Rollback`: If the new version becomes unhealthy and Deployment Circuit Breaker is enabled, ECS automatically stops the failed deployment and restores the last healthy version.

#### A simple way to remember:

Scaling = Add/remove containers based on traffic.
Rollback = Return to the last healthy version when the new deployment fails.
ECS Service = Continuously ensures the desired number of healthy containers are running.

[CO-pilot response for above processes!](https://copilot.cloud.microsoft/chat/share/eyJzaGFyZUlkIjoiZGMxZTRhYzItZWUyMi00MDA2LWEyNzctNDllYWE4MzY0ZmI1IiwiY29udmVyc2F0aW9uSWQiOiI5OTU2Yzg5Ny05NzlhLTQxZmQtYWJkMS0wNGZmM2Q4NGEzNDkifQ%3D%3D)
