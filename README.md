# spider-farmer-cloud-api

## Features

- Login with email and password, returns the REST token and MQTT credentials
- List rooms and the devices in each room
- Live readings over MQTT 3.1 with the broker certificate pinned
- Commands that change hardware are refused unless writes are enabled
- Optional `[mqtt]` extra, only needed for live readings

## Quick start

```bash
pip install "spiderfarmer[mqtt] @ git+https://github.com/zeroXmrcl/spider-farmer-cloud-api.git"
```

```python
from spiderfarmer import Client

client = Client()
session = client.login("you@example.com", "your password")

for room in client.rooms(session):
    for device in client.devices(session, room.id):
        print(room.name, device.name, device.online)
```

Needs Python 3.11 or newer. Unofficial, not affiliated with Spider Farmer. No warranty and no liability.

## License

[PolyForm Noncommercial 1.0.0](LICENSE), © zeroXmrcl
