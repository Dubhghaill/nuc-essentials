# Automated Media Management Setup

Simple compose file Caddy/Plex/PiHole also how to setup Pullio

## Download Pullio on Intel Nuc

https://hotio.dev/scripts/pullio/#installation

## Create Task Schedule

crontab -e

0 3 * * * /usr/local/bin/pullio >/usr/local/bin/.pullio.log 2>&1
