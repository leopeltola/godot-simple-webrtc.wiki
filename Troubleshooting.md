# Troubleshooting

## Missing WebRTC backend in Godot

Symptoms:

- errors about `WebRTCPeerConnectionExtension` virtual methods

Fix:

- install/enable native WebRTC plugin (for your platform)

## `topology_mismatch` error on join

Cause:

- joining room with different topology than room was created with

Fix:

- join with matching topology
- check lobby metadata before join

## No lobbies shown

Checks:

- server is running
- URL points to right host/port
- HTTP `GET /lobbies` returns data
- host created room and has not disconnected

## Connection reaches signaling but not P2P

Checks:

- TURN/STUN config is valid (`ICE_SERVERS_JSON`)
- firewall/NAT conditions allow traversal
- TURN credentials are correct and not expired

## Stale sessions after tests

Behavior:

- stale room pruning runs periodically

Tip:

- wait prune interval or restart signaling server during local stress testing
