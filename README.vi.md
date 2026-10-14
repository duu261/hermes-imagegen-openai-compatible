# hermes-imagegen-openai-compatible

[English](README.md) | Tiếng Việt | [简体中文](README.zh-CN.md)

> Bản dịch này có thể chậm hơn bản tiếng Anh. Khi có khác biệt, [README.md](README.md) là bản chuẩn.

GPT Image cho [Hermes Agent](https://github.com/NousResearch/hermes-agent) qua gateway của chính bạn:
[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (CPA), [New API](https://github.com/QuantumNous/new-api),
hoặc bất kỳ máy chủ nào hỗ trợ OpenAI Images API (`/v1/images/generations` và `/v1/images/edits`).

Plugin gắn vào tool `image_generate` tiêu chuẩn dưới dạng image provider `openai-compatible`. Định
tuyến chat, `OPENAI_BASE_URL`, `OPENAI_API_KEY` và mọi hệ thống con khác của Hermes giữ nguyên.

## Bạn có cần plugin này không?

Hermes đi kèm một image provider `openai` cũng chấp nhận endpoint tùy chỉnh
(`image_gen.openai.base_url` cùng `image_gen.openai.key_env`). Nếu bạn gọi thẳng OpenAI, hoặc một
gateway hoạt động y hệt OpenAI, hãy dùng provider đi kèm.

Dùng plugin này khi ảnh của bạn đi qua CPA hoặc New API:

- **Lỗi có nhận biết gateway.** Mã trạng thái HTTP và thông báo riêng của gateway được trả về cho mô hình,
  kèm gợi ý cho các lỗi gateway thường gặp (Cloudflare `1010`, timeout `524`, kênh bị tắt, sai gốc
  `/v1`). Ảnh tham chiếu bị thiếu được báo là `io_error` kèm đường dẫn trước khi gửi request, để mô
  hình tạo lại thay vì thử lại mù quáng.
- **Kích thước yêu cầu so với kích thước trả về.** Kết quả có `requested_size`, `requested_quality`
  và `output_size` đã giải mã, vì các gateway dùng Codex phía sau tự chọn kích thước.
- **Mô hình do gateway định nghĩa.** Mọi model id mà gateway phục vụ (ví dụ một mô hình ảnh Gemini
  sau CPA) được gửi nguyên văn, không kèm các trường `size` và `quality` chỉ dành cho GPT mà các kênh
  đó từ chối.
- **Nạp ảnh nguồn chặt chẽ hơn.** Chỉ HTTPS, qua bộ chặn SSRF của Hermes (từ chối host private,
  CGNAT và link-local, ghim IP lúc kết nối), không theo redirect, bắt buộc magic bytes của ảnh, giới
  hạn 50 MB.

## Cài đặt

Từ [danh mục plugin Hermes](https://hermes-agent.nousresearch.com/docs/plugins/openai-compatible)
(khuyên dùng):

```bash
hermes plugins install openai-compatible
hermes plugins enable openai-compatible
```

Cách này cài đúng commit mà người duy trì danh mục đã review. `hermes plugins update openai-compatible`
chỉ chuyển lên bản mới hơn sau khi mã ghim trong danh mục được nâng.

Sau đó khởi động lại gateway đang chạy (`hermes gateway restart`); các phiên `hermes chat` mới nhận
plugin ngay.

Muốn dùng các thay đổi chưa phát hành trên `main`? Hãy cài từ GitHub. Hermes đánh dấu đây là nguồn
chưa được review, và `hermes plugins update openai-compatible` sẽ kéo `main` mới nhất:

```bash
hermes plugins install duu261/hermes-imagegen-openai-compatible
hermes plugins enable openai-compatible
```

## Cấu hình

```bash
# 1. Select the provider and a model
hermes config set image_gen.provider openai-compatible
hermes config set image_gen.model gpt-image-2

# 2. Point it at your gateway's API root
hermes config set plugins.entries.openai-compatible.settings.base_url http://127.0.0.1:8317/v1
```

3. Đặt key của gateway vào `~/.hermes/.env` với tên `OPENAI_COMPAT_IMAGE_API_KEY` (lời nhắc khi cài
   sẽ đề nghị việc này). Đã có key dưới tên khác? Trỏ tới tên đó thay vì sao chép:

```bash
hermes config set plugins.entries.openai-compatible.settings.key_env MY_GATEWAY_KEY
```

| Thiết lập (`plugins.entries.openai-compatible.settings.*`) | Mặc định | Ý nghĩa |
|---|---|---|
| `base_url` | không có (bắt buộc) | Gốc API của gateway, thường kết thúc bằng `/v1`. HTTPS, hoặc HTTP không mã hóa tới địa chỉ private (xem bên dưới). |
| `key_env` | `OPENAI_COMPAT_IMAGE_API_KEY` | Tên biến trong `.env` chứa key. Key rỗng = gateway cục bộ không cần key. |
| `quality` | `medium` | `auto`, `low`, `medium`, `high`, `xhigh` hoặc `max`, gửi cho các mô hình ảnh GPT. |

Mô hình lấy từ `image_gen.model`. Hậu tố chất lượng ghi đè thiết lập `quality` cho mô hình đó:
`gpt-image-2-high` gửi `model: gpt-image-2, quality: high`.

**Đổi mô hình.** Tool `image_generate` của Hermes không có tham số `model`; `image_gen.model` đã cấu
hình là bộ chọn duy nhất. Để đổi, tự chạy `hermes config set image_gen.model <id>`, hoặc để agent
chạy lệnh đó từ tool terminal trước khi gọi `image_generate`. Hermes đọc lại cấu hình ở mỗi lần gọi,
nên lần tạo ảnh tiếp theo dùng mô hình mới mà không cần khởi động lại. Thay đổi áp dụng cho cả
profile và giữ nguyên cho tới khi đặt lại.

| Model id | Gửi dưới dạng |
|---|---|
| `gpt-image-2`, `gpt-image-2.5`, `gpt-image-2.5-flare`, `gpt-image-2.5-sunburst`, `gpt-image-1`, `gpt-image-1.5` | model + `size` theo tỉ lệ khung hình + `quality` |
| Bất kỳ id nào ở trên + `-low`/`-medium`/`-high`/`-xhigh`/`-max`/`-auto` | mô hình gốc + chất lượng đó |
| Mọi id khác (ví dụ một mô hình ảnh Gemini mà gateway của bạn cung cấp) | chỉ model, nguyên văn |

Tỉ lệ khung hình ánh xạ thành `1536x1024` (ngang), `1024x1024` (vuông) và `1024x1536` (dọc).

### HTTP không mã hóa cho gateway tự host

Key được gửi dưới dạng bearer header, nên `base_url` phải là HTTPS, trừ khi gateway chỉ truy cập được
qua mạng private. Chỉ chấp nhận `http://` không mã hóa khi host phân giải **duy nhất** ra:

| Mạng | Trường hợp thường gặp |
|---|---|
| `127.0.0.0/8`, `::1` | CPA trên cùng máy |
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | LAN, tên service Docker (`http://cpa:8317/v1`) |
| `100.64.0.0/10`, `fc00::/7` | Tailscale / CGNAT, IPv6 ULA |

Mọi trường hợp khác bị từ chối: địa chỉ public, link-local `169.254.0.0/16` (metadata của cloud),
hostname không phân giải được, và hostname có dù chỉ một địa chỉ phân giải là public. Việc kiểm tra
chạy khi chuẩn bị mỗi request, với các địa chỉ host phân giải ra tại thời điểm đó.

## Ghi chú về gateway

Các điểm sau được đo trên tuyến thật; phiên bản gateway của bạn có thể khác, và gateway vẫn là nguồn
chuẩn về những gì nó chấp nhận.

### CLIProxyAPI (CPA)

- `base_url` là listener của CPA, ví dụ `http://127.0.0.1:8317/v1`; key là một API key của CPA.
- Với tài khoản Codex OAuth, đúng các id `gpt-image-1.5`, `gpt-image-2`, `gpt-image-2.5`,
  `gpt-image-2.5-flare` và `gpt-image-2.5-sunburst` được chuyển thẳng tới backend ảnh của ChatGPT.
  Các tên khác trở thành một lời gọi Responses với tool tạo ảnh.
- Codex OAuth render ở mức khoảng medium bất kể chất lượng yêu cầu, và tự chọn kích thước (một
  request `2048x2048` trả về `1536x1024`). So sánh `requested_*` với `output_size` trước khi trả tiền
  cho mức cao hơn. 2K/4K gốc và `xhigh`/`max` cần tuyến API-key.
- `model` trả về chỉ lặp lại tên đã yêu cầu; nó không chứng minh biến thể nào đã render.
- Các mô hình ảnh Gemini do CPA phục vụ (ví dụ qua tài khoản Antigravity) cũng hoạt động: đặt id của
  chúng làm `image_gen.model` và chúng được gửi không kèm `size`/`quality`.

### New API

- `base_url` là gốc site New API của bạn cộng `/v1`; key là một token New API mà nhóm của nó dùng
  được kênh ảnh.
- Bật mô hình ảnh trên một kênh có upstream hỗ trợ `/v1/images/generations` (và `/v1/images/edits`
  để chỉnh sửa). Lỗi `404` hoặc "model not enabled" chỉ ra chỗ thiếu.
- Site đứng sau Cloudflare có thể chặn chữ ký HTTP client mặc định (`403`, lỗi `1010`). Plugin gửi
  `User-Agent` riêng; nếu vẫn bị chặn, hãy cho phép nó trong WAF.
- Cloudflare cắt request ở khoảng 125 giây (`524`) trong khi upstream vẫn tiếp tục render và tính
  phí. Với ảnh chất lượng cao render chậm, hãy trỏ `base_url` tới một tuyến không đi qua CDN.

## Nâng cấp từ 1.x

1.x đọc mọi thứ từ biến môi trường. 2.0 vẫn đọc chúng làm phương án dự phòng:
`OPENAI_COMPAT_IMAGE_BASE_URL` được dùng khi chưa đặt `settings.base_url`, và
`OPENAI_COMPAT_IMAGE_MODEL` khi chưa đặt `image_gen.model`. Lưu ý `image_gen.model` giờ thắng
`OPENAI_COMPAT_IMAGE_MODEL` (ở 1.x biến môi trường thắng). Hãy chuyển sang các thiết lập ở trên và
xóa các biến cũ khi tiện.

## Ranh giới tin cậy

Chỉ dùng gateway bạn tin tưởng. Khi gateway trả về `url` của ảnh thay vì `b64_json`, Hermes tải URL
đó từ máy chạy Hermes bằng bộ tải ảnh tiêu chuẩn, bộ này không bị giới hạn ở địa chỉ public. Output
base64 được lưu trực tiếp. Ảnh nguồn bạn đưa vào để chỉnh sửa đi qua bộ nạp hạn chế riêng của plugin.

## Phát triển

```bash
PYTHONPATH=~/.hermes/hermes-agent python -m unittest discover -s tests -v
hermes plugins doctor . --ci
hermes plugins validate .
```

Xem [CHANGELOG.md](CHANGELOG.md) và [AGENTS.md](AGENTS.md).

## Giấy phép

MIT
