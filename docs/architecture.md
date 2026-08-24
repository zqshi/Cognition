# Cognition 技术架构文档

> 面向Agent的认知记忆体系技术设计

---

## 1. 系统概述

### 1.1 定位

Cognition是一个面向Agent的基础设施，提供记忆与知识的双向流动能力。与传统RAG系统不同，Cognition不仅存储信息，还能从经验中学习，形成可复用的知识，并在知识过时后将其退化为记忆等待重新验证。

### 1.2 核心价值

| 能力 | 传统方案 | Cognition |
|-----|---------|-----------|
| 记忆存储 | 静态存储，无演化 | 动态演化，支持遗忘 |
| 知识形成 | 人工定义或无 | 从记忆中自动提炼 |
| 知识更新 | 手动更新 | 基于反馈自动调整 |
| 冲突处理 | 无 | 自动检测+人工确认 |

---

## 2. 架构设计

### 2.1 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                     应用层 (Application Layer)               │
│                                                             │
│  职责：Agent与系统的交互接口                                  │
│  - 记录接口：接收Agent的经验输入                              │
│  - 查询接口：提供经验检索能力                                 │
│  - 推荐接口：主动推送相关经验                                 │
│  - 管理接口：人工干预和配置                                   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                     处理层 (Processing Layer)                │
│                                                             │
│  职责：核心业务逻辑处理                                       │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  转化引擎 (Transformation Engine)                    │   │
│  │  - 模式检测：识别重复出现的模式                        │   │
│  │  - 知识合成：从多个记忆提炼规律                        │   │
│  │  - 冲突检测：发现矛盾的知识                           │   │
│  │  - 知识退化：过时知识降级为记忆                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  置信度引擎 (Confidence Engine)                       │   │
│  │  - 证据积累：支持/反驳的证据计数                       │   │
│  │  - 时间衰减：未验证的知识置信度下降                    │   │
│  │  - 效果反馈：应用结果影响置信度                        │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  检索引擎 (Retrieval Engine)                          │   │
│  │  - 语义匹配：基于含义的模糊检索                        │   │
│  │  - 上下文感知：基于当前场景推荐                        │   │
│  │  - 主动推荐：Agent决策时主动提供相关经验                │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                     存储层 (Storage Layer)                   │
│                                                             │
│  职责：数据持久化和查询                                       │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │  记忆库      │  │  知识库      │  │  转化日志    │        │
│  │  (向量+结构) │  │  (图+结构)   │  │  (时序+索引) │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 数据流

```
输入流：
Agent行为 → 事件捕获 → 结构化提取 → 记忆写入 → 转化评估

输出流：
Agent决策 → 上下文分析 → 经验检索 → 排序推荐 → 应用反馈

反馈流：
应用结果 → 效果评估 → 置信度更新 → 知识状态调整
```

---

## 3. 数据模型

### 3.1 核心实体

#### Memory（记忆单元）

```typescript
interface Memory {
  id: string;                    // UUID
  type: MemoryType;              // 事件、决策、观察、反思
  content: string;               // 原始描述
  structuredData?: Record<string, any>; // 结构化提取
  source: string;                // 来源标识
  timestamp: Date;               // 发生时间
  context: {
    agentId: string;
    taskId?: string;
    environment?: Record<string, any>;
  };
  confidence: number;            // 0-1
  accessCount: number;
  lastAccessed: Date;
  tags: string[];
  status: MemoryStatus;          // 活跃、待验证、已转化、已失效
  supersededBy?: string;         // 被替代的ID
}

enum MemoryType {
  EVENT = 'event',               // 事件记忆
  DECISION = 'decision',         // 决策记忆
  OBSERVATION = 'observation',   // 观察记忆
  REFLECTION = 'reflection'      // 反思记忆
}

enum MemoryStatus {
  ACTIVE = 'active',
  PENDING_VERIFICATION = 'pending_verification',
  TRANSFORMED = 'transformed',
  INVALID = 'invalid'
}
```

#### Knowledge（知识单元）

