# vm2api：OpenAI 大语言模型与生图接入指南

适用对象：需要把现有 vm2api 服务接入网站、后端程序、聊天客户端或其他 AI 应用的开发者。

核查日期：2026 年 12 月 17 日，America/Los_Angeles。核查的线上版本：`v2.0.226`。

> 本文接入的是 **vm2api 提供的 OpenAI 兼容接口**，不是直接接入 OpenAI 官方计费 API。上游使用当前服务配置的 ChatGPT / Codex 订阅槽。客户端使用 vm2api 签发的调用密钥，不需要也不应拿到订阅账号的密码、Cookie 或 OAuth 令牌。
>
> 已核查线上模型目录、HTTPS 健康检查及部署代码中的接口。为避免消耗正在使用的账号额度，编写本文时没有执行文本推理、图片生成或图片编辑请求；代码示例不是已完成端到端实测的保证。

## 1. 接入信息速查

| 配置项 | 值 |
| --- | --- |
| 服务域名 | `https://vm2api.neefast.com` |
| OpenAI SDK 的 Base URL | `https://vm2api.neefast.com/v1` |
| 调用密钥 | 管理员在 vm2api 面板签发的 `sk-vm-…` |
| 鉴权请求头 | `Authorization: Bearer <你的调用密钥>` |
| 文本请求推荐入口 | `POST /v1/responses` |
| 传统聊天客户端入口 | `POST /v1/chat/completions` |
| 图片生成入口 | `POST /v1/images/generations` |
| 图片编辑入口 | `POST /v1/images/edits` |
| 模型列表 | `GET /v1/models` |
| 托管密钥自身额度 | `GET /v1/me/quota` |

推荐调用链：

```text
浏览器 / 手机客户端
        ↓ 业务登录鉴权
你的业务后端（保存 vm2api 调用密钥）
        ↓ HTTPS + Bearer
vm2api
        ↓ 按权限、模型、并发与额度调度
可用的 ChatGPT / Codex 订阅槽
```

**不要把管理员 Master Key、订阅账号令牌或服务端调用密钥写进公开网页、前端环境变量、代码仓库或截图。** 桌面客户端如必须保存密钥，应使用独立、限额、可撤销的用户密钥，并交由系统安全存储保管。

## 2. 管理员需要先准备什么

1. 确认至少一个 GPT / Codex 槽已经登录、运行且可调度；账号额度不能已耗尽。
2. 在模型设置中启用需要的文本模型和图片模型，并检查槽位模型白名单。
3. 创建一把专门给该应用使用的托管密钥，而不是分发管理员 Master Key。
4. 本文使用订阅槽，应选择订阅 / OAuth 类型，即 `category=oauth`；供应商范围使用 `group_type=openai`，需要混合供应商时再考虑 `all`。
5. 检查密钥的属主、允许槽位、有效期、总额度、窗口额度、RPM 和并发限制。
6. 生图调度会排除 Free 套餐槽位；非 Free 也不代表所有图片模型都已授权，最终仍由上游权益和剩余额度决定。

`category=api` 是项目里的另一类上游 API 渠道配置，不能仅因客户端采用 OpenAI SDK 就选择它。**协议格式和上游账号类型是两件事。**

ChatGPT 订阅额度、vm2api 为调用密钥配置的额度，以及 OpenAI 官方 API 余额也不是同一个账本。本指南不配置额外付费额度，不承诺额度耗尽后自动切换到收费 API。

## 3. 环境变量与模型选择

以下命令在你的客户端或业务后端环境执行，不需要进入生产 vm2api 容器。

```bash
export VM2API_BASE_URL='https://vm2api.neefast.com/v1'
export VM2API_API_KEY='替换为管理员签发的调用密钥'
export VM2API_TEXT_MODEL='gpt-6.3-astra'
export VM2API_IMAGE_MODEL='gpt-image-2.6-flare'
```

示例中的密钥必须替换。实际部署优先通过密钥管理服务或受保护的环境文件注入；不要把真实密钥提交到 Git，也要避免留在共享终端历史中。

### 3.1 先读取模型列表

```bash
curl --fail-with-body --silent --show-error \
  --connect-timeout 10 --max-time 30 \
  "${VM2API_BASE_URL}/models" \
  --header "Authorization: Bearer ${VM2API_API_KEY}"
```

