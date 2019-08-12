:warning:  
Before using GriefPrevention migrator, backup your data (including LuckPerms).  
It is recommended to test migration on a test server before applying to production to ensure everything works as expected.   :warning: 

### GriefDefender supports a complete migration from GriefPrevention Bukkit. To migrate to GriefDefender, perform the following steps 

1. Add GriefDefender jar to plugins
2. Remove GriefPrevention jar from plugins
3. Start the server to generate GriefDefender configs.
4. Stop server
5. Edit global.conf under ./plugins/GriefDefender/
6. Locate section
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
7. Set classic to `true`
8. Start server

If done properly, GriefDefender will migrate all data from `plugins/GriefPreventionData` to `plugins/GriefDefender`.
Migration output should appear in console as it is migrating.