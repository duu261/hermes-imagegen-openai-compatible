# hermes-imagegen-openai-compatible

[English](README.md) | [Tiếng Việt](README.vi.md) | 简体中文

> 本译文可能落后于英文版。如有出入，以 [README.md](README.md) 为准。

通过你自己的网关为 [Hermes Agent](https://github.com/NousResearch/hermes-agent) 提供 GPT Image：
[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)（CPA）、[New API](https://github.com/QuantumNous/new-api)，
或任何支持 OpenAI Images API（`/v1/images/generations` 和 `/v1/images/edits`）的服务器。

它以 `openai-compatible` 图像 provider 的身份接入标准的 `image_generate` 工具。聊天路由、
`OPENAI_BASE_URL`、`OPENAI_API_KEY` 以及 Hermes 的其他所有子系统都保持不变。

## 你需要这个插件吗？

Hermes 自带的 `openai` 图像 provider 也支持自定义端点（`image_gen.openai.base_url` 加
`image_gen.openai.key_env`）。如果你直接调用 OpenAI，或者网关的行为与 OpenAI 完全一致，请使用
自带的 provider。

当你的图像请求经过 CPA 或 New API 时，使用本插件：

- **理解网关的错误信息。** HTTP 状态码和网关自身的错误消息会返回给模型，并附带常见网关故障的
  提示（Cloudflare `1010`、`524` 超时、渠道被禁用、`/v1` 根路径错误）。缺失的参考图片会在发送
  请求之前以 `io_error` 报告并附上路径，这样模型会重新生成，而不是盲目重试。
- **请求尺寸与返回尺寸对比。** 结果包含 `requested_size`、`requested_quality` 以及解码得到的
  `output_size`，因为基于 Codex 的网关会自行决定尺寸。
- **网关定义的模型。** 网关提供的任何 model id（例如 CPA 后面的 Gemini 图像模型）都会原样发送，
  不附带这类渠道会拒绝的、仅适用于 GPT 的 `size` 和 `quality` 字段。
- **更严格的源图片加载。** 仅限 HTTPS，经过 Hermes 的 SSRF 防护（拒绝私有、CGNAT 和链路本地
  主机，连接时固定 IP），不跟随重定向，必须带有图片魔数，上限 50 MB。

## 安装

从 [Hermes 插件目录](https://hermes-agent.nousresearch.com/docs/plugins/openai-compatible)
安装（推荐）：

```bash
hermes plugins install openai-compatible
hermes plugins enable openai-compatible
```

这会安装目录维护者审核过的那个 commit。只有在目录中的固定版本被更新后，
`hermes plugins update openai-compatible` 才会升级到更新的版本。

之后重启正在运行的 gateway（`hermes gateway restart`）；新的 `hermes chat` 会话会直接加载它。

想用 `main` 上尚未发布的改动？请改为从 GitHub 安装。Hermes 会将其标记为未经审核的来源，
`hermes plugins update openai-compatible` 会拉取最新的 `main`：

```bash
hermes plugins install duu261/hermes-imagegen-openai-compatible
hermes plugins enable openai-compatible
```

## 配置

```bash
# 1. Select the provider and a model
hermes config set image_gen.provider openai-compatible
hermes config set image_gen.model gpt-image-2

# 2. Point it at your gateway's API root
hermes config set plugins.entries.openai-compatible.settings.base_url http://127.0.0.1:8317/v1
```

3. 将网关密钥以 `OPENAI_COMPAT_IMAGE_API_KEY` 的名字放入 `~/.hermes/.env`（安装提示会提供
   这一步）。如果密钥已经以其他名字存在，直接指向它，无需复制：

```bash
hermes config set plugins.entries.openai-compatible.settings.key_env MY_GATEWAY_KEY
```

| 设置项（`plugins.entries.openai-compatible.settings.*`） | 默认值 | 含义 |
|---|---|---|
| `base_url` | 无（必填） | 网关 API 根路径，通常以 `/v1` 结尾。HTTPS，或指向私有地址的明文 HTTP（见下文）。 |
| `key_env` | `OPENAI_COMPAT_IMAGE_API_KEY` | `.env` 中保存密钥的变量名。密钥为空表示无需密钥的本地网关。 |
| `quality` | `medium` | `auto`、`low`、`medium`、`high`、`xhigh` 或 `max`，发送给 GPT 图像模型。 |

模型取自 `image_gen.model`。质量后缀会覆盖该模型的 `quality` 设置：`gpt-image-2-high` 会发送
`model: gpt-image-2, quality: high`。

**切换模型。** Hermes 的 `image_generate` 工具没有 `model` 参数；配置的 `image_gen.model` 是唯一
的选择方式。要切换，请自行运行 `hermes config set image_gen.model <id>`，或让 agent 在调用
`image_generate` 之前通过其终端工具运行该命令。Hermes 每次调用都会重新读取配置，所以下一次生成
就会使用新模型，无需重启。该修改对整个 profile 生效，并一直保留直到再次设置。

| Model id | 发送方式 |
|---|---|
| `gpt-image-2`、`gpt-image-2.5`、`gpt-image-2.5-flare`、`gpt-image-2.5-sunburst`、`gpt-image-1`、`gpt-image-1.5` | model + 根据宽高比得出的 `size` + `quality` |
| 以上任一 id + `-low`/`-medium`/`-high`/`-xhigh`/`-max`/`-auto` | 基础模型 + 该质量 |
| 其他任何 id（例如你的网关提供的 Gemini 图像模型） | 仅 model，原样发送 |

宽高比映射为 `1536x1024`（横向）、`1024x1024`（方形）和 `1024x1536`（纵向）。

### 自托管网关的明文 HTTP

密钥以 bearer header 发送，因此 `base_url` 必须是 HTTPS，除非网关只能通过私有网络访问。当主机
**只**解析到以下地址时，才接受明文 `http://`：

| 网络 | 典型用途 |
|---|---|
| `127.0.0.0/8`、`::1` | 同一台机器上的 CPA |
| `10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16` | 局域网、Docker 服务名（`http://cpa:8317/v1`） |
| `100.64.0.0/10`、`fc00::/7` | Tailscale / CGNAT、IPv6 ULA |

其他一律拒绝：公网地址、链路本地 `169.254.0.0/16`（云元数据）、无法解析的主机名，以及解析结果中
哪怕只有一个公网地址的主机名。检查在准备每个请求时进行，针对的是主机当时解析出的地址。

## 网关说明

以下内容在真实线路上测得；你的网关版本可能不同，网关接受什么仍以网关本身为准。

### CLIProxyAPI（CPA）

- `base_url` 是 CPA 的监听地址，例如 `http://127.0.0.1:8317/v1`；密钥是 CPA 的 API key。
- 使用 Codex OAuth 账号时，精确的 id `gpt-image-1.5`、`gpt-image-2`、`gpt-image-2.5`、
  `gpt-image-2.5-flare` 和 `gpt-image-2.5-sunburst` 会直通到 ChatGPT 的图像后端。其他名称会变成
  一次带图像工具的 Responses 调用。
- Codex OAuth 无论请求何种质量，都大约以 medium 渲染，并自行选择尺寸（一次 `2048x2048` 请求返回了
  `1536x1024`）。在为更高档位付费之前，请对比 `requested_*` 与 `output_size`。原生 2K/4K 以及
  `xhigh`/`max` 需要走 API-key 线路。
- 返回的 `model` 只是回显请求的名称，并不能证明实际渲染的是哪个变体。
- CPA 提供的 Gemini 图像模型（例如通过 Antigravity 账号）同样可用：将其 id 设为 `image_gen.model`，
  发送时不带 `size`/`quality`。

### New API

- `base_url` 是你的 New API 站点根地址加 `/v1`；密钥是一个其分组可以使用图像渠道的 New API 令牌。
- 在上游支持 `/v1/images/generations`（编辑还需 `/v1/images/edits`）的渠道上启用图像模型。`404`
  或 "model not enabled" 错误会指出缺失的环节。
- 位于 Cloudflare 后面的站点可能会拦截默认的 HTTP 客户端特征（`403`，错误 `1010`）。插件会发送
  自己的 `User-Agent`；如果仍被拦截，请在 WAF 中放行。
- Cloudflare 会在约 125 秒时切断请求（`524`），而上游仍在继续渲染和计费。对于慢速、高质量的渲染，
  请将 `base_url` 指向绕过 CDN 的线路。

## 从 1.x 升级

1.x 从环境变量读取所有配置。2.0 仍将它们作为回退：未设置 `settings.base_url` 时使用
`OPENAI_COMPAT_IMAGE_BASE_URL`，未设置 `image_gen.model` 时使用 `OPENAI_COMPAT_IMAGE_MODEL`。
注意现在 `image_gen.model` 优先于 `OPENAI_COMPAT_IMAGE_MODEL`（在 1.x 中是环境变量优先）。
方便时请迁移到上面的设置并删除旧变量。

## 信任边界

只使用你信任的网关。当网关返回图像 `url` 而不是 `b64_json` 时，Hermes 会在运行 Hermes 的机器上
用其标准图像下载器下载该 URL，而该下载器并不限于公网地址。base64 输出会直接保存。你传入用于编辑的
源图片会经过本插件自己的受限加载器。

## 开发

```bash
PYTHONPATH=~/.hermes/hermes-agent python -m unittest discover -s tests -v
hermes plugins doctor . --ci
hermes plugins validate .
```

参见 [CHANGELOG.md](CHANGELOG.md) 和 [AGENTS.md](AGENTS.md)。

## 许可证

MIT
