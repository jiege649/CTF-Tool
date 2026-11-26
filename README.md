# CTF Tool

两款面向 CTF 解题的 Windows x64 图形工具。下载下面的 EXE 后双击运行。两个程序都内置 .NET 运行时。

| 工具 | 用途 | 下载 |
| --- | --- | --- |
| PngStego | PNG 隐写分析、提取和修复 | [PngStego.exe](dist/PngStego.exe) |
| CyberChef Offline | 编解码、加解密和 Magic 自动识别 | [CyberChefOffline.exe](dist/CyberChefOffline.exe) |

## PngStego

打开 PNG 或 APNG 后，程序默认在后台扫描通道位流。可在「离线自动扫描」查看候选，双击预览，或导出完整位流。自动扫描对每种组合检查前 8 KiB，覆盖多个通道、位顺序、遍历方向和字节位序。

- **结构与修复**查看 PNG 块、CRC、元数据和文件尾部。支持导出块、自定义数据和解压后的 IDAT，以及修改宽高、重算 CRC 后另存。
- **图像与位平面**查看 RGBA、透明区域的 RGB 和调色板索引。可反色、增强对比度或对两张图做 XOR、相减等操作。
- **位流提取**手动指定通道、位、遍历方向和像素偏移。APNG 页面可逐帧预览和保存。
- **OpenStego**支持 RandomLSB 文件提取和 Dugad 水印验证。使用该页面时需要填写本机 Java 可执行文件和 OpenStego JAR 的路径。[OpenStego 官方发布](https://github.com/syvaidya/openstego/releases)

## CyberChef Offline

点击「打开完整 CyberChef」，使用本机 Microsoft Edge 打开内置的 CyberChef v11.6.0 工作台。工作台保留官方操作目录和配方功能，也可点击「打开官方 Magic」直接进入识别配方。编码、解码、常规加解密和 Magic 可离线运行。HTTP 请求、DNS 查询等网络类操作需要联网。

启动窗口的独立 Magic 可以粘贴文本或读取文件，最多尝试三个解码层，并显示候选和预览。它可通过格式特征识别 OpenPGP、OpenSSL salted、JWT/JWE 和 bcrypt 等。没有格式或算法标记的密文通常无法仅凭字节可靠区分 AES、ChaCha 等算法。

CyberChef 由 GCHQ 发布，使用 Apache License 2.0。离线包保留上游的版权和许可文件。[CyberChef 官方项目](https://github.com/gchq/CyberChef)

## 验证范围

PngStego 已通过 PNG 修复、透明像素、位流扫描和 APNG 自检。OpenStego 已用同一组命令行参数验证无密码提取、AES-128 提取和水印检测。CyberChef 已验证 EXE 解包、独立 Magic 多层解码和官方 Magic 离线运行。
