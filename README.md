# SignalR Chat and Game Concept

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Live demo](https://img.shields.io/badge/demo-live-brightgreen.svg)](https://dotnet-signalr-chat-game-concept-develop.up.railway.app/)

A real-time web app built with ASP.NET Core and SignalR: a shared chat room, a two-player Ping Pong game with a waiting queue, and a shared paint canvas, with a plain JavaScript frontend. [Live demo](https://dotnet-signalr-chat-game-concept-develop.up.railway.app/).

![The app after choosing a name: Ping Pong and Paint tabs on the left, the chat panel on the right](docs/images/chat-room.png)

## What it does

- **Chat:** one room for everyone, the last 50 messages replayed to new connections, an online counter, a typing indicator and a notice when someone changes their name.
- **Ping Pong:** two players at a time, a queue for the rest, a countdown before each match and a winner at 5 points.
- **Paint:** a shared canvas; draw actions are replayed to people who join later.
- **No database:** all state is in memory in the server process and is lost on restart.

The interface text is in Portuguese. The chosen name is stored in the browser's `localStorage`.

## Quick start

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download).

```bash
git clone https://github.com/luangrezende/dotnet-signalr-chat-game-concept.git
cd dotnet-signalr-chat-game-concept/GameChat.Concept
dotnet run
```

The `http` launch profile serves on `http://localhost:5105`. Open it in two browser windows to try the chat and Ping Pong.

With Docker:

```bash
docker build -t gamechat-concept .
docker run -p 8080:8080 gamechat-concept
```

The image listens on `$PORT`, or 8080 when it is not set.

## Configuration

Settings are in `GameChat.Concept/appsettings.json`; no secrets or external services are needed.

| Section | Key | Value |
|---|---|---|
| `Chat` | `HistorySize` | 50 messages replayed to a new connection |
| `PingPong` | `CanvasWidth`, `CanvasHeight` | 800, 500 |
| `PingPong` | `PaddleWidth`, `PaddleHeight`, `PaddleOffset`, `PaddleSpeed` | 10, 90, 10, 3 |
| `PingPong` | `BallRadius` | 8 |
| `PingPong` | `BallInitialSpeed`, `BallMaxSpeed`, `BallAcceleration` | 1.8, 4.0, 1.8 |
| `PingPong` | `WinScore` | 5 |
| `PingPong` | `CountdownSeconds` | 3 |
| `PingPong` | `QueuePromotionDelayMs` | 2000 |

The `PingPong` values are served to the browser at `GET /api/config`, so the client does not duplicate them.

## How it works

Three SignalR hubs, mapped in `Program.cs`:

| Hub | Path | Client-callable methods |
|---|---|---|
| `ChatHub` | `/chathub` | `SendMessage`, `NotifyNameChange`, `NotifyTyping` |
| `PingPongHub` | `/pingponghub` | `JoinGame`, `LeaveGame`, `CancelQueue`, `LeaveQueue`, `SendGameState`, `SendPaddleMove`, `GameOver` |
| `PaintHub` | `/painthub` | `SendDrawAction` |

- Player 1's browser runs the game and sends the state (`SendGameState`) to player 2; player 2 sends paddle moves (`SendPaddleMove`) back. The server relays them and does not run the physics.
- Chat history, the online counter and paint history are singleton services (`ChatHistoryService`, `OnlineCounterService`, `PaintHistoryService`).
- The frontend is static files in `wwwroot/`, with ES modules for chat, Ping Pong and Paint. The SignalR client script is loaded from cdnjs.

## Project structure

```text
GameChat.Concept/
├── Hubs/        # ChatHub, PingPongHub, PaintHub
├── Services/    # in-memory history and online counter
├── Options/     # ChatOptions, PingPongOptions
├── wwwroot/     # index.html, js/, modules/chat, modules/games/{pingpong,paint}
└── Program.cs
Dockerfile
```

## What it does not do

- No persistence, no authentication and no automated tests.
- One Ping Pong match at a time per server process (the match state is static), and no sharing of state across server instances.

## Development

```bash
dotnet build GameChat.Concept.sln
```

There is no test project and no CI workflow.

## License

MIT. See [LICENSE](LICENSE).
