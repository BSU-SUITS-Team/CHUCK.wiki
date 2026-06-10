## High Level Overview

Navigation was implemented using A* pathfinding. The map we received via NASA’s telemetry stream server was split into small grids, and each grid was either marked as blocked or walkable. Using the coordinates provided for LTV Task Board Alpha, LTV Task Board Bravo, and the HAB on the map, we draw a polyline from our current point to one of these 3 destinations as selected by the user. We assume the user starts at the HAB and then track the user’s movement through the session.

Once we have the path and polyline, we translate that polyline from the 2D line charted on the map into a polyline of arrows that the user can see and walk along in world space. We translate the user’s movement in meters (as tracked by the Hololens), convert it to feet, and use the size of the provided map to determine how far the user moves along the path. This allows us to track the user’s position on the map, and determine our distance to the target point, which we continuously update. The initial pathfinding assumes the user is facing North: if not, we can have the user face North, click “Orient North”, and translate the polyline using this new information (i.e. the “shape” of the path will not change, but it will move in a direction relative with our new North direction).

## Implementation

When selecting "Navigation" from the Hand Menu, this pulls up the "NavigationNew" prefab. This contains the map of the rock yard we used and the UI for the buttons.

We created a black and white overlay of the rockyard map from the blocked zones in their picture, and used that for a more accurate visual representation. The "Pathfinder" script (located on the Pathfinder gameObject) uses the attached GridManager as the reference to create a list of blocked and walkable zones. The "GridManager" script is where we define information about the grid we're using so we can reliably set coordinates and information. This includes things like how grid spaces wide the map is, how many subdivisions we want for each grid, etc. Essentially the overlay.

The "PathTest" gameObject deals with actual coordinate inputs and managing both our coordinates, our paths, and setting up our polylines.

Navigation.cs ties everything together by binding the Navigation buttons with the underlying actions.

## Tech Debt

There is some tech debt that we did not get to address:

1.	The user’s movement is only mapped alongside the specific path, rather than in 2 dimensions. This causes a couple issues:

        a.	The user can move in the X direction but not the Y, and the path and distance will not update. This makes tracking a bit inaccurate. This should be updated to track in 2 dimensions for a more accurate polyline/distance mapping.

        b.	Because this only tracks along the polyline, the user’s distance will not be calculated if they move “farther” than their position (i.e. they can not move farther than the generated polyline). This should also theoretically be fixed by the 2-dimensional tracking rather than tying tracking to the polyline.

2.	Navigation is local and not tied to the LMCC. It’s strongly recommended that you add the following:

        a.	The ability to pin and save a specific point in the LMCC

        b.	The ability to reset pins/positions in the LMCC (currently no way to reset positions once a session has started).

3.	While the Orient North button is a “close enough” fix, we recommend a way to more accurately set a North point with accuracy (and not dependent on user input). Our team researched adding QR codes to the test site to capture positional data, but we ultimately scrapped this idea due to insufficient time and some technical issues with the HoloLens QR code detection system.


