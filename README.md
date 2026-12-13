# 从代码到实物 · 个人 HTMLLog

沈裕洲（2026112709）· 西南交通大学 · 集成电路学院 · 从代码到实物：造你所想（COM）

在线访问：https://91nbhhh.github.io/

## 结构

| 文件 | 内容 |
|---|---|
| `0.html` | 个人简介 |
| `1.html` | 什么是创客 |
| `2.html` | Git 项目管理 |
| `3.html` | 3D 设计 |
| `4.html` | 3D 打印 |
| `5.html` | 电子焊接 |
| `6.html` | 嵌入式计算 |
| `7.html` | 中期创客项目：桌面 AI 语音助手 |
| `8.html` | PCB 设计 |
| `9.html` | 激光切割 |
| `10.html` | 设计思维 |
| `11.html` | 期末创新项目（规划中） |
| `files/robot-3d-model.3mf` | 中期项目外壳 3D 图纸 |
| `images/midterm-robot.png` | 中期项目成品图 |

## 怎么更新

1. 图片压到 1280 px 宽、文件名用英文，放进 `images/`
2. 编辑对应 `.html`，把 `<div class="todo">…</div>` 换成
   `<img src="images/xxx.jpg" alt="说明">`
3. 提交：

```bash
git add -A
git commit -m "week7: 补实物照片"
git push
```

GitHub Pages 一分钟内自动重新发布。
