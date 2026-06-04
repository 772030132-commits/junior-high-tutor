# 系统架构设计

## 一、技术栈

| 层 | 选型 | 理由 |
|------|------|------|
| 框架 | **React 18.3** + **Vite 6** + **@vitejs/plugin-react 4.x** | 稳妥成熟，生态完整，PWA 支持好 |
| 语言 | **TypeScript** | 知识库数据结构复杂，类型检查防错 |
| UI | **Tailwind CSS** | 开发快、响应式、平板适配方便 |
| 路由 | **React Router v6** | SPA 路由标准方案 |
| 状态管理 | **Zustand** | 比 Redux 轻量，比 Context 性能好 |
| 本地存储 | **Dexie.js**（IndexedDB 封装） | 知识库+用户数据量大，LocalStorage 不够用 |
| PWA | **vite-plugin-pwa** | 自动生成 Service Worker，离线缓存 |
| AI | **DeepSeek API**（前端直连） | 用户指定，无需后端 |
| 语音 STT | **Web Speech API**（SpeechRecognition） | 浏览器原生，免费，安卓 Chrome 支持 |
| 语音 TTS | **Web Speech API**（SpeechSynthesis） | 同上 |
| PDF 提取 | **PDF.js** | 考卷 PDF 文字提取 |
| 图片 OCR | **Tesseract.js** + chi_sim | 考卷拍照文字识别（免费，浏览器端运行） |
| 图表/交互图 | **Canvas/SVG**（原生） | 地理交互地图、物理凸透镜动画 |
| 数学渲染 | **KaTeX** | 数学公式/化学方程式渲染 |
| 构建部署 | **Vite build → 静态文件 → GitHub Pages** | 免费静态托管 |

---

## 二、项目目录结构

```
初中辅导/
├── public/
│   ├── icon-192.png          # PWA 图标
│   ├── icon-512.png
│   └── manifest.json         # PWA 清单
├── data/                     # 知识库源数据（JSON）
│   ├── math/                 # 数学（华师大版，七上~九下）
│   ├── english/              # 英语（仁爱版，单词表/语法/阅读）
│   ├── chinese/              # 语文（古诗文/名著/范文/基础知识）
│   ├── biology/              # 生物（北师大版）
│   ├── geography/            # 地理（人教版，含交互地图数据）
│   ├── history/              # 历史（大事年表/人物/史料）
│   ├── politics/             # 政治（知识点/术语表/时政）
│   ├── physics/              # 物理（沪科版，公式/实验/题库）
│   ├── chemistry/            # 化学（沪教版，方程式/实验/符号）
│   └── exam-papers/          # 真题库（结构化题目数据）
├── src/
│   ├── main.tsx              # 入口
│   ├── App.tsx               # 根组件（路由+布局）
│   ├── components/           # 通用 UI 组件
│   │   ├── ui/               # 基础 UI（Button/Card/Modal/Tabs...）
│   │   ├── chat/             # AI 对话组件（消息列表/输入框/语音按钮）
│   │   ├── knowledge-tree/   # 知识点树组件（通用，各科复用）
│   │   ├── exam/             # 考试相关组件（答题/批改/错题）
│   │   ├── plan/             # 学习计划组件（日历/任务列表）
│   │   └── subject/          # 学科特有组件
│   ├── pages/                # 页面级组件
│   │   ├── HomePage.tsx      # 首页（AI家教主界面）
│   │   ├── CoursesPage.tsx   # 课程中心
│   │   ├── ExamPage.tsx      # 考试中心
│   │   ├── PlanPage.tsx      # 学习计划
│   │   └── SettingsPage.tsx  # 设置
│   ├── services/             # 服务层
│   │   ├── deepseek.ts       # DeepSeek API 调用封装
│   │   ├── speech.ts         # 语音识别/合成服务
│   │   ├── ocr.ts            # OCR 服务（Tesseract.js）
│   │   ├── pdf.ts            # PDF 解析服务
│   │   └── knowledge-base.ts # 知识库加载/查询服务
│   ├── stores/               # Zustand 状态管理
│   │   ├── chatStore.ts      # 对话状态
│   │   ├── userStore.ts      # 用户设置/进度
│   │   ├── examStore.ts      # 考试/错题状态
│   │   └── planStore.ts      # 学习计划状态
│   ├── db/                   # IndexedDB 数据库
│   │   ├── schema.ts         # 数据库表结构
│   │   └── migrations.ts     # 数据库迁移
│   ├── hooks/                # 自定义 Hooks
│   ├── types/                # TypeScript 类型定义
│   │   ├── knowledge.ts      # 知识点数据类型
│   │   ├── exam.ts           # 考试/题目数据类型
│   │   └── chat.ts           # 对话数据类型
│   └── utils/                # 工具函数
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── .claude/                  # Claude Code 配置
```

