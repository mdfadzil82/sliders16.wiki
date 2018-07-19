Vsphere a comprehensive collections of products and features that together provide a full array of enterprise virtualization functionality

ESXi 
  - Type 1 Hypervisor
   - software to deploy and manage virtual machine
   - Install directly on a bare metal device
  - VMkernel implements the core functionality of the virtualization layer
    - manage VM's access to the underlying physical HW layer 
      - CPU scheduling, memory management, Virtual Switch data processing
  - Ultra small footprint

Vshphere 6 
 Maximum virtual CPU per host: 4096
 Logical CPU (HT enable) 320
 Virtual CPU per core: 32
 Host RAM: 6TB

Vcenter server
 - centralize management tool for ESxi hosts and respective VMs
 - deploy,monitor,manage,automate and secure a virtual environment in a centralize manner
 - for scalability, leverage on backend DB (SQL,Oracle,PostgredSQL) to store data about all the ESXi hosts and VMs

COnfiguration management component of VCenter
 - VM templates
 - VM customization
 - Rapid provisioning and deployment of VMs
 - Role based access control
 - Fine grained resource allocation control

Advance Features
 - vmotion, drs, HA, FT

Enhance vmotion compatibility
 - allows to vmotion VMs from one host to another host of different CPU type
   (AMD/INTEL)

Host profiles
 - reference existing ESXi hosts configuration
 - implement the profiles across multiple esxi hosts in a cluster for consistency
 - identify incorrect and missing configuration

Network I/O control
- provide QOS for different type of traffic
- Partition of the physical network bandwidth

Storage I/O control
- Provide QOS by ensuring critical application received adequate resources during time of congestion
- Set storage I/O limit and priority
- settings is enforce cluster wide

Distributed switch
 - central interface to manage and configure vm's network

Storage DRS
 - automatic distribution of storage resources to balance the utilization across datastores in a cluster

Vcenter Server Standard 
Vcenter Server essentials

VCenter Update Manager
- Add on package to Vcenter
- ensure the ESxi hosts and VM are patch with the latest updates
- scan to identify ESXi hosts / VMs that does not comply to the latest update
- Automate the patching
- set user define rules to find out of date systems

Vsphere vrealize orchestrator
- it is a workflow automation engine that is install automaticlaly when a vcenter is avaialble
- workflow can be complex or easy

Features

VSphere Virtural Symmetric multiprocessing
- Allow to creeate vm with multiple processors
- VMs can have multiple virtual processor sockets or cores

Vmotion & Storage VMotion
- Migration of VM online without any disruption from one host to another host
- migrate the VM cpu and memory footprint

Storage VMotion
- Migrate VM's store or vdisk to a different datastore
- No downtime

Distributed Resource scheduler
 - leverage on vmotion
 - a service that automatically distribute resources across multiple esxi hosts configured in a cluster
 - prevent resource contention by balancing the resource utilization
 - Cluster - agggregate all cpu and memory resources to a shared pool

 - Intelligent placement of VM
   - Place the VM in the host that is suitable to run it
   - Ensure the VM received the required HW while ensuring no resource contention
   - peform vmotion to balacnce the resources


Storage DRS
 - leverage on storage vmotion
 - automatic distribution of storage utilization in terms of capacity and performance across datastores in a cluster
 - place the vm storage in the datastore based on the storage utilization
 - Balance the storage utilization based on storage capacitity and latency threshold

Policy Based Storage
- define VMs storage to be located in a storage that meets its reuqirements in terms of avaialblity, peformance, capacity and redundancy
- vm storage profile
  - define the storage requierment for the vm to run
  - datastores that meets the requirement complys to the profile

Storage array capabilities leveraging Vsphere storage awareness API
  - provide the attributes of the storage 
   - define by storage array or vsphere adminisrator

Vsphere HA
 - Automatically restart a VM on another host if the current host fails
 - minimal downtime of 3 mins

Vsphere Ft
 - run a mirrored secondary VM on a different host
 - kept at a lockstep and sync imemdiately
 - able to take over immediately
 - FT CPU -4 VCPU

Vsphere storage APIS for data protection and VMware Data protection
- APIS used by 3rd party vendors to create backsoftware
- It is backup software by VMware

