# Pathfinding · 运行与复现

这是 Java / Processing 团队课程项目。我实现了 BFS 和路径回溯，将 Dijkstra 的单步固定代价改为按地形计价，并实现最多四组起终点的独立寻路。比较模式用同一组起终点观察 BFS、Dijkstra 和 A* 的选路结果。

`Java` `Processing` `BFS` `Dijkstra` `A*`

## 运行方法

1. 从文末下载 Version 2 源码，将 `main_program_2.pde` 放入同名的 `main_program_2` 文件夹，在 Processing 的 Java 模式中打开并运行。
2. 用界面工具设置一组起点和终点，绘制草地，再打开 `Compare` 比较三种算法。
3. 点击 `Start`，记录各条路线的步数，并按进入格子的地形代价相加。

## 复测一条草地路线

在空地上摆一个 5 列 × 3 行的布局。把起点和终点放在中间一行的两端，中间三格设为草地，上下两行保持空地。普通地面每格计 1，草地每格计 6，计入进入终点的一步。

```text
· · · · ·
S G G G T
· · · · ·
```

S 为起点，G 为草地，T 为终点，圆点为空地。

| 算法 | 步数 | 地形总代价 |
| --- | ---: | ---: |
| BFS | 4 | 19 |
| Dijkstra | 6 | 6 |
| A* | 6 | 6 |

在这个网格里，BFS 从草地直穿获得最短步数。Dijkstra 与 A* 多走两步绕过草地，得到更低的地形总代价。

## 项目文档

| 文档 | 内容 |
| --- | --- |
| [团队仓库](https://github.com/xuan20070819/CS183-Pathfinding-demonstrator) | 功能、版本说明与运行步骤 |
| [Version 2 源码](https://github.com/xuan20070819/CS183-Pathfinding-demonstrator/blob/main/main_program_2.pde) | 比较模式、地形代价与模拟界面 |
| [个人 PR #17](https://github.com/xuan20070819/CS183-Pathfinding-demonstrator/pull/17) | 合并到团队仓库的多组起终点寻路改动 |

[返回 GitHub 主页](https://github.com/AlistarTour)
