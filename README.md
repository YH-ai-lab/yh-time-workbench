# 时间工作台（Obsidian 插件源码）

本目录随 `YH` Vault 跨设备同步（不含 `node_modules/` 与编译产物 `main.js`）。

## 任一电脑一键构建与部署

在当前目录只需运行这一行命令（依赖会自动安装在本机 `~/.yh-build-cache/yh-time-workbench`，不会污染 Vault）：

```powershell
node scripts/deploy.mjs
```

然后在 Obsidian 中按 `Ctrl + P` 执行 **Reload app without saving** 即可生效。
