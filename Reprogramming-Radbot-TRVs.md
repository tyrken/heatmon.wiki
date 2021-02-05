In order to decrypt the messages from the TRVs, we need to set a shared encryption key across the devices.
See [an earlier report from the OpenTRV list](http://lists.opentrv.org.uk/pipermail/opentrv-dev/2020-November/002212.html) of another successful attempt at this.

## Radbot pads

If you open up a Radbot battery compartment & hold it upside down, you can just make out an arc of eight small silver pads next to the battery springs on the underside of the PCB.  See the photo below, where I've actually undone the Radbot casing screws also for a clearer shot.  You might want to do this, but with a good reprogramming technique you'll find this unnecessary.

[[/images/radbot-pads.jpg|Radbot pads inside the battery compartment]]

- Vcc (battery +'ive)
- RX
- TX
- SCK
- NRST
- MOSI
- MISO
- GND (battery -'ive)

## Reprogramming kit

You'll also need the USB-to-TTL-level serial cable and a few lengths of reasonably stiff wire.  I found the breadboard jumper wires I listed on the [[Parts List]] to be ideal.  The serial cable came with individual wire-mounted sockets for the +/- supply and TX/RX lines - I extended these with pin-to-pin jumper wires as in the photo below, and taped the TX/RX jumper-wire pair to the inside of a small Allen key to make a tool to hold the ends of the wires on the pads.  The jumper wire ends fit together holding the wire pins with a 1/8th inch gap between them, which fits the pad spacing on the Radbots.

[[/images/heatmon-reprogrammer.jpg|USB-to-serial and jumper wires]]
[[/images/heatmon-reprogrammer-closeup.jpg|Closeup of wires taped to Allen key]]

Finally, you need a computer with USB port to drive the serial cable.  I couldn't get the Windows drivers to install properly, whereas under Linux it's pretty easy:

```bash
screen /dev/ttyUSB0 4800
```

Then you can press "Enter" to wake up a powered up Radbot (use power from the USB-to-serial cable rather than batteries), and type commands such as "K B <16-byte hex key>" that sets the key.  See [the OpenTRV docs](https://github.com/opentrv/OTWiki/wiki/Pairing-Devices).

## Two-handed method

Unfortunately, I don't have three hands to hold both Radbot and Allen key steady while typing at a console.  Hence I created the [set_trv_key.py](/tyrken/heatmon/set_trv_key.py) utility which sets the serial port to the correct config (4800 8N1) and automates entering the necessary commands once it sees the TRV responding.  I ran it on an older Raspberry Pi (the Zero doesn't have full-size USB ports)

1. Plugin the prepared USB-to-serial cable & reprogramming tool, making sure the wires aren't touching anything critical (or each other).
1. Create a new random key, 16 bytes of hex, and save a text copy somewhere private for later.
1. Open a console and change directory to where you've clone the `heatmon` repo.
1. Run `make venv` to create a local Python virtual-env with the necessary libraries.
1. Run `./set_trv_key.py 0011223....ddeeff` (but substituting your key!) on to start the reprogrammer watching for a live connection.
1. Trap the negative and positive power pins from your serial cable in the big wire springs that make up the battery connectors for the Radbot, powering it up.  Make sure they don't get in the way of access to the "RX" and "TX" pads next to the positive terminal.
1. Maneuver your reprogramming tool to touch the two protruding TX/RX pins on the two pads.  If you've got the spacing right you only need to guide one you can see (probably the TX pin) and the other will connect also.
1. Wait a few seconds for `set_try_key.py` to try hitting Enter, and hopefully it will complete the key update quickly.
1. Remove the reprogramming tool, unplug and power down the Radbot/serial cable.
