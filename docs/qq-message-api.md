# QQ 消息补充接口与远端面板操作

核对日期：2026-11-07。本文档说明 QQ 消息补充原语（撤回、输入状态、互动召回、小文件上传）与远端面板管理的设计与调用契约。
当前 `QQGateway` 已通过 `QQMessageAPI` Mixin 继承实现接线，管理端点已挂载至 `/api/qq/`，Worker 安全守卫（如撤回历史检查）已全面启用。
源码实现不代表已部署或真实 QQ 平台联调通过。

## 接线与权限（不可跳过）

1. `QQGateway` 继承 `QQMessageAPI`，保留公共 `_qq_extension_request()` 与
   `_send_extended_message()` 的 TLS、限流、场景开关和结果未知契约。
2. 使用 `app.include_router(qq_message_router(get_runtime, current_user, require,
   read_body_limited))` 挂载固定端点；`require` 必须执行 RBAC 与写请求 CSRF。
3. 从无运输层依赖的 `runtime/qq_capabilities.py` 导入 `QQ_MESSAGE_CAPABILITIES`
   合并到门面与父进程 worker 白名单（`qq_message_api` 也为兼容重新导出）；将
   `QQ_MESSAGE_EXPLICIT_CAPABILITIES` 合并到禁止旧授权自动迁移的集合。
   **不能只照表放行：`send_wakeup`、`send_input_notify` 和 `upload_small_file`
   仍须检查 `chat.send`；本模块不授予任何后台角色或 worker 能力。**
4. **worker `recall_message` 必须调用 `await assert_own_recall(runtime, scene,
   conversation_id, message_id)`**：当前 AppID、scene、
   conversation_id、官方 message_id 完全匹配；仅当前机器人发送的已记录消息，
   时间戳可信且距现在不超过 120 秒，状态尚未撤回。缺失历史、时间未知、换 AppID、
   过期均拒绝。helper 无内部锁、不改状态，调用方在 `chat.recall_lock` 内校验、
   调用并标记撤回；不能因为 web 已查过就漏掉 worker 守卫。
   Mixin 成功统一返回 `{"ok": true}`。不得把裸 Mixin 方法直接挂入 RPC。
   群普通成员消息撤回通过群管/聊天历史业务守卫，另校验操作者权限与目标角色。
   HTTP 工厂故意不新增 ID-only 撤回接口，避免绕过既有 `/api/chat/actions` 撤回入口的历史与身份检查。
5. 面板 `apply/adopt/save/delete` 路径要共用 `gateway._remote_panel_lock()`。
   新增远端 delete/target 方法已内部加锁，外层不要再持同一非重入锁调用它们。
   官方无条件写入版本参数，查询后至写入间的外部并发修改仍有平台 TOCTOU 限制；
   本模块不宣称提供远端原子 CAS。
6. `msg_type=6` 的输入状态不记聊天消息、不强制要求返回普通消息 `id`。
   官方 Node SDK 此操作只读取可选 `ext_info.ref_idx`，公共发送函数须允许 `{}`。
   普通文本互动召回仍必须核对发送回执，并保存官方 ID/ref_idx。

| 方法 | worker 能力 | 说明 |
| --- | --- | --- |
| `recall_message(scene, conversation_id, message_id)` | `qq.messages.recall` + 业务历史守卫 | group/c2c，官方两分钟限制；普通成功返回 `{"ok": true}`，仅群聊可能额外返回 `recall_status` |
| `send_input_notify(conversation_id, input_second=10, **options)` | `chat.send` | 只支持 C2C；1–60 秒；必须有 msg_id 或 event_id，互斥 |
| `send_wakeup(conversation_id, content, **options)` | `qq.c2c.wakeup` + `chat.send` | 只支持 C2C 文本；is_wakeup=true，不允许 msg_id/event_id |
| `upload_small_file(conversation_id, scene, file_type, file_name, file_data_base64)` | `qq.media.upload` + `chat.send` | 群/单聊独立；不直接发送消息；不返回 raw_url |
| `delete_remote_panel(panel_id, remote_snapshot)` | `qq.panels.manage` | panel_id 是已认领的本地草稿 ID；保留草稿 |
| `update_remote_panel_targets(panel_id, op, *, remote_snapshot, user_openids=None, group_openids=None)` | `qq.panels.manage` | 指定对象群/单聊面板；add/del，每次单类 1–20 个、不重复 |