VSAN
 - use local storage as vsan
 - minimum 3 nodes
 - up to 32 nodes
 - using SSD due to better I/O performance

Vsphere replication
 - replicate a vm via block copy from one site to another site

Vsphere flash read cache
 - using ssd as read cache for vm
 - assign ssd cache space to the VM to improve read performance

Vsphere Standard
1. License per CPU
2. vmotion (vswitch)
3. storage vmotion
4. hot add
5 virtual volume
6. content library
7. Storage policy based management
8. Vsphere replicaiton
9. vshield endpoint
10. FT (2vcpu)
11.HA


Enterprise
2. vmotion (vswitch,vcenter,long distance)
3. reliable memory
4. Big data
5. DRS

Eneterprise plus

Enterprise plus OM

consistent management
Inteligent operation
operations automation
Workload balancing

Chapter  2 

Type of Server
- review the vmware compatibility site
- Blade / Rack
- Half height/ full height
- number of Us
- PCI slots
- ram and cpu sizing

Type of storage
- vmware compatibility site
- fcoe,fc,iscsi,nfs
- can use iether one or more then one

network configuration
 vmotion & management network - 2
 FT - 2
 Traffic originating from VM - 2
 FCOE,iSCSI,nfs - 2

Ways to install VCenter Server
- Interactive Installation
  - mount of CD/ISO
  - follow thet installation wizard

- Unattended Installation
  - Using kickstart script
  - ks=cdrom:/ 

- Automated Installation
  - Using auto deploy
   - is a network deployment service that builds off esxi hosts via image template over the network

 - Stateless
    - no isntalaltion of eSXi hosts
    - no mount of iso
    - auto deploy will load esxi host directly to the host memory
 - Stateless caching
    - same as stateless
    - cache the image to the local disk
 - Stateful 
    - cache image
    - boot to the disk first
    - auto deploy not required unless needed

 Image profile
   - place to store all the esxi image
 Deployment rule
   - define which host is assign to the image

Pre-requisite for auto deploy
 - VCenter with auto deploy service enable 
 - TFTP server
 - DHCP server to assign IP address to the host and provide information on the tftp server
 - powercli to define image profile and deployment rule

Server goes to Pxe boot sequence
the dchp server assign ip address to the host and ip address of the tftp serfver and the filename to download
the host contact the tftp server and download gpxe boot file and gpxe config file
gpxe execute. the host makes a http boot request to the auto deploy server
the auto deloy server based on the infiromation received from gpxe, it will assign the esxi image based on the deloyment rul
auto deploy stream the image to the host over the network
the esxi is loaded to the host memory as it boots

Chapter 3 Installing Vcenter
Vcenter
 - centralize management platform for esxi hosts and VMs
 
Core functions for Vcenter
 - Template managment
 - resource managemnet for the esxi hosts and VMs
 - managemnet of ESXi hosts
 - scheduled tasks
 - statistics and logging
 - alerts and event management
 - VM deployment and managemnet

Centralize User Authentication
 - Using SSO
   - pre-requisite prior to Vcenter installation
 - Vsphere web client present a secure page to login
 - the users enters the credentials
 - the webclient pass it to the SSO via token 
 - SSO verify the credentials with Authetication authority local , AD or SAML 2,.0 supported 
 - if success, SSO pass the token back to the vsphere client
 - the token is use to authentica with the vcenter or any products that supports SSO

Platform Service COntroller
- run common components for vmware products in a centralize or distributed manner

 - SSO
 - Licensing
   - store license of all vmware products
 - Certificate authority or wallet
 - Service registry
    - registration inde for all the products in teh vsphere environement

PSC embedded / External

Extensible Framework
 - foundation to the core services
 - allows 3rd party developer to build application ard vcenter
 - Vcenter update manager

Vcenter Windows Application
2x 64 bits CPU or dual core 64bits CPU
8GB RAM
17gb free space
Network Gigabit
Windows Server 2008 R2 , 2012, 2012 R2

20 ESXi host 400VMs
40 ESxi hosts 300 VMs 4 16GB

Vcenter Application

DB
SQL server 2008 R2 SP2
SQL sever 2012 
Oracle 11g R2
Oracle 12c R1

Planning for VCEnter Availablitly

- Vcenter Secondary 