<html><head></head><body><h1>PSP-ICE Protocol Specification</h1><p>This document defines the communication protocol used between the PSP-ICE client and gateway.</p><p>The protocol is designed for low-latency communication over the PSP's Wi-Fi connection while remaining simple enough to implement in PSP homebrew.</p><h2>Design Goals</h2><p>The protocol is designed around the following requirements:</p><ul><li><p>Low latency</p></li><li><p>Small packet sizes</p></li><li><p>Simple implementation</p></li><li><p>Support for unreliable UDP transport</p></li><li><p>Explicit protocol versioning</p></li><li><p>Sequence numbers for detecting lost or reordered packets</p></li><li><p>Separate logical channels for control, video, input, and audio</p></li></ul><hr><h1>Transport</h1><p>The current prototype uses:</p><pre><code class="language-text">Transport: UDP
Default port: 39000
Byte order: Network byte order (big-endian)
</code></pre><p>The PSP and gateway communicate using UDP datagrams.</p><pre><code class="language-text">┌─────────┐
│   PSP   │
└────┬────┘
     │
     │ UDP
     │
     ▼
┌─────────────┐
│   Gateway   │
└─────────────┘
</code></pre><p>UDP was selected because the protocol prioritizes latency over guaranteed delivery.</p><p>For example, receiving an old video frame several hundred milliseconds late is generally worse than dropping it.</p><hr><h1>Packet Structure</h1><p>Every PSP-ICE packet begins with a fixed 14-byte header.</p><pre><code class="language-text">Offset  Size  Field
------  ----  ----------------
0       4     Magic
4       1     Version
5       1     Channel
6       1     Message Type
7       1     Flags
8       4     Sequence
12      2     Payload Length
14      N     Payload
</code></pre><p>Total packet size:</p><pre><code class="language-text">14 + Payload Length
</code></pre><p>All multi-byte integer fields use network byte order (big-endian).</p><hr><h1>Header Fields</h1><h2>Magic</h2><pre><code class="language-text">Size: 4 bytes
Value: "ICE1"
</code></pre><p>The magic value identifies a PSP-ICE packet.</p><p>In hexadecimal:</p><pre><code class="language-text">49 43 45 31
</code></pre><p>Packets with an invalid magic value must be rejected.</p><hr><h2>Version</h2><pre><code class="language-text">Size: 1 byte
Current version: 1
</code></pre><p>The version identifies the protocol format.</p><p>The version is checked before interpreting the remainder of the packet.</p><p>Future incompatible protocol changes should increment this value.</p><hr><h2>Channel</h2><pre><code class="language-text">Size: 1 byte
</code></pre><p>The channel identifies the purpose of the packet.</p><p>Current channels are:</p>
Value | Channel | Direction | Purpose
-- | -- | -- | --
0 | CONTROL | Bidirectional | Session management and keepalive
1 | VIDEO | Gateway → PSP | Video frames
2 | INPUT | PSP → Gateway | Controller state
3 | AUDIO | Gateway → PSP | Audio transport

<p>The protocol does not currently implement a generic reliable-delivery layer.</p><p>Reliability should be implemented only where it is necessary.</p><hr><h1>Session Model</h1><p>The intended connection sequence is:</p><pre><code class="language-text">PSP                         Gateway
 │                            │
 │────── HELLO ──────────────►│
 │                            │
 │◄───── PONG ────────────────│
 │                            │
 │──── INPUT_STATE ──────────►│
 │──── INPUT_STATE ──────────►│
 │──── INPUT_STATE ──────────►│
 │             ...            │
</code></pre><p>Future versions may expand the handshake to exchange:</p><ul><li><p>Protocol capabilities</p></li><li><p>Video capabilities</p></li><li><p>Audio capabilities</p></li><li><p>Client version</p></li><li><p>Display information</p></li><li><p>Supported codecs</p></li></ul><hr><h1>Compatibility</h1><p>Protocol versioning is mandatory.</p><p>The current protocol version is:</p><pre><code class="language-text">1
</code></pre><p>Implementations should not assume that a future version has the same packet format.</p><p>For incompatible changes:</p><pre><code class="language-text">Version 1
   ↓
Version 2
</code></pre><p>A receiver that does not support the requested protocol version should reject the connection rather than attempting to interpret an incompatible packet.</p><p>Compatible extensions should preferably use new message types or reserved fields.</p><hr><h1>Current Implementation</h1><p>The protocol is currently implemented in both the PSP client and development gateway.</p><p>PSP:</p><pre><code class="language-text">psp/include/protocol.h
</code></pre><p>Gateway:</p><pre><code class="language-text">gateway/src/protocol.py
</code></pre><p>Both implementations use the same:</p><ul><li><p>Magic value</p></li><li><p>Protocol version</p></li><li><p>Channel IDs</p></li><li><p>Message IDs</p></li><li><p>Header layout</p></li><li><p>Input payload format</p></li><li><p>Network byte order</p></li></ul><p>The protocol implementation should remain synchronized between these two components.</p><hr><h1>Future Extensions</h1><p>Possible future protocol additions include:</p><ul><li><p>Capability negotiation</p></li><li><p>Connection/session IDs</p></li><li><p>Video fragmentation</p></li><li><p>Video frame IDs</p></li><li><p>Keyframe requests</p></li><li><p>Audio packets</p></li><li><p>Audio timestamps</p></li><li><p>Latency measurement</p></li><li><p>Synchronization timestamps</p></li><li><p>Reliable control messages</p></li><li><p>Compression</p></li><li><p>Protocol error messages</p></li></ul><p>These features should be added without unnecessarily increasing packet size or implementation complexity.</p><hr><h1>Summary</h1><p>The PSP-ICE protocol currently uses a compact fixed header followed by a variable-length payload:</p><pre><code class="language-text">┌────────┬─────────┬─────────┬────────┬──────────┬──────────────┬─────────┐
│ Magic  │ Version │ Channel │ Type   │ Flags    │ Sequence     │ Length  │
│ 4 byte │ 1 byte  │ 1 byte  │ 1 byte │ 1 byte   │ 4 bytes      │ 2 bytes │
└────────┴─────────┴─────────┴────────┴──────────┴──────────────┴─────────┘
                                      14-byte header
┌─────────────────────────────────────────────────────────────────────────┐
│                              Payload                                    │
└─────────────────────────────────────────────────────────────────────────┘
</code></pre><p>The current protocol provides the foundation for communication between the PSP and Linux gateway.</p><p>The immediate implementation focus is input and control traffic. Video and audio channels are reserved for the next stages of development.</p></body></html>