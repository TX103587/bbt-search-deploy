# 素材目录

原始视频和字幕**不要提交到 Git**。把文件放到这里后，再用导入脚本写入数据库。

## 命名规范

```txt
assets/raw/videos/S01E01.mp4
assets/raw/subtitles/S01E01.en.srt
assets/raw/subtitles/S01E01.zh.srt
```

也支持当前文件名：

```txt
assets/raw/subtitles/SHDBZ S01E01-EN.srt
assets/raw/subtitles/SHDBZ S01E01.srt
```

## 存储分工

- **Supabase PostgreSQL**：剧集 / 字幕 / 片段元数据
- **Cloudflare R2**（本地可用 MinIO）：视频文件  
  对象路径示例：`videos/the-big-bang-theory/S01E01.mp4`

## 环境变量

`.env` 需配置：

- `DATABASE_URL` / `DIRECT_URL`
- `S3_ENDPOINT` / `S3_BUCKET` / `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY` / `S3_PUBLIC_BASE_URL`

R2 示例：

```env
S3_ENDPOINT=https://<account-id>.r2.cloudflarestorage.com
S3_REGION=auto
S3_BUCKET=tv-assets
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...
S3_PUBLIC_BASE_URL=https://assets.your-domain.com
```

## 导入命令

```bash
# 一键：上传视频到 R2 + 写入 Episode/SubtitleLine
npx tsx scripts/import-raw-episode.ts --code S01E01 --title "Pilot"

# 仅上传视频
npx tsx scripts/upload-video.ts --code S01E01

# 仅导入字幕
npx tsx scripts/import-subtitles.ts --code S01E01
```
