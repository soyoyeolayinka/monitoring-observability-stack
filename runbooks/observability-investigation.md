# Observability Investigation Runbook

1. Check Prometheus targets and confirm whether the exporter is reachable.
2. Review recent alert state and duration.
3. Compare CPU, memory, disk, and service uptime across the incident window.
4. Inspect service logs on the impacted host.
5. Identify whether the issue is capacity, deployment, dependency, or configuration related.
6. Record the finding and next prevention action.
