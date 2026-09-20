# zashboard

<p align="center">
  <img src="./readme/pc.png" height="300">
  <img src="./readme/mobile.png" height="300">
</p>

## **Requirement**

Browser support

- Chrome 111 (released March 2023)
- Firefox 128 (released July 2024)
- Safari 16.4 (released March 2023)
- Not supported on iOS 16.4 jailbroken version.

## sing-box compatibility fork

This fork preserves upstream v3.22.0, including the native sing-box gRPC-Web API and sing-box Clash API compatibility. It does not include upstream v3.23+ changes. Compatibility with future sing-box API changes is not guaranteed.

本分支基于上游 v3.22.0，保留 sing-box 原生 API 和 Clash API 兼容支持，移除了停止支持弹窗。未合入上游 v3.23 及之后的改动。

### Build and download

Run `pnpm install --frozen-lockfile`, `pnpm type-check`, then `pnpm build`.
The GitHub Actions workflow builds this branch and uploads a `sing-box-dashboard` artifact containing the static website. Download and extract it, then serve its contents with a static web server or your client's external UI directory.

### Connecting

In backend settings, enable the sing-box channel and enter the address and secret of your native sing-box API. The native channel uses gRPC-Web; use the Clash channel when connecting to sing-box's Clash-compatible API. The browser must be able to reach the backend, with compatible TLS and CORS settings.

Do not set the panel download URL to upstream's latest release: v3.23+ removed sing-box support. This fork's update check points to this repository.

Original project: [Zephyruso/zashboard](https://github.com/Zephyruso/zashboard). Original MIT license and attribution are retained.

## Tips

1. The connection table can be dragged with the left mouse button, and right-clicking can copy cell content.
2. Right-clicking on a node / node group card will perform a speedtest for the node / node group.
3. The proxy group sorting is based on the node order in the GLOBAL group. In Mihomo, it follows the configuration file order, while in sing-box, route.final is placed first, with the rest following the configuration file order. If you need custom ordering, you can specify the order by overriding the GLOBAL group.
4. The dashboard supports PWA (Progressive Web App), which can provide a native app-like experience on mobile devices through "Add to Home Screen".
5. The dashboard's upgrade button and auto-upgrade functionality require proper configuration of the core's UI download path ([mihomo](https://wiki.metacubex.one/config/general/#_9) | [sing-box](https://sing-box.sagernet.org/configuration/experimental/clash-api/#external_ui_download_url)), otherwise clicking update may result in updating to the core's default panel.

## 提示

1. 连接表格可被鼠标左键拖动，右键可复制单元格内容。
2. 右键点击节点/节点组卡片可对节点/节点组进行测速。
3. 面板的节点组排序是根据GLOBAL组中的节点顺序排序的，在Mihomo中会是按配置文件的顺序，在sing-box中会把route.final放到第一位，其余按照配置文件顺序，如果你需要自定义顺序，可通过覆盖GLOBAL组指定顺序
4. 面板支持PWA（Progressive Web App），可以在移动设备上通过"添加到主屏幕"获得类原生app的体验
5. 面板的更新按钮和自动更新功能需要正确的配置核心的ui下载路径 ([mihomo](https://wiki.metacubex.one/config/general/#_9) | [sing-box](https://sing-box.sagernet.org/configuration/experimental/clash-api/#external_ui_download_url)), 否则可能会在点击更新后更新为核心默认面板

## URL params format

#### basic example

http://host:port/#/setup?hostname=ipordomain&port=9090&secret=123456

1. **`protocol`**
   - Determines the protocol, `http` or `https`.
   - Default: current page protocol
   - The legacy `http` / `https` flag params (e.g. `?http=1`) are still supported for backward compatibility, but `protocol` takes precedence when both are present.

2. **`hostname`**
   - The Clash API's IP or domain.

3. **`port`**
   - The Clash API port.

4. **`secondaryPath`**
   - Optional path appended to the base URL.
   - Default: An empty string.

5. **`secret`**
   - Password for authentication.

6. **`disableUpgradeCore`**
   - Set '1' to hide upgrade core button

7. **`disableTunMode`**
   - Set '1' to hide tun switch

8. **`type`**
   - Selects the backend API: `clash` (Clash REST/WS) or `singbox` (sing-box native).
   - Default: `clash`

### I code just for fun, not for money. If you really want to donate, please consider donating to [UNICEF](https://www.unicef.org/) to help hungry children.