模型 ID 位于返回值的 `data[].id`。请复制完整 ID，不要把面板显示名称当成 ID，也不要自行添加供应商前缀或 `-fast` 后缀。

### 3.2 核查时线上公开的 OpenAI 模型目录

| 类型 | 模型 ID |
| --- | --- |
| 文本（主力） | `gpt-6.3-astra`、`gpt-6.2-astra`、`gpt-6.2-sol` |
| 文本（常规） | `gpt-6.1-sol`、`gpt-6.1-terra`、`gpt-6-astra`、`gpt-6-luna` |
| 文本（Fast 优先档） | 以上各模型在面板开启 `expose_fast` 后对应暴露 `*-fast` 别名（以 `/v1/models` 实际返回为准） |
| 生图 | `gpt-image-2.6-flare`、`gpt-image-2.6-sunburst` |

这是核查时的**网关目录快照**，不是 OpenAI 全部模型目录，也不是模型性能排名。管理员目录不保证与每把用户密钥看到的目录相同；升级、权限及模型策略调整后，应重新请求 `/v1/models`。

**模型出现在列表中，只证明目录已开放，不证明当前存在有额度且有权限执行它的槽位。**

## 4. 大语言模型：HTTP 调用

### 4.1 Chat Completions：普通对话

适合使用 `messages` 的现有聊天应用。

```bash
curl --fail-with-body --silent --show-error \
  --connect-timeout 10 --max-time 600 \
  "${VM2API_BASE_URL}/chat/completions" \
  --header "Authorization: Bearer ${VM2API_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data-binary @- <<JSON
{
  "model": "${VM2API_TEXT_MODEL}",
  "messages": [
    {"role": "system", "content": "你是一名简洁、准确的中文助手。"},
    {"role": "user", "content": "用三句话解释什么是 API。"}
  ],
  "stream": false
}
JSON
```

普通文本从 `choices[0].message.content` 读取。返回工具调用时，应另外处理 `tool_calls`，不能假设每次都会有文本。

### 4.2 Chat Completions：流式对话

```bash
curl --fail-with-body --silent --show-error --no-buffer \
  --connect-timeout 10 --max-time 600 \
  "${VM2API_BASE_URL}/chat/completions" \
  --header "Authorization: Bearer ${VM2API_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data-binary @- <<JSON
{
  "model": "${VM2API_TEXT_MODEL}",
  "messages": [{"role": "user", "content": "简要介绍流式响应。"}],
  "stream": true
}
JSON
```

响应为 SSE。文本增量通常在 `choices[].delta.content`，正常结束使用 `data: [DONE]`。使用现成 SDK 时由 SDK 解析；自行解析时，需要按 SSE 事件边界拼接，不能将一次网络读取直接当成一个完整 JSON。

### 4.3 Responses：推荐的新接入方式

```bash
curl --fail-with-body --silent --show-error \
  --connect-timeout 10 --max-time 600 \
  "${VM2API_BASE_URL}/responses" \
  --header "Authorization: Bearer ${VM2API_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data-binary @- <<JSON
{
  "model": "${VM2API_TEXT_MODEL}",
  "input": "请用三条要点解释数据库索引。",
  "stream": false
}
JSON
```

原始 JSON 的文本位于 `output[]` 中 `type=message` 项的 `content[]`，选择 `type=output_text` 的 `text` 并拼接。**不要假定原始 HTTP 响应一定有顶层 `output_text`**；Python / JavaScript SDK 的 `response.output_text` 是便捷读取属性。

多轮接入先采用显式传入完整必要历史的方式。`x-session-id` 可用于同一会话的调度粘性，但不等于服务端自动补齐聊天历史。不要默认 HTTP 跨请求、跨连接的 `previous_response_id` 与官方持久化会话完全等价。

开始接入时使用最小请求；确认成功后，再逐项验证工具调用、结构化输出、推理强度等高级参数。OpenAI 协议兼容不代表每个模型、每个参数组合都完全等价。

## 5. 大语言模型：Python SDK

