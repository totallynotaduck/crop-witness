> **Download and verify the submission:** The complete original 30-file source tree, runnable demo, pinned pack and authentic receipts are provided in [crop-witness-source.zip](crop-witness-source.zip). Download and extract it into an empty directory, then run the commands below from the extracted directory. All internal file paths in this README refer to that unpacked source tree. SHA-256 of the ZIP: `8104b286127a5b88967c5ceb837a4b3ebbf43854e19ca17f2e01b3f151544a5f`.

# Crop Witness

A read-only photo-export preflight tool plus a small Apache-2.0 Knolo V5 knowledge pack. It finds a native-resolution, exact-aspect crop that preserves every declared subject after EXIF rotation or mirroring. If that is impossible, it shows why rather than silently removing somebody. Only JSON metadata goes in; it never opens or modifies a photo.

**Try the `illustrated walkthrough`** (download and open directly in a browser; no scripts, network or install). A 4×3 picture of the letters A–L turns upright. A centered square cuts off **D**. The same-size square shifted one row down keeps **C and D**. The second card proves a crop impossible; the third demonstrates why a horizontal mirror makes an unspecified annotation frame unsafe.

## Run

Tested on Linux with Node 24.24.0 and npm. No accounts, credentials, models, AI inference fees or hosted services. The first npm install needs internet; all demo, tests and verification commands then run locally.

```sh
npm ci --ignore-scripts --no-audit --no-fund
npm test                    # geometry oracle and actual CLI
npm run verify              # replay the three bundled receipts, plus two negative controls
npm run smoke               # rebuild in new homes; exercise full MCP answer path on all three cases
npm run demo                # fastest geometry-only demonstration
npm run answer -- fixtures/hero.json
```

To save new caller-redacted bundles, pass a **new** directory: `npm run answer -- fixtures/hero.json my-proof`. The answer also includes the computed decision and the per-rule citations. `node scripts/evidence.mjs new-pack` builds a fresh shareable pack/fixture evidence in a new directory; `node scripts/verify.mjs new-pack` replays it. New queries have fresh receipt IDs and timestamps; the image bytes and state root are reproducible. No command publishes anything.

## Reusable contract

```json
{"storedSize":[4,3],"orientation":6,"annotationSpace":"stored","subjects":[[2,0,4,1]],"target":[2,2]}
```

- Every box is `[left,top,right,bottom)` in integer pixel **edge** coordinates. The far edges are excluded. The displayed frame in this example is 3×4; the crop is **[0,1,3,4)**. In your editor crop the **upright, oriented image** to this rectangle, then downsample to the requested target. Never feed it to a raw-coordinate crop operator without translating the frame.
- Declare orientation 1–8 and `stored` or `display` explicitly. If a decoder has baked an orientation into new pixel data, describe the **current** input frame and tags, not stale metadata. Use `subjects:[]` to say that centering is safe. Unknown is not empty.
- Chooses maximum source area at exact integer aspect, then nearest centered origin (smaller coordinate on ties). Protects every rectangle. No padding, expanding the image, or resampling upward. Edges and dimensions are bounded at 1 million pixels per axis; normalized or fractional coordinates are not silently interpreted.
- CLI exit 0 = fits; 1 = valid input, impossible output (witness bounds or insufficient source size); 2 = abstain/invalid geometry or usage. The per-case proof runner uses 3 for I/O or verification failure and withholds an answer. The pure geometry module is `src/crop.mjs`; callers can import `orientBox`/ `planCrop` without any external dependencies. Neither tool guesses what the subject is or which is aesthetically preferable.

## What Knolo adds

Each runtime mounts the locked `skills image`. The answer selects the relevant rule(s), searches via local MCP, retrieves each matching object at the pinned root, and exports, verifies, and cites each redacted receipt with the official CLI. A consumer can check which written rule supported the answer independently of our program. It does **not** prove that the geometric answer or an input annotation is correct. The independent `raster oracle` enumerates every valid candidate crop on eight small image shapes: **117,920 plans**, **2,720 transformed boxes**. It uses a physical labelled-pixel model, not the solver's coordinate formula.

| Guide | Public query | Worked decision |
|---|---|---|
| `Frame` | pixel edges orientation | Transform stored geometry exactly once |
| `Window` | protected intervals nearest | Shift the upright square down one row |
| `Refusal` | conflicting bounds | Both leftmost and rightmost cells cannot fit |

Only these three original guides are packed. No photos, customer data, private memory, sessions, credentials or transcripts. No registry publication. Per-case queries use only these fixed public words, never the supplied coordinates; a **saved answer** can contain derived subject coordinates, so review its contents before sharing.

**Image pin**
- byteSha256 `0132495d462f3980163914325da2bde9a25111b69eca78b89ddbf6f89ea45fbc`
- stateRoot `sha256-79e0d0b26ca4fd913d4884772eac834386c62aa037971006ffc41308cd021f5a`

Full original machine-readable verification and cite outputs: `built/index.json`; corresponding `portable receipts`. Each verifies with `ok: true`, `integrity: record-and-replay`, `decision: allow`, `redactedCaller: true`. Controls demonstrate that an altered image is rejected by Knolo and a perfectly valid receipt for the **wrong** guide is rejected by this application.

```sh
npx --no-install knolo receipt verify built/evidence/frame.receipt.json --pack built/skills.v5
npx --no-install knolo receipt cite built/evidence/frame.receipt.json --pack built/skills.v5
```

For building/mounting follow Knolo's [canonical pack guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md) and [receipt guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md). Orientation conventions can be cross-checked against [Pillow’s EXIF transpose implementation](https://pillow.readthedocs.io/en/stable/_modules/PIL/ImageOps.html#exif_transpose). This project does not use Pillow at runtime.

[Apache-2.0](LICENSE). AI assistance was used to author the original guides, synthetic examples, source, visual walkthrough and independent tests; no real photo, identifying metadata or external training corpus is redistributed. Third-party Knolo and npm dependencies retain their own licenses.
