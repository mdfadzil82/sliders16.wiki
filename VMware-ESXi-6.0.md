VMware Vsphere
  - product suite is a comprehensive collection of products and features that together provide a full array of enterprise virtualization functionality

1. Vmware ESXi
    - Type 1 Hypervisor
            - Install directly on a baremetal device
    - Create and manage virtual guest machines
    - ESX
        - used redhat linux derived service console for the user to interact with the hypervisor
              - SNMP,webserver and firewall
    - ESXi
        - Ultra light foot print - 150Mb
        - vmkernel provide the virtualization functionality
        - managed the vm's access to the underlying physical hardware
              - cpu scheduling
              - memory management
              - virtual switch data processing
     - 1st Layer - VM
     - 2nd Layer - Hypervisor (vmkernel)
     - 3rd Layer - HW (CPU,Memory,Disk)
          
ESXi 6.0 Max
 
Virtual CPU per hosts - 4096
Logical CPU (HT enabled) - 320
Virtual CPU per core - 32
RAM per host - 6TB
