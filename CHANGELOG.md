# 2.4.0

Adds Russian, Italian, Indonesian and Vietnamese: sixteen languages in the dock, appearance controls and quick starts. The dock opens in your Godot editor language when it is supported; a language you already chose is kept. Profiles, saves and the runtime API are unchanged.

# 2.3.0


Clean Light and Dark themes are the primary options. Fableweld and Gold remain optional. Appearance preferences are saved separately from game progress.

Text can be shown at100%,125% or150%. Find action searches visible enabled buttons and moves keyboard focus without executing an action. Scrolling follows keyboard focus. The new controls support all twelve existing languages and refresh when the interface language changes.

Theme resources are lazy and bounded; immutable color palettes are reused. Appearance controllers do not poll the scene every frame.

Preview presentation now skips unchanged requests while retaining simulation ticks and time, play-state, language and authoring invalidation.

The addon is a separate download from the optional example game. Existing authored IDs, game-language settings and save formats are preserved.


# 2.2.0

Five new languages: Polish, Korean, Traditional Chinese, Turkish and Ukrainian. Adds localized quick starts and reduces repeated status-message processing. Optional example translations and signs updated separately. No clock-core or profile-schema changes from 2.1.0.

# Changelog

## 1.4.0
- New three-step, Lite-only editor workflow with file pickers and optional file details.
- Glossed indigo surfaces, rose actions, clear typography and a live clock dial.
- Original Lumen Vale 3D courtyard: walking, proximity interactions, market hours, resting, seasonal gardens and example lighting driven by the Lite clock.
- Showcase polish: scheduled shopkeeper, animated koi/ripples, cat and bell interactions, wind and chimney smoke, original synthesized sounds with mute, smoother movement/jogging, zoom/photo view, seasonal color transitions, static scenery batching and safe tour cancellation/restart.
- Showcase art rework: articulated original characters, sculpted tabby cat, original koi, branching leafy trees, petal flowers, curved meadow grass, readable typeset signs, timber/plaster detail, rounded cobbles, slate tiles, closer camera and compact controls. Forward+ desktop lighting, seasonal bare trees and roof snow; two original AI-assisted foliage/timber textures.
- Visual depth: surrounding terrain/grove, crafted dormers and facades, garden gate, barrels/produce/carts/ferns, painted face/eye detail, and corrected local slate scaling/color space.
- Smaller illustrated 2D learning example retained separately.
- Install archive restricted to addons/rpg_time, with colocated MIT license, README and docs.
- Stable public display name Time & Seasons; price/license stated separately.
- Core clock API, script UIDs and saved-profile schema unchanged from the public release.

See the release manifest and platform records for exact package hashes and publication status.

### Separate downloads and languages
- Addon-only installer works without example assets. Editable Lumen Vale and the Windows demo are optional separate downloads.
- English plus Spanish, Brazilian Portuguese, Simplified Chinese, Japanese, French and German interfaces and quick starts.
- Lumen Vale dialogue, prompts, narration, help and sign textures translated, including natural localized place names. Language switching preserves clock state and uses one sign atlas at a time.
- Core API, schema, paths and UIDs remain compatible.
