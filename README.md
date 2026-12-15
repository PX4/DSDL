DroneCAN DSDL definitions
=========================

This repository contains the DSDL definitions of the standard DroneCAN
messages and services.

This DSDL is based on DroneCAN v1

For information about the Message type IDs (including how the unqiue IDs are allocated), see [**id distribution**](https://dronecan.github.io/Specification/5._Application_level_conventions/#id-distribution)

Message ID
----------

For broadcast messages the following should be used:

 - [0, 20000) Standard message types
 - [20000, 21000) Vendor-specific message types
 - [21000, 65536) Reserved for future use

For service types, the following should be used:

 - [0, 100) Standard service types
 - [100, 200) Reserved for future use
 - [200, 256) Vendor-specific service types

Vendor ID allocations
---------------------

Every ID in the vendor ranges belongs to exactly one namespace, and ranges
never overlap. The tables list the IDs defined in this repository and the
blocks that were reserved on request. Unused IDs in a reserved block belong to
that namespace.

Use a standard message where one fits. Autopilots are not required to support
vendor messages, so data of general interest should become a standard message
instead.

To reserve IDs, the namespace owner opens a PR that adds a row to these tables.
New blocks go next to the owner's existing IDs where possible. Otherwise they go
into a free gap, placed so that larger free ranges stay intact. Projects get up
to 100 message IDs, companies up to 20. These are default sizes. A larger or
additional block can be requested with a reason.

### Message types

| Range                          | Namespace           | Owner     | Type    |
|--------------------------------|---------------------|-----------|---------|
| 1033, 1035, 1038, 1039, 1332 * | com.tmotor.*        | T-Motor   | Company |
| 2018, 2019 *                   | com.himark.*        | Himark    | Company |
| 20000 - 20007                  | ardupilot.*         | ArduPilot | Project |
| 20009                          | mppt.*              | ArduPilot | Project |
| 20010 - 20012                  | ardupilot.*         | ArduPilot | Project |
| 20013                          | com.hobbywing.*     | HobbyWing | Company |
| 20020                          | com.volz.*          | Volz      | Company |
| 20030 - 20035                  | dronecan.remoteid.* | DroneCAN  | Project |
| 20050 - 20052                  | com.hobbywing.*     | HobbyWing | Company |
| 20100                          | com.hobbywing.*     | HobbyWing | Company |
| 20200                          | com.hex.*           | Hex       | Company |
| 20300                          | cuav.*              | CUAV      | Company |
| 20305 - 20306                  | com.xacti.*         | Xacti     | Company |
| 20402, 20407                   | com.xacti.*         | Xacti     | Company |
| 20500                          | ardupilot.*         | ArduPilot | Project |
| 20540 - 20549                  | ion.*               | Ion       | Company |
| 20554                          | com.xacti.*         | Xacti     | Company |
| 20790                          | ardupilot.*         | ArduPilot | Project |
| 20800 - 20899                  | px4.*               | PX4       | Project |
| 20900 - 20919                  | com.auterion.*      | Auterion  | Company |
| 21910 *                        | ardupilot.*         | ArduPilot | Project |

\* Outside the vendor range [20000, 21000). Listed so these IDs are not reused.

### Service types [200, 256)

| Range     | Namespace       | Owner     |
|-----------|-----------------|-----------|
| 210 - 217 | com.hobbywing.* | HobbyWing |
| 240       | mppt.*          | ArduPilot |
| 241 - 242 | com.hobbywing.* | HobbyWing |

* [**DroneCAN website**](http://dronecan.org)
