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

# Task types and related settings.

* [Admin - Compact blob store](TaskType_Admin-Compactblobstore)
* [Admin - Delete orphaned API keys](TaskType_Admin-DeleteorphanedAPIkeys)
* [Admin - Execute script](TaskType_Admin-Executescript)
* [Admin - Export database for backup](TaskType_Admin-Exportdatabaseforbackup)
* [Docker - Delete incomplete uploads](TaskType_Docker-Deleteincompleteuploads)
* [Docker - Delete unused manifests and images](TaskType_Docker-Deleteunusedmanifestsandimages)
* [Maven - Delete SNAPSHOT](TaskType_Maven-DeleteSNAPSHOT)
* [Maven - Delete unused SNAPSHOT](TaskType_Maven-DeleteunusedSNAPSHOT)
* [Maven - Publish Maven indexer files](TaskType_Maven-PublishMavenindexerfiles)
* [Maven - Unpublish Maven indexer files](TaskType_Maven-UnpublishMavenindexerfiles)
* [Repair - Rebuild Maven repository metadata (maven-metadata.xml)](TaskType_Repair-RebuildMavenrepositorymetadata)
* [Repair - Rebuild repository browse](TaskType_Repair-Rebuildrepositorybrowse)
* [Repair - Rebuild repository search](TaskType_Repair-Rebuildrepositorysearch)
* [Repair - Rebuild Yum repository metadata (repodata)](TaskType_Repair-RebuildYumrepositorymetadata)
* [Repair - Reconcile component database from blob store](TaskType_Repair-Reconcilecomponentdatabasefromblobstore)
* [Repair - Reconcile date metadata from blob store](TaskType_Repair-Reconciledatemetadatafromblobstore)
* [Repair - Reconcile npm /-/v1/search metadata](TaskType_Repair-ReconcileNpm/-/v1/searchmetadata)
* [Repository - Delete unused components](TaskType_Repository-Deleteunusedcomponents)

# Schedule types and related settings.

* [manual](Schedule type: manual)
* [once](Schedule type: once)
* [hourly](Schedule type: hourly)
* [daily](Schedule type: daily)
* [weekly](Schedule type: weekly)
* [monthly](Schedule type: monthly)
* [cron](Schedule type: cron)