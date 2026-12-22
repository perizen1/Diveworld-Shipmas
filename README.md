# Diveworld-Shipmas

An underwater Christmas dive inside a glass ball, running live in your browser with WebGL 2.

![A school of silver fish crossing the sunlit coral reef](screenshots/reef.jpg)

| Star of the reef | Christmas greetings |
| --- | --- |
| ![Golden fish forming a five-pointed star above the reef](screenshots/reef-star.jpg) | ![A candy-striped submarine towing a Merry Christmas banner](screenshots/christmas-greeting.jpg) |

## Run it

The site is static. Serve this folder with any web server, for example:

```
python3 -m http.server 8080
```

Then open http://localhost:8080/. Opening `index.html` directly from disk will not work.
You need a recent desktop or phone browser with WebGL 2. Headphones recommended.

## Controls

| Action | Keyboard and mouse | Phone |
| --- | --- | --- |
| Move | W A S D | Right stick |
| Look | Drag, or arrow keys | Left stick |
| Rise or sink | Space/E and C/Q | Drag up or down on the water |
| Boost | Hold Shift | Push the stick farther |
| Next ocean encounter | N | |
| Next Christmas event | X | |
| All controls | ? | |
| Finish | Enter or **End dive** | **End dive** |

Add `?q=phone` to the address for lighter graphics.

## About this repository

| Path | What it is |
| --- | --- |
| `index.html` | The page to open |
| `assets/` | Compiled code, styles and artwork |
| `_headers`, `vercel.json` | Security headers for Cloudflare and Vercel |

This is the compiled release. The source code is private and is not included here.
Made by Jeff, Zhi Hao and Alvin. See [LICENSE](LICENSE) for terms. Photographic textures are CC0, from Poly Haven. OpenAI, Claude and Gemini
logos are trademarks of their respective owners; no affiliation or endorsement is implied.

## Contact

Questions or problems? [Open an issue](https://github.com/perizen1/Diveworld-Shipmas/issues).
