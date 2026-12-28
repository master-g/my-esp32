# 联网与时间

> 项目记忆的主题文件，索引与回写状态见 [PROJECT_MEMORY.md](../PROJECT_MEMORY.md)。

## 已验证的事实

<!-- 追加：确认过的决策和约束，每条一行：结论 + 原因 + 来源。同主题改写既有条目，不追加第二条。 -->

- [2026-11-02] esp_wifi_disconnect() 的返回值判断不了断开事件会不会来：空闲时返回 ESP_OK 却不发事件，打断在途连接时原因码是 36 而非 8。所以 s_ignore_disconnect_event 只吞这两个原因码。真机验证。〔核对：src/components/net_manager/src/net_manager.c 含 "s_ignore_disconnect_event"〕
- [2026-11-02] 正在连接时 wifi.scan 约一半会返回空列表，未联网时要先取消在途连接再扫。设备重试时 last_disconnect_reason 应反复是 201；一直是 0 说明重试链停了。
- [2026-11-02] macOS 把当前 Wi-Fi 名显示成 redacted，ipconfig 和 system_profiler 都读不到；已保存网络列表和钥匙串可读。所以 wifi-import 在设备扫描结果与已保存网络的交集里选，也避开 Mac 在 5 GHz、设备只有 2.4 GHz 的问题。
- [2026-11-02] 设备所在位置的 Wi-Fi 只有 5 GHz（用户确认），ESP32-S3 连不上，所以时间靠代理的 time.sync（连上即发，每 60 秒一次）；天气和行情没有网络，没有数据。不是固件故障。

## 失败尝试

<!-- 追加：走不通的路径和原因，每条一行。 -->
