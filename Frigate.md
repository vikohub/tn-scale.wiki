# Coral TPU & Truecharts Frigate chart on TrueNAS Scale
Initial draft config steps for enabling a Google Coral TPU accelerator PCI cards (non-USB versions) for use with Truecharts Frigate Chart on a TrueNAS Scale Cobia system.

These steps are needed if you want to expose the TPU to TrueNAS Scale's OS, and pass it onto Scale's Kubernetes containerized apps (or "Charts") - rather than spinning up a VM and passing the device onto its OS.

It _might_ be that a USB Coral would work without these steps - if you know, pls tell me :)

Same goes for any mistakes / typos / omissions you might spot.


**NOTE**: I only have the single chip m.2 card, but I have heard that the dual chip m.2 ("Wifi" card) should work equally. I also assume the Mini PCIe card should function fine, as the m.2 slot is essentially a PCIe connection, AFAIK.

**NOTE**: TruneNAS Scale is an **appliance**, and therefore installing additional drivers on it essentially means running an unsupported setup - good to keep in mind when asking for advice on, say, Truenas forums.

**UNDER NO CIRCUMSTANCES** install anything else than the gasket & edgetpu drivers after running apt-get up**d**ate - **specifically**, do **not** run apt-get up**g**rade!

That is "update" with a "d" - do **not** "upgrade" with a "g"!

Doing so will most likely brick your NAS at next reboot!

**Thereby: all of what follows** is a total hack, you risk completely messing up your NAS, no warranties, ymmv, etc. etc. etc.

***

Here goes:

### FIRST CHECK IF APEX DRIVER IS ALREADY PRESENT:
> This section is a shortened excerpt from: https://coral.ai/docs/m2/get-started/#2a-on-linux.

If your kernel version is 4.19 or higher, check if you have a pre-built Apex driver installed:

Run command
`lsmod | grep apex`

If it prints nothing, then you're okay and continue to install our PCIe driver.
> This is likely if you are running TrueNAS Scale.

If it does print an Apex module name, stop here and consider following the workaround to disable Apex and Gasket (https://coral.ai/docs/m2/get-started/#workaround-to-disable-apex-and-gasket)
> I do not know if the workaround could be needed on a TN Scale system. Probably not, as at least Cobia does not seem to include a pre-built driver. In fact, the very reason for writing this guide is the fact that TN does not support Coral TPU's out of the box.

### INSTALLING PRE-REQS:
Run **all of the following** as root **or** run commands with sudo, where relevant:

    chmod +x /usr/bin/apt*        # enables the APT package manager, which is disabled by default in TN Scale
    chmod +x /usr/bin/dpkg*       # enables the DPKG package manager, which is disabled by default in TN Scale
    chmod +x /usr/bin/dirmngr*    # works around an error related to GPG key manager: https://unix.stackexchange.com/questions/401547/gpg-keyserver-receive-failed-no-dirmngr#401548
    apt-get install gpg-agent     # installs the GPG key manager
    mkdir /etc/apt/keyrings       # creates a folder for your gpg-keyrings



***
**NOTE:**
If you have previously googled for tricks on howto get all this working, you might have added Google's gpg keys already, but using the deprecated apt-key method.

To avoid any potential conflicts, you might want to do a little pre-check here before moving on:


First list your existing apt keys:

    apt-key list


Look for a key that looks like

    " [ unknown] Rapture Automatic Signing Key (cloud-rapture-signing-key-2022-03-07-08_01_01.pub)"


If not found,
-> you are good to go to next steps.


If found,
look at the 40 character key id, e.g.

    "A362 B822 F6DE DC65 2817 EA46 B53D C80D 13ED EF05"

 take the **last 8 characters** from above **removing the space between**:
e.g.

    13EDEF05

and run:

    apt-key del 13EDEF05

***

Next, tell Linux that you intend to use Google's gpg key to verify the integrity of any .deb packages you fetch from their apt repo:

    echo "deb [signed-by=/etc/apt/keyrings/coral.gpg] https://packages.cloud.google.com/apt coral-edgetpu-stable main" | tee /etc/apt/sources.list.d/coral-edgetpu.list

Fetch the gpg key, and reference it safely:

    wget -O- https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor | sudo tee /etc/apt/keyrings/coral.gpg > /dev/null

This places Google's gpg key into a file called "coral.gpg" in /etc/apt/keyrings folder, and references it only from the corresponding source.list you specified in the previous step (/etc/apt/sources.list.d/coral-edgetpu.list), thus avoiding cross-signing with other gpg keys.

***

For those interested in the reasoning behind the previous statement, see here:

https://stackoverflow.com/questions/68992799/warning-apt-key-is-deprecated-manage-keyring-files-in-trusted-gpg-d-instead

and here:

https://askubuntu.com/questions/1286545/what-commands-exactly-should-replace-the-deprecated-apt-key/1307181#1307181


***

**Next, it is time to install the driver with the following steps:**

First, reload your packages list, which now includes the "coral-edgetpu-stable main" branch:

    apt-get update     


***

**NOTE: TN will likely suggest upgrading a load of packages after the update finishes, since you queried the repos for new versions.**

**THIS IS THE POINT WHERE YOU NEED TO THINK TWICE BEFORE SAYING "yes" to any prompts!**

TN Scale is an appliance, and the **only** supported way of running any updates, let alone upgrades, is with the Web GUI's upgrade tools.

Although you might see familiar prompts from the underlying Debian Linux system when accessing it from the command line, do not be fooled into thinking that you can play with it as you could with a non-appliance type generic Linux, at least without consequences.

**In particular, randomly running upgrades for individual .deb packages with APT is an almost certain way to destroy your NAS environment.**

You might see something like this:

    5 packages can be upgraded. Run 'apt list --upgradable' to see them.

Do not do that.

**Specifically, do not run:**

apt-get **upgrade**

**!!!**


***

With that out of the way, install the actual driver & kernel module:

    apt-get install gasket-dkms libedgetpu1-std

Make sure your system will allow running the driver & creating a /dev file:

    sh -c "echo 'SUBSYSTEM==\"apex\", MODE=\"0660\", GROUP=\"apex\"' >> /etc/udev/rules.d/65-apex.rules"

Add a group for running the driver:

    groupadd apex

Load new kernel modules dynamically (no need to reboot yet):

    modprobe apex

Take new udev rules in effect without rebooting:

    udevadm control --reload-rules

And you are done with the pre-reqs! :)