---

## 三、数据架构

### 3.1 存储分层

```
┌──────────────────────────────────────┐
│          IndexedDB（Dexie.js）        │
│  ┌─────────┬─────────┬────────────┐  │
│  │ 知识库   │ 用户数据 │ 缓存数据    │  │
│  │ (JSON   │ (进度/  │ (对话/     │  │
│  │  导入)  │  错题/  │  试卷缓存) │  │
│  │         │  设置)  │            │  │
│  └─────────┴─────────┴────────────┘  │
└──────────────────────────────────────┘
         ▲                    ▲
         │ 首次加载时导入      │ 实时读写
         │                    │
    data/*.json          App 运行时
```

### 3.2 IndexedDB 表设计

| 表名 | 内容 | 关键字段 |
|------|------|----------|
| `knowledge_points` | 所有学科知识点 | id, subject, grade, semester, chapter, type, definition, examples |
| `vocabulary` | 英语单词表 | id, word, phonetic, pos, meaning, unit, grade |
| `exam_questions` | 真题/模拟题 | id, subject, year, source, type, content, answer, analysis |
| `wrong_questions` | 错题本 | id, question_id, user_answer, correct_answer, added_at, mastered |
| `chat_history` | AI 对话记录 | id, timestamp, role, content, context_subject, context_chapter |
| `user_progress` | 学习进度 | subject, chapter, knowledge_point_id, status, updated_at |
| `study_plan` | 学习计划 | id, subject, task, target_date, completed |
| `user_settings` | 用户设置 | key, value（年级/API Key/教材版本等） |

### 3.3 知识库加载流程

```
App 首次启动
  → 检测 IndexedDB 是否有 knowledge_points 表数据
  → 无数据：从 data/ 目录 JSON 文件批量导入
  → 有数据：直接使用
  → 后续版本更新时，版本号机制增量更新
```

---

## 四、AI 集成架构

### 4.1 DeepSeek API 调用模式

```
用户输入（文字/语音转文字）
    ↓
┌──────────────────────────────────┐
│  构建系统提示词（System Prompt）   │
│  ┌────────────────────────────┐  │
│  │ 1. 角色设定（科目/年级/风格） │  │
│  │ 2. 教材版本知识约束         │  │
│  │ 3. 当前上下文（学科/章节）    │  │
│  │ 4. 行为规则（分步引导等）    │  │
│  └────────────────────────────┘  │
│           ↓                      │
│  ┌────────────────────────────┐  │
│  │  DeepSeek Chat API         │  │
│  │  POST /v1/chat/completions │  │
│  └────────────────────────────┘  │
│           ↓                      │
│  解析响应 → 展示文字 + TTS朗读    │
└──────────────────────────────────┘
```

### 4.2 系统提示词结构

每个学科的 AI 调用有两层提示词：

**基础层（所有学科共用）：**
- "你是泉州初中全科AI教师，熟悉福建中考（800分制）"
- "教材版本：数学华师大版、英语仁爱版、语文部编版..."
- "不准直接给答案，必须分步引导（数学/物理/化学）"
- "回答准确优先，不确定时说明'这点我不确定'"

**学科层（按当前学科切换）：**
- 数学：华师大版知识点范围 + 分步引导规则
- 英语：仁爱版单词范围 + 语法体系
- 语文：古诗文篇目 + 阅读答题模板
- 历史：讲故事风格 + 时间线约束
- ...（9科各有专属提示词片段）

### 4.3 上下文注入

从课程/考试模块跳转到 AI 对话时，自动注入上下文：

```
用户从「数学·七上·1.3相反数」点"问家教"
  → 系统自动在对话开头注入不可见上下文：
  "当前用户正在学习：数学，华师大版，七年级上册，第1章有理数，1.3相反数。
   相关知识：数轴(1.2)、绝对值(1.4)。"
  → AI 回应时会自然关联前后知识点
```

---

## 五、PWA 离线策略

