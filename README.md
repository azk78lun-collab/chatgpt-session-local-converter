# ChatGPT Session Local Converter

一个纯前端、单文件的 ChatGPT Session JSON 格式转换工具。所有解析都在浏览器本地完成，不上传 token，也不写入浏览器存储。

在线使用：<https://azk78lun-collab.github.io/chatgpt-session-local-converter/>

## 支持的输出格式

- CPA
- sub2api
- Cockpit Tools
- 9router
- Codex `auth.json`
- AxonHub
- Codex-Manager

## 使用方法

1. 打开网页。
2. 选择目标输出格式。
3. 粘贴 Session JSON，或选择、拖入一个或多个 JSON 文件。
4. 文件导入后会自动转换；粘贴内容时点击转换按钮。
5. 检查默认脱敏的预览，然后复制或下载完整 JSON。

## 隐私与安全

- 不向服务器或第三方服务发送输入内容。
- 不读取 `chatgpt.com` Cookie。
- 不使用 `localStorage`、IndexedDB 或其他持久化存储。
- 默认遮蔽预览中的 token 字段；复制和下载仍使用完整输出。
- 请勿分享 Session JSON、access token、refresh token 或转换后的凭证文件。

## 说明与限制

- 本项目只做已有 JSON 凭证的本地格式转换，不能绕过登录、手机绑定或目标平台的认证限制。
- ChatGPT Web Session 通常没有 OAuth `refresh_token`；access token 过期后可能无法自动刷新。
- 缺少真实 `id_token` 时，部分目标格式会生成仅用于结构兼容的占位 JWT。
- 转换结果能否被目标工具接受，取决于账号权限、token 有效性和目标工具当前规则。

## 上游致谢

本项目的输入识别方式和七种目标格式映射参考并改写自 [gtxx3600/GPTSession2CPAandSub2API](https://github.com/gtxx3600/GPTSession2CPAandSub2API)。感谢原作者 **Dehujiaogeli** 开源该项目及其转换规则。

上游项目采用 MIT License。本仓库保留其版权声明，并在 MIT License 下发布。这是独立维护的本地页面版本，并非上游项目的官方发行版。

## 本地运行

直接双击 `index.html` 即可使用，无需安装依赖或启动服务器。

## License

[MIT](LICENSE)