```typescript
interface Knowledge {
  id: string;                    // UUID
  type: KnowledgeType;           // 规则、模式、原则、方法论、框架
  statement: string;             // 知识陈述
  conditions: {
    preconditions?: Record<string, any>[];
    postconditions?: Record<string, any>[];
    scope?: Record<string, any>;
  };
  confidence: number;            // 0-1
  confidenceFactors: {
    evidenceCount: number;
    evidenceQuality: number;
    recency: number;
    consistency: number;
  };
  originMemories: string[];      // 源头记忆ID
  evidenceChain: EvidenceItem[];
  version: number;
  previousVersions: string[];
  supersededBy?: string;
  status: KnowledgeStatus;
  lastValidated: Date;
  validationSource?: string;
}

interface EvidenceItem {
  memoryId: string;
  contribution: number;          // 贡献度
}

enum KnowledgeType {
  RULE = 'rule',
  PATTERN = 'pattern',
  PRINCIPLE = 'principle',
  METHODOLOGY = 'methodology',
  FRAMEWORK = 'framework'
}

enum KnowledgeStatus {
  HYPOTHESIS = 'hypothesis',
  PENDING_VERIFICATION = 'pending_verification',
  VERIFIED = 'verified',
  OUTDATED = 'outdated',
  INVALID = 'invalid'
}
```

#### Transformation（转化记录）

```typescript
interface Transformation {
  id: string;                    // UUID
  type: TransformationType;
  sourceIds: string[];           // 来源ID
  targetId: string;              // 目标ID
  trigger: TransformationTrigger;
  reason: string;
  confidenceDelta: number;       // 置信度变化
  timestamp: Date;
  agentId?: string;
}

enum TransformationType {
  MEMORY_TO_KNOWLEDGE = 'memory_to_knowledge',
  KNOWLEDGE_TO_MEMORY = 'knowledge_to_memory',
  KNOWLEDGE_UPGRADE = 'knowledge_upgrade',
  KNOWLEDGE_MERGE = 'knowledge_merge',
  KNOWLEDGE_SPLIT = 'knowledge_split'
}

enum TransformationTrigger {
  AUTO_DETECTION = 'auto_detection',
  MANUAL_MARK = 'manual_mark',
  SYSTEM_MAINTENANCE = 'system_maintenance'
}
```

### 3.2 关系模型

```
Memory ──supports──→ Knowledge
Memory ──refutes───→ Knowledge
Memory ──supplements→ Knowledge
Memory ──conflicts──→ Knowledge
Knowledge ──evolves──→ Knowledge
Knowledge ──contains──→ Knowledge
Knowledge ──depends──→ Knowledge
```

---

## 4. 核心算法

### 4.1 置信度计算

```python
def calculate_confidence(
    base_confidence: float,
    evidence_count: int,
    time_elapsed: float,
    consistency_ratio: float,
    success_rate: float
) -> float:
    """
    计算置信度分数
    
    Args:
        base_confidence: 基础置信度 (0.3)
        evidence_count: 证据数量
        time_elapsed: 时间间隔（天）
        consistency_ratio: 一致性比例 (0-1)
        success_rate: 成功率 (0-1)
    
    Returns:
        置信度分数 (0-1)
    """
    # 证据因子：对数增长，上限2.0
    evidence_factor = min(log(evidence_count + 1) / log(10), 2.0)
    
    # 时间因子：指数衰减
    decay_rate = 0.01
    time_factor = exp(-decay_rate * time_elapsed)
    
    # 一致性因子
    consistency_factor = 0.5 + 0.5 * consistency_ratio
    
    # 效果因子
    effect_factor = 0.5 + 0.5 * success_rate
    
    # 综合计算
    confidence = base_confidence * evidence_factor * time_factor * consistency_factor * effect_factor
    
    # 限制在0-1范围
    return max(0.0, min(1.0, confidence))
```

### 4.2 模式检测

```python
def detect_patterns(memories: List[Memory]) -> List[Pattern]:
    """
    从记忆列表中检测模式
    
    检测策略：
    1. 相似度聚类：将相似记忆分组
    2. 频率统计：识别高频模式
    3. 一致性检查：验证模式的一致性
    """
    patterns = []
    
    # 1. 语义相似度聚类
    clusters = semantic_cluster(memories, threshold=0.7)
    
    for cluster in clusters:
        if len(cluster) >= MIN_EVIDENCE_COUNT:  # 至少3个证据
            # 2. 检查一致性
            consistency = calculate_consistency(cluster)
            
            if consistency >= MIN_CONSISTENCY:  # 至少80%一致
                # 3. 提取模式
                pattern = extract_pattern(cluster)
                patterns.append(pattern)
    
    return patterns
```

### 4.3 冲突检测

