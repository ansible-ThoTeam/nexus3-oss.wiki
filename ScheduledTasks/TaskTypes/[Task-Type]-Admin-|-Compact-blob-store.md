# Related settings description
```yaml
Name of task type (in GUI): Admin - Compact blob store
typeId: blobstore.compact
TaskProperties:
  blobstoreName:
    type: string
    description: Name of blobstore to compact
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Compact default blobstore
    typeId: blobstore.compact
    taskProperties:
      blobstoreName: default
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
