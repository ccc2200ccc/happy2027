# 小赵同学 · 2027 新年祝福

## 发布到 GitHub Pages

1. 在 https://github.com/new 创建仓库，例如 xiaozhao-2027。使用 GitHub Free 个人账户时可选择 Public。只上传可以公开的内容。
2. 解压下载的部署包。进入仓库，点击 Upload files，把 index.html、assets 文件夹和 README.md 一起拖入仓库根目录。不要直接上传 ZIP，也不要再套一层目录。提交至 main 分支。
3. 进入 Settings → Pages。在 Build and deployment 下将 Source 设为 Deploy from a branch，选择 main 和 /(root)，点击 Save。
4. 等 Pages 发布完成后，在 Settings → Pages 点 Visit site。将这个网页链接发给好友。仓库链接和文件预览链接均不是网站链接。

## 更新内容

在本地打开单独提供的 XiaoZhao-GitHub-Studio.html，设置照片、祝福、朗读和奖项后，点击「导出 GitHub Pages 部署包」。解压后更新同一仓库中的文件并提交。删除不再需要的旧照片文件。网站内容会随分支提交更新。每次重新导出都会生成新的抽奖记录标识。

## 注意事项

- 本站是纯静态网页。直接在仓库子路径运行，无需安装依赖或执行构建。若需本地测试，在解压目录运行 python -m http.server 8080，然后打开 http://localhost:8080/ 。
- 发布前检查照片、原图定位信息、题字和录音。公开仓库的历史版本也可能保留这些内容。不要上传密钥或私人信息。
- 奖项设置在客户端可读取。次数保存在访问者浏览器，兑换通过分享图片人工确认。设备可能需要首次轻触才能启用声音。
- 官方说明 https://docs.github.com/zh/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
