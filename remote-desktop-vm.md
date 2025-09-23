# Setting up a VM to act as a Remote Desktop

We will be using Chrome Desktop and a Google Cloud VM to setup a full desktop
Linux environment with remote connection.

***NOTE: These VMs are more expensive to run than the ones we use for other
labs.  It is strongly recommended that you ensure the machine is fully 'off' in
the VM manager when you are done.***

This lab is based on the instruction to [Set up Chrome Remote Desktop for Linux on Compute Engine](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine).


## [Before you Begin](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#before-you-begin)

*Note: Use Google Chrome for this lab.  Preferably with a Chrome Profile
dedicated to your Parkland ID in Google.*

- [Go to project selector](https://console.cloud.google.com/projectselector2/home/dashboard)

  - Create a new project with the name 'csc118-[YOUR PARKLAND ID]'
  - Link the project to your 'Billing Account for Education' 

- [Enable the Compute Engine API](https://console.cloud.google.com/flows/enableapi?apiid=compute.googleapis.com)

## [Create a Compute Engine instance](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#creating_a_compute_engine_instance)

- [Go to VM Instances](https://console.cloud.google.com/compute/instances/)

- Click on the 'Create instance' button near the top of the page.

- Enter these details:

  - Name: 'csc118-desktop'
  - Region: us-central1 
  - Zone:   us-central1-a
  - Machine type e2-medium (This is probably the default)

- Click 'Create' at the bottom of the page.

The process for deploying the resources and starting up your VM typically takes
a few minutes.  The '[VM instances](https://console.cloud.google.com/compute/instances)' page
will automatically update when the machine is ready.

The machine is ready when the 'Status' field has a green checkmark.

## [Install Chrome Remote Desktop on the VM Instance](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#install_chrome_remote_desktop_on_the_vm_instance)

Connect to the VM using the Connect SSH dropdown near the right side of the VM
table.

Enter each of the following commands seperately into the shell.  This
will help with debug if anything goes wrong.  If any command gives you an error,
stop and tell the instructor.

Update the repository manager with auth keys for `chrome-remote-desktop`.

```sh
curl https://dl.google.com/linux/linux_signing_key.pub \
    | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/chrome-remote-desktop.gpg
```

Create an `apt` sources entry for the `chrome-remote-desktop` .
```sh
echo "deb [arch=amd64] https://dl.google.com/linux/chrome-remote-desktop/deb stable main" \
    | sudo tee /etc/apt/sources.list.d/chrome-remote-desktop.list
```

Update the `apt` package database with the new source/s.
```sh
sudo apt-get update
```

Install the `chrome-remote-desktop` package (application).
```sh
sudo DEBIAN_FRONTEND=noninteractive \
    apt-get install --assume-yes chrome-remote-desktop
```

## [Install an X Windows System Desktop environment](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#install_an_x_windows_system_desktop_environment)

We will start with the KDE Plasma desktop.  It is a popular desktop environment
and may be a more familiar look and feel for users coming from Windows.

Use the `task-kde-desktop` *meta-package* to install the KDE Desktop Environment.
```sh
sudo DEBIAN_FRONTEND=noninteractive \
    apt install --assume-yes  task-kde-desktop
```

Set your Chrome Remote Desktop session to use KDE Plasma.
```sh
sudo bash -c 'echo "exec /etc/X11/Xsession /usr/bin/startplasma-x11" > /etc/chrome-remote-desktop-session'
```

Install the Chrome browser.
```sh
curl -L -o google-chrome-stable_current_amd64.deb \
https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install --assume-yes --fix-broken ./google-chrome-stable_current_amd64.deb
```

## [Configure and start the Chrome Remote Desktop service](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#configure_and_start_the_chrome_remote_desktop_service)

Using Chrome on your local host, go to the Chrome Remote Desktop command line
setup page:
[https://remotedesktop.google.com/headless](https://remotedesktop.google.com/headless).

- On the **Setup an other computer** page, click **Begin**.

- Click **Authorize**

This will give you a command similar to the following.  The auth code inside
this command is only valid for a few minutes.  If you don't do this quickly you
will have to generate a new one.

Run this command in your VM shell.

Enter a 6-digit pin for future authentication.

Verify that the system is running.

```sh
sudo systemctl status chrome-remote-desktop@$USER
```

If the service is running, you should see output that include the state
`active`.

```sh
chrome-remote-desktop.service - LSB: Chrome Remote Desktop service
    Loaded: loaded (/lib/systemd/system/chrome-remote-desktop@USER.service; enabled; vendor preset: enabled)
    Active: active (running) since DATE_TIME; ELAPSED_TIME
```

## [Connect to the VM instance Remote Desktop](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#connect_to_the_vm_instance)

1. Go to the [Chrome Remote Desktop](https://remotedesktop.google.com/) website again.

2. Click Access my computer.

3. If you're not already signed in to Google, sign in with the same Google Account that you used to set up the Chrome Remote Desktop service.

You see your new VM instance `csc118-desktop` in the **Remote Devices** list.

4. Click the name of the remote desktop instance.

5. When you're prompted, enter the PIN that you created earlier, and then click
the arrow button to connect.

You are now connected to the desktop environment on your remote Compute Engine instance.

6. If you are prompted, always allow the Remote Desktop application to read your clipboard and let you copy and paste between local and remote applications.

## Submit Results

1. Demo your remote machine to your instructor. (50pts)

2. Use the instructions at [Improve the remote desktop experience](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#improve_the_remote_desktop_experience)
to 'tune' your Desktop Environment to perform better over remote connections.

For each of the items that you tune, provide a quick explanation as to why you
think the change would improve access via remote desktop.  You will submit these
with your lab writeup in Dropbox.
(25pts)

3. Use the instructions at [Choose a different desktop
environment](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#choose_a_different_desktop_environment)
to try at least two other Desktop Environments. With the desktop environment
open on the screen.  Launch a terminal (so the username is clear) and take a
screen shot.  Submit this with the other items to Dropbox.


## A little something extra

If you are interested, you may enjoy trying out the instuctions to [Automate the installation process](https://cloud.google.com/architecture/chrome-desktop-remote-on-compute-engine#automate_the_installation_process).
This is the kind of thing we would do in CSC-171.
