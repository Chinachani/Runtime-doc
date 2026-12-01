# QQ 频道 API 扩展与接线契约

核对日期：2026-11-07。这里的 guild/channel 是 QQ **频道/子频道**，不是 QQ 群
`group_openid`，也不是 C2C。模块只提供显式操作，不自动发消息、禁言、授权或变更生产状态。

当前核心契约（`runtime/qq_channel_api.py`）、管理路由（`runtime/qq_channel_routes.py`）
与针对性契约测试已全部就绪。`QQGateway` 已通过 Mixin 继承接入统一运输层，
Worker 静态能力白名单已在沙箱生效，管理路由已统一挂载至 FastAPI。

## 接线

```python
from runtime.qq_channel_api import QQChannelAPI
from runtime.qq_channel_routes import qq_channel_router

# 在现有基类上增加该 Mixin，不替换 QQAPIExtensions 或已有网关实现。
class QQGateway(QQChannelAPI, QQAPIExtensions):
    ...

app.include_router(qq_channel_router(
    get_runtime, current_user, require, _read_request_body_limited,
))
```

只有 `qq_channel_router(...) -> APIRouter` 一个注册入口，没有模块级自动注册。
API 模块还导出 `QQ_CHANNEL_CAPABILITIES: dict[str, str]`（方法→主能力），以及
`QQ_CHANNEL_EXTRA_CAPABILITIES: dict[str, tuple[str, ...]]`。额外能力只有：
`channel_recommend_announce`、`channel_permission_demand` 均另需 `qq.channel.messages`。
调用必须主能力 **AND** 全部额外能力，不可用 OR。
API 模块依赖标准库、Pydantic 和静态定义的 `runtime/qq_capabilities.py`，
不导入 extensions/routes/gateway，因此不会与 extensions 形成循环。
主能力从静态文件重新导出；额外能力从 `QQ_ADDITIONAL_CAPABILITIES` 筛出频道方法后
生成 tuple 映射，不重复维护数据。
`OPERATIONS` 是不可变、有限的 35 项路由清单；每项包含 HTTP 方法、相对路径、
具名 Mixin 方法、所需能力元组及请求模型。可以用于检查 worker 白名单，**不能把
任意 getattr 或任意 HTTP path 暴露给 worker**。私有辅助方法一律不开放。

### 统一运输层

Mixin 仅调用主网关提供的：

```python
async def _qq_extension_request(method: str, path: str, *, json=None, params=None):
    ...  # -> dict | list (acknowledged empty HTTP success is {})
```

- `path` 是已校验 ID 插入后的固定相对路径，例如 `/channels/123/schedules`；
  **不传 `route=`**。ID 只接受 1–256 位 ASCII 字母、数字、下划线、连字符。
- 返回必须保留顶层 list（日程列表），不得统一强制成 dict。
- 已确认的空 HTTP 成功由统一 safe_request 规范为 `{}`；None 一律视为未确认结果，
  不再兼容旧 SDK/adapter 以 None 掩盖超时的行为。
- 运输层应校验 HTTP/QQ 错误码、固定官方域、TLS、超时、响应大小、重定向和生命周期；
  错误只暴露安全诊断字段，不记录 token、消息正文、成员列表或签名 URL。
- 不自动重试写请求。GET 不带 JSON；DELETE 身份组成员按官方契约带 JSON，
  DMS 撤回的 `hidetip` 放 query，值为字符串 `true/false`。
- 无通用任意路径 RPC。授权申请中的 `api_identify.path` 只是权限模板标识，绝不执行；
  提交前会先只读查询该 guild 的权限目录并匹配 method/path。
- 如果运输层有另外的固定路径白名单，需要把本文所列上游路径加入；不要将允许范围扩大
  到所有 `/channels/*` 的未知方法。

### 认证、能力和确认

`get_runtime/current_user` 是已有 FastAPI 依赖；`require(permission, request, service,
user)` 必须继续同时执行 **CSRF + RBAC**。读取调用 `service.permissions.require`。
`read_body_limited(request, limit, label)` 复用已有流式有界读取实现。

新增四个能力（此模块不自动创建角色或授予任何账户/插件）：

| 能力 | 范围 |
|---|---|
| `qq.channel.read` | 频道结构、身份组成员、日程/论坛读取、在线人数、权限目录、消息频率设置 |
| `qq.channel.manage` | 子频道/身份组变更、频道禁言、日程变更 |
| `qq.channel.messages` | 消息读取/修改、创建频道私信及撤回、表态成员、论坛发表/删除 |
| `qq.channel.audio` | 音频播放控制、上下麦 |

