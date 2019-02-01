Apache Traffic Server is a service that caches html pages on our dev, stg and liv sites.

It works a level above the web server and Django. 

You sometimes may need to clear the cache if you received old version of the html pages but you have since updated the site.

https://docs.trafficserver.apache.org/en/7.1.x/admin-guide/storage/index.en.html?highlight=clear#clearing-the-cache

`sudo service traffic_server stop && traffic_server -C clear && sudo service traffic_server start`

