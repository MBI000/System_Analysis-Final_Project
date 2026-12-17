FILE: README.md

# Homelab System Analysis & Design

A university System Analysis & Design (SAD) project whose subject is a **real personal homelab**. It is not an enterprise or production system.

## Purpose
Analyse the existing server, derive a Software Requirements Specification (SRS) from real evidence, and model the system with UML artifacts and DFDs.

## System overview
| Item | Value |
|---|---|
| Hardware | HP T430 thin client, 4 GB RAM |
| OS | Debian 13, minimal/headless |
| Hostname / user | `t430-server` / `mbii` |
| Administration | SSH, CasaOS |
| Runtime | Docker |

| Service | Purpose | Known detail |
|---|---|---|
| Nextcloud | Private files | `nextcloud:33.0.3`, ports 10081->80, 10443->443 |
| Jellyfin | Media streaming | `linuxserver/jellyfin` |
| Immich | Photo management | v2.7.2 with PostgreSQL, Redis/Valkey, Machine Learning |
| Tailscale | Remote access | v1.98.3 |

## Requirements methodology
Requirements were recovered from the existing implementation (system inspection, observation, own usage, troubleshooting). No interviews or questionnaires were conducted. See [requirements-gathering](requirements/requirements-gathering.md).

## Artifacts
| Artifact | Location |
|---|---|
| System overview | [docs/system-overview.md](docs/system-overview.md) |
| Gathering, analysis, SRS | [requirements/](requirements/) |
| Use case diagram and descriptions | [use-cases/](use-cases/) |
| Class diagram | [class-diagram/](class-diagram/class-diagram.md) |
| Activity diagrams | [activity-diagrams/](activity-diagrams/) |
| Sequence diagrams | [sequence-diagrams/](sequence-diagrams/) |
| DFD levels 0, 1, 2 | [dfd/](dfd/) |
| Traceability matrix | [traceability/](traceability/requirements-traceability.md) |
| Evidence, gaps, checks | [REVIEW.md](REVIEW.md) |

## Implementation status
- **Deployed:** Debian, SSH, CasaOS, Docker, Nextcloud, Jellyfin, Immich (4 containers), Tailscale.
- **Not yet verified:** end-to-end user workflows (upload, playback, photo backup, remote access to each service).
- **Planned, not implemented:** decoy host with alerts (FR-08, FR-09), modelled and labelled Planned. Also a virtual machine practice lab for VulnHub-style images (FR-10), and RAID 0 / RAID 1 storage (FR-11).

## Limitations
- Items marked `[REAL DATA REQUIRED]` (in diagrams: `[?]`) are unknown or unverified.
- Evidence is currently the author's own record; command output is still to be attached.

## Disclaimer
Personal educational project. No passwords, keys or database files belong in this repository.


FILE: REVIEW.md

# Project Review

## 1) Requirements evidence
All evidence below is the author's record of the system. Attach command output to strengthen it.

| ID | Evidence | Strength |
|---|---|---|
| FR-01 | SSH administration of headless `t430-server` as `mbii` | Stated as used |
| FR-02 | CasaOS and Docker on the host | Stated as used |
| FR-03 | `casaos-user-service`, `/var/lib/casaos/db/user.db`, `o_users`, `MBII` | Configuration detail |
| FR-04 | `nextcloud:33.0.3`, 10081->80, 10443->443 | Deployment only |
| FR-05 | `linuxserver/jellyfin` | Deployment only |
| FR-06 | Immich v2.7.2, four containers | Deployment only |
| FR-07 | Tailscale v1.98.3 | Installation only |
| FR-08, FR-09 | Design model only | None (planned) |
| FR-10 | Owner statement | None (planned) |
| FR-11 | Owner plan | None (planned) |
| CON-01..04 | Hardware, OS, Docker, IP history | Observation |

## 2) Missing real data (most important first)
1. Test results: sign in and upload/download in Nextcloud; play a video in Jellyfin; upload a photo in Immich; reach each service through Tailscale from outside the LAN.
2. Symptom, cause and fix for TR-01 to TR-05.
3. Priority of FR-01 to FR-07.
4. Who uses the services besides the administrator.
5. Storage disks, capacity and volume paths.
6. Ports for CasaOS, Jellyfin, Immich; SSH port and authentication method.
7. Nextcloud database engine; how Tailscale is installed (host or container).
8. Which apps were installed through CasaOS.
9. Screenshots and command output for `docs/evidence/`.
10. Any measured non-functional targets (performance, security, backup).

11. Whether the decoy host is deployed; if so, its software, address, isolation and alert method.

12. Lab hypervisor, network isolation, VM images and whether the T430 can run them alongside the services.

13. RAID disks (count, size, connection), software used and which data each array holds.

## 3) Consistency check
| Check | Result |
|---|---|
| Every FR maps to a use case | Yes, FR-01..11 to UC-01..11 |
| Every use case has a description | Yes |
| Use cases appear in activities and sequences | Yes (UC-02 and UC-03 share AD-02, SD-02) |
| Classes support behaviour | Yes |
| DFD processes match real functions | Yes, P1..P5; P6 to P8 are planned |
| Fictional requirements | None added |
| Unverified behaviour | Present in models, marked `[?]` or `[REAL DATA REQUIRED]` |

## 4) Academic checklist
"Present" means the artifact exists. Items with gaps still need the data in section 2.

- [x] Requirements Gathering & Analysis
- [x] Requirements sources
- [x] Requirements analysis
- [x] SRS (priorities and NFR targets missing)
- [x] Use Case Diagram
- [x] Use Case Descriptions (some steps unverified)
- [x] Class Diagram
- [x] Activity Diagrams
- [x] Sequence Diagrams
- [x] DFD Level 0
- [x] DFD Level 1
- [x] DFD Level 2
- [x] Requirements Traceability Matrix


FILE: activity-diagrams/administrator-management.md

# Activity Diagrams: Administration

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

## AD-01 - Administer server over SSH (UC-01)

```text
          (START)
             |
             v
   +--------------------+
+->| Connect by SSH     |
|  +---------+----------+
|            v
|       < Reachable? >--- no --->[ Check IP address / server ]---+
|            | yes                                              |
|            v                                                  |
|   < Authenticated? >--- no --->[ Access denied ]---> (END)    |
|            | yes                                              |
|            v                                                  |
|  +--------------------+                                       |
|  | Run command        |<---+                                  |
|  +---------+----------+    |                                  |
|            v               |                                  |
|      < More work? >- yes --+                                  |
|            | no                                               |
|            v                                                  |
|     [ Close session ]                                         |
|            |                                                  |
|            v                                                  |
|          (END)                                                |
+---------------------------------------------------------------+
```
**Explanation:** a failed connection leads to checking the address, relevant because the server IP has changed before.

## AD-02 - Manage apps in CasaOS (UC-02, UC-03)

