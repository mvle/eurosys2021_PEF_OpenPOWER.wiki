Instructions for enabling PEF on a standard OpenPOWER POWER9 machine, creating a SVM, and running the experiments described in our paper.
The 3 tasks are outlined below.

1. Enable PEF on standard OpenPOWER POWER9 machine.
Includes installing and configuring firmware and operating system.
These steps are captured in section 1 through section 5 in the following wiki of the ultravisor project.
[Instructions](
https://github.com/open-power/ultravisor/wiki/How-to-build-and-run-Secure-VM-using-Ultravisor-on-a-OpenPOWER-machine-for-Eurosys)

2. Create a SVM.
These steps are captured in section 6 through 10 in the above mentioned wiki.

    NOTE: The steps described in Task 2 is for creating a Fedora 33 SVM image. We use Fedora 32 in our experiments.

3. Run the experiments described in the paper.
[Link](https://github.com/mvle/eurosys2021_PEF_OpenPOWER)

We will provide 2 machines for experimentation.
One machine will not have PEF-enabled firmware (vanilla POWER9).
The second machine will have PEF-enabled firmware.

Depending on the level of familiarity with system software, Tasks 1 and 2 can be time consuming. Hence, we provide 3 options:

1. For the full experience: Task 1+2+3. Use the vanilla POWER9 machine for this purpose. Feel free to skip the process of building the firmware, and use the ready made firmware made available at /root/witherspoon.uv.pnor.squashfs.tar on the PEF-enabled machine.
2. Tasks 2+3. Use the PEF-enabled machine. You can skip creating your own Fedora image and use the provided image on the PEF-enabled machine as the starting point for converting to SVM.
3. Only Task 3. Use the PEF-enabled machine. Use the provided (S)VM images.