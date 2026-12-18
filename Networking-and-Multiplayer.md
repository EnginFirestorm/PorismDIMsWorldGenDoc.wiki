# Networking and Multiplayer

## Overview

The PorismDIMsWorldGenerator plugin provides a centralized networking subsystem that synchronizes chunk generation, terrain edits, and world configuration across server and client instances. Instead of per-world RPC channels, we use a **single shared TCP connection per player** carrying a multiplexed binary protocol, this keeps the reliable RPC channel free for gameplay while streaming large chunk data off-band.

At the heart of the system sits the network manager: a single actor spawned per player that registers all ChunkWorlds they interact with and routes their traffic through one TCP transport. When a client connects, the server sends the world's generator configuration (WorldGenDef), then synchronizes either initial chunks (Base worlds) or on-demand chunks (Shell/World variants) as the client's walkers stream the terrain. The four variants are explained on [Generator Variants](Generator-Variants).

The TCP listener needs no setup and has no setting. The server listens on the game port plus 100, so on `7877` with Unreal's default port `7777`, and if that port is taken it tries the next nine. The client connects to the host it joined the game on, and the port reaches it through the bind. For a dedicated server or a hosted listen server that means: open TCP `7877` to `7886` in the firewall next to the game port.

<p><img width="896" alt="Server and client each with two ChunkWorlds behind one network manager: Unreal RPCs carry binding and connection setup, one TCP connection per player carries the world definition, save data and terraform changes, every frame tagged with its WorldNetId" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Networking-and-Multiplayer/overview.png" /></p>

## Server-Side Setup

### Binding Players to Generators

When a new player joins, we bind their controller to each ChunkWorld they should access:

```
BindNewClientGenerator(PlayerController) → AChunkWorldNetManager*
```

This Blueprint-callable function (on the world actor):
1. Allocates a unique network ID for this world-player pair
2. Spawns a network manager for the player (reused across all their worlds)
3. Sends an RPC telling the client to connect to the TCP listener
4. Queues the server to send the WorldGenDef and initial save data

The call is typically made on the server side of a login flow or when a player enters a sublevel containing ChunkWorlds. It needs the server's generator to be running and returns nothing before `StartGen()`.

