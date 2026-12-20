# Pointman 3D Display

Erik Ivan Rivera, DBA D3M13N 𖤐 CAPSULECRAFT.

One full-viewport 3D radar screen. It connects to the local Pointman daemon
bridge at `ws://127.0.0.1:8765`, renders only peers present in real
snapshots from that bridge, and sends a ping back on open and on tap.
Drag to orbit; wheel or pinch to zoom.

Honesty: with no daemon running, or no fresh snapshot, the screen shows an
empty radar and an `UNAVAILABLE` chip. No peers, positions, or readings are
invented. The backend wiring lives in the private motherboard pack; this
public pack is the screen only.