```python
def detect_conflicts(knowledge_base: List[Knowledge]) -> List[Conflict]:
    """
    检测知识库中的冲突
    
    冲突类型：
    1. 直接矛盾：A和B结论相反
    2. 条件冲突：同一知识在不同条件下结论不同
    3. 时效冲突：新旧知识结论不一致
    """
    conflicts = []
    
    for i, k1 in enumerate(knowledge_base):
        for k2 in knowledge_base[i+1:]:
            # 检查直接矛盾
            if are_contradictory(k1, k2):
                conflicts.append(Conflict(
                    type='direct_contradiction',
                    knowledge_ids=[k1.id, k2.id],
                    description=f"Knowledge {k1.id} contradicts {k2.id}"
                ))
            
            # 检查条件冲突
            if have_condition_conflict(k1, k2):
                conflicts.append(Conflict(
                    type='conditional_conflict',
                    knowledge_ids=[k1.id, k2.id],
                    description=f"Knowledge {k1.id} and {k2.id} have conflicting conditions"
                ))
    
    return conflicts
```

---

## 5. 核心机制

### 5.1 置信度系统

**置信度等级**：

| 范围 | 状态 | 含义 | 建议用途 |
|-----|------|------|---------|
| 0.8-1.0 | 强知识 | 高度可信 | 可直接用于决策 |
| 0.6-0.8 | 中知识 | 较可信 | 可参考但需注意边界 |
| 0.4-0.6 | 弱知识 | 有参考价值 | 需要验证后使用 |
| 0.2-0.4 | 记忆 | 历史记录 | 仅作为参考 |
| 0-0.2 | 噪声 | 可能无价值 | 考虑清理 |

**置信度更新规则**：

| 事件 | 置信度变化 |
|-----|-----------|
| 新证据支持 | +0.1 ~ +0.3 |
| 新证据反驳 | -0.1 ~ -0.3 |
| 应用成功 | +0.05 ~ +0.1 |
| 应用失败 | -0.1 ~ -0.2 |
| 时间衰减 | ×(1-λ) per day |
| 人工确认 | 直接设置 |

### 5.2 转化机制

**记忆→知识 触发条件**：

| 条件 | 说明 | 阈值 |
|-----|------|------|
| 重复验证 | 相同模式在不同场景被验证 | ≥3次独立验证 |
| 一致性检测 | 多个记忆指向相同结论 | 一致性>80% |
| 效果确认 | 基于记忆的决策产生正向结果 | 成功率>60% |
| 人工确认 | 人工标记某记忆为"规律" | 标记即可 |

**知识→记忆 触发条件**：

| 条件 | 说明 | 处理方式 |
|-----|------|---------|
| 时间衰减 | 超过90天未被验证 | 置信度衰减50%，降级为记忆 |
| 证据失效 | 支撑证据被证伪 | 标记失效，回到记忆状态 |
| 应用失败 | 基于该知识的决策连续失败3次 | 降低置信度，标记待验证 |
| 环境变化 | 适用条件不再满足 | 标记过时，降级为记忆 |

### 5.3 冲突解决

| 冲突类型 | 描述 | 解决策略 |
|---------|------|---------|
| 直接矛盾 | A说应该做X，B说不应该做X | 标记人工确认 |
| 条件冲突 | 同一知识在不同条件下结论相反 | 拆分为条件分支 |
| 时效冲突 | 新旧知识结论不一致 | 优先新知识，旧知识标记待验证 |
| 来源冲突 | 不同来源的知识不一致 | 检查来源可信度，权重调整 |

---

## 6. 存储设计

### 6.1 存储选型

| 存储类型 | 用途 | 技术选型 |
|---------|------|---------|
| 向量存储 | 语义检索 | Qdrant / Weaviate / Pinecone |
| 图存储 | 关系查询 | Neo4j / JanusGraph |
| 关系存储 | 结构化数据 | PostgreSQL |
| 时序存储 | 日志记录 | TimescaleDB / InfluxDB |
| 缓存 | 热点数据 | Redis |

### 6.2 索引设计

```sql
-- 记忆索引
CREATE INDEX idx_memory_type ON memories(type);
CREATE INDEX idx_memory_timestamp ON memories(timestamp);
CREATE INDEX idx_memory_tags ON memories USING GIN(tags);
CREATE INDEX idx_memory_status ON memories(status);

-- 知识索引
CREATE INDEX idx_knowledge_type ON knowledge(type);
CREATE INDEX idx_knowledge_confidence ON knowledge(confidence);
CREATE INDEX idx_knowledge_status ON knowledge(status);
CREATE INDEX idx_knowledge_version ON knowledge(version);

-- 转化日志索引
CREATE INDEX idx_transformation_type ON transformations(type);
CREATE INDEX idx_transformation_timestamp ON transformations(timestamp);
```

---

## 7. API设计

### 7.1 核心API

