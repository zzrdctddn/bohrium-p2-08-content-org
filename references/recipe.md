# 学术汇报内容组织（ACO）· 可执行技术配方

> 本配方回应评审 "more complete and rigorous"。SKILL §2 是原则，本文件是可照做的实现。预算紧时**先读本文件再动手**：把"完整严谨"拆成工具调用、代码骨架、自检命令与填满的账本样例。示例值仅演示**填写粒度**，真实案例必须用材料实际内容替换。

## 0. 工具探测（第一步，约 30 秒，禁止臆断）
```python
import importlib, shutil
for m in ("pptx", "fitz", "markdown"):
    try:
        mod = importlib.import_module(m); print("OK", m, getattr(mod, "__version__", "?"))
    except Exception as e:
        print("MISS", m, type(e).__name__)
for b in ("libreoffice", "soffice", "pdftoppm"):
    print("BIN", b, shutil.which(b))
```
按探测结果选路径；无某工具时用备选并在 `uncertainties` 写明，不假报已核验。

## 1. 最小代码骨架：主线骨架 → 页序主张 → 页级证据映射 → 可编辑成稿
关键点：narrative_spine 识别问题—做法—证据—结论—意义；page_outline 每页一个主张不搬段落；page_evidence_map 每页定位图表/章节/数据；备注只放讲解逻辑不重复正文。
```python
import json, os
from pptx import Presentation
from pptx.util import Inches, Pt

spine = json.load(open("/app/work/narrative_spine.json", encoding="utf-8"))
plan  = json.load(open("/app/work/page_outline.json", encoding="utf-8"))
# plan: [{"idx","title","bullets","claim","source_anchor"}]
prs = Presentation()
L0, L1 = prs.slide_layouts[0], prs.slide_layouts[1]
for p in plan:
    s = prs.slides.add_slide(L0 if p["idx"] == 1 else L1)
    s.shapes.title.text = p["title"]
    for t in (p.get("bullets") or []):
        para = s.placeholders[1].text_frame.add_paragraph()
        para.text = t
        para.font.size = Pt(18)
    s.notes_slide.notes_text_frame.text = "主张：" + p["claim"] + " | 来源：" + p["source_anchor"]
os.makedirs("/app/output", exist_ok=True)
prs.save("/app/output/outline.pptx")

```
**硬错误防线**：每页一个主张且带 source_anchor；图表编号/单位/条件保留原文；无证据主张降级或标不确定；备注与正文分离；交可编辑 md/pptx。

## 2. 填满的账本样例（演示粒度；真实案例按材料替换）
```json
{
  "case_id": "<原样回填>",
  "status": "success",
  "method": "ACO",
  "artifacts": {
    "editable_source": "/app/output/outline.pptx",
    "export": [
      "/app/output/outline.pdf"
    ],
    "source_map": "narrative_spine.json + page_outline.json + page_evidence_map.json"
  },
  "evidence_map": {
    "page-1": {
      "claim": "汇报主题与作者",
      "source_anchor": "材料封面"
    },
    "page-3": {
      "claim": "方法相较基线减少 30% 耗时（示例）",
      "figure": "图2",
      "source_anchor": "材料第3页图2；30% 见表1"
    },
    "page-6": {
      "claim": "结论：方法可推广（示例）",
      "source_anchor": "材料结论节第1段"
    }
  },
  "export_checks": {
    "format": "PPTX/PDF（实际导出）",
    "resolution": "PDF 矢量（实测）",
    "font": "字体名+嵌入（探测）",
    "color": "RGB（实测）",
    "linewidth": "N/A",
    "render_checks": {
      "pages_pptx": 8,
      "pages_pdf": 8,
      "font_missing": "none",
      "figures_lost": "none"
    }
  },
  "usage_gain_evidence": {
    "baseline": "基础 Agent 切块搬页、主线丢失、备注重复正文",
    "quality_delta": "主线骨架→每页主张→页级证据映射→讲解备注分离",
    "verification": "page_evidence_map.json 逐页可回链；outline.pptx 每页可编辑"
  },
  "uncertainties": [],
  "human_review_items": [],
  "change_log": [
    {
      "step": 1,
      "action": "抽取主线并分配到页、逐页锚定证据",
      "reason": "保证主线与可讲性"
    }
  ]
}
```
账本条目须**逐项覆盖**主产物要素，`source_anchor` 指回材料页/段/表行；`export_checks` 用探测实测值填写，不留空、不臆测。

## 3. 产物级自检（不是只查 result.json 字段）
```python
import json, os
from pptx import Presentation
P = json.load(open("/app/work/page_outline.json", encoding="utf-8"))
E = json.load(open("/app/output/result.json", encoding="utf-8"))["evidence_map"]
prs = Presentation("/app/output/outline.pptx")
n = len(prs.slides)
assert n >= 5, "页数过少"
assert len(E) >= n - 1, "页级证据映射未逐页覆盖"
for p in P:
    assert p.get("claim") and p.get("source_anchor"), "页缺主张或来源: " + str(p.get("idx"))
assert all(s.shapes.title and s.shapes.title.text.strip() for s in prs.slides), "存在无标题页"
print("产物级自检 PASS：页数", n, "证据条目", len(E))

```
再运行一次 `python scripts/verify_result.py /app/output/result.json`（作品内实际路径），两次结论记入 `change_log`。

## 4. 本题"看似完成其实不完整"反模式
- 段落切块搬页 → 每页一个主张写 page_outline。
- 主线丢失 → 先定 narrative_spine 再分页。
- 图表编号/数字错位改写 → 逐页证据映射保留原文编号/单位/条件。
- 备注重复正文 → 备注只放过渡/强调/补充证据。
- 无证据主张写成事实 → 降级或进 uncertainties。

通用反模式：用占位符冒充真实内容；把无法判断写成事实；声称不存在的 benchmark 分数或软件状态；输出只有位图不可编辑；导出参数未实测却写"合规"。
