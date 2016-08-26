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

On searching /boot/System.map-3.10.0-123.el7.x86_64`, found that in fact the kernel is not having such a symbol. Puzzled now what is going wrong!!! I used yum kernel devel packages as mentioned in the centos site and the devel package installation was successfully as well. rpm manager says i have installed the `kernel-devel-3.10.0-123.el7.x86_64.rpm` package as well.

But further analysis found that my uname -r and the header files installed by the devel packages are different versions. UTS_RELEASE in config/generated folder confirmed it. It was an updated version of the headers, instead of the one needed for the kernel I am running it has installed. He is installing the folder `/usr/src/kernels/3.10.0-327.22.2.el7.x86_64` and creating the link `/lib/modules/3.10.0-123.el7.x86_64/build`, which I was using in the makefile for driver compilation

Downloaded the rpm package from the RPM bone site. Unpacked it to a local folder using 

`rpm2cpio kernel-devel-3.10.0-123.el7.x86_64.rpm | cpio -idmv` 

Copied the contents to `/usr/src/kernels/` folder and changed the link `/lib/modules/3.10.0-123.el7.x86_64/build` to `/usr/src/kernels/3.10.0-123.el7.x86_64/` instead of `/usr/src/kernels/3.10.0-327.22.2.el7.x86_64` and Bingo!!! the compilation failed this time at different point. 

`/home/anilj/GHBCLONE/kernel_exps/i350/igb.c:148:3: error: implicit declaration of function 'request_irq' [-Werror=implicit-function-declaration]
   err = request_irq(adapter->msix_entries[vector].vector, igb_msix_intr, 0,`

This time adding linux/interrupt.h header file to the code saved me and my module got loaded.