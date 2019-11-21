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