The bind alone does not subscribe the player to chunk visibility. [Add Chunk World Walker](Multi-Actor-Streaming#registering-walkers) is still required to actually stream chunks to that client.

<p><img width="896" alt="The messages after BindNewClientGenerator, from top to bottom: the InitTcpConnection RPC, the client connecting over TCP, the WorldGenDef over TCP, the BindClientToWorld RPC, OnClientReceiveWorldGenDef on the client, then the save data" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Networking-and-Multiplayer/bind-sequence.png" /></p>

**Example Blueprint flow:**
```
Event OnPostLogin (Game Mode)
  → Get All Actors of Class (AChunkWorldBase)
  → For Each: BindNewClientGenerator(PlayerController)
```

<p><img width="896" alt="The bind flow as a Blueprint graph in the Game Mode: Event OnPostLogin, Get All Actors Of Class with Chunk World Base as the class, a For Each Loop, and Bind New Client Generator on every world with the New Player as the Player" src="https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/images/Networking-and-Multiplayer/bind-graph.png" /></p>

### Sending Start/Stop Signals

The start and the stop of the generator reach the clients as two multicast signals:

```
SendClientsStartSignal()    # Tells all clients to call StartGen()
SendClientsStopSignal()     # Tells all clients to call StopGen()
```

These are reliable multicast RPCs, and the server sends them itself: `StartGen()` on the server sends the start signal, `StopGen()` the stop signal. A client that is bound while the server's generator already runs does not wait for a signal. The bind tells it so, and it starts as soon as the WorldGenDef has arrived. Both functions are C++ only. There is no Blueprint node for them, and no need for one.

### Sharing Terraform Changes

When the server modifies terrain (blocks, meshes, custom data) through the [terraforming functions](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming), the changes are automatically queued in the world's **BlockChangeCalls**, **MeshChangeCalls**, and **CustomDataChangeCalls**. The server's `ShareChunkUpdateCalls()` function serializes them into packed binary streams and sends them to every bound client over the TCP channel. A client whose TCP connection is not up yet receives nothing until it is.

Only changes made **on the server** are shared. A client that calls a terraforming function changes its local copy and nothing else, the plugin has no path from a client to the server. For a player's edit, send an RPC of your own to the server and call the terraforming function there. The server then distributes the change to everyone.

Each change batch includes:
- **Block changes:** voxel edits (position + block value)
- **Mesh changes:** mesh instance updates (position + instance transform)
- **Custom data changes:** [custom block values](Custom-Block-Values) (block + slot + value)

Clients apply these changes frame-by-frame without re-requesting chunk data, keeping bandwidth low and edits synchronized in real time.

## Client-Side Setup

### Receiving the Network Manager

When the server calls `BindNewClientGenerator`, the client receives two RPCs:

1. **Init TCP Connection**: provides the server's TCP listen address and an auth token, then the client connects.
2. **Bind Client To World**: tells the client which ChunkWorld actor to register and its assigned network ID. (The world must already exist on the client via replication.)

The order they arrive in does not matter to you, the client holds TCP data back until the bind is there. The bind can also overtake the world actor's own replication. That case is handled for you: the network manager keeps the bind and completes it as soon as the actor has arrived on the client, so there is nothing to delay on your side.

### Processing WorldGenDef

After TCP connects, the server sends the world's **WorldGenDef**: a serialized copy of generator configuration (biomes, materials, meshes, parameters). The client receives it as a buffer, deserializes it back into a `UWorldGenDef` object, then fires:

```
OnClientReceiveWorldGenDef(WorldGenDef) → Blueprint-implementable event
```

**Override this in your world Blueprint to:**
- Swap server-authored materials with client-resident variants
- Adjust settings that only change how the world looks on this client
- Log the received configuration for debugging

Leave everything that shapes the terrain alone (noise, biomes, block and chunk sizes). The client generates its terrain itself from this definition, so a change there gives it a different world than the server's.

After your Blueprint returns, the world calls `StartGen()` automatically, launching the local generator with the received config.

### Synchronizing Save Data

Depending on the world subclass:

- **AChunkWorldBase** (full world snapshot): On client bind, the server sends **bulk save data**: every loaded chunk in compressed form, with its blocks and meshes. [Custom block values](Custom-Block-Values) are not part of this first snapshot, only their later changes are sent. The client stores the data and queues the chunks for loading.
- **AChunkWorldShell** / **AChunkWorld** (streaming): No bulk sync. The client runs its own generator from the received WorldGenDef and builds the terrain itself. For every chunk its walkers need, it asks the server for that chunk's save data (the edits), and the server answers with it.

## Replication Model

### What the Network Syncs

- **WorldGenDef:** Sent once per bind, then never again. Both server and client have an identical copy.
- **Bulk chunk save data:** Sent on Base-world binds only, as a continuous TCP stream.
- **Terraform deltas:** packed binary streams of block, mesh and custom-data changes on the TCP channel.
- **Chunk requests:** Clients (via walkers) send chunk data requests on TCP. Servers respond with compressed save data.
- **Generator control:** **Send Clients Start Signal** / **Send Clients Stop Signal** multicast RPCs.

### What It Does NOT Sync

- **Individual actor state:** ChunkWorld actors themselves are replicated as standard AActor (transform, replication flags, etc.), but world-specific properties like **Save Target** or **Custom Data Arena Size** are not synchronized, set these identically on all clients beforehand.
- **Real-time voxel changes during generation:** Only **finalized terraform calls** (user edits via the terraforming API) are sent. Procedural generation running on the server does not stream intermediate states.
- **Client-side generator mutations:** If a client modifies terrain locally (outside of received calls), those edits stay local. The plugin has no client-to-server path for edits, see [Sharing Terraform Changes](#sharing-terraform-changes) for the pattern.

## Common Patterns

### Pattern: Login → Bind → Start

```
Player login event (server)
  → Iterate over all ChunkWorlds in the level
     → Call BindNewClientGenerator(PlayerController)
```

The client receives the binding RPC, connects TCP, receives the WorldGenDef and launches its own generator. If the server later stops and restarts its generator, the stop and start signals carry that to the clients.

### Pattern: Synchronized Edits

```
Player terraform action (client)
  → Your own RPC to the server (Run on Server)

Server
  → Call Set Block Value By Block World Pos (or any other terraforming function)
  → The server's tick sends the queued changes to every bound client over TCP

Client Tick
  → Receives the packed changes
  → Applies them to its local copy
  → Mesh updates reflect immediately
```

Both server and client end up with identical block state and meshes.

### Pattern: Reconnect on TCP Failure

If TCP drops, the client reconnects on its own, there is nothing for you to do. It retries every 3 seconds, and the server answers each attempt through `RequestTcpReconnect()`:

```
TCP connection lost on client
  → Client calls RequestTcpReconnect() RPC (server-side)
  → Server generates new auth token, sends InitTcpConnection again
  → Client connects with new token
  → TCP receiver thread resumes
```

Chunk requests are replayed if they were in flight.

## Custom Transport (Advanced)

By default, we use TCP. To substitute a custom transport (e.g., Steam Networking Sockets):

1. **Implement the transport interface** `IChunkWorldNetTransport`:
   - `Close()` → ends the connection
   - `Send(data, size)` → sends bytes (may be partial write)
   - `Recv(buffer, size)` → receives bytes (may be partial read)
   - `WaitForData(timeout)` → blocks until readable or timeout
   - `IsConnected()` → returns status

2. **Implement the factory interface** `IChunkWorldNetTransportFactory`:
   - `StartListening(callback)` → server-side accept loop
   - `StopListening()` → server-side cleanup
   - `CreateConnection(address)` → client-side connect to server
   - `GetConnectionAddress()` → return string for the RPC

3. **Install before any world binds:**

```cpp
// In your plugin's StartupModule():
AChunkWorldNetManager::SetTransportFactory(
    MakeShared<MyCustomTransportFactory>()
);
```

The manager will use your factory for all subsequent connections.

## TCP Message Protocol

The multiplexed TCP protocol is binary and compact:

- **Header:** `[worldNetId: i32][messageType: i32][dataSize: i32]`
- **Payload:** Raw bytes (variable length)

Message types:
- `WorldSaveData` (0): Compressed chunks (server → client)
- `BlockChanges` (1): Terraform block deltas (server → client)
- `MeshChanges` (2): Terraform mesh deltas (server → client)
- `ChunkDataRequest` (3): Client requests chunks (client → server)
- `WorldGenDefData` (4): Generator config (server → client)
- `BulkSaveData` (5): All chunks for Base worlds (server → client)
- `CustomDataChanges` (6): Custom data mutations (server → client)

Each world uses its assigned **world net ID** as the multiplexer.

## Where to go next

- **First-time multiplayer setup**: [How to Use](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/How-to-Use) for the standard player and walker registration on both server and client.
- **Stream chunks around walkers in multiplayer**: [Multi-Actor Streaming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Multi-Actor-Streaming) and [Chunk World Walker](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Chunk-World-Walker).
- **Apply terraform edits and replicate them**: [Terraforming](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Terraforming).
- **Configure biomes, materials, and procedural generation**: [WorldGen Config Window](WorldGen-Config-Window) and [Biome Configurations](Biome-Configurations).
- **The actor that owns the network manager binding**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).