# 051 — Slider

**Approved:** 20 Dec 2026 by Augustin (Work ✅ 089: S2; S3 too close to Material). **Built 20 Dec** (Components › Inputs and Selection › Slider `444:328`), contract `components/slider/` (PR #66).

## What
- Type **Single / Range** × Size **Medium / Large** × State Rest · Hovered · Pressed · Focused · Disabled.
- **Thumb (S2):** 16 (Large 20) `background/brand/solid` with a 2 px ring in `surface/background/default`, no shadow.
- **Track:** 4 tall, round ends; filled part brand, the rest `background/brand/default`; 4 apart from the thumb on each side (tracks rule 052).
- Hover / pressed = brand halo 32 at 8 / 16 %; Focused = hover + focus ring. Disabled = greys.
- Label row like Progress Bar Top (label + value). Steps = tick lines 6 under the track. Value bubble (inverse, like a Tooltip) only while dragging or focused.
- **Keys (APG slider):** arrows one step, Page Up / Down 10 %, Home / End; hit area ≥ 24 (44 on touch).
