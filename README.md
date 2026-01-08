# NODE-PERCHANCE-UNOFFICIAL-API

**node-perchance-unofficial-api** is a Node.js / TypeScript library that automates image generation on **Perchance Image Generator (Professional)** using a real browser via **Patchright (Playwright-compatible Chromium)**.

> ❌ This library is private.

It provides a simple API to:

- Generate AI images from text prompts
- Choose from **hundreds of art styles**
- Control resolution, seed, guidance scale, and style mixing
- Automatically download and save generated images
- Persist browser sessions and cookies

---

## Features

- Real browser automation (Chromium)
- Massive built-in **ArtStyle** and **ArtStyleMix** presets
- Generate multiple images per prompt
- Control image shape and guidance scale
- Persistent profile & cookies
- Seed support for reproducibility
- Event-driven (extends `EventEmitter`)
- TypeScript-first API

---

## Installation

```bash
npm install patchright
```

> ⚠️ This library relies on browser automation. A compatible Chromium build must be available.

---

## Basic Usage

```ts
import { PerchanceBot } from "./node-perchance-unofficial-api";

const run = async () => {
  const bot = new PerchanceBot({ headless: false, debug: true });
  await bot.init();

  try {
    const images = await bot.generateImage({
      prompt: "best quality, masterpiece, ultra detailed, 1girl, lake",
      negativePrompt: "(worst quality, low quality, normal quality:1.5), jpeg artifacts, signature, watermark, username, artist name",
      imageCount: 3,
      artStyle: "ANIME",
      artStyleMix: "NOT_MIX",
      timeoutMs: 300000,
    });

    for (const img of images) {
      await img.saveAs(`output/${new Date().getTime()}.png`);
    }
    console.log("Image(-s) saved.");
  } catch (err) {
    console.error("Failed:", err);
  } finally {
    await bot.close();
  }
};
```

---

## API Reference

### `PerchanceBot(options?)`

Creates a new bot instance.

#### Options (`PerchanceOptions`)

| Option        | Type                        | Default                    | Description                |
| ------------- | --------------------------- | -------------------------- | -------------------------- |
| `userDataDir` | `string`                    | `./perchance_profile`      | Persistent browser profile |
| `headless`    | `boolean`                   | `false`                    | Run browser headless       |
| `channel`     | `string`                    | `"chrome"`                 | Chromium channel           |
| `viewport`    | `{ width, height } \| null` | `null`                     | Browser viewport           |
| `cookiesPath` | `string`                    | `./perchance_cookies.json` | Cookies storage            |
| `debug`       | `boolean`                   | `false`                    | Enable verbose logging     |

---

### `init(): Promise<void>`

Initializes the browser context and page.

Called automatically by `generateImage()` if needed.

---

### `close(): Promise<void>`

Gracefully closes the browser context.

---

### `generateImage(options): Promise<ImageResult[]>`

Generates images using the Perchance UI.

#### Options (`GenerateImageOptions`)

| Field            | Type                                  | Default      |
| ---------------- | ------------------------------------- | ------------ |
| `prompt`         | `string`                              | **required** |
| `negativePrompt` | `string`                              | `""`         |
| `imageCount`     | `number`                              | `1`          |
| `timeoutMs`      | `number`                              | `600000`     |
| `artStyle`       | `keyof ArtStyle`                      | `"ANIME"`    |
| `artStyleMix`    | `keyof ArtStyleMix`                   | `"NOT_MIX"`  |
| `shape`          | `"512x768" \| "512x512" \| "768x512"` | `"512x768"`  |
| `Gscale`         | `1–30`                                | `7`          |
| `seed`           | `string \| number`                    | `undefined`  |

---

## ImageResult

Each generated image returns an `ImageResult` object:

```ts
interface ImageResult {
  buffer: Buffer;
  filename: string;
  imageId?: string;
  saveAs: (destinationPath?: string) => Promise<string>;
  toBuffer: () => Promise<Buffer>;
}
```

### Example

```ts
const img = images[0];

await img.saveAs("./image.jpg");
const buffer = await img.toBuffer();
```

---

## Art Styles

The library includes **hundreds of predefined styles**, exposed as constants:

Examples:

- `ANIME`
- `PAINTED_ANIME_PLUS`
- `REALISTIC_HUMANS`
- `STUDIO_GHIBLI`
- `PIXEL_ART`
- `WATERCOLOR`
- `NSFW_ANIME`
- `FANTASY_LANDSCAPE`
- `ICON_3D_ISOMETRIC`

Full list is available via autocomplete or source.

---

## Persistence & Cookies

Browser profile is stored in `userDataDir`, cookies are automatically loaded and saved, no re-login needed between sessions

---

## Events

`PerchanceBot` extends `EventEmitter`, allowing future event hooks (progress, logs, etc.).

---

## Notes & Limitations

- This library **automates a public web UI**, not an official API
- Website changes may break selectors
- Use responsibly and respect the target site’s terms

---

## License

MIT

---

## Disclaimer

This project is **not affiliated with Perchance**.
Use at your own risk.