```text
        (START)
           |
           v
 [ Open CasaOS dashboard ]
           |
           v
 [ Enter credentials ]<---------+
           |                    |
           v                    |
     < Valid? >------ no -------+
           | yes
           v
 [ View applications ]
           |
           v
 [ Start / stop / restart [?] ]
           |
           v
 < Succeeded? >--- no --->[ Investigate over SSH (AD-01) [?] ]
           | yes                        |
           v                            v
         (END)                        (END)
```
**Explanation:** sign-in is checked by `casaos-user-service` before any application can be managed.

## AD-07 - Decoy alert handling (UC-08, UC-09) - Planned

```text
 (START)
    |
    v
 [ Intruder connects to decoy ]
    |
    v
 [ Decoy logs attempt ]
    |
    v
 [ Raise alert ]
    |
    v
 [ Administrator reviews log ]
    |
    v
 < Real threat? >--- no --->[ Close alert ]---> (END)
    | yes
    v
 [ Respond [?] ]---> (END)
```
**Explanation:** design only; the response procedure is `[REAL DATA REQUIRED]`.

## AD-08 - Practice lab session (UC-10) - Planned

```text
 (START)
    |
    v
 [ Connect to server ]
    |
    v
 [ Start lab VM ]
    |
    v
 < Started? >--- no --->[ Check resources [?] ]---> (END)
    | yes
    v
 [ Practise and record findings ]
    |
    v
 [ Stop or reset VM ]
    |
    v
 (END)
```
**Explanation:** design only.

## AD-09 - Monitor RAID (UC-11) - Planned

```text
 (START)
    |
    v
 [ Check array status ]
    |
    v
 < Disk failed? >--- no ------------------------------> (END)
    | yes
    v
 < RAID level? >--- 0 --->[ Data lost: recreate and restore from backup [?] ]---> (END)
    | 1
    v
 [ Replace failed disk ]
    |
    v
 [ Rebuild mirror ]
    |
    v
 (END)
```
**Explanation:** only RAID 1 can be repaired without restoring data.


FILE: activity-diagrams/immich-workflow.md

# Activity Diagram: Immich (AD-05, UC-06)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
              (START)
                 |
                 v
        [ Open Immich client [?] ]
                 |
                 v
            [ Sign in [?] ]
                 |
                 v
            < Action? [?] >
             /          \
        upload          browse
          |               |
          v               v
   [ Store file ]   [ Query PostgreSQL ]
          |               |
          v               v
   [ Save metadata ] [ Load photos ]
          |               |
          v               |
   [ Queue job (Redis) ]  |
          |               |
          v               |
   [ ML processing [?] ]  |
          \              /
           v            v
          [ Show photos ]
                 |
                 v
               (END)
```
**Explanation:** the upload branch follows Immich's component design; it still needs confirmation on this server.


FILE: activity-diagrams/jellyfin-workflow.md

# Activity Diagram: Jellyfin (AD-04, UC-05)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
          (START)
             |
             v
     [ Open Jellyfin ]
             |
             v
     [ Sign in [?] ]
             |
             v
   < Library shows media? >--- no --->[ Check library setup [?] ]---> (END)
             | yes
             v
     [ Select item [?] ]
             |
             v
   < Client supports format? [?] >--- no --->[ Transcode [?] ]
             | yes                                  |
             v                                      |
     [ Stream media ]<------------------------------+
             |
             v
           (END)
```
**Explanation:** the library check reflects the real library problem (TR-03). Transcoding load on this hardware has not been measured.


FILE: activity-diagrams/nextcloud-workflow.md

# Activity Diagram: Nextcloud (AD-03, UC-04)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
          (START)
             |
             v
   [ Open Nextcloud :10081 [?] ]
             |
             v
   [ Enter credentials ]
             |
             v
        < Valid? >--- no --->[ Login error ]---> (END)
             | yes
             v
       < Action? [?] >
        /          \
   upload          download / browse
      |                 |
      v                 v
 [ Send file ]    [ Request file ]
      |                 |
      v                 v
 [ Write storage ] [ Read storage ]
      \                /
       v              v
      [ Show result ]
             |
             v
           (END)
```
**Explanation:** covers file access by a user; storage location is `[REAL DATA REQUIRED]`.


FILE: activity-diagrams/remote-access.md

# Activity Diagram: Remote Access (AD-06, UC-07)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
          (START)
             |
             v
        < On home LAN? >--- yes --->[ Use 192.168.1.5 ]----+
             | no                                          |
             v                                             |
     [ Enable Tailscale [?] ]                              |
             |                                             |
             v                                             |
   < Server visible? [?] >--- no --->[ Fail ]---> (END)    |
             | yes                                         |
             v                                             |
     [ Use Tailscale address [?] ]                         |
             |                                             |
             v                                             |
     [ Open SSH or a service ]<----------------------------+
             |
             v
           (END)
```
**Explanation:** Tailscale is only needed away from the LAN.


FILE: class-diagram/class-diagram.md

# Class Diagram

Logical model of the system. Classes are concepts, not containers. `?` = `[REAL DATA REQUIRED]`.

## A) Actors, server and network
```text
+----------------------+
| User                 |
+----------------------+
| - username           |
+----------------------+
| + signIn()           |
| + accessService()    |
+----------+-----------+
           ^
           | inherits
+----------+-----------+   manages      +--------------------------+
| Administrator        | 1 ---------> 1 | Server                   |
+----------------------+                +--------------------------+
| - linuxUser = mbii   |                | - hostname = t430-server |
| - casaosUser = MBII  |                | - ramGB = 4              |
+----------------------+                | - os = Debian 13         |
| + openSshSession()   |                +--------------------------+
| + manageContainer()  |                | + runCommand()           |
+----------------------+                +------------+-------------+
                                                     | 1
                                                     | connected to
                                                     v 1..*
+----------------------+   extends      +--------------------------+
| RemoteConnection     | 0..* -----> 1  | Network                  |
+----------------------+                +--------------------------+
| - provider=Tailscale |                | - lanIP = 192.168.1.5    |
| - version = 1.98.3   |                | - gateway = 192.168.1.1  |
+----------------------+                +--------------------------+
| + connect()          |
| + disconnect()       |
+----------------------+
```
**Explanation:** `^` is generalisation (inheritance); arrows are associations.

## B) Services and data
```text
                         +----------------------+
                         | Server (see A)       |
                         +-----+----------+-----+
                               | 1        | 1
                         hosts |          | has
                               v 1..*     v 1..*
+------------------+     +-----------+   +------------------+
| Database         |     | Service   |   | Storage          |
+------------------+     +-----------+   +------------------+
| - engine         |0..* | - name    |   | - path ?         |
+------------------+<----| - version |-->| - capacity ?     |
| + query()        |    1+-----------+1..*------------------+
+------------------+     | + handle  |   | + read()         |
                         |  Request()|   | + write()        |
                         +-----+-----+   +--------+---------+
                               <> 1               ^
                               |                  | stored in
                               | 1..*             |
                         +-----+---------+        |
                         | Container     |        |
                         +---------------+        |
                         | - name        |        |
                         | - image       |        |
                         | - portMapping?|        |
                         | - status      |        |
                         +---------------+        |
                         | + start()     |        |
                         | + stop()      |        |
                         | + restart()   |        |
                         +---------------+        |
                                                  |
+------------------+     +------------------+     |
| MediaLibrary     |     | PhotoLibrary     |     |
+------------------+     +------------------+     |
| - name ?         |     | - owner ?        |     |
+------------------+     +------------------+     |
| + browse()       |     | + upload()       |     |
| + play()         |     | + browse()       |     |
+--------+---------+     +--------+---------+     |
         |                        |               |
         +------------------------+---------------+
```
**Explanation:** `<>` is composition. Jellyfin provides MediaLibrary and Immich provides PhotoLibrary; both are kept in Storage.

