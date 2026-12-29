# 日志规范

适用于业务、HTTP 请求、外部依赖及程序生命周期日志。配置与 HTTP 完成边界遵守 [Go 工程模式](go-patterns.md)，错误分类、传播和最终处理职责遵守 [错误处理](error.md)。

## 1. 输出与公共字段

使用 `log/slog` 和 `slog.JSONHandler` 输出到 stdout，一条事件一行 JSON。HTTP 服务器内部日志接入同一输出。

| 字段 | 要求 |
| --- | --- |
| `time`、`level`、`msg` | 时间、日志级别、固定的大写下划线枚举常量；不另设 `log_level` 字段 |
| `service`、`version` | 基础记录器统一附加；入口定义构建可赋值的 version，开发允许 `dev`，发布使用可追溯标识 |
| `logger` | 稳定模块名，如 `order.service`、`order.repository`、`http.access` |
| `request_id` | 请求上下文存在时自动附加，贯穿业务与依赖调用 |

`msg` 必须来自集中定义的常量枚举，例如 `DEPENDENCY_REQUEST`、`DEPENDENCY_RESPONSE`、`REQUEST_COMPLETED`、`STAGE_STARTED`、`STAGE_COMPLETED`、`STARTUP_FAILED`、`TASK_FINISHED`、`EVENT_COMPLETED`。不得在调用处直接写字符串、拼接动态内容或把 ID、路径、计数、动作结果写进 `msg`；动态内容一律放入结构化字段。新增事件时先在常量集中声明名称。

使用应用配置 `log.level` / `LOG_LEVEL`，默认 `info`，支持 `debug/info/warn/error`。字段按事件需要添加，空的可选字段省略；日志不输出 `outcome`。

上下文取值由统一日志封装或 Handler 实现；`slog.*Context` 本身不会附加请求 ID。日志封装必须保留实际调用位置。

## 2. 业务错误与故障定位

