# DashButton
Python based script to listen on Dash Button events. It sniffs the network with scapy for DHCP requests from known button MAC addresses and runs an action per button, for example sending an email or calling an HTTP URL. Amazon shut down the Dash Buttons in 2019.

## How it works
When someone presses a Dash Button, it connects to the WLAN and sends a DHCP request. `dash.py` captures UDP packets from the MAC addresses listed in `mac_to_action`. If a packet is a DHCP request (option `requested_addr`), the script calls the function mapped to that MAC address.

The included actions send an email via SMTP. Each action also contains a commented-out HTTP call that starts a Homematic program through its XML API.

## Basic requirements
Python 2 with scapy and sudo apt install libnet1-dev

The script uses Python 2 syntax (`print "..."`, `httplib`, `email.MIMEMultipart`). Capturing packets needs root rights. The systemd unit sets no user, so the service runs as root.

## Install as service
sudo mkdir /dash && sudo chown yourusername:yourgroup /dash

cp dash.py /dash/dash.py

sudo cp dash.service /lib/systemd/system/

sudo chmod 644 /lib/systemd/system/dash.service

sudo systemctl daemon-reload

sudo systemctl enable dash.service

sudo systemctl start dash.service

## Define actions
Within dash.py. Examples for send email and http calls included.
Keep in mind to define mac addresses in lower case.

Before the first start, replace the placeholders in `sendmail()` (sender, recipient, SMTP server and password) and the example MAC addresses in `mac_to_action`.
