# qqbot_expand API 参考

按签名逐项列出对外接口。上手教程见 [使用教程](usage-guide.md)，
平台规则见 [QQ 平台能力与限制对照](qq-platform-notes.md)。

约定：

- 所有 Service 通过 `service_api.get_service("qqbot_expand:service:<name>")` 获取
- 所有异步方法**不抛异常**，错误经白名单脱敏后放进返回值的 `error` 字段
- `src/` 下的纯函数**会抛 `ValueError`**，由调用方或 Service 捕获

---

## Service: `qqbot_expand:service:qqbot_user_info`

```python
service = service_api.get_service("qqbot_expand:service:qqbot_user_info")
result = await service.get_user_info(user_openid)
```

专用只读 `GET /v2/users/{user_openid}/info`，依据 2026-11-17 重新抓取、语义更新至 2026-11-16 的本地官方归档实现，不代表本轮已联网验证官网最新状态，也不是 raw API 的别名。参数必须是当前 Bot 的非空用户 OpenID；拒绝路径分隔符、控制字符、空白及模糊编码，不接受 `member_openid` 或 union 标识作为替代路由，也不凭字符串推断跨场景身份。

返回兼容 `success/data/error`，额外提供稳定 `error_type`（成功为 `None`）：

```python
{
    "success": True,
    "data": {
        "username": "示例昵称😊", "avatar": "https://avatar.example/image",
        "allow_proactive_msg": False,
        # "union_openid": "..."  # 仅平台返回时存在
    },
    "error": None,
    "error_type": None,
}
```

`username`、`avatar`、`allow_proactive_msg` 必须存在且类型正确；可选 `union_openid` 必须是字符串。任何查询失败、字段缺失或畸形响应都返回 `success=False, data=None`，绝不以 `allow_proactive_msg=False` 伪装未知结果。该偏好为 `True` 也不授予自动发信许可。头像只作元数据，不下载；union 只作关联元数据，不路由、不自动合并用户。服务不长期缓存个人信息。

| `error_type` | 含义 |
| --- | --- |
| `invalid_user_openid` | 参数校验失败，未请求 |
| `adapter_not_ready` / `client_not_ready` | 公共 Adapter 或共享客户端不可用 |
| `no_friend_relationship` | 官方 `40184001`，无好友关系 |
| `authentication_failed` | HTTP 401、认证业务码或无效认证数据 |
| `rate_limited` / `server_error` | HTTP 429 / 5xx |
| `timeout` / `network_error` / `request_failed` | 超时、网络故障或其他安全泛化失败 |
| `http_error` / `api_error` / `invalid_response` | 其他 HTTP、业务错误或畸形响应 |

限流器由插件实例持有，在同一事件循环内为所有新建 Service 共享滚动一秒 10 次额度；Service 重建及同实例客户端重载均不重置额度。不同插件实例隔离。每个查询最多一次物理 HTTP 尝试，不自动重试、不跟随重定向；取消等待不占新额度，调用方取消直接传播。复用 Adapter 的公开认证和 Expand 共享客户端，不另建 TokenManager/Gateway。示例见 `examples/user_info.py`。

依赖日志保护由插件创建的 `SharedHTTPClient` 持有：用户查询请求期按当前任务脱敏，HPACK 动态表敏感值淘汰由客户端、在途请求与尚未关闭的流式响应共同持有租约。客户端关闭重试返回不代表所有已分配请求结束，故不能提前移除它们的保护。租约不保存 openid/token，不改日志级别、请求值或连接池；正常请求和响应释放后回到原日志状态。手动注入裸 `httpx.AsyncClient` 绕过该生产生命周期，不承诺延迟淘汰保护；底层连接关闭失败也不能仅凭 `is_closed` 声称全部物理资源已释放。

## Service: `qqbot_expand:service:qqbot_message`

发送 `qqbot_adapter` 未覆盖的消息类型。

### 公共参数

以下参数在多数方法中出现，语义一致：

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `target_type` | `str` | 必填 | `"user"`（C2C 单聊）或 `"group"`（群聊） |
| `target_id` | `str` | 必填 | 对应的 openid |
| `msg_id` | `str` | `""` | 前置用户消息 ID。**填了即被动回复** |
| `event_id` | `str` | `""` | 前置事件 ID，同样触发被动回复 |
| `msg_seq` | `int \| None` | `None` | 回复序号，取值 1~65536。带 `msg_id` 时缺省为 1 |

### 公共返回

```python
{"success": bool, "message_id": str, "error": str | None}
```

成功时 `message_id` 为 QQ 返回的消息 ID，`error` 为 `None`；失败时 `message_id` 为 `""`。

Markdown 发送方法额外支持 `force_verify_image_resource: bool = False`。只在传入 `True` 时向 **`markdown.force_verify_image_resource`** 下发该字段，不写入请求顶层；此时 QQ 图片资源转存失败会让**整条消息发送失败**。默认关闭时保持 QQ 的旧行为：图片可能被静默丢弃而消息仍发送。

### `send_group_mention_everyone`

```python
async def send_group_mention_everyone(
    group_openid: str, content: str, *, markdown: bool = False,
    confirm: bool = False, msg_id: str = "", event_id: str = "",
    msg_seq: int | None = None,
) -> dict[str, Any]
```

仅供受信业务显式群通知，不新增默认 LLM Tool。必须 `confirm is True`；先经群状态 Service 查询，严格确认 `member_role="admin"`，查询失败、无白名单权限或角色不符均不发送。正文不得含新旧全体标签，入口自动插入唯一 `<qqbot-at-everyone />`；`markdown=True` 使用原生 Markdown，否则为文本。

官方限制为**每群自然日一次**，QQ 平台是额度唯一权威；本地不维护通用权限账本、不缓存管理员角色，也不能证明还剩额度。POST 固定只尝试一次，不自动刷新后重放、不降级为普通消息或私聊；超时、取消或未知结果后应人工核实，不自动重试。返回保留 `message_id/ref_idx`；畸形或无有效发送 ID 的响应不当作成功登记。

