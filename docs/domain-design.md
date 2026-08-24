# Cognition 领域设计

> 基于DDD + TDD的认知记忆领域建模

---

## 1. 领域模型

### 1.1 领域划分

```
Cognition 领域
├── 记忆子域 (Memory Subdomain)
│   ├── 核心：记忆的记录、存储、检索
│   └── 能力：经验采集、语义检索、记忆管理
│
├── 知识子域 (Knowledge Subdomain)
│   ├── 核心：知识的形成、演化、应用
│   └── 能力：知识合成、版本管理、知识图谱
│
├── 转化子域 (Transformation Subdomain)
│   ├── 核心：记忆⇄知识的双向流动
│   └── 能力：模式检测、知识退化、冲突检测
│
├── 置信度子域 (Confidence Subdomain)
│   ├── 核心：可信度的动态评估
│   └── 能力：置信度计算、证据追踪、效果评估
│
└── 检索子域 (Retrieval Subdomain)
    ├── 核心：经验的智能检索与推荐
    └── 能力：语义检索、上下文感知、主动推荐
```

### 1.2 限界上下文

```
┌─────────────────────────────────────────────────────────────┐
│                     记忆上下文 (Memory Context)              │
│                                                             │
│  聚合根：Memory                                              │
│  实体：Memory                                                │
│  值对象：MemoryType, MemoryStatus, Confidence, Tags         │
│  仓储：MemoryRepository                                      │
│  领域服务：MemoryRecordingService                            │
│  领域事件：MemoryRecorded, MemoryUpdated, MemoryDeleted      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     知识上下文 (Knowledge Context)           │
│                                                             │
│  聚合根：Knowledge                                           │
│  实体：Knowledge                                             │
│  值对象：KnowledgeType, KnowledgeStatus, ConditionSet       │
│  仓储：KnowledgeRepository                                   │
│  领域服务：KnowledgeSynthesisService                         │
│  领域事件：KnowledgeCreated, KnowledgePromoted,              │
│           KnowledgeDemoted, KnowledgeUpdated                 │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     转化上下文 (Transformation Context)      │
│                                                             │
│  聚合根：Transformation                                      │
│  实体：Transformation, Pattern, Conflict                     │
│  值对象：TransformationType, TransformationTrigger           │
│  仓储：TransformationRepository                              │
│  领域服务：PatternDetectionService, ConflictDetectionService │
│  领域事件：PatternDetected, ConflictDetected,                │
│           TransformationExecuted                             │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     置信度上下文 (Confidence Context)        │
│                                                             │
│  聚合根：ConfidenceRecord                                    │
│  实体：ConfidenceRecord                                      │
│  值对象：ConfidenceScore, ConfidenceFactors                  │
│  仓储：ConfidenceRepository                                  │
│  领域服务：ConfidenceCalculationService                      │
│  领域事件：ConfidenceUpdated, ConfidenceDecayed              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     检索上下文 (Retrieval Context)           │
│                                                             │
│  聚合根：SearchSession                                       │
│  实体：SearchResult, Recommendation                          │
│  值对象：SearchQuery, SearchOptions, RelevanceScore          │
│  仓储：SearchIndexRepository                                 │
│  领域服务：SemanticSearchService, RecommendationService      │
│  领域事件：SearchExecuted, RecommendationGenerated           │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. 聚合设计

### 2.1 Memory 聚合

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Optional, List
from uuid import UUID, uuid4

class MemoryType(Enum):
    EVENT = "event"
    DECISION = "decision"
    OBSERVATION = "observation"
    REFLECTION = "reflection"

class MemoryStatus(Enum):
    ACTIVE = "active"
    PENDING_VERIFICATION = "pending_verification"
    TRANSFORMED = "transformed"
    INVALID = "invalid"

@dataclass
class Confidence:
    """置信度值对象"""
    score: float = 0.3
    
    def __post_init__(self):
        if not 0 <= self.score <= 1:
            raise ValueError("Confidence score must be between 0 and 1")
    
    def increase(self, delta: float) -> 'Confidence':
        return Confidence(min(1.0, self.score + delta))
    
    def decrease(self, delta: float) -> 'Confidence':
        return Confidence(max(0.0, self.score - delta))

@dataclass
class Tags:
    """标签值对象"""
    values: List[str] = field(default_factory=list)
    
    def add(self, tag: str) -> 'Tags':
        if tag not in self.values:
            return Tags(self.values + [tag])
        return self
    
    def remove(self, tag: str) -> 'Tags':
        return Tags([t for t in self.values if t != tag])

@dataclass
class Memory:
    """记忆聚合根"""
    id: UUID = field(default_factory=uuid4)
    type: MemoryType = MemoryType.EVENT
    content: str = ""
    source: str = ""
    timestamp: datetime = field(default_factory=datetime.now)
    context: dict = field(default_factory=dict)
    confidence: Confidence = field(default_factory=Confidence)
    tags: Tags = field(default_factory=Tags)
    status: MemoryStatus = MemoryStatus.ACTIVE
    superseded_by: Optional[UUID] = None
    created_at: datetime = field(default_factory=datetime.now)
    updated_at: datetime = field(default_factory=datetime.now)
    
    def update_confidence(self, delta: float) -> None:
        """更新置信度"""
        if delta > 0:
            self.confidence = self.confidence.increase(delta)
        else:
            self.confidence = self.confidence.decrease(abs(delta))
        self.updated_at = datetime.now()
    
    def mark_as_transformed(self, knowledge_id: UUID) -> None:
        """标记为已转化"""
        self.status = MemoryStatus.TRANSFORMED
        self.superseded_by = knowledge_id
        self.updated_at = datetime.now()
    
    def invalidate(self) -> None:
        """标记为失效"""
        self.status = MemoryStatus.INVALID
        self.updated_at = datetime.now()
    
    def can_be_promoted(self, min_confidence: float = 0.6) -> bool:
        """判断是否可以提升为知识"""
        return (
            self.status == MemoryStatus.ACTIVE and
            self.confidence.score >= min_confidence
        )
```

