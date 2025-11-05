# AI提示词架构规范

## 设计原则

**职责分离，统一架构**

所有AI调用遵循统一的四层消息组装架构：

```
┌─────────────────────────────────────────┐
│ 1. System Prompt（系统提示词）           │
│ - AI角色定位                             │
│ - 通用规则和约束                         │
│ - 输出格式要求                           │
│ - ❌ 不包含任何业务数据/变量             │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│ 2. User Context（用户上下文）            │
│ - 数据摘要/Schema信息                    │
│ - 业务参数（SQL查询、图表类型等）        │
│ - ✅ 所有动态数据都在这里                │
│ - 每次调用都添加                         │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│ 3. Conversation History（对话历史）      │
│ - 仅包含 user 和 assistant               │
│ - 不包含 system 和初始上下文              │
│ - 适用于多轮对话场景                     │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│ 4. Current Message（当前用户消息）       │
│ - 用户的最新需求或问题                    │
└─────────────────────────────────────────┘
```

## 架构优势

### 1. Token优化
- System Prompt（纯规则）在多轮对话中只需发送一次
- User Context（数据）每次都添加，确保AI始终基于最新上下文
- 避免在System中混入动态数据，减少重复传输

### 2. 职责清晰
- **System**: "你是谁，要做什么，怎么做"
- **User Context**: "当前的数据/环境是什么"
- **History**: "之前说过什么"
- **Current**: "现在要做什么"

### 3. 易于维护
- System Prompt 独立管理，不受数据影响
- 数据变量集中在 User Context，便于调试
- 提示词模板可独立更新到数据库

## 实现模式

### 标准实现（多轮对话）

```typescript
export async function callAI(
  userMessage: string,
  conversationHistory: Message[],
  contextData: ContextData
) {
  const messages: OpenRouterMessage[] = [];
  
  // 1. 系统提示词（不渲染数据变量）
  messages.push({
    role: 'system',
    content: await loadSystemPrompt()
  });
  
  // 2. 数据上下文（每次都添加）
  messages.push({
    role: 'user',
    content: await renderUserContext(contextData)
  });
  
  // 3. 对话历史
  messages.push(...conversationHistory);
  
  // 4. 当前用户消息
  messages.push({
    role: 'user',
    content: userMessage
  });
  
  return await callAI(messages);
}
```

### 简化实现（单次调用）

```typescript
export async function callAI(
  userMessage: string,
  contextData: ContextData
) {
  const messages: OpenRouterMessage[] = [];
  
  // 1. 系统提示词
  messages.push({
    role: 'system',
    content: await loadSystemPrompt()
  });
  
  // 2. 数据上下文 + 用户消息（可合并）
  messages.push({
    role: 'user',
    content: await renderUserContext(contextData) + '\n\n' + userMessage
  });
  
  return await callAI(messages);
}
```

## 提示词文件组织

### 文件命名规范

```
{序号}_{功能ID}_{类型}.md

示例：
- 1_sql_query_generator_system.md    （SQL助手-系统提示词）
- 1_sql_query_generator_user.md      （SQL助手-用户上下文）
- 4_ai_chart_chat_ask_system.md      （AI图表问答-系统提示词）
- 4_ai_chart_chat_ask_user.md        （AI图表问答-用户上下文）
```

### 文件内容规范

#### System Prompt（系统提示词）

```markdown
你是一个[角色定位]。

💡 你的能力：
1. [能力1]
2. [能力2]

⚠️ 重要规则：
- [规则1]
- [规则2]

💬 交流风格：
- [风格要求]
```

**关键点**：
- ❌ 不使用任何 `{{变量}}`
- ❌ 不包含具体的数据信息
- ✅ 只包含角色定位和通用规则

#### User Context Prompt（用户上下文）

```markdown
📊 当前数据信息：

**参数1**：{{param1}}
**参数2**：{{param2}}

{{dataContext}}

请基于以上信息[执行具体任务]。
```

**关键点**：
- ✅ 使用 `{{变量}}` 承载动态数据
- ✅ 包含所有业务上下文信息
- ✅ 可包含任务特定的指令

## 项目中的应用

### 1. SQL查询助手

**System** (`1_sql_query_generator_system.md`):
- SQL助手的角色定位
- 通用查询规则（如使用代码块、时间排序等）
- 交流风格要求

**User Context** (`1_sql_query_generator_user.md`):
- 当前项目的表名
- Schema结构信息

