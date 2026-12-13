# oxideav-iff

[![CI](https://github.com/OxideAV/oxideav-iff/actions/workflows/ci.yml/badge.svg)](https://github.com/OxideAV/oxideav-iff/actions/workflows/ci.yml) [![crates.io](https://img.shields.io/crates/v/oxideav-iff.svg)](https://crates.io/crates/oxideav-iff) [![docs.rs](https://docs.rs/oxideav-iff/badge.svg)](https://docs.rs/oxideav-iff) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Pure-Rust reader and writer for the EA IFF 85 picture, animation and
sound FORMs: **ILBM** / **PBM** / **ACBM** (Amiga bitplanes), **DEEP**,
**RGB8** / **RGBN** (true colour), **ANIM** (delta animation), **8SVX**
(Amiga voice) and **AIFF** / **AIFF-C** (Apple audio), plus the generic
`FORM` / `LIST` / `CAT ` chunk walker they all share. Zero C
dependencies. The still pictures and animations follow the OxideAV
image-crate contract (`IMAGE_CRATE_API`) at the crate root; the audio
forms are framework-only.

[Engineering notes](ENGINEERING.md) cover IFF chunks, audio examples, ILBM and ANIM variants, and fuzz testing.

## Standalone use

```toml
[dependencies]
oxideav-iff = { version = "0.0.12", default-features = false }
```

```rust
fn main() -> Result<(), oxideav_iff::Error> {
    let palette = oxideav_iff::Palette::from_rgb_triples(&[[0, 0, 0], [255, 255, 255]]);
    let src = oxideav_iff::IffImage::new_indexed(2, 1, vec![0, 1], palette)?;
    let bytes = oxideav_iff::encode(&src, &oxideav_iff::EncodeOptions::default())?;
    if oxideav_iff::probe(&bytes) {
        let info = oxideav_iff::info(&bytes)?;          // header only: width, height, format, frames
        let img  = oxideav_iff::decode(&bytes)?;        // IffImage, native layout (Pal8 / Rgb24 / Rgba)
        let rgba: Vec<u8> = img.to_rgba8();             // tightly packed RGBA, 4 * width bytes per row
        let (w, h) = (img.width(), img.height());
        assert_eq!((w, h, info.frames), (2, 1, 1));

        // Write it back: 24-bit ILBM by default, or quantised bitplanes.
        let opts = oxideav_iff::EncodeOptions::default().with_indexed(true);
        let out: Vec<u8> = oxideav_iff::encode_rgba8(w, h, &rgba, &opts)?;
        assert_eq!(oxideav_iff::decode_rgba8(&out)?.data, rgba);
    }
    Ok(())
}
```

Root items: `probe`, `info -> ImageInfo`, `decode -> IffImage`,
`decode_with(&DecodeOptions)`, `decode_rgb8 -> RgbImage`,
`decode_rgba8 -> RgbaImage`, `decode_all -> Vec<Frame>` (ANIM frames,
DEEP `DBOD`s, `CAT ` / `LIST` children), `decode_from<R: Read>`,
`encode(&IffImage, &EncodeOptions)`, `encode_rgb8`, `encode_rgba8`,
`encode_to<W: Write>`, `encode_all(&[Frame], &EncodeOptions)` (ANIM or
multi-frame DEEP); types `IffImage { width, height, format, planes,
color, metadata, palette, form, n_planes, viewmode, aspect }`,
`IffPixelFormat` (= `PixelFormat`: `Pal8` / `Rgb24` / `Rgba`),
`IffForm`, `Plane`, `ColorInfo` / `ColorRange`, `Metadata`, `Palette`,
`RgbImage` / `RgbaImage`, `ImageInfo`, `Frame { image, delay, index }`,
`DecodeOptions`, `EncodeOptions`, `AnimOp`, `IffError` (= `Error`:
`InvalidData` / `Unsupported` / `LimitExceeded` / `Io`).

The document models stay available below the contract:
`ilbm::parse_ilbm` / `ilbm::encode_ilbm` (`IlbmImage` with every
property chunk — `GRAB`, `DEST`, `SPRT`, `SHAM`, `PCHG`, `CRNG`, `CCRT`,
`DRNG`), `ilbm::parse_acbm` / `encode_acbm`, `ilbm::parse_deep_frames`
/ `encode_deep_frames`, `ilbm::parse_rgb8` / `parse_rgbn`,
`ilbm::parse_tvpp`, `anim::parse_anim` and the per-operation ANIM
encoders, and the `chunk` group walker. See [Format specifics](ENGINEERING.md#format-specifics).

## Framework use

With the default-on `registry` feature the crate depends on
`oxideav-core` and plugs into the framework:

- `register(&mut RuntimeContext)` (also dispatched by
  `oxideav_core::register!` through `oxideav-meta`), `register_codecs`,
  `register_containers`, `register_registries`.
- The **`ilbm` image codec** — `make_decoder` / `make_encoder`
  (`CODEC_ID_STR = "ilbm"`): one packet holding a whole raster `FORM`
  in, one frame in the native layout out (`Pal8` with the palette on the
  frame's palette side-channel plus the palette-alpha record for a
  transparent colour key, `Rgb24`, or `Rgba`); the encoder **declares
  its accepted input layouts** (`ENCODER_PIXEL_FORMATS`, the table under
  *Supported layouts*), refuses anything else by type, and takes
  `IlbmEncoderOptions` from `CodecParameters::options` (the table under
  *Options*; lossless, no `quality`). Its `output_params().pixel_format`
  is the layout the written file decodes to (`Pal8` + palette
  `extradata`, `Rgb24`, `Rgba`), refined from the file after the first
  frame. Both are thin adapters over `decode` / `encode`.
- The frame bridge: `From<IffImage> for VideoFrame`,
  `IffImage::from_video_frame(&VideoFrame, &CodecParameters)` and
  `TryFrom<(&VideoFrame, &CodecParameters)>`. IFF carries no colour
  signalling, so no colour signal is stamped on frames (the standalone
  `ColorInfo` default is a documented convention only).
- The **container demuxers and muxers** of every IFF form, declaring
  the **native layout** (contract rule; flipped together with bmp / tga
  in the round-470 fleet sweep):
  - `iff_ilbm` (ILBM / PBM) and `iff_acbm` declare an **`ilbm` codec
    stream** whose `pixel_format` is what `decode` returns — `Pal8` with
    the `CMAP` as RGB triples in `extradata`, `Rgb24` for 24-bit /
    HAM / per-line-palette pictures, `Rgba` for masked ones — and emit
    the whole `FORM` as one keyframe packet; the registered `ilbm`
    decoder produces the frame with the palette side-channel. Through
    the registry a palette picture therefore decodes to `Pal8` +
    palette where it used to arrive as pre-expanded `Rgba`.
  - `iff_ilbm` also opens a **`CAT ` / `LIST`** of still raster FORMs
    (`ILBM` / `PBM ` / `ACBM` / `DEEP` / `RGB8` / `RGBN`, or a
    blank-typed `CAT ` whose first child is one): one `ilbm` packet per
    decodable child (`pts` = child index), the stream stating the first
    child's shape. Nested `LIST` / `CAT` groups are walked and a
    `LIST`'s `PROP`s are copied into each FORM of their type right after
    its type id (EA IFF 85 §5; the FORM's own chunks override).
  - `iff_deep`, `iff_tvpp`, `iff_rgb8`, `iff_rgbn` emit decoded
    `rawvideo` keyframes in `Rgb24` (opaque pictures — an RGB 8:8:8
    DPEL, the default genlock policy) or `Rgba` (a DPEL alpha / opacity
    component); `iff_deep` passes a §1.5b JPEG body through as `mjpeg`.
    A DEEP / TVPP whose bodies differ in size (`DLOC` per `DBOD`) is an
    `ilbm` codec stream instead — one self-contained uncompressed
    `FORM DEEP` packet per body — since `rawvideo` frames carry no shape.
    A multi-frame FORM with a `DCHG` delay states `frame_rate`.
  - `iff_anim` keeps its composited `Rgba` frames (an animation is a
    playback, like GIF's `decode_all`; the ANIM spec fixes size and
    display mode for the whole animation); `frame_rate` when every frame
    stays up equally long.
  - The muxers accept the same layouts: `iff_ilbm` writes `ilbm`
    packets verbatim and encodes `rawvideo` `Rgba` / `Rgb24` / `Pal8`
    (+ palette `extradata`); the DEEP / RGB8 / RGBN / ANIM muxers take
    `rawvideo` in any of the three.
  - `iff_8svx` emits `pcm_s8` with `channel_layout` `Mono` (no `CHAN`)
    or `Stereo` (`CHAN` STEREO); `aiff` names the PCM id by the sample
    point width (`pcm_s8`, `pcm_s16be` / `le`, `pcm_s24be` / `le`,
    `pcm_s32be` / `le`, `pcm_u8`, `pcm_f32be`, `pcm_f64be`; compressed
    flavours by FourCC), with `channel_layout` for 1 / 2 / 3 channels
    and `bit_rate` for PCM.
- **Stream parameters, never per frame** (core 0.1.42): the `ilbm`
  decoder's `output_params()` is the `width` / `height` /
  `pixel_format` of the frame last returned, and
  `output_params_generation()` moves by one at each returned frame whose
  shape differs from the previous one (a group child or DEEP body of
  another size or layout) — never for a constant stream, palette
  changes included, and across `reset()` under the same rule. Fold it
  into the stream with `OutputParamsWatch`. Each change is also
  announced in-band (core 0.1.43): `receive_frame` returns one
  `Frame::StreamParams` event — payload = the new `output_params()`,
  generation already moved — right before the first frame of the new
  shape; skip it with `is_stream_params()` if the counter is enough.
  The encoder takes the event as a new input shape (the next packet is
  a `FORM` of that shape; refused with `Unsupported` for layouts it does
  not accept), and the `iff_ilbm` muxer writes several packets as a
  `CAT ` (contents type = the common FORM type, four spaces when
  mixed). ANIM (composited `rawvideo` at the canvas size) and the audio
  forms (packets for other crates' decoders) have a constant shape.

## Supported layouts

Decode (native layout of `decode`; `decode_rgba8` / `to_rgba8` always
available and byte-identical to the document-model renderers):

| FORM | Source | Native layout | Notes |
|---|---|---|---|
| `ILBM` / `ACBM` | 1–8 bitplanes + `CMAP`, masking none / transparent colour | `Pal8` + palette | transparent colour = palette entry alpha 0; palette padded to cover every index used |
| `ILBM` / `ACBM` | Extra-Half-Brite (`CAMG` EHB, 6 planes) | `Pal8` + 64-entry palette | the 32 `CMAP` entries mirrored at half intensity |
| `ILBM` / `ACBM` | HAM6 / HAM8 (`CAMG` HAM, or the assumed-HAM6 reading of a 6-plane file with no usable `CAMG`) | `Rgb24` | no indexed representation of the hold-and-modify state |
| `ILBM` / `ACBM` | `SHAM` / `PCHG` per-line palettes | `Rgb24` (`Rgba` with a transparent colour) | one table per scanline cannot ride on `Pal8` |
| `ILBM` / `ACBM` | `HasMask` mask plane, `mskLasso` seed fill | `Rgba` | per-pixel alpha |
| `ILBM` | 24 bitplanes, no `CMAP` | `Rgb24` | literal RGB (R, G, B planes) |
| `PBM ` | chunky 8 bpp + `CMAP` | `Pal8` + palette | `Rgba` under `mskLasso` |
| `DEEP` | `DPEL` with / without ALPHA or OPACITY | `Rgba` / `Rgb24` | components scaled to 8 bits (top 8 bits of deeper ones); NOCOMPRESSION, RUNLENGTH, TVDC with `DecodeOptions::tvdc_table` |
| `RGB8` / `RGBN` | Turbo Silver genlock RLE | `Rgb24` (`Rgba` under `GenlockPolicy::BrushTransparency`) | RGBN guns are 4-bit, nibble-replicated |
| `ANIM` | ops 0, 1, 2, 3, 4, 5, 7, 8 | as the seed frame (`Pal8` unless HAM / masked) | `decode` = seed frame, `decode_all` = every frame with its display duration |
| `CAT ` / `LIST` | raster `FORM` children (nested groups walked, `LIST` `PROP`s applied) | each child's own layout | `decode` = first child, `decode_all` = all decodable children |

Which layout each `ILBM` / `ACBM` mode emits (the `BMHD` / `CAMG` /
chunk facts that decide it, in the order the decoder checks them; the
registry decoder labels the same layout through
`Decoder::output_params` / `output_pixel_format`):

| ILBM mode | Decided by | Layout |
|---|---|---|
| 24-bit literal RGB | `nPlanes == 24` | `Rgb24` |
| HAM6 / HAM8 | `CAMG` HAM (6 / 8 planes), or 6 planes with no usable `CAMG` | `Rgb24` (`Rgba` only with a mask plane / lasso) |
| per-line palettes | `SHAM` or a valid `PCHG` | `Rgb24` (`Rgba` with a transparent colour) |
| mask plane / lasso | `masking` 1 / 3 | `Rgba` |
| dual playfield | `CAMG` DUALPF (± PFBA), 1–6 planes, no HAM / EHB | `Pal8` + palette — the displayed colour register (playfield 1 COLOR1–7, playfield 2 COLOR9–15, COLOR0 behind both) |
| Extra-Half-Brite | `CAMG` EHB, 6 planes | `Pal8` + 64-entry palette (32 `CMAP` entries + half-intensity mirror), alpha record for a transparent colour |
| indexed, transparent colour | `masking` 2, 1–8 planes | `Pal8` + palette, that entry alpha 0 (registry: the palette-alpha record) |
| indexed, opaque | `masking` 0, 1–8 planes | `Pal8` + palette, no alpha record |

Encode (`encode` / `encode_all`; `form` on `EncodeOptions`, default the
image's own, `ILBM` for caller-built images):

| Input | Target | Written as |
|---|---|---|
| `Pal8` | `ILBM` / `ACBM` | index-for-index bitplanes (`n_planes` from the palette or the option), `CMAP`, the masking mode from the palette alpha (see *Palette alpha* below), `CAMG` from `viewmode` (EHB: 6 planes, 32-entry `CMAP`) — lossless |
| `Pal8` | `PBM ` | chunky 8 bpp — lossless; no mask plane (several transparent entries need `masking = HasTransparentColor` or ILBM / ACBM) |
| `Rgb24` / `Rgba` | `ILBM` (default) | 24-bit literal RGB; alpha is `Error::Unsupported` unless `drop_alpha` |
| `Rgb24` / `Rgba` | `ILBM` / `ACBM` / `PBM ` with `indexed` | first 256 distinct colours in scan order form the `CMAP`, later colours map to the nearest entry (squared RGB distance); alpha < 128 becomes a `HasMask` plane (not on `PBM `) |
| `Rgb24` / `Rgba` | `ILBM` / `ACBM` with a HAM / EHB `viewmode` | the HAM6 / HAM8 / EHB encoders against a 16 / 64 / 32-entry palette |
| `Rgb24` / `Rgba` | `DEEP` | RGB 8:8:8 or RGBA 8:8:8:8 `DPEL`; `compression` None / RunLength / Auto |
| `Rgb24` / `Rgba` | `RGB8` / `RGBN` | genlock RLE; alpha 0 sets the genlock bit (RGBN keeps the top 4 bits of each gun) |
| `&[Frame]` | `ILBM` (= `FORM ANIM`) | seed `FORM ILBM` + one delta frame per picture (`anim_op`, default op-5); one `CMAP` for the whole animation; `Frame::delay` → the next frame's `ANHD.reltime` (jiffies, 1/60 s) |
| `&[Frame]` | `DEEP` | one `DBOD` per frame, `DCHG` from the first frame's `delay` |

Registry encoder (`make_encoder`, `CodecCapabilities::accepted_pixel_formats`
= `ENCODER_PIXEL_FORMATS`, in ladder order — colour before grey). Every
declared layout has an exact form; the one lossy step (`indexed`
quantisation) is opt-in, and an undeclared layout is `Unsupported` at
construction, never converted silently:

| Declared input | Written as (default `form = ilbm`) | Decodes as | Exact |
|---|---|---|---|
| `Pal8` (+ palette side-channel, ± alpha record) | index-for-index bitplanes, 1–8 planes; masking by the *Palette alpha* rule | `Pal8` (+ record), or `Rgba` under a mask plane | yes |
| `Gray8` | `Pal8` over the 256-entry grey ramp, 8 planes | `Pal8` | yes |
| `Rgb24` / `Bgr24` | 24-bit literal-RGB `ILBM` (`Bgr24` byte-swapped) | `Rgb24` | yes |
| `Rgba` / `Bgra`, every pixel opaque | as `Rgb24` | `Rgb24` | yes |
| `Rgba` / `Bgra`, non-opaque, ≤ 256 distinct colours | exact `CMAP` + mask plane (alpha below 128 masked out) | `Rgba` | alpha 1-bit |
| `Rgba` / `Bgra`, non-opaque, > 256 colours | `Unsupported` — unless `indexed` (quantise + mask plane), `drop_alpha` (24-bit), or `form = deep` (RGBA `DPEL`) / `rgb8` / `rgbn` (genlock) | — | — |
| `form = deep` / `rgb8` / `rgbn` with any of the above | the true-colour FORM (`Pal8` / `Gray8` expanded through the palette) | `Rgba` / `Rgb24` | DEEP yes; RGBN 4-bit guns |
| anything else (`Yuv*`, 16-bit, float …) | `Unsupported` | — | — |

`decode(encode(img)) == img` is pinned for `Pal8` into `ILBM` / `PBM ` /
`ACBM` (planes, palette, `form`, `aspect`), for `Rgb24` into 24-bit
`ILBM`, `DEEP`, `RGB8` and (nibble-replicated guns) `RGBN`, for `Rgba`
into `DEEP`, and for ANIM frame sequences through every delta
operation. The ANIM encoders quantise each frame against the shared
`CMAP` by nearest colour, so a palette with duplicate colours may come
back with the first matching index.

## Options

`DecodeOptions` (`Default`, `with_*`): `max_width`, `max_height`,
`max_pixels`, `max_bytes` (`Option`, `None` = unlimited; default 1 GiB of
decoded RGBA working buffer), `strict` (a `FORM` size running past the
buffer or trailing bytes after it become errors; a group child that
fails to decode is an error instead of being skipped), `genlock`
(`RGB8` / `RGBN` genlock-bit policy), `tvdc_table` (the 16-word DEEP
TVDC delta table the FORM does not carry).

`EncodeOptions` (`Default`, `with_*`): `form`, `compression`
(`ByteRun1` default, `None`, `Auto` = shorter of the two), `indexed`,
`n_planes`, `viewmode` (`CAMG`; `Some(0)` writes none), `masking`
(derived when `None`), `drop_alpha`, `deep_rgb_only`, `anim_op`
(`AnimOp::Op0` … `Op8 { long_data }`), `aspect`.

Registry encoder (`IlbmEncoderOptions`, parsed from
`CodecParameters::options`; unknown keys and out-of-range values are
`InvalidData` at construction):

| key | values | default | maps to |
|---|---|---|---|
| `form` | `ilbm` `pbm` `acbm` `deep` `rgb8` `rgbn` | `ilbm` | `EncodeOptions::form` |
| `compression` | `byterun1` `none` `auto` | `byterun1` | `compression` |
| `masking` | `auto` `none` `mask` `transparent` | `auto` | `masking` (`auto` = derived) |
| `indexed` | bool | `false` | `indexed` — quantise RGB with > 256 colours (lossy, explicit) |
| `n_planes` | `0` (derive) or `1..=8` | `0` | `n_planes` |
| `viewmode` | u32 `CAMG` word, `0` = none | `0` | `viewmode` |
| `drop_alpha` | bool | `false` | `drop_alpha` |
| `deep_rgb_only` | bool | `false` | `deep_rgb_only` |

No `quality`: every path is lossless (or an explicit opt-in).

## Metadata and colour

IFF raster FORMs define no ICC / Exif / XMP chunk and no colorimetry
(`CAMG` is a display-mode word), so `Metadata` is always empty and
`ColorInfo` is the documented convention `ColorInfo::iff_default()`:
full range, RGB (identity matrix), primaries and transfer unspecified
(`2`). `Metadata.gamma` is `None`. No colour signal is stamped on
registry frames.

What IFF does carry is its own chunks. `decode` keeps the
**carried chunks** (`CARRIED_CHUNKS`) verbatim on `IffImage::chunks`
(`IffChunk { id, data }`, file order; `chunk(id)`, `chunk_text(id)`,
`IffChunk::text_chunk`), `info` lists them (`ImageInfo::chunks`,
`has_text`), and every encoder writes them back ahead of the body
chunk with the FORM size patched (strict decode holds). On the
registry path they are core 0.1.40 **metadata blobs** of custom kinds
(`image_blobs` / `apply_blobs` / `merged_blobs`, `chunk_blobs` /
`blob_chunks` for the chunk half): every raster demuxer (`iff_ilbm`,
`iff_acbm`, `iff_anim`, `iff_deep`, `iff_tvpp`, `iff_rgb8`, `iff_rgbn`)
declares them on `CodecParameters::blobs`, the `ilbm` decoder attaches
the same set to every frame, and the `ilbm` encoder and the `rawvideo`
muxers (`iff_ilbm`, `iff_deep`, `iff_rgb8`, `iff_rgbn`) write the
stream's blobs — with the frame's laid over them where a frame exists
(a frame blob of a kind replaces the stream's blobs of that kind) —
back ahead of the body:

| Chunk | Meaning (spec) | `IffImage` | Blob kind | Payload |
|---|---|---|---|---|
| `ANNO` | EA IFF 85 generic annotation | `chunks` | `iff-anno` | the text bytes (ISO-8859-1, `LF` line breaks) |
| `AUTH` | generic author | `chunks` | `iff-auth` | text |
| `(c) ` | generic copyright | `chunks` | `iff-copyright` | text |
| `NAME` | generic name of the work | `chunks` | `iff-name` | text |
| `TEXT` | generic unformatted text | `chunks` | `iff-text` | text |
| `DPI ` | ILBM.DPI dots per inch | `chunks` | `iff-dpi` | `UWORD dpi_x, dpi_y` (big-endian, as stored) |
| `GRAB` | ILBM hotspot `Point2D` | `chunks` | `iff-grab` | 4 bytes as stored |
| `DEST` | ILBM `DestMerge` | `chunks` | `iff-dest` | 8 bytes as stored |
| `CAMG` | Amiga viewport mode | `viewmode` | `iff-camg` | big-endian `u32` |
| `BMHD` x / y aspect | pixel aspect | `aspect` | `iff-aspect` | `[x, y]` |

Blobs of the well-known kinds (`icc`, `exif`, `xmp`, `iptc`) have no
IFF chunk and are not written; a consumer that needs them keeps them on
its own side. The `viewmode` encoder option outranks an `iff-camg` blob;
a HAM / EHB muxer mode outranks it in the `iff_ilbm` muxer. ANIM
sequences carry the first frame's chunks in the seed `FORM ILBM`
(`decode_all` reports them on frame 0; `iff_anim` declares them on the
stream); a multi-`DBOD` DEEP shares its chunks across every frame.

`IffImage` carries the IFF-specific facts an encoder needs to write a
faithful file: `form`, `n_planes` (`BMHD.nPlanes`, or the `DPEL` bit
total), `viewmode` (`CAMG`), `aspect` (`BMHD` x/y aspect). `ImageInfo`
adds `compression`, `masking`, `palette_len`, `ham`, `ehb`.

### Palette alpha

ILBM transparency is one bit per pixel, carried by `BMHD.masking`: a
transparent colour key (`2`, every pixel of one palette entry) or a mask
plane (`1`, one extra bitplane per row). On the palette this is alpha
`0` on the key's entry, `255` elsewhere; an entry counts as *transparent*
for the encoder when its alpha is below `Palette::TRANSPARENT_BELOW`
(128). The rule, the same for `encode`, `encode_all` and the registry
encoder:

| `Pal8` palette | `masking` option | Written as | Decodes as |
|---|---|---|---|
| no transparent entry | derived | `None` (0) | `Pal8`, opaque |
| exactly one transparent entry | derived | `HasTransparentColor` (2), that index as `transparentColor` | `Pal8`, that entry alpha 0 — lossless |
| several transparent entries | derived | `HasMask` (1), pixels of those entries masked out | `Rgba` (a mask plane cannot ride on `Pal8`) |
| any | `HasTransparentColor` | key = first transparent entry (0 when none) | `Pal8` |
| any | `HasMask` | plane from the palette alpha (all-opaque when it has none) | `Rgba` |
| any | `Lasso` | `Error::Unsupported` — the lasso region is a decoder-side seed fill | — |

Through the framework (`registry`) the palette rides the frame's palette
side-channel and its alpha the **palette-alpha record** of core 0.1.40
(`VideoFrame::palette_alpha` / `palette_rgba`): the `ilbm` decoder
attaches the record for a transparent-colour picture (that entry 0, the
others 255) and attaches none for an opaque palette; a mask-plane picture
keeps decoding to composed `Rgba`. The encoder reads the record back
(absent = opaque, shorter than the palette = uncovered entries opaque)
and applies the table above, so a `Pal8` frame with one transparent
entry round-trips through the registry as `Pal8` + record.

## Limits

Limits are checked against the header before any pixel buffer is
allocated (`LimitExceeded`); a geometry whose RGBA working buffer does
not fit the platform's address space is `Unsupported`. `info` is
header-only and unaffected. Every parser is bounded by the declared
`FORM` size; ByteRun1 rows, DEEP bodies (15× TVDC expansion bound,
component count ≥ 1) and RGB8 / RGBN run streams are checked against
the input length before expanding. Hostile input returns `IffError`,
never panics — eight libFuzzer targets (`contract_api`,
`registry_path`, `ilbm_decode`, `anim_decode`, `deep_decode`,
`pchg_parse`, `svx_decode`, `aiff_decode`) cover the surface, run daily
by the `Fuzz` workflow. The RGBA working buffer of a planar / chunky
picture is sized only after the `BODY` is shown able to fill the
declared geometry (uncompressed: every byte; ByteRun1: at most 64×
expansion), so a forged `BMHD` cannot demand gigabytes.

### License

MIT - see [LICENSE](LICENSE).
