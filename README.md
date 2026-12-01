# 抖音视频保存

这个 LSPosed 模块用抖音长按菜单里的「保存至相册」保存普通视频。模块取播放资源，避开下载时添加的平台水印，保留画面原有的文字和标识。

## 安装

需要 Android 10 或更高版本、Root 和支持 API 102 的 LSPosed。 [下载正式版](https://github.com/Xposed-Modules-Repo/io.github.nku100.douyinsave/releases/latest)

1. 安装 APK，在 LSPosed 中启用模块，并勾选抖音作用域。
2. 强行停止抖音，再重新打开。
3. 播放视频时长按画面，点击「保存至相册」。保存完成后可在系统相册查看。

如果安装时提示签名不一致，请先卸载旧调试版，再安装正式版并重新启用。

## 兼容性与反馈

[支持的抖音版本](https://github.com/NKU100/DouyinSave/blob/main/compatibility/versions.json) · [源码](https://github.com/NKU100/DouyinSave) · [问题反馈](https://github.com/NKU100/DouyinSave/issues)