推荐公告、发送权限授权链接同时要求 **manage + messages**，因为操作会产生面向用户的内容。
“read”不包含单条消息正文读取。框架管理员拥有本地能力也不等于平台批准调用。

Runtime 已将同名能力注册到 RBAC/插件声明清单，并在 PluginGateway / worker dispatch
对每个具名方法执行对应能力检查；双能力操作要求两项都满足。不要自动启用权限或沿用群管
能力把频道管理放开。本模块只做平台 API 封装，不推断群主/分群负责人跨频道授权。

所有 HTTP 写操作（包括 DELETE、上下麦）都必须 JSON body 含 `"confirm": true`；
不能用字符串 `"true"`、1、query 参数替代。body 上限 128 KiB，读取前先鉴权；确认项
不会转发给 QQ。Mixin 自身不要求 confirm，供**已授权**调用方使用；worker 若需每次
人工确认，应在调用方业务层实现，而不是把后台 HTTP 的 CSRF 伪装成插件权限。

## 方法与路由

下表所有本地路由带前缀 **`/api/qq/channel`**。同名路径参数全部使用关键字传给 Mixin。
有请求模型的方法额外传 `payload: dict`；读取分页方法的参数使用关键字。
空请求模型的写操作也要发送 `{"confirm": true}`。

| 本地方法/相对路径 | Mixin 方法 | payload / query 模型 | 能力 |
|---|---|---|---|
| GET `/guilds/{guild_id}` | `channel_guild_detail` | 无 | read |
| GET `/channels/{channel_id}` | `channel_detail` | 无 | read |
| POST `/guilds/{guild_id}/channels` | `channel_create` | ChannelCreate | manage |
| PATCH `/channels/{channel_id}` | `channel_update` | ChannelUpdate | manage |
| DELETE `/channels/{channel_id}` | `channel_delete` | 无 | manage |
| POST `/guilds/{guild_id}/roles` | `channel_role_create` | RoleChange | manage |
| PATCH `/guilds/{guild_id}/roles/{role_id}` | `channel_role_update` | RoleChange | manage |
| DELETE `/guilds/{guild_id}/roles/{role_id}` | `channel_role_delete` | 无 | manage |
| PUT `/guilds/{guild_id}/members/{user_id}/roles/{role_id}` | `channel_role_member_add` | RoleMemberChange | manage |
| DELETE 同上 | `channel_role_member_remove` | RoleMemberChange | manage |
| GET `/guilds/{guild_id}/roles/{role_id}/members` | `channel_role_members` | RoleMembersQuery | read |
| PATCH `/guilds/{guild_id}/mute` | `channel_mute_all` | GuildMute | manage |
| PATCH `/guilds/{guild_id}/mute-members` | `channel_mute_members` | GuildBatchMute | manage |
| GET `/channels/{channel_id}/messages/{message_id}` | `channel_message_get` | 无 | messages |
| PATCH 同上 | `channel_message_patch` | ChannelMessagePatch | messages |
| POST `/dms` | `channel_dms_create` | DMSCreate | messages |
| DELETE `/dms/{guild_id}/messages/{message_id}` | `channel_dms_recall` | RecallOptions | messages |
| POST `/guilds/{guild_id}/recommend-announces` | `channel_recommend_announce` | RecommendedAnnounce | manage + messages |
| GET `/channels/{channel_id}/messages/{message_id}/reactions/{emoji_type}/{emoji_id}` | `channel_reaction_users` | ReactionQuery | messages |
| GET `/channels/{channel_id}/schedules` | `channel_schedules` | SchedulesQuery | read |
| GET `/channels/{channel_id}/schedules/{schedule_id}` | `channel_schedule_get` | 无 | read |
| POST `/channels/{channel_id}/schedules` | `channel_schedule_create` | ScheduleChange | manage |
| PATCH `/channels/{channel_id}/schedules/{schedule_id}` | `channel_schedule_update` | ScheduleChange | manage |
| DELETE 同上 | `channel_schedule_delete` | 无 | manage |
| GET `/channels/{channel_id}/threads` | `channel_forum_threads` | 无 | read |
| GET `/channels/{channel_id}/threads/{thread_id}` | `channel_forum_thread` | 无 | read |
| PUT `/channels/{channel_id}/threads` | `channel_forum_create` | ForumCreate | messages |
| DELETE `/channels/{channel_id}/threads/{thread_id}` | `channel_forum_delete` | 无 | messages |
| POST `/channels/{channel_id}/audio` | `channel_audio_control` | AudioControl | audio |
| PUT `/channels/{channel_id}/mic` | `channel_mic_on` | 无 | audio |
| DELETE 同上 | `channel_mic_off` | 无 | audio |
| GET `/channels/{channel_id}/online-nums` | `channel_online_nums` | 无 | read |
| GET `/guilds/{guild_id}/api-permission` | `channel_permissions` | 无 | read |
| POST `/guilds/{guild_id}/api-permission/demand` | `channel_permission_demand` | PermissionDemand | manage + messages |
| GET `/guilds/{guild_id}/message-setting` | `channel_message_setting` | 无 | read |