**实现** (`src/api/sqlAssistantApi.ts`):
```typescript
// 1. System: 不渲染变量
messages.push({ role: 'system', content: template.systemPrompt });

// 2. User Context: 渲染 schemaInfo 和 tableName
const dataContext = promptRenderer.render(template.userPrompt, {
  schemaInfo,
  tableName
});
messages.push({ role: 'user', content: dataContext });

// 3. 对话历史
messages.push(...conversationHistory);

// 4. 当前消息
messages.push({ role: 'user', content: userInput });
```

### 2. 图表推荐

**System** (`2_chart_recommend_system.md`):
- 数据可视化专家角色
- 支持的图表类型
- 输出格式要求（JSONP风格）

**User Context** (`2_chart_recommend_user.md`):
- SQL查询语句
- 用户特殊要求

**实现** (`src/api/chartRecommendationWithConfig.ts`):
```typescript
// 1. System: 不渲染变量
messages.push({ role: 'system', content: template.systemPrompt });

// 2. User Context: 渲染 sqlQuery 和 userInput
const dataContext = promptRenderer.render(template.userPrompt, {
  sqlQuery,
  userInput: userTipMessage
});
messages.push({ role: 'user', content: dataContext });
```

### 3. AI图表生成器

**双模式设计**：

#### Generate模式（生成配置）
- **System**: ECharts生成助手，render函数规则
- **User Context**: 数据摘要 + 图表类型 + 示例代码
- **History**: 历史对话
- **Current**: 当前用户需求

#### Ask模式（问答咨询）
- **System**: 灵活双责任助手（问答+代码生成）
- **User Context**: 数据摘要
- **History**: 历史对话
- **Current**: 当前用户问题

**实现** (`src/api/aiChartGeneratorApi.ts`):
```typescript
// 1. System
messages.push({ role: 'system', content: await generateSystemPrompt(chatMode) });

// 2. User Context
if (chatMode === 'generate') {
  messages.push({ 
    role: 'user', 
    content: await generateInitialUserMessage(sqlData, chartType, echartsExampleCode) 
  });
} else {
  messages.push({ 
    role: 'user', 
    content: await generateAskModeDataContext(sqlData) 
  });
}

// 3. History
messages.push(...conversationHistory);

// 4. Current
messages.push({ role: 'user', content: userMessage });
```

### 4. AI模块生成器

**System** (`3_module_generator_system.md`):
- 运营策划助手角色
- 推荐规则
- JSON输出要求

**User Context** (`3_module_generator_user.md`):
- 模块名称
- 运营目标描述

**实现** (`src/api/aiModuleGenerator.ts`):
```typescript
// 1. System: 不渲染变量
messages.push({ role: 'system', content: template.systemPrompt });

// 2. User Context: 渲染业务数据
const userPrompt = promptRenderer.render(template.userPrompt, {
  moduleName,
  moduleDescription
});
messages.push({ role: 'user', content: userPrompt });
```

## 开发检查清单

在新增或修改AI调用时，请确保：

- [ ] **System Prompt 不包含任何 `{{变量}}`**
- [ ] **User Context 承载所有动态数据**
- [ ] **消息组装遵循"System → Context → History → Current"顺序**
- [ ] **对话历史只包含 user 和 assistant 角色**
- [ ] **System Prompt 可独立阅读理解（不依赖外部数据）**
- [ ] **User Context 可独立测试（变量替换后完整可读）**
- [ ] **提示词文件命名符合规范**
- [ ] **代码注释标注消息组装的四个层次**

## 维护建议

### 提示词更新流程

1. **开发阶段**：修改 `src/config/prompts/*.md` 文件
2. **测试验证**：确保变量渲染正确，AI响应符合预期
3. **部署到生产**：通过后台管理将提示词同步到数据库
4. **回退机制**：代码中保留默认提示词作为 fallback

### Token成本优化

1. **System Prompt 精简化**：
   - 移除冗余说明
   - 合并相似规则
   - 使用简洁表达

2. **User Context 动态化**：
   - 只传必要的数据
   - 数据摘要而非全量
   - 根据场景选择性传递

3. **对话历史管理**：
   - 限制历史长度（如最近25轮）
   - 必要时总结历史内容
   - 清除无关的中间消息

## 相关文档

- [AI图表生成器会话架构](./ai-chart-conversation-architecture.md)
- [提示词配置说明](../src/config/prompts/README.md)

---

**更新时间**: 2025-11-05
**维护人**: UBA团队

