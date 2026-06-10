# TODO: Display ALL EV Charging Stations

## Task
When EV is selected, display all charging stations not only the ones near the given route.

## Plan

### Step 1: Add method to get ALL EV stations in location_service.dart
- Add `getAllEVStations()` method to return all stations from local JSON

### Step 2: Modify route_selection_screen.dart
- Update `_loadEVChargers()` to load ALL stations from local data
- Display all stations on the map
- Remove the 10-charger limit
- Keep route-proximity info as additional data (distance from route)

## Files to Edit
1. lib/services/location_service.dart
2. lib/screens/route_selection_screen.dart

