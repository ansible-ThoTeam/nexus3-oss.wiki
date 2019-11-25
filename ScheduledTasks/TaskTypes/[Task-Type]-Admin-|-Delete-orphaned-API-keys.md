# Related settings description
```yaml
Name of task type (in GUI): Admin - Delete orphaned API keys
typeId: security.purge-api-keys
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Purge API keys
    typeId: security.purge-api-keys
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
