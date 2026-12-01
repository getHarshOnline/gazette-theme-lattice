# gazette-theme-lattice

Lattice is the Gazette world used by Causality. Its pages make relations readable through exact notation, orthogonal analytical forms and depth used only where it helps. The accepted relation field opens the inquiry on Home; reading pages stay calm and precise. [WORLD.md](WORLD.md) describes the accepted Home opening, the nine design axes, how much expression each kind of page carries and the motifs still to draw.

[![Causality Home with native Lattice motion](docs/preview.gif)](https://causality.in/)

The [presentation package](presentation.toml) extends `gazette-theme-base` using the `lattice` values from `design-tokens`. Base owns shared behavior; the world supplies presentation, and the workspace supplies words, media and destinations. [Compositions](docs/compositions.md) describes the selectors, authoring forms and source bindings.

## Build and check

Bind `theme:lattice`, `theme:base` and the resources declared in `presentation.toml` in a Gazette workspace. Gazette’s `docs/theme-reference.md` describes the engine contract; Base’s `docs/start-a-world.md` describes fixture bindings and its README gives the shared verification command. This package is not a standalone site.

Change values at `design-tokens`, then run its `npm run build`, `npm run capture` and `npm run check:captures`. [Token sources](tokens/SOURCE.md) and [font sources](fonts/SOURCE.md) list the captured inputs and their licences. The delivered display, reading and system faces are WOFF2 resources.

Inspect all seven compositions of the field: the six inquiry rests and the quiet closing. Check the passage into the closing, the motion when the reader moves back through the field, and the complete still captured for each composition. Run the neutral research fixture with explicit resource bindings when its forms change; inspect notation, tables and the reading tree. Cover light and dark, normal and reduced motion, wide and handheld layouts, opened controls and print. A passing build establishes neither visual continuity nor design acceptance, so inspect each one. Start with [AGENTS.md](AGENTS.md).

## Licence

Lattice is licensed under the MIT License with an attribution term: a site built with it keeps a footer credit stating that it was made using Gazette, such as "Made using Gazette", linking to [rawthoughts.in/gazette](https://rawthoughts.in/gazette/), and a link to this repository. [LICENSE](LICENSE) gives the full terms and the files that keep their own. The fonts are under the SIL Open Font License 1.1, with each family's licence in [fonts](fonts/). The relation field's adapted shader kernels keep their MIT licence in [scripts/relation-LICENSE.txt](scripts/relation-LICENSE.txt).

The preview shows content from the publication this world was made for, which this repository does not license: footage and artwork purchased from a vendor under licence, and the portrait and publication art of [Harsh](https://getharsh.in). All rights reserved; not for reuse from this repository.
