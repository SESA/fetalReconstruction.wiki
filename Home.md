Welcome to the fetalReconstruction wiki!

Requirements for clean install:  
sudo apt-get install cmake libgsl0-dev libboost-dev libtbb-dev libboost-program-options-dev libboost-filesystem-dev libboost-system-dev libboost-thread-dev -y

**MPI Stuff:  
sudo apt-get update  
sudo apt-get install build-essential –y  
sudo apt-get install openmpi-bin openmpi-checkpoint openmpi-common openmpi-doc libopenmpi-dev -y

library dependencies:  
handong@don:~/github/fetalReconstruction/source/bin$ ldd reconstruction_GPU2  
	linux-vdso.so.1 (0x00007fffb1bdc000)  
	libgsl.so.0 => /usr/lib/libgsl.so.0 (0x00007fd972559000)  
	libgslcblas.so.0 => /usr/lib/libgslcblas.so.0 (0x00007fd97231b000)  
	libtbb.so.2 => /usr/lib/libtbb.so.2 (0x00007fd9720e3000)  
	libzlib.so.1 => /home/handong/github/fetalReconstruction/source/lib/libzlib.so.1 (0x00007fd971ec8000)  
	libboost_context.so.1.55.0 => /usr/lib/x86_64-linux-gnu/libboost_context.so.1.55.0 (0x00007fd971cc6000)  
	libboost_filesystem.so.1.55.0 => /usr/lib/x86_64-linux-gnu/libboost_filesystem.so.1.55.0 (0x00007fd971aad000)  
	libboost_system.so.1.55.0 => /usr/lib/x86_64-linux-gnu/libboost_system.so.1.55.0 (0x00007fd9718a9000)  
	libcapnp-0.4.0.so => /usr/local/lib/libcapnp-0.4.0.so (0x00007fd971637000)  
	libkj-0.4.0.so => /usr/local/lib/libkj-0.4.0.so (0x00007fd97140e000)  
	libfdt.so.1 => /usr/lib/x86_64-linux-gnu/libfdt.so.1 (0x00007fd971207000)  
	libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007fd970fea000)  
	libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007fd970ce8000)  
	libboost_program_options.so.1.55.0 => /usr/lib/x86_64-linux-gnu/libboost_program_options.so.1.55.0 (0x00007fd970a70000)  
	libboost_thread.so.1.55.0 => /usr/lib/x86_64-linux-gnu/libboost_thread.so.1.55.0 (0x00007fd970855000)  
	libtbbmalloc.so.2 => /usr/lib/libtbbmalloc.so.2 (0x00007fd97061b000)  
	libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007fd970400000)  
	libstdc++.so.6 => /usr/lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007fd9700f4000)  
	libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007fd96fedd000)  
	libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007fd96fb34000)  
	libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007fd96f930000)  
	librt.so.1 => /lib/x86_64-linux-gnu/librt.so.1 (0x00007fd96f727000)  
	/lib64/ld-linux-x86-64.so.2 (0x00007fd97299d000)  
