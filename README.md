# cqcu-epg

重庆电信 IPTV 播放列表 + 节目单，**配对使用**（频道 id 互相对应）：

- `cqcu-epg.m3u` — 播放列表（154 条，含央视/重庆本地/卫视/付费频道）
- `epg.xml` — 节目单（144 频道 × 2 天，约 1.4 MB，XMLTV 格式）

## 使用

播放器（酷9 等）里两个地址分别填：

```
列表：https://raw.githubusercontent.com/super-xia/cqcu-epg/main/cqcu-epg.m3u
EPG ：https://raw.githubusercontent.com/super-xia/cqcu-epg/main/epg.xml
```

酷9 注意：列表表头的 EPG 地址可能不生效，EPG 要在「设置 → EPG/节目单」里手动添加，类型选 XMLTV。

## 更新

EPG 数据来自「重庆IPTV助手」接口，节目单只保留最近两天，**需定期重新生成**：

```bash
python3 cqepg.py once --days 2 --base https://raw.githubusercontent.com/super-xia/cqcu-epg/main
```
