# Parametric Road Wiki

Published version: `v1.1.4`.

Use the links below to follow the road design workflow.

Current release links:

- GitHub Release: https://github.com/ganadara135/CorridorRoad/releases/tag/v1.1.4
- Tutorial video: https://youtu.be/_xpqwnXPUU8
- FreeCAD Forum: https://forum.freecad.org/viewtopic.php?t=103783

Current local FreeCAD environment:

- FreeCAD version: `26.3.0`
- Workbench path: `%APPDATA%\FreeCAD\v26-3\Mod\CorridorRoad`
- FreeCADCmd: `C:\FreeCAD\26.3\bin\FreeCADCmd.exe`

User guides

1. [Home](https://github.com/ganadara135/CorridorRoad/wiki/Home)
2. [Quick Start](https://github.com/ganadara135/CorridorRoad/wiki/Quick-Start)
3. [Workflow](https://github.com/ganadara135/CorridorRoad/wiki/Workflow)
4. [TIN Terrain](https://github.com/ganadara135/CorridorRoad/wiki/TIN-Terrain)
5. [Alignment Stations Profile](https://github.com/ganadara135/CorridorRoad/wiki/Alignment-Stations-Profile)
6. [Superelevation](https://github.com/ganadara135/CorridorRoad/wiki/Superelevation)
7. [SubAssembly Designer](https://github.com/ganadara135/CorridorRoad/wiki/SubAssembly-Designer)
8. [Assembly Region](https://github.com/ganadara135/CorridorRoad/wiki/Assembly-Region)
9. [Intersections](https://github.com/ganadara135/CorridorRoad/wiki/Intersections)
10. [Applied Sections Build Corridor](https://github.com/ganadara135/CorridorRoad/wiki/Applied-Sections-Build-Corridor)
11. [Review](https://github.com/ganadara135/CorridorRoad/wiki/Review)
12. [Earthwork](https://github.com/ganadara135/CorridorRoad/wiki/Earthwork)
13. [Structures Structure Output](https://github.com/ganadara135/CorridorRoad/wiki/Structures-Structure-Output)
14. [Drainage](https://github.com/ganadara135/CorridorRoad/wiki/Drainage)
15. [Troubleshooting](https://github.com/ganadara135/CorridorRoad/wiki/Troubleshooting)
16. [Developer Guide](https://github.com/ganadara135/CorridorRoad/wiki/Developer-Guide)
17. [Menu Reference](https://github.com/ganadara135/CorridorRoad/wiki/Menu-Reference)

Release rule:

- v1 is the primary workflow.
- Superelevation is the source stage after 3D Centerline and before Assembly.
- SubAssembly Designer owns reusable cross-section behavior; Assembly places those definitions and Applied Sections evaluates them.
- Intersections can create maintained Preset Sources for T Intersection, Cross Intersection, and Roundabout workflows.
- Drainage is an active source stage with a Policy, Ditch Runs, points (inlets, outfalls, culverts) and links (pipes included); its checks are a result stage after Applied Sections, reviewed on the Drainage panel's Review tab.
- Advanced hydraulic analysis and automatic pipe sizing remain future work.
- Watertight Solids remains available for compatibility. Development is paused.
- Generated geometry, preview meshes, markers, and reports are outputs, not source truth.