### 2.2 Knowledge 聚合

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Optional, List
from uuid import UUID, uuid4

class KnowledgeType(Enum):
    RULE = "rule"
    PATTERN = "pattern"
    PRINCIPLE = "principle"
    METHODOLOGY = "methodology"
    FRAMEWORK = "framework"

class KnowledgeStatus(Enum):
    HYPOTHESIS = "hypothesis"
    PENDING_VERIFICATION = "pending_verification"
    VERIFIED = "verified"
    OUTDATED = "outdated"
    INVALID = "invalid"

@dataclass
class ConditionSet:
    """条件集值对象"""
    preconditions: List[dict] = field(default_factory=list)
    postconditions: List[dict] = field(default_factory=list)
    scope: dict = field(default_factory=dict)

@dataclass
class EvidenceItem:
    """证据项值对象"""
    memory_id: UUID
    contribution: float = 0.0
    timestamp: datetime = field(default_factory=datetime.now)

@dataclass
class ConfidenceFactors:
    """置信度因子值对象"""
    evidence_count: int = 0
    evidence_quality: float = 0.0
    recency: float = 0.0
    consistency: float = 0.0

@dataclass
class Knowledge:
    """知识聚合根"""
    id: UUID = field(default_factory=uuid4)
    type: KnowledgeType = KnowledgeType.RULE
    statement: str = ""
    conditions: ConditionSet = field(default_factory=ConditionSet)
    confidence: float = 0.3
    confidence_factors: ConfidenceFactors = field(default_factory=ConfidenceFactors)
    origin_memories: List[UUID] = field(default_factory=list)
    evidence_chain: List[EvidenceItem] = field(default_factory=list)
    version: int = 1
    previous_versions: List[UUID] = field(default_factory=list)
    superseded_by: Optional[UUID] = None
    status: KnowledgeStatus = KnowledgeStatus.HYPOTHESIS
    last_validated: Optional[datetime] = None
    created_at: datetime = field(default_factory=datetime.now)
    updated_at: datetime = field(default_factory=datetime.now)
    
    def add_evidence(self, memory_id: UUID, contribution: float = 0.5) -> None:
        """添加证据"""
        evidence = EvidenceItem(memory_id=memory_id, contribution=contribution)
        self.evidence_chain.append(evidence)
        self.confidence_factors.evidence_count = len(self.evidence_chain)
        self.updated_at = datetime.now()
    
    def update_confidence(self, new_confidence: float) -> None:
        """更新置信度"""
        self.confidence = max(0.0, min(1.0, new_confidence))
        self.updated_at = datetime.now()
    
    def promote(self) -> None:
        """提升为已验证"""
        self.status = KnowledgeStatus.VERIFIED
        self.last_validated = datetime.now()
        self.updated_at = datetime.now()
    
    def demote(self, reason: str) -> None:
        """降级为过时"""
        self.status = KnowledgeStatus.OUTDATED
        self.updated_at = datetime.now()
    
    def create_new_version(self) -> 'Knowledge':
        """创建新版本"""
        new_version = Knowledge(
            id=uuid4(),
            type=self.type,
            statement=self.statement,
            conditions=self.conditions,
            origin_memories=self.origin_memories.copy(),
            version=self.version + 1,
            previous_versions=self.previous_versions + [self.id]
        )
        self.superseded_by = new_version.id
        self.updated_at = datetime.now()
        return new_version
