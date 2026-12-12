# rt_cinema.entpkg

Real-time hardware ray-tracing (`native.trace@2`), native `SHADER_F16`, HiDPI `scale()`-adaptive & DRS-ready, and zero-asset 16× anisotropic GPU PBR rendering building blocks for [Entelechy](https://github.com/Fynn-3D/entelechy).

## Installation

Clone directly into your local Entelechy package shelf and point `ENTELECHY_PACKAGES` at the shelf directory:

```sh
git clone https://github.com/entpkg/rt_cinema.entpkg
export ENTELECHY_PACKAGES="$PWD"
```

Reference it by name from any `.esn` scene or `.ent` document:

```text
use "rt_cinema.entpkg";
```

## Dependencies

Depends only on Entelechy's built-in atom packages (`random.entpkg`, `geometry.entpkg`, `raster.entpkg`, `image.entpkg`).

## What It Provides

### Drop-in Sub-Graphs (`graphs/`)
- **`graphs/gtao.esn`**: Capped half-resolution (`<= 960×600`) native `SHADER_F16` 12-tap Screen-Space GTAO + 5-step contact shadows + depth-and-normal edge-preserving 3×3 bilateral denoise (`Grid<Surface>` → `Grid<Vec2 as f16>`).
- **`graphs/gtao_jitter.esn`**: Jitter-aligned spatio-temporal R2+IGN variant taking `taa_state` so Halton-jittered raster pipelines converge 8× cleaner GTAO and contact shadows with zero edge bleed (freezes cleanly when TAA is off).
- **`graphs/rt_shadows.esn`**: Zero-stall capped half-resolution (`rt_dims` with `render_scale` for DRS) multi-mesh hardware RT soft sun shadows (`native.trace@2 { flags = 1 }`) with GPU indirect ray compaction, distance-adaptive sun disk penumbra, and smooth 2×2 bilinear readout (`rt_sample_shadow_hits`).
- **`graphs/ssgi.esn`**: Capped quarter-resolution (`<= 400×225`) multi-bounce Screen-Space Dynamic GI (`8`-tap R2+IGN stratified hemisphere bounce tracer against previous-frame lit HDR radiance → camera-reprojected temporal EMA accumulation → stride-1.5 depth & 3D-normal bilateral denoiser, `~0.43 ms` GPU). Returns `Grid<Vec4 as f16>` (`xyz = indirect diffuse irradiance`, `w = sky visibility`).
- **`graphs/sssss.esn`**: Jimenez / Burley 2-pass separable Screen-Space Subsurface Scattering (`H + V`) guided by `aux.w` (`skin_sss_mask [0..1]`) and `hdr.w` (linear depth), with crisp pore-preserving RGB diffusion, highlight guard, and zero-ALU early-out on non-skin pixels.
- **`graphs/cinema_finish.esn`**: Complete DRS-ready `SHADER_F16` filmic post-processing stack (`sanitize_hdr` + volumetric composite → zero-flicker Catmull-Rom Halton 8-sample TAA with zero-cost static init, unjittered reprojection, motion-gated disocclusion & `cut_id` reset → capped `480×270` optical bokeh DOF & bloom → FidelityFX anti-ringing RCAS + optional UE5 Local Exposure + AgX / ACES / Troy Sobotka AgX Punchy filmic grade → FXAA).
- **`graphs/cinema_finish_dynamic.esn`**: Action-game / skinned-character variant taking `motion: Grid<Vec4 as f16>` (`xyz` world-space vertex displacement + `w` reactive translucency/VFX mask) with 5-tap Catmull-Rom history reprojection, 3×3 silhouette velocity dilation, and symmetric near-field foreground uncover/cover flushing for zero-ghosting blades, cloaks, and hair.
- **`graphs/cinema_post.esn`**: Standalone Post-TAA filmic finish (`Image` linear HDR + depth-in-w → Optical Bokeh DOF → Wide-Halo Bloom → FidelityFX RCAS + optional UE5 Local Exposure + AgX (`tone_mode = 0`), ACES (`1`), or AgX Punchy (`2`) + optional `toe_power`, `encode_srgb` & `fxaa_subpixel` → FXAA) for scenes that composite fast translucent VFX/fire/rain after temporal resolve.

### Kernels & Pure Functions (`kernels/`)
- **`kernels/taa.ent`**: `RtTaaState`, `rt_apply_clip_jitter`, `rt_cinema.cut_none@1`, `rt_cinema.motion_none@1`, `rt_cinema.taa_start@1`, `rt_cinema.taa_step@1`, `rt_cinema.taa_init@1`, `rt_cinema.taa_init_like@1`, `rt_cinema.taa_resolve@1`, `rt_cinema.taa_resolve_dynamic@1`.
- **`kernels/gtao.ent`**: `rt_safe_norm`, `rt_cinema.sun_const@1`, `rt_cinema.screen_ao@1`, `rt_cinema.screen_ao_jitter@1`, `rt_cinema.ao_blur@1`, `rt_cinema.ao_blur_sharp@1`.
- **`kernels/ssgi.ent`**: `rt_cinema.ssgi_same_lens@1`, `rt_cinema.ssgi_init@1`, `rt_cinema.ssgi_meta_init@1`, `rt_cinema.ssgi_hdr_init@1`, `rt_cinema.ssgi_trace@1`, `rt_cinema.ssgi_temporal@1`, `rt_cinema.ssgi_denoise@1`.
- **`kernels/sssss.ent`**: `rt_cinema.sssss_pass@1`.
- **`kernels/rt_helpers.ent`**: `rt_invalid_ray`, `rt_logical_extent`, `rt_sample_shadow_hits`, `rt_cinema.same_lens@1`, `rt_cinema.rt_dims@1`, `rt_cinema.rt_dims_of@1`, `rt_cinema.rt_probe_init@1`, `rt_cinema.rt_gaze_probes@1`, `rt_cinema.rt_shadow_rays@1`.
- **`kernels/pbr_maps.ent`**: Zero-asset `ONCE`-cached `1024×1024` seamless procedural PBR textures (`Grid<Vec4 as unorm8>` + `Grid<Vec2 as unorm8>`) with auto-generated GPU mipmap chains + 16× hardware anisotropic filtering when sampled via 4-arg `at_repeat(..., ddx, ddy)` (or 3-arg `lod`):
  - `kind = 0`: Chiseled River Granite
  - `kind = 1`: Ancient Woodland Oak Bark
  - `kind = 2`: Damp Woodland Floor, Moss & Leaf Litter
  - `kind = 3`: Board-Formed Brutalist Architectural Concrete
  - `kind = 4`: Riveted Battleship Steel Armor Plating
  - `kind = 5`: Honed Dark Basalt Ashlar Plaza Paving
  - `kind = 6`: Cold-Rolled Brushed Stainless Steel Aerospace Livery
  - Helpers: `rt_compute_footprint`, `rt_box_uv`, `rt_box_duv` (crisp axis-aligned architecture), `rt_triplanar_albedo`, `rt_triplanar_normal` (seamless 3-axis blended curved cliffs/rocks/arches), `rt_unpack_normal`, `rt_apply_tangent_normal`.
- **`kernels/weather_wave.ent`**: Smoothly-gated 3D spherical world wavefront (`RtWaveSample`, `rt_eval_world_wave`), 4-layer volumetric cumulus sky (`rt_eval_volumetric_sky`), sub-pixel pinpoint starfield (`rt_eval_stars`), forked lightning (`rt_eval_lightning`), wind-slanted rain streaks (`rt_eval_rain_glint`), and concentric raindrop ripples (`rt_eval_rain_ripples`).
- **`kernels/post.ent`**: `rt_cinema.vol_none@1`, `rt_cinema.sanitize_hdr@1`, `rt_cinema.bright_pass@1`, `rt_cinema.local_luma@1`, `rt_cinema.cinema_grade@1`, `rt_cinema.cinema_grade_le@1`, `rt_cinema.fxaa_adaptive@1` (FidelityFX anti-ringing RCAS + UE5 Local Exposure + AgX / ACES / AgX Punchy + TAA-aware FXAA).

## Verification

Run the standalone package validation and GPU verification replays:

```sh
entelechy package rt_cinema.entpkg
entelechy check rt_cinema.entpkg/tests/showcase.esn rt_cinema.entpkg/tests/dynamic_taa.esn rt_cinema.entpkg/tests/frontier_post.esn
entelechy replay rt_cinema.entpkg/tests/showcase.replay rt_cinema.entpkg/tests/dynamic_taa.replay rt_cinema.entpkg/tests/frontier_post.replay --backend gpu
```

## License

MIT — see [LICENSE](LICENSE).
