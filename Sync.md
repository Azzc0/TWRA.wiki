# Sync
By default, the addon will announce when a new import is made. A timestamp is used to differentiate the most recent import. Anyone seeing this message will compare their own timestamp, and if they are on an older version, they will ask for the new data.

The data is converted to a string, compressed with Huffman compression, and base64 encoded during import. This string will then be used to send data to other clients.

Receiving data is quite taxing, and noticeable slowdown is to be expected. Do not import large data sets while in combat, and use caution when importing new data to avoid disrupting the raid unnecessarily.

When everyone is on the same version (timestamp), the only real sync feature is the synced navigation to make sure everyone's on the same page (pun intended).

These messages are not shown to players.