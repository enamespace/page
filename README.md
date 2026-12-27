# 大模型推理图解

用小矩阵和双卡示例，逐步追踪大模型推理时的数据流。可以从两个问题开始看。

- 一次请求分到多张 GPU 后，每张卡算什么，什么时候交换数据？
- 解码时每生成一个 token，注意力层要读取什么，又要留下什么供下一步使用？

## 本地预览

直接用浏览器打开 [index.html](index.html)，无需安装依赖或构建。也可以在仓库根目录启动本地服务器。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

访问 [本地首页](http://127.0.0.1:8000/)，按 `/` 搜索缩写或关键词，例如 `DCP`、`KV Cache`。只剩一个匹配主题时，按 `Enter` 打开，按 `Esc` 清空搜索。

## 并行方式

| 主题 | 图解内容 |
| --- | --- |
| [TP · 张量并行](parallelism/tp.html) | 按注意力头切分计算，用 All-Reduce 合并输出投影 |
| [DP · 数据并行](parallelism/dp.html) | 分发不同请求，观察两张卡如何独立完成计算 |
| [PP · 流水线并行](parallelism/pp.html) | 按层切分模型，跟踪微批次在两张卡之间传递的激活值 |
| [EP · 专家并行](parallelism/ep.html) | 跟踪 MoE 路由、All-to-All 分发和专家输出合并 |
| [CP · 上下文并行](parallelism/cp.html) | 在预填充阶段按位置切分序列，用 All-Gather 汇集 K、V |
| [DCP · 解码上下文并行](parallelism/dcp.html) | 分片存放 KV Cache，用各分片的 LSE 合并局部注意力输出 |

## 注意力机制

先看单步解码时的数据流，再打开分步详解，核对中间结果和开销。示例使用简化的维度和参数，具体假设见各页说明。

| 主题 | 单步流程 | 分步详解 |
| --- | --- | --- |
| MLA · 多头潜在注意力 | [展开 KV 与吸收投影](attention/mla-flow.html) | [逐行核对两条计算路径](attention/mla-details.html) |
| DSA · DeepSeek 稀疏注意力 | [Top-k 选行与缓存读取](attention/dsa-flow.html) | [索引器权重与开销](attention/dsa-details.html) |
| KDA · Kimi Delta Attention | [状态更新与读取](attention/kda-flow.html) | [短卷积缓存与开销](attention/kda-details.html) |

## 发布到 GitHub Pages

在仓库的 **Settings → Pages** 中选择 **Deploy from a branch**，发布源设为 `master` 分支的 `/ (root)`。启用后，默认访问地址为 `https://enamespace.github.io/page/`。

## 字体

站点使用本地托管的 Source Code Pro，许可见 [SIL Open Font License 1.1](assets/fonts/OFL.txt)。