普通文本、回复、原生/模板 Markdown、keyboard 与 raw message 发送中央出口遇到新旧全体提及意图会明确失败（包括 `@everyone你好`），不能通过正文隐式授权。底层 `qqbot_raw` 是受信通用 API 通道，不是此受控通知接口；调用方仍须自行满足平台权限。

### `send_tuwen_card`

```python
async def send_tuwen_card(
    target_type: str, target_id: str, title: str, description: str,
    url: str, pic_url: str, *, msg_id: str = "", event_id: str = "",
    msg_seq: int | None = None,
) -> dict[str, Any]
```

发送群聊/C2C 的 `msg_type=8` 图文卡片，`card.type="tuwen"`，不是旧 Ark 模板。
标题 1~50 字符，描述 1~200 字符；跳转和图片 URL 均须为不含 userinfo、控制字符的合法 HTTPS URL，长度不超过 1024 字符。这里按普通字符串长度处理，不复用菜单中文双字符计数，也不会截短内容。

复用现有 `user/group` 目标、`msg_id/event_id` 互斥、`msg_seq` 和近期消息登记。成功返回
`message_id` 与 `ref_idx`，调用错误仍放在 `error`，不会自动降级成 Ark 或普通文本。
该方法是受信 Service，没有默认注册对应 LLM Tool。

---

## Service: `qqbot_expand:service:qqbot_material`

Markdown 图片素材服务；与 `qqbot_chunked_media` 的富媒体 `file_info` 上传协议不同。
需要在现有 `[features]` 中显式设置 `enable_material_service=true`；删除另需
`allow_material_delete=true` 与调用时的 `confirm=True`。两项默认均为 false。

| 方法 | 行为 | 返回 |
| --- | --- | --- |
| `upload_image(file_name, content, content_type)` | 接受内存 bytes，经 prepare → 安全 PUT → complete 上传 | `success/data/error`；成功数据含素材 ID、`qqbot-media://image/v1/` 引用及有效期信息 |
| `list_images(*, cursor="")` | 只查询一页，使用返回的 `next_cursor` 继续 | 白名单图片列表与分页信息 |
| `delete_image(image_id, *, confirm=False)` | 显式删除并释放配额，不自动清理库存 | `success/data/error` |

上传只接受文件名、图片 bytes 和 MIME，不接受本地路径、任意下载地址或调用方预签名 URL。
限制为 10 MiB（10 × 1024 × 1024 bytes），支持 PNG/JPEG/GIF/WebP，文件名扩展名、声明 MIME 和真实格式须一致。另有本地安全预算：最多 1024 帧，累计解码不超过 89,478,485 像素；这不是 QQ 官方新增限制。
服务不向返回值或日志透传预签名 URL、临时 preview_url 或 QQ 凭证；图片引用与当前 Bot 绑定，不能跨 Bot 使用。

对象存储请求独立于 QQ 鉴权，禁用重定向和环境代理继承，并约束受信 COS 目标及实际连接地址。
prepare/complete 显式禁用重试，由一次性控制面路径复用 Adapter token，不进入其内部可重试的 POST 出口；HTTP 401 也不自动刷新后重放。上传或完成结果未知时保守报错，不重新创建或自动补偿删除。
没有新增默认 LLM Tool、后台缓存、自动过期刷新或自动删除。客户端和并发限制由插件实例持有，取消传播并在卸载时释放网络资源。
图片解码经框架 CPU 池调度固定的隔离 Python worker，按插件实际文件位置加载纯校验模块，避免动态模块名不能被 spawn 导入。图片通过 stdin 传递，不写临时文件、不使用 shell/eval、不修改全局导入路径。worker 最长运行15秒；外层操作仍有总时限。调用取消后不会继续发 QQ 请求，已开始的纯计算可在框架执行器中有界收尾，不能声称取消瞬间强杀所有计算。

---

## Service: `qqbot_expand:service:qqbot_group_admin`

供受信插件调用的群管理 API；机器人必须是目标群管理员。所有方法返回桥接统一结构：

```python
{"success": bool, "data": dict | None, "error": str | None}
```

| 方法 | HTTP | 说明 |
|---|---|---|
| `list_join_approval_strategies(cursor="", limit=20)` | GET | 分页查询当前生效策略列表，60 QPM，`limit` 为 1–50 |
| `create_join_approval_strategy(...)` | POST | `group_openids` / `group_ids` 二选一，最多 100 个群 |
| `update_join_approval_strategy(...)` | PATCH | 启停、失效时间、备注或关联群增删 |
| `delete_join_approval_strategy(strategy_id)` | DELETE | 删除策略 |
| `execute_join_approval_strategy(strategy_id)` | POST | 异步触发策略 |
| `update_strategy_whitelist_users(...)` | POST | `add/del` 白名单号码，单次 1–10000 个 |
| `list_join_requests(group_openid, cursor="", limit=20)` | GET | 查询待审批申请，30 QPM，`limit` 为 1–50 |
| `approve_join_request(group_openid, member_openid, op, ...)` | POST | `op` 只能为 `approve` 或 `decline` |
| `get_restrict_chat_setting(group_openid)` | GET | 查询群成员禁言状态 |
| `set_member_mute_states(group_openid, members)` | POST | 批量设置成员禁言，单次 1–20 项，`op` 为 `add/update/del` |

`qq_review_group_join_request` 和 `qq_set_group_member_mute` 是受控 LLM Tool：默认不注册，只能操作触发消息所在、且位于 `group_admin_allowed_group_openids` 白名单的 QQ 群。策略管理没有 LLM Tool。

---

## Service: `qqbot_expand:service:qqbot_group_members`

群成员与黑名单管理 API。相关 QQ 端点目前处于平台"内邀接入"阶段：机器人未获白名单权限时
QQ 返回错误码 11253，本插件按普通 API 权限错误脱敏透传，需向平台运营申请。

