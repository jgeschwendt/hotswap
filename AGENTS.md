# hotswap

The crate in each gigantic tool: `ensure` (layout, upgrade agent), `install`, `upgrade` on packslip and its own version dirs (drain, swap, smoke, settle or roll back), `forget`, `root`.

- The design is `docs/index.html`, the only design source; `docs/page.css` holds only what is hotswap's.
- `mise run check` is the gate; `cargo test -- --ignored` runs the real packslip and grove.