## Relationships and multiplicity
| From | Relationship | To | Multiplicity |
|---|---|---|---|
| Administrator | is a | User | - |
| User | accesses | Service | many to many |
| Administrator | manages | Server | 1 to 1 |
| Server | hosts | Service | 1 to 1..* |
| Server | has | Storage | 1 to 1..* (actual disks ?) |
| Server | connected to | Network | 1 to 1..* |
| RemoteConnection | extends reach of | Network | 0..* to 1 |
| Service | composed of | Container | 1 to 1..* (Immich: 4) |
| Service | uses | Database | 1 to 0..* (Immich: PostgreSQL, Redis/Valkey; Nextcloud ?) |
| Service (Jellyfin) | provides | MediaLibrary | 1 to 0..* ? |
| Service (Immich) | provides | PhotoLibrary | 1 to 0..* ? |
| MediaLibrary, PhotoLibrary | stored in | Storage | each 1..* to 1..* |

No `Backup` class is modelled: there is no evidence of a backup mechanism. Operations are logical behaviour, not source code written for this project.

## C) Intrusion detection (planned)
```text
+----------------+  probes   +----------------+  creates   +----------------+  reviewed by  +----------------+
| Intruder       | 0..* -> 1 | DecoyHost      | 1 -> 0..*  | Alert          | 0..* -> 1     | Administrator  |
+----------------+           +----------------+            +----------------+               +----------------+
| - sourceIP     |           | - address ?    |            | - time         |               | (see A)        |
+----------------+           +----------------+            | - details      |               +----------------+
                             | + logAttempt() |            +----------------+
                             +----------------+
```
**Explanation:** Intruder is deliberately not a subclass of User, because it has no account or permissions.

## D) Cybersecurity lab [planned]
```text
+---------------+  hosts      +------------------+  uses        +----------------+
| Server        | 1 -> 0..*   | LabVM            | 0..* -> 1    | LabNetwork     |
+---------------+             +------------------+              +----------------+
| (see A)       |             | - image          |              | - isolation ?  |
+---------------+             | - status         |              +----------------+
                              +------------------+
                              | + start()        |
                              | + stop()         |
                              | + reset()        |
                              +------------------+
```
**Explanation:** a virtual machine is modelled separately from Container. Design only.

## E)Redundant Array of Independent Disks(RAID storage) [planned]
```text
+----------------+  built into   +------------------+  provides    +----------------+
| Disk           | 2..* -> 1     | RAIDArray        | 1 -> 1       | Storage        |
+----------------+               +------------------+              +----------------+
| - device ?     |               | - level (0 or 1) |              | (see B)        |
| - capacity ?   |               | - status         |              +----------------+
+----------------+               +------------------+
                                 | + create()       |
                                 | + checkStatus()  |
                                 | + replaceDisk()  |
                                 +------------------+
```
**Explanation:** `replaceDisk()` applies to RAID 1 only.


FILE: dfd/level-0.md

# DFD Level 0 - Context Diagram

```text
+---------------+  commands, credentials   +----------------+  files, photos, requests  +--------------+
|               |------------------------->|       0        |<--------------------------|              |
| Administrator |                          |    HOMELAB     |                           |Family Member |
|               |<-------------------------|     SYSTEM     |-------------------------->|              |
+---------------+  output, status          +-------+--------+  files, photos, media     +--------------+
                                                   |  ^
                               device registration |  | peer information
                                                   v  |
                                           +-------+--+-------+
                                           | Tailscale network|
                                           +------------------+
```
**Explanation:** the whole homelab is one process. The Administrator also acts as a Family Member.

## Planned extension
```text
[Intruder] -- probe traffic --> (0 HOMELAB SYSTEM) -- fake response --> [Intruder]
(0 HOMELAB SYSTEM) -- alerts --> [Administrator]
```
**Explanation:** applies once the decoy host exists.


FILE: dfd/level-1.md

# DFD Level 1

`[ ]` external entity, `( )` process, `=D=` data store.

## P1 Server Administration
```text
[Administrator] -- commands, credentials --> (P1 Server Administration) <--> =D1 CasaOS user.db=
[Administrator] <-- output, status -------- (P1 Server Administration) <--> =D2 Container state/config=
```

## P2 File Management, P3 Media, P4 Photos
```text
[Family Member] - file, request ----------> (P2 File Management)  <--> =D3 Nextcloud data [?]=
[Family Member] <- file, result ----------- (P2 File Management)

[Family Member] - play request -----------> (P3 Media Streaming)  <--- =D4 Media files [?]=
[Family Member] <- media stream ----------- (P3 Media Streaming)

[Family Member] - photo, request ---------> (P4 Photo Management) <--> =D5 Photo files [?]=
[Family Member] <- photos ----------------- (P4 Photo Management) <--> =D6 Immich PostgreSQL=
                                            (P4 Photo Management) <--> =D7 Redis/Valkey=
```

## P5 Remote Access
```text
[Tailscale network] -- peer information ----> (P5 Remote Access)
[Tailscale network] <-- device registration -- (P5 Remote Access)
(P5 Remote Access) <-- tunnelled traffic --> P1, P2, P3, P4
```
**Explanation:** each process matches a real function. No storage management activity is implemented today, so current storage appears only as data stores (planned RAID management is P8). P5 carries the other processes' flows for remote clients. Drawing D1-D7 as separate stores is logical; their physical paths are mostly unknown.

## P6 Intrusion Detection (planned)
```text
[Intruder] -- probe --------------> (P6 Intrusion Detection) --> =D8 Decoy logs=
[Intruder] <-- fake response ------ (P6 Intrusion Detection)
[Administrator] <-- alerts, logs -- (P6 Intrusion Detection) <-- =D8 Decoy logs=
```
**Explanation:** the decoy has no data flow to the real service data stores. P6 is not decomposed at level 2 until it is built.

## P7 Cybersecurity Lab (planned)
```text
[Administrator] -- lab commands, test traffic --> (P7 Cybersecurity Lab) <--> =D9 VM images=
[Administrator] <-- results --------------------- (P7 Cybersecurity Lab)
```
**Explanation:** the lab has no planned data flow to the real service data stores.

## P8 Storage Management (planned)
```text
[Administrator] -- array commands --> (P8 RAID Management) <--> =D10 RAID arrays=
[Administrator] <-- array status ---- (P8 RAID Management)
```
**Explanation:** once built, the arrays may hold D3, D4 and D5; the mapping is `[REAL DATA REQUIRED]`.


