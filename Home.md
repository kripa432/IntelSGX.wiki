# Welcome to the IntelSGX wiki!

Intel SGX is for Application to secure it's data and prevent it's modification even by very powerful adversary controlling operating system or even hyperwise. It decreases the trusted computedbase for application by reducing TCB to bare hardware chip.

In the next section we are going to look for installation of SGX SDK and running first SGX program.
## Installation
Step 1: Enable SGX in bios from "software controlled" to "enabled".

step 2: As per following link 
https://download.01.org/intel-sgx/linux-2.1/docs/Intel_SGX_Installation_Guide_Linux_2.1_Open_Source.pdf
        Install specified dependencies and SGX driver, psw and sdk.

step 3: Install Eclipe Mars1

Step 4: Install SGX plugin for SGX

Step 5: Follow instruction from Help>Help contacts>Intel SGX

step 6: If you are running in simulation mode or simulation debug, you need to provide library, if using hardware 
       skip this step.

      a) right click on project>run configuration>c/c++ Application>environments

      b) click new, "LD_LIBRARY_PATH" in name, "/home/username/path/to/sgxsdk/lib64" in Value

step 8: Don't use release or Hardware release mode as it require enclave to signed by Intel or two step key signing.

step 7: right click on project and build

step 8: right click on project>binaries>sample and run as c/c++ application