本地路径与上游的特殊映射：`mute-members` → `/guilds/{id}/mute`；
`recommend-announces` → `/guilds/{id}/announces`；`online-nums` → `online_nums`；
`api-permission` → `api_permission`；`message-setting` → `message/setting`；
创建 DMS → `/users/@me/dms`。其他路径与 QQ 公开契约一致。

## 关键字段、资格与结果语义

- [子频道创建](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/guilds_guild_id_channels.post.html)：
  私域机器人且管理员；`sub_type` 不是 `subtype`。type 只接受公开类型
  0/2/4/10005/10006/10007；类别 position 至少 2，普通子频道至少 1；不接受保留值。
  [子频道修改](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/channels_channel_id.patch.html)
  仅允许官方列出的可修改字段；删除成功是空响应，不要求旧 SDK 提到的 Channel 对象。
- [身份组](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/role-group/post_guild_role.html)：
  管理员条件；color 为 uint32，hoist 为整数 0/1（bool 拒绝），至少一个修改字段。
  [成员加组](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/role-group/put_guild_member_role.html)
  和移除 role_id=5 都要求 `channel_id`，转为 `channel: {id: ...}`。
  [角色成员查询](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/role/member/get_role_members.html)
  是私域资格，limit 1–400，保留 QQ 的 `next`；不能用短页推断结束。
- [全员禁言](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/speak/patch_guild_mute.html)：
  管理员条件，timestamp/seconds 为字符串，0 表示解除；本地要求两者恰选一个。
  不套用 QQ 群的 30 天规则。
  [批量禁言](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/speak/patch_guild_mute_multi_member.html)
  返回成功 `user_ids`，扩展输出 `outcome=partial/success`、`unsuccessful_user_ids`；
  只报告 QQ 确认的成功成员。单批最多 100 是 **Runtime 保守上限**，不是官网最大值。
