# Related settings description
```yaml
Name of task type (in GUI): Repair - Rebuild repository search
typeId: repository.rebuild-index
taskProperties:
  repositoryName:
    type: string
    description: Name of repo to rebuild search for (* for all)
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Rebuild search index for all repository
    typeId: repository.rebuild-index
    taskProperties:
      repositoryName: *
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
