# Overview
The `infinite_buffering` setting controls whether GhostScript should automatically terminate loops that exceed 1M loops.

# Value Restriction
Value is a `bool`.

# Default
The default value is `true`.

# Controls
This setting controls whether GhostScript should automatically terminate loops that run for more than 1M iterations.\
This setting is used to protect your CPU from infinite loops, which can be very dangerous, especially on older systems.