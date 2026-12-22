# Upstream sync report

- upstream:  (5d6b8c8cd19785c3086ae3a9ec618c45e25eb3bc)
- commits analyzed: 212
- T1 纯数据: 4 | T2 逻辑: 7 | T3 新来源: 0 | T4 无关: 201

## 需人工确认

- 3a5a0766 [ie/bilibili] Fix download errors (#18203): Bilibili CDN now rejects both unranged and open-ended range requests; requires 10MB closed-range chunks (http_chunk_size=10<<20). Affects bilibili/player.rs (stream URL delivery) and any Rust-side HTTP download logic for Bilibili. Also BilibiliAudioBaseIE now inherits BilibiliBaseIE, meaning audio tracks carry the same chunk-size constraint.
- 7d45d628 [ie/youtube] Fix webpage client extraction (#18196): yt-dlp 内部多 client 播放器提取管线重构：webpage client 直接复用 watch 页 ytcfg 而非再下载；require_js_player 为 false 时跳过 player_url 提取；tv_downgraded/tv_samsung 特殊处理移到 player_ytcfg 置空之后。我方 youtube/player.rs（166 行）有从 watch 页 ytcfg 提取 player 信息的逻辑，但并未复刻 yt-dlp 的多 client 循环管线，整体语义影响较小。
- 129be085 [ie/youtube] Rework player JS handling (#18135): youtube/player.rs + youtube/api.rs: (1) player_url 从单值变为 per-client map (player_url_map: client_name → url)，n/sig challenge 也变为按 player_url 分组；(2) 新增 tcl 变体族（8 位 STS），tv_downgraded 强制使用 tcl；(3) STS 正则从 [0-9]{5} 扩为 [0-9]{5,8}；(4) _DEFAULT_CLIENTS 加入 'web'；(5) 移除 iframe_api 回退下载逻辑；(6) 新增 'smart substitution' 变体选择逻辑。T1 数据层：新 variant path 字典、tv_downgraded/tv_samsung URL 映射、默认 client 列表。
- 29fd6035 [ie/youtube] Add another `web_embedded` fallback (#18188): youtube/player.rs 或 youtube/api.rs 中的多 client 回退链（若存在）。上游新增 _is_gated_community 谓词（playabilityStatus.status==LOGIN_REQUIRED 且 reason=="Please sign in"），命中时额外追加 web_embedded client；同时把 ios_producer 从条件追加改为 android_vr/visionos 路径下无条件追加。music_demo 若未实现多 client fallback 链则无直接落点。
- cb97503d [ie] Consider byte ranges when deduplicating formats (#17923): 上游 common.py 的 _remove_duplicate_formats 在 fragment 去重时加入了 byte_range (start,end) 作为 key 的一部分。music_demo 的 YouTube extractor（youtube/api.rs）解析 playerResponse 得到 formats 列表，若有等价的去重步骤（按 fragment url 去重），则同 url 不同 byte_range 的 segment 会被误删。但我方 Rust 侧大概率未实现完全对应的 fragment+byte_range 去重逻辑，实际影响极低。
- b2e6bb0d [ie/youtube] Apply temporary STS workaround (#18126): YouTube STS（Signature Timestamp Seconds）提取逻辑变更：上游将 ytcfg 中的 STS 值截断为前 5 位数字（int(str(sts)[:5))），仅针对 tv_downgraded client 的临时规避。影响我方 youtube/api.rs 中 STS 提取及签名解码流程——若我方也从 ytcfg 读取 STS 用于 decipher，此截断策略可能需要同步（但上游已标注 TODO revert，属临时补丁）。
- 5d5b634d [ie/youtube] Add `web_embedded` client fallbacks (#17462): youtube/api.rs 与 youtube/player.rs：上游将 _DEFAULT_AUTHED_CLIENTS 从 (tv_downgraded, web) 改为 (web_embedded, tv_downgraded, web)，_DEFAULT_PREMIUM_CLIENTS 重排为 (web_creator, tv_downgraded, web)，并在 'made for kids' 路径追加 web_embedded fallback。我方若有多 client 回退机制需同步新增 web_embedded 客户端配置并调整回退顺序。

## 测试

- cargo test: 全绿
