# Advanced Combat Systems

## Additional requirements for a local build

The project specifies Unreal 4.26 and enables external plugins that are not included in the download: AutoSizeComments, ElectronicNodes, GraphFormatter, EasyBallistics, PowerIK, RLPlugin, LowEntryExtStdLib, Prefabricator, and PhysicalLayout. Some are editor tools; some may be needed by the runtime assets.

Install compatible versions of the required plugins before attempting an editor import or build. Do not assume the project is self-contained because the descriptor and map are present. Plugin availability, clean compilation, gameplay, and packaging have not been verified. Required third-party source notices remain with the included files.

A combat project focused on character movement, attack timing, and enemy encounters.

## Build and run

Open `AGREXport.uproject` in the Unreal Engine version specified by that project. Build/package through Unreal Editor or its Automation Tool.

## Project files

The actual source files, configuration, and included assets are stored in this repository. Original documentation is retained under `docs/Source-README.md` when supplied. Original license and copyright notices remain with the source.
