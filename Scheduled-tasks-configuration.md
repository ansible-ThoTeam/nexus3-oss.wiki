The Nexus scheduled task configuration for the role is declared in the `nexus_scheduled_tasks` list variable.

The general form is the following:
```yaml
nexus_scheduled_tasks:
  - name: Mandatory name of the scheduled task
    typeId: Mandatory internal nexus identifier for the type of task
    taskProperties:
      # [ Hashmap - See doc by typeId ]
    booleanTaskProperties:
      # [ Hashmap - See doc by typeId ]
    task_alert_email: Optional email for task fail alerts - defaults to empty
    enabled: Optionnal task enable flag - defaults to true
    schedule_type: Optionnal schecule type - defaults to cron
    # [ schedule specific parameters - See doc by schedule type]
  - # [ ... Next task ... ]
```

# TypeIds and related properties.

* Admin - Compact blob store
* Admin - Delete orphaned API keys
* Admin - Execute script
* Admin - Export database for backup
* Docker - Delete incomplete uploads
* Docker - Delete unused manifests and images
* Maven - Delete SNAPSHOT
* Maven - Delete unused SNAPSHOT
* Maven - Publish Maven indexer files
* Maven - Unpublish Maven indexer files
* Repair - Rebuild Maven repository metadata (maven-metadata.xml)
* Repair - Rebuild repository browse
* Repair - Rebuild repository search
* Repair - Rebuild Yum repository metadata (repodata)
* Repair - Reconcile component database from blob store
* Repair - Reconcile date metadata from blob store
* Repair - Reconcile npm /-/v1/search metadata
* Repository - Delete unused components

# Schedule types and related configurations

* manual
* once
* hourly
* daily
* weekly
* monthly
* cron