***

You could also simply script all of the previous - and you might want to do that, since all of the above needs to be repeated **every time you upgrade TN Scale from a major version to another!**

(At least from Bluefin to Cobia this happened. I frankly do not remember if I had to do all this when updating Bluefin from a minor version to another.)

Here you are - just save to a bash file named e.g. "coral-tpu.sh" on your Scale system, and remember to
`chmod u+x` 
it (make it executable):

    #!/bin/sh
    chmod +x /usr/bin/apt*
    chmod +x /usr/bin/dpkg*
    chmod +x /usr/bin/dirmngr*
    apt-get install gpg-agent
    mkdir /etc/apt/keyrings

    echo "deb [signed-by=/etc/apt/keyrings/coral.gpg] https://packages.cloud.google.com/apt coral-edgetpu-stable main" | tee /etc/apt/sources.list.d/coral-edgetpu.list

    wget -O- https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor | sudo tee /etc/apt/keyrings/coral.gpg > /dev/null

    apt-get update
    apt-get install gasket-dkms libedgetpu1-std
    sh -c "echo 'SUBSYSTEM==\"apex\", MODE=\"0660\", GROUP=\"apex\"' >> /etc/udev/rules.d/65-apex.rules"
    groupadd apex
    modprobe apex
    udevadm control --reload-rules

***


It is more than likely that the process might need tweaking when upgrading to the next version after Cobia - and it is also possible that IX Systems (the creators of TrueNAS) decide to make a change rendering it impossible to run Coral TPU's on TN Scale base OS altogether.

You should still be able to run a VM, pass the PCI device onto it, and install all the drivers on the VM's guest OS to your heart's content...

***

### REBOOT, then CHECK FOR SUCCESS:

This might be a good time to reboot - although things _might_ and perhaps should theoretically work without rebooting, but what the heck, an occasional reboot is a good idea anyways.

    lspci -nn | grep 089a

You should see something similar to this:

    03:00.0 System peripheral: Device 1ac1:089a

Also verify that the PCIe driver is loaded:

    ls /dev/apex_0

You should simply see the name repeated back:

    /dev/apex_0


**HINT:**
if you decide to run your script automagically after each update / upgrade (which I personally will not dare do at least without first debugging _the hell out of_ my scripts with several upgrade cycles!), you might want to check for the existence of said /dev/apex_0 as a condition of you script:

    #!/bin/sh

    FILE=/dev/apex_0
    if [ -e "$FILE" ]; then
        echo "$FILE exists; driver seems to be installed"
    else 
        chmod +x /usr/bin/apt*
        chmod +x /usr/bin/dpkg*
        chmod +x /usr/bin/dirmngr*
        apt-get install gpg-agent
        mkdir /etc/apt/keyrings

        echo "deb [signed-by=/etc/apt/keyrings/coral.gpg] https://packages.cloud.google.com/apt coral-edgetpu-stable main" | tee /etc/apt/sources.list.d/coral-edgetpu.list

        wget -O- https://packages.cloud.google.com/apt/doc/apt-key.gpg | gpg --dearmor | sudo tee /etc/apt/keyrings/coral.gpg > /dev/null

        apt-get update
        apt-get install gasket-dkms libedgetpu1-std
        sh -c "echo 'SUBSYSTEM==\"apex\", MODE=\"0660\", GROUP=\"apex\"' >> /etc/udev/rules.d/65-apex.rules"
        groupadd apex
        modprobe apex
        udevadm control --reload-rules
    fi





### CONFIGURE Truecharts Frigate pod to map PCI device as USB device:

This is the secret sauce needed with Cobia :)

Since the PCIe device no longer seems to get passed onto a Chart otherwise, we fool the Chart by mapping a PCI device as a USB device:


![Coral_Frigate_USB_trick](https://github.com/vikohub/tn-scale/assets/94981218/69247d58-994b-4c90-b895-7406218301e5)


So:

Host Device Path: /dev/apex_0

mapped to:

Container Device Path: /dev/ttyACM0

Next, fire up the pod, and configure Frigate as per its instructions, referencing the correct device, e.g.:

    detectors:
      coral1:
        type: edgetpu
        device: pci:0

### RINSE & REPEAT per each TN upgrade :)

