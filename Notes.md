# Local vs Domain Accounts

## Windows Domains

A windows domain represents both a security and administrative boundaries within a windows network

Computers and users can be added to or removed from a domain

Joining a computer to a domain means that it must abide by certain rules or policies that are enforced throughout the domain

### Domains will consist of:
* DC
* Member server
* Client Computer

DCs provide central source of security and ADM control to a domain

DCs are main targets of attacks

DCs are categorized by what OS they are running

### User Accounts

each account domain or local is assigned a unique security identifier (SID)

Make sure to distinguish between the user and the account

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/bd40d178-2467-4bf6-8fac-a5ba41bf82b2)

When attackers gain access to a system they want local access

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/6b5503d4-fa49-4c1b-ad2c-6fdde005068e)

use `whoami /user` to see SID on windows or wmic `wmic useraccount get name,sid`

if you have the user account `wmic useraccount where name="USER" get sid`

You cab also use a more detailed version `wmic useraccount where name='%username%' get domain,name,sid` [(Reference)](https://www.thewindowsclub.com/find-security-identifier-sid-of-any-user)

SIDs for ADM windows accounts will always end in 500

Local accounts persist after a computer joins a domain

# Windows Artifacts
## Recycle Bin
### Deleting files in windows

Files sent to Recycle bin
* DRIVE:\RECYCLED(Win 98)
* DRIVE:\RECYCLER(Win 2k, xp, NT)
* DRIVE:\$RECYCLE.BIN(Win Vista, 7)

Win 2k and forward SID folders exist for each user inside recycle bin
* C:\RECYCLER\S-1-5-21-123123-1231213-987654-1001

Shift + End + Delete and if it was deleted remotely it will not be saved in the recycle bin

### Recycle Bin in Windows XP

File name comvention
* D <original drive letter> <#Index> . <original extension>
* Eg: De7.doc = (E drive, 8th file in the recycle bin)

INFO / INFO2 file keeps original file information
* Original file name & path
* File size
* Date and time of deletion
* Drive letter


INFO2 file format
* Info2 header is 20 bytes
* Records are 800 bytes

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/d07359df-7f66-48ce-9e35-873adde12a4b)

### Deleting a files in Windows Bista/7/8

Journal.PDF is split into two files 
* $RV5J5C8.PDF contains the data
* $IV5J5C8.PDF contains the metadata (created when file is deleted)

No info2 file
* Separate metadata files for each deleted file
* $I <6 RANDOM CHAR>.<original extension> = metadata
* $R<6 RANDOM CHAR>.<original extension> = file itself

$I File format

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/ed0fb7ee-1501-44ed-aaf4-8c16f22412dc)

# Forensic Analysis of Cut, Copy, Paste Operations
* File Operations
> * $STANDARD_INFORMATION
> > * for NTFS file system
* Entry Modified Timestamp

## Issue

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/a317143e-5807-483b-b2fb-892dd140aad4)

### Copying a file

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/b4b5a10f-b03e-43b0-ad6e-a48a93fd6f32)

### MFT record is created when file is created with metadata about the file
* More information is stored in the standard information attribute ($SI) in the file

Anti-forensic tools can change the creation date 

# MFT Browser

[Link](https://github.com/kacos2000/MFT_Browser/releases/tag/v.1.0.77.0)

* Used to view all information stored in the MFT Record of a file

### Moving a file

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/0b3bbedc-d921-4c90-ab5d-28f34b74c8fc)

### Modifying/Saving an existing file

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/f103346d-edbd-497b-b0dc-01ed4aa7aa45)

### Accessing a file

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/a3a722a5-cad7-45e1-bb52-d409bf5432fd)

* When a file is opened it will only update the access date every hour

### Accessed Timestamp Caveats
* By default, accessed timestamps do not hcnage in windows 10 if a file is opened
* It can also be enabled\disabled in the registry `NtfsDisableLastAccessUpdate`
* The NTFS file system delays updates to the last access time for a file by up to 1 hour after the last access

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/84c8ac1a-26ab-4b50-964d-4cd35c8b349f)

### Entry Modified Timestamp
* Entry Modified changes whenever anything happens to a file

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/7c6f2090-5ccd-4a9b-a9b9-8725ad55c8be)

MACE and MABC

# DiskExplorer

File > Drive > Evidence Drive

Goto > RootD > Bluename next to wanted file

10$

* body has the dates

![image](https://github.com/Duncanqwe/FOR-230/assets/70866959/2edb5b5c-e7c3-4650-a363-e0fbed4c5b1f)

# Timestamps
## Standard formats for timestamps
* YYYY-MM-DD hh:mm:ss
* MM-DD-YYYY hh:mm:ss
* "Month" DD,

## Converting Times
* Find your local time offset 
> * if your timezone is EST (no daylight saving) then your offset is -5
> * if your timezone is EST (no daylight saving "EDT") then your offset is -4
* Add the offset found to the UTC time to get the local time

Local Time = UTC + (Local Time Offset)

* 24 Hours a Day
* 28/30/31 day a month
* Daylight saving is started or ended