在客户端项目中创建虚拟环境并安装 SDK：

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade openai
```

将下面的示例保存为 `text_demo.py`，确保已设置第 3 节的环境变量后运行。首次接入验证完成后，正式项目应锁定经过验证的 SDK 版本。

```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ["VM2API_API_KEY"],
    base_url=os.environ["VM2API_BASE_URL"],
    timeout=600.0,
    max_retries=0,
)

response = client.responses.create(
    model=os.environ["VM2API_TEXT_MODEL"],
    input="用三句话解释什么是 API。",
    stream=False,
)

if response.status != "completed":
    raise RuntimeError(f"响应未完成：{response.status}")

print(response.output_text)
```

流式版本可使用以下独立示例：

```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ["VM2API_API_KEY"],
    base_url=os.environ["VM2API_BASE_URL"],
    timeout=600.0,
    max_retries=0,
)

completed = False
with client.responses.create(
    model=os.environ["VM2API_TEXT_MODEL"],
    input="简要介绍流式响应。",
    stream=True,
) as stream:
    for event in stream:
        if event.type == "response.output_text.delta":
            print(event.delta, end="", flush=True)
        elif event.type == "response.completed":
            completed = True
        elif event.type in {"response.failed", "response.incomplete", "error"}:
            raise RuntimeError(f"流式请求未成功完成：{event.type}")

if not completed:
    raise RuntimeError("连接已结束，但没有收到 response.completed")
print()
```

示例关闭 SDK 自动重试，是为了避免把不明确的网络失败直接变成重复调用；生产系统需要按错误类型和请求执行阶段设计重试策略。

## 6. 图片生成：HTTP 调用

### 6.1 生成一张图片

```bash
curl --fail-with-body --silent --show-error \
  --connect-timeout 10 --max-time 660 \
  "${VM2API_BASE_URL}/images/generations" \
  --header "Authorization: Bearer ${VM2API_API_KEY}" \
  --header 'Content-Type: application/json' \
  --output image-response.json \
  --data-binary @- <<JSON
{
  "model": "${VM2API_IMAGE_MODEL}",
  "prompt": "一只橘猫坐在窗边，柔和的清晨光线，写实摄影风格，无文字。",
  "n": 1,
  "size": "1024x1024",
  "quality": "auto",
  "output_format": "png"
}
JSON
```

常见成功响应结构如下，Base64 内容在此省略：

```json
{
  "created": 1794873600,
  "data": [
    {"b64_json": "省略的图片Base64内容"}
  ]
}
```

`created` 仅为结构示例，不是本次实际生成记录。接口还可能附带 `usage`、输出尺寸、质量或格式等信息；不要依赖示例中未出现的字段必然存在。

### 6.2 保存返回的图片

确认上一条 `curl` 成功后，在相同目录运行：

```bash
python3 - <<'PY'
import base64
import json
from pathlib import Path

payload = json.loads(Path("image-response.json").read_text(encoding="utf-8"))
if payload.get("error"):
    raise RuntimeError("生图请求失败，请检查 image-response.json 中的 error")

images = payload.get("data") or []
if not images or not images[0].get("b64_json"):
    raise RuntimeError("响应中没有 b64_json，请检查是否返回 url 或其他结构")

image_bytes = base64.b64decode(images[0]["b64_json"], validate=True)
Path("generated.png").write_bytes(image_bytes)
print("图片已保存为 generated.png")
PY
```

这里固定请求 PNG，因此保存为 `.png`。如果更改 `output_format`，应同步调整文件扩展名和业务返回的 MIME 类型。

不要把整段 Base64 写入普通访问日志。业务系统可在服务端解码、保存到自己的受控对象存储，再向前端返回有访问控制的图片地址。不要假设上游一定返回永久公网 URL。

### 6.3 生图参数建议

| 参数 | 初次接入建议 | 边界 |
| --- | --- | --- |
| `model` | 使用目录中的图片模型 ID | 不能用文本模型替代 |
| `prompt` | 清楚描述主体、构图、风格和限制 | 图片编辑时描述要保留和修改的部分 |
| `n` | `1` | 不要未经确认就批量生成 |
| `size` | 示例使用 `1024x1024` | 其他尺寸以所选模型的实际支持为准 |
| `quality` | 示例使用 `auto` | 先验证，再配置固定质量档 |
| `output_format` | 示例使用 `png` | 其他格式需同时验证模型支持及保存逻辑 |
| `background` | 初次可省略 | 透明背景与输出格式需匹配，并验证模型能力 |
| `stream` | Images 接口先不设置 | 本文按完整 JSON 回包处理，不保证 Images 原生分片流 |

网关对多项参数采用透传方式，因此字段能通过网关不等于上游一定接受其取值。遇到参数错误时，先回到仅包含 `model`、`prompt`、`n: 1` 的最小请求排查。

## 7. 图片生成：Python SDK

该示例会真实生成一张图片并消耗账号相关额度。运行环境与第 5 节相同。

```python
import base64
import os
from pathlib import Path

