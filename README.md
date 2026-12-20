# 文本文件储存器 CF-Workers-TEXT2KV

CF-Workers-TEXT2KV 是一个在 Cloudflare Workers 上运行的无服务器应用程序,可以将文本文件存储到 Cloudflare Workers KV 键值存储中,并且可以通过 URL 请求读取或更新这些文本文件。它提供了一个安全的方式来管理和访问您的文本文件,同时利用了 Cloudflare 的全球分布式网络。

## 功能特性

- **文本文件存储**: 您可以将任何文本文件存储到 Cloudflare Workers KV 键值存储中,包括纯文本、JSON、XML 等格式。
- **通过 URL 读取文件**: 只需通过构造合适的 URL,就可以读取存储在 KV 中的文本文件内容。
- **通过 URL 更新文件**: 您可以使用 URL 查询参数将新的文本内容上传到 KV,从而实现文件的更新。
- **Base64 编码支持**: 支持使用 Base64 编码的方式上传和下载文件,以应对某些特殊字符场景。
- **安全访问控制**: 通过设置 token 参数,可以限制只有拥有正确密钥的请求才能访问您的文件。
- **辅助工具脚本**: 提供了 Windows 批处理文件和 Linux Shell 脚本,用于方便地从本地上传文件到 KV。

## 连接 GitHub 自动部署

1. 将包含 `wrangler.jsonc` 的代码推送到 GitHub。在 Cloudflare 的 **Workers & Pages** 中选择 **Create application → GitHub**，授权 Cloudflare 访问该仓库并选中它。已有 Worker 可在 **Settings → Builds → Connect** 关联仓库。[Cloudflare Workers Builds 文档](https://developers.cloudflare.com/workers/ci-cd/builds/)
2. Worker 名称填 `cf-workers-text2kv`，与 `wrangler.jsonc` 一致。生产分支选 `main`，根目录使用仓库根目录，构建命令留空，部署命令填 `npx wrangler deploy`。保存并部署。以后推送到 `main` 就会触发自动部署。
3. 已有 `KV` 绑定会继续使用原命名空间。首次关联已有文件时，在 `wrangler.jsonc` 的 `KV` 绑定里填入存放这些文件的命名空间 `id`。若保持 `id` 省略且当前 Worker 没有绑定，Wrangler 会自动创建命名空间。[Wrangler 自动资源配置文档](https://developers.cloudflare.com/workers/wrangler/configuration/#automatic-provisioning)
4. 在 Worker 的 **Settings → Variables and Secrets** 中添加类型为 **Secret**、名称为 `TOKEN` 的运行时密钥，填入随机生成的 64 位十六进制字符串并部署。`keep_vars` 会保留后续部署前已在控制台设置的变量。未设置 `TOKEN` 时，访问配置页或文件会返回 HTTP 503。[Wrangler 配置文档](https://developers.cloudflare.com/workers/wrangler/configuration/#source-of-truth)
5. 如需启用只读模式，在同一处添加文本变量 `onlywrite`，值填 `true`。通过 Worker 读取文件仍然可用，脚本上传以及带 `text` 或 `b64` 的写入请求会返回 HTTP 403。「TEXT2KV 配置信息」会显示当前为「只读」或「读写」。设为 `false` 或省略该变量时，允许读写。

## 使用说明

访问根路径 `/`、使用错误的 TOKEN 或未在请求中提供 TOKEN 时，会显示 NGINX 默认欢迎页。

1. **访问配置页面**

   访问 `https://您的Workers域名/config?token=您的TOKEN` 或 `https://您的Workers域名/您的TOKEN`，即可查看使用说明和脚本下载链接。

2. **使用辅助脚本上传文件**

   - **Windows** 用户可以在配置页下载 `update.bat`，在其所在目录打开命令提示符或 PowerShell，执行以下命令（需要 Windows PowerShell）。

     ```bat
     .\update.bat "ip.txt"
     .\update.bat "C:\data\my file.txt" "configs/ip.txt"
     ```

   - **Linux** 用户可以在配置页复制下载命令，下载并授权执行 `update.sh`（需要 Bash 和 curl），然后执行以下命令。

     ```bash
     curl -fsS "https://您的Workers域名/config/update.sh?token=您的TOKEN" -o update.sh && chmod +x update.sh
     ./update.sh "ip.txt"
     ./update.sh "/path/to/my file.txt" "configs/ip.txt"
     ```

   - 两个脚本均通过 HTTP POST 上传完整文件，支持包含中文、空格及特殊字符的文件名和空文件。请使用 UTF-8 编码的文本文件，单个文件最大为 25 MiB。[Workers KV 限制](https://developers.cloudflare.com/kv/platform/limits/)
   - 默认使用本地文件名作为 KV 键。第二个参数用于指定远程文件名，例如 `configs/ip.txt`。成功时脚本返回退出码 `0`，上传失败时返回非零退出码。

3. **通过 URL 访问文件**

   例如，访问 `https://您的Workers域名/ip.txt?token=您的TOKEN` 即可在浏览器中查看 `ip.txt` 的内容。

   文件名含中文、空格、`#` 或 `?` 时，可在配置页输入原文件名并复制生成的链接。如果仍返回 `File not found`，请在 Cloudflare 中核对 Worker 的 `KV` 绑定是否指向存放该文件的命名空间。

4. **简单的更新文件内容**

   要更新某个文件的内容，可以使用 URL 查询参数 `text` 或 `b64` 来指定新的文本内容或 Base64 编码后的内容。

   ```url
   https://您的Workers域名/文件名?token=您的TOKEN&text=新文本内容
   或
   https://您的Workers域名/文件名?token=您的TOKEN&b64=Base64编码的新文本内容
   ```

   Workers 会自动将新内容存储到对应的文件中。

   URL 查询参数方式适合简短内容。也可以发送原始文件内容进行完整上传，成功时返回 HTTP 204。

   ```bash
   curl -fsS -H "Content-Type: text/plain; charset=utf-8" --data-binary @ip.txt "https://您的Workers域名/ip.txt?token=您的TOKEN"
   ```

通过这个无服务器应用,您可以方便地在 Cloudflare 的分布式网络上存储和管理文本文件,同时享受高性能和安全可靠的优势。欢迎使用 CF-Workers-TEXT2KV!
