# Related settings description
```yaml
Name of task type (in GUI): Repair - Rebuild Yum repository metadata (repodata)
typeId: repository.yum.rebuild.metadata
taskProperties:
  repositoryName:
    type: string
    description: Name of repo to rebuild yum metadata for (* for all)
booleanTaskProperties:
  yumMetadataCaching:
    type: boolean
    description: Only update the metadata for rpm changes since last generation
    default: false
```

# Example usage (with manual schedule type)
```yaml
nexus_scheduled_tasks:
  - name: Rebuild repodata files for all yum repositories
    typeId: repository.yum.rebuild.metadata
    taskProperties:
      repositoryName: *
    booleanTaskProperties:
      yumMetadataCaching: true
    task_alert_email: alert@somewhere.info
    schedule_type: manual
```
