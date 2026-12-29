# DXEX — DirectX Extended

[![Website](https://img.shields.io/badge/Website-dxex12.github.io-e0a84e.svg)](https://dxex12.github.io/)
[![License: Proprietary / Closed Source](https://img.shields.io/badge/License-Proprietary%20%2F%20Closed%20Source-red.svg)](LICENSE)
[![Status: Active Development](https://img.shields.io/badge/Status-Active%20Development-brightgreen.svg)](https://github.com/dxex12/dxex)
[![Platform: Windows 10 / 11](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://github.com/dxex12/dxex)
[![Target API: Direct3D 12](https://img.shields.io/badge/Target%20API-Direct3D%2012-orange.svg)](https://github.com/dxex12/dxex)
[![Views](https://hits.sh/github.com/dxex12/dxex.svg?label=Views&color=e0a84e)](https://hits.sh/github.com/dxex12/dxex/)

<p align="center">
  <img src="dx9-dx10-dx11-to-dx12.png" alt="DX9, DX10 & DX11 to DX12" width="600" />
</p>

**DXEX** (**DirectX Extended**) translates **Direct3D 9, 10 & 11** directly to **native Direct3D 12** on Windows. Developed by **Rohit Kumar**.

**Official Website:** [dxex12.github.io](https://dxex12.github.io/) — downloads, setup guides, tested games, and release notes.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/rohitdev)

---

> [!IMPORTANT]
> This repository is the **official public issue tracker, compatibility database, and release distribution portal** for DXEX.  
> **Know a game that works?** Open a pull request to the [Games List](GAMES.md).

---

## Capabilities

- **D3D9 → D3D12**: Draw/state/texture translation, on-the-fly DXSO-to-DXBC shader translation, modern VRAM addressing, and 32-bit RAM crash mitigation.
- **D3D10 → D3D12**: Direct3D 10 / 10.1 devices, native DXBC shaders, automated resource barriers, and unified DXGI presentation.
- **D3D11 → D3D12**: Multi-threaded command recording, descriptor heap pooling, improved frame pacing, and VRR support.

## Roadmap

- ✅ Initial DX9 → DX12 support (*Skyrim LE*, *Fallout: New Vegas*)
- ✅ Initial DX11 → DX12 support (*Skyrim SE*, *Fallout 4*)
- 🚧 Stable Release `1.0.0`, broader game compatibility, performance, and stability

## Reporting Issues

Open a report in [GitHub Issues](../../issues) with:
- Game title, edition, and translation layer (`D3D9`, `D3D10`, or `D3D11 → D3D12`)
- GPU, driver version, and Windows version
- `dxex.log` (and game-specific log if available) plus screenshots for visual bugs

## Links

- **Website:** [dxex12.github.io](https://dxex12.github.io/)
- **Discord:** [discord.gg/TyyDD3C7wQ](https://discord.gg/TyyDD3C7wQ)
- **Patreon:** [patreon.com/RohitDev](https://www.patreon.com/RohitDev)
- **Linktree:** [linktr.ee/rohitdev1](https://linktr.ee/rohitdev1)

---

*Not affiliated with or endorsed by Microsoft Corporation. DirectX, Direct3D, Windows, and all referenced game titles and marks belong to their respective owners.*
