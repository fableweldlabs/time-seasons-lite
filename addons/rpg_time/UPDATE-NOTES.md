# 2.4.0 · Sixteen languages and faster setup

Adds Russian, Italian, Indonesian and Vietnamese to the dock, appearance controls, quick starts and the optional Lumen Vale example. Sixteen languages are now supported.

The dock opens in your Godot editor language when it is supported. If you already chose a language in a project, that choice is kept. You can change it at any time in the Language menu.

Quick day lengths set a game day to 5, 10, 20 or 60 real minutes. Press Apply these settings to keep the change.

Saved worlds, clock scenes, period names and the clock API are unchanged.

# 2.3.0 · Appearance and usability

Clean Light and Dark themes are the primary options. Fableweld and Gold remain optional. Appearance preferences are saved separately from game progress.

Text can be shown at100%,125% or150%. Find action searches visible enabled buttons and moves keyboard focus without executing an action. Scrolling follows keyboard focus. The new controls support all twelve existing languages and refresh when the interface language changes.

Theme resources are lazy and bounded; immutable color palettes are reused. Appearance controllers do not poll the scene every frame.

Preview presentation now skips unchanged requests while retaining simulation ticks and time, play-state, language and authoring invalidation.

The addon is a separate download from the optional example game. Existing authored IDs, game-language settings and save formats are preserved.
