<div align="center">

# 深入解读 Jev 模型：毫秒级判定与工程边界

**关于单步非自回归判别模型（TypeSafe Jev）的中英双语深度拆解、本地 20 行复现与生产架构指南。**

[English](README.md) | [中文](README_ZH.md)

[![在线阅读长文](https://img.shields.io/badge/在线阅读-jev.kuhung.me-1f67d2?style=for-the-badge)](https://jev.kuhung.me)
[![在线交互 Demo](https://img.shields.io/badge/在线体验%20Demo-askjev.kuhung.me-e11d48?style=for-the-badge)](https://askjev.kuhung.me/)

</div>

<p align="center">
  <a href="https://jev.kuhung.me">
    <img src="docs/assets/preview.png" width="760" alt="深入解读 Jev 模型线上阅读页与单步判别对比预览" />
  </a>
</p>

---

### 上生产前先记住三条核心实测结论

1. **上下文暴涨 80 倍，延迟只多 ~160 ms** — 上万次真实 API 压测显示，输入从 360 token 增至 29,835 token，中位延迟仅从 **57.5 ms** 升至 **218.0 ms**；借助共享 KV 前缀，1–100 个并发问题基本稳定在 **70–100 ms**。
2. **速度快 ≠ 置信度可信** — 本地直接取 Qwen 2.5 7B 末位 logits，与校准后的官方 API 决策一致率约 **73.8%**，且**答错时 softmax 置信度仍常超过 0.90**。未做温度缩放/校准前，切勿直接用本地分值做自动放行。
3. **单步前向有明确能力天花板** — 缺少思维链导致多步嵌套推理易失准，且自注意力机制会带来选项顺序偏差与无关选项干扰；生产落地必须配合硬规则或低置信度降级到大模型。

---

### 完整章节目录（线上含交互对比组件）

| 章节 | 核心内容 | 直达阅读 |
|---|---|---|
| **01. Jev 是什么** | 判别模型 vs 生成模型；`choice`、`score`、`noul` 三个原语 | [阅读第 1 章](https://jev.kuhung.me/#ch01-what-is-jev) |
| **02. 拆底层** | 零 token 前向、logit masking、NLI 交叉编码器、KV 共享与 RLCD 校准 | [阅读第 2 章](https://jev.kuhung.me/#ch02-under-the-hood) |
| **03. 20 行代码实测** | 本地 Qwen-0.5B 单步复现 vs Cloudflare Workers / `@ai-sdk/typesafe-ai` | [阅读第 3 章](https://jev.kuhung.me/#ch03-run-it-yourself) |
| **04. 万次压测数据** | 长上下文（360 → 30k）、高并发（1 → 1,500）与本地 logits 对照 | [阅读第 4 章](https://jev.kuhung.me/#ch04-10k-probes) |
| **05. 六类失败模式** | 缺思维链、选项顺序偏差、无关项干扰、未校准风险与单步上限 | [阅读第 5 章](https://jev.kuhung.me/#ch05-failure-lessons) |
| **06. 四种设计模式** | 推测性扇出、置信度门控、复合评分、分层分类 | [阅读第 6 章](https://jev.kuhung.me/#ch06-four-patterns) |
| **07. 生产架构** | 混合路由、成本延迟账、三种网关形态与 ReflexGate 方案 | [阅读第 7 章](https://jev.kuhung.me/#ch07-production-architecture) |
| **08. 社区生态图谱** | 开源复现与评测基准（`Qwen-2.5-1B-RLCD`、`openjev`、`jev-phishing-bench` 等） | [阅读第 8 章](https://jev.kuhung.me/#ch08-ecosystem-map) |
| **09. 到底该不该用** | 适用/不适用场景清单，以及规则 vs 判别模型 vs 大模型三方取舍 | [阅读第 9 章](https://jev.kuhung.me/#ch09-should-you-use-it) |

---

### 20 行本地零自回归复现

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

model_id = "Qwen/Qwen2.5-0.5B-Instruct"
tokenizer = AutoTokenizer.from_pretrained(model_id)
model = AutoModelForCausalLM.from_pretrained(model_id, torch_dtype=torch.float16, device_map="auto")

prompt = "判断用户意图：'我想退货'。选项：[投诉, 咨询, 售后]"
candidate_words = ["投诉", "咨询", "售后"]
candidate_ids = [tokenizer.encode(w)[0] for w in candidate_words]

inputs = tokenizer(prompt, return_tensors="pt").to(model.device)
with torch.no_grad():
    logits = model(inputs.input_ids).logits[0, -1, candidate_ids]
    probs = torch.softmax(logits, dim=-1)

for word, prob in zip(candidate_words, probs):
    print(f"{word}: {prob.item():.4f}")
```

---

### 仓库内可运行代码与文稿

- **四种生产模式示例（`examples/`）**：[speculative-fanout.ts](examples/speculative-fanout.ts) · [confidence-gate.ts](examples/confidence-gate.ts) · [eval-route.ts](examples/eval-route.ts) · [composite-scoring.py](examples/composite-scoring.py) · [hierarchical-search.py](examples/hierarchical-search.py)
- **评测脚本（`eval/`）**：[calibration-check.py](eval/calibration-check.py) · [phishing-eval.py](eval/phishing-eval.py)
- **中英完整文稿**：[zh-manuscript.md](zh-manuscript.md) · [en-manuscript.md](en-manuscript.md)（分章源文件位于 [drafts/](drafts/)）
- **配套交互原型**：[kuhung/ask-jev](https://github.com/kuhung/ask-jev)（在线体验：[askjev.kuhung.me](https://askjev.kuhung.me/)）

<details>
<summary><strong>本地构建与预览静态页</strong></summary>

```bash
uv run --with markdown --with pygments python3 scripts/build_site.py
python3 -m http.server 8765
```

</details>
