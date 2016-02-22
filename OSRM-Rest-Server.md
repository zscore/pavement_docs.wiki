Project Pavement is using a Digital Ocean Droplet to host OSRM, mainly because of this walkthrough: https://www.digitalocean.com/community/tutorials/how-to-set-up-an-osrm-server-on-ubuntu-14-04. The servers' configuration is almost exactly as in this article.

IP Address is 162.243.23.60, and we do not currently have DNS set up. Since OSRM extracts and prepares a dataset using a profile, we have separate folders, endpoints, and `osrm-routed` processes for each (city, routing-profile) pair. For now, we have

* 

Some example queries for Chicago are
``
``

Some example queries for NYC are

``
``

This server is currently being administered (and paid for out of pocket) by Zane Blanton, so reach out to him via the Slack if you want him to give you access or to tell him it's not functioning properly!