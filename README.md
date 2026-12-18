# bobfont

**bobfont — the fonts — authoring, tooling, and rasterization support category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/fontforge | fontforge/fontforge | 3df0870baa95839302ce7aa7b656ade0252d19fd |
| libs/fonttools | fonttools/fonttools | 0a57ed7bafc2cb51e7ae7c1d859edafbaf226f88 |
| libs/msdfgen | Chlumsky/msdfgen | 32bd963d1377f107805ca7ab2b729ca54e0285fb |
| libs/libraqm | HOST-Oman/libraqm | 08ee1537e63f93bf926498e12b12ed15ee383216 |

Boundary (registry §8.6): font RENDERING and shaping engines — FreeType and HarfBuzz — are already pinned in bobgfx (libs/freetype, libs/harfbuzz) and are cross-referenced, not duplicated here. bobfont is the authoring/tooling side: FontForge (editor), fonttools (font manipulation), msdfgen (SDF atlas generation), libraqm (complex-text layout glue).
