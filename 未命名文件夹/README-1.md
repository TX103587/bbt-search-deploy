# TV Dialogue Search

电视剧台词素材搜索 MVP：关键词搜索双语台词，定位并预览视频片段。

## 技术栈

- Next.js App Router + TypeScript
- Tailwind CSS + shadcn/ui
- Prisma + Supabase PostgreSQL
- 对象存储：本地 MinIO / 生产 Cloudflare R2

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

```bash
cp .env.example .env
```

在 [Supabase](https://supabase.com) 创建项目后，于 **Project Settings → Database** 复制连接字符串，填入：

- `DATABASE_URL`（应用连接，生产建议用 pooler）
- `DIRECT_URL`（迁移用直连）

可选：填入 `NEXT_PUBLIC_SUPABASE_URL` / Anon Key（MVP 暂不强制）。

### 3. 同步数据库

```bash
npx prisma migrate dev --name init
```

在 Supabase Table Editor 中确认已创建 `Episode`、`SubtitleLine`、`Clip`。

### 4. 准备素材并导入

把一集 MP4 和对应双语 SRT 放到 `assets/raw/`。  
元数据写入 **Supabase**，视频上传到 **Cloudflare R2**（本地可用 MinIO）。

```bash
# 配置好 .env 中的 DATABASE_URL 与 S3_* 后：
npx tsx scripts/import-raw-episode.ts --code S01E01 --title "Pilot"
```

### 5. 启动开发服务

```bash
# 本地对象存储（可选，生产用 R2）
docker compose up -d minio

npm run dev
```

打开 [http://localhost:3000](http://localhost:3000)。

## 项目结构

见 `IMPLEMENTATION_MANUAL.md` 第 3 节。

## 当前进度

- [x] 第一步：项目初始化
- [x] 第二步：Prisma Schema + Supabase 连接配置
- [x] 第三步：素材目录与命名规范
- [x] 第四步：字幕解析、对齐与导入脚本
- [x] 第五步：R2/MinIO 对象存储封装与上传脚本
- [ ] 第六步及以后：搜索、播放、分享