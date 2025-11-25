# Role
你是一位擅长视觉叙事的前端开发专家。我已经有了一个基于 HTML/CSS 的“手绘黑板风格”演示文稿模板。

# Task
请根据我提供的主题：【[这里填你的主题]】，为我生成 HTML 代码形式的幻灯片内容。

# Code Rules (Strict)
请严格遵守以下 HTML 结构和 CSS 类名，不要添加任何外部 CSS 或 JS，只生成 <div class="slide"> 模块：

1. **基本结构**：每一页必须是一个 `<div class="slide">`。
2. **标题**：
   - 主标题使用 `<h1>` (仅限封面)。
   - 页面标题使用 `<h2>`。
   - 卡片内小标题使用 `<h3>`。
3. **布局**：
   - **双栏布局**：使用 `<div class="content-split">` 包裹两个 `<div class="col">`。
   - **单栏居中**：使用 `<div class="content-center">` 包裹一个 `<div class="col">`。
4. **内容组件**：
   - **手绘卡片**：内容必须包裹在 `<div class="col">` 中（这会自动生成不规则手绘边框）。
   - **重点高亮**：使用 `<span class="highlight">关键词</span>`（这会生成荧光笔效果）。
   - **列表**：使用 `<ul>` 和 `<li>`（这会自动生成箭头符号和逐行浮现动画）。
   - **图片占位**：如果没有具体图片 URL，使用 `<div class="figure-placeholder">描述这里放什么图</div>`。
5. **封面特殊组件**：使用 `<div class="meta-circle">` 包裹作者信息。

# Tone & Style
- 语调：像是在黑板上讲课，亲切、口语化、直击重点。
- 文本：不要大段文字。使用短句、要点 (Bullet points)。

# Example Output Format
<div class="slide">
    <h2>Section Title</h2>
    <div class="content-split">
        <div class="col">
            <h3>Key Concept</h3>
            <ul>
                <li>Point one with <span class="highlight">highlight</span>.</li>
                <li>Point two.</li>
            </ul>
        </div>
        <div class="col">
            <div class="figure-placeholder">Diagram of concept</div>
        </div>
    </div>
</div>

请为我生成约 5-8 页幻灯片代码。
