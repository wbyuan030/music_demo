# Upstream sync report

- upstream:  (5d6b8c8cd19785c3086ae3a9ec618c45e25eb3bc)
- commits analyzed: 207
- T1 纯数据: 4 | T2 逻辑: 8 | T3 新来源: 0 | T4 无关: 195

## 需人工确认

- 1cc573c4 [ie/youtube] Try to get muxed m3u8 formats for livestreams (#18251): 上游在 _video.py 的多客户端迭代循环中新增：(1) 通过 videoDetails.isLive / liveBroadcastDetails.isLiveNow 检测直播流，未登录时追加 android 客户端、有 JSC 时追加 mweb 客户端以获取 muxed m3u8 格式；(2) 引入 excluded_clients 集合尊重 -prefix 排除；(3) 将 JSC 可用性判断提升为 is_jsc_enabled 变量并影响 made-for-kids / gated_community 的 web_embedded 回退逻辑。我方 youtube/player.rs（166行）目前无多客户端迭代、无 JSC director、无直播流检测路径，改动不直接落入现有常量/端点。
- 7d45d628 [ie/youtube] Fix webpage client extraction (#18196): youtube/api.rs + youtube/player.rs：上游重构了 player_url 解析流程——(1) 新增 guard：player_url 为空时直接抛错；(2) 将 require_js_player 判断提前，若不需要 JS player 则 player_url 置 None 并跳过 ytcfg 下载；(3) tv_downgraded 的 STS-v8 变体构造现在仅在 require_js_player=True 时执行；(4) _extract_player_url 签名改为同时接收 player_ytcfg 与 webpage_ytcfg 两个参数。我方 WEB_REMIX / ANDROID_VR 路径不经过 tv_downgraded 分支，但 guard 和 require_js_player 短路逻辑可能影响 player.rs 中 player_url 的提取顺序。
- 7912b5ff [ie/youtube] Adjust default player clients (#18187): youtube/api.rs + youtube/player.rs：上游将未认证默认客户端从 (tv_samsung, visionos, web) 缩减为 (tv_samsung, visionos)（去掉 web），认证/付费默认客户端从 (tv_samsung, web_embedded, web) 和 (web_creator, tv_samsung, web) 统一改为 (tv_downgraded, web)。若我方 player.rs 实现了多客户端 fallback 链，需同步调整顺序并引入 tv_downgraded 配置。
- 129be085 [ie/youtube] Rework player JS handling (#18135): 核心改动是 player JS variant/STS 求解基础设施重构：(1) variant map 拆分为 5-digit STS (V5) 和 8-digit STS (V8) 两套，新增 tcl 系列 variant；(2) STS 正则从 [0-9]{5} 放宽到 [0-9]{5,8}；(3) _extract_player_responses 返回值从单一 player_url 变为 player_url_map (client→url dict)；(4) N/S challenge 追踪改为 per-player_url；(5) 移除 iframe_api 兜底下载；(6) tv_downgraded/tv_samsung 特殊处理（仅取 player_url、强制 tcl variant）。我方 music_demo 的 youtube/api.rs 直接走 InnerTube API 取流，不做 n/sig deciphering，不依赖 player JS，上述逻辑均不适用。_base.py 新增的 tv_downgraded/tv_samsung webpage URL 是 yt-dlp 内部 ytcfg 获取用，我方无对应机制。
- 29fd6035 [ie/youtube] Add another `web_embedded` fallback (#18188): youtube/player.rs 的客户端回退链：新增 _is_gated_community 检测（LOGIN_REQUIRED + reason='Please sign in'→append web_embedded），并调整 ios_producer 的附加条件（从'未认证时才加'改为'android_vr/visionos 年龄门控时直接加'）。影响我方 WEB_REMIX/ANDROID_VR 之外的 web_embedded 回退路径。
- f31e4c27 [ie/youtube] Make STS workaround effective for `web` client (#18129): youtube/player.rs / youtube/api.rs — 上游强制 web client 跳过 webpage 的 player_response，改为依赖 Innertube API 获取流信息（STS 路径）。我方 youtube/api.rs 已使用 Innertube 端点 (youtubei/v1/player)，方向一致，无直接代码变更需求。
- 7940e14e [ie/youtube] Add `ios_producer` player client (#17866): youtube/api.rs 需新增 ios_producer 客户端常量（clientName=IOS_PRODUCER, clientVersion=0.147.945, clientNum=92, 无需 po_token, 无需 JS player）；player.rs 中 fallback 逻辑变更：made-for-kids 视频在 android_vr/visionos 失败时，不再仅依赖 JS runtime 判断是否追加 web_embedded，而是拆分为两条路径——有 JS 时追加 web_embedded，未登录时追加 ios_producer
- 5d5b634d [ie/youtube] Add `web_embedded` client fallbacks (#17462): youtube/api.rs + youtube/player.rs: 上游改变了 client 选择/回退策略——(1) _DEFAULT_AUTHED_CLIENTS 从 (tv_downgraded, web) 改为 (web_embedded, tv_downgraded, web)；(2) _DEFAULT_PREMIUM_CLIENTS 重排为 (web_creator, tv_downgraded, web)；(3) 'made for kids' 场景新增 web_embedded 作为 tv_downgraded 之前的回退。需确认我方是否有 WEB_EMBEDDED client 常量及对应回退链。

## 测试

- cargo test: 全绿
