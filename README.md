# ☀️ iSolar2mqtt

A very small bridge for a very large star.

Sungrow keeps your solar numbers up in iSolarCloud. This tiny poller logs in every few minutes, asks *"how many watts are we making?"*, and whispers the answer onto your MQTT broker — where Home Assistant (or anything that speaks MQTT) turns it into dashboards, automations, and small feelings of accomplishment.

```text
iSolarCloud ☁️ ──> iSolar2mqtt ⚙️ ──> MQTT 📡 ──> Home Assistant 🏠
```

## ✨ What it does

- Logs in to iSolarCloud with your account + app key
- Finds your power station automatically
- Publishes current output in watts, retained, to a topic of your choosing
- Diligently publishes `0 W` all night — a heartbeat of nothing 🌙

That's it. Deliberately.

## 🚀 Quick start

Point `docker compose` straight at this repo:

```yaml
services:
  isolar2mqtt:
    build: https://github.com/kizza/iSolar2mqtt.git
    container_name: isolar2mqtt
    restart: unless-stopped
    depends_on:
      - mqtt

    environment:
      - USER_ACCOUNT=you@example.com
      - USER_PASSWORD=hunter2
      - APP_KEY=your-isolarcloud-app-key

      - MQTT_HOST=127.0.0.1
      - MQTT_PORT=1883
      - MQTT_USERNAME=broker-user
      - MQTT_PASSWORD=broker-pass
      - MQTT_TOPIC=solar/sungrow/power

      - POLL_INTERVAL=300 # Every 5 minutes
```

Prefer to clone? `docker-compose.yaml` and `.env.example` are already in the box.

## 🔧 Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `USER_ACCOUNT` | — | iSolarCloud login (required) |
| `USER_PASSWORD` | — | iSolarCloud password (required) |
| `APP_KEY` | — | iSolarCloud app key (required) |
| `MQTT_HOST` | — | Broker host |
| `MQTT_PORT` | `1883` | Broker port |
| `MQTT_USERNAME` | — | Broker username |
| `MQTT_PASSWORD` | — | Broker password |
| `MQTT_TOPIC` | `solar/sungrow/power` | Publish topic (retained) |
| `POLL_INTERVAL` | `600` | Seconds between polls |

- ☁️ Talks to the Australian iSolarCloud gateway (`augateway.isolarcloud.com`) — patches welcome from other hemispheres.
- 🔑 No app key yet? Sign up at the [iSolarCloud developer portal](https://developer-api.isolarcloud.com/).

## 🩺 Troubleshooting

**`Error: .../getPsDetail: Forbidden`** — it's not you, and it's not your token. Sungrow retired that endpoint in December 2026; the poller now calls `getPsDetailWithPsType` instead. If a `Forbidden` ever appears again, assume the upstream API is shape-shifting, not your credentials.

**Detecting silence.** The poller is a heartbeat: if it stops publishing, your broker goes quiet. Give the matching MQTT sensor in Home Assistant an `expire_after` of about `2 × POLL_INTERVAL` seconds, and it flips to `unavailable` when the sun — or the container — goes quiet.

## 📜 License

MIT — free as in sunshine.

---

Made with ☀️ by [Keiran O'Leary](https://github.com/kizza)
