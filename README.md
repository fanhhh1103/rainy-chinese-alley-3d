# Rainy Chinese Alley 3D · 雨歇南巷

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue)](https://fanhhh1103.github.io/rainy-chinese-alley-3d/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Real-time browser-rendered photorealistic rainy-dusk southern Chinese old alley built with Three.js + WebGL 2 + linear HDR lighting + planar puddle reflections + real CC0 spatial rain/footstep ambience, inspired by [@norio](https://x.com/norio/status/2132064425373016086)'s iterative browser-screenshot lookdev workflow.

浏览器纯代码实时渲染的雨后黄昏中国南方老街 3D 场景（线性 HDR 光照 + 间接光反弹 + 积水镜面反射 + 檐滴水纹 + CC0 实录雨后立体声环境音），方法论灵感致谢 [@norio](https://x.com/norio/status/2132064425373016086)。

![Preview](preview.jpg)

## Live Demo / 在线漫步试玩

- **Online / 在线试玩**: https://fanhhh1103.github.io/rainy-chinese-alley-3d/
- **Full Chinese Prompt / 完整中文提示词**: [`PROMPT.md`](./PROMPT.md)

### Controls / 操作方式
- `W` `A` `S` `D` or Arrow keys：Walk / 行走
- Mouse drag：Look around / 鼠标拖动环顾
- `Space`：Toggle auto-walk / 自动漫步
- `H`：Hide or show HUD / 隐藏界面
- `R`：Reset view / 重置视角
- Sound button (bottom-right)：Toggle spatial rain & eaves-drip audio / 开启或关闭立体声环境音

## Run Locally / 本地运行

Because ES modules and GLB assets require HTTP, serve the directory locally:

```bash
python3 -m http.server 8882
# Open http://127.0.0.1:8882/
```

## Credits & Licenses / 致谢与许可

- Workflow inspiration: [@norio](https://x.com/norio/status/2132064425373016086)
- Rendering engine: Three.js (MIT, see `vendor/three.LICENSE`)
- Field audio recordings (all CC0 1.0 via Freesound):
  - Rain street / woodland / distant traffic ambience: Motmant (#334477), Garuda1982 (#756432), TRP (#572530)
  - Wet pavement & shallow puddle footsteps: kyles (#454023)
  - Water drips: Lunardrive (#22438), tec_studio (#353694), sandome (#68328)
- Code: MIT License © 2026 Evan ([@evanpunk2077](https://x.com/evanpunk2077))
