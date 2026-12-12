# Real-time streaming

Sub-millisecond WebSocket and Server-Sent Events streams across options flow, aggregated dark pool flow, live stock perpetuals, dealer exposure, institutional signals, SEC filings, news, and prediction markets, with monotonic sequence numbers and zero-gap replay.

## Connection URLs

- WebSocket: `wss://stream.tradytics.com/v1` (recommended for trading desks and multi-channel subscriptions).
- Server-Sent Events: `https://stream.tradytics.com/v1/sse?channels=flow:NVDA,signals:*` (works with AI agents and standard HTTP clients).
- Every event carries a monotonic `seq` number. Pass `since_seq` on reconnect (or `Last-Event-ID` on SSE) to replay missed frames cleanly with zero gaps.

## WebSocket protocol

Connect to `wss://stream.tradytics.com/v1`, authenticate with your `tdy_...` API key (first-frame `auth`, `Authorization: Bearer tdy_...`, or `?apiKey=...`), and subscribe to ticker or wildcard (`*`) channels.

```python
import asyncio, json, websockets

async def main():
    last_seq = 0
    while True:
        async with websockets.connect("wss://stream.tradytics.com/v1") as ws:
            await ws.recv()  # welcome
            await ws.send(json.dumps({"action": "auth", "api_key": "YOUR_API_KEY"}))
            await ws.recv()  # auth_ok
            sub = {"action": "subscribe", "channels": ["flow:NVDA", "signals:*", "perps:*"]}
            if last_seq:
                sub["since_seq"] = last_seq
            await ws.send(json.dumps(sub))
            async for raw in ws:
                msg = json.loads(raw)
                if msg["type"] == "event":
                    last_seq = msg["seq"]
                    print(msg["ch"], msg["sym"], msg["seq"], msg["data"])
                elif msg["type"] == "reconnect":
                    break  # graceful deploy drain: reconnect immediately with since_seq

asyncio.run(main())
```

## Zero-dependency SDK streaming (SSE)

```python
from tradytics import Client

client = Client("YOUR_API_KEY")
for event in client.subscribe(["flow:NVDA", "signals:*"]):
    print(event["ch"], event["sym"], event["seq"], event["data"])
```

```js
import { Tradytics } from 'tradytics'

const client = new Tradytics('YOUR_API_KEY')
for await (const event of client.subscribe(['flow:NVDA', 'signals:*'])) {
  console.log(event.ch, event.sym, event.seq, event.data)
}
```

## Channels and access

- `flow:<SYMBOL|*>` (scope `options`): smart-aggregated options sweeps and splits matching `GET /options/flow`.
- `darkpool:<SYMBOL|*>` (scope `darkpool`): 5-minute aggregated dark pool flow updates matching `GET /darkpool/flow`.
- `perps:<SYMBOL|*>` (scope `perps`, Pro and above): live 24/7 stock perpetual whale prints matching `GET /perps/prints`.
- `dealer:<SYMBOL|*>` (scope `options`): dealer net gamma, delta, vanna, charm, and gamma flip updates.
- `signals:<SYMBOL|*>` (scope `signals`): live institutional options signals as they fire and settle.
- `filings:<SYMBOL|*>` (scope `research`): real-time SEC EDGAR filings as accepted.
- `news:<SYMBOL|MARKET|*>` (scope `market`): Tradytics company stories and market digests.
- `probabilities:<SYMBOL|*>` (scope `probabilities`): Kalshi and Polymarket finance probability shifts.

## Streaming channels

`GET /stream/channels` (scope `market`)

Return the live WebSocket and SSE streaming URLs, heartbeat cadence, channel catalog, required scopes, and per-plan connection limits.

| Field | Type | Description |
| --- | --- | --- |
| `websocket_url, sse_url` | string | Production WebSocket (`wss://stream.tradytics.com/v1`) and SSE (`https://stream.tradytics.com/v1/sse`) endpoints. |
| `heartbeat_ms` | integer | Server heartbeat interval in milliseconds (15000). |
| `replay_supported` | boolean | Whether `since_seq` gapless replay is enabled on this cluster. |
| `channels` | array | Available stream channels with `id`, required `scope`, `pro_only` flag, `wildcards` flag, and `description`. |
| `plan_limits` | object | Per-plan `max_connections` and `max_subscriptions` quotas. |

Request: `GET https://tradytics.com/api/public/v1/stream/channels?apiKey=YOUR_API_KEY`
