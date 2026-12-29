# Hekate EasyMMC — implementation plan

This document records the source inspection and the proposed safe guided emuMMC workflow.

## Upstream code inspected

- `nyx/nyx_gui/frontend/gui_emummc_tools.c`: Nyx UI, creation prompts, partition selection, and calls into the existing creation routines.
- `nyx/nyx_gui/frontend/fe_emummc_tools.c`: existing file-based and raw-partition dump/copy routines.
- `bootloader/storage/emummc.c`: detection and initialization of file-based and raw emuMMC configurations.
- `README.md`: documents the existing emuMMC creation/manager, SD partition manager, and configuration formats.

## What the existing code already does

The current Nyx flow offers SD File and SD Partition. SD File stores emuMMC data as files on the FAT partition. SD Partition stores it in a raw SD partition and relies on partition-table layout. Both paths already call the existing dump routines and save the emuMMC configuration marker/configuration.

The file-based path writes the BOOT0, BOOT1, and GPP data into the emuMMC folder structure and creates the file-based marker. The raw path writes to a selected raw partition and records the raw sector offset. Hekate's storage layer later detects those markers and initializes the selected emuMMC.

## Proposed EasyMMC guided flow

1. Add a clearly named **Easy emuMMC Setup** entry to the emuMMC tools screen.
2. Inspect SD mount status, filesystem state, existing emuMMC configuration, and free space before offering creation.
3. If a valid emuMMC already exists, offer to open/manage it rather than overwrite it.
4. Recommend **SD File (no repartitioning)** as the default path. Keep raw partition creation available only as an advanced path with an explicit partition-layout warning.
5. Check battery using the existing battery guard, then show source, destination, estimated size, available space, and the exact operation before confirmation.
6. Reuse the existing file-based dump routine rather than implement a second NAND copier.
7. After copying, verify the expected files and marker, save/validate the emuMMC configuration, then show a clear success/failure result and next steps.

## Automation boundary

"Automatic" should mean fewer confusing decisions, not silently making destructive changes. The user must still confirm the source and destination and approve the final write. Do not auto-format, repartition, resize, or overwrite an existing emuMMC. If free-space estimation or validation cannot be trusted, stop and explain why.

## First implementation milestone

Implement the guided SD File path first. Keep the existing advanced creation and management screens available as a fallback. Before changing C source, trace the exact backup-source selection, free-space APIs available in this FatFs version, error paths, and cleanup behavior in the existing dump routine. Build and test the Nyx binary before publishing any release artifact.

## License and attribution

This is an independent GPL-2.0 fork of CTCaer's Hekate. Preserve upstream copyright notices and GPL terms in modified source files.
