# OTT Navigator 直播列表和节目预告

[返回首页](../README.md) · [连接电视](adb.md)

频道列表（M3U）决定可以选择哪些频道和播放地址。电子节目单（EPG）提供频道当前和接下来播放的节目。先判断需要更新哪一项。

## 刷新节目单

1. 打开 OTT Navigator 的「设置 → 远程节目单 → 重新加载远程节目单」。
2. 等待加载完成，查看是否成功处理了节目记录。回到直播页面，检查当前节目和下一时段。
3. 如果频道能看但预告为空，检查下表。单独更新预告无需连接电脑。

| 现象 | 优先检查 |
| --- | --- |
| 所有频道都没有预告 | 电视能否访问节目单来源、文件中是否有当天的节目。电脑能访问时，仍要确认电视端的加载结果。 |
| 部分频道没有预告 | 对照 M3U 中的 `tvg-id` 与 XMLTV 中的频道 ID。节目单来源可能没有收录某些频道。 |
| 预告时间整体偏移 | 先检查电视时区和 XMLTV 的时间标记。核对已知节目播出时间，再决定是否需要 `tvg-shift`。 |
| 预告正常，直播卡住 | 检查播放地址，确认直播分片能读取、画面在更新、音频能播放。只验证列表下载成功可能遗漏失效频道。 |

参考 OTT Navigator 的 [M3U 格式说明](https://faq.ott-nav.com/formats/m3u)和[节目表设置](https://faq.ott-nav.com/providers/epg-setup)。

## 替换本地列表

先在「设置 → 供应商」中选中当前启用的供应商，查看它实际使用的文件。若显示的是在线订阅地址，应在应用里更新该订阅。若文件已换好，只需选择「重新载入资料」。

下面的 macOS / zsh 示例假设播放器已经能读取电视上的 `/sdcard/Download/channels.m3u`。请按实际文件位置修改变量。部分安卓版本会限制应用读取下载目录，优先沿用播放器已经可以读取的位置。命令示例使用只含字母、数字、点、下划线、短横线和斜杠的普通文件路径。

### 1. 备份当前列表

按照[连接步骤](adb.md)确认电视状态为 `device`，继续在同一个终端中操作。备份目录建在当前用户的主目录下。看到「备份完成」再继续。

```zsh
REMOTE='/sdcard/Download/channels.m3u'
SAVE=$(mktemp -d "$HOME/tv-backup.XXXXXXXX") &&
  adb -s "${TV:?请先连接电视}" pull "$REMOTE" "$SAVE/before.m3u" &&
  grep -q '^#EXTINF:' "$SAVE/before.m3u" &&
  echo "备份完成 $SAVE/before.m3u"
```

### 2. 确认新文件

将 `SOURCE` 指向自己有权使用的 M3U 文件。下面的命令统计频道条目数，同名的多条线路会各计一次。若数量异常，先检查文件内容。

```zsh
SOURCE="$HOME/Downloads/channels.m3u"
grep -c '^#EXTINF:' "$SOURCE"
```

### 3. 传输并比对

以下命令会替换电视上指定的文件。确认已备份、设备和路径正确后再运行。它先上传到同一目录的临时文件，再读回电脑逐字节比对。只有比对一致才会替换。任何一步报错时先停止操作。

```zsh
(
  set -e
  : "${TV:?请先连接电视}" "${REMOTE:?请先指定电视文件}" "${SAVE:?请先备份}" "${SOURCE:?请先指定新文件}"
  [[ "$REMOTE" == /sdcard/*.m3u && "$REMOTE" != *[^a-zA-Z0-9_./-]* && "$REMOTE" != */../* ]] || exit 1
  grep -q '^#EXTINF:' "$SAVE/before.m3u"
  grep -q '^#EXTM3U' "$SOURCE"
  grep -q '^#EXTINF:' "$SOURCE"
  STAGE="$REMOTE.new.${SAVE##*.}"
  adb -s "$TV" push "$SOURCE" "$STAGE"
  adb -s "$TV" exec-out cat "$STAGE" > "$SAVE/received.m3u"
  cmp "$SOURCE" "$SAVE/received.m3u"
  adb -s "$TV" shell mv "$STAGE" "$REMOTE"
  echo '写入完成，请在电视上重新载入资料'
)
```

此示例只处理 `/sdcard/` 下以小写 `.m3u` 结尾的路径。命令只检查基础格式和传输完整性，实际可播性需要在电视上确认。

### 4. 在电视上确认或恢复

1. 进入「设置 → 供应商」，选中目标供应商，执行「重新载入资料」。
2. 检查频道分组和数量，抽查几个常看的频道，确认画面持续刷新且有声音。需要时[刷新节目单](#刷新节目单)。
3. 若要恢复本次操作前的列表，在同一个终端执行 `SOURCE="$SAVE/before.m3u"`，再执行第 3 步和播放器的重新载入。不要再次运行备份步骤，以免切换备份目录。
4. 确认播放正常后[断开连接并关闭调试](adb.md#结束调试)。