| 资源类型 | 缓存策略 | 说明 |
|----------|----------|------|
| HTML/CSS/JS | Precache（安装时缓存） | App shell 始终可用 |
| 知识库 JSON | Precache | 首次安装后离线可用 |
| AI 对话 | Network First | 离线时显示"AI暂时离开" |
| 用户数据 | IndexedDB（本地） | 始终可用 |
| 真题 PDF | Cache First（按需缓存） | 已下载的离线可看 |
| 图标/图片 | Cache First | 静态资源 |

离线模式下：
- ✅ 浏览课程知识点
- ✅ 查看错题本和重做错题
- ✅ 查看学习计划和进度
- ❌ AI 对话/AI出卷（显示明确提示）
- ❌ 真题在线作答需联网的题目

---

## 六、关键架构决策记录（已全部确认）

| # | 决策 | 选择 | 理由 |
|---|------|------|------|
| 1 | 框架 | React 18.3 + TypeScript + Vite 6 | 稳妥成熟路线，生态完整 |
| 2 | UI | Tailwind CSS v3 | 生态最成熟，教程多 |
| 3 | 状态管理 | Zustand | 轻量，适合中等复杂度 |
| 4 | 存储 | IndexedDB（Dexie.js） | 远超 LocalStorage 5MB 限制 |
| 5 | 知识库更新 | JSON文件保留 + IndexedDB版本号 | 两者都保留，版本号触发增量更新 |
| 6 | API Key 存储 | IndexedDB 明文存储 | 平板单人使用，风险可接受 |
| 7 | API 调用 | 前端直连 DeepSeek | 无需后端 |
| 8 | API 失败处理 | 自动重试1次 → 提示用户 | 减少网络抖动影响 |
| 9 | AI 学科切换 | 根据问题内容自动检测切换 | 全科教师无缝切换 |
| 10 | 语音 | Web Speech API | 免费，安卓 Chrome 原生支持 |
| 11 | OCR | Tesseract.js | 免费，浏览器端运行 |
| 12 | 对话历史 | 保留30天自动清理 | 控制存储增长 |
| 13 | 考试作答 | 每题自动保存 IndexedDB | 断点续做 |
| 14 | 首次加载 | 全量导入 + 进度条 | 用户可接受几秒等待 |
| 15 | 部署 | GitHub Pages，push 自动部署 | 免费，自动 |
| 16 | PWA 安装提示 | 新手引导完成后弹出 | 不错过安装窗口 |
| 17 | 全局异常处理 | ErrorBoundary + 友好错误页 + 刷新按钮 | 崩溃时用户有清晰指引 |

---

## 七、组件树（Component Tree）

