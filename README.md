# wpactl

A client of the control sockets of wpa_supplicant for Foundation programs: the datagram protocol
`wpa_cli` speaks, without linking libwpa_client.

- `Devices` lists the control sockets in a folder such as `/run/wpa_supplicant`, sorted, leaving
  out the dot-named sockets that clients bind.
- `Open` binds a socket of its own in the same folder and connects it to a device; `Close`
  removes it.
- `Request` sends a command and returns the answer as wpa_supplicant wrote it, skipping the
  events an attached client receives meanwhile; `Command` expects `OK` and `Attach` asks for
  events.
- `Send` sends a command without waiting and `Next` waits for the next message, an answer or
  an event; `Descriptor` gives the socket to a poller for a program with its own event loop.
  `IsEvent`, `EventText` and `Field` read event lines such as
  `<3>P2P-GROUP-STARTED p2p-wlan0-0 GO ssid="DIRECT-x7" freq=5180`.

## Use

```
dependency wpactl ^0.1.0 registry foundation
```

```foundation
import wpactl

fn scan(dir String, device String) Result<void, wpactl.Error> {
    var control = wpactl.Open(dir, device, "scanner") else error {
        return .Err(error)
    }
    const done = control.Command("SCAN", 5000)
    control.Close()
    done
}
```

## License

MIT OR Apache-2.0.
