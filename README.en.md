# NEXUS ENERGY · Battery manufacturing console

![Nexus Energy](showcase/cover.svg)

[简体中文](README.md) · [Architecture & roadmap · 中文](DEVELOPMENT.md) · [Checks](https://github.com/wenjun-uni/nexus-energy/actions/workflows/checks.yml) · **[Try it online](https://wenjun-uni-projects.wenjunzeng.chatgpt.site/demo/nexus-energy/)** · [Watch demo](showcase/demo.gif) · [Releases](https://github.com/wenjun-uni/nexus-energy/releases)

Move from a plant-wide production matrix to individual equipment and cell structure views. Compare the current interface with an earlier layout in a separate page.

![Nexus Energy · Sample session](showcase/preview.png)

<details>
<summary>View the walkthrough</summary>

Explore the production line, the cell and its winding.

![View the walkthrough](showcase/demo.gif)

</details>

## Launch both views

Use Python 3 and a modern WebGL browser. No npm installation is required. In the repository root run the following command.

```sh
python3 -m http.server 8080 --bind 127.0.0.1
```

Open the [current console](http://127.0.0.1:8080/). Locate a station in the matrix, inspect the selected equipment, drag to rotate and scroll to zoom. Explore the battery layers and return to the overview. Open the [classic layout](http://127.0.0.1:8080/classic.html) to compare navigation. Press Ctrl+C to stop the server.

## Rendering and scope

The first load fetches Three.js modules from jsDelivr. Check CDN access and hardware acceleration if the scene stays blank. Software rendering can be slow.

Equipment readings, process parameters and machine states are simulated. The console has no controller connection. Do not use it for factory scheduling or equipment operation.

## Related projects

[Battery Line Twin](https://github.com/wenjun-uni/battery-line-twin) · [Stellar Steel](https://github.com/wenjun-uni/stellar-steel) · [All projects](https://github.com/wenjun-uni/wenjun-uni)

## License

[MIT](LICENSE) applies to the original code contributed here. Upstream code, third-party data, assets and trademarks retain their own terms.
