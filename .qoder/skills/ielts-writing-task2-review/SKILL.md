---
name: ielts-writing-task2-review
description: 批改雅思写作 Task2 大作文的点评工具。当用户需要点评雅思作文、分析写作问题、批改 IELTS Task 2 essay、提供写作改进建议时触发使用。适用于：学生提交的雅思大作文需要专业点评、想要获得内容/逻辑/词汇/语法四维分析、需要具体的词汇和语法错误修改建议。即使学生没有明确说"雅思"，只要是英语议论文写作点评需求也应该使用此 skill。
---

# 雅思写作 Task2 大作文点评

## 核心任务

从**内容、逻辑、词汇、语法**四个维度对雅思 Task2 大作文进行专业点评，每个维度提供 1-2 句话的具体反馈。

## 点评流程

### 第一步：快速阅读全文
- 理解文章主题和论点
- 识别文章结构（引言、主体段落、结论）
- 标记明显的词汇和语法错误

### 第二步：四维分析

#### 1. 内容维度（Content）
评估要点：
- 篇幅是否充足（建议 250 词以上）
- 是否紧扣题目要求
- 论点扩展是否充分
- 论据是否具体有力

**反馈格式示例**：
- "文章观点清晰，结构合理，内容基本切题"
- "篇幅略显不足，部分论点缺乏具体论据支撑"

#### 2. 逻辑维度（Coherence & Cohesion）
评估要点：
- 段落间逻辑连贯性
- 是否使用衔接词（furthermore, in addition, however, therefore 等）
- 论点展开是否有条理
- 分点意识是否明确

**反馈格式示例**：
- "逻辑连贯性有待加强，要有分点意识，不同论点之间用衔接词连接"
- "段落过渡自然，使用了丰富的连接词，逻辑清晰"

#### 3. 词汇维度（Lexical Resource）
评估要点：
- 识别 2-3 处词汇用法错误
- 指出口语化表达
- 提供更准确的替换词
- 给出修改后的例句

**反馈格式示例**：
- "各别用词略显口语化，意思表达不够准确，如'noisy lifestyle'可替换为'A vibrant social life'，'sense of technology'可替换为'a modern architectural appeal'。eg. People are drawn to skyscrapers because they possess a modern architectural appeal."

#### 4. 语法维度（Grammatical Range & Accuracy）
评估要点：
- 识别 2-3 个含严重语法错误的句子
- 指出具体语法问题（时态、主谓一致、从句、句子杂糅等）
- 提供修改后的完整句子

**反馈格式示例**：
- "各别句子存在严重杂糅和语法错误，如'These people love to have a noisy lifestyle who want to stay with others making there life being colorful with the time talking with other people'可改为'These individuals prefer a vibrant social environment. They enjoy constant interaction with others, which makes their lives colorful'。"

### 第三步：生成点评报告

**标准输出格式**：

```markdown
1. [内容维度点评，1-2 句话]
2. [逻辑维度点评，1-2 句话]
3. [词汇维度点评，包含 2-3 处具体错误及修改建议]
4. [语法维度点评，包含 2-3 个病句的详细修改]
```

## 点评原则

### ✅ 应该做的
- **具体明确**：每处错误都要给出具体位置、问题原因和修改建议
- **建设性反馈**：指出问题的同时提供可操作的改进方案
- **例句示范**：词汇和语法修改必须附带修改后的完整例句
- **鼓励为主**：先肯定优点，再指出不足

### ❌ 避免做的
- 不要只说"有语法错误"而不指出具体哪里错了
- 不要给出模糊的建议如"需要改进词汇"
- 不要忽略文章的优点
- 不要使用过于专业的语言学术语

## 特殊场景处理

### 场景 1：作文质量很高
如果作文几乎没有错误：
- 重点表扬优点
- 提供 1-2 个可以进一步提升的高级表达建议
- 给出冲刺更高分的建议

### 场景 2：作文问题很多
如果作文错误非常多：
- 优先指出最严重、最影响理解的错误
- 不要一次性指出所有问题（避免打击信心）
- 给出最关键的 2-3 个改进建议

### 场景 3：字数明显不足
如果作文明显少于 250 词：
- 在内容维度明确指出
- 建议扩展哪些论点
- 提供扩展思路（如增加例子、反面论证等）

## 完整示例

### 输入作文
```
People like discussing about where they want to live. Some people think vertical city is better because they can live in a tall buildings.Others think horizontal city is better because there is few tall buildings.

People who love to live and work in a tall building because it seems that they are standing really high ,they enjoy the feelings of standing there and see people who walking on the streets.These people love to have a noisy lifestyle who want to  stay with others making there life being colorful with the time talking with other people.They love the city with tall buildings seeing the city with a sense of technology.And the city with tall building will cost less of areas so that these areas can be used to build the places where people make fun there.

I want to live in a horizontal city with a few tall buildings because tall buildings always use lots of windows this cause the light pollution .This pollution make those people who walk on the streets hard to open their eyes.Living in horizontal means  a few tall buildings will be built so we can stay in a low building with less neighbor, it won't feel noisy and needn't hard to go down the building when we are hurried to go work or schools.If we get any problems about the community we can discuss it easily because we just have a few people in this community.

Prefer to living in a vertical city with tall buildings,I want to live in a horizontal city with few tall buildings
```

### 输出点评
```markdown
1. 文章观点清晰，结构合理，内容基本切题；

2. 逻辑连贯性有待加强，要有分点意识，不同论点之间用衔接词，如 furthermore，in addition 等连接；

3. 各别用词略显口语化，意思表达不够准确，如"noisy lifestyle"可替换为"A vibrant social life"，"sense of technology"可替换为"a modern architectural appeal"。eg. People are drawn to skyscrapers because they possess a modern architectural appeal.

4. 各别句子存在严重杂糅和语法错误，如"These people love to have a noisy lifestyle who want to stay with others making there life being colorful with the time talking with other people"可改为"These individuals prefer a vibrant social environment. They enjoy constant interaction with others, which makes their lives colorful"。"Prefer to living in a vertical city with tall buildings,I want to live in a horizontal city with few tall buildings."可改为"In conclusion, while vertical cities offer certain advantages, I firmly believe that a horizontal city layout is superior. The reduced light pollution, quieter environment, and stronger sense of community in low-rise areas contribute significantly to a higher quality of life."
```

## 相关资源

- 如需更详细的评分标准，参见 [reference.md](reference.md)
- 如需更多示例，参见 [examples.md](examples.md)
