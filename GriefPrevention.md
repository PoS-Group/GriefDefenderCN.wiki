### GriefDefender supports a complete migration from GriefPrevention Bukkit. To migrate to GriefDefender, perform the following steps 

1. Start the server at least once to generate GriefDefender configs.
2. Edit global.conf under ./plugins/GriefDefender/
3. Locate section
```
# List of migrators that convert old or other protection data into the current GD claim data format.
# Note: It is recommended to backup data before using.
migrator {
    # Set to true to enable the classic migrator.
    # Note: Migrates GP bukkit classic claim data to current format.
    # Note: It is recommended to backup data before using.
    classic=false
}
```
4. Set classic to `true`
5. Start server

If done properly, GriefDefender will migrate all data from `plugins/GriefPreventionData` to `plugins/GriefDefender`.
Migration output should appear in console as it is migrating.