# 助老课堂的本人开通与协助会话隔离

社区核验端、协助工位和居民凭据登记端的本地接入资料。项目中的人员、组织、地点、编号和业务记录均为合成资料。

## 运行

使用 Python 3.11，仅依赖标准库。

```sh
python3 -m unittest discover -s tests -v
python3 peer_source.py --port 8765
```

在另一个终端查询本机服务。

```sh
curl --fail http://127.0.0.1:8765/records
```

## 本地来源接口

`GET /health` 查询资料服务是否就绪。`GET /records` 给出资料名。
`GET /records/{catalog}` 返回该类资料的 `records` 数组，`GET /records/{catalog}/{id}` 返回单条资料。
时间标记用带时差的 ISO 8601 字符串。同一份业务对象各次变化用新行表示，由各自资料的事件时间和收悉时间区分。空值表示来源未填写或未知，不代表否定。

## 资料口径

registry_subjects 是合成民事登记，只用 issuer 与 subject 认人，contact_hint 是可能共享的联系描述。identity_checks 由该记录中的核验渠道出具，并由站点提供签到工位与核对时间。help_sessions 是工位的授权可见范围，字段不代表居民持有的权限。
enrollment_intents 记录用户选定的凭据类型、持有设备或交付对象。local_device 代表私有设备，resident_card 是登记工位交付居民自持凭据的渠道，均须本人确认。值 pass 表示外围登记台观察到交付确认。预约草稿的 confirmed 表示居民本人已经同意把该草稿带到其之后的账户里。drafts 是养老服务预约台独立暂存的记录，person 与 owner_session 由预约台记录。

## 合作方回执

`fixtures/operations.json` 给出合作方接收的消息类型与字段。
`POST /partner/{operation}` 还需带调用方的 `message_id`。服务保留收到的消息和对应回执。相同消息编号和内容可重复提交，消息内容不同返回 409。
`GET /partner/{operation}/{message_id}` 查询该合作方是否记录了消息以及它的回执。
部分消息模拟记录后连接异常，`lost_replies` 中的消息在首次提交时返回 503，查询仍能找到真实回执。
合作方回执证明这一方处理了消息，整个业务是否获准由各方各自的数据和承诺决定。此本地服务只在运行期间保留接口接收记录，使用同一合作方进程可连续观察记录。

