Running `heatmon` interactively is fine for short periods, but leaving a terminal window running for days is unreliable.

Instead, install it as a "systemd" service so it runs every time you turn on the RPi.  I've provided the necessary "unit" files and install commands in the repo, so you should just make to run the below, though it will again take many minutes as it makes another Python virtual environment:

```bash
make install
```

This should copy your edited `heatmon.yaml` file to the new install location, `/opt/heatmon/`, and leave it running there.  You can check the same log output you saw interactively with another `make` target, with Ctrl+C to quit it.

```bash
make logs
```

Finally there are also convenience make targets to `start` and `stop` the service, e.g. if you wanted to edit the service's `heatmon.yaml`, though be aware you'll probably need `sudo` to edit it in the new location.