FILE: dfd/level-2.md

# DFD Level 2

## Process 1 - Server Administration
```text
[Administrator]
   |   ^
   |   +----------- command output ------------------+
   +-- SSH commands --> (1.1 SSH Administration) ----+
   |                           |
   |                           +-- container commands --> (1.3 Container Control) <--> =D2=
   |                                                              ^        |
   +-- credentials --> (1.2 CasaOS Authentication)                |        |
                          |           ^                           |        |
                          | lookup    | user record               |        |
                          v           |                           |        |
                         =D1 user.db (o_users)=                   |        |
                          (1.2) -- authenticated request ---------+        |
[Administrator] <------------------ container status ----------------------+
```
**Explanation:** both routes, SSH and CasaOS, end in container control.

## Process 4 - Photo Management
```text
[Family Member] - photo, request --> (4.1 Immich Server) - photos --> [Family Member]
                                        |      |      |
                       file read/write  |      |      |  metadata read/write
                  =D5 Photo files= <----+      |      +----> =D6 PostgreSQL=
                                               | job
                                               v
                                        =D7 Redis/Valkey=
                                               | job
                                               v
                  (4.1) <-- results -- (4.2 Image Analysis: Machine Learning [?]) <-- image -- (4.1)
```
**Explanation:** jobs are queued and processed by the Immich server, which calls the Machine Learning container.

## Not decomposed
P2 (Nextcloud) and P3 (Jellyfin) are each a single known component. Splitting them would require invented detail: `[REAL DATA REQUIRED]` for their internal storage and database layout.


FILE: docs/system-overview.md

# System Overview

```text
+---------------+        +-----------------------+
|  LAN clients  |------->| Router 192.168.1.1    |
+---------------+        +-----------+-----------+
                                     |
                                     v
+---------------+   +----------------+---------------------------+
| Remote device |   | t430-server  192.168.1.5  (Debian 13)      |
| (Tailscale)[?]|-->|   SSH        Tailscale        CasaOS       |
+---------------+   |   +------------- Docker ----------------+  |
                    |   | Nextcloud   Jellyfin                |  |
                    |   | immich-server   immich-postgres     |  |
                    |   | immich-redis    immich-machine-     |  |
                    |   |                 learning            |  |
                    |   +-------------------------------------+  |
                    +--------------------------------------------+
```
**Explanation:** one physical server on the LAN hosts all services. `[?]` marks a path not yet verified.

## Known history
- A temporary IP `10.42.0.50` was used before the current `192.168.1.5`.
- Static or DHCP-assigned address: `[REAL DATA REQUIRED]`

## CasaOS data
| Item | Value |
|---|---|
| Service | `casaos-user-service` |
| User database | `/var/lib/casaos/db/user.db` |
| Table | `o_users` |
| Administrative user | `MBII` |

## Unknown
Storage disks and capacity, volume paths, Jellyfin and Immich ports, Nextcloud database, Tailscale install method: `[REAL DATA REQUIRED]`


FILE: requirements/SRS.md

# Software Requirements Specification

## 1. Introduction
### 1.1 Purpose
Specify the requirements of the homelab on `t430-server`, as evidenced by its implementation.
### 1.2 Scope
Server administration, application management, file management, media streaming, photo management and remote access. Intrusion detection with a decoy host (FR-08, FR-09) is planned, not implemented. A virtual machine cybersecurity lab (FR-10) is also planned. Hypervisor and network isolation: `[REAL DATA REQUIRED]`.
### 1.3 Definitions
| Term | Meaning |
|---|---|
| Homelab | Personal server environment |
| Headless | No local graphical desktop |
| Container | Isolated application process run by Docker |
| Tailscale | Private VPN built on WireGuard |
| Administrator | Person managing the server |
| Family Member | Person using a hosted service |
### 1.4 References
- [Requirements gathering](requirements-gathering.md)
- [System overview](../docs/system-overview.md)

## 2. Overall Description
### 2.1 Product Perspective
A single self-hosted server on a home LAN (router 192.168.1.1) running third-party applications. The project integrates them; it does not develop them.
### 2.2 Product Functions
FR-01 to FR-07 (current), FR-08 to FR-11 (planned).
### 2.3 User Classes
| Class | Description |
|---|---|
| Administrator | `mbii` (Linux), `MBII` (CasaOS) |
| Intruder | Unauthorised party probing the decoy host (planned) |
| Family Member | Uses Nextcloud, Jellyfin, Immich. Which family members use each service today: `[REAL DATA REQUIRED]` |
### 2.4 Operating Environment
HP T430, 4 GB RAM, Debian 13 headless, Docker, CasaOS.
### 2.5 Constraints
See section 6.
### 2.6 Assumptions
None. Unknowns are marked `[REAL DATA REQUIRED]`.

### 2.7 Planned storage (RAID)
| Level | Behaviour | Disk failure | Usable capacity (equal disks) |
|---|---|---|---|
| RAID 0 | Striping, for speed and capacity | All data lost | Sum of all disks |
| RAID 1 | Mirroring, for redundancy | Survives while one disk works | One disk |

RAID is not a backup: it does not protect against deletion, corruption or malware. Which data goes on each array: `[REAL DATA REQUIRED]`.

## 3. Functional Requirements
| ID | Requirement | Source | Evidence | Priority | Status |
|---|---|---|---|---|---|
| FR-01 | The Administrator shall administer the server over SSH | Actual workflow | SSH used on the headless host | [REAL DATA REQUIRED] | Implemented |
| FR-02 | The system shall let the Administrator manage applications and containers through CasaOS/Docker | Actual system | CasaOS and Docker in use | [REAL DATA REQUIRED] | Implemented |
| FR-03 | CasaOS shall authenticate the administrative user | Actual configuration | `casaos-user-service`, `user.db`, `o_users`, `MBII` | [REAL DATA REQUIRED] | Implemented |
| FR-04 | The system shall provide private file management through Nextcloud | Stated purpose, actual system | `nextcloud:33.0.3`, ports 10081, 10443 | [REAL DATA REQUIRED] | Deployed |
| FR-05 | The system shall provide media streaming through Jellyfin | Stated purpose, actual system | `linuxserver/jellyfin` | [REAL DATA REQUIRED] | Deployed |
| FR-06 | The system shall provide photo management through Immich | Stated purpose, actual system | Immich v2.7.2 and its 4 containers | [REAL DATA REQUIRED] | Deployed |
| FR-07 | The system shall provide remote access through Tailscale | Stated purpose, actual system | Tailscale v1.98.3 | [REAL DATA REQUIRED] | Deployed |
| FR-08 | The system shall expose a decoy host that records intrusion attempts and raises an alert | Owner design plan | Design only | [REAL DATA REQUIRED] | Planned |
| FR-09 | The Administrator shall be able to review alerts and logs | Owner design plan | Design only | [REAL DATA REQUIRED] | Planned |
| FR-10 | The system shall host virtual machines for cybersecurity practice labs (for example VulnHub images) | Owner plan | None yet | [REAL DATA REQUIRED] | Planned |
| FR-11 | The system shall provide RAID 0 and RAID 1 storage arrays that the Administrator can monitor | Owner plan | None yet | [REAL DATA REQUIRED] | Planned |