互动召回不绕过 QQ 配额：官网按当天、1–3 天、3–7 天、7–30 天分周期，合计四个周期，
每周期限一条。Runtime 仍使用现有本地发送限流，最终周期资格/配额由 QQ 校验。
超时、限额和权限拒绝后不自动改成主动发送、不自动重试或群发。

小文件以**解码后 1–5,000,000 字节**作为保守上限，超过仍走已有分片上传。
仅接受规范原始 Base64，不接受 data URI、本地路径、远端 URL 或混合来源。

既有 `upload_media_file` 对已通过本地文件路径校验的群聊/单聊小图可由 Runtime 自动选择同一官方直传协议；不会把自由指定的 Base64 直传 RPC 授予仅持有 `chat.send` 的插件。自动选择仅适用于不超过 5,000,000 字节、文件名与图片签名相符的 PNG/JPEG/GIF/WebP，且始终设置 `srv_send_msg=false`；非图片、过限和关闭 `qq.media.small_image_upload` 的实例保持分片。
始终携带 file_name、file_type、srv_send_msg=false；返回仅 file_info/ttl/可选 file_uuid。
ttl=0 合法。文件类型/账号资质仍由 QQ 校验，不把群语音格式支持推广到 C2C。

## 后台端点

所有写请求必须 `confirm: true`（严格布尔值），认证后读取有界请求体，
Cookie 请求保留 CSRF。接口与 schema 可见于 OpenAPI。

| 路径 | 方法 | 权限 / 参数 |
| --- | --- | --- |
| `/api/qq/messages/input-notify` | POST | chat.send；conversation_id/input_second/msg_id 或 event_id |
| `/api/qq/messages/wakeup` | POST | chat.send + qq.c2c.wakeup；conversation_id/content |
| `/api/qq/media/small-file` | POST | chat.send + qq.media.upload；SmallFileUpload 字段 |
| `/api/qq/panels/{local_id}/remote` | DELETE | qq.config.manage + qq.panels.manage；remote_snapshot |
| `/api/qq/panels/{local_id}/remote/target` | PUT | 同上；remote_snapshot/op/单类 openids |

面板操作不接受客户端替换 remote_id，必须与本地保存的 remote_snapshot 及远端 GET
完整快照一致；缺失认领、不同 ID、陈旧快照返回409，不写远端。
targets 只允许 `target_type=specific` 的 c2c/group，更新后再 GET 核对目标结果，
再保存新 snapshot；保留本地内容草稿，目标草稿如有旧值须用户主动同步，不能默默覆盖编辑。
远端删除仅解除本地远端映射，不删除本地卡片草稿或用户数据。

操作记录 requested/success/conflict/invalid/rate_limited/unknown 审计，不记录内容、
目标列表、Base64、预签名地址或响应正文。403/422/409/429/502/503 保留明确错误；
写入后的核验或本地保存失败属于结果未知，先查询，不盲目重复写入。
本轮正在针对远端面板管理扩充管理台交互，在端到端验证通过前，不提前宣称所有操作页已完成或通过最终视觉验收。

## 官方依据与编码确认

- [C2C 消息、输入状态、互动召回](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_users_user_openid_messages.post.html)。
- [群撤回](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_groups_group_openid_messages_message_id.delete.html) / [单聊撤回](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_users_user_openid_messages_message_id.delete.html)：两分钟与操作者限制，成功无响应体。
- [面板删除](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_panels_panel_id.delete.html) / [关联对象修改](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_panels_panel_id_target.put.html) / [详情快照](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_panels_panel_id.get.html)。
- [群文件上传](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_groups_group_openid_files.post.html) / [C2C 文件上传](https://bot.q.qq.com/wiki/develop/api-v2/autogen/api/v2_users_user_openid_files.post.html)：仅描述 string 二进制和5M，单看页面不能推定 Base64。
- **Primary SDK 证据**：腾讯官方组织 `tencent-connect` 下的 [qqbot-nodejs media.ts 固定提交源码](https://github.com/tencent-connect/qqbot-nodejs/blob/ca55d9c395b582b7fcfad0ec27209c35dd04e0b3/src/protocol/api/media.ts)，不是第三方教程或推测。已实际读取 `MediaApi.uploadMedia`：Buffer/localPath 转为 `toString("base64")`，其结果赋给 `body.file_data`，随后由客户端 POST 到场景对应的 files 路径。这是采用 Base64 的直接一手实现依据；官网文字本身仍不明确，不宣称官网已有同样的编码定义，也未照搬 SDK 自动重试策略或更大限额。

本地 mock 契约测试不代表真实发送、撤回、直传或客户端输入状态已通过。
未对真实 QQ 用户写入、处分、发送或修改面板。