| 方法 | HTTP | 说明 |
|---|---|---|
| `list_members(group_openid, cursor="")` | GET | 分页查询群成员列表，每页最多 30 条，60 QPM；返回 `members[]`（`member_openid`/`username`/`member_role` member-owner-admin/`bot`/`joined_at`/`union_openid`）与 `next_cursor` |
| `get_member(group_openid, member_openid)` | GET | 查询单个成员详情，30 QPM |
| `list_blacklist(group_openid, cursor="", limit=20)` | GET | 分页查询群黑名单，`limit` 为 1–100，30 QPM |
| `update_blacklist(group_openid, op, member_openids)` | POST | `op` 为 `add/del`，单次最多 20 人，60 QPM；`add` 要求目标已不在群中 |
| `batch_remove_members(group_openid, member_openids)` | POST | 仅移除成员，单次最多 20 人，30 QPM；只下发 `member_openids`，不自动拉黑 |

Service 由 `features.enable_group_members_service` 控制（默认 false）。

`qq_query_group_members`（只读）、`qq_manage_group_blacklist`（需 `confirm=true`）、
`qq_batch_remove_group_members`（需 `confirm=true`）是受控 LLM Tool：默认不注册，需同时开启
`features.enable_group_members_tools`，且当前群必须位于 `group_members_allowed_group_openids`
白名单（空白名单拒绝全部群）。

---

### `send_keyboard`

```python
async def send_keyboard(
    target_type: str,
    target_id: str,
    rows: list[list[dict[str, Any]]],
    content: str = "",
    *,
    custom_template_id: str = "",
    params: list[dict[str, Any]] | None = None,
    msg_id: str = "",
    event_id: str = "",
    msg_seq: int | None = None,
    force_verify_image_resource: bool = False,
) -> dict[str, Any]
```

发送带按钮菜单的消息（`msg_type=2`）。

| 参数 | 说明 |
|---|---|
| `rows` | 二维按钮列表，用 `build_button()` 构造。最多 5 行 × 5 列 |
| `content` | 原生 Markdown 正文 |
| `custom_template_id` | 已报备的 Markdown 模板 ID |
| `params` | 模板参数，`[{"key": "title", "values": ["..."]}]` |

**`content` 与 `custom_template_id` 必须提供且只能提供其一** —— QQ 不接受无正文的
纯按钮消息，两者同时给会抛 `ValueError`（已被捕获，转为 `error` 返回）。

---

### `send_ark`

```python
async def send_ark(
    target_type: str,
    target_id: str,
    template_id: int,
    kv: list[dict[str, Any]],
    *,
    msg_id: str = "",
    event_id: str = "",
    msg_seq: int | None = None,
    force_verify_image_resource: bool = False,
) -> dict[str, Any]
```

发送 ark 卡片（`msg_type=3`）。

| 参数 | 说明 |
|---|---|
| `template_id` | 模板 ID。默认开放：23 链接+列表、24 文本+缩略图、37 大图 |
| `kv` | 模板变量，`[{"key": "#DESC#", "value": "..."}]`；数组型用 `{"key": "#LIST#", "obj": [...]}` |

> 主动 ark 默认可用；**被动 ark**（带 `msg_id`/`event_id`）需向平台运营申请权限。

---

### `send_reply`

```python
async def send_reply(
    target_type: str,
    target_id: str,
    content: str,
    reference_message_id: str,
    *,
    ignore_get_message_error: bool = False,
    msg_id: str = "",
    event_id: str = "",
    msg_seq: int | None = None,
) -> dict[str, Any]
```

发送带引用的文本消息（`msg_type=0` + `message_reference`）。

| 参数 | 说明 |
|---|---|
| `content` | 文本内容，不能为空 |
| `reference_message_id` | 被引用消息的 ID |
| `ignore_get_message_error` | 原消息拉取失败时是否继续发送。**建议置 `True`** |

---

### `send_markdown_template`

```python
async def send_markdown_template(
    target_type: str,
    target_id: str,
    custom_template_id: str,
    params: list[dict[str, Any]] | None = None,
    *,
    rows: list[list[dict[str, Any]]] | None = None,
    msg_id: str = "",
    event_id: str = "",
    msg_seq: int | None = None,
) -> dict[str, Any]
```

发送已报备的模板 Markdown（`msg_type=2`），可选附加按钮。与 `qqbot_adapter` 的原生
Markdown 不同，模板方式可绕开原生 Markdown 的内容白名单限制。

---

### `send_embed`

```python
async def send_embed(
    target_type: str,
    target_id: str,
    title: str,
    *,
    prompt: str = "",
    thumbnail_url: str = "",
    fields: list[str] | None = None,
    msg_id: str = "",
    event_id: str = "",
    msg_seq: int | None = None,
) -> dict[str, Any]
```

> **⚠️ QQ 单聊与群聊均不支持 embed**，仅文字子频道与频道私信可用。本插件只覆盖单聊/群聊
> 接口，因此该方法**实际调用必定失败**，保留仅为未来平台开放时的兼容性。

| 参数 | 说明 |
|---|---|
| `title` | 标题，不能为空 |
| `prompt` | 消息列表外显文字，留空复用 `title` |
| `thumbnail_url` | 缩略图 URL |
| `fields` | 正文条目，每项渲染一行 |

---

### 富媒体返回结构

富媒体方法在公共返回字段外增加 `media`：

```python
{
    "success": bool,
    "message_id": str,
    "media": {
        "file_uuid": str,
        "file_info": str,
        "ttl": int,
    } | None,
    "error": str | None,
}
```

`file_info` 是 QQ 返回的不透明数据，只能用于上传时对应的单聊或群聊目标；不得解析、
修改、跨目标复用。`ttl` 为 0 表示可长期使用，否则到期后必须重新上传。

### `upload_media_from_url`

```python
async def upload_media_from_url(
    target_type: str,
    target_id: str,
    file_type: int,
    url: str,
    *,
    file_name: str = "",
) -> dict[str, Any]
```

