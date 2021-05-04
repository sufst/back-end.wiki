Items in brackets `()` refers to a button you should click.
If you already have the VM installed go to step 14.

1. Download [Ubuntu Server 18.04.5](https://ubuntu.com/download/server) (should be a .iso file).
2. Download [Virtual Box](https://www.virtualbox.org/).
3. Create a new Ubuntu 64-bit Virtual-Machine in Virtual Box.
    1. New.
    2. (expert mode)
    3. Set name -> sufst.
    4. Type -> Linux.
    5. Version -> Ubuntu 64-bit.
    6. Memory size -> >=2048MB.
    7. Create a virtual hard disk.
    8. (create)
    9. File size -> >=10.00GB
    10. Hard disk file type -> VDI
    11. Storage on physical disk -> Dynmanically allocated.
    12. (create).
4. (Settings) on the new VM.
5. (Network).
6. Attached to -> Bridged Adapter.
7. Name -> MAKE SURE IT IS YOUR LOCAL ADAPTER.
8. (Start) the VM.
9. (Select start-up disk) menu should appear.
    1. Chose the Ubuntu Server 18.04.5 .iso file downloaded in step 1.
10. (Start)
11. Go through the Ubuntu server install.
    1. Most screens are straightforward.
    2. Configure a guided storage layout -> Set up this disk as an LVM group.
    3. Profile setup -> Rest of the guide assumes you put `sufst` for all fields.
    4. Install OpenSSH server -> Mark to install.
    5. The install of security updates may take a while...
12. (Reboot) [will appear once all updates are complete].
13. On reboot it will say `Please remove the installation medium`.
    1. Restart the VM [(machine) -> (reset) -> (Reset)].
14. Wait for VM to start [Should be a screen that starts with `Ubuntu 18.04.5 LTS sufst tty1`].

