# LXMF Propagation Node - Alpine Linux Installation Guide
This is a guide for installing a [LXMF Propagation Node](https://github.com/markqvist/LXMF#propagation-nodes) on Alpine Linux.

This guide will:
* Provide a [OpenRC](https://en.wikipedia.org/wiki/OpenRC) daemon for [lxmd](https://github.com/markqvist/LXMF#daemon-included), that's configured to start on boot
* Provide a cronjob to handle unattended system updates

## What is a LXMF Propagation Node
Here is a quote from the [Official GitHub Repo](https://github.com/markqvist/LXMF#propagation-nodes):

> *LXM Propagation Nodes offer a way to store and forward messages to users or endpoints that are not directly reachable at the time of message emission. Propagation Nodes can also provide infrastructure for distributed bulletin, news or discussion boards.

When Propagation Nodes exist on a Reticulum network, they will by default peer with each other and synchronise messages, automatically creating an encrypted, distributed message store. Users and other endpoints can retrieve messages destined for them from any available Propagation Nodes on the network.*

~

As far as hardware provisioning, something like a Raspberry Pi should more than suffice as a hardware platform, as Reticulum is designed for low bandwidth and high latency.

## Installation Overview
First, this guide will walk you through the process of installing Alpine Linux. After Alpine Linux is installed and configured, there's a installation script that will handle the process of installing the lxmd daemon and a cron job to handle unattended system updates.

## Installing Alpine Linux
The guide for installing Alpine Linux can be found [here](https://github.com/danlbarron/alpine-install-guide)

## Configuring Alpine Linux
Once Alpine Linux is installed and rebooted, you'll be greeted by the terminal prompting you to log-in. This time, choose the user account you created.  
Once logged in, type `doas -s`. This command will require your password, which in turn, will escalate your permissions to act as root.  
Let's disable the login for root by entering `passwd -l root`.  
Let's also add a standard user that will be used for running the lxmd daemon by entering `adduser rnsuser`. The reason we create another user is we want the user to adhere to the [principle of least privilege](https://en.wikipedia.org/wiki/Principle_of_least_privilege) by not being able to escalate permissions to act as root. You can also disable the login for rnsuser if you'd like by entering `passwd -l rnsuser`.

Now for the star of the show, let's run the installation script:
```shell
cd ~
wget https://raw.githubusercontent.com/danlbarron/lxmf-propagation-alpine/refs/heads/main/install_lxmd.sh
chmod +x install_lxmd.sh
./install_lxmd.sh
```

Be sure to type `exit` or `reboot` to ensure you fully logout.

Congratulations, you now have a LXMF Propagation Node!
