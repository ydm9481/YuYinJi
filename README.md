# 余音记 · YuYinJi

作者 **ydm9481**　｜　版本 **1.4.8**　｜　iPhone、Apple Watch 和 Mac

余音记把录音按日期整理，支持手表与手机之间补传录音，也能把文件拷到 Mac 进行转写和整理。

**[下载 v1.4.8](https://github.com/ydm9481/YuYinJi/releases/tag/v1.4.8)**　·　[使用说明](USAGE.md)　·　[第三方软件声明](THIRD-PARTY-NOTICES.txt)

| 下载文件 | 适用设备 | 安装方式 |
|---|---|---|
| [Mac 安装镜像](https://github.com/ydm9481/YuYinJi/releases/download/v1.4.8/YuYinJi-1.4.8-macOS.dmg) | macOS 14 及以上，Apple 芯片和 Intel | 打开 DMG，将余音记拖到「应用程序」。本地签名，未经 Apple 公证，系统可能阻止打开。 |
| [未签名 IPA](https://github.com/ydm9481/YuYinJi/releases/download/v1.4.8/YuYinJi-1.4.8-unsigned.ipa) | iOS 17 及以上，内含 watchOS 10 及以上的手表应用 | 需要自行签名，不能直接点开安装。手表端也需要有效签名。 |
| [校验值](https://github.com/ydm9481/YuYinJi/releases/download/v1.4.8/SHA256SUMS.txt) | 两个安装包 | 在下载目录执行 `shasum -a 256 -c SHA256SUMS.txt`。 |

## 功能

- 可按 5、10、15、20、30 分钟自动分段，保留停止时的尾段。
- 手机和手表支持离线排队、接收确认和补传。通过 iPhone 可按天导出原始 M4A。
- iPhone 可选本地语音模型、说话人区分、纪要和文字导出。模型需另行下载，部分功能受系统版本和硬件限制。
- Mac 支持麦克风录音、拖入 M4A、从配对的开发设备批量导入，以及连接本机 oMLX 转写和整理纪要。

本仓库仅提供使用文档和发布文件。GitHub 自动生成的 Source code 压缩包只包含仓库文档。应用源码、个人签名、录音和模型权重均不随仓库发布。
