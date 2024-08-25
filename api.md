# API

## API 列表

- [`send` 发送消息](#send)
- [`reply` 回复消息(不支持群聊临时会话)](#reply)
- [`send_group_msg` 发送群组消息](#send_group_msg)
- [`send_private_msg` 发送好友或临时会话消息](#send_private_msg)
- [`send_forward_msg` 发送合并转发消息](#send_forward_msg)
- [`build_forward_msg` 生成合并转发消息](#build_forward_msg)
- [`send_group_forward_msg` 发送群组的合并转发消息](#send_group_forward_msg)
- [`send_private_forward_msg` 发送好友或临时会话的合并转发消息](#send_private_forward_msg)
- [`send_group_json_msg` 发送群组的json消息](#send_group_json_msg)
- [`send_private_json_msg` 发送好友或临时会话的json消息](#send_private_json_msg)
- [`send_poke` 戳一戳](#send_poke)
- [`send_like` 主页点赞](#send_like)
- [`revoke_group_msg` 撤回群组消息](#revoke_group_msg)
- [`get_group_list` 获取群列表](#get_group_list)
- [`get_friend_list` 获取好友列表](#get_friend_list)
- [`get_group_member_list` 获取群成员列表](#get_group_member_list)
- [`set_group_ban` 禁言群员](#set_group_ban)
- [`set_group_whole_ban` 全体禁言](#set_group_whole_ban)
- [`set_group_kick` 移除群组成员](#set_group_kick)
- [`set_group_card` 修改群成员昵称](#set_group_card)
- [`set_group_leave` 退出群聊](#set_group_leave)
- [`set_group_add_request` 处理群系统消息](#set_group_add_request)
- [`set_friend_add_request`处理好友系统消息](#set_friend_add_request)
- [`upload_group_file` 上传群文件](#upload_group_file)
- [`get_group_file_url` 获取群文件下载链接](#get_group_file_url)
- [`upload_image_voice` 上传图片或语音资源文件](#upload_image_voice)
- [`open_redbag` 打开红包](#open_redbag)
- [`get_status` 获取OPQ框架信息](#get_status)
- [`get_clientkey` get_clientkey(不知道干嘛的)]()
- [`get_PSKey` get_PSKey(不知道干嘛的)]()
- [`get_GTK` get_GTK(不知道干嘛的)]()
- [`get_cookies` get_cookies(不知道干嘛的)]()


## 详细信息

---

### send

发送消息

**参数**:
- `event` (event): event
- `message` (message): message

**返回值**:
- 视 API 返回类型而定。

---


### reply

回复消息(只能在好友会话和群聊中使用)

**参数**:
- `event` (event): event
- `message` (message): message

**返回值**:
- 视 API 返回类型而定。

---


### send_poke

发送戳一戳请求。

**参数**:
- `group_id` (int): 群号。
- `user_id` (int): 用户 ID。

**返回值**:
- 视 API 返回类型而定。

---

### send_like

发送好友点赞请求。

**参数**:
- `user_uid` (str): 用户 UID。

**返回值**:
- 视 API 返回类型而定。

---

### get_status

获取 OPQ 框架信息。

**返回值**:
- dict

---

### get_group_member_list

获取群成员信息。

**参数**:
- `group_id` (int): 群号。

**返回值**:
- `List[MemberLists]`

---

### get_group_list

获取群列表。

**返回值**:
- `GetGroupListResponse`

---

### set_group_ban

设置群成员禁言。

**参数**:
- `group_id` (int): 群号。
- `user_uid` (str): 用户 UID。
- `duration` (int): 禁言时长，单位为秒。

**返回值**:
- 视 API 返回类型而定。

---

### set_group_whole_ban

群聊全体禁言

**参数**:
- `group_id` (int): 群号。
- `enable` (bool): 是否禁言

**返回值**:
- 视 API 返回类型而定。

---

### set_group_kick

移除群组成员

**参数**:
- `group_id` (int): 群号。
- `user_uid` (str): uid

**返回值**:
- 视 API 返回类型而定。

---

### set_group_leave

退出群聊

**参数**:
- `group_id` (int): 群号。

**返回值**:
- 视 API 返回类型而定。

---

### send_forward_msg

发送合并转发消息。

**参数**:
- `event` (Event): 事件对象。
- `messages` (list[Union[Message, MessageSegment, str]]): 消息列表。

**返回值**:
- 视 API 返回类型而定。

---

### send_group_forward_msg

发送群组合并转发消息。

**参数**:
- `group_id` (int): 群号。
- `messages` (list[Union[Message, MessageSegment, str]]): 消息列表。

**返回值**:
- `SendMsgResponse`

---

### send_private_forward_msg

发送私聊合并转发消息。

**参数**:
- `user_id` (int): 用户 ID。
- `messages` (list[Union[Message, MessageSegment, str]]): 消息列表。
- `group_id` (Optional[int], 默认值为 None): 群号。

**返回值**:
- `SendMsgResponse`

---

### send_group_json_msg

发送群组 JSON 消息。

**参数**:
- `group_id` (int): 群号。
- `json_content` (str): JSON 内容。

**返回值**:
- `SendMsgResponse`

---

### send_private_json_msg

发送私聊 JSON 消息。

**参数**:
- `user_id` (int): 用户 ID。
- `json_content` (str): JSON 内容。
- `group_id` (Optional[int], 默认值为 None): 群号。

**返回值**:
- `SendMsgResponse`

---

### build_forward_msg

生成合并转发消息的 JSON 模板。

**参数**:
- `messages` (list[Union[Message, MessageSegment, str]]): 消息列表。

**返回值**:
- str


### get_group_file_url

获取群文件的下载链接。

**参数**:
- `group_id` (int): 群号。
- `fileid` (str): 文件 ID。

**返回值**:
- 视 API 返回类型而定。

---

### upload_group_file

上传群文件。

**参数**:
- `group_id` (int): 群号。
- `filename` (str): 文件名。
- `file` (Union[str, Path, BytesIO, bytes]): 文件。
- `notify` (bool, 默认值为 True): 是否推送通知。

**返回值**:
- 视 API 返回类型而定。

---

### upload_image_voice

上传图片或语音资源文件。

**参数**:
- `command_id` (int): 指令 ID。
- `file` (Union[str, Path, BytesIO, bytes]): 资源文件。

**返回值**:
- `UploadImageVoiceResponse`

---

### send_group_msg

发送群组消息。

**参数**:
- `group_id` (int): 群号。
- `message` (Union[str, Message, MessageSegment]): 消息内容。

**返回值**:
- `Optional[SendMsgResponse]`

---

### send_private_msg

发送私聊消息。

**参数**:
- `user_id` (int): 用户 ID。
- `message` (Union[str, Message, MessageSegment]): 消息内容。
- `group_id` (Optional[int], 默认值为 None): 群号。

**返回值**:
- `Optional[SendMsgResponse]`

---
