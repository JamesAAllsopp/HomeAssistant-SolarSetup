# Initial setup

For this, we won't be setting up any plugins, just laying the
groundwork for the next steps.

I took a snapshot at this point in Virtual Machine Manager.

First, go to **Create my Smart Home**. Then create a first user, enter
your name, username and password, before pressing **Create
Account**. Next set the location of your house, and then the Country.

Next I lay out the space; got Settings, and then Areas, labels &
zones. There you can create other rooms. First, I create a ground and
first floor. After I've created more rooms, I'll add them to this.

At this point, it's nice to have the app on your phone, so go install
the app for android and connect to the vm.

## Setting up HACS

 HACS is the **Home Assistant Community Store** and contains a lot of
the packages we're going to need later.

See the documentation for (more
details)[https://www.hacs.xyz/docs/use/download/download/]. You'll
need the url for the HACS repo. 

Got to settings/apps and install app. Then press the three dots in the
top right, and go to repositories. Click add in the bottom right hand
corner, and add the HACS url
(https://github.com/hacs/addons) to the pop up. This should then show
up in the repositories list. Then search for **Get HACS** in the apps
and install it. Then you need to start the **Get HACS** app.

You should then reboot. Then go to Settings/Devices and services, then
** Add integration**. This will ask you to authorise a connection to
your github account, so you will have to log in, and then paste a code.

We'll save where we are as a backup now, go to
**Settings/System/Backups** and **Set up backups**. These are all
encrypted, so you'll need to securely save a key. Next press **Backup
now**. This is actually a bit confused, just go directly to **Add
backup** and a new key is generated there.

This should store 3 days of backups by default. We probably should put
them elsewhere. There is an option to save it to an S3 drive or SFTP.

