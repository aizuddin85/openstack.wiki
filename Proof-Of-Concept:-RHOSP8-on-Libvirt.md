__The deployment is not publicly accessible, only connection from the virtual host.__

# Requirements
## Hardware & Software
__System__: HP ProLiant DL580 G7  
__CPU__: Intel(R) Xeon(R) CPU E7- 4830  
__RAM__: 64 GB  
__OS__: RHEL 7.4 (Maipo) x86_64  
__Software__:  
qemu-kvm-1.5.3-141.el7_4.2.x86_64  
libvirt-3.2.0-14.el7_4.3.x86_64  
## Subscription  
An active RHOSP subscription

## Network
__Bridge:__  
```
bridge name     bridge id               STP enabled     interfaces
virbr1          8000.5254008fb993       yes             virbr1-nic
                                                        vnet0
                                                        vnet1
                                                        vnet2
                                                        vnet3
                                                        vnet4
```


__Libvirt Net__:192.168.122.0/24 (non-DHCP)

__Routing Table__:
```
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         192.168.0.1  0.0.0.0         UG        0 0          0 eth0
192.168.0.0   0.0.0.0         255.255.254.0   U         0 0          0 eth0
192.168.122.0   0.0.0.0         255.255.255.0   U         0 0          0 virbr1
```

__Openstack Private IP__: 10.0.0.0/24 (DHCP)  
__Openstack Public IP__: 192.168.122.0/24 (Allocation starts  from 100 until 150, non-DHCP) 

__VM__:  
1 x Director  
1 x Controller  
1 x Compute  
1 x Ceph  
1 x Power (TripleO required BMC to start/stop machine during overcloud installation).  


# Storage
__Location__: Local Disk  
__Path__: /var/lib/libvirtd/images  
__Disk Configuration__:  
Format: qcow2  
Cache: Unsafe (Not for production use! Unless underlying filesystem has removed the risks.)  
AIO: threads  

# Installation
The openstack installation based on TripleO method. The installation consists of three parts.  
1. Provisioning Director  
2. Install Undercloud  
3. Install Overcloud  


## Step 1: Provisioning Director
_Specs:_  
8 CPUs  
12GB RAM  
50 GB HDD (Minimum)  
2 NICs (one for host, one for openstack provisioning - unnumbered interface)  

The installation of RHEL is out of scope for this Wiki.  
When the installation done, it is good to remove the `70-persistent-net.rules` from udev so the network changes wont cause reconfiguration.

## Step 2: Installing Undercloud
TripleO utilizing openstack baremetal component (undercloud) to provision openstack (overcloud), hence the OOO (TripleO - openstack on openstack).




