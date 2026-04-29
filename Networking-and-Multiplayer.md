# Networking and Multiplayer

## Overview

The PorismDIMsWorldGenerator plugin provides a centralized networking subsystem that synchronizes chunk generation, terrain edits, and world configuration across server and client instances. Instead of per-world RPC channels, we use a **single shared TCP connection per player** carrying a multiplexed binary protocol, this keeps the reliable RPC channel free for gameplay while streaming large chunk data off-band.

At the heart of the system sits the network manager: a single actor spawned per player that registers all ChunkWorlds they interact with and routes their traffic through one TCP transport. When a client connects, the server sends the world's generator configuration (WorldGenDef), then synchronizes either initial chunks (Base worlds) or on-demand chunks (Shell/World variants) as the client's walkers stream the terrain.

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

The call is typically made on the server side of a login flow or when a player enters a sublevel containing ChunkWorlds.

**Example Blueprint flow:**
```
Event BeginPlay
  → Get All Actors of Class (AChunkWorldBase)
  → For Each: BindNewClientGenerator(PlayerController)
```

### Sending Start/Stop Signals

Once bindings are ready, we multicast control signals:

```
SendClientsStartSignal()    # Tells all clients to call StartGen()
SendClientsStopSignal()     # Tells all clients to call StopGen()
```

These are multicast RPCs, they route through the reliable channel to all connected clients. Use them to synchronize generator lifecycle across the network.

### Sharing Terraform Changes

When a player or server-side system modifies terrain (blocks, meshes, custom data), the changes are automatically queued in the world's **BlockChangeCalls**, **MeshChangeCalls**, and **CustomDataChangeCalls**. The server's `ShareChunkUpdateCalls()` function serializes these into a packed binary stream and sends them to all bound clients via the multicast **Receive Chunk Update Calls** RPC.

Each change batch includes:
- **Block changes:** voxel edits (position + block value)
- **Mesh changes:** mesh instance updates (position + instance transform)
- **Custom data changes:** arbitrary per-chunk payload mutations

Clients apply these changes frame-by-frame without re-requesting chunk data, keeping bandwidth low and edits synchronized in real time.

## Client-Side Setup

### Receiving the Network Manager

When the server calls `BindNewClientGenerator`, the client receives two RPCs in sequence:

1. **Bind Client To World** – Tells the client which ChunkWorld actor to register and its assigned network ID. (The world must already exist on the client via replication.)
2. **Init TCP Connection** – Provides the server's TCP listen address and an auth token, then the client connects.

If the world actor hasn't replicated yet when **Bind Client To World** arrives, it will fail silently (logged in the editor). **Delay your binding until the world actor is ready**: use `IsActorReady()` or bind the Blueprint callback to the world actor's replication event.

### Processing WorldGenDef

After TCP connects, the server sends the world's **WorldGenDef**: a serialized copy of generator configuration (biomes, materials, meshes, parameters). The client receives it as a buffer, deserializes it back into a `UWorldGenDef` object, then fires:

```
OnClientReceiveWorldGenDef(WorldGenDef) → Blueprint-implementable event
```

**Override this in your world Blueprint to:**
- Swap server-authored materials with client-resident variants
- Adjust LOD bias or terrain parameters for local conditions
- Log the received configuration for debugging

After your Blueprint returns, the world calls `StartGen()` automatically, launching the local generator with the received config. If the generator was already running, this is deferred until WorldGenDef arrives.

### Synchronizing Save Data

Depending on the world subclass:

- **AChunkWorldBase** (full world snapshot): On client bind, the server sends **bulk save data**: all chunks from disk in compressed form. The client writes this to its local caches (`DriveSave`/`MeshSave`) and queues them for loading.
- **AChunkWorldShell** / **AChunkWorldWorld** (streaming): No bulk sync. Instead, clients pull chunks on demand through walker requests (separate from multiplayer setup).

## Replication Model

### What the Network Syncs

- **WorldGenDef:** Sent once per bind, then never again. Both server and client have an identical copy.
- **Bulk chunk save data:** Sent on Base-world binds only, as a continuous TCP stream.
- **Terraform deltas:** Multicast RPCs with packed binary streams of block/mesh/custom-data changes.
- **Chunk requests:** Clients (via walkers) send chunk data requests on TCP. Servers respond with compressed save data.
- **Generator control:** **Send Clients Start Signal** / **Send Clients Stop Signal** multicast RPCs.

### What It Does NOT Sync

- **Individual actor state:** ChunkWorld actors themselves are replicated as standard AActor (transform, replication flags, etc.), but world-specific properties like **Save Target** or **Custom Data Arena Size** are not synchronized, set these identically on all clients beforehand.
- **Real-time voxel changes during generation:** Only **finalized terraform calls** (user edits via the terraforming API) are sent. Procedural generation running on the server does not stream intermediate states.
- **Client-side generator mutations:** If a client modifies terrain locally (outside of received calls), those edits stay local unless explicitly sent back to the server.

## Common Patterns

### Pattern: Login → Bind → Start

```
Player login event (server)
  → Iterate over all ChunkWorlds in the level
     → Call BindNewClientGenerator(PlayerController)
  → Call SendClientsStartSignal()
```

The client receives the binding RPC, connects TCP, receives WorldGenDef, then the start signal arrives (multicast) and the client launches its generator.

### Pattern: Synchronized Edits

```
Player terraform action (server)
  → Call World->WriteBlockValuesAndUpdate(changes)
  → Server's Tick sees BlockChangeCalls populated
     → Calls World->ShareChunkUpdateCalls()
     → Packed block delta sent via multicast RPC
  
Client Tick
  → Receives multicast RPC with packed changes
  → Applies WriteBlockValuesAndUpdate(unpacked changes)
  → Mesh updates reflect immediately
```

Both server and client end up with identical block state and meshes.

### Pattern: Reconnect on TCP Failure

If TCP drops, the client sets `bReconnecting = true` and retry loops. The server can accept reconnects via `RequestTcpReconnect()`:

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

1. **Implement the transport interface:**
   - `Send(data, size)` → sends bytes (may be partial write)
   - `Recv(buffer, size)` → receives bytes (may be partial read)
   - `WaitForData(timeout)` → blocks until readable or timeout
   - `IsConnected()` → returns status

2. **Implement the factory interface:**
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
- **Configure biomes, materials, and procedural generation**: [World Generator Definition](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator-Definition).
- **Tune RPC overhead and packet packing**: [Performance Tuning](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/Performance-Tuning).
- **The actor that owns the network manager binding**: [World Generator](https://github.com/EnginFirestorm/PorismDIMsWorldGenDoc/wiki/World-Generator).

---

![TODO: Server-client TCP flow diagram with BindNewClientGenerator → InitTcpConnection → WorldGenDef → StartSignal]()

![TODO: Client state machine: connects → TCP handshake → WorldGenDef deserialization → OnClientReceiveWorldGenDef → StartGen]()