```
App
├── Layout
│   ├── TopBar（🏠 初中辅导 + ⚙️设置入口）
│   └── BottomNav（5 Tab：首页/课程/考试/计划/我的）
│
├── HomePage（首页 = AI家教主界面）
│   ├── DailyOverviewCard（今日概览：计划完成/打卡/待复习）
│   ├── QuickEntryBar（[讲知识点] [出几道题] [帮我定计划]）
│   ├── ChatMessageList（AI对话消息列表）
│   │   └── ChatBubble（单条消息：文字+朗读按钮）
│   ├── ContextTag（来自课程/考试的上下文标签，可关闭）
│   └── ChatInput（输入框 + 🎤语音按钮 + 发送按钮）
│       └── VoiceRecorder（语音录音状态：🔴录音中/点击停止）
│
├── CoursesPage（课程中心）
│   ├── SubjectGrid（9科 Emoji 入口网格 + 进度条）
│   ├── KnowledgeTree（通用知识点树：章节→小节→知识点）
│   │   └── TreeNode（展开/折叠 + 状态图标 ✅🔄）
│   ├── KnowledgeDetail（知识点详情卡片）
│   │   ├── ConceptCard（概念定义+公式+关键词）
│   │   ├── ExampleList（典型例题列表）
│   │   ├── RelatedKnowledge（关联知识点链接）
│   │   └── AskTeacherButton（🤖 问家教 固定底部按钮）
│   └── SubjectSpecific（各学科特有组件）
│       ├── math/StepPractice（阶梯练习：3层难度）
│       ├── math/GeometryCanvas（几何SVG图示）
│       ├── english/Flashcard（单词闪卡：翻转+滑动）
│       ├── english/SpellingTest（拼写测试：TTS朗读→打字）
│       ├── english/GrammarPractice（语法专题练习）
│       ├── english/ReadingPassage（阅读文章+题目）
│       ├── chinese/ClassicalText（古诗文逐句翻译）
│       ├── chinese/CompositionTool（作文：技巧+范文+批改）
│       ├── chinese/ClassicsExam（名著考点专项）
│       ├── geography/InteractiveMap（交互式地图SVG）
│       ├── history/TimelineAxis（时间轴组件）
│       ├── physics/LensAnimation（凸透镜成像动画）
│       └── chemistry/EquationBalancer（方程式配平训练）
│
├── ExamPage（考试中心）
│   ├── ExamWizard（AI出卷4步向导）
│   │   ├── Step1Subject（选学科）
│   │   ├── Step2Scope（选范围：章节/知识点）
│   │   ├── Step3Difficulty（选难度+题量）
│   │   └── Step4Generate（生成试卷确认）
│   ├── AnswerSheet（在线作答界面）
│   │   ├── QuestionCard（题目卡片：题号+题干+输入区）
│   │   ├── ProgressBar（作答进度：3/20）
│   │   └── AskAIButton（🤖 这题不会）
│   ├── ResultReport（成绩报告）
│   │   ├── ScoreDisplay（分数+等级）
│   │   ├── KnowledgeRadar（知识点得分率雷达图）
│   │   └── WrongQuestionList（错题列表+🤖解析入口）
│   ├── WrongQuestionBook（错题本）
│   │   ├── WrongQuestionCard（错题：原答案+正确答案+来源）
│   │   └── RedoButton（🔄重做）
│   ├── RealExamBrowser（真题库）
│   │   ├── ExamFilter（年份/学科筛选）
│   │   └── ExamPaperView（真题在线作答视图）
│   └── PaperAnalyzer（考卷分析）
│       ├── UploadArea（📤 上传PDF/拍照）
│       ├── OcrProgress（OCR处理进度）
│       └── AnalysisReport（AI分析报告：错题/薄弱点/建议）
│
├── PlanPage（学习计划）
│   ├── WeekOverview（本周日历+完成率图表）
│   ├── DailyTaskList（今日任务清单）
│   │   └── TaskItem（☑️勾选 + ➕添加 + 🗑️删除）
│   ├── PlanWizard（AI制定计划3步向导）
│   │   ├── StepSubjects（选科目）
│   │   ├── StepTime（定时间范围）
│   │   └── StepGenerate（确认生成）
│   ├── ExamModeToggle（考前模式开关）
│   └── CountdownTimer（考试倒计时）
│
└── SettingsPage（我的）
    ├── GradeSelector（年级/学期设置）
    ├── ApiKeyInput（DeepSeek API Key配置）
    ├── TextbookConfig（教材版本确认）
    ├── StatsPanel（学习数据统计）
    ├── BackupButton（数据导出JSON）
    └── AboutSection（关于/版本）
```

### 组件复用关系

```
通用 UI 组件（components/ui/）
  Button, Card, Modal, Tabs, ProgressBar, Badge, Input, Select
    ↑ 被所有页面使用

业务通用组件（components/）
  KnowledgeTree, ChatBubble, QuestionCard, WrongQuestionCard
    ↑ 被多个页面使用

学科特有组件（components/subject/）
  Flashcard, GeometryCanvas, InteractiveMap, LensAnimation...
    ↑ 仅在对应学科的课程页面使用
```

---

## 八、路由表（Route Table）

| 路径 | 页面组件 | 说明 |
|------|----------|------|
| `/` | `HomePage` | 默认首页，AI 家教主界面 |
| `/courses` | `CoursesPage` | 课程中心 → 学科选择 |
| `/courses/:subject` | `SubjectPage` | 某学科知识点树 |
| `/courses/:subject/:pointId` | `KnowledgeDetail` | 某知识点详情 |
| `/exam` | `ExamPage` | 考试中心主页 |
| `/exam/ai-test/new` | `ExamWizard` | AI出卷向导 |
| `/exam/ai-test/:testId` | `AnswerSheet` | 在线作答 |
| `/exam/ai-test/:testId/result` | `ResultReport` | 成绩报告 |
| `/exam/wrong-book` | `WrongQuestionBook` | 错题本 |
| `/exam/real-exam` | `RealExamBrowser` | 真题库 |
| `/exam/analyze` | `PaperAnalyzer` | 考卷分析上传 |
| `/plan` | `PlanPage` | 学习计划主页 |
| `/plan/exam-mode` | `ExamModePage` | 考前冲刺模式 |
| `/settings` | `SettingsPage` | 设置 |
| `/onboarding` | `OnboardingFlow` | 新手引导（首次打开） |