```typescript
// 记录经验
POST /api/v1/memories
Body: {
  type: MemoryType;
  content: string;
  source: string;
  tags?: string[];
}

// 查询记忆
GET /api/v1/memories
Query: {
  type?: MemoryType;
  tags?: string[];
  limit?: number;
  offset?: number;
}

// 检索相关经验
POST /api/v1/retrieve
Body: {
  query: string;
  context?: Record<string, any>;
  limit?: number;
  includeKnowledge?: boolean;
}

// 应用反馈
POST /api/v1/feedback
Body: {
  knowledgeId: string;
  success: boolean;
  context?: Record<string, any>;
}

// 人工确认
POST /api/v1/confirm
Body: {
  type: 'promote' | 'demote' | 'merge' | 'split';
  sourceIds: string[];
  targetId?: string;
  reason?: string;
}
```

### 7.2 推荐API

```typescript
// 主动推荐
POST /api/v1/recommend
Body: {
  taskId: string;
  taskType: string;
  context: Record<string, any>;
}
Response: {
  recommendations: Array<{
    id: string;
    type: 'memory' | 'knowledge';
    content: string;
    confidence: number;
    relevance: number;
    isNegative?: boolean;  // 反向教训
  }>;
}
```

---

## 8. 实现路径

### Phase 0：基础存储（MVP）

**目标**：验证数据模型可行性

**技术栈**：
- 存储：PostgreSQL + pgvector
- API：FastAPI / Express
- 向量：pgvector扩展

**产出**：
- 记忆的CRUD操作
- 基础语义检索
- 简单的标签系统

### Phase 1：被动转化

**目标**：验证记忆→知识的单向转化

**新增能力**：
- 自动模式检测
- 简单的置信度计算
- 记忆→知识的自动转化

### Phase 2：主动检索

**目标**：验证知识对Agent的实际价值

**新增能力**：
- 上下文感知检索
- 主动推荐系统
- 推荐结果反馈

### Phase 3：双向流动

**目标**：验证完整的认知循环

**新增能力**：
- 知识→记忆退化
- 版本管理
- 冲突检测与处理

### Phase 4：智能优化

**目标**：系统自优化能力

**新增能力**：
- 基于反馈的置信度优化
- 自动知识合成
- 预测性推荐

---

## 9. 与现有方案对比

| 维度 | 传统RAG | Karpathy LLM Wiki | Cognition |
|-----|---------|-------------------|-----------|
| **核心思路** | 检索相关片段 | 增量构建wiki | 记忆⇄知识双向流动 |
| **知识形态** | 文档片段 | 结构化wiki页面 | 带置信度的知识单元 |
| **更新机制** | 无（每次重算） | LLM维护wiki | 自动转化+退化 |
| **冲突处理** | 无 | Lint检测 | 置信度+冲突检测 |
| **适用场景** | 问答系统 | 个人知识库 | Agent长期学习 |
| **存储复杂度** | 低 | 低 | 中-高 |
| **维护成本** | 低 | 中 | 中 |

---

## 10. 风险与挑战

### 10.1 技术风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| 向量检索精度不足 | 检索结果不相关 | 混合检索（向量+关键词） |
| 置信度计算不准确 | 知识质量下降 | 人工校准+反馈循环 |
| 冲突检测误报 | 系统噪音增加 | 调整阈值+人工确认 |
| 存储性能瓶颈 | 查询延迟高 | 分层存储+缓存 |

### 10.2 产品风险

| 风险 | 影响 | 缓解措施 |
|-----|------|---------|
| 用户不信任自动转化 | 系统使用率低 | 人工确认机制 |
| 知识质量参差不齐 | 决策质量下降 | 质量评估+人工审核 |
| 系统复杂度高 | 维护成本高 | 渐进式实现+文档 |

---

## 附录

### A. 术语表

| 术语 | 定义 |
|-----|------|
| 记忆单元 | 系统中的最小记忆单位，记录一次具体事件 |
| 知识单元 | 从记忆中提炼的可复用规律 |
| 转化记录 | 记忆与知识之间转换的记录 |
| 置信度 | 知识/记忆的可信度评分 |
| 证据链 | 支撑某个知识的记忆序列 |
| 认知循环 | 记忆⇄知识的双向流动过程 |
| Lint | 定期健康检查，检测矛盾、过期、孤立条目 |
| Schema | 配置文件，定义系统行为 |

### B. 参考资料

- Karpathy LLM Wiki: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- 认知科学中的记忆理论
- 知识图谱构建方法论
- 置信度传播算法