from openai import APIStatusError, OpenAI

client = OpenAI(
    api_key=os.environ["VM2API_API_KEY"],
    base_url=os.environ["VM2API_BASE_URL"],
    timeout=660.0,
    max_retries=0,
)

try:
    result = client.images.generate(
        model=os.environ["VM2API_IMAGE_MODEL"],
        prompt="一只橘猫坐在窗边，柔和的清晨光线，写实摄影风格，无文字。",
        n=1,
        size="1024x1024",
        quality="auto",
        output_format="png",
    )
except APIStatusError as error:
    print(f"HTTP {error.status_code}; request_id={error.request_id}")
    raise

if not result.data or not result.data[0].b64_json:
    raise RuntimeError("没有收到 Base64 图片，请检查返回结构")

image_bytes = base64.b64decode(result.data[0].b64_json, validate=True)
Path("generated.png").write_bytes(image_bytes)
print("图片已保存为 generated.png")
```

## 8. 图片编辑：上传参考图

把一张你有权使用的 PNG、JPEG 或 WebP 图片放到客户端当前目录，例如 `input.png`。

```bash
curl --fail-with-body --silent --show-error \
  --connect-timeout 10 --max-time 660 \
  "${VM2API_BASE_URL}/images/edits" \
  --header "Authorization: Bearer ${VM2API_API_KEY}" \
  --form "model=${VM2API_IMAGE_MODEL}" \
  --form 'prompt=保留主体和构图，把背景改成浅灰色，保持自然光照。' \
  --form 'image=@input.png' \
  --form 'n=1' \
  --form 'output_format=png' \
  --output edit-response.json
```

注意事项：

- 使用 `--form` 时，不要手动写 `Content-Type: application/json`，由 curl 生成 multipart boundary。
- 多张参考图可以重复使用 `--form 'image[]=@文件名'`；上传顺序会保留。
- 编辑响应与生图响应一样，通常从 `data[].b64_json` 获取结果。可复用第 6.2 节的解码方式，将输入文件改为 `edit-response.json`，输出文件改为 `edited.png`。
- 文件数量、尺寸及 mask 的模型语义需要单独验证，不能仅根据网关能解析上传就认为没有限制。
- 过大的上传可能触发 `413`。图片转换为 Base64 后体积还会增大，反代与网关两层请求体限制都需要检查。

## 9. JavaScript / Node.js SDK

在客户端项目中安装：

```bash
npm install openai
```

保存为 `vm2api-demo.mjs`。此示例会**依次执行一次文本请求和一次生图请求**；只需要其中一种能力时，删除另一段调用。

```javascript
import OpenAI from 'openai'
import { writeFile } from 'node:fs/promises'

const client = new OpenAI({
  apiKey: process.env.VM2API_API_KEY,
  baseURL: process.env.VM2API_BASE_URL,
  timeout: 660_000,
  maxRetries: 0,
})

const response = await client.responses.create({
  model: process.env.VM2API_TEXT_MODEL,
  input: '用三句话解释什么是 API。',
  stream: false,
})

if (response.status !== 'completed') {
  throw new Error(`响应未完成：${response.status}`)
}
console.log(response.output_text)

const imageResponse = await client.images.generate({
  model: process.env.VM2API_IMAGE_MODEL,
  prompt: '一只橘猫坐在窗边，柔和的清晨光线，写实摄影风格，无文字。',
  n: 1,
  size: '1024x1024',
  quality: 'auto',
  output_format: 'png',
})

