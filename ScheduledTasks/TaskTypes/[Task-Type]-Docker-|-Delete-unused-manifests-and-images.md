# Related settings description
```yaml
Name of task type (in GUI): Docker - Delete unused manifests and images
typeId: repository.docker.gc
taskProperties:
  repositoryName:
    type: string
    description: Name of repo to clean (* for all)
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Remove unused docker manifests and images
    typeId: repository.docker.gc
    taskProperties:
      repositoryName: *
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