错误记录责任由 [错误处理第 3 节](error.md#3-单次处理与日志责任)统一定义：传播层只返回，最终处理边界记录。HTTP 将故障详情合并到请求完成日志；任务、启动和连接关闭边界各自消费所属失败，不通过错误标记进行去重。

| 情形 | 级别与内容 |
| --- | --- |
| 非预期失败、最终依赖故障 | ERROR，记录具体失败动作、`error` 原因链、相关业务 ID 及依赖诊断字段 |
| 预期业务拒绝 | 按需记录 INFO，不因返回 error 自动升级为 ERROR |
| 可恢复但需关注的异常 | WARN，说明实际影响与处理结果 |
| panic | ERROR，记录 panic 类型、原始值和恢复点捕获的 `stack`，包含实际故障函数、源码文件及行号 |
| 正常关闭、单纯客户端取消 | 不作为故障 ERROR；同时发生的独立故障仍记录 |

ERROR 附 `source`，包含实际日志调用处的文件、行号及函数；它不代表底层错误最初产生的位置。source 指向最终处理边界的实际日志调用处，业务定位信息由错误链和结构化字段提供。`error` 原样保留错误链和依赖原因，不能统一替换为 `internal error`。普通标准错误默认不打印完整堆栈；实际采用 oops 携带堆栈时，在同一故障事件中输出原始堆栈。

`logger` 与 `msg` 已能描述动作时不再要求 `operation`。稳定业务错误码确有诊断价值时附 `error_code`，与响应中的错误码保持一致，不机械复制响应的全部字段。任务按需附 `job_id`，业务标识不得携带秘密。

依赖调用失败后，诊断字段通过错误包装沿错误链带到最终处理边界的单次 ERROR，错误包装必须保持 `errors.Is/As`、重试、取消和 HTTP 映射语义不变：

| 字段 | 含义 |
| --- | --- |
| `call_id` | 失败依赖调用对应的唯一调用 ID，与 `DEPENDENCY_REQUEST` / `DEPENDENCY_RESPONSE` 配对 |
| `upstream_status` | 上游 HTTP 状态；无响应时省略 |
| `upstream_duration_ms` | 失败尝试的单调耗时，单位毫秒 |
| `upstream_request_id` | 上游返回的请求 ID，存在时附加 |
| `upstream_error_code` | 上游业务错误码，存在时附加 |
| `error_cause` | 归因摘要；已知上游状态时为 `HTTP <status>: <根因>`，否则为原始根因文本 |

取消、超时、响应解码失败、读取失败和第三方业务校验失败都必须保留失败的 `call_id` 与诊断字段，不得因替换错误文案或中断流程而丢失。取消请求用 INFO 记录，但仍保留可关联的 `call_id`。

重试中间失败由交互日志记录，可按需另记 WARN 的重试调度事件；重试或明确降级后成功，不记整体失败 ERROR。最终失败的详情保留尝试次数和最终原因，并由最终处理边界记录一次 ERROR。

HTTP 完成日志就是本次请求的最终故障记录，包含诊断所需的错误链和业务字段；panic 同时包含 stack。业务层和错误出口不另记相同失败。`msg` 保持固定枚举，动态 ID、路径及计数作为字段，不拼接到消息模板。

### 2.1 关键流程日志（启动和业务处理）

- 关键步骤可能阻塞流程时，在开始等待前记录 `STAGE_STARTED` INFO，步骤名称放入 `action` / `stage` 等字段。
- 耗时步骤结束时记录 `STAGE_COMPLETED`，包含从该步骤开始到结束的执行时长 `duration_ms`，包括失败的情况。
- 必需步骤因异常失败导致流程终止时，由最终处理该异常的一层记录一条 `STARTUP_FAILED` 或对应终态 ERROR，包含失败步骤、原始原因和从流程开始到终止的总耗时。若失败步骤本身耗时，可将步骤耗时一并写入这条日志。

## 3. 请求与连接日志

### 3.1 HTTP 请求完成

每个请求在统一完成边界生成一条日志，`logger=http.access`、`msg=REQUEST_COMPLETED`。默认 INFO 下记录所有请求，包括 200、201、204、304、HEAD、404/405 和运维端点；不按成功状态过滤或采样。提高应用日志级别后按级别过滤。

| 字段 | 取值 |
| --- | --- |
| `request_id` | 当前请求 ID |
| `method` | 实际请求方法 |
| `path` | 实际 URL path，不含 query |
| `status` | 实际已提交状态；中断且未提交时为 `null`，不得填框架预置的 200 |
| `duration_ms` | 请求进入到 [Go 工程模式第 3.2 节](go-patterns.md#32-请求处理与完成边界)规定的完成边界的单调计时，单位毫秒 |
| `remote_addr` | 客户端地址 |
| `size` | 应用向响应写入器写入正文时累计返回的字节数，不包含响应头，不代表网络实际发送量或客户端接收量；HEAD、204、304 及未写正文时为 0 |

正常响应及预期 4xx 使用 INFO；5xx、非预期失败和 panic 使用 ERROR。即使已提交 200，后续失败仍使用 ERROR，并保留实际 status。客户端取消本身使用 INFO，附 `error="request canceled"` 并保留依赖诊断字段；有独立故障时按故障级别记录。

失败时附原始 `error` 原因链、`error_cause` 及依赖诊断字段（见第 2 节），有诊断价值时附 `error_code`；panic 附恢复点捕获的 stack。无内部错误对象的 5xx 使用状态描述，不编造原因。字段要求见第 2 节，同一事件同时承担请求完成和故障定位职责。

入站完成日志不默认记录 query、headers、body、referer，也不要求 `route`、`handler` 或重复 status 的 `code`；路径和错误文本按第 5 节原样记录，不套用正则或字段白名单。路由模板及 `unmatched` 仅用于指标；未匹配请求仍记录实际 path。

### 3.2 连接接管与断开

实际使用 WebSocket 或连接接管时，HTTP 完成日志记录握手结果和耗时，连接关闭另记一条 `msg=CONNECTION_CLOSED` 日志。协议适配层统一负责关闭记录，避免读写循环、关闭回调重复打印。

断开日志包含 `connection_id`、建立连接时的 `request_id` 和连接持续时间 `duration_ms`；协议提供关闭码时附 `close_code`，有关闭原因时附 `close_reason`。正常断开或服务正常关闭使用 INFO；异常断开、业务故障或 panic 导致的关闭使用 ERROR，在同一关闭事件中附原始 `error` 原因链、必要业务字段和 panic 堆栈，按第 2 节处理；读写循环和关闭回调不另记故障。

## 4. 第三方 HTTP 交互

复用统一 HTTP 适配与日志能力，由传输捕获结合响应体读取、解析及第三方业务契约确定完成结果。不能仅凭响应头或 HTTP 200 判定成功。

每次实际尝试成对记录两条 INFO 事件：`DEPENDENCY_REQUEST` 在请求发出前记录，`DEPENDENCY_RESPONSE` 在取得结果（成功或失败）后记录一次。调用方唯一持有本次尝试的 `call_id` 与 `attempt`，两条日志据此配对；同一逻辑调用在重试时共用 `call_id`，`attempt` 从 1 递增。字段不使用 `dependency`、`operation`，目标由 `method`、`host`、`path` 表达。

| 字段 | 约定 |
| --- | --- |
| `call_id` | 一次逻辑调用的唯一 ID，由加密随机数生成，请求与响应日志相同 |
| `attempt` | 第几次实际尝试，从 1 递增 |
| `method`、`host`、`path` | 请求方式、目标主机及转义路径 |
| `query` | 目标查询串；仅非签名地址记录，签名 URL 不记录 query（见第 5 节） |
| `request_bytes` | 请求正文长度 |
| `status` | 实际取得的 HTTP 状态；无响应时省略 |
| `duration_ms` | 本次尝试开始到响应体处理结束或失败的单调计时，单位毫秒 |
| `response_complete` | 响应体是否完整取得；未取得响应、读取失败、取消或提前关闭时为 false |
| `response_bytes` | 已处理的响应体字节数 |
| `response_content_type` | 响应媒体类型，存在时附加 |
| `response_body` | 仅失败时记录失败响应体原始内容，成功时省略 |
| `response_truncated` | `response_body` 是否因超过 16 KiB 上限被截断 |
| `response_omitted`、`response_omitted_reason` | 失败响应体被省略时标记及原因 |
| `upstream_request_id`、`upstream_error_code` | 上游提供的请求 ID 及业务错误码，存在时附加 |
| `error` | 失败时的原始错误文本，成功时省略 |
| `error_cause` | 失败时的归因摘要，成功时省略 |

成功响应不记录 `response_body`，也不记录成功响应正文。仅失败时捕获响应体：保留原始完整内容，最多 16 KiB，超限截断到合法 UTF-8 边界并标记 `response_truncated`；读取失败响应体设置 100ms 超时与大小上限，超时或读取失败标记 `response_omitted` 及原因。文件、二进制和流式内容不记录正文，只标记 `response_omitted`、`response_omitted_reason`（如 `binary_or_file`）及类型、字节数。

响应体捕获不得改变请求字节、消耗业务响应体（需要业务读取时应先读出字节再对失败帧调用复用记录能力），或破坏关闭、取消和重试重放语义。超时、取消、连接失败、读取、解码或第三方业务校验失败均产生完成事件；部分响应如实记录完成标记。每次尝试只完成记录一次，不因 EOF、关闭或异常处理重复输出。交互日志只说明本次尝试，最终故障仍由调用方返回错误并携带第 2 节诊断字段，由最终处理边界记录一次 ERROR。

## 5. 敏感信息与脱敏边界

日志体系只对敏感请求头名称做掩码，值为 `*******`：`Authorization`、`Proxy-Authorization`、`Cookie`、`Set-Cookie`、`X-Service-Token`、`X-API-Key`（不区分大小写）。非敏感头按原值记录；入站请求头仅在显式需要记录时按上述规则取值。

除敏感请求头名称掩码外不做其他脱敏：

- 不实现正则脱敏、JSON 键名脱敏或字段白名单投影；
- 请求参数、查询参数、path、host、URL、响应体、错误文本和 panic 值均原样记录；
- 签名 URL 不记录 query（包括临时凭证参数），其请求与响应日志中的 `query` 字段省略；
- 配置、业务对象日志由调用处决定记录哪些简单字段，不假定 Logger 自动识别秘密，也不引入通用递归脱敏框架。

残余风险明确接受：第三方错误回显、URL 或错误文本中可能包含的凭证，以及 panic 值中的内容，都按原样进入日志；不通过替换错误文本或通用脱敏来规避，应通过不记录签名 URL query、不主动打印含秘密的完整对象、限制依赖调用范围来控制。

## 6. 验证

捕获生产记录器的 JSON 输出，验证以下适用行为：

- 所有日志为单行 JSON；`msg` 仅出现固定大写枚举常量，事件种类通过常量集中声明，动态内容只出现在字段。
- 在启动和业务处理中模拟阻塞，确认解除阻塞前已能从 `STAGE_STARTED` 定位当前步骤，结束后能查到 `STAGE_COMPLETED` 耗时。让后续必需步骤异常失败，确认只有一条 ERROR，包含失败步骤、原始原因和计入前序步骤的流程总耗时。
- 正常响应、无正文响应、预期 4xx 各有一条 INFO `REQUEST_COMPLETED` 日志；path、status 和非负 duration_ms 正确，日志与指标计时范围一致。size 累计写入返回的字节数，部分写入只计实际返回的数量，HEAD、204、304 为 0。
- 5xx、panic、响应提交后失败产生一次包含故障详情的 ERROR 完成日志；保留实际状态，未提交中断不伪造 200；客户端取消不误报故障。错误文本原样输出，不出现正则掩码或字段删除。
- 最终边界的 ERROR 包含模块、原始原因链、关联 ID 和边界调用处 source，并带依赖诊断字段（`call_id`、`upstream_status`、`upstream_duration_ms`、`upstream_request_id`、`upstream_error_code`、`error_cause`）；panic 的 stack 能定位实际故障。下层不重复记录，HTTP 完成事件同时包含故障详情，独立失败聚合时原因均保留；正常关闭不记 ERROR。
- 公共字段完整，级别过滤有效，不输出 outcome；请求 ID 能关联业务、访问及依赖日志。
- 第三方每次尝试成对产生 `DEPENDENCY_REQUEST` 与 `DEPENDENCY_RESPONSE`，`call_id` 唯一且同一次重试链路共用、`attempt` 从 1 递增；字段含 method/host/path/query/request_bytes、status/duration_ms/response_complete/response_bytes，不含 `dependency` 和 `operation`。重试中间失败与最终失败可关联，最终失败只由边界记录一次 ERROR。
- 成功响应不记录 `response_body`；失败响应记录原始正文，覆盖 16 KiB 截断边界与多字节字符、二进制/文件 `response_omitted` 及原因、失败响应体读取 100ms 超时；核对 status、error、response_complete，日志不改变请求、响应读取和资源关闭语义。
- 取消、超时、解码失败、上游业务码失败后，错误链保持 `errors.Is/As`、重试和取消语义，终态日志或取消日志仍带 `call_id` 及已知上游诊断。
- 敏感请求头名值均为 `*******`，非敏感头保留原值；签名 URL 的 query 凭证不出现在请求或响应日志中；错误文本、响应体按约定原样记录，不出现额外脱敏或白名单裁剪。
- 实际使用连接接管时，连接保持打开期间即生成握手完成日志，耗时与 HTTP 指标一致，后续关闭不重复生成 HTTP 完成日志。正常断开及正常停机关闭记 INFO，异常断开记 ERROR；同一连接仅有一条关闭日志，能关联握手与业务日志。

具体要求以本规范为准。
