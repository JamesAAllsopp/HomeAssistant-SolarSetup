# 1 - Setting up a VM

We're going to use a VM on x86 rather than either a Docker or a Pi
Install. the main reason for this is that we're going to need HAOS
installs. I'm not really a fan of Raspberry PI as the Wifi networking
stack can be a bit flaky with respect to Power Management, and SD
cards present a problem in case of a power cut. With Docker you've got
to have a system to restart the container, and make sure the data is
persistent, but the lack of access to apps is the main reason.

We're going to use KVM on Linux as the hypervisor. Other hypervisors,
such as HyperV, VMware, or Proxmox should work fine. One thing to note,
is that, unlike a Raspberry Pi, where it's easy to put USB devices
such as Zigbee or Z-Wave in and have them work, with a VM you have to
install them in the Host, look up the value using **lsusb** and then
have the hypervisor tunnel the device to the VM.

There are also two other advantages of VMs. If you're making any changes and
they might be a bit risky, just take a snapshot, then if it fails,
just revert to that point in time. Useful for upgrades! Secondly, if
you've on a network with another hypervisor, you can just shift the VM
to that different hypervisor, allowing maintainance and downtime on
your main system.