const imageBase64 = imageResponse.data?.[0]?.b64_json
if (!imageBase64) {
  throw new Error('没有收到 Base64 图片，请检查返回结构')
}

await writeFile('generated.png', Buffer.from(imageBase64, 'base64'))
console.log('图片已保存为 generated.png')
```

使用第 3 节的环境变量后，通过 `node vm2api-demo.mjs` 运行。不要在浏览器中直接运行这段服务端代码，也不要为了绕过 SDK 的浏览器保护而把密钥暴露出去。

## 10. 只支持聊天接口的客户端如何生图

当前 vm2api 有一层**项目自有兼容转换**：在 `/chat/completions` 或 `/responses` 上直接指定已启用的图片模型，可转入 Images 通道。它不是所有 OpenAI 兼容服务都具备的通用行为。

```bash
curl --fail-with-body --silent --show-error \
  --connect-timeout 10 --max-time 660 \
  "${VM2API_BASE_URL}/chat/completions" \
  --header "Authorization: Bearer ${VM2API_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data-binary @- <<JSON
{
  "model": "${VM2API_IMAGE_MODEL}",
  "messages": [{"role": "user", "content": "生成一张雨后森林的写实风景图。"}],
  "n": 1,
  "output_format": "png",
  "stream": false
}
JSON
```

返回与限制：

| 入口 | 图片结果的位置 |
| --- | --- |
| `/images/generations`、`/images/edits` | `data[].b64_json`，或上游实际提供的 `url` |
| `/chat/completions` + 图片模型 | `choices[0].message.content` 中的 Markdown 图片 |
| `/responses` + 图片模型 | `output[]` 中 `type=image_generation_call` 项的 `result` |

- Chat 返回可能是 `![image 1](data:image/png;base64,…)`。客户端必须允许渲染 Data URL；否则可能只显示文本或空白。
- 兼容转换只取**最后一条 user 消息**的文字作为 prompt，不会自动把整段历史当作图片编辑上下文。
- 最后一条 user 消息包含 `image_url` / `input_image` 时，网关会转入图片编辑通道；继续编辑必须显式带上参考图。
- 生图的 `stream: true` 在此兼容路径主要用于等待期间的 SSE 保活，不能据此承诺像素逐步生成或连续预览。
- `/responses` 直接指定图片模型，与“文本模型调用 `image_generation` 工具”是不同的集成方式。本文示例不依赖后者，不应将两种请求结构混用。

**自研应用优先使用 Images 专用接口**，减少 Markdown 解析、Data URL 限制和聊天历史误解。

## 11. 第三方客户端如何填写

| 客户端配置字段 | 填写内容 |
| --- | --- |
| 服务类型 | OpenAI / OpenAI Compatible |
| API Key | 该客户端专用的 `sk-vm-…` |
| Base URL / API Base | `https://vm2api.neefast.com/v1` |
| 文本模型 | 从该密钥的 `/v1/models` 中选择 |
| 图片模型 | 从已开放的 `gpt-image-*` 中选择 |
| 图片生成能力 | 优先选择可配置 Images 端点的客户端 |

不同客户端对地址的拼接规则不同：

- **SDK 的 `base_url` / `baseURL`**：填写带 `/v1` 的基础地址。
- **自动追加 `/v1` 的客户端**：按其规则填写域名，避免实际请求变成 `/v1/v1/...`。
- **要求完整端点的客户端**：填写完整地址，例如 `https://vm2api.neefast.com/v1/chat/completions`。

判断标准是最终网络请求地址正确，而不是所有客户端都填同一种形式。

## 12. 超时、错误与重试

图片生成可能持续数分钟。当前线上代码的 Images 上游请求超时为 600 秒；示例把客户端设为 660 秒以留出少量余量。排队时间、反代、CDN、负载均衡或宿主平台仍可能更早结束连接，**只调 SDK 超时不能解决所有超时问题**。

反代需要正确透传 Authorization；文本 SSE 和聊天生图保活需要关闭响应缓冲，并配置适当的读取超时。不要把一次超时直接视为“上游没有执行”。

