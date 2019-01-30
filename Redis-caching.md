Default Django caching uses redis. Currently if Redis is not installed on the VM, accesses to the cache will fail silently which can negatively affect performances but should cause any error. There is a single Redis service shared by all the sites. The service offers multiple database, each one has it's own number, 0 for live/local site, 1 for staging and 2 for dev.

## Settings

settings/base.py uses 0 and your local.py on stg site should redefine the url to like this:

CACHE_REDIS_DATABASE = '1'
CACHES['default']['LOCATION'] = 'redis://127.0.0.1:6379/' + CACHE_REDIS_DATABASE

On dev site, use '2'.

Please be aware that due to a **bug in bare-bones**, the url for dev and stg contained to errors:
* the protocol was missing
* the database number was prefixed with : instead of /

Also, please take extra care about the numbering, make sure different instances don't use the same number.

WRONG EXAMPLE: CACHES['default']['LOCATION'] = '127.0.0.1:6379:' + CACHE_REDIS_DATABASE

## How to install Redis?

Redis should be installed by default on the server VMs. If not, you can type 'apt install redis-server' to install it and 'service redis start' to start it.

# 

