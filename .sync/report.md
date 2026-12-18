# Upstream sync report

- upstream:  (5d6b8c8cd19785c3086ae3a9ec618c45e25eb3bc)
- commits analyzed: 210
- T1 纯数据: 8 | T2 逻辑: 10 | T3 新来源: 1 | T4 无关: 191

## 需人工确认

- 1cc573c4 [ie/youtube] Try to get muxed m3u8 formats for livestreams (#18251): youtube/api.rs + youtube/player.rs 客户端选择流程：上游在检测到 live 视频时动态追加 android（未认证）或 mweb（已认证+JSC）客户端以获取 muxed m3u8 流。我方若仅处理 music.youtube.com 常规曲目，此路径不触发；若支持 YouTube 直播流（如 24/7 电台、现场音乐会），则需在对齐 player 提取流程处增加 live 检测 + 客户端追加逻辑。
- 4a30f99a [ie/youtube] Fix `player_js_variant` extractor-arg (#18247): youtube/api.rs (FORCE_STS_V8→FORCE_STS_SUFFIX 字段改名及值变更) 和 youtube/player.rs (player JS variant 选择逻辑从 V5/V8 二元改为按 STS suffix 分组 + 新增 per-player-ID override 机制)
- 7d45d628 [ie/youtube] Fix webpage client extraction (#18196): youtube/player.rs + youtube/api.rs — 重构了多客户端 player ytcfg 来源逻辑：(1) 非 webpage 客户端不再以 webpage_ytcfg 为 fallback 合并，而是直接取 _download_ytcfg 结果或空 dict；(2) 新增 require_js_player 门控——若该客户端 ytcfg 中 REQUIRE_JS_PLAYER 为 false，则完全跳过 player URL 提取（player_url=None）；(3) tv_downgraded/tv_samsung 在提取完 player_url 后丢弃 ytcfg。我方 music_demo 若仅走 WEB_REMIX(webpage) 路径则影响极小（等价于 player_ytcfg=webpage_ytcfg）；若走 ANDROID_VR 等非 webpage 客户端，ytcfg 获取路径需对齐。
- 129be085 [ie/youtube] Rework player JS handling (#18135): youtube/api.rs (INNERTUBE_BASE_URLS 新增 tv_downgraded/tv_samsung 条目; _DEFAULT_CLIENTS 增加 web), youtube/player.rs (player_url 单值→player_url_map 按 client 分发的架构变更; STS 正则 [0-9]{5}→[0-9]{5,8} 去掉 5 位截断; 移除 iframe_api 回退逻辑; n/sig challenges 从平铺 set 改为按 player_url 分组的 defaultdict), 若我方有 player JS variant 映射表则需同步新增 tcl/es6_tcl/embed_tcl 等 8 位 STS 变体并移除 es5
- 29fd6035 [ie/youtube] Add another `web_embedded` fallback (#18188): youtube/player.rs + youtube/api.rs — 上游在 player_response 为 LOGIN_REQUIRED 且 reason 为 'Please sign in'（gated community）时新增 web_embedded 客户端回退；同时将 ios_producer 从条件性追加改为对 android_vr/visionos 场景无条件追加。涉及客户端选择/回退决策逻辑。
- 6859de80 [ie/youtube] Temporarily remove `web` from default clients (#18131): youtube/api.rs 中未授权默认 client 回退链。上游将 `web` 从 _DEFAULT_CLIENTS 移除（保留在 _DEFAULT_AUTHED_CLIENTS 和 _DEFAULT_PREMIUM_CLIENTS），说明 YouTube 正对未授权 web client 加强封锁（PO token）。我方 WEB_REMIX (api.rs:96) 对应 web_music，需评估是否从默认未授权回退序列中降权/移除。
- f31e4c27 [ie/youtube] Make STS workaround effective for `web` client (#18129): youtube/player.rs + youtube/api.rs — 上游使 web client 无条件跳过网页内嵌 player_response（_skipped_webpage_data 始终加入 'player_response'），即 STS workaround 下 web client 完全依赖 Innertube player 请求。我方 WEB_REMIX (api.rs:96) 若仍存在从 https://www.youtube.com/watch?v={} 提取 embedded player_response 的降级路径，需与上游对齐：移除或条件化该路径，确保 STS 场景下直接走 Innertube。
- b2e6bb0d [ie/youtube] Apply temporary STS workaround (#18126): youtube/player.rs：上游将 ytcfg 中 STS 的提取逻辑从直接取整改为截断前 5 位（int(str(sts)[:5])），用于临时规避非 tcl 变体使用 >5 位 STS 时 tv_downgraded 客户端报 'page needs to be reloaded' 的问题。若我方 player.rs 中从 player response 的 ytcfg.STS 字段取值并传入签名解密旋转算法，需同步此截断逻辑。注意：上游标注为 TODO 临时方案，后续会 revert。
- a51ef56c [ie/youtube] Improve error messages (#17884): youtube/api.rs 或 youtube/player.rs 中的错误响应解析：新增 interstitialViewModel JSON 路径作为 reason/subreason 的补充提取源，并加入去重逻辑。当前我方错误处理仅检查 playabilityStatus 码，未逐字段提取错误文案，故影响极低。
- 5d5b634d [ie/youtube] Add `web_embedded` client fallbacks (#17462): youtube/api.rs + youtube/player.rs — 上游将 `web_embedded` 加入默认认证账号的 client fallback 链（free: web_embedded→tv_downgraded→web；premium 仅调序），并在 'made for kids'/unplayable 分支中新增 `append_client('web_embedded')`。若我方未定义 WEB_EMBEDDED client 配置（client_name/client_version），需先补数据；fallback 顺序与条件分支属逻辑改动。
- 26a646ab [ie/spwn] Add extractor (#13536): 新增 spwn.jp（SPWN）extractor，与 music_demo 现有源（YouTube/Bilibili/Audius）无关，无共享基础设施改动

## 测试

- cargo test: 未全绿（见 .sync/test-output.txt），需人工修复