只执行 URL 上传，固定 `srv_send_msg=false`，成功时 `message_id=""` 且 `media` 有值。
`file_type`：1 图片、2 视频、3 语音、4 文件。URL 必须为 DNS 全部解析到公网地址的
HTTP(S) 地址；本插件不自行下载，实际转存由 QQ 平台完成。

### `send_media`

```python
async def send_media(
    target_type: str,
    target_id: str,
    file_info: str,
    *,
    msg_id: str = "",
    event_id: str = "",
    msg_seq: int | None = None,
) -> dict[str, Any]
```

使用已有 `file_info` 发送 `msg_type=7`。`msg_id` 与 `event_id` 必须二选一或都不提供；
群聊消息会自动带 `content=""`。本方法不上传，因此返回的 `media` 为 `None`。

### `send_media_from_url`

```python
async def send_media_from_url(
    target_type: str,
    target_id: str,
    file_type: int,
    url: str,
    *,
    file_name: str = "",
    msg_id: str = "",
    event_id: str = "",
    msg_seq: int | None = None,
) -> dict[str, Any]
```

依次执行 `/files` 上传和 `/messages` 发送。上传失败时不会发送；上传成功但发送失败时，
返回值仍保留 `media.file_info`，可在 TTL 内直接调用 `send_media()` 重试，避免重复上传。

本地分片上传由受信 Service `qqbot_chunked_media.upload_bytes()` 提供：只接受内存 `bytes`，限制 200 MB。QQ 文档示例从 0 开始，历史实测首片为 1；Service 只接受从 0 或 1 开始的连续索引，并使用原始索引确认分片。预签名 PUT 使用独立 COS 客户端，限制 HTTPS/443 和允许的 COS 域名，连接绑定到校验后的公网 IP，保留原主机 TLS 校验且不跟随重定向。合并返回 `file_info` 及可用的 `file_uuid`、`ttl`，不返回签名 URL；此 Service 不注册为 Tool。

---

### `send_raw_message`

```python
async def send_raw_message(
    target_type: str,
    target_id: str,
    payload: dict[str, Any],
) -> dict[str, Any]
```

直接投递完整消息体，用于本 Service 未包装的形态。`payload` 必须是非空字典且含
`msg_type` 字段，其余结构由调用方自行保证。

---

## Service: `qqbot_expand:service:qqbot_group_info`

只读群信息 Service，受 `features.enable_group_info_service` 控制。

| 方法 | HTTP | 说明 |
|---|---|---|
| `get_group_info(group_openid)` | GET | 查询群 OpenID、名称、简介、分类、标签和成员数，30 QPM，可能需要平台白名单 |
| `get_bot_group_state(group_openid)` | GET | 查询机器人角色、入群时间、主动推送许可和接收设置，30 QPM，可能需要平台白名单 |

`qq_get_current_group_info` 与 `qq_get_current_group_bot_state` 仅在 `enable_group_info_tools=true` 时注册，目标从触发群推导，不能让 LLM 指定群。

---

## Service: `qqbot_expand:service:qqbot_utility`

| 方法 | HTTP | 说明 |
|---|---|---|
| `recall_message(target_type, target_id, message_id)` | DELETE | 仅允许撤回本插件记录、目标一致且发送未超过两分钟的消息 |
| `generate_share_link(url_link="", callback_data="")` | POST | 生成机器人分享链接；`callback_data` 最长 32 字符 |

`qq_recall_current_message` 还要求显式 `confirm=True`。两个 Utility Tool 默认关闭，由 `enable_utility_tools=true` 启用。

---

## Service: `qqbot_expand:service:qqbot_chunked_media`

```python
async def upload_bytes(
    target_type: str,
    target_id: str,
    file_type: int,
    file_name: str,
    content: bytes,
) -> dict[str, Any]
```

按 `upload_prepare → 预签名 URL PUT → upload_part_finish → /files 合并` 上传本地内存字节。仅供受信插件使用：最大 200 MB，不接受文件路径，不暴露预签名 URL，也不注册 LLM Tool。

---

## `GROUP_JOIN_REQUEST` 回调

平台投递 `GROUP_JOIN_REQUEST` 需要 Adapter 的 `[connection].intents` 包含 `GROUP_MEMBER_EVENT (1 << 24)`，且机器人是目标群管理员；配置不代表 QQ 平台授权。

`qqbot_group_admin.register_join_request_callback(name, callback, replace=False)` 只在 Expand 内部注册受信回调，不增加订阅。Adapter 发布 `qqbot_adapter.group_join_request` 后，Expand 按 `join_request_id` 去重并通过 TaskManager 调度回调。不会自动批准或拒绝；如需审批，由回调显式调用受群管理员身份及本插件配置约束的群管理 Service。

---


## Service: `qqbot_expand:service:qqbot_menu_panel`

封装 QQ 2026-08-14 自定义菜单与指令面板 API。Service 默认关闭，需设置
`features.enable_menu_panel_service = true`。所有写入接口在 Service 内校验官方字段和 HTTPS 链接，未知字段不会透传。

| 方法 | HTTP | 路径 | 说明 |
|---|---|---|---|
| `get_menu()` | GET | `/v2/menu` | 查询 C2C 全局菜单 |
| `update_menu(items)` | PUT | `/v2/menu` | 整体覆盖全局菜单，最多 10 个一级项 |
| `list_panels(scope, cursor="", limit=20)` | GET | `/v2/panels` | 查询指定场景，limit 最大 50 |
| `create_panel(scope, target_type, panel, ...)` | POST | `/v2/panels` | 创建面板，最多 20 个面板项 |
| `get_panel(panel_id)` | GET | `/v2/panels/{panel_id}` | 查询详情 |
| `update_panel(panel_id, panel)` | PUT | `/v2/panels/{panel_id}` | 覆盖面板内容，不改变关联对象 |
| `delete_panel(panel_id)` | DELETE | `/v2/panels/{panel_id}` | 删除面板 |
| `update_panel_targets(panel_id, op, ...)` | PUT | `/v2/panels/{panel_id}/target` | 增删 C2C 用户或群关联对象 |

