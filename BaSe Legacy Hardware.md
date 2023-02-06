[[BaSe Hardware]]

This table shows roughly the development of the backup server from the first prototype until now.

| BaSe Hardware | General Description | BCU | SBU | Custom Circuit Boards |
|------------------------|---------------------|-----|-----|------------|
| [[BaSe Hardware rev1]] | First LEGO Prototype (not documented)| Raspberry Pi 1| None | Breadboard |
| [[BaSe Hardware rev2]] | Second (also undocumented LEGO) Prototype | BananaPi M1 | None | Breadboard (blue one) |
| [[Base Hardware rev3a]] | Made of 3D Printing Parts | Raspberry Pi 4 | None | BaSe Power V3.0 (not manufactured), BaSe HMI V1.0 (also not manufactured) |
| [[Base Hardware rev3b]] | Made of 3D Printing Parts | BananaPi M1 | AtTiny816 | BaSe Power V3.1, BaSe HMI V1.1, BaSe SATA Adapter Carriage V1.1, BaSe SATA Adpater HDD |

## Custom Circuit Boards

This matrix shows which circuit boards fit which hardware revision. Some circuit board data only contain schematics. 

| BaSe Hardware | BaSe Power | BaSe HMI | BaSe SATA Adapter Carriage | BaSe SATA Adapter HDD |
|--|--|--|--|--|
| [[BaSe Hardware rev1]] | https://github.com/M-Welsch/base-pcb-power/releases/tag/v1.1 | - | - | - |
| [[BaSe Hardware rev2]] | https://github.com/M-Welsch/base-pcb-power/releases/tag/v2.0 | - | - | - |
| [[Base Hardware rev3a]] | https://github.com/M-Welsch/base-pcb-power/commit/c65ee835a2b34f967dd11cdc685dcce71c8fc404 | - | - | - |
| [[Base Hardware rev3b]] | https://github.com/M-Welsch/base-pcb-power/releases/tag/v3.2 | https://github.com/M-Welsch/base-pcb-hmi/releases/tag/v1.1 | https://github.com/M-Welsch/base-pcb-sata-adapter-carriage/releases/tag/v1.1 | https://github.com/M-Welsch/base-pcb-sata-adapter-hdd |