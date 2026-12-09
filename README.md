# seq-gtfs-tracker
How it works:
1. It obtains the School South East Queensland GTFS file from TransLink.
2. It compares it to yesterday's stored GTFS file for changes.
3. It then outputs the changes into the changelog and another change mark down file more locally.
4. If there are changes, it gets archived into the repo.
5. Repeats every 24 hours at Midnight UTC.

If there is a new route created between the GTFS files, the action will create an issue, with details.
