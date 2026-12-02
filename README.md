# navy's ebook

**有声电子书：戴上耳朵读，声音读到哪里，文字就亮到哪里。**

访问 <https://navydev.top/ebook>，无需登录。支持 PC 和移动浏览器。
仓库名为 `navydev.top_ebook`。

## 阅读与听书

- 书架支持书名模糊搜索，每页 12 本；最近阅读优先，其余按打开次数排序。
- 阅读支持章节目录、全书搜索、字号调整和主题切换，默认参考最新 LuZhu.nvim 的绿珠主题、20px 正文；另可选择最新 QingShan.nvim 青山、HuangPao.nvim 黄袍及纸白、羊皮、夜间主题，主题选择在本机保存。
- 听书支持中英文、男女声、0.75–2.0× 倍速和音频预取；当前朗读文字高亮，离开可视区时自动滚动。
- 中文书默认中文男声，英文书默认美式男声；新书默认 1.0×，声音选项限定为该书语言。
- 每本书分别保存位置、倍速、性别和音色，切回或重开后恢复。性别只提供男声、女声。全书百分比显示在书架，播放条按当前目录章节显示标题与时间，即使多个目录章节共用一个 EPUB 文件也分别计算。

阅读位置与设置按书保存在浏览器 `localStorage`，**不跨浏览器或设备同步**。
章节时间显示为 `mm:ss / mm:ss`，有小时时两侧均用 `hh:mm:ss`；尚未合成的音频时长为估算值，生成后校准。

## 本地开发

使用 **uv + Python 3.12**，根目录统一管理依赖和锁文件。

```sh
uv sync
uv run lector-server
# 浏览器打开 http://127.0.0.1:8000
```

```sh
make dev        # 热重载服务端
make test       # JavaScript 工具函数与服务端测试
```

技术栈：`lector/` 使用 FastAPI、SQLite、标准库 EPUB 解析和 Edge TTS；`web/` 使用原生
JavaScript ES Modules 与 CSS，无前端构建步骤。

## 添加书籍

维护者将 EPUB 放入 `books/`，命名为 `书名(作者).epub` 或 `书名（作者）.epub`。
书架以文件名显示书名与作者；网页无上传、删除入口。

```sh
cp ~/Downloads/new-book.epub books/
git add books/new-book.epub
git commit -m "book: add new-book"
git push origin main
```

部署后服务启动时自动导入，按内容哈希去重。本地可将已有 EPUB 导入运行中的服务，或从 Markdown 构建：

```sh
make book BOOK="books/书名（作者）.epub"
```

已有 EPUB 且无 Markdown 源时直接导入。构建规则见 [PROMPT.md](PROMPT.md)，默认目标服务为 `http://127.0.0.1:8000`。

## 部署与安全

GitHub Actions 测试、构建镜像后，通过 **SSH + Docker Compose** 发布。容器绑定
`127.0.0.1:8010`，由同级 `nginx-config` 仓库代理 `/ebook`；数据卷
`navydev-top-ebook-data` 保存书籍、数据库与音频。健康检查失败会回滚。

阅读公开。公网管理接口需要管理员 token，未配置 `LECTOR_TOKEN` 时禁用；直接 loopback 开发连接有受限管理豁免。
浏览器写请求校验同源，EPUB、图片和 TTS 有资源限制。客户端标识头与 User-Agent/Referer 过滤不构成身份认证。
服务端音频缓存默认 10 GiB，可用 `LECTOR_AUDIO_CACHE_BYTES` 调整。

部署配置、Secrets、备份和运维见 [docs/DEPLOY.md](docs/DEPLOY.md)；
接口与安全规则见 [docs/API.md](docs/API.md)，交互规则见 [docs/UI.md](docs/UI.md)，
开发约束见 [AGENTS.md](AGENTS.md)。

## 验证

```sh
uv run pytest -q
node --test web/js/util.test.mjs
git diff --check
```

网页交互测试的准备与执行见 [web/tests/README.md](web/tests/README.md)。
