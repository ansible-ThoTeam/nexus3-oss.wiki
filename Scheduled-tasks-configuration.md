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
[toto](toto)

# Task types and related settings.

* [Admin - Compact blob store](Task type: Admin - Compact blob store)
* [Admin - Delete orphaned API keys](Task type: Admin - Delete orphaned API keys)
* [Admin - Execute script](Task type: Admin - Execute script)
* [Admin - Export database for backup](Task type: Admin - Export database for backup)
* [Docker - Delete incomplete uploads](Task type: Docker - Delete incomplete uploads)
* [Docker - Delete unused manifests and images](Task type: Docker - Delete unused manifests and images)
* [Maven - Delete SNAPSHOT](Task type: Maven - Delete SNAPSHOT)
* [Maven - Delete unused SNAPSHOT](Task type: Maven - Delete unused SNAPSHOT)
* [Maven - Publish Maven indexer files](Task type: Maven - Publish Maven indexer files)
* [Maven - Unpublish Maven indexer files](Task type: Maven - Unpublish Maven indexer files)
* [Repair - Rebuild Maven repository metadata (maven-metadata.xml)](Task type: Repair - Rebuild Maven repository metadata (maven-metadata.xml))
* [Repair - Rebuild repository browse](Task type: Repair - Rebuild repository browse)
* [Repair - Rebuild repository search](Task type: Repair - Rebuild repository search)
* [Repair - Rebuild Yum repository metadata (repodata)](Task type: Repair - Rebuild Yum repository metadata (repodata))
* [Repair - Reconcile component database from blob store](Task type: Repair - Reconcile component database from blob store)
* [Repair - Reconcile date metadata from blob store](Task type: Repair - Reconcile date metadata from blob store)
* [Repair - Reconcile npm /-/v1/search metadata](Task type: Repair - Reconcile npm /-/v1/search metadata)
* [Repository - Delete unused components](Task type: Repository - Delete unused components)

# Schedule types and related settings.

* [manual](Schedule type: manual)
* [once](Schedule type: once)
* [hourly](Schedule type: hourly)
* [daily](Schedule type: daily)
* [weekly](Schedule type: weekly)
* [monthly](Schedule type: monthly)
* [cron](Schedule type: cron)