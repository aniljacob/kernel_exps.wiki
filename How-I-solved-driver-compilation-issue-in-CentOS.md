I was trying to tame the network driver beast this time. I selected i350 from intel for my experiments and cracking through its heart by painfully going through datasheets and available code. It progressed to different levels and finally I added my napi to the driver. Compilation went fine and beast jumped out when I tried to test it!!!

It throw the following error on my face and refused to load.

 `[root@compute i350]# insmod igb.ko`  
`insmod: ERROR: could not insert module igb.ko: Unknown symbol in module` 

Checked the messages to see what is going bad and he complained an unknown symbol which I am not using in my source code. 
 
`[root@compute i350]# tail -f /var/log/messages`  
`Aug 26 14:41:21 compute kernel: igb: Unknown symbol __netif_napi_add (err 0)`  

Further searching mod.c file told me, I am infact using it. 

`[root@compute i350]# grep -irn __netif_napi_add *` 
`Binary file igb.ko matches` 

`igb.mod.c:26:   { 0x7efd609f, __VMLINUX_SYMBOL_STR(__netif_napi_add) },` 

On searching /boot/System.map-3.10.0-123.el7.x86_64, found that infact the kernel is not having such a symbol. Puzzled now what is going wrong!!! I used yum kernel devel packages as mentioned in the centos Site and found that it is successfully created.

But further analysis found that my uname -r and the header files installed by the devel packages are different versions. UTS_RELEASE in config/generated folder confirmed it. 

