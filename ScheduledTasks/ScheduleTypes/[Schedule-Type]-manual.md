# Description
Schedule a task to be run manually from the GUI or API

# Related settings description
```yaml
schecule_type: manual
```

# Example usage (for a simple script task type)
```yaml
nexus_scheduled_tasks:
  - name: Execute custom script manually
    typeId: script
    taskProperties:
      language: groovy
      source: "# Groovy script content"
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