## 4) Non-Functional Requirements
No measurable performance, security, availability or backup targets have been defined or measured.

| Attribute | Target |
|---|---|
| Performance (for example concurrent streams) | `[REAL DATA REQUIRED]` |
| Security (SSH authentication, HTTPS, firewall) | `[REAL DATA REQUIRED]` |
| Availability | `[REAL DATA REQUIRED]` |
| Backup and recovery | `[REAL DATA REQUIRED]` |

Known limits on quality are listed as constraints in section 6.

## 5) External Interface Requirements
| Interface | Detail |
|---|---|
| SSH | Command line; port and authentication method `[REAL DATA REQUIRED]` |
| CasaOS | Web interface; port `[REAL DATA REQUIRED]` |
| Nextcloud | Host 10081 to container 80; host 10443 to container 443 (HTTPS setup `[REAL DATA REQUIRED]`) |
| Jellyfin | Port and clients `[REAL DATA REQUIRED]` |
| Immich | Port and clients `[REAL DATA REQUIRED]` |
| Tailscale | Client devices `[REAL DATA REQUIRED]` |
| Hardware/network | LAN `192.168.1.5`, router `192.168.1.1` |

## 6) System Constraints
| ID | Constraint | Source |
|---|---|---|
| CON-01 | Runs on an HP T430 with 4 GB RAM, shared by all services | Hardware |
| CON-02 | Debian 13 minimal and headless; no local GUI | Actual configuration |
| CON-03 | Applications are deployed as Docker containers | Actual system |
| CON-04 | LAN address has changed before (10.42.0.50 was temporary) | Observation |

## 7. Requirements Traceability
See [the matrix](../traceability/requirements-traceability.md).


FILE: requirements/requirements-analysis.md

# Requirements Analysis

## Process

```text
+----------------------+
| Raw facts            |  inspection, observation, usage, problems
+----------+-----------+
           v
+----------------------+
| Classify             |  function / constraint / plan / unknown
+----------+-----------+
           v
+----------------------+
| Check evidence       |  no evidence -> [REAL DATA REQUIRED]
+----------+-----------+
           v
+----------------------+
| Assign IDs and status|  FR, NFR, CON
+----------+-----------+
           v
+----------------------+
| SRS + traceability   |
+----------------------+
```
**Explanation:** only facts with a source become requirements; the SRS is the output of this filter.

## Classification
| Fact | Class | Result |
|---|---|---|
| SSH administration | Function | FR-01 |
| CasaOS and Docker app management | Function | FR-02 |
| CasaOS user database and admin account | Function | FR-03 |
| Nextcloud deployed | Function | FR-04 |
| Jellyfin deployed | Function | FR-05 |
| Immich deployed | Function | FR-06 |
| Tailscale installed | Function | FR-07 |
| 4 GB RAM thin client | Constraint | CON-01 |
| Debian 13 headless | Constraint | CON-02 |
| Docker deployment | Constraint | CON-03 |
| LAN addressing behind router | Constraint | CON-04 |
| Decoy host and alerts | Plan in design model | FR-08, FR-09 (Planned) |
| Virtual machine practice lab | Plan | FR-10 (Planned) |
| RAID 0 and RAID 1 | Plan | FR-11 (Planned) |

## Status definitions
- **Implemented:** the component exists and was used for this function.
- **Deployed:** the component exists; the end-to-end workflow is still to be verified.

## Priority
Priority is the owner's decision and has not been stated: `[REAL DATA REQUIRED]`.

- **Planned:** in the owner's design, no implementation yet.


FILE: requirements/requirements-gathering.md

# Requirements Gathering

The system already exists, so requirements were **recovered from the implementation** rather than elicited before building. No interviews, questionnaires or surveys were used.

