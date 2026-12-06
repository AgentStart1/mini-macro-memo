# mini-macro-memo

通过 Apify 异步获取抖音和小红书的图片及视频链接，查看任务状态，并从历史记录复制媒体链接。

## Android 版本发布

发布 GitHub Release（包括预发布）会基于关联的 tag 构建 Android release APK，并上传到该 Release。上传在单独的作业中执行，重新运行时替换同名附件；仅推送 tag 不会触发发布。分支和 pull request 的构建产物仍可通过 Actions artifacts 获取。签名使用已有的 `COM_STORYTELLER_F_SIGN_*` secrets，由 Expo 签名插件读取。

## 使用

如 [GitHub Releases](https://github.com/storytellerF/mini-macro-memo/releases) 提供 APK，可下载安装到 Android 设备。也可以按[开发指南](DEVELOPMENT.md#从源码运行)从源码运行。

1. 打开 **Settings**，输入自己的 Apify API token，点击 **Save token**。如需创建 token，见 [Apify 指南](https://docs.apify.com/integrations/api#create-an-api-token)。
2. 打开 **Download**，粘贴一个或多个抖音或小红书链接，点击 **Start async download**。应用按平台分组，将链接发送到对应的 Apify Actor。
3. 回到 **Home** 查看 **Download History**。可点击 **Refresh status** 更新任务状态，点击记录顶部打开详情，或在媒体链接可用后点击 **Copy all media URLs** 批量复制。

Apify token 保存在设备的 [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/) 中。请在 Android 或 iOS 上运行需要 token 的功能。
