# Related settings description
```yaml
Name of task type (in GUI): Docker - Delete incomplete uploads
typeId: repository.docker.upload-purge
properties:
  age:
    type: integer
    description: Age in hours after which uploads are purged
    default: 24
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Delete incomplete docker upload
    typeId: repository.docker.upload-purge
    taskProperties:
      age: 12
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
