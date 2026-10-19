# Fonts

Depending on operating system, different fonts come to use, see table below.

| Font Group | Location | Planned Action |
| :--- | :--- | :--- |
| **Apple Font TTFs** | `SFProDisplay/*.ttf` & `SFProText-Regular.ttf` | Move to `Assets/MirageXR/Design/Fonts/SFPro/Editor/` (strict Editor-only folder so Unity and PolySpatial NEVER bundle them). Set `includeFontData: 0`. |
| **MRTK & Legacy Icon Fonts** | `Assets/CSE.MRTK.Toolkit/Common/Fonts/` & `Assets/MirageXR/GeneralMedia/Fonts/Fonts/` | **Leave untouched in their current locations.** |
| **LiberationSans** | `Assets/TextMesh Pro/Fonts/` | Move to `Assets/MirageXR/Design/Fonts/LiberationSans/` with its `.meta` files. |
| **Roboto** | `Assets/MirageXR/Design/Fonts/Roboto/` | Keep in place as open-source fallback. |
| **New Dynamic Font Asset** | `Assets/MirageXR/Design/Fonts/TextMeshPro/SystemFont_OS_Dynamic_SDF.asset` | Create dynamic OS font asset with fallback chain `[.AppleSystemUIFont, SF Pro, Roboto, Helvetica Neue, Arial]`. |
| **TMP Settings** | `Assets/TextMesh Pro/Resources/TMP Settings.asset` | Assign `SystemFont_OS_Dynamic_SDF` as Default Font Asset and configure global fallbacks. |
| **Prefabs & Scenes** | Mobile & Spatial prefabs referencing old static SFPro SDFs | Update references to use `SystemFont_OS_Dynamic_SDF`. |

These are referenced in one dynamic system font asset:

## Dynamic TMP Font Asset Details: `SystemFont_OS_Dynamic_SDF.asset`

```mermaid
flowchart TD
    TMP[TextMesh Pro Text Component] --> DynamicTMP["SystemFont_OS_Dynamic_SDF.asset"]
    DynamicTMP --> OSLink{OS Font Linking Chain}
    OSLink -->|visionOS / iOS / macOS| Apple[".AppleSystemUIFont / SF Pro (Native APIs)"]
    OSLink -->|Android / Meta Quest| Android["Roboto (System / Open Font)"]
    OSLink -->|iOS Fallback| Helve["Helvetica Neue (System Font)"]
    OSLink -->|Universal Fallback| Arial["Arial (System Font)"]
```

### Font Fallback Chain Configuration

- **Element 0**: `.AppleSystemUIFont` *(visionOS, iOS, macOS system UI font)*
- **Element 1**: `SF Pro` *(visionOS, iOS, macOS font family)*
- **Element 2**: `Roboto` *(Android, Meta Quest default system font)*
- **Element 3**: `Helvetica Neue` *(iOS / macOS secondary fallback)*
- **Element 4**: `Arial` *(Universal fallback across all platforms)*

---

## Notes

1. All relevant MirageXR fonts live in: `Assets/MirageXR/Design/Fonts/LiberationSans/`.
2. This is the default font asset (plus chain listed as fallback font assets) for the TMP Settings
   - Set `m_defaultFontAsset` to `SystemFont_OS_Dynamic_SDF.asset`.
   - Populate `m_fallbackFontAssets`.
3. Prefabs & Scene References: any MirageXR prefab or scene should use GUID references for `SystemFont_OS_Dynamic_SDF.asset`.
