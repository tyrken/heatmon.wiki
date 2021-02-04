In order to decrypt the messages from the TRVs, we need to set a shared encryption key across the devices.
See [an earlier report from the OpenTRV list](http://lists.opentrv.org.uk/pipermail/opentrv-dev/2020-November/002212.html) of another successful attempt at this.

## Radbot pads

If you open up a Radbot battery compartment & hold it upside down, you can just make out an arc of eight small silver pads next to the battery springs on the underside of the PCB.  See the photo below, where I've actually undone the Radbot casing screws also for a clearer shot.  You might want to do this, but with a good reprogramming technique you'll find this unnecessary.

<TODO: pad image>

## Reprogramming kit

You'll also need the USB-to-TTL-level serial cable and a few lengths of reasonably stiff wire.  I found the breadboard jumper wires I listed on the [[Parts List]] to be ideal.  The serial cable came with individual wire-mounted sockets for the +/- supply and TX/RX lines - I extended these with pin-to-pin jumper wires as in the photo below, and taped the TX/RX jumper-wire pair to the inside of a small Allen key to make a tool to hold the ends of the wires on the pads.  The jumper wire ends fit together holding the wire pins with a 1/8th inch gap between them, which fits the pad spacing on the Radbots.

<TODO: reprogrammer image & closeup>

Finally, you need a computer with USB port to drive the serial cable.  I couldn't get the Windows drivers to install properly, whereas under Linux it's pretty easy:

```bash
screen /dev/ttyUSB0 4800
```

Then you can press "Enter" to wake up a powered up Radbot, and type commands such as "K B <16-byte hex key>" that we need to set the key.  See https://github.com/opentrv/OTWiki/wiki/Pairing-Devices

## Pads

- Vcc (battery +'ive)
- RX
- TX
- SCK
- NRST
- MOSI
- MISO
- GND (battery -'ive)

I couldn't get the USB Serial drivers to work on Windows 10, instead using a Raspberry Pi with full-size USB ports worked - except holding pins on the very small targets at the same time as typing is hard.

Hence [I wrote a reprogramming utility](../reprogrammer.py) which sets the serial to the correct config (4800 8N1)
and automates entering the necessary commands once it sees the TRV responding.

Alternatively, if you have help you can enter a basic terminal on Linux by running screen, e.g.:

