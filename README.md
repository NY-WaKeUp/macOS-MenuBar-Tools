# macOS Menu Bar Tools

Small native tools for the Mac menu bar. Each app lives in its own repository and runs independently.

日常开发和听音乐时用得上的 Mac 菜单栏小工具。两个应用都用 Swift 编写，可以单独下载、构建和使用。

| [ExitBar](https://github.com/NY-WaKeUp/ExitBar) | [SoundStrip](https://github.com/NY-WaKeUp/SoundStrip) |
| :--- | :--- |
| **[下载 ExitBar 1.3 · Download DMG](https://github.com/NY-WaKeUp/ExitBar/releases/download/v1.3/ExitBar-1.3.dmg)** · [SHA-256](https://github.com/NY-WaKeUp/ExitBar/releases/tag/v1.3) | **[下载 SoundStrip 1.1 · Download DMG](https://github.com/NY-WaKeUp/SoundStrip/releases/download/v1.1/SoundStrip-1.1.dmg)** · [SHA-256](https://github.com/NY-WaKeUp/SoundStrip/releases/tag/v1.1) |
| See the IP ChatGPT sees. Check every 30 seconds, 1 minute, 2 minutes or 5 minutes. | Visualize system audio in a color you choose. The spectrum shrinks after 4 seconds of silence. |
| 查看 ChatGPT 看到的出口 IP，默认每分钟检测一次，间隔可调。支持基准 IP 对比和 iPhone USB 流量统计。 | 跟随系统声音实时跳动的音乐频谱，可自选单色，静音 4 秒后自动收窄。 |
| [![ExitBar 预览](https://raw.githubusercontent.com/NY-WaKeUp/ExitBar/main/preview.png)](https://github.com/NY-WaKeUp/ExitBar) | [![SoundStrip 预览](https://raw.githubusercontent.com/NY-WaKeUp/SoundStrip/main/preview.png)](https://github.com/NY-WaKeUp/SoundStrip) |
| macOS 14+ · [构建与配置](https://github.com/NY-WaKeUp/ExitBar#readme) | macOS 14.2+ · [构建与授权](https://github.com/NY-WaKeUp/SoundStrip#readme) |

## 安装 / Install

两个安装包均支持 Apple 芯片和 Intel Mac。打开 DMG，把应用拖进「应用程序」，推出安装盘后启动应用，即可在菜单栏使用。SoundStrip 首次启动需要系统音频权限。

Both DMGs support Apple silicon and Intel Macs. Drag the app to Applications, eject the disk image and launch the app from Applications. Both apps live in the menu bar.

两个应用都使用临时签名，未经 Apple 公证。若 macOS 拦截首次启动，请先核对对应的 SHA-256，确认信任来源后参阅 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。

Both builds are ad hoc signed and have not been notarized by Apple. If blocked, verify the checksum and follow [Apple’s guidance](https://support.apple.com/102445) only if you trust the source.

如需从源码构建，点击上方项目名查看各自的步骤。预览图均使用示例数据。

问题和建议请提交到对应项目的 [ExitBar Issues](https://github.com/NY-WaKeUp/ExitBar/issues) 或 [SoundStrip Issues](https://github.com/NY-WaKeUp/SoundStrip/issues)。分享截图前请遮盖私人 IP、账号和代理信息。

[MIT License](LICENSE) · NY-WaKeUp