## Source versus evidence
- **Requirement source:** where the need comes from (the owner's stated purpose, a real workflow, a hardware limit).
- **Implementation evidence:** what shows it was built (a running container, a config value, a file path).

A running container proves deployment. It does **not** prove that a user workflow works.

## Methods
| Method | What was examined | Result |
|---|---|---|
| Existing system inspection | Debian, Docker, CasaOS, network | Host, OS, images, ports, CasaOS database |
| Direct observation | Server and deployed services | Versions (Immich v2.7.2, Tailscale v1.98.3), IP addresses |
| Own usage | Deploying and using the services | Stated purpose of the homelab |
| Troubleshooting | Problems met during setup | See below |

## Troubleshooting records
| ID | Problem | Related | Symptom, cause, fix |
|---|---|---|---|
| TR-01 | CasaOS authentication / user database | FR-03 | `[REAL DATA REQUIRED]` |
| TR-02 | Nextcloud login | FR-04 | `[REAL DATA REQUIRED]` |
| TR-03 | Jellyfin media/library | FR-05 | `[REAL DATA REQUIRED]` |
| TR-04 | Network IP changes (10.42.0.50, 192.168.1.5) | CON-04 | `[REAL DATA REQUIRED]` |
| TR-05 | Headless administration over SSH | FR-01 | `[REAL DATA REQUIRED]` |

## Collecting configuration evidence
Run these on `t430-server`, review the output, and save it under `docs/evidence/`.

```bash
hostnamectl
free -h
lsblk -f
df -h
ip -br a
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}\t{{.Status}}'
docker inspect --format '{{.Name}}: {{range .Mounts}}{{.Source}} -> {{.Destination}}; {{end}}' $(docker ps -q)
systemctl status casaos-user-service --no-pager
tailscale version
tailscale status
sudo ss -tlnp
```

**Redact before committing:** public IPs, Tailscale addresses and account emails, tokens, passwords, `.env` files. Never commit `user.db`.


FILE: sequence-diagrams/immich.md

# Sequence Diagram: Immich (SD-05, UC-06)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
User        immich-server      Photo storage     immich-postgres     immich-redis      immich-ML
 |                |                  |                  |                 |               |
 |-- upload [?] ->|                  |                  |                 |               |
 |                |-- save file ---->|                  |                 |               |
 |                |-- insert metadata ----------------->|                 |               |
 |                |-- queue job ------------------------------------------>|               |
 |<- accepted ----|                  |                  |                 |               |
 |                |<- next job --------------------------------------------|               |
 |                |-- analyse image [?] -------------------------------------------------->|
 |                |<- results [?] ---------------------------------------------------------|
 |                |-- save results -------------------->|                 |               |
 |-- browse [?] ->|                  |                  |                 |               |
 |                |-- query --------------------------->|                 |               |
 |                |<- records --------------------------|                 |               |
 |                |-- read photos -->|                  |                 |               |
 |<- photos ------|                  |                  |                 |               |
```
**Explanation:** the upload response does not wait for background analysis. This reflects Immich's design and needs checking against this install.


FILE: sequence-diagrams/jellyfin.md

# Sequence Diagram: Jellyfin (SD-04, UC-05)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
Family Member             Jellyfin                    Media storage
     |                        |                             |
     |-- open / sign in [?] ->|                             |
     |-- request library ---->|                             |
     |<- item list [?] -------|                             |
     |-- play item [?] ------>|                             |
     |                        |-- read media file --------->|
     |                        |<- media data ---------------|
     |                        |                             |
     |                        | [opt: transcode [?]]        |
     |<- media stream --------|                             |
```
**Explanation:** Jellyfin reads from server storage and streams to the client; transcoding is optional.


FILE: sequence-diagrams/nextcloud.md

# Sequence Diagram: Nextcloud (SD-03, UC-04)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
Family Member           Nextcloud                 Database [?]          File storage
     |                      |                          |                     |
     |-- sign in ---------->|                          |                     |
     |                      |-- check account -------->|                     |
     |                      |<- result ----------------|                     |
     |<- session / error ---|                          |                     |
     |-- upload file [?] -->|                          |                     |
     |                      |-- write file ----------------------------------|
     |                      |-- record metadata ------>|                     |
     |<- confirmation ------|                          |                     |
     |-- download [?] ----->|                          |                     |
     |                      |-- read file ---------------------------------->|
     |                      |<- file data -----------------------------------|
     |<- file --------------|                          |                     |
```
**Explanation:** the database engine used by this Nextcloud install is unknown.


FILE: sequence-diagrams/ssh-management.md

# Sequence Diagrams: Server Management

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

## SD-01 - Administrator, SSH, server, Docker (UC-01)

```text
Administrator        SSH service          Server shell          Docker
      |                   |                     |                  |
      |-- connect ------->|                     |                  |
      |<- auth request ---|                     |                  |
      |-- credentials [?]>|                     |                  |
      |                   |                     |                  |
      |   [alt: valid]    |-- open shell ------>|                  |
      |-- docker ps ----------------------------|----------------->|
      |                   |                     |<- - - - - - - - -|
      |<- container list -----------------------|                  |
      |                   |                     |                  |
      |   [else: invalid] |                     |                  |
      |<- denied ---------|                     |                  |
      |                   |                     |                  |
```
**Explanation:** the command is typed in the shell session, which calls Docker and returns its output.

## SD-02 - CasaOS sign-in and app control (UC-02, UC-03)

```text
Administrator        CasaOS web        casaos-user-service      user.db           Docker
      |                  |                     |                   |                 |
      |-- credentials -->|                     |                   |                 |
      |                  |-- verify ---------->|                   |                 |
      |                  |                     |-- read o_users -->|                 |
      |                  |                     |<- user record ----|                 |
      |                  |<- accept / reject --|                   |                 |
      |<- dashboard -----|                     |                   |                 |
      |-- action [?] --->|                     |                   |                 |
      |                  |-- container request ----------------------------------- ->|
      |                  |<- new state ----------------------------------------------|
      |<- status --------|                     |                   |                 |
```
**Explanation:** app actions occur only after an accepted sign-in. Internal CasaOS calls are simplified.

## SD-07 - Intrusion alert (UC-08, UC-09) - Planned

```text
Intruder              Decoy host               Log / alert store         Administrator
    |                      |                           |                        |
    |-- probe ------------>|                           |                        |
    |<- fake response -----|                           |                        |
    |                      |-- record attempt -------->|                        |
    |                      |                           |-- alert [?] ---------->|
    |                      |                           |<- read logs -----------|
    |                      |                           |-- log entries -------->|
```
**Explanation:** design only; the alert channel is `[REAL DATA REQUIRED]`.

## SD-08 - Practice lab session (UC-10) - Planned

```text
Administrator          Server              Hypervisor [?]          Lab VM
    |                    |                       |                    |
    |-- connect -------->|                       |                    |
    |-- start lab ------>|-- start VM ---------->|                    |
    |                    |                       |-- boot ----------->|
    |-- test traffic [?] ------------------------------------------->|
    |<- responses ----------------------------------------------------|
    |-- stop / reset --->|-- stop VM ----------->|                    |
    |                    |                       |-- shut down ------>|
```
**Explanation:** design only; the access path to the VM is `[REAL DATA REQUIRED]`.

## SD-09 - Create and check an array (UC-11) - Planned

```text
Administrator          Server shell           RAID software [?]         Disks
    |                      |                         |                    |
    |-- create array ----->|                         |                    |
    |                      |-- build level 0 or 1 -->|                    |
    |                      |                         |-- write layout --->|
    |                      |<- array ready ----------|                    |
    |-- check status ----->|                         |                    |
    |                      |-- query --------------->|                    |
    |                      |<- healthy / degraded ---|                    |
    |<- status ------------|                         |                    |
```
**Explanation:** design only.


FILE: sequence-diagrams/tailscale.md

# Sequence Diagram: Remote Access (SD-06, UC-07)

`[?]` = `[REAL DATA REQUIRED]`: expected behaviour, not yet verified.

```text
Remote device          Tailscale coordination        t430-server            Service
     |                            |                        |                    |
     |                            |<-- register keys ------|                    |
     |-- sign in [?] ------------>|                        |                    |
     |<- peer information --------|                        |                    |
     |                            |                        |                    |
     |== encrypted WireGuard tunnel (direct or relayed) ==>|                    |
     |-- service request [?] ----------------------------->|                    |
     |                            |                        |-- forward -------->|
     |                            |                        |<- response --------|
     |<- response -----------------------------------------|                    |
```
**Explanation:** the coordination server exchanges keys and peer information; application data travels in the tunnel, not through that server.


FILE: traceability/requirements-traceability.md

# Requirements Traceability Matrix

| Req | Use Case | Description | Classes | Activity | Sequence | DFD |
|---|---|---|---|---|---|---|
| FR-01 | UC-01 | UC-01 | Administrator, Server, Network | AD-01 | SD-01 | P1 (1.1) |
| FR-02 | UC-02 | UC-02 | Administrator, Service, Container | AD-02 | SD-02 | P1 (1.3) |
| FR-03 | UC-03 | UC-03 | Administrator, Database | AD-02 | SD-02 | P1 (1.2) |
| FR-04 | UC-04 | UC-04 | User, Service, Container, Storage | AD-03 | SD-03 | P2 |
| FR-05 | UC-05 | UC-05 | User, Service, Container, MediaLibrary, Storage | AD-04 | SD-04 | P3 |
| FR-06 | UC-06 | UC-06 | User, Service, Container, Database, PhotoLibrary, Storage | AD-05 | SD-05 | P4 |
| FR-07 | UC-07 | UC-07 | RemoteConnection, Network | AD-06 | SD-06 | P5 |
| FR-08 (Planned) | UC-08 | UC-08 | Intruder, DecoyHost, Alert | AD-07 | SD-07 | P6 |
| FR-09 (Planned) | UC-09 | UC-09 | Administrator, Alert | AD-07 | SD-07 | P6 |
| FR-10 (Planned) | UC-10 | UC-10 | Administrator, Server, LabVM, LabNetwork | AD-08 | SD-08 | P7 |
| FR-11 (Planned) | UC-11 | UC-11 | Administrator, Disk, RAIDArray, Storage | AD-09 | SD-09 | P8 |

## Constraints
| ID | Reflected in |
|---|---|
| CON-01 | Server.ramGB |
| CON-02 | Server.os, UC-01 |
| CON-03 | Container, UC-02 |
| CON-04 | Network, AD-01 |


FILE: use-cases/use-case-descriptions.md

# Use Case Descriptions

Steps marked `[REAL DATA REQUIRED]` describe behaviour not yet verified on this server.

## UC-01 - Administer Server via SSH

| Field | Description |
|---|---|
| Use Case ID | UC-01 |
| Name | Administer Server via SSH |
| Primary Actor | Administrator |
| Secondary Actors | None |
| Goal | Manage the headless server |
| Preconditions | Server powered on and reachable; SSH service running; account `mbii` |
| Trigger | Administrator needs to check or change the server |
| Main Success Scenario | 1. Administrator opens an SSH client<br>2. Connects to `mbii@192.168.1.5`<br>3. Server authenticates (method [REAL DATA REQUIRED])<br>4. Administrator runs commands, including Docker commands<br>5. Server returns output<br>6. Administrator ends the session |
| Alternative Flows | Connect through a Tailscale address (UC-07) [REAL DATA REQUIRED] |
| Exception Flows | Authentication fails: access denied. Address changed: connection fails until the new address is used |
| Postconditions | Session closed; any changes remain on the server |
| Source/Evidence | SSH administration; hostname, user, IP; TR-05 |

## UC-02 - Manage Apps in CasaOS

| Field | Description |
|---|---|
| Use Case ID | UC-02 |
| Name | Manage Apps in CasaOS |
| Primary Actor | Administrator |
| Secondary Actors | Docker |
| Goal | View and control deployed applications |
| Preconditions | Includes UC-03; CasaOS and Docker running |
| Trigger | Administrator opens the CasaOS dashboard |
| Main Success Scenario | 1. Perform UC-03<br>2. CasaOS shows applications<br>3. Administrator selects an application<br>4. Administrator starts, stops or restarts it [REAL DATA REQUIRED]<br>5. Docker performs the action<br>6. CasaOS shows the new state |
| Alternative Flows | Manage containers with Docker commands over SSH (UC-01) |
| Exception Flows | Container fails to start: [REAL DATA REQUIRED] |
| Postconditions | Application is in the requested state |
| Source/Evidence | CasaOS and Docker on the host; which apps were installed through CasaOS [REAL DATA REQUIRED] |

## UC-03 - Sign in to CasaOS

| Field | Description |
|---|---|
| Use Case ID | UC-03 |
| Name | Sign in to CasaOS |
| Primary Actor | Administrator |
| Secondary Actors | casaos-user-service |
| Goal | Authenticate to the dashboard |
| Preconditions | CasaOS running; account `MBII` exists |
| Trigger | Dashboard is opened without a session |
| Main Success Scenario | 1. Administrator opens the CasaOS web page<br>2. Enters username and password<br>3. `casaos-user-service` checks `o_users` in `user.db`<br>4. Dashboard is shown |
| Alternative Flows | Existing session skips sign-in [REAL DATA REQUIRED] |
| Exception Flows | Sign-in fails: see TR-01, details [REAL DATA REQUIRED] |
| Postconditions | Administrator has a CasaOS session |
| Source/Evidence | Service name, database path, table, user; TR-01 |

## UC-04 - Manage Files in Nextcloud

| Field | Description |
|---|---|
| Use Case ID | UC-04 |
| Name | Manage Files in Nextcloud |
| Primary Actor | Family Member |
| Secondary Actors | None |
| Goal | Store and retrieve private files |
| Preconditions | Nextcloud container running; user has an account |
| Trigger | User opens Nextcloud |
| Main Success Scenario | 1. User opens `http://192.168.1.5:10081` [REAL DATA REQUIRED]<br>2. Signs in<br>3. Uploads, browses or downloads a file [REAL DATA REQUIRED]<br>4. Nextcloud reads or writes storage<br>5. Result is shown |
| Alternative Flows | Use a mobile or desktop client [REAL DATA REQUIRED] |
| Exception Flows | Login fails: TR-02, details [REAL DATA REQUIRED] |
| Postconditions | File changes are stored |
| Source/Evidence | `nextcloud:33.0.3`, port mapping |

## UC-05 - Stream Media with Jellyfin

| Field | Description |
|---|---|
| Use Case ID | UC-05 |
| Name | Stream Media with Jellyfin |
| Primary Actor | Family Member |
| Secondary Actors | None |
| Goal | Play media from the server |
| Preconditions | Jellyfin running; media library configured [REAL DATA REQUIRED] |
| Trigger | User opens Jellyfin |
| Main Success Scenario | 1. User opens Jellyfin (port [REAL DATA REQUIRED])<br>2. Signs in [REAL DATA REQUIRED]<br>3. Selects a media item [REAL DATA REQUIRED]<br>4. Jellyfin reads the file<br>5. Media plays on the client [REAL DATA REQUIRED] |
| Alternative Flows | Server transcodes if the client cannot play the format [REAL DATA REQUIRED] |
| Exception Flows | Library or media not shown: TR-03, details [REAL DATA REQUIRED] |
| Postconditions | Playback ends |
| Source/Evidence | `linuxserver/jellyfin` |

## UC-06 - Manage Photos with Immich

| Field | Description |
|---|---|
| Use Case ID | UC-06 |
| Name | Manage Photos with Immich |
| Primary Actor | Family Member |
| Secondary Actors | None |
| Goal | Store and browse photos |
| Preconditions | Four Immich containers running; user has an account [REAL DATA REQUIRED] |
| Trigger | User opens Immich |
| Main Success Scenario | 1. User opens the Immich web or mobile client [REAL DATA REQUIRED]<br>2. Signs in [REAL DATA REQUIRED]<br>3. Uploads or browses photos [REAL DATA REQUIRED]<br>4. Server stores files and records metadata in PostgreSQL<br>5. Background jobs use Redis/Valkey and Machine Learning [REAL DATA REQUIRED]<br>6. Photos are shown |
| Alternative Flows | Automatic phone backup [REAL DATA REQUIRED] |
| Exception Flows | A required container is down: [REAL DATA REQUIRED] |
| Postconditions | Photos and metadata are stored |
| Source/Evidence | Immich v2.7.2 and containers |

## UC-07 - Access Server Remotely

| Field | Description |
|---|---|
| Use Case ID | UC-07 |
| Name | Access Server Remotely |
| Primary Actor | Administrator or Family Member |
| Secondary Actors | Tailscale network |
| Goal | Reach the server from outside the LAN |
| Preconditions | Server and client signed in to the same tailnet [REAL DATA REQUIRED] |
| Trigger | User is away from the LAN and needs the server |
| Main Success Scenario | 1. User enables Tailscale on the client [REAL DATA REQUIRED]<br>2. Client and server join the private network<br>3. User opens a service or SSH on the Tailscale address [REAL DATA REQUIRED]<br>4. Server responds through the encrypted tunnel |
| Alternative Flows | On the LAN, use `192.168.1.5` directly |
| Exception Flows | Server offline or client signed out: connection fails |
| Postconditions | Remote session established |
| Source/Evidence | Tailscale v1.98.3; tested remote services [REAL DATA REQUIRED] |

## UC-08 - Probe Decoy Host (Planned)

| Field | Description |
|---|---|
| Use Case ID | UC-08 |
| Name | Probe Decoy Host (Planned) |
| Primary Actor | Intruder |
| Secondary Actors | None |
| Goal | (Intruder) find a weak target; (system) detect the attempt |
| Preconditions | Decoy host deployed and isolated from real services [REAL DATA REQUIRED] |
| Trigger | A connection reaches the decoy |
| Main Success Scenario | 1. Intruder scans or connects to the decoy<br>2. Decoy responds as a fake target<br>3. Decoy logs the attempt<br>4. An alert is raised |
| Alternative Flows | [REAL DATA REQUIRED] |
| Exception Flows | [REAL DATA REQUIRED] |
| Postconditions | The attempt is recorded |
| Source/Evidence | Owner design model (use case slide). No implementation evidence |

## UC-09 - Review Alerts and Logs (Planned)

| Field | Description |
|---|---|
| Use Case ID | UC-09 |
| Name | Review Alerts and Logs (Planned) |
| Primary Actor | Administrator |
| Secondary Actors | None |
| Goal | Investigate suspicious activity |
| Preconditions | Logging in place [REAL DATA REQUIRED] |
| Trigger | An alert is raised |
| Main Success Scenario | 1. Administrator opens the alert<br>2. Reviews source, time and actions in the log<br>3. Decides on a response |
| Alternative Flows | [REAL DATA REQUIRED] |
| Exception Flows | [REAL DATA REQUIRED] |
| Postconditions | Event is reviewed |
| Source/Evidence | Owner design model (use case slide). No implementation evidence |

## UC-10 - Practice on Vulnerable Lab VM (Planned)

| Field | Description |
|---|---|
| Use Case ID | UC-10 |
| Name | Practice on Vulnerable Lab VM (Planned) |
| Primary Actor | Administrator |
| Secondary Actors | Hypervisor [REAL DATA REQUIRED] |
| Goal | Practise cybersecurity skills on intentionally vulnerable machines, such as VulnHub images |
| Preconditions | Virtual machine host set up; lab image imported; lab network isolation [REAL DATA REQUIRED] |
| Trigger | Administrator wants a practice session |
| Main Success Scenario | 1. Administrator connects to the server<br>2. Starts a lab VM<br>3. Tests it from an attacking machine [REAL DATA REQUIRED]<br>4. Records findings<br>5. Shuts down or resets the VM |
| Alternative Flows | Restore a snapshot and repeat [REAL DATA REQUIRED] |
| Exception Flows | VM does not start, for example not enough memory [REAL DATA REQUIRED] |
| Postconditions | Lab VM is stopped or reset |
| Source/Evidence | Owner statement of the planned lab. No implementation evidence |

## UC-11 - Redundant Array of Independent Disks(RAIDStorage) (Planned)

| Field | Description |
|---|---|
| Use Case ID | UC-11 |
| Name | Manage RAID Storage (Planned) |
| Primary Actor | Administrator |
| Secondary Actors | RAID software [REAL DATA REQUIRED] |
| Goal | Create and monitor a RAID 0 array and a RAID 1 array |
| Preconditions | At least two disks for each array; data on them backed up, because creating an array erases it |
| Trigger | Administrator sets up or checks storage |
| Main Success Scenario | 1. Administrator connects over SSH<br>2. Selects the member disks<br>3. Creates the array<br>4. Creates a file system and mounts it<br>5. Checks array status |
| Alternative Flows | RAID 1: replace a failed disk and rebuild |
| Exception Flows | RAID 1: one disk fails, the array runs degraded. RAID 0: one disk fails, the whole array is lost |
| Postconditions | Array is mounted and its status known |
| Source/Evidence | Owner plan. No implementation evidence |


FILE: use-cases/use-case-diagram.md

# Use Case Diagram

```text
        +-------------------------- is a (generalisation) ----------------------------------+
        |                                                                                   |
        |                                                                                   |
        |           +----------------------------------------------------------+            |
        |           |                     HOMELAB SYSTEM                       |            |
        |           |                                                          |            |
        |           |  (UC-01 Administer Server via SSH) ---------------------------+       |
        |           |                                                          |    |       |
        |           |  (UC-02 Manage Apps in CasaOS) -------------------------------+       O
        |           |              :                                           |    +------/|\
        |           |              : <<include>>                               |    |      / \
        |           |              v                                           |    | Administrator
        |           |  (UC-03 Sign in to CasaOS)                               |    |
        |           |                                                          |    |
        v           +- (UC-04 Manage Files in Nextcloud)                       |    |
        O           |                                                          |    |
       /|\ ---------+- (UC-05 Stream Media with Jellyfin)                      |    |
       / \          |                                                          |    |
  Family Member     +- (UC-06 Manage Photos with Immich)                       |    |
                    |                                                          |    |
                    +- (UC-07 Access Server Remotely) ------------------------------------ Tailscale
                    |                                                          |    |      network
                    |                                                          |    |
                    |  (UC-10 Practice on Lab VM) <<planned>> ----------------------+
                    |                                                          |    |
                    |  (UC-11 Manage RAID Storage) <<planned>> ---------------------+
                    |                                                          |    |
                    |  (UC-09 Review Alerts and Logs) <<planned>> ------------------+
                    |              ^                                           |
                    |              : triggers alert                            |
                    |              :                                           |            O
                    |  (UC-08 Probe Decoy Host) <<planned>> ------------------------------ /|\
                    |                                                          |           / \
                    +----------------------------------------------------------+        Intruder
```

## Associations
| Actor | Use cases |
|---|---|
| Administrator | UC-01, UC-02, UC-03, plus everything a Family Member can do |
| Family Member | UC-04, UC-05, UC-06, UC-07 |
| Tailscale network (secondary) | UC-07 |
| Intruder (planned, hostile) | UC-08 |
| Administrator (planned) | UC-09, UC-10, UC-11 |

**Explanation:** the Administrator is a specialised Family Member. The one include exists because the CasaOS dashboard requires a sign-in. UC-07 is an alternative network path, not a mandatory step of the other use cases, so no include or extend is drawn for it. Remote access by users other than the Administrator is `[REAL DATA REQUIRED]`.

**Planned part:** UC-08 to UC-11 come from the owner's plans and are not yet implemented. "triggers alert" is a dependency, not include or extend.