```

### 2.3 Transformation 聚合

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
from typing import Optional, List
from uuid import UUID, uuid4

class TransformationType(Enum):
    MEMORY_TO_KNOWLEDGE = "memory_to_knowledge"
    KNOWLEDGE_TO_MEMORY = "knowledge_to_memory"
    KNOWLEDGE_UPGRADE = "knowledge_upgrade"
    KNOWLEDGE_MERGE = "knowledge_merge"
    KNOWLEDGE_SPLIT = "knowledge_split"

class TransformationTrigger(Enum):
    AUTO_DETECTION = "auto_detection"
    MANUAL_MARK = "manual_mark"
    SYSTEM_MAINTENANCE = "system_maintenance"

class PatternStatus(Enum):
    DETECTED = "detected"
    CONFIRMED = "confirmed"
    REJECTED = "rejected"
    PROMOTED = "promoted"

@dataclass
class Pattern:
    """模式实体"""
    id: UUID = field(default_factory=uuid4)
    description: str = ""
    memory_ids: List[UUID] = field(default_factory=list)
    consistency: float = 0.0
    frequency: int = 0
    status: PatternStatus = PatternStatus.DETECTED
    created_at: datetime = field(default_factory=datetime.now)
    
    def confirm(self) -> None:
        """确认模式"""
        self.status = PatternStatus.CONFIRMED
    
    def reject(self) -> None:
        """拒绝模式"""
        self.status = PatternStatus.REJECTED
    
    def promote(self) -> None:
        """提升为知识"""
        self.status = PatternStatus.PROMOTED

class ConflictType(Enum):
    DIRECT_CONTRADICTION = "direct_contradiction"
    CONDITIONAL_CONFLICT = "conditional_conflict"
    TEMPORAL_CONFLICT = "temporal_conflict"
    SOURCE_CONFLICT = "source_conflict"

class ConflictStatus(Enum):
    DETECTED = "detected"
    RESOLVED = "resolved"
    ESCALATED = "escalated"

@dataclass
class Conflict:
    """冲突实体"""
    id: UUID = field(default_factory=uuid4)
    type: ConflictType = ConflictType.DIRECT_CONTRADICTION
    knowledge_ids: List[UUID] = field(default_factory=list)
    description: str = ""
    status: ConflictStatus = ConflictStatus.DETECTED
    resolution: Optional[str] = None
    created_at: datetime = field(default_factory=datetime.now)
    resolved_at: Optional[datetime] = None
    
    def resolve(self, resolution: str) -> None:
        """解决冲突"""
        self.status = ConflictStatus.RESOLVED
        self.resolution = resolution
        self.resolved_at = datetime.now()
    
    def escalate(self) -> None:
        """升级冲突"""
        self.status = ConflictStatus.ESCALATED

@dataclass
class Transformation:
    """转化聚合根"""
    id: UUID = field(default_factory=uuid4)
    type: TransformationType = TransformationType.MEMORY_TO_KNOWLEDGE
    source_ids: List[UUID] = field(default_factory=list)
    target_id: Optional[UUID] = None
    trigger: TransformationTrigger = TransformationTrigger.AUTO_DETECTION
    reason: str = ""
    confidence_delta: float = 0.0
    timestamp: datetime = field(default_factory=datetime.now)
    agent_id: Optional[str] = None
```

---

## 3. 领域事件

### 3.1 事件定义

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import Optional, List
from uuid import UUID, uuid4

@dataclass
class DomainEvent:
    """领域事件基类"""
    id: UUID = field(default_factory=uuid4)
    timestamp: datetime = field(default_factory=datetime.now)
    aggregate_id: UUID = field(default_factory=uuid4)
    metadata: dict = field(default_factory=dict)

# 记忆事件
@dataclass
class MemoryRecorded(DomainEvent):
    memory_type: str = ""
    content: str = ""
    source: str = ""

@dataclass
class MemoryUpdated(DomainEvent):
    changes: dict = field(default_factory=dict)

@dataclass
class MemoryDeleted(DomainEvent):
    pass

# 知识事件
@dataclass
class KnowledgeCreated(DomainEvent):
    knowledge_type: str = ""
    statement: str = ""

@dataclass
class KnowledgePromoted(DomainEvent):
    from_status: str = ""
    to_status: str = ""

@dataclass
class KnowledgeDemoted(DomainEvent):
    from_status: str = ""
    to_status: str = ""
    reason: str = ""

# 转化事件
@dataclass
class PatternDetected(DomainEvent):
    pattern_description: str = ""
    memory_count: int = 0
    consistency: float = 0.0

@dataclass
class ConflictDetected(DomainEvent):
    conflict_type: str = ""
    knowledge_ids: List[UUID] = field(default_factory=list)

@dataclass
class TransformationExecuted(DomainEvent):
    transformation_type: str = ""
    source_count: int = 0

# 置信度事件
@dataclass
class ConfidenceUpdated(DomainEvent):
    old_score: float = 0.0
    new_score: float = 0.0
    reason: str = ""

@dataclass
class ConfidenceDecayed(DomainEvent):
    decay_rate: float = 0.0
    days_elapsed: int = 0
```

### 3.2 事件处理器

```python
from typing import Protocol

class EventHandler(Protocol):
    """事件处理器协议"""
    def handle(self, event: DomainEvent) -> None: ...

class MemoryEventHandler:
    """记忆事件处理器"""
    
    def __init__(self, memory_repository, search_index):
        self.memory_repository = memory_repository
        self.search_index = search_index
    
    def handle(self, event: DomainEvent) -> None:
        if isinstance(event, MemoryRecorded):
            self._on_memory_recorded(event)
        elif isinstance(event, MemoryUpdated):
            self._on_memory_updated(event)
        elif isinstance(event, MemoryDeleted):
            self._on_memory_deleted(event)
    
    def _on_memory_recorded(self, event: MemoryRecorded) -> None:
        # 更新搜索索引
        self.search_index.add(event.aggregate_id, event.content)
    
    def _on_memory_updated(self, event: MemoryUpdated) -> None:
        # 更新搜索索引
        memory = self.memory_repository.find_by_id(event.aggregate_id)
        if memory:
            self.search_index.update(event.aggregate_id, memory.content)
    
    def _on_memory_deleted(self, event: MemoryDeleted) -> None:
        # 从搜索索引删除
        self.search_index.remove(event.aggregate_id)
```

---

## 4. 仓储设计

### 4.1 仓储接口

```python
from typing import Protocol, List, Optional
from uuid import UUID

