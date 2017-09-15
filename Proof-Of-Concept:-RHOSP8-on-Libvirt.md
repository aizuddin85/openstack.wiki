__The deployment is not publicly accessible, only connection from the virtual host.__

## Hardware & Software
__System__: HP ProLiant DL580 G7  
__CPU__: Intel(R) Xeon(R) CPU E7- 4830  
__RAM__: 64 GB  
__OS__: RHEL 7.4 (Maipo) x86_64  
__Software__:  
qemu-kvm-1.5.3-141.el7_4.2.x86_64  
libvirt-3.2.0-14.el7_4.3.x86_64  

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
