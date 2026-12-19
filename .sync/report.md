# Upstream sync report

- upstream:  (5d6b8c8cd19785c3086ae3a9ec618c45e25eb3bc)
- commits analyzed: 211
- T1 纯数据: 8 | T2 逻辑: 11 | T3 新来源: 1 | T4 无关: 191

## 需人工确认

- 1cc573c4 [ie/youtube] Try to get muxed m3u8 formats for livestreams (#18251): youtube/player.rs + youtube/api.rs: 上游在 live 视频检测后追加 android/mweb client 以获取 muxed m3u8；我方 player.rs(166行) 无多 client 轮换机制，且无 mweb 常量定义。gated-community 分支新增 REQUIRE_AUTH 与 JSC 条件也与我方无关（我方无 JSC 运行时）。
- 4a30f99a [ie/youtube] Fix `player_js_variant` extractor-arg (#18247): youtube/api.rs 中 tv/tv_downgraded/tv_samsung 客户端若存在 FORCE_STS_V8 布尔字段需更名为 FORCE_STS_SUFFIX 并改为 '001' 字符串值；youtube/player.rs 中若硬编码了默认 variant 选择逻辑（旧 _DEFAULT_PLAYER_JS_VARIANT_STS_V5='tv' / V8='tcl' 二选一），上游重构为按 STS 后缀查表 _DEFAULT_PLAYER_JS_VARIANT_BY_STS_SUFFIX{''→'tv','001'→'tcl'} 并新增 _DEFAULT_PLAYER_JS_VARIANT_OVERRIDES=('75013312.001>tv_tcl')，我方若未实现 extractor-arg 解析则仅需同步默认 variant 映射表即可，override 解析逻辑可跳过
- 7d45d628 [ie/youtube] Fix webpage client extraction (#18196): youtube/player.rs: _extract_player_info 新增空值守卫（player_url 为空时直接报错而非继续匹配）；_load_player 循环中 player_url 提取改为双源（client ytcfg + webpage ytcfg），且 require_js_player=false 时跳过 player_url 赋值；tv_downgraded/tv_samsung 提取完 player_url 后丢弃 ytcfg。我方使用固定 client（WEB_REMIX / ANDROID_VR），多 client 迭代重构影响有限，但空值守卫和双源 ytcfg 提取路径值得对照。
- 129be085 [ie/youtube] Rework player JS handling (#18135): youtube/api.rs: _DEFAULT_CLIENTS 新增 'web'、tv_downgraded/tv_samsung 客户端 URL 映射；youtube/player.rs: ① STS 正则从 [0-9]{5} 扩至 [0-9]{5,8}（支持 8 位 STS）；② player_url 从单值改为 per-client dict (player_url_map)；③ 变体表拆分为 STS_V5/STS_V8 两张表并新增 tcl 系列条目，默认值从 'tv' 改为 'recommended'（智能替换逻辑）；④ 移除 iframe_api 回退下载路径；⑤ tv_downgraded 客户端强制使用 tcl 变体且丢弃 ytcfg。n/sig 挑战求解改为按 player_url 分组（defaultdict(set)）。
- 29fd6035 [ie/youtube] Add another `web_embedded` fallback (#18188): youtube/player.rs + youtube/api.rs：新增 _is_gated_community 判定（playabilityStatus.status==LOGIN_REQUIRED && reason=='Please sign in'），并在该条件下追加 web_embedded 客户端；同时把 made-for-kids 场景下 ios_producer 从'未认证才追加'改为'无条件追加'。属于客户端 fallback 决策链的逻辑变更。
- 6859de80 [ie/youtube] Temporarily remove `web` from default clients (#18131): youtube/api.rs 与 youtube/player.rs 中默认 client 回退链：上游将 `_DEFAULT_CLIENTS` 从 (tv_samsung, visionos, web) 改为 (tv_samsung, visionos)，临时移除 web client。music_demo 若在 player.rs 的流提取中维护了类似的 client 列表（如 WEB_REMIX 作为默认之一），需同步移除以规避 YouTube 当前对 web client 的封禁。
- b2e6bb0d [ie/youtube] Apply temporary STS workaround (#18126): YouTube 播放器响应中 STS（Signature Timestamp）提取逻辑变更：从完整整数改为截断前 5 位（临时 workaround）。若我方 youtube/api.rs 或 youtube/player.rs 在解析 player response 的 ytcfg.STS 字段后用于签名解密/变体筛选，则需同步此截断。
- 6ccd9773 Release 2026.10.21: YouTube: 新增 tv_samsung client 并设为默认 client；web_embedded 改用 Safari UA；initial data 提取逻辑修复。影响 src-tauri/src/extractors/youtube/api.rs（client 配置、默认 client 选择）及 youtube/player.rs（UA、initial data 解析）。
- a51ef56c [ie/youtube] Improve error messages (#17884): 新增 playabilityStatus 解析路径 errorScreen.playerInterstitialRenderer.content.interstitialViewModel，作为 reason/subreason 的 fallback；同时避免 subreason 与 reason 相同时重复拼接。影响我方 youtube/player.rs 或 youtube/api.rs 中对 playabilityStatus 错误信息的提取逻辑（若存在）。
- 12ac9aca [ie/youtube] Fix initial data extraction (#17703): YouTube 页面中 ytInitialData 的提取路径变更：新增备选正则匹配 <script id="yt-initial-data"> 标签优先取数，再回退到旧的 window["ytInitialData"]= 模式。影响我方 src-tauri/src/youtube/player.rs（或 api.rs）中解析 YouTube 网页获取 ytInitialData 的正则/字符串查找逻辑。
- 89734124 [ie/youtube] Set `tv_samsung` as a default client (#17805): youtube/api.rs & youtube/player.rs: 上游将默认客户端列表从 (visionos, web) 改为 (tv_samsung, visionos, web)，authed/premium 列表用 tv_samsung 替换 tv_downgraded，'made for kids' 分支移除 tv_downgraded。我方若采用多客户端 fallback 策略需同步调整客户端优先级；若仅使用固定客户端（WEB_REMIX/ANDROID_VR）则影响有限。
- 26a646ab [ie/spwn] Add extractor (#13536): 新增 SPWN（日本 VTuber 流媒体平台 spwn.jp）提取器，含 SPWNIE 和 SPWNCrewIE 两个类。music_demo 当前仅支持 YouTube/Bilibili/Audius，不涉及 SPWN。

## 测试

- cargo test: 未全绿（见 .sync/test-output.txt），需人工修复
