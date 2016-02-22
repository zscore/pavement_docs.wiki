Project Pavement is using a Digital Ocean Droplet to host OSRM, mainly because of this walkthrough: https://www.digitalocean.com/community/tutorials/how-to-set-up-an-osrm-server-on-ubuntu-14-04. The server's configuration is almost exactly as in the tutorial, although some user sign-in stuff might be slightly wonky.

IP Address is 162.243.23.60, and we do not currently have DNS set up. Since OSRM extracts and prepares a dataset using a profile.lua file, we have separate folders, endpoints, and `osrm-routed` processes for each (city, 
routing-profile) pair. For now, we have


	def nyc_center
		[40.693817467738924, -73.92976999282837]
	end

	def chi_center
		 [41.840675, -87.679365]
	end

	def chi_point
		[41.9271, -87.7042]
	end

	def nyc_point
		[40.723035, -73.91]
	end

* osrm-chi-vanilla on port 5000, forwarded to osrm-chi-vanilla
* osrm-nyc-vanilla on port 5001, forwarded to osrm-nyc-vanilla


Some example queries for Chicago are
http://162.243.23.60/osrm-chi-vanilla/nearest?loc=41.891177,-87.626700
http://162.243.23.60/osrm-chi-vanilla/viaroute?loc=41.891177,-87.626700&loc=41.9271,-87.7042

Some example queries for NYC are
http://162.243.23.60/osrm-nyc-vanilla/nearest?loc=40.693817,-73.929769
http://162.243.23.60/osrm-nyc-vanilla/viaroute?loc=40.693817,-73.929769&loc=40.723035,-73.91

Some example queries for NYC are

``
``

To check status of the processes from a shell session, try `sudo supervisorctl status`.

This server is currently being administered (and paid for out of pocket) by Zane Blanton, so reach out to him via the Slack if you want him to give you access or to tell him it's not functioning properly!