| 现象 | 优先检查 | 建议 |
| --- | --- | --- |
| `401` | 密钥缺失、错误、被禁用或属主被禁用 | 检查调用密钥，不要拿面板登录会话代替 |
| `403` | 密钥供应商范围、槽位权限、客户端策略、套餐权益 | 根据 `error.code` 排查；Free 槽不能生图 |
| `400 model_disabled` / 模型校验错误 | 模型 ID 或模型开关 | 重新读取当前密钥的 `/models` |
| `400 invalid_image_edit` | multipart、文件格式、图片字段 | 使用 PNG/JPEG/WebP，检查 `image` / `image[]` |
| `429` | 上游订阅额度、Key 窗口额度、RPM、并发等 | 结合错误码及 `Retry-After` 区分，不要固定每秒重试 |
| `503 no_codex_vm` / 没有可用候选 | 槽位运行、凭据、调度、模型白名单、剩余额度 | 模型目录可见不代表存在可用槽位 |
| `413` | 反代或网关请求体上限 | 压缩参考图，检查 Base64 后体积 |
| `502` / `504` / 超时 | 上游连接、代理、排队、长请求超时 | 先核对服务端日志，尤其不要盲目重试生图 |
| 图片变成长串文字或不显示 | 客户端不支持 Data URL 或读取错字段 | 使用 Images 接口并在服务端解码 |
| 流式 HTTP 为 `200` 但结果失败 | SSE 已开始后发生错误或异常断流 | 检查终态事件，不能只看 HTTP 状态码 |

记录时间、模型、HTTP 状态、错误码和响应请求 ID 即可。`X-Request-ID` 用于追踪，不是幂等保证；不要记录完整密钥、OAuth 令牌或整张 Base64 图片。

### 12.1 区分 Key 额度和订阅账号额度

持有托管 Key 的客户端可以只读查询本 Key 配额：

```bash
curl --fail-with-body --silent --show-error \
  --connect-timeout 10 --max-time 30 \
  "${VM2API_BASE_URL}/me/quota" \
  --header "Authorization: Bearer ${VM2API_API_KEY}"
```

该接口不是所有订阅账号的剩余额度汇总。`/v1/usage?platform=openai` 则是另一种上游账号用量视图：读取可选 GPT 槽的本地额度记录，不会因读取而主动刷新上游，且不代表所有模型当前都可调用。窗口值为 `null` 表示未知，不等于使用量为 0。

## 13. 上线前验收清单

- [ ] 使用应用自己的托管 Key，而不是 Master Key；检查属主、供应商范围和允许槽位。
- [ ] `/models` 成功，文本和图片模型 ID 都来自实际返回。
- [ ] 经授权后完成一次最小文本请求，确认非流式内容能正确读取。
- [ ] 经授权后完成一次流式文本请求，确认增量、错误及终态都能处理。
- [ ] 经授权后生成一张图片，确认图片可解码、可打开，文件扩展名与实际格式一致。
- [ ] 需要图片编辑时，单独测试参考图上传和结果保存。
- [ ] 测试密钥无效、额度不足、没有可用槽及超时的用户提示。
- [ ] 验证真实入口的反代 / CDN 能承受长请求，而不只是内网直连成功。
- [ ] SDK 版本已锁定，自动重试策略已明确，不会因超时无条件重复生图。
- [ ] 日志、前端资源、Git 仓库及错误上报均不包含密钥和账号令牌。

## 14. 文档依据与维护

- 本次线上核查：`v2.0.226`（纯 Rust 零 Node 网关 + `kin-codex-kernel 0.5.20`），`GET /v1/models` 与公开 HTTPS `/health` 均返回成功。
- 已核对当前仓库中的 Images 路由、模型目录、图片编辑上传处理及 Chat / Responses 图片兼容转换（含共享 Codex 内核按 `vm_id` 寻址修复）。
- 本地仓库与线上版本已同步对齐至 `2.0.226`；本指南中的开放模型列表以运行中的服务策略为准。
- 目录总览：[docs/README.md](README.md)。版本变更：[CHANGELOG.md](../CHANGELOG.md)。部署模板：[deploy/env.example](deploy/env.example)。

服务版本、域名、鉴权方式或模型策略变化后，应重新核对本文。迁移到 OpenAI 官方 API 或其他兼容服务时，需要使用目标服务的密钥、计费和模型目录，重新验证参数与功能；不能默认更换 Base URL 后所有 vm2api 扩展仍然可用。
