# PolySprite Studio — MCP-Ready 3D-to-Pixel-Art Sprite Animation Studio

**Generate consistent, flicker-free pixel art character animations and 2D normal maps directly from your AI coding IDE — 100% locally, with zero subscriptions.**

[![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-blue)](#quick-links)
[![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-purple)](#mcp-integration-cursor--claude--antigravity--codex)
[![Engines](https://img.shields.io/badge/Engines-Godot%20%7C%20Unity%20%7C%202D-green)](#engine-ready-export-format)
[![Repo License: MIT](https://img.shields.io/badge/Repo%20Docs-MIT%20License-yellow.svg)](#license)
[![App: Proprietary](https://img.shields.io/badge/App%20Binary-Proprietary%20(Commercial)-lightgrey)](#license)

> **PolySprite Studio** is a local-first desktop application that bridges procedural low-poly 3D modeling, hierarchical skeletal animation, and pixel-perfect rasterization. Built for solo indie game developers, it connects to **Cursor, Claude Desktop, Antigravity, Codex, and VS Code** via the **Model Context Protocol (MCP)** so you can generate game-ready spritesheets without ever leaving your code editor.

---

## Quick Links

- **Official Page (Full Version):** https://polysprite.itch.io/polysprite
- **Free Demo:** https://polysprite.itch.io/polysprite-free-demo
- **X (Twitter):** [@PolySpriteLab](https://x.com/PolySpriteLab)

> **Important Notice on Licensing:**  
> This GitHub repository contains only the public documentation, MCP configuration examples, and technical overview (licensed under the **MIT License**). **PolySprite Studio itself is proprietary commercial software (not open-source / not MIT-licensed)** and is distributed as pre-built macOS and Windows binaries via [itch.io](https://polysprite.itch.io/polysprite). See the [License](#license) section for details.

---

## Why PolySprite? (Solving the Indie Game Animation Bottleneck)

AI coding assistants make writing gameplay logic 10x faster, yet pixel-art character animation still stalls indie projects:
- **2D AI image generators flicker and morph**: Clothes warp, sword lengths change, and proportions shift from frame to frame.
- **Hand-animating takes days**: Drawing 8-directional walk, idle, attack, and jump cycles per character is exhausting for solo devs.
- **Traditional 3D-to-pixel workflows require Blender expertise**: Modeling, rigging, keyframing, and shader setup slow down 2D prototyping.

**PolySprite eliminates frame jitter by rendering from true 3D geometry and skeletal keyframes**, then applying perceptual CIELAB palette quantization, outline cleanup, and aligned 2D normal-map generation.

### Comparison: PolySprite vs. Alternatives

| Feature | PolySprite Studio | 2D AI Image Generators | Manual Pixel Art |
| :--- | :---: | :---: | :---: |
| **Frame-to-Frame Consistency** | **100% (True 3D Geometry)** | Low (Warping / Jitter) | High (Slow) |
| **Multi-Directional Angles** | **Automatic (4 / 8 directions)** | Inconsistent | Very Slow |
| **2D Normal Maps (`_normal_sheet.png`)** | **Included Automatically** | Not Supported | Manual |
| **IDE / AI Agent Integration (MCP)** | **Native (`--mcp-stdio`)** | None | None |
| **Pricing & Runtime** | **100% Local / One-Time Purchase** | Cloud Subscriptions / Credits | Manual |

---

## Core Capabilities

- **Native MCP Server Integration**: Connect directly to **Cursor, Claude Desktop, Antigravity, Codex, or VS Code**. Ask your AI assistant in natural language (e.g., *"Create a running goblin warrior with a wooden spear"*) and output spritesheets straight into your game project directory.
- **Zero Frame Jitter**: All frames and camera angles are rendered from hierarchical 3D meshes and bone keyframes, ensuring consistent silhouettes and weapon proportions.
- **Dynamic 2D Normal Maps**: Outputs a pixel-aligned camera-space normal map sheet (`_normal_sheet.png`) alongside your diffuse spritesheet — ready for **Godot (`CanvasTexture` / `PointLight2D`)** and **Unity (`2D Lit Sprites`)**.
- **Curated Palettes & CIELAB Mapping**: Automatic perceptual color reduction for **PICO-8**, **Modern RPG**, **Cyber Neon**, and **Earthy Warm** palettes.
- **Built-in Pixel Canvas**: Inspect generated frames, toggle layer visibility, and touch up individual pixels with Pixel-Perfect stroke cleanup and automated outline tightening.
- **100% Royalty-Free Assets**: Every spritesheet, animation, and normal map you export belongs 100% to you for commercial or non-commercial games (Steam, itch.io, mobile, consoles).

---

## MCP Integration (Cursor / Claude / Antigravity / Codex)

PolySprite includes **1-click automatic environment detection** inside **Settings (⚙️) → MCP** to register with your installed AI clients.

If you prefer manual configuration, add the following to your client's MCP config:

### macOS
```json
{
  "mcpServers": {
    "polysprite": {
      "command": "/Applications/PolySprite.app/Contents/MacOS/PolySprite",
      "args": ["--mcp-stdio"]
    }
  }
}
```

### Windows
```json
{
  "mcpServers": {
    "polysprite": {
      "command": "C:/path/to/PolySpriteMCP.exe",
      "args": ["--mcp-stdio"]
    }
  }
}
```

*(For Codex `config.toml`, define `[mcp_servers.polysprite]` with `command` and `args = ["--mcp-stdio"]`.)*

### Available MCP Tools

| Tool Name | Purpose |
| :--- | :--- |
| `generate_3d_pixel_animation` | Generate a 3D procedural model, skeletal animation, and pixel-art spritesheet |
| `refine_feature_anchor` | Adjust or refine specific 3D feature anchors and pivots |
| `reprocess_from_anchors` | Re-render and re-quantize frames from updated anchors |
| `list_available_palettes` | List built-in CIELAB color palettes |
| `set_layer_visibility` | Toggle visibility of parts/layers before export |
| `export_layer_sheets` | Export separated or merged spritesheet assets |
| `get_session_state` | Inspect current studio session state |
| `get_loaded_model` | Retrieve metadata for the currently loaded 3D pixel model |

---

## Engine-Ready Export Format

Every export generates a clean, transparent asset bundle ready for **Godot**, **Unity**, or any 2D game engine:

- `[name]_sheet.png` — Transparent, evenly spaced diffuse spritesheet
- `[name]_normal_sheet.png` — Aligned 2D screen-space normal map for dynamic lighting
- `[name]_preview.gif` — Looping animation preview
- `[name].json` — Frame dimensions, bounding boxes, and animation metadata

---

## Frequently Asked Questions (FAQ)

**Q: Is PolySprite Studio open-source or MIT-licensed?**  
No. Only the documentation and configuration snippets in this repository are under the MIT License. The PolySprite Studio desktop application is proprietary commercial software (with a free demo available on itch.io).

**Q: Why don't PolySprite animations flicker or warp like 2D AI image generators?**  
Standard 2D image generators synthesize each frame independently, causing outfits, proportions, and weapons to morph. PolySprite builds a true 3D hierarchical rig with skeletal keyframes and rasterizes every frame and direction from 3D geometry.

**Q: Does PolySprite require cloud GPUs, API credits, or a monthly subscription?**  
No. PolySprite Studio runs 100% locally on macOS and Windows as a one-time purchase. You can iterate and export unlimited animations without credit limits. (When using MCP, your own AI editor/client handles LLM inference.)

**Q: Which AI clients and models work best with PolySprite MCP?**  
PolySprite works with **Cursor, Claude Desktop, Antigravity, Codex, and VS Code** via `--mcp-stdio`. Because generating `.psprite` scenes involves 3D spatial reasoning (parent-child pivots and relative coordinates), capable reasoning models are recommended for best results.

**Q: Can I edit or clean up the generated pixel art manually?**  
Yes. PolySprite includes a built-in **Pixel Canvas** where you can inspect every frame, toggle layer visibility, recolor, and draw pixel-by-pixel with Pixel-Perfect mode (removing L-corners/double pixels).

**Q: How do the normal maps work in Godot and Unity?**  
PolySprite renders 3D surface normals into camera space (`_normal_sheet.png`) matching the exact pixel layout of `_sheet.png`. Drop both into Godot's `CanvasTexture` (`PointLight2D`) or Unity's `2D Lit Sprite` shader for real-time dynamic 2D lighting.

**Q: Can I try PolySprite before purchasing?**  
Yes! A **Free Demo** is available on itch.io: https://polysprite.itch.io/polysprite-free-demo

**Q: Can I use exported sprites in commercial games?**  
Yes. All exported spritesheets, normal maps, and animations are 100% royalty-free for commercial and indie games (Steam, itch.io, mobile, consoles) with no mandatory attribution.

**Q: What operating systems are supported?**  
PolySprite Studio is available as a standalone desktop application for **macOS** and **Windows** (no Blender or external 3D tools required).

---

## License

- **This Repository (Docs & Config Examples):** Licensed under the [MIT License](LICENSE).
- **PolySprite Studio Application:** Proprietary commercial software (not open-source / not MIT-licensed). Governed by the End User License Agreement (`LICENSE.txt`) included with the application on [itch.io](https://polysprite.itch.io/polysprite).
- **Exported Assets:** All spritesheets, animations, and normal maps you generate with PolySprite Studio are **100% royalty-free** and may be used freely in commercial projects.

---

## 日本語概要 (Japanese Summary)

**PolySprite Studio** は、個人・インディーゲーム開発者向けの **100%ローカル完結・MCP対応 3D-to-ドット絵アニメーションスタジオ** です。

- **フレーム破綻・チラつきゼロ**: 2D画像生成AIと異なり、3Dメッシュと骨格キーフレームからレンダリングするため、全方向・全フレームで頭身や武器の形状が一切崩れません。
- **IDEから直接操作（MCP対応）**: Cursor、Claude Desktop、Antigravity、Codex からチャットで指示するだけで、ゲームプロジェクトのフォルダへ直接スプライトシートを出力できます。
- **2D動的ライティング対応の法線マップ同時出力**: `_sheet.png` とピクセル単位で一致した `_normal_sheet.png` を自動生成し、Godot（`CanvasTexture`）や Unity（`2D Lit Sprites`）ですぐに動的光源を適用できます。
- **買い切り＆完全ローカル動作**: 月額サブスクや生成クレジット制限なしで、何度でも試作・出力が可能です。出力アセットは商用ゲームでロイヤリティフリーで利用できます。

### よくある質問 (Q&A)

- **Q. アプリ本体もMITライセンス（オープンソース）ですか？**  
  いいえ。このGitHubリポジトリ上のドキュメント・MCP設定例等は **MITライセンス** ですが、**PolySprite Studio アプリ本体はMITライセンスではなく、itch.io で配布されている商用プロプライエタリソフトウェア** です。アプリ本体の利用条件は製品同梱の `LICENSE.txt` に準拠します。
- **Q. なぜ他のAIドット絵生成のようにフレームがチラつかないのですか？**  
  1コマずつ2D画像を生成するのではなく、親子階層を持つローポリ3Dモデルと骨格キーフレームから全方向・全フレームをレンダリングしているため、シルエットや武器の大きさが100%一致します。
- **Q. 生成後にドット単位で手直しできますか？**  
  はい。内蔵のピクセルキャンバスで各フレームを確認しながら、1ピクセル単位の加筆・修正（ピクセルパーフェクト描画対応）やレイヤー表示切替が可能です。
- **Q. 購入前に試せますか？**  
  はい。itch.io にて[無料体験版（Free Demo）](https://polysprite.itch.io/polysprite-free-demo)を公開しています。
- **Q. 出力したスプライトシートは商用ゲームに使えますか？**  
  はい。Steam・itch.io・スマホアプリ等の商用プロジェクトで、ロイヤリティフリーかつクレジット表記不要で自由にご利用いただけます。

- **製品版 (itch.io):** https://polysprite.itch.io/polysprite
- **無料体験版 (Free Demo):** https://polysprite.itch.io/polysprite-free-demo
- **公式 X:** [@PolySpriteLab](https://x.com/PolySpriteLab)