class MemoryRepository(Protocol):
    """记忆仓储接口"""
    
    def save(self, memory: Memory) -> None:
        """保存记忆"""
        ...
    
    def find_by_id(self, id: UUID) -> Optional[Memory]:
        """根据ID查找记忆"""
        ...
    
    def find_by_criteria(self, criteria: dict) -> List[Memory]:
        """根据条件查找记忆"""
        ...
    
    def search(self, query: str, limit: int = 10) -> List[Memory]:
        """语义搜索"""
        ...
    
    def delete(self, id: UUID) -> None:
        """删除记忆"""
        ...
    
    def count(self) -> int:
        """统计数量"""
        ...

class KnowledgeRepository(Protocol):
    """知识仓储接口"""
    
    def save(self, knowledge: Knowledge) -> None:
        """保存知识"""
        ...
    
    def find_by_id(self, id: UUID) -> Optional[Knowledge]:
        """根据ID查找知识"""
        ...
    
    def find_by_criteria(self, criteria: dict) -> List[Knowledge]:
        """根据条件查找知识"""
        ...
    
    def find_by_status(self, status: KnowledgeStatus) -> List[Knowledge]:
        """根据状态查找知识"""
        ...
    
    def get_version_history(self, id: UUID) -> List[Knowledge]:
        """获取版本历史"""
        ...
    
    def delete(self, id: UUID) -> None:
        """删除知识"""
        ...

class TransformationRepository(Protocol):
    """转化仓储接口"""
    
    def save(self, transformation: Transformation) -> None:
        """保存转化记录"""
        ...
    
    def find_by_id(self, id: UUID) -> Optional[Transformation]:
        """根据ID查找转化记录"""
        ...
    
    def find_patterns(self, criteria: dict) -> List[Pattern]:
        """查找模式"""
        ...
    
    def find_conflicts(self, criteria: dict) -> List[Conflict]:
        """查找冲突"""
        ...
```

### 4.2 仓储实现

```python
import sqlite3
from typing import List, Optional
from uuid import UUID
import json

