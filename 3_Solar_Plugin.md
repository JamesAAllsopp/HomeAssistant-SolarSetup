# Plugins

## Octopus Home Mini

This requires HACS being installed. Once done, it's pretty easy to
install from the (page
here)[https://bottlecapdave.github.io/HomeAssistant-OctopusEnergy/]
using the install link. Just be aware you might have to chop the port
number off the url. Once done, you will need to restart.

You then have to add the integration, and supply the Account ID and
API key.

Remember to say if you've got a mini when setting up.

## Electricity maps integration

Gone to the website to create an API key, stored in pass, but I think
there might be a delay as I'm getting "Invalid authentication"

Seems utterly broken for me at the moment, since I changed my Home
Assistant. This seems to be the same after a couple of weeks.

## Water

There's an interesting thread on using an API
(here)[https://community.home-assistant.io/t/severn-trent-smart-water-meter/654653/14]

I think it's going to mean dragging in data from their web site. 

In the thread here's a link to an experimental vibe coded integration.

Apparently the signal is encrypted so can't go directly.

## Occupancy calendar

## Solar plugins

These are plugins used to estimate the amount of sun. 

One example of this is Forecast.solar, but if you have more than one
orientations of panels, you will need to pay for an api key.

In the end, I went with version 4.6.2 of the (Solcast
plugin)[https://github.com/BJReplay/ha-solcast-solar#configuration],
after setting up an account at
(Solcast)[https://toolkit.solcast.com.au/]. I generated an API key and
set up my North and South-facing arrays independently on the Solcast
web site. After adding the Integration, it just pulled in the data
after supplying the API key.

When trying to install the Integration, it didn't download properly,
but I tested this by using the SSH web interface to try and download
the code manually using wget. The code sorted itself out fine the next
day and installed, so a degree of patience is required.

This is free for about 10 API calls per day, and other people suggest
that this is the most accurate between this, Forecast.solar, and
Open.Meteo. 

On the basis of the first day, it seemed to overestimate things by
about 40%.

## Home Connect

You'll need an API key for this, which means signing up for a Home
Connect developer account, which is different to your Home connect
account. From that you can get an OIDC client id and key, you can use
to link the integration. It's a bit of a faff, but does work if you
follow the instructions when you add the Home Connect app

## Sig energy ESS

This is the sigenergy integration, just a download, restart, then "add
integration".

You then need the port and IP of the Host inverter and any inverter
slave ids. Port defaults to 502. I found my ip form the
Settings/Connectivity page of the sigen app, which was 192.168.1.196
in my case.

I kept the Read-only mode set to true.

Scan interval is saet to 5 seconds.

The worked really well after about 10s, then I hit "Skip and
Finish". This gives five devices, with about 260 entities.

Need to work out how to get this information into the Energy
section. I worked out that the battery storage percentage matched the
app.

Next I have to work out what I want to see.
+ How much solar I've generated kWh (hour, day, week, month)
+ How much I've power I've imported
+ What's my battery Charge
+ How much is my house using
+ How much solar power am I generating
+ How much power am I charging or discharging from my battery.

Actually, adding these was really easy. Two problem remain.

The system thinks that the power is coming from the grid, rather than
the battery, and the solar doesn't seem to have any way to export to
the grid. I'm think that the problem might be that we should just take
electricity from the 

## Getting tarriff information from Agile in to

## Add zigbee device using USB passthrough

Use lsusb to find the device;

```
└─(21:02:45 on chapter_1 ✹ ✭)──> lsusb                                                  ──(Sun,Oct04)─┘
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 002: ID 174c:2074 ASMedia Technology Inc. ASM1074 High-Speed hub
Bus 001 Device 003: ID 0db0:151f Micro Star International USB Audio
Bus 001 Device 004: ID 1a86:7523 QinHeng Electronics CH340 serial converter
Bus 001 Device 005: ID 05e3:0745 Genesys Logic, Inc. Logilink CR0012
Bus 001 Device 006: ID 8087:0032 Intel Corp. AX210 Bluetooth
Bus 001 Device 007: ID 08bb:2902 Texas Instruments PCM2902 Audio Codec
Bus 001 Device 008: ID 04f9:0027 Brother Industries, Ltd HL-2030 Laser Printer
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 002 Device 002: ID 174c:3074 ASMedia Technology Inc. ASM1074 SuperSpeed hub
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 003 Device 003: ID 1462:7d53 Micro Star International MYSTIC LIGHT 
Bus 003 Device 005: ID 05e3:0608 Genesys Logic, Inc. Hub
Bus 003 Device 103: ID 0bda:5483 Realtek Semiconductor Corp. 4-Port USB 2.0 Hub
Bus 003 Device 104: ID 0bda:5483 Realtek Semiconductor Corp. 4-Port USB 2.0 Hub
Bus 003 Device 105: ID 0bda:1100 Realtek Semiconductor Corp. USB2.0 HID
Bus 003 Device 106: ID 0a05:7211 Unknown Manufacturer hub
Bus 003 Device 107: ID 0bda:8153 Realtek Semiconductor Corp. RTL8153 Gigabit Ethernet Adapter
Bus 003 Device 108: ID 1050:0407 Yubico.com Yubikey 4/5 OTP+U2F+CCID
Bus 003 Device 109: ID 0a05:7211 Unknown Manufacturer hub
Bus 003 Device 110: ID 046d:c52b Logitech, Inc. Unifying Receiver
Bus 003 Device 111: ID 046d:c31c Logitech, Inc. Keyboard K120
Bus 003 Device 112: ID 046d:0825 Logitech, Inc. Webcam C270
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 005 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub

```

then in virt-manager, go to the information page for the VM, click
**Add Hardware** then **Add USB Host Device** and select the desired
device, namely the **QinHeng Electronics CH340 serial converter**.

Then add the **ZHA ** integration, and you'll be asked for the id code
of the device, use the one you found earlier with **lsusb**

Have to add lights now.

### Add baby monitor camera


### Getting Tarriff data out

I installed the SQLite Web terminal from HACS; I found the Tarriff
data using this plot;

```
SELECT  json_extract(shared_data, '$.rates') AS rates FROM
"event_data" where rates is not NULL;
```

Bear in mind that there are two tarriffs, if you've got solar, one for
incoming and one for outgoing.
