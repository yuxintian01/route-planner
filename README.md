# Route Planner

A JavaFX map for planning road trips through selected attractions. Choose two cities, add places to visit and replay the route to see how each stop changes the journey.

[Interactive map](Route_Planner/src/RoutePlanner/Visualization.java) · [Search algorithms](Route_Planner/src/RoutePlanner/ShortestPath.java) · [Project presentation](Presentation.pptx)

## Try the same trip two ways

Set the start to **New York NY** and the destination to **Los Angeles CA**. Choose one attraction at a time, click **Search Route**, then **Play Path**. These results come from the included [road distances](Route_Planner/roads.csv).

| Required attraction | Route through the sample network | Miles |
| --- | --- | ---: |
| Millennium Park | New York → Philadelphia → Columbus → Chicago → Los Angeles | 2,630 |
| NASA Space Center | New York → Philadelphia → Columbus → Houston → San Diego → Los Angeles | 2,935 |

Use Ctrl or Shift while clicking to select multiple attractions. Drag to pan the map and scroll to zoom. Distances reflect the sample dataset.

## Run the application

Use JDK 21 and a matching JavaFX SDK. In a Bash shell, set `PATH_TO_FX` to the SDK's `lib` directory. Start in the repository root.

```bash
cd Route_Planner
javac -encoding UTF-8 --module-path "$PATH_TO_FX" --add-modules javafx.controls -d out/classes src/RoutePlanner/*.java
java --module-path "$PATH_TO_FX" --add-modules javafx.controls -cp out/classes RoutePlanner.Visualization
```

Keep [Route_Planner](Route_Planner/) as the working directory. Both [attractions.csv](Route_Planner/attractions.csv) and [roads.csv](Route_Planner/roads.csv) load through relative paths.

## How the planner handles required stops

[RoutePlanner.java](Route_Planner/src/RoutePlanner/RoutePlanner.java) maps each attraction to its city. The JavaFX interface uses Dijkstra's algorithm. For routes with required stops, the search tracks both the current city and the set of cities still to visit.

For example, reaching Columbus before visiting Chicago and reaching it after visiting Chicago represent different search states. Keeping them separate lets the planner compare journeys that satisfy different parts of the itinerary. The source also contains a DFS implementation for comparison.

## Run the sorting benchmark separately

From `Route_Planner`, run the following without JavaFX.

```bash
javac -encoding UTF-8 -d out/classes src/Sorting/*.java
java -cp out/classes Sorting.SortingBenchmark
```

[SortingBenchmark.java](Route_Planner/src/Sorting/SortingBenchmark.java) times insertion sort, quicksort and merge sort on sorted and random inputs of 1,000 and 10,000 places. Each algorithm receives a copy of the same input. The console reports elapsed time in nanoseconds.