class SQLiteMemoryRepository:
    """SQLite记忆仓储实现"""
    
    def __init__(self, db_path: str = "cognition.db"):
        self.db_path = db_path
        self._init_db()
    
    def _init_db(self):
        """初始化数据库"""
        with sqlite3.connect(self.db_path) as conn:
            conn.execute("""
                CREATE TABLE IF NOT EXISTS memories (
                    id TEXT PRIMARY KEY,
                    type TEXT NOT NULL,
                    content TEXT NOT NULL,
                    source TEXT NOT NULL,
                    timestamp TEXT NOT NULL,
                    context TEXT,
                    confidence REAL DEFAULT 0.3,
                    tags TEXT,
                    status TEXT DEFAULT 'active',
                    superseded_by TEXT,
                    created_at TEXT NOT NULL,
                    updated_at TEXT NOT NULL
                )
            """)
    
    def save(self, memory: Memory) -> None:
        """保存记忆"""
        with sqlite3.connect(self.db_path) as conn:
            conn.execute("""
                INSERT OR REPLACE INTO memories 
                (id, type, content, source, timestamp, context, confidence, 
                 tags, status, superseded_by, created_at, updated_at)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, (
                str(memory.id),
                memory.type.value,
                memory.content,
                memory.source,
                memory.timestamp.isoformat(),
                json.dumps(memory.context),
                memory.confidence.score,
                json.dumps(memory.tags.values),
                memory.status.value,
                str(memory.superseded_by) if memory.superseded_by else None,
                memory.created_at.isoformat(),
                memory.updated_at.isoformat()
            ))
    
    def find_by_id(self, id: UUID) -> Optional[Memory]:
        """根据ID查找记忆"""
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.execute(
                "SELECT * FROM memories WHERE id = ?", (str(id),)
            )
            row = cursor.fetchone()
            if row:
                return self._row_to_memory(row)
            return None
    
    def find_by_criteria(self, criteria: dict) -> List[Memory]:
        """根据条件查找记忆"""
        query = "SELECT * FROM memories WHERE 1=1"
        params = []
        
        if 'type' in criteria:
            query += " AND type = ?"
            params.append(criteria['type'])
        
        if 'status' in criteria:
            query += " AND status = ?"
            params.append(criteria['status'])
        
        if 'tags' in criteria:
            for tag in criteria['tags']:
                query += " AND tags LIKE ?"
                params.append(f'%"{tag}"%')
        
        with sqlite3.connect(self.db_path) as conn:
            cursor = conn.execute(query, params)
            return [self._row_to_memory(row) for row in cursor.fetchall()]
    
    def _row_to_memory(self, row) -> Memory:
        """将数据库行转换为Memory对象"""
        return Memory(
            id=UUID(row[0]),
            type=MemoryType(row[1]),
            content=row[2],
            source=row[3],
            timestamp=datetime.fromisoformat(row[4]),
            context=json.loads(row[5]) if row[5] else {},
            confidence=Confidence(score=row[6]),
            tags=Tags(values=json.loads(row[7]) if row[7] else []),
            status=MemoryStatus(row[8]),
            superseded_by=UUID(row[9]) if row[9] else None,
            created_at=datetime.fromisoformat(row[10]),
            updated_at=datetime.fromisoformat(row[11])
        )
```

---

## 5. 领域服务

### 5.1 MemoryRecordingService

```python
from typing import List, Optional
from uuid import UUID

class MemoryRecordingService:
    """记忆记录领域服务"""
    
    def __init__(
        self,
        memory_repository: MemoryRepository,
        event_bus: EventBus
    ):
        self.memory_repository = memory_repository
        self.event_bus = event_bus
    
    def record_memory(
        self,
        type: MemoryType,
        content: str,
        source: str,
        tags: List[str] = None,
        context: dict = None
    ) -> Memory:
        """记录记忆"""
        # 创建记忆
        memory = Memory(
            type=type,
            content=content,
            source=source,
            tags=Tags(values=tags or []),
            context=context or {}
        )
        
        # 保存到仓储
        self.memory_repository.save(memory)
        
        # 发布领域事件
        event = MemoryRecorded(
            aggregate_id=memory.id,
            memory_type=type.value,
            content=content,
            source=source
        )
        self.event_bus.publish(event)
        
        return memory
    
    def update_memory_confidence(
        self,
        memory_id: UUID,
        delta: float,
        reason: str
    ) -> Memory:
        """更新记忆置信度"""
        memory = self.memory_repository.find_by_id(memory_id)
        if not memory:
            raise ValueError(f"Memory not found: {memory_id}")
        
        old_score = memory.confidence.score
        memory.update_confidence(delta)
        self.memory_repository.save(memory)
        
        # 发布领域事件
        event = ConfidenceUpdated(
            aggregate_id=memory_id,
            old_score=old_score,
            new_score=memory.confidence.score,
            reason=reason
        )
        self.event_bus.publish(event)
        
        return memory
```

### 5.2 PatternDetectionService

```python
from typing import List
from uuid import UUID
import numpy as np

class PatternDetectionService:
    """模式检测领域服务"""
    
    def __init__(
        self,
        memory_repository: MemoryRepository,
        transformation_repository: TransformationRepository,
        event_bus: EventBus
    ):
        self.memory_repository = memory_repository
        self.transformation_repository = transformation_repository
        self.event_bus = event_bus
    
    def detect_patterns(
        self,
        time_range: Optional[tuple] = None,
        min_cluster_size: int = 3,
        min_consistency: float = 0.8
    ) -> List[Pattern]:
        """检测模式"""
        # 获取记忆
        criteria = {}
        if time_range:
            criteria['time_range'] = time_range
        
        memories = self.memory_repository.find_by_criteria(criteria)
        
        if len(memories) < min_cluster_size:
            return []
        
        # 语义聚类
        clusters = self._semantic_cluster(memories, threshold=0.7)
        
        patterns = []
        for cluster in clusters:
            if len(cluster) >= min_cluster_size:
                # 计算一致性
                consistency = self._calculate_consistency(cluster)
                
                if consistency >= min_consistency:
                    # 提取模式
                    pattern = Pattern(
                        description=self._extract_pattern_description(cluster),
                        memory_ids=[m.id for m in cluster],
                        consistency=consistency,
                        frequency=len(cluster)
                    )
                    
                    # 保存模式
                    self.transformation_repository.save_pattern(pattern)
                    
                    # 发布领域事件
                    event = PatternDetected(
                        aggregate_id=pattern.id,
                        pattern_description=pattern.description,
                        memory_count=len(cluster),
                        consistency=consistency
                    )
                    self.event_bus.publish(event)
                    
                    patterns.append(pattern)
        
        return patterns
    
    def _semantic_cluster(self, memories: List[Memory], threshold: float) -> List[List[Memory]]:
        """语义聚类"""
        # 使用简单的相似度计算（实际应用中可以使用向量相似度）
        clusters = []
        used = set()
        
        for i, m1 in enumerate(memories):
            if i in used:
                continue
            
            cluster = [m1]
            used.add(i)
            
            for j, m2 in enumerate(memories):
                if j in used:
                    continue
                
                similarity = self._calculate_similarity(m1.content, m2.content)
                if similarity >= threshold:
                    cluster.append(m2)
                    used.add(j)
            
            clusters.append(cluster)
        
        return clusters
    
    def _calculate_similarity(self, text1: str, text2: str) -> float:
        """计算文本相似度"""
        # 简单的Jaccard相似度（实际应用中应该使用语义相似度）
        words1 = set(text1.split())
        words2 = set(text2.split())
        
        intersection = words1 & words2
        union = words1 | words2
        
        return len(intersection) / len(union) if union else 0.0
    
    def _calculate_consistency(self, cluster: List[Memory]) -> float:
        """计算一致性"""
        if len(cluster) <= 1:
            return 1.0
        
        # 统计类型分布
        type_counts = {}
        for memory in cluster:
            type_counts[memory.type] = type_counts.get(memory.type, 0) + 1
        
        # 一致性 = 最频繁类型的比例
        max_count = max(type_counts.values())
        return max_count / len(cluster)
    
    def _extract_pattern_description(self, cluster: List[Memory]) -> str:
        """提取模式描述"""
        # 简单实现：取最频繁的内容关键词
        contents = [m.content for m in cluster]
        return f"Pattern from {len(cluster)} memories: {contents[0][:100]}..."
```

### 5.3 ConfidenceCalculationService

```python
import math
from datetime import datetime, timedelta

class ConfidenceCalculationService:
    """置信度计算领域服务"""
    
    def __init__(
        self,
        confidence_repository: ConfidenceRepository,
        event_bus: EventBus
    ):
        self.confidence_repository = confidence_repository
        self.event_bus = event_bus
    
    def calculate(
        self,
        evidence_count: int,
        time_elapsed_days: float,
        consistency_ratio: float,
        success_rate: float
    ) -> float:
        """计算置信度"""
        base_confidence = 0.3
        
        # 证据因子：对数增长，上限2.0
        evidence_factor = min(
            math.log(evidence_count + 1) / math.log(10),
            2.0
        )
        
        # 时间因子：指数衰减
        decay_rate = 0.01
        time_factor = math.exp(-decay_rate * time_elapsed_days)
        
        # 一致性因子
        consistency_factor = 0.5 + 0.5 * consistency_ratio
        
        # 效果因子
        effect_factor = 0.5 + 0.5 * success_rate
        
        # 综合计算
        confidence = (
            base_confidence *
            evidence_factor *
            time_factor *
            consistency_factor *
            effect_factor
        )
        
        # 限制在0-1范围
        return max(0.0, min(1.0, confidence))
    
    def update_confidence(
        self,
        target_id: UUID,
        target_type: str,
        delta: float,
        reason: str
    ) -> None:
        """更新置信度"""
        # 获取当前置信度
        record = self.confidence_repository.find_by_target(target_id, target_type)
        old_score = record.score if record else 0.3
        
        # 计算新置信度
        new_score = max(0.0, min(1.0, old_score + delta))
        
        # 更新或创建记录
        if record:
            record.score = new_score
            record.updated_at = datetime.now()
        else:
            record = ConfidenceRecord(
                target_id=target_id,
                target_type=target_type,
                score=new_score
            )
        
        self.confidence_repository.save(record)
        
        # 发布领域事件
        event = ConfidenceUpdated(
            aggregate_id=target_id,
            old_score=old_score,
            new_score=new_score,
            reason=reason
        )
        self.event_bus.publish(event)
    
    def batch_decay(
        self,
        decay_rate: float = 0.1,
        max_age_days: int = 90
    ) -> DecayResult:
        """批量衰减"""
        # 获取所有需要衰减的记录
        records = self.confidence_repository.find_stale(max_age_days)
        
        decayed_count = 0
        for record in records:
            # 计算衰减
            days_old = (datetime.now() - record.updated_at).days
            if days_old > max_age_days:
                old_score = record.score
                new_score = old_score * (1 - decay_rate)
                
                # 更新记录
                record.score = max(0.0, new_score)
                record.updated_at = datetime.now()
                self.confidence_repository.save(record)
                
                # 发布领域事件
                event = ConfidenceDecayed(
                    aggregate_id=record.target_id,
                    decay_rate=decay_rate,
                    days_elapsed=days_old
                )
                self.event_bus.publish(event)
                
                decayed_count += 1
        
        return DecayResult(
            total_checked=len(records),
            decayed_count=decayed_count
        )
```

---

## 6. TDD测试设计

### 6.1 单元测试

```python
import pytest
from uuid import uuid4

class TestMemory:
    """Memory聚合测试"""
    
    def test_create_memory(self):
        """测试创建记忆"""
        memory = Memory(
            type=MemoryType.DECISION,
            content="选择了React而不是Vue",
            source="agent-conversation"
        )
        
        assert memory.type == MemoryType.DECISION
        assert memory.content == "选择了React而不是Vue"
        assert memory.source == "agent-conversation"
        assert memory.confidence.score == 0.3
        assert memory.status == MemoryStatus.ACTIVE
    
    def test_update_confidence(self):
        """测试更新置信度"""
        memory = Memory()
        initial_score = memory.confidence.score
        
        memory.update_confidence(0.2)
        
        assert memory.confidence.score == initial_score + 0.2
    
    def test_confidence_bounds(self):
        """测试置信度边界"""
        memory = Memory()
        
        # 测试上限
        memory.update_confidence(1.0)
        assert memory.confidence.score == 1.0
        
        # 测试下限
        memory.update_confidence(-1.0)
        assert memory.confidence.score == 0.0
    
    def test_mark_as_transformed(self):
        """测试标记为已转化"""
        memory = Memory()
        knowledge_id = uuid4()
        
        memory.mark_as_transformed(knowledge_id)
        
        assert memory.status == MemoryStatus.TRANSFORMED
        assert memory.superseded_by == knowledge_id
    
    def test_can_be_promoted(self):
        """测试是否可以提升"""
        memory = Memory()
        
        # 初始状态不能提升
        assert not memory.can_be_promoted()
        
        # 提高置信度后可以提升
        memory.update_confidence(0.4)
        assert memory.can_be_promoted()

class TestKnowledge:
    """Knowledge聚合测试"""
    
    def test_create_knowledge(self):
        """测试创建知识"""
        knowledge = Knowledge(
            type=KnowledgeType.RULE,
            statement="用户偏好正式语气"
        )
        
        assert knowledge.type == KnowledgeType.RULE
        assert knowledge.statement == "用户偏好正式语气"
        assert knowledge.version == 1
        assert knowledge.status == KnowledgeStatus.HYPOTHESIS
    
    def test_add_evidence(self):
        """测试添加证据"""
        knowledge = Knowledge()
        memory_id = uuid4()
        
        knowledge.add_evidence(memory_id, contribution=0.8)
        
        assert len(knowledge.evidence_chain) == 1
        assert knowledge.confidence_factors.evidence_count == 1
    
    def test_promote(self):
        """测试提升"""
        knowledge = Knowledge()
        
        knowledge.promote()
        
        assert knowledge.status == KnowledgeStatus.VERIFIED
        assert knowledge.last_validated is not None
    
    def test_demote(self):
        """测试降级"""
        knowledge = Knowledge()
        knowledge.promote()
        
        knowledge.demote("过时了")
        
        assert knowledge.status == KnowledgeStatus.OUTDATED
    
    def test_create_new_version(self):
        """测试创建新版本"""
        knowledge = Knowledge(
            statement="旧版本"
        )
        old_id = knowledge.id
        
        new_version = knowledge.create_new_version()
        
        assert new_version.version == 2
        assert old_id in new_version.previous_versions
        assert knowledge.superseded_by == new_version.id

class TestConfidenceCalculationService:
    """置信度计算服务测试"""
    
    def test_calculate_confidence(self):
        """测试置信度计算"""
        service = ConfidenceCalculationService(
            confidence_repository=MockConfidenceRepository(),
            event_bus=MockEventBus()
        )
        
        confidence = service.calculate(
            evidence_count=5,
            time_elapsed_days=10,
            consistency_ratio=0.9,
            success_rate=0.8
        )
        
        assert 0 <= confidence <= 1
        assert confidence > 0.3  # 应该高于基础值
    
    def test_time_decay(self):
        """测试时间衰减"""
        service = ConfidenceCalculationService(
            confidence_repository=MockConfidenceRepository(),
            event_bus=MockEventBus()
        )
        
        # 新鲜的证据
        confidence_new = service.calculate(
            evidence_count=5,
            time_elapsed_days=1,
            consistency_ratio=0.9,
            success_rate=0.8
        )
        
        # 陈旧的证据
        confidence_old = service.calculate(
            evidence_count=5,
            time_elapsed_days=90,
            consistency_ratio=0.9,
            success_rate=0.8
        )
        
        assert confidence_new > confidence_old
```

### 6.2 集成测试

```python
import pytest
from datetime import datetime, timedelta

class TestMemoryRecordingIntegration:
    """记忆记录集成测试"""
    
    @pytest.fixture
    def setup(self):
        """设置测试环境"""
        # 使用内存数据库
        repository = SQLiteMemoryRepository(":memory:")
        event_bus = InMemoryEventBus()
        
        service = MemoryRecordingService(
            memory_repository=repository,
            event_bus=event_bus
        )
        
        return service, repository, event_bus
    
    def test_record_and_retrieve_memory(self, setup):
        """测试记录和检索记忆"""
        service, repository, event_bus = setup
        
        # 记录记忆
        memory = service.record_memory(
            type=MemoryType.DECISION,
            content="选择了React",
            source="test",
            tags=["technology"]
        )
        
        # 检索记忆
        retrieved = repository.find_by_id(memory.id)
        
        assert retrieved is not None
        assert retrieved.content == "选择了React"
        
        # 检查事件是否发布
        events = event_bus.get_events(MemoryRecorded)
        assert len(events) == 1
        assert events[0].aggregate_id == memory.id

class TestPatternDetectionIntegration:
    """模式检测集成测试"""
    
    @pytest.fixture
    def setup(self):
        """设置测试环境"""
        memory_repo = SQLiteMemoryRepository(":memory:")
        transformation_repo = SQLiteTransformationRepository(":memory:")
        event_bus = InMemoryEventBus()
        
        service = PatternDetectionService(
            memory_repository=memory_repo,
            transformation_repository=transformation_repo,
            event_bus=event_bus
        )
        
        return service, memory_repo, transformation_repo, event_bus
    
    def test_detect_patterns(self, setup):
        """测试检测模式"""
        service, memory_repo, transformation_repo, event_bus = setup
        
        # 创建相似的记忆
        for i in range(5):
            memory = Memory(
                type=MemoryType.DECISION,
                content="选择了React而不是Vue，因为团队更熟悉React",
                source=f"conversation-{i}"
            )
            memory_repo.save(memory)
        
        # 检测模式
        patterns = service.detect_patterns(
            min_cluster_size=3,
            min_consistency=0.8
        )
        
        assert len(patterns) > 0
        
        # 检查事件是否发布
        events = event_bus.get_events(PatternDetected)
        assert len(events) > 0
```

### 6.3 端到端测试

```python
import pytest

class TestCognitionEndToEnd:
    """端到端测试"""
    
    @pytest.fixture
    def cognition(self):
        """设置Cognition实例"""
        return Cognition(storage="sqlite::memory:")
    
    def test_record_search_recommend(self, cognition):
        """测试记录-搜索-推荐流程"""
        # 记录多个记忆
        for i in range(10):
            cognition.memory.record(
                type="decision",
                content=f"决策{i}: 选择了React，因为团队熟悉",
                source=f"conversation-{i}",
                tags=["technology", "frontend"]
            )
        
        # 搜索相关记忆
        results = cognition.search("前端技术选型")
        assert len(results) > 0
        
        # 获取推荐
        recommendations = cognition.recommend(
            task_type="project_planning",
            context={"domain": "frontend"}
        )
        assert len(recommendations) > 0
    
    def test_knowledge_lifecycle(self, cognition):
        """测试知识生命周期"""
        # 记录多个相似记忆
        for i in range(5):
            cognition.memory.record(
                type="decision",
                content="用户偏好正式语气",
                source=f"email-{i}"
            )
        
        # 检测模式
        patterns = cognition.transformations.detect_patterns()
        assert len(patterns) > 0
        
        # 合成知识
        knowledge = cognition.knowledge.create(
            type="rule",
            statement="用户偏好正式语气",
            origin_memories=[p.memory_ids[0] for p in patterns]
        )
        
        # 应用反馈
        cognition.knowledge.apply_feedback(knowledge.id, success=True)
        
        # 验证知识状态
        updated_knowledge = cognition.knowledge.get(knowledge.id)
        assert updated_knowledge.status == "verified"
```

---

## 7. 项目结构

```
cognition/
├── src/
│   └── cognition/
│       ├── domain/                     # 领域层
│       │   ├── memory/                 # 记忆子域
│       │   │   ├── __init__.py
│       │   │   ├── entities.py         # 实体
│       │   │   ├── value_objects.py    # 值对象
│       │   │   ├── events.py           # 领域事件
│       │   │   └── services.py         # 领域服务
│       │   │
│       │   ├── knowledge/              # 知识子域
│       │   │   ├── __init__.py
│       │   │   ├── entities.py
│       │   │   ├── value_objects.py
│       │   │   ├── events.py
│       │   │   └── services.py
│       │   │
│       │   ├── transformation/         # 转化子域
│       │   │   ├── __init__.py
│       │   │   ├── entities.py
│       │   │   ├── value_objects.py
│       │   │   ├── events.py
│       │   │   └── services.py
│       │   │
│       │   ├── confidence/             # 置信度子域
│       │   │   ├── __init__.py
│       │   │   ├── entities.py
│       │   │   ├── value_objects.py
│       │   │   ├── events.py
│       │   │   └── services.py
│       │   │
│       │   └── retrieval/              # 检索子域
│       │       ├── __init__.py
│       │       ├── entities.py
│       │       ├── value_objects.py
│       │       ├── events.py
│       │       └── services.py
│       │
│       ├── application/                # 应用层
│       │   ├── __init__.py
│       │   ├── services/               # 应用服务
│       │   │   ├── memory_service.py
│       │   │   ├── knowledge_service.py
│       │   │   └── transformation_service.py
│       │   └── dto/                    # 数据传输对象
│       │       ├── memory_dto.py
│       │       └── knowledge_dto.py
│       │
│       ├── infrastructure/             # 基础设施层
│       │   ├── __init__.py
│       │   ├── persistence/            # 持久化
│       │   │   ├── repositories/       # 仓储实现
│       │   │   │   ├── memory_repository.py
│       │   │   │   └── knowledge_repository.py
│       │   │   └── models/             # 数据模型
│       │   │       ├── memory_model.py
│       │   │       └── knowledge_model.py
│       │   │
│       │   ├── messaging/              # 消息
│       │   │   ├── event_bus.py
│       │   │   └── event_handlers.py
│       │   │
│       │   └── search/                 # 搜索
│       │       ├── search_index.py
│       │       └── vector_store.py
│       │
│       └── interfaces/                 # 接口层
│           ├── __init__.py
│           ├── api/                    # REST API
│           │   ├── __init__.py
│           │   ├── memory_controller.py
│           │   └── knowledge_controller.py
│           │
│           ├── cli/                    # CLI
│           │   ├── __init__.py
│           │   └── commands.py
│           │
│           └── sdk/                    # SDK
│               ├── __init__.py
│               └── client.py
│
├── tests/                              # 测试
│   ├── unit/                           # 单元测试
│   │   ├── domain/
│   │   │   ├── test_memory.py
│   │   │   ├── test_knowledge.py
│   │   │   └── test_confidence.py
│   │   └── application/
│   │       └── test_memory_service.py
│   │
│   ├── integration/                    # 集成测试
│   │   ├── persistence/
│   │   │   └── test_memory_repository.py
│   │   └── services/
│   │       └── test_pattern_detection.py
│   │
│   └── e2e/                            # 端到端测试
│       └── test_cognition.py
│
├── docs/                               # 文档
│   ├── architecture.md
│   ├── product-architecture.md
│   └── COGNITION.md
│
├── pyproject.toml                      # 项目配置
├── README.md
└── LICENSE
```

---

## 附录

### A. DDD核心概念

| 概念 | 说明 | 在Cognition中的应用 |
|-----|------|---------------------|
| 聚合 | 一组相关对象的边界 | Memory, Knowledge, Transformation |
| 实体 | 有唯一标识的对象 | Memory, Knowledge, Pattern |
| 值对象 | 无唯一标识的对象 | Confidence, Tags, ConditionSet |
| 领域事件 | 领域中发生的事件 | MemoryRecorded, KnowledgePromoted |
| 领域服务 | 不属于任何实体的业务逻辑 | PatternDetectionService |
| 仓储 | 持久化和查询聚合 | MemoryRepository |
| 工厂 | 创建复杂对象 | MemoryFactory |

### B. TDD原则

| 原则 | 说明 |
|-----|------|
| 红-绿-重构 | 先写失败测试，再写实现，最后重构 |
| 测试即文档 | 测试描述了系统的行为 |
| 快速反馈 | 测试应该快速运行 |
| 覆盖率 | 关键业务逻辑必须有测试 |