`scope` 只能是 `c2c`、`group`、`channel`、`dm`。`channel` 和 `dm` 只能使用
`target_type="all"`；`specific` 仅允许 `c2c + user_openids` 或 `group + group_openids`，单次最多 20 个。
菜单链接和面板链接必须使用 `https://`；面板 item 类型为 `command` 或 `link`，菜单一级项类型为
`switch`、`send_message`、`link` 或 `menu`，子菜单最多 5 项且不可继续嵌套。

### 声明式托管面板

`[managed_panels] enabled=true` 后，插件加载或 reload 会对 `[[managed_panels.items]]` 执行一次
期望状态对账。每项包含唯一 `managed_key`、`scope`、`target_type`、对应 OpenID 列表和 `panel`。
对账复用 `create_panel/get_panel/update_panel`：无账本绑定时创建，绑定内容变化时更新，相同则跳过。

所有权只来自本地 `qqbot_expand/managed_panels_ledger`。自动对账不调用列表搜索、删除或关联对象
修改接口，也不会按名称、remark、内容或目标认领面板。LLM Tool 创建的面板不写该账本，配置移除
也只停止管理、不删除远端。创建后的 target 不自动变更；功能只支持单进程单活。完整 TOML 示例和
storage 失败边界见[使用教程](usage-guide.md#配置固定面板并自动对账)。

### 菜单与面板 Tool

Tool 还需要 `features.enable_tools = true`、`enable_menu_panel_tools = true`、
`enable_menu_panel_service = true` 和操作者白名单 `menu_panel_allowed_operator_openids`。

- `qq_get_menu_panel`、`qq_list_panels`：只读查询；
- `qq_update_menu`：需要 `allow_global_menu_write=true` 和 `confirm=true`；
- `qq_create_panel`：还需 `allow_panel_create=true`；省略 `profile_name` 时只创建到当前群或当前私聊用户，显式 profile 才可使用预配置的跨目标/批量目标；
- `qq_update_panel`：只能操作 `menu_panel_allowed_panel_ids`，需要 `confirm=true`；
- `qq_delete_panel`：还需 `allow_panel_delete=true` 和 `confirm=true`；
- `qq_update_panel_targets`：仍只使用 profile 固定的面板和目标，并需要 profile 的 `allow_target_update=true`。

Tool 不接受任意 OpenID。当前会话目标由触发消息推导；跨用户、跨群或批量目标必须由受信 profile 固定，也不根据 LLM 的自然语言判断管理员权限。`menu_panel_profiles` 的字段表、正确 TOML 数组表写法、创建和关联对象修改示例见[使用教程](usage-guide.md#menu_panel_profiles-到底是什么)。

`qq_create_panel` 与 `qq_update_panel` 的 `panel.items` 每项使用：`name`、`desc`、
`type="command"|"link"`、`only_admin`，链接项额外使用 `link`。这些字段已直接展开在
Tool JSON Schema 中；不要混用按钮键盘的 `label`、`command`、`url`。

---

## `feature_id` 与快捷菜单回调

现有 Interaction type=12 ACK 链路继续生效。由于本次不修改 Adapter 的标准事件字段，菜单功能标识通过
`src.interaction_features.extract_feature_id(raw_event)` 从 `data.resolved.feature_id` 读取；字段缺失时安全返回空串，不影响 ACK。

---

面板失败日志以 `operation=panel_create` 关联状态和业务码，仅附 `scope/target_type` 白名单枚举、
项目/关联对象数量、名称/描述最大展示宽度及备注长度；不含名称、描述、链接、备注原文、OpenID、token 或 trace。
摘要按官方上限加一饱和，超限值仅表示越界，不用于还原原始负载。即使启用 `debug_log_payload`，该创建路径也只记录上述摘要。
失败不会新增自动重试、删除或重建面板；HTTP 400 不自动重放。历史错误的实际原因仍需对应请求的业务码确认。

### 声明式托管面板

`[managed_panels] enabled=true` 后，插件加载或 reload 会对 `[[managed_panels.items]]` 执行一次
期望状态对账。每项包含唯一 `managed_key`、`scope`、`target_type`、对应 OpenID 列表和 `panel`。
对账复用 `create_panel/get_panel/update_panel`：无账本绑定时创建，绑定内容变化时更新，相同则跳过。

所有权只来自本地 `qqbot_expand/managed_panels_ledger`。自动对账不调用列表搜索、删除或关联对象
修改接口，也不会按名称、remark、内容或目标认领面板。LLM Tool 创建的面板不写该账本，配置移除
也只停止管理、不删除远端。创建后的 target 不自动变更；功能只支持单进程单活。完整 TOML 示例和
storage 失败边界见[使用教程](usage-guide.md#配置固定面板并自动对账)。

### 菜单与面板 Tool

Tool 还需要 `features.enable_tools = true`、`enable_menu_panel_tools = true`、
`enable_menu_panel_service = true` 和操作者白名单 `menu_panel_allowed_operator_openids`。

- `qq_get_menu_panel`、`qq_list_panels`：只读查询；
- `qq_update_menu`：需要 `allow_global_menu_write=true` 和 `confirm=true`；
- `qq_create_panel`：还需 `allow_panel_create=true`；省略 `profile_name` 时只创建到当前群或当前私聊用户，显式 profile 才可使用预配置的跨目标/批量目标；
- `qq_update_panel`：只能操作 `menu_panel_allowed_panel_ids`，需要 `confirm=true`；
- `qq_delete_panel`：还需 `allow_panel_delete=true` 和 `confirm=true`；
- `qq_update_panel_targets`：仍只使用 profile 固定的面板和目标，并需要 profile 的 `allow_target_update=true`。

Tool 不接受任意 OpenID。当前会话目标由触发消息推导；跨用户、跨群或批量目标必须由受信 profile 固定，也不根据 LLM 的自然语言判断管理员权限。`menu_panel_profiles` 的字段表、正确 TOML 数组表写法、创建和关联对象修改示例见[使用教程](usage-guide.md#menu_panel_profiles-到底是什么)。

`qq_create_panel` 与 `qq_update_panel` 的 `panel.items` 每项使用：`name`、`desc`、
`type="command"|"link"`、`only_admin`，链接项额外使用 `link`。这些字段已直接展开在
Tool JSON Schema 中；不要混用按钮键盘的 `label`、`command`、`url`。

## Service: `qqbot_expand:service:qqbot_raw`
### `request`

```python
async def request(
    method: str,
    path: str,
    body: dict[str, Any] | None = None,
    query: dict[str, Any] | None = None,
    *,
    force_production: bool = False,
) -> dict[str, Any]
```

| 参数 | 说明 |
|---|---|
| `method` | `GET` / `POST` / `PUT` / `DELETE`，大小写不敏感 |
| `path` | **必须以 `/` 开头的相对路径**，如 `/users/@me` |
| `body` | 请求体，用于 POST / PUT |
| `query` | 查询参数，用于 GET / DELETE |
| `force_production` | 强制正式域名。沙箱不支持的接口（如互动应答）需置 `True` |

返回 `{"success": bool, "data": dict | None, "error": str | None}`。

**路径安全校验**：拒绝空串、不以 `/` 开头、含 `//`、含 `://`、含 `..` 的路径，防止
请求被打到 QQ 域名之外的主机。

**双重开关**：受 `features.allow_raw_request` 总开关与 `features.raw_allowed_methods`
方法白名单共同管控，任一不通过直接返回失败，不发起请求。

### `get_status`

```python
async def get_status() -> dict[str, Any]
```

转发 `qqbot_adapter:service:qqbot` 的状态，并附加本插件自身的就绪信息：

| 字段 | 来源 | 说明 |
|---|---|---|
| `http_client_ready` | 本插件 | httpx 客户端是否已创建 |
| `raw_enabled` | 本插件 | raw 通道是否启用 |
| `connected` | 适配器 | **WebSocket 是否已连接** |
| `bot_id` / `bot_name` | 适配器 | 机器人身份 |
| `platform` / `env` | 适配器 | 平台标识与环境（sandbox/production） |

适配器不可用时返回 `{"connected": False, "error": "qqbot_adapter 服务不可用", ...}`，
不抛异常。

---

## Service: `qqbot_expand:service:qqbot_interaction`

互动 callback 路由与唯一 ACK 出口。平台投递需要 Adapter 的 `[connection].intents` 包含
`INTERACTION (1 << 26)`；`100663296` 是与默认消息订阅合用的[一个配置示例](usage-guide.md#qq-gateway-intents)。Adapter 收到后发布 `qqbot_adapter.interaction_create`，由本插件启用的 EventHandler 消费。注册业务路由不会改变订阅或平台权限。

### `register_callback`

```python
def register_callback(
    namespace: str,
    action: str,
    callback: Callable,
    permission: Callable | None = None,
    *,
    replace: bool = False,
) -> dict[str, Any]
```

注册 `namespace:action:payload` 精确路由。namespace/action 只允许 1～64 位字母、数字、
下划线和连字符；payload 可以为空。callback 与 permission 均可同步或异步，不会通过字符串
动态 import，也不会执行 eval/exec。

callback 接收 `(InteractionContext, payload)`，返回：

```python
CallbackResult(
    handled: bool,
    ack_code: int,          # 0～5
    message: str | None,    # 可选 event_id 文本回复
)
```

也可简写返回 0～5 整数，此时视为 `handled=True`。未知/非法路由、callback 异常或超时归一为
`handled=False, ack_code=1`；权限拒绝为 code 4。返回结构：
`{"success": bool, "registered": bool, "error": str | None}`。重复路由默认拒绝，只有
`replace=True` 才覆盖。

### `unregister_callback`

```python
def unregister_callback(
    namespace: str,
    action: str,
    callback: Callable | None = None,
) -> dict[str, Any]
```

注销精确路由。提供 callback 时必须与当前注册对象身份相同，防止误删。返回
`{"success": bool, "removed": bool, "error": str | None}`。

### `ack`

```python
async def ack(interaction_id: str, code: int = 0) -> dict[str, Any]
```

应答一次互动回调（`PUT /interactions/{id}`，限频 50 QPS，强制走正式域名）。

| `code` | 客户端提示 |
|---|---|
| 0 | 操作成功 |
| 1 | 操作失败 |
| 2 | 操作频繁 |
| 3 | 重复操作 |
| 4 | 没有权限 |
| 5 | 仅管理员操作 |

返回：

```python
{
    "success": bool,
    "code": int,
    "description": str,
    "error": str | None,
    "duplicate": bool,
}
```

同一 interaction ID 在插件级共享 ACK 表中只允许一次网络请求。记录带 TTL 和容量上限，并在
请求前写入；网络失败或 timeout 也不释放、不自动重试，因为 QQ 可能已收到请求。达到容量上限
时拒绝新的 ACK，直到旧记录过期，不会淘汰仍处于 TTL 内的 ID。`duplicate=True` 表示本次被
本地重复记录抑制；容量拒绝返回 `success=False, duplicate=False`。EventHandler 已接管的 ID
不应由外部调用方再次 ACK。

### `needs_ack`

```python
@staticmethod
def needs_ack(interaction_type: int) -> bool
```

只对互动事件体的 `d.type=11`（消息按钮）与 `d.type=12`（单聊快捷菜单）返回真；其他 Interaction
仍可被 callback 观察，但不请求 ACK API。按钮的 `action.type=1`（回调）和 `action.type=2`（指令）
属于按钮动作枚举，与互动事件类型无关。

### `describe_code`

```python
@staticmethod
def describe_code(code: int) -> str
```

查询应答码对应的客户端提示文案，未知 code 返回空串。

### EventHandler 行为

`QQBotInteractionEventHandler` 订阅 `qqbot_adapter.interaction_create`，保持输入 params 的固定
key 集合不变，在调度前认领 interaction ID，再通过框架 `task_manager` 启动 worker。callback、
权限、ACK 和消息发送异常都不会抛回 EventBus。可选 `message` 只对 user/group 目标发送，并且
只传 `event_id`；目标无法确认或为 guild 时只 ACK 并记录日志。

---

## 构造函数：`src/builders.py`

**纯函数，不发请求，校验失败抛 `ValueError`。** 可被 Service、Tool、测试自由复用。

### `build_button`

```python
def build_button(
    label: str,
    *,
    button_id: str = "",
    visited_label: str = "",
    style: int = BUTTON_STYLE_GREY,
    action_type: int = ACTION_TYPE_COMMAND,
    permission_type: int = PERMISSION_TYPE_EVERYONE,
    data: str = "",
    specify_user_ids: list[str] | None = None,
    specify_role_ids: list[str] | None = None,
    reply: bool = False,
    enter: bool = False,
    anchor: int = 0,
    unsupport_tips: str = "当前客户端版本不支持该按钮",
    group_id: str = "",
    modal_content: str = "",
    modal_confirm_text: str = "",
    modal_cancel_text: str = "",
) -> dict[str, Any]
```

| 参数 | 说明 |
|---|---|
| `label` | 按钮文字，不能为空 |
| `visited_label` | 点击后文字，留空复用 `label` |
| `style` | `0` 灰色线框 / `1` 蓝色线框 / `3` 白底红字 / `4` 蓝底白字 |
| `action_type` | `0` 跳转 / `1` 回调 / `2` 指令 |
| `permission_type` | `0` 指定用户 / `1` 仅管理员 / `2` 所有人 / `3` 指定身份组 |
| `data` | 跳转填 URL，回调填回调数据，指令填指令文本（≤ 100 字符） |
| `reply` | 指令按钮是否带引用回复 |
| `enter` | 指令按钮点击后是否自动发送。**仅单聊生效** |
| `anchor` | 设为 1 唤起选图器，设置后忽略 `enter` |
| `group_id` | 分组互斥 ID，写入 Button 顶层；**仅回调按钮（`action_type=1`）有效**，同组一点其余变灰 |
| `modal_content` | 二次确认提示文本（≤ 40 字符，不能含 URL）；非空时点击按钮先弹确认框 |
| `modal_confirm_text` | 确认按钮文字（≤ 4 字符），留空由 QQ 默认“确认” |
| `modal_cancel_text` | 取消按钮文字（≤ 4 字符），留空由 QQ 默认“取消” |

校验规则：`permission_type=0` 必须给 `specify_user_ids`；`permission_type=3` 必须给
`specify_role_ids`；指令按钮 `data` 超 100 字符报错；`group_id` 只允许出现在回调按钮上；
`modal_content` 为空时不能单独设置确认/取消文字。已弃用的 `click_limit` 与
`at_bot_show_channel_list` 不生成。

### `build_keyboard`

```python
def build_keyboard(rows: list[list[dict[str, Any]]]) -> dict[str, Any]
```

包装成 `{"content": {"rows": [{"buttons": [...]}]}}`。校验最多 5 行、每行最多 5 个、
不允许空行。

### `build_ark`

```python
def build_ark(template_id: int, kv: list[dict[str, Any]]) -> dict[str, Any]
```

校验 `template_id` 为正整数、`kv` 非空且每项含 `key`。

### `build_embed`

```python
def build_embed(
    title: str,
    *,
    prompt: str = "",
    thumbnail_url: str = "",
    fields: list[str] | None = None,
) -> dict[str, Any]
```

### `build_markdown`

```python
def build_markdown(
    *,
    content: str = "",
    custom_template_id: str = "",
    params: list[dict[str, Any]] | None = None,
) -> dict[str, Any]
```

原生模式（`content`）与模板模式（`custom_template_id` + `params`）**互斥**，
必须且只能提供其一。模板参数每项须含 `key` 与 `values`。

### `build_message_reference`

```python
def build_message_reference(
    message_id: str, *, ignore_get_message_error: bool = False
) -> dict[str, Any]
```

### 文本内嵌标签

```python
def at_user(openid: str) -> str                    # <qqbot-at-user id="..." />
def at_everyone() -> str                           # <qqbot-at-everyone />
def emoji(emoji_id: int) -> str                    # <emoji:4>
def cmd_enter(text: str) -> str                    # <qqbot-cmd-enter text="..." />
def cmd_input(text: str, *, show: str = "", reference: bool = False) -> str
```

`cmd_enter` / `cmd_input` 内部完成 urlencode，传原文即可；`text` 与 `show` 均限 100 字符。

作用域限制（超范围使用不报错，但客户端不渲染）：

| 函数 | 单聊 | 群聊 | 子频道 | 载体要求 |
|---|---|---|---|---|
| `at_user` | — | ✅ | ✅ | 含文本的消息 |
| `at_everyone` | ❌ | ✅ | ✅ | 群文本/Markdown：管理员，每群自然日一次；仅构造标签，不授予普通发送权限 |
| `emoji` | ❌ | ❌ | ✅ | 仅 `type=1` 系统表情 |
| `cmd_enter` | ✅ | ❌ | ❌ | **仅 Markdown** |
| `cmd_input` | ✅ | ✅ | ✅ | **仅 Markdown** |

---

## 常量：`src/constants.py`

```python
# 消息类型
MSG_TYPE_TEXT = 0;  MSG_TYPE_MARKDOWN = 2;  MSG_TYPE_ARK = 3
MSG_TYPE_EMBED = 4; MSG_TYPE_MEDIA = 7
MSG_SEQ_MAX = 65536

# 发送目标
TARGET_TYPE_USER = "user";  TARGET_TYPE_GROUP = "group"

# 按钮
KEYBOARD_MAX_ROWS = 5;  KEYBOARD_MAX_BUTTONS_PER_ROW = 5
BUTTON_STYLE_GREY = 0;  BUTTON_STYLE_BLUE = 1
ACTION_TYPE_LINK = 0;   ACTION_TYPE_CALLBACK = 1;  ACTION_TYPE_COMMAND = 2
PERMISSION_TYPE_SPECIFY_USER = 0;  PERMISSION_TYPE_ADMIN = 1
PERMISSION_TYPE_EVERYONE = 2;      PERMISSION_TYPE_SPECIFY_ROLE = 3
COMMAND_TEXT_MAX_LENGTH = 100

# ark 预置模板
ARK_TEMPLATE_LIST = 23;  ARK_TEMPLATE_THUMBNAIL = 24;  ARK_TEMPLATE_BIG_IMAGE = 37

# 互动回调
INTERACTION_TYPE_BUTTON = 11;  INTERACTION_TYPE_MENU = 12
INTENT_INTERACTION = 1 << 26
INTERACTION_CODES = frozenset({0, 1, 2, 3, 4, 5})

# raw 通道
RAW_SUPPORTED_METHODS = frozenset({"GET", "POST", "PUT", "DELETE"})
```

---

## Tool（面向 LLM）

基础消息 Tool 均限定 `associated_platforms = ["qq"]`，发送目标由 `resolve_target()`
从 `trigger_message` 自动推导。群信息、群管理、实用功能和菜单面板 Tool 还受各自配置开关
与白名单控制。所有 Tool 返回 `(bool, str | dict)`。

### `qq_send_keyboard`

| 参数 | 类型 | 说明 |
|---|---|---|
| `content` | `str` | 按钮上方的 Markdown 正文 |
| `buttons` | `list[KeyboardButtonInput]` | 最多 25 个；`label` 必填，`command` 与 `url` 二选一 |
| `per_row` | `int` | 每行按钮数，1~5，默认 2 |

`command` 与 `url` 必须二选一。群聊场景自动禁用 `enter`（QQ 侧仅单聊生效）。

### `qq_send_ark`

| 参数 | 类型 | 说明 |
|---|---|---|
| `style` | `"list" | "card"` | `"list"`（模板 23）或 `"card"`（模板 24） |
| `title` | `str` | 卡片标题 |
| `items` | `list[ArkListItemInput]` | `style="list"` 时的条目，最多 10 条；`text` 必填、`url` 可选 |
| `description` | `str` | `style="card"` 时的详情描述 |
| `image_url` | `str` | `style="card"` 时的缩略图，必填 |
| `link_url` | `str` | `style="card"` 时的跳转链接 |

### `qq_send_reply`

| 参数 | 类型 | 说明 |
|---|---|---|
| `content` | `str` | 回复文本 |
| `reference_message_id` | `str` | 被引用消息 ID，留空则引用触发消息 |

---

## 错误值对照

`error` 字段只会是以下固定短语之一（白名单脱敏，原始错误绝不透传）：

| 常量 | 值 | 触发条件 |
|---|---|---|
| `ERROR_TOKEN` | `token 获取失败或已失效` | 401 / token 相关关键词 |
| `ERROR_FORBIDDEN` | `无权限调用该接口` | 403 / forbidden / permission |
| `ERROR_NOT_FOUND` | `接口不存在或目标已失效` | 404 / not found |
| `ERROR_RATE_LIMIT` | `QQ API 限频` | 429 / rate limit / 频率 |
| `ERROR_BAD_REQUEST` | `请求参数不被 QQ API 接受` | 400 / bad request |
| `ERROR_SERVER` | `QQ 服务端错误` | 500 / 502 / 503 / 504 |
| `ERROR_TIMEOUT` | `请求超时` | timeout / timed out |
| `ERROR_NETWORK` | `网络错误` | connection / dns / ssl / proxy |
| `ERROR_GENERIC` | `调用失败` | 未匹配任何规则 |

参数校验失败返回的是具体的中文提示（如 `target_type 必须为 ['group', 'user'] 之一`），
因为这类信息不含敏感内容且对调用方有诊断价值。

---

## 配置项

配置文件：`config/plugins/qqbot_expand/config.toml`

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `plugin.enabled` | bool | `true` | 插件总开关 |
| `plugin.config_version` | str | `"1.0.0"` | 配置版本（只读） |
| `features.enable_tools` | bool | `true` | 是否向 LLM 注册 3 个 Tool |
| `features.allow_raw_request` | bool | `true` | raw 通道总开关 |
| `features.raw_allowed_methods` | list | `["GET","POST","PUT","DELETE"]` | 方法白名单 |
| `features.debug_log_payload` | bool | `false` | 打印完整请求体（含敏感内容） |
| `http.max_keepalive_connections` | int | `20` | 空闲连接上限 |
| `http.max_connections` | int | `50` | 总连接上限 |
| `http.keepalive_expiry` | float | `30.0` | 空闲连接保活秒数 |
| `http.connect_timeout` | float | `10.0` | 连接超时 |
| `http.request_timeout` | float | `30.0` | 请求超时 |
| `http.http2` | bool | `true` | 启用 HTTP/2 |
| `http.retry_max_attempts` | int | `3` | 非 POST 请求重试次数 |
| `http.retry_backoff_base` | float | `1.0` | 退避基准（`base * 2^attempt`） |
| `http.retry_backoff_max` | float | `10.0` | 退避上限 |
| `http.retry_jitter` | float | `0.3` | 抖动系数 |

> 重试**仅针对网络错误**，HTTP 状态码错误不重试 —— 避免对已限频的接口雪上加霜。

---

## 组件签名一览

```
qqbot_expand:service:qqbot_message        QQBotMessageService
qqbot_expand:service:qqbot_interaction    QQBotInteractionService
qqbot_expand:service:qqbot_raw            QQBotRawService
qqbot_expand:tool:qq_send_keyboard        QQSendKeyboardTool
qqbot_expand:tool:qq_send_ark             QQSendArkTool
qqbot_expand:tool:qq_send_reply           QQSendReplyTool
```
