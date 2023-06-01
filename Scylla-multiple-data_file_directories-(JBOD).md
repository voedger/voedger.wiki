## JBOD

Scylla does NOT support JBOD (Just a Bunch Of Disks), ref [FAQ](https://docs.scylladb.com/stable/faq.html#can-i-use-jbod-and-not-use-raid0):

![image](https://github.com/voedger/voedger/assets/11589750/c83dc7dd-9517-4b70-b1ab-b12e19fdfa34)

[Discussion](https://github.com/scylladb/scylladb/issues/830) about problem

Use [RAID0 ](https://en.wikipedia.org/wiki/Standard_RAID_levels)instead:

![image](https://github.com/voedger/voedger/assets/11589750/c01795a0-d851-445a-8ffe-0340884e344f)

## How to extend storage

- Mount bigger storage
- Stop node
- Copy files from the existing storage to the new one
- Change data_file_directories parameter so that it points to the new storage
- Start node
