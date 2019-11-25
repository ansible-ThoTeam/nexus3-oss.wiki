# Related settings description
```yaml
Name of task type (in GUI): Maven - Unpublish Maven indexer files
typeId: repository.maven.unpublish-dotindex
taskProperties:
  repositoryName:
    type: string
    description: Repository to publish indexer files for (* for all)
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Unpublish maven indexer files for all repos
    typeId: repository.maven.unpublish-dotindex
    taskProperties:
      repositoryName: *
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
