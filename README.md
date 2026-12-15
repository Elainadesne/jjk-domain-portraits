# originals 分支：收图原图存档

收图原图（含候选稿）转成**无损 webp** 留底，`sources.json` 记每张的源文件名、sha256、尺寸和体积。

- 这个分支不打 tag，前端不引用；前端用的是 main 上按 tag 发布的有损 webp。
- 由卡仓库 `scripts/archive_jjk_originals.py` 生成，只增不删。
- 需要重新处理时，把这里的 webp 转回 png 放进收图目录即可（无损，像素一致）。
