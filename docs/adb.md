# TCL 电视开启 ADB 调试与连接 Mac

[返回首页](../README.md) · [更新直播列表](playlist.md)

## 用遥控器打开调试

1. 按「主页」，进入电视的**系统设置**。如果看到「供应商」「远程节目单」，先退出播放器。
2. 进入「关于本机 → 本机信息」。另一些固件把这个页面放在「系统 → 系统信息」。
3. 停在显示机型和版本的详情页，依次短按 **↑ 上、↓ 下、← 左、→ 右**。每个方向按一次，中间不用按确认。
4. 找到「ADB」或「ADB 调试」开关并启用。若页面底部出现「更多」，可以进入查看。
5. 到电视的「网络」设置，查看当前已连接网络的 IP 地址。如果调试页显示端口号，一并记下。

这是部分国内 TCL 机型的常见入口，参见[本机信息路径](https://www.hblejia.cn/adb-guide.html)、[系统信息路径](https://www.znds.com/tv-1251785-1-4.html)和[遥控器操作记录](https://github.com/pengchujin/aerial-tv/blob/main/README.md)。若无开关，确认进入了信息详情页，再查看固件是否提供「开发者选项」或「无线调试」。不要修改工厂菜单参数。

## 准备 Mac

让 Mac 和电视连接到同一个可信局域网。在终端运行 `adb version`。如果找不到命令，从 [Android 官方 Platform-Tools 页面](https://developer.android.com/tools/releases/platform-tools?hl=zh-cn)下载 Mac 版并解压。若解压后的文件夹位于「下载」，可在终端运行以下命令。

```zsh
export PATH="$HOME/Downloads/platform-tools:$PATH"
adb version
```

后续命令在同一个终端运行。重新打开终端时需要重新设置 PATH，或使用已经安装在 PATH 中的 adb。

## 连接并授权

如果电视显示「使用配对码配对」，先按 [Android 无线调试说明](https://developer.android.com/tools/adb?hl=zh-cn)使用 `adb pair` 和电视给出的配对地址，按提示输入配对码。随后改用**连接端口**执行下方步骤。仅有普通 ADB 开关的机型通常可以直接连接。

输入电视当前的连接地址，格式为 `IP:端口`。传统网络 ADB 常用端口为 `5555`，有明确端口提示时以电视为准。

```zsh
printf '请输入电视的 IP:端口  '
read -r TV
if [[ -n "$TV" ]]; then
  adb connect "$TV"
  adb devices -l
fi
```

电视可能会弹出「允许 USB 调试」或「允许网络调试」。确认请求来自刚才操作的电脑，再用遥控器选择「允许」。临时维护可以只授权这一次。

```zsh
adb devices -l
adb -s "${TV:?请先输入连接地址}" shell getprop ro.product.model
```

检查电视地址后面的状态是否为 `device`，再核对型号。连接多台设备时，每条设备命令都保留 `-s "$TV"`。

## 连接排查

| 提示 | 建议 |
| --- | --- |
| `unauthorized` 或 `failed to authenticate` | 查看电视上的授权弹窗。没有弹窗时，保持亮屏，断开后重新连接。 |
| `offline` | 执行 `adb disconnect "$TV"`，再执行 `adb connect "$TV"`。 |
| `Connection refused` | 核对调试开关和连接端口。配对端口可能与连接端口不同。 |
| 连接超时或 `No route to host` | 核对电视的当前 IP。访客网络可能会隔离设备。 |

## 结束调试

```zsh
adb disconnect "${TV:?请先输入连接地址}"
```

这条命令只断开当前电脑的连接。返回电视信息页，再次调出 ADB 开关并关闭。无需把 ADB 端口映射到公网。
