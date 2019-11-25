# Related settings description
```yaml
Name of task type (in GUI): Repository - Delete unused components
typeId: repository.purge-unused
taskProperties:
  repositoryName:
    type: string
    description: Repo names to purge (* for all)
  lastUsed:
    type: integer
    description: Last usage in days after which components are purged
    default: 1
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Delete unused assets on all repositories
    typeId: repository.purge-unused
    taskProperties:
      repositoryName: *
      lastUsed: 30
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
