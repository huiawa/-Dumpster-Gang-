Raccoon8 — 浣熊模拟器 32 人联机 Mod
这是我为新出的游戏 《浣熊模拟器》（Dumpster Gang） 制作的多人联机 Mod 本模组更改的所有内容使用AI生成。

在Raccoon8模组基础上 将房主创建的联机房间人数上限提高到 32 人，采用仅主机安装方案：房主安装即可，其他加入房间的玩家不需要安装 Mod。

模组原作者链接：https://github.com/seiun06f2/Raccoon8

下载
下载仓库中的 Raccoon8-GitHub.zip，解压后按下面的步骤安装。

安装方式
解压压缩包 放到游戏根目录内。
双击 install.bat。
安装完成后，主机正常启动游戏并创建房间。
安装脚本会自动搜索 Steam 游戏目录，并安装随包提供的 UE4SS 运行文件和 Raccoon8 Mod。安装前会备份原有的 dwmapi.dll，不会修改游戏资源文件。

如果脚本找不到游戏目录，也可以在install.bat中手动指定路径【记事本打开复制粘贴以下代码然后保存即可】

@echo off
setlocal
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "%~dp0Install-Raccoon8.ps1" -GamePath "这里填写你的游戏路径" %*
if errorlevel 1 (
  echo.
  echo Installation failed. Read the message above.
  pause
  exit /b 1
)
echo.
echo Installation finished.
pause

使用说明
只有房主需要安装 Raccoon8，其他玩家使用原版游戏即可加入。
安装完成后请重启 Steam，再正常启动游戏并创建房间。
未安装 Mod 的玩家本地界面可能仍显示 4 人；这不代表房主实际房间容量没有提高。
当前版本
版本：1.0.0-host-only
目标容量：32 人
安装方式：UE4SS + install.bat
SHA-256：bf8a2f450ddca8461e150be8357d868f98cc59a2d97862dae39db09e4a94153a
已知事项
目前还没有使用 32 个独立 Steam 账号完成端到端联机压力测试 目前测试人数最大支持11人 游玩过程中可能出现客机画面不同步 这个版本适合个人使用和免费分享。

压缩包内包含 UE4SS v4.x 运行文件；UE4SS 使用 MIT License，许可证见压缩包内的 ue4ss-runtime/ue4ss/LICENSE。

免责声明
## 注意

- 只有房主需要安装本包，其他玩家使用原版游戏即可加入。
- 未安装 Mod 的玩家本地界面可能仍显示原版人数（8），这只是客户端显示值，不影响实际房间容量。
- 本包包含 UE4SS v4.x 运行文件。UE4SS 使用 MIT License，许可证见 `ue4ss-runtime/ue4ss/LICENSE`。
- 本 Mod 仅供个人使用和免费分享。

