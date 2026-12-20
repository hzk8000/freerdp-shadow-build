# FreeRDP Shadow CLI for Windows x64

本仓库通过 GitHub Actions 编译 [FreeRDP](https://github.com/FreeRDP/FreeRDP) 的桌面共享服务器，提供非官方、未签名的 Windows x64 Release 构建。默认版本 3.35.0 对应上游提交 `61927fa6a2a2176434cf9135bb70a0081da05e48`。

## 下载和验证

从 [Releases](https://github.com/hzk8000/freerdp-shadow-build/releases) 下载同一版本的 `freerdp-shadow-cli.exe` 和 `SHA256SUMS.txt`，在下载目录运行 PowerShell。

```powershell
$expected = ((Get-Content .\SHA256SUMS.txt -Raw) -split '\s+')[0]
if ((Get-FileHash .\freerdp-shadow-cli.exe -Algorithm SHA256).Hash -ne $expected) {
    throw 'SHA256 校验失败'
}
.\freerdp-shadow-cli.exe /version
```

3.35.0 正常打印版本后返回 `-2003`。仅在有授权的设备上共享桌面，启用身份验证并限制防火墙来源。不要将服务直接暴露到公网。

## 构建范围

使用 MSVC、静态运行库和 vcpkg 的 `x64-windows-static` 依赖。启用 DXGI 桌面采集，关闭 FFmpeg、服务包装程序和代理。Windows 系统 DLL 仍由操作系统提供。`dependencies.txt` 列出直接导入的 DLL，未覆盖运行时动态加载的组件。工作流验证版本和导入表，不启动监听或测试交互式桌面连接。

## 发布其他版本

在 [Actions](https://github.com/hzk8000/freerdp-shadow-build/actions/workflows/build.yml) 选择 **Run workflow**，填写上游正式版号（如 `3.35.0`）。工作流解析源码提交，在 GitHub 托管的 Windows 环境编译并验证，通过后创建对应的 `v` 前缀 Release。已发布的同名版本不会自动覆盖。其他 3.x 版本可能需要调整编译选项。
