## Speed

While Prometheus and Grafana can run on a Raspberry Pi Zero, I'm afraid between the CPU and slow SD Card disk I/O they aren't that fast.  If you're prepared to wait a few seconds the convenience is fine, but you could consider moving them both to a "real" Linux server if you have one running 24x7 locally.

Doing so is beyond the scope of this guide, but the second half of `setup.sh` should work on any recent Debian based server, and you can copy the Prometheus data from the RPi's `/var/lib/prometheus` folder to its new home and the new server should keep appending, if you get the file permissions correct.

## Long term data storage

At around 0.5 MB per TRV-day, the retention limits that `setup.sh` adds to `/etc/default/prometheus` should let you store 3 months data in all but large installations.  Increasing those limits on an RPi may work (not tried it yet), but I hate to think of the performance of thrashing the SD Card trying to read large time spans (when the data files no longer can be cached in the RPi's memory).

The only easy solution is to move Prometheus to a faster server, as above, when I expect you can safely bump up those limits to many years' worth.

I'll probably do this myself, or try storing the data in AWS's S3 service via the [Thanos Project](https://thanos.io/), but that's another level of complexity...
