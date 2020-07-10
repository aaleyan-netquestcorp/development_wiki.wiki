1. Open ComponentSoftware Document Explorer
    1. Update these repos (they should get downloaded to ```c:\FPGA_Designs```; this directory is mounted on the **Linux build servers** as well)
        1. ```omx3200```
        1. ```NQ_modules```
        1. ```dp800_common_src```
    1. Open the Linux Server and make sure you can see the 3 directories above mounted as per fstab file: 
        1. (for your own reccord) see the fstab entry: ```grep <YOUR_USERNAME> /etc/fstab```
        1. Run this command: ```ls -la ~/FPGA_Designs```
            ```
            drwxr-xr-x 2 root root 0 Jun 12 08:46 dp800_common_src/
            drwxr-xr-x 2 root root 0 Jun 12 08:33 NQ_modules/
            drwxr-xr-x 2 root root 0 Jun 12 08:48 omx3200/
            ```
1. Set up the Vivado Project:
    1. Copy the Project to your:
        ```
        cp -rv /home/petya/FPGA_Designs_proj/omx3200/omx3200_13p_proj \
               /home/<you>/FPGA_Designs_proj/omx3200
        ```
    1. Verify it's all there:
        ```
        ls /home/aaleyan/FPGA_Designs_proj/omx3200/omx3200_13p_proj
        drwxr-xr-x 7 <YOU_USER_NAME> <YOU_USER_NAME> 4096 Jun 15 09:11 omx3200_13p_proj/
        drwxr-xr-x 4 <YOU_USER_NAME> <YOU_USER_NAME> 4096 Jun 12 08:58 omx3200_13p_proj.cache/
        drwxr-xr-x 2 <YOU_USER_NAME> <YOU_USER_NAME> 4096 Jun 12 08:58 omx3200_13p_proj.hw/
        drwxr-xr-x 5 <YOU_USER_NAME> <YOU_USER_NAME> 4096 Jun 12 08:58 omx3200_13p_proj.runs/
        drwxr-xr-x 2 <YOU_USER_NAME> <YOU_USER_NAME> 4096 Jun 12 08:58 omx3200_13p_proj.sim/
        ```
    1. Remove temp files: ```rm -r $(ls | egrep '[[:alnum:]]{16}')```
    1. fix the path: ```sed -i 's/petya/<YOUR_USER_NAME>/g' omx3200_13p_proj.xpr```
1. Launch Vivado and open the project: 
    1. Launch vivado: ```vivado.sh```
    1. Open the project: **File->Open Project**
    1. Modify the number of ports from 8 to 1 to reduce the build time:
        1. Open the **top** file and confirm that the **C_NUM_DATAPATHS** generic is there
        1. Go to **Flow Navigator->Project Manager->Settings->General->Language Options->Generic/Parameters**
            1. Hit **+**
                1. **Name: C_NUM_DATAPATHS**
                1. **Value: 1**
    1. Make sure the **new_constraints.xdc** is removed under **Project Manager->Constraints->constrs_multiboot** (if not , Vivado will let you know by throwing an error during the build.
    1. Launch the build.