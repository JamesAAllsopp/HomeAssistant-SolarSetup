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

## Virt-manager - Creating a Virtual Machine

You'll need to download the "Home Assistant" image before doing anything
else. This contains images for different virtualisation technologies,
e.g. VirtualBox, KVM, VMWare. This can be found
[here](https://www.home-assistant.io/installation/alternative/). Save
this and then move it to a pool in the case of KVM  (I use /test_zfs/VM_images)

Start the virt-manager GUI program and press the icon in the top left
to create a new machine - this is the play button on a screen with a
little star. This should bring up a wizard. 

### Step 1 - Create a new virtual machine

Select **Import existing disk image** 

### Step 2 - Provide path

Give the path to the image. I selected "Generic Linux 2024" for the operating system

### Step 3 - Choose memory and CPU

It's a VM, you should be able to change these later. Initially I went
for
+ Memory - 4096MiB
+ CPU - 2 

### Step 4 - Naming

Give the VM a name, and if you've a bridge set up so other machines on
your network can access the VM, select it here.

You really want to select customisation, as the image will not boot
without being set to UEFI, rather than BIOS.


### Complete

Your system should be ready to log into now. In the window showing the
display for the VM, you should see a link to
(http://homeassistant.local)[http://homeassistant.local]. There is
also an observer at port 4357.
