# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，15403 字节，SHA-256 `da6def8b4e7d94e6707f7b3fbc53fe89a0e08c3e9eecab14e2161a8668d8335e`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 20540 个字符的 base64 串；`base64.b64decode(...)` 后应为 15403 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `caeec247b8e9280506b878d19c0975a06bd8560076a4413c499788da259f5d8a` | 6000 | `1921b2dba4f510d058b7f0435b193087edaf3f671bda88e6e527f8521742072c` |
| `part02.txt` | 8000 | `727fe3aa548df9515ccb9ab5da27a67de5f74176ad7ff01eb895fd6579fb97d7` | 6000 | `3ef87ec15a52a43c82363e06b239f00a82e8ebce63bdb847392e6c100b2d0c47` |
| `part03.txt` | 4540 | `cd6e3e8c03f33a899fd2b2bed5fc1f296201835f923e40eb22f6bb2d9fe56d08` | 3403 | `0d6cc309e8787256ff1654b3df755a3415ad2da53bac65335a7a7aad5ef5d265` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "caeec247b8e9280506b878d19c0975a06bd8560076a4413c499788da259f5d8a", "decoded_bytes": 6000, "decoded_sha256": "1921b2dba4f510d058b7f0435b193087edaf3f671bda88e6e527f8521742072c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "727fe3aa548df9515ccb9ab5da27a67de5f74176ad7ff01eb895fd6579fb97d7", "decoded_bytes": 6000, "decoded_sha256": "3ef87ec15a52a43c82363e06b239f00a82e8ebce63bdb847392e6c100b2d0c47"}, {"part": "part03.txt", "chars": 4540, "text_sha256": "cd6e3e8c03f33a899fd2b2bed5fc1f296201835f923e40eb22f6bb2d9fe56d08", "decoded_bytes": 3403, "decoded_sha256": "0d6cc309e8787256ff1654b3df755a3415ad2da53bac65335a7a7aad5ef5d265"}]
```

