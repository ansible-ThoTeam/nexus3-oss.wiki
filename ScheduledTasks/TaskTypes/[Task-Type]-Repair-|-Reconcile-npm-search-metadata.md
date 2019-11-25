# Related settings description
```yaml
Name of task type (in GUI): Repair - Reconcile npm /-/v1/search metadata
typeId: repository.npm.reindex
taskProperties:
  repositoryName:
    type: string
    description: Repo to reconcile (* for all)
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Repair search metadata for all npm repos
    typeId: repository.npm.reindex
    taskProperties:
      repositoryName: *
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
