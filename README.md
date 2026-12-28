# n8n Earthquake Alert Bot

An n8n workflow that checks for earthquakes around a chosen location every five minutes and sends alerts to Telegram. It reads data from AFAD, Turkey's disaster management authority, and falls back to USGS when AFAD is unavailable.

![Workflow](docs/workflow.png)

> **Language note:** The README is in English. The workflow's node names, setting names, code comments and Telegram messages are in Turkish.

## How it works

Each run requests the last two hours of earthquakes from the AFAD event service. If AFAD fails three times, the same query goes to USGS. The two sources use different field names, number types and date formats, so the data is first converted to a common format.

The distance between each earthquake and the chosen location is calculated with the haversine formula, and events outside the radius or below the magnitude threshold are dropped. IDs of reported earthquakes are kept in the n8n database, so the same event is not sent twice. The two-hour window also catches earthquakes whose magnitude is later revised above the threshold.

Example alert, with an English translation:

```
Deprem: 4.6 ML                          Earthquake: 4.6 ML
Marmara Denizi - Silivri (İstanbul)     Sea of Marmara - Silivri (Istanbul)

Zaman: 28.12.2026 13:02:01 (TSİ)        Time: 28.12.2026 13:02:01 (Turkey time)
Derinlik: 7.0 km                        Depth: 7.0 km
Merkeze uzaklık: 69 km                  Distance from center: 69 km
Kaynak: AFAD                            Source: AFAD
Haritada göster                         Show on map
```

## Setup

With Docker:

```bash
docker compose up -d
```

Open `http://localhost:5678`, create an account, open a new workflow and use **Import from File** to import `workflow.json`. If you already run n8n, importing the file is enough. The workflow was tested end to end on n8n 2.50.20 against mock services.

**Telegram bot:** Create a bot with BotFather and copy its token. In n8n, create a Telegram credential with this token and select it in the **Telegram'a Gönder** node. Send your bot a message, then copy the `chat.id` value from `https://api.telegram.org/bot<TOKEN>/getUpdates` into the `telegramChatId` field of the **Ayarlar** (Settings) node.

Finally, publish the workflow.

## Settings

These fields are in the **Ayarlar** node.

| Field | Default | Description |
| --- | --- | --- |
| `minBuyukluk` | 4 | Minimum magnitude to report |
| `merkezEnlem`, `merkezBoylam` | 41.0082, 28.9784 | Latitude and longitude of the center (Istanbul) |
| `yaricapKm` | 500 | Maximum distance from the center, in km |
| `geriyeBakisDakika` | 120 | How far back each query looks, in minutes |
| `telegramChatId` | empty | Chat that receives the alerts |

## Limitations

This is not an early warning system; earthquakes are reported only after the source publishes them. AFAD and USGS use different IDs for the same earthquake, so an event may be reported twice when the source changes. If Telegram fails three times, that alert is lost.

Tokens and passwords are stored in n8n credentials and are not part of `workflow.json`. Before pushing a re-exported workflow, clear any personal values from the **Ayarlar** node.
