# Tank Battle HTML

一个纯 HTML Canvas 坦克大战小游戏。项目没有外部依赖，也不需要构建步骤，打开 `index.html` 就能玩。

## 在线游玩

GitHub Pages 地址：

`https://<你的用户名>.github.io/tank-battle-html/`

仓库推送并启用 GitHub Pages 后，把上面的 `<你的用户名>` 替换成你的 GitHub 用户名即可。

## 玩法

- 击毁全部敌方坦克即可进入下一波。
- 总共 3 波敌人，全部清理后胜利。
- 子弹可以破坏墙体。
- 玩家被敌方子弹击中会损失生命，生命归零则失败。

## 控制

- `W` `A` `S` `D` 或方向键：移动
- `Space`：射击
- `P`：暂停/继续
- `R`：重新开始

## 本地运行

直接双击 `index.html`，或在浏览器中打开该文件。

## 发布到 GitHub Pages

1. 在 GitHub 网页创建空的公开仓库：`tank-battle-html`
2. 添加远端并推送：

```bash
git remote add origin https://github.com/<你的用户名>/tank-battle-html.git
git push -u origin main
```

3. 在仓库 Settings -> Pages 中选择：
   - Source: Deploy from a branch
   - Branch: `main`
   - Folder: `/root`

稍等片刻后即可通过 Pages 地址访问。
