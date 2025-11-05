# AI图表生成器 - 会话历史架构

> **注意**: 本文档是 [AI提示词架构规范](./ai-prompt-architecture.md) 在图表生成器场景的具体应用。
> 如需了解整个项目的统一架构设计，请先阅读该文档。

## 设计原则

**职责分离，极简清晰**

```
UI层：只传对话
    ↓
API层：每次重新组装（系统 + 上下文 + 对话 + 当前）
```

### 提示词职责分离

- **系统提示词**：AI角色定位、规则、格式要求等**指导性内容**
- **用户上下文**：数据摘要、图表类型等**纯数据信息**
- **对话历史**：用户和助手的历史交互
- **当前消息**：用户当前的需求或问题

## 实现

### UI层

**只存储用户和助手的对话**：

```typescript
conversationHistoryRef.current = [
  { role: 'user', content: '帮我生成柱状图' },
  { role: 'assistant', content: '好的，已生成...' },
  { role: 'user', content: '改成折线图' },
  { role: 'assistant', content: '已修改...' },
  // ... 更多对话
];
```

### API层

**每次自动组装完整消息**：

```typescript
export async function generateChartWithAI(params) {
  const messages = [];
  
  // 1. 系统提示词（每次添加）
  messages.push({
    role: 'system',
    content: generateSystemPrompt(chatMode)
  });
  
  // 2. 数据上下文（每次添加）
  if (chatMode === 'generate') {
    messages.push({
      role: 'user',
      content: '数据摘要 + 图表类型 + 示例代码'
    });
    messages.push(...conversationHistory); // 对话历史
    messages.push({ role: 'user', content: userMessage }); // 当前消息
  } else {
    // 问答模式
    if (首次) {
      messages.push({ content: '数据摘要 + 用户问题' });
    } else {
      messages.push({ content: '数据摘要' });
      messages.push(...conversationHistory);
      messages.push({ content: userMessage });
    }
  }
  
  // 3. 调用AI
  return await callAI(messages);
}
```

## 两种模式

### Generate模式

每次发送：
```
System: ECharts生成助手...
User: [数据摘要 + 图表类型 + 示例代码]
Assistant: 已生成柱状图...     } 历史对话
User: 改成折线图              } (来自conversationHistory)
User: [当前用户消息]
```

### Ask模式（灵活双重职责）

**职责**：
- 默认：回答问题、提供建议和指导
- 用户明确要求时：生成完整render函数（与Generate模式相同格式）

**首次**：
```
System: ECharts分析助手（支持问答和代码生成）...
User: [数据摘要]
User: 用户问题
  示例："什么图表合适？"
  或："帮我生成一个柱状图"（会生成完整render函数）
```

**后续**：
```
System: ECharts分析助手...
User: [数据摘要]
User: 最大值是多少？           } 历史对话
Assistant: 最大值是100         }
User: [当前用户问题]
  可以是：提问 或 要求生成代码
```

**特点**：
- ✅ 不限制图表类型，根据需求灵活生成
- ✅ AI智能判断用户意图（问答 vs 代码生成）
- ✅ 可以只提供建议，也可以生成可用代码

## 代码示例

### UI层（发送消息）

```typescript
// 发送消息
const handleSendMessage = async (message: string) => {
  // 1. 添加到对话历史
  conversationHistoryRef.current.push({
    role: 'user',
    content: message,
  });
  
  // 2. 调用API（只传对话）
  const response = await generateChartWithAI({
    sqlData,
    conversationHistory: conversationHistoryRef.current,
    userMessage: message,
    chatMode,
  });
  
  // 3. 添加AI回复
  conversationHistoryRef.current.push({
    role: 'assistant',
    content: response,
  });
};
```

### UI层（清空对话）

```typescript
const handleClearConversation = () => {
  conversationHistoryRef.current = [];
  setMessages([]);
};
```

## 优势

| 方面 | 说明 |
|------|------|
| **极简** | UI层只需追加消息，无需任何判断 |
| **清晰** | API层每次重新组装，逻辑一目了然 |
| **稳定** | 无需标志位，无需判断，不会出错 |
| **易测** | 输入输出明确，易于测试 |

## 日志示例

**首次对话**：
```
🔍 API收到对话请求: {对话历史长度: 0, 是否首次: true, 模式: 'generate'}
✅ 消息组装完成: 总计 3 条
```

**第二次对话**：
```
🔍 API收到对话请求: {对话历史长度: 2, 是否首次: false, 模式: 'generate'}
✅ 消息组装完成: 总计 6 条
```

## 总结

- ✅ **UI层**：只管对话，极简
- ✅ **API层**：每次重组，清晰
- ✅ **无标志位**：不需要dataContextInjected
- ✅ **无复杂判断**：逻辑直观易懂
- ✅ **符合直觉**：职责分离，各司其职

这就是最简洁清晰的架构！

