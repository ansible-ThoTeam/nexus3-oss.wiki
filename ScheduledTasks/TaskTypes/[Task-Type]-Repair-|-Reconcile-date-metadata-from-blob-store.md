# Related settings description
```yaml
Name of task type (in GUI): Repair - Reconcile date metadata from blob store
typeId: rebuild.asset.uploadMetadata
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Reconcile date metadata from blob store
    typeId: rebuild.asset.uploadMetadata
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
