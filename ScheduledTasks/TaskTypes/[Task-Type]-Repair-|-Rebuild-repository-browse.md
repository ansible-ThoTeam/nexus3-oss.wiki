# Related settings description
```yaml
Name of task type (in GUI): Repair - Rebuild repository browse
typeId: create.browse.nodes
taskProperties:
  repositoryName:
    type: string
    description: Name of repo to rebuild browse for (* for all)
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Rebuild browse for all repository
    typeId: create.browse.nodes
    taskProperties:
      repositoryName: *
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
