# Upstream sync report

- upstream:  (5d6b8c8cd19785c3086ae3a9ec618c45e25eb3bc)
- commits analyzed: 211
- T1 纯数据: 7 | T2 逻辑: 8 | T3 新来源: 1 | T4 无关: 195

## 需人工确认

- 1cc573c4 [ie/youtube] Try to get muxed m3u8 formats for livestreams (#18251): youtube/player.rs + youtube/api.rs: (1) 直播视频检测逻辑——若 prs 中任一条 streamingData 含 isLive/isLiveNow，未认证时追加 android client、已认证且有 JSC 时追加 mweb client 以获取 muxed m3u8 流；(2) web_embedded 回退门槛收紧——仅当 JSC 可用且 REQUIRE_AUTH 未设置时才追加；(3) excluded_clients 集合使 `append_client` 尊重 `-` 前缀排除
- 4a30f99a [ie/youtube] Fix `player_js_variant` extractor-arg (#18247): youtube/api.rs (INNERTUBE_CLIENTS: tv_samsung/tv_downgraded/visionos 的 FORCE_STS_V8→FORCE_STS_SUFFIX='001'); youtube/player.rs (player JS variant 选择逻辑从单字符串重构为 per-STS-suffix 字典 + 覆盖 map; 新增 house_es6 变体; _construct_player_url 增加 video_id 参数用于 STS 后缀推断); youtube/types.rs (可能涉及 variant 枚举/常量)
- 129be085 [ie/youtube] Rework player JS handling (#18135): youtube/api.rs + youtube/player.rs: (1) _DEFAULT_CLIENTS 新增 web; (2) player_url 单值改为 player_url_map (per-client dict), 挑战求解改为按 player_url 分组; (3) 新增 STS_V5/STS_V8 双变体表, 默认变体改为 'recommended' 智能匹配; (4) STS 正则 [0-9]{5}→[0-9]{5,8}; (5) 移除 iframe_api 回退下载; (6) tv_downgraded/tv_samsung 特殊处理 (只用 ytcfg 取 player_url, 丢弃其余). 我方 api.rs 的 INNERTUBE_CLIENTS 默认列表、player.rs 的签名/n-challenge 求解路径均需适配
- 29fd6035 [ie/youtube] Add another `web_embedded` fallback (#18188): youtube/player.rs 或 youtube/api.rs 中的 client fallback 逻辑：新增 `_is_gated_community` 检测（playabilityStatus.status==LOGIN_REQUIRED 且 reason=="Please sign in"），满足时无条件追加 web_embedded client；同时将 ios_producer 的追加从 `if not authenticated` 条件中解耦为无条件追加。若我方 Rust 实现有类似的 multi-client fallback 分支，需同步此新路径。
- cb97503d [ie] Consider byte ranges when deduplicating formats (#17923): yt_dlp/extractor/common.py _remove_duplicate_formats：fragment 去重 key 从纯 URL frozenset 改为 (url, byte_range) 元组集合。若我方 youtube/player.rs 或 types.rs 中存在对 fragment 列表的去重逻辑（例如按 fragment URL 判重），则可能误删 byte_range 不同的合法 format 条目。
- b2e6bb0d [ie/youtube] Apply temporary STS workaround (#18126): youtube/player.rs 或 youtube/types.rs 中解析 innertube player 响应里的 ytcfg.STS（signature timestamp）用于流 URL 签名解密；上游临时截断 STS 前 5 位以规避部分非 tcl variant 的 >5 位 STS 兼容问题
- ee255912 [ie/youtube] Fix `web_embedded` client policies and deprioritize (#18051): 两处改动：(1) _base.py 给 web_safari 客户端补上 **WEB_PO_TOKEN_POLICIES，意味着 web_safari 也需走 PO token 策略；(2) _video.py 将 _DEFAULT_AUTHED_CLIENTS 从 (web_embedded, tv_samsung, web) 改为 (tv_samsung, web_embedded, web)，即登录态下 web_embedded 优先级从第一降为第二。我方 youtube/api.rs 中若有对应客户端 fallback 链或 PO token 策略判断，需同步调整顺序；web_safari 的 PO 策略若尚未实现则可后续补充。
- 5d5b634d [ie/youtube] Add `web_embedded` client fallbacks (#17462): 上游修改了 _video.py 中客户端回退链：(1) _DEFAULT_AUTHED_CLIENTS 新增 web_embedded 为首位 (2) _DEFAULT_PREMIUM_CLIENTS 将 web_creator 提到首位 (3) made-for-kids 无 JS 场景在 tv_downgraded 前插入 web_embedded。我方 youtube/api.rs 使用固定 WEB_REMIX/ANDROID_VR 客户端，未实现 yt-dlp 式多级回退链，故实际影响极低。
- 26a646ab [ie/spwn] Add extractor (#13536): 无。spwn.jp 是日本 VTuber 付费直播/粉丝俱乐部平台（SPWN / SPWN Crew），我方 extractor 仅覆盖 YouTube、Bilibili、Audius，不涉及该站点。

## 测试

- cargo test: 未全绿（见 .sync/test-output.txt），需人工修复
