1. Open ComponentSoftware Document Explorer
    1. Update (they should get downloaded to c:\FPGA_Designs; this directory is mounted on the Linux servers as well)
        1. ```Omx3200```
        1. ```NQ_modules```
        1. ```dp800_common_src```
    1. Open the Linux Server and make sure you can see the 3 directories above mounted as per fstab file: 
        1. (for your own reccord) fstab entry: ```//<YOUR_WORKSTATION_IP>/FPGA_Designs /home/aaleyan/FPGA_Designs cifs guest,username=guest,noauto,x-systemd.automount,user,ro,_netdev 0 0```
        1. Run this command: ```ls -la ~/FPGA_Designs```
            ```
            drwxr-xr-x  2 root    root       0 Jun 12 08:46 dp800_common_src/
            drwxr-xr-x  2 root    root       0 Jun 12 08:33 NQ_modules/
            drwxr-xr-x  2 root    root       0 Jun 12 08:48 omx3200/
            ```
