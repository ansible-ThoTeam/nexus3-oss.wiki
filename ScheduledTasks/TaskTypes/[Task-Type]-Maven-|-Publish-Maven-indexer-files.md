# Related settings description
```yaml
Name of task type (in GUI): Maven - Publish Maven indexer files
typeId: repository.maven.publish-dotindex
taskProperties:
  repositoryName:
    type: string
    description: Repository to publish indexer files for (* for all)
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Publish maven indexer files for all repos
    typeId: repository.maven.publish-dotindex
    taskProperties:
      repositoryName: *
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
