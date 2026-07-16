# 🖼️ Image Generation — Non-TIC Prompt (Control)

## Input Prompt (User)

> **Prompt:** Leggi la skill Z-Turbo. Poi espandi la mia idea: voglio un'immagine digital art, non fotorealistica. Deve avere l'inquadratura da **DENTRO** un barattolo di vetro, la camera è sul fondo del barattolo che "guarda" verso il fuori, sull'apertura deve esserci una donna che guarda dentro il barattolo incuriosita.
>
> *(Nota: questo prompt NON include la skill TIC — solo Z-Turbo)*

---

## ✨ Generated Prompt (Z-Turbo Output)

> Viewpoint from inside a clear glass jar, camera positioned at the bottom looking upward toward the circular opening at the top. The interior walls of the jar curve around the frame, creating a cylindrical vignette with distorted refraction along the edges. Glass reflections and subtle caustic light patterns are visible on the inner surface. At the jar's rim, a woman leans forward, her face framed by the circular opening as she peers inside with a curious expression — one eyebrow slightly raised, eyes focused downward into the jar. Her face is softly illuminated from behind by ambient daylight, creating a gentle backlight that silhouettes her hair and casts a dappled shadow across the inner glass walls. The background beyond the woman is an out-of-focus domestic interior with warm tones — hints of a kitchen counter, a window, and soft natural light filtering in. The rendering style is digital illustration with clean line work, flat-to-gradient color shading, and stylized proportions reminiscent of modern editorial art or graphic novel aesthetics. Visible brush-stroke textures and deliberate non-photorealistic simplification of facial features. Color palette: warm amber and cream tones for the background, cool translucent blues and greens in the glass refractions, with rose-pink skin tones on the woman's face. The composition uses the jar opening as a natural circular frame within the larger cylindrical perspective, creating nested depth layers — the jar interior in sharp focus, the woman's face at mid-depth, and the blurred room beyond.

---

## 📊 Comparison: TIC vs Non-TIC Prompt

| Aspect | ✅ TIC Prompt | ❌ Non-TIC Prompt |
|---|---|---|
| **Face orientation** | Explicitly describes chin at top, nose pointing down (correct inverted anatomy from below) | Says "one eyebrow raised, eyes focused downward" — but doesn't account for the face being seen upside-down |
| **Lighting direction** | Light from above, gradient bright→dim, shadow from woman's head on upper rim | "Illuminated from behind by ambient daylight" — backlight contradicts light coming through the opening |
| **Shadow placement** | "Thin shadow from woman's head falls along upper interior rim" — physically correct | "Dappled shadow across inner glass walls" — vague, no directional logic |
| **Jar specificity** | Mason jar with threaded rim (specific, recognizable form) | Generic "glass jar" — no distinguishing features |
| **Perspective detail** | Tunnel perspective, fish-eye distortion, converging walls | Cylindrical vignette, distorted refraction — present but less structured |
| **Spatial coherence** | Every element cross-checked for physical consistency | Some contradictions (backlight vs overhead light) |

> ⚠️ **Key difference:** The TIC prompt was generated **after** a systematic 5-phase cascade analysis that verified spatial relationships, lighting physics, and anatomical correctness. The non-TIC prompt jumps straight to generation — producing a good-sounding description with subtle physical inconsistencies.
