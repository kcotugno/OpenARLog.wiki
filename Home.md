# Current Progress

**Designing Program and Data Structure**

## Overview

Following the initial README commits, much works has been put into designing the structure for two different database. Also the UI design has also been coming along.

## Databases

### Type Database

SQLite will be used for the storage of ADIF types information and static data. The ADIF standard (provided here: <http://www.adif.org/304/ADIF_304.htm>) defines several different enumerations of values for certain ADIF compliant fields. Each of these enumerations will be stored and shipped with the program in a SQLite database. This data will be used to populate certain combo boxes in the logging interface. Each enumeration will be a table.

Any persistent data added in the future will be stored in this database file.

### Log Database

SQLite will also be used to store the QSOs of the logging station. The fields which will be included in this table are still being worked out but obviously the basics will be included, e.g., callsign, band, and mode. This database file will also store the logging station's information.

### UI Design

The UI will be designed to be as simple and compact as possible, nothing elaborate or bloated. The first commit will the basics which will be need to use the software for logging. More features will be added as the project matures.

## Further Technical Details

The program will be written in C# using WPF for the UI, and SQLite for data storage.

73s,

KI6LOQ