- **消息 GET/PATCH 文档边界**：当前官网导航没有可读取的独立 GET/PATCH 说明页；
  猜测的 autogen 地址重定向到接入首页，不能拿首页冒充证据。实现依据安装的官方
  [botpy SDK](https://github.com/tencent-connect/botpy/blob/master/botpy/api.py)
  `get_message` / `patch_guild_message` 的固定接口；PATCH 仅提供 markdown 和注册键盘模板，
  可携带互斥 msg_id/event_id，不支持任意修改别人消息，也没有添加任意 JSON 字段。
  [Markdown 字段模型](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/template/model.html)
  的内容/模板互斥规则继续校验。修改需要平台额外批准；真实资格与响应须集成后联调。
  未在该频道模型确认的 `custom_template_id` 被明确拒绝；不因群聊同名字段存在就迁入频道。
  自定义键盘行当前未开放（只支持已注册 keyboard.id），不假称完整键盘编辑器已实现。
- [频道私信](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/message/dms.html)：
  创建需共同频道，返回独立 DMS guild/channel；撤回仅机器人自己发送的消息，私域条件。
  不得拿原公共 guild_id 或 C2C openid 当成该 DMS guild_id。
- [推荐公告](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/content/announces/post_guild_announces.html)：
  最多 3 个公开可见子频道，announces_type 为 0/1；会与已有全局消息公告相互覆盖，UI 必须
  明示该影响再确认。不重新接入已废弃的子频道公告接口；删除可用既有全局公告删除链路。
- [表态成员](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/message/trans/emoji.html)：
  emoji_type 为 1/2；首屏 limit 默认20、最大50，后续只传 cookie，不重复传 limit。
  保留 `users/cookie/is_end`，不要用空 users 自行推断分页结束。
- [日程](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/content/schedule/post_schedule.html)：
  管理员条件；列表返回 **list**，since 是 query 中的毫秒整数；写请求包在 `schedule` 中，
  起止时间是毫秒字符串，`remind_type` 是 `"0"`–`"5"`，不是 SDK 的 reminder_id/0–7。
  本地修改模型要求完整日程字段，不提供缺字段的任意 PATCH。官网每管理员每天10次、
  每频道每天100次创建约束仍由平台执行，本地不能绕过。
- [论坛发表](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/content/forum/put_thread.html)：
  私域资格；**PUT**，format 1/2/3/4；返回 task_id/create_time，仅标 `outcome=accepted`，
  不是帖子已发表。列表保留 is_finish，不发明未公开的 cursor；没有公开 update，
  所谓 CRUD 在此严格实现为 list/detail/create/delete，不造 PATCH。
- [音频控制](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/content/audio/audio_control.html)：
  仅平台音频资质机器人；status 0 开始需 audio_url，可带 text；1暂停/2恢复/3停止必须省略
  URL/text。Runtime 仅接受无账户密码的 HTTPS URL；由 QQ 获取音频，本地不会抓取此 URL。
  上下麦使用 PUT/DELETE `/channels/{id}/mic`；不接未公开 `get_voice_members`。
- [在线人数](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/role/get_online_nums.html)：
  音视频/直播子频道适用，非任意文字频道全量在线成员查询。
- [频道权限目录](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/api_permissions/get_guild_api_permission.html)
  与[发送授权链接](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/api_permissions/post_api_permission_demand.html)：
  后者真实发送内容，默认每 guild 每天3次。先匹配该 guild 目录再发送；不自动提交授权，
  无法用于解决 QQ 群的白名单/管理员权限问题。
- [消息频率设置](https://bot.q.qq.com/wiki/develop/api-v2/server-inter/channel/speak/setting/message_setting.html)：
  只读；保留 channel_ids/channel_push_max_num；对文档类型不一致的两个 disable 标志仅兼容
  bool 与字面字符串 true/false，不用 `bool("false")`。不发明 setter。

其他字符串长度、名单数量、内容大小约束属于本地保护上限；以各模型/OpenAPI为准。
请求禁止未知字段、路径注入、重复 query、数字枚举的 bool 值；实际 QQ 限额可以更严格。

### 响应与异常

- 对公开返回所需字段校验形状，保留扩展字段；日程列表保持数组。
- 官方明确的空成功端点只接受运输层规范化后的 `{}`，标准化为 `{"outcome":"success"}`；
  None/[] 都不能表示已完成。
- 关键返回 ID（含 DMS guild/channel、论坛 task）必须非空且非纯空白。已知请求目标的
  ID 必须一致；可选 guild/channel 来源字段若出现也必须匹配。DMS 新建会话的 guild_id
  与公共 source_guild_id 本来不同，不作错误比较；新建 ID 无法预知时只校验有效非空。
- 写操作响应形状异常抛 `QQChannelResponseError(outcome="unknown")`，读异常为
  invalid_response；不把 None、空列表或错误对象当成任意对象接口的成功。
- HTTP 调用20秒超时；异常使用现有 qq_error_hint 安全映射。写异常提示“结果未确认，
  先查询实际状态”，不会自动重试；成功/partial/accepted/unknown 审计仅记录操作名与状态。
  审计落盘失败只记安全告警，不把已执行的操作报告成失败以诱发重试。
- 资格由 QQ 官方最终执行，不能在本地确认框或重新登录中“授予”。没有现场账号权限或
  真实发送证据时，不声称全接口可用。

## 针对性验证与联调边界

```bash
./.venv/bin/python -m pytest -q tests/test_qq_channel_api.py
./.venv/bin/ruff check runtime/qq_channel_api.py runtime/qq_channel_routes.py tests/test_qq_channel_api.py
./.venv/bin/python -m compileall -q runtime/qq_channel_api.py runtime/qq_channel_routes.py tests/test_qq_channel_api.py
```

Mock 测试逐一覆盖35个方法的路径、verb、body/query、返回形状，以及35条路由的
能力拒绝、CSRF、严格 confirm、成功调用和审计；另含 ID 注入、错误枚举/上限、
未知写结果、部分禁言、异步论坛、权限目录不匹配、查询参数解析和 OpenAPI 完整性。
**真实性与界面边界声明**：
1. Mock 契约测试通过不等于真实平台资格已批准。频道私域与管理权限须由开发者向官方开通，并由真人管理员在真实频道中联调验证。
2. 当前管理台前端仅覆盖已规划的频道概况与配置切片，不声称所有 35 项端点的 UI 操作均已就绪。