---

## 九、状态管理（Zustand Store 接口）

### chatStore

```typescript
interface ChatStore {
  messages: Message[];           // 对话消息列表
  isStreaming: boolean;          // 是否正在接收AI回复
  voiceEnabled: boolean;         // TTS朗读开关
  context: ChatContext | null;   // 当前上下文（从课程/考试带过来）
  
  sendMessage(text: string): Promise<void>;
  clearContext(): void;
  toggleVoice(): void;
  loadHistory(date: string): Message[];
}
```

### userStore

```typescript
interface UserStore {
  grade: number;                 // 当前年级（7/8/9）
  semester: '上' | '下';        // 当前学期
  apiKey: string;                // DeepSeek API Key
  textbookConfig: Record<string, string>; // 各科教材版本
  onboardingCompleted: boolean;  // 是否完成新手引导
  
  setGrade(grade: number): void;
  setApiKey(key: string): void;
  updateProgress(subject: string, pointId: string, status: string): void;
}
```

### examStore

```typescript
interface ExamStore {
  currentTest: Test | null;      // 当前正在做的试卷
  testHistory: TestResult[];     // 历史成绩
  wrongQuestions: WrongQuestion[]; // 错题列表
  
  startTest(subject: string, scope: string, difficulty: string): Promise<void>;
  submitAnswer(questionId: string, answer: string): void;
  submitTest(): Promise<TestResult>;
  getWrongQuestions(subject?: string): WrongQuestion[];
  markWrongAsMastered(questionId: string): void;
}
```

### planStore

```typescript
interface PlanStore {
  dailyTasks: Task[];            // 今日任务
  weeklyGoals: Goal[];           // 本周目标
  isExamMode: boolean;           // 考前模式开关
  examDate: string | null;       // 考试日期（倒计时用）
  
  addTask(task: Task): void;
  toggleTask(taskId: string): void;
  generatePlan(subjects: string[], duration: number): Promise<void>;
  toggleExamMode(): void;
}
```

---

## 十、数据流架构

```
┌────────────────────────────────────────────────────┐
│                   用户操作                           │
└────────────────────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   ┌─────────┐    ┌─────────┐    ┌──────────┐
   │ 学习课程 │    │ AI对话  │    │ 做题/考试 │
   └────┬────┘    └────┬────┘    └─────┬─────┘
        │              │               │
   ┌────▼────┐   ┌────▼────┐   ┌─────▼──────┐
   │知识库查询│   │DeepSeek │   │ 批改/成绩   │
   │IndexedDB│   │  API    │   │ IndexedDB  │
   └────┬────┘   └────┬────┘   └─────┬──────┘
        │              │               │
        └──────────────┼───────────────┘
                       ▼
              ┌────────────────┐
              │  Zustand Store │  ← 统一状态管理
              │  (chat/user/   │
              │   exam/plan)   │
              └───────┬────────┘
                      │
         ┌────────────┼────────────┐
         ▼            ▼            ▼
    ┌─────────┐ ┌─────────┐ ┌──────────┐
    │ 更新UI   │ │持久化到  │ │ 触发副作用│
    │(React)  │ │IndexedDB │ │(TTS/通知) │
    └─────────┘ └─────────┘ └──────────┘
```

**关键数据流说明：**

1. **学习课程流**：`CoursesPage → KnowledgeTree → KnowledgeDetail → 点"问家教" → 注入上下文 → HomePage(AI对话)`
2. **AI 出卷流**：`ExamWizard → DeepSeek 生成题目 → AnswerSheet → 提交 → 批改 → ResultReport → 错题入 WrongQuestionBook`
3. **考卷分析流**：`上传PDF/拍照 → PDF.js/OCR → 提取文字 → DeepSeek分析 → AnalysisReport → 错题自动入错题本`
4. **学习计划流**：`PlanWizard → DeepSeek生成计划 → 拆分为 Task[] → DailyTaskList → 勾选完成 → 更新进度`

---

## 十一、依赖安装清单

```bash
# 核心
npm create vite@latest . -- --template react-ts
npm install

# UI
npm install tailwindcss @tailwindcss/vite

# 路由
npm install react-router-dom

# 状态管理
npm install zustand

# 数据库
npm install dexie

# PWA
npm install vite-plugin-pwa

# AI
npm install openai  # DeepSeek 兼容 OpenAI SDK

# 工具
npm install katex pdfjs-dist tesseract.js
```
