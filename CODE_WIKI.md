# ODLM 项目 Code Wiki

## 1. 项目概述

### 1.1 项目简介

ODLM（Ontology-Driven Large-scale Model）是一个基于本体论构建的语义数据治理系统。该项目旨在系统化定义数据源、数据集、加工任务、指标、血缘关系与权限策略等核心要素，构建可机读、可推理的数据本体地图。

**核心技术栈：**
- **Python 3.12+**：主要开发语言
- **Neo4j**：图数据库，存储本体结构与语义关系
- **MySQL**：关系型数据库，存储业务数据
- **Milvus**：向量数据库，支持语义检索
- **LangChain/LangGraph**：AI Agent 框架

**命名空间：**
- 本体 IRI：`http://asiainfo.com/odlm`
- 基础 IRI：`http://asiainfo.com/odlm#`

### 1.2 项目目录结构

```
/workspace/
├── code/                          # 代码目录
│   ├── config/                    # 配置目录
│   │   └── config.development.example.yaml
│   ├── core/                     # 核心模块
│   │   ├── databases/            # 数据库服务层
│   │   │   ├── neo4j/            # Neo4j 服务
│   │   │   │   ├── neo4j_service.py
│   │   │   │   └── example_usage.py
│   │   │   ├── mysql/            # MySQL 服务
│   │   │   │   ├── mysql_service.py
│   │   │   │   └── example_usage.py
│   │   │   ├── milvus/           # Milvus 服务
│   │   │   │   └── milvus.py
│   │   │   └── service_factory.py
│   │   └── ontology.py            # 本体服务
│   ├── tools.py                   # Agent 工具定义
│   ├── auto_agent.py              # Agent 实现
│   ├── example.py                 # 示例数据导入
│   ├── graph_init.py              # Neo4j 初始化
│   ├── mysql_init.py              # MySQL 初始化
│   └── milvus_init.py             # Milvus 初始化
├── odlm.ttl                       # ODLM 本体定义
├── example.ttl                    # 示例实例
├── ODLM_Vocabulary.md             # 词汇表文档
└── ODLM_BestPractice.md           # 最佳实践文档
```

---

## 2. 系统架构

### 2.1 三库融合架构

ODLM 采用 Neo4j + MySQL + Milvus 三库融合架构：

```
┌─────────────────────────────────────────────────────────────┐
│                    ODLM 系统架构                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐    │
│  │   Neo4j     │     │   MySQL     │     │   Milvus    │    │
│  │ (图数据库)   │     │ (关系型数据库)│     │ (向量数据库) │    │
│  └──────┬──────┘     └──────┬──────┘     └──────┬──────┘    │
│         │                   │                   │            │
│         │    ┌──────────────┼──────────────┐    │            │
│         │    │              │              │    │            │
│         ▼    ▼              ▼              ▼    ▼            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              本体层 (Ontology Layer)                  │    │
│  │  • 类定义 (Class)    • 属性 (Property)               │    │
│  │  • 概念 (Concept)    • 实例 (Instance)               │    │
│  └─────────────────────────────────────────────────────┘    │
│                           │                                   │
│         ┌─────────────────┼─────────────────┐                │
│         ▼                 ▼                 ▼                │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐         │
│  │ 血缘关系    │   │ 业务数据    │   │ 语义检索    │         │
│  │ (Lineage)  │   │ (Data)     │   │ (Search)   │         │
│  └─────────────┘   └─────────────┘   └─────────────┘         │
│                           │                                   │
│                           ▼                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Agent 智能层 (Agent Layer)               │    │
│  │  • 任务理解    • 血缘分析    • 自然语言查询            │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 核心职责边界

| 数据库 | 职责 | 存储内容 |
|--------|------|----------|
| **Neo4j** | 图谱存储与推理 | 本体结构（类、属性、关系）、语义连接、实例节点 |
| **MySQL** | 业务数据落地 | 真实业务数据、表结构、查询结果 |
| **Milvus** | 语义向量检索 | 实例向量、相似度匹配、模糊查询 |

---

## 3. 核心模块详解

### 3.1 数据库服务层 (`core/databases/`)

#### 3.1.1 Neo4j 服务 (`core/databases/neo4j/neo4j_service.py`)

**类名：** `Neo4jService`

**功能描述：** Neo4j 图数据库异步服务封装，提供完整的 Cypher 查询能力。

**主要方法：**

| 方法 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| `__init__` | `uri`, `user`, `password`, `database` | - | 初始化连接，配置连接池 |
| `run_query` | `query`, `parameters` | `List[Dict]` | 执行 Cypher 查询，返回所有记录 |
| `run_query_single` | `query`, `parameters` | `Optional[Dict]` | 执行查询，返回单条记录 |
| `run_query_value` | `query`, `parameters`, `key` | `Any` | 执行查询，返回单个值 |
| `execute_write` | `query`, `parameters` | `Dict` | 执行写操作（CREATE/UPDATE/DELETE） |
| `create_node` | `label`, `properties` | `Dict` | 创建节点 |
| `create_relationship` | `from_node`, `to_node`, `type` | `Dict` | 创建关系 |
| `find_nodes` | `label`, `properties`, `limit` | `List[Dict]` | 按条件查找节点 |
| `find_paths` | `start`, `end`, `pattern`, `max_depth` | `List[Dict]` | 查找节点间路径 |
| `get_database_info` | - | `Dict` | 获取数据库统计信息 |
| `clear_database` | - | `Dict` | 清空数据库 |
| `ping` | - | `bool` | 测试连接 |

**使用示例：**

```python
from core.databases.neo4j import Neo4jService

# 初始化
neo4j = Neo4jService(
    uri="bolt://localhost:7687",
    user="neo4j",
    password="123456",
    database="neo4j"
)

# 查询
results = await neo4j.run_query(
    "MATCH (n:Instance {name: $name}) RETURN n",
    {"name": "example"}
)

# 创建节点
await neo4j.create_node(
    label="User",
    properties={"name": "Tom", "age": 30}
)

# 创建关系
await neo4j.create_relationship(
    from_node_query=":User {name: $from_name}",
    to_node_query=":Task {name: $to_name}",
    relationship_type="CREATED",
    from_params={"from_name": "Tom"},
    to_params={"to_name": "ETL_Task_1"}
)
```

#### 3.1.2 MySQL 服务 (`core/databases/mysql/mysql_service.py`)

**类名：** `MySQLService`

**功能描述：** MySQL 数据库异步服务封装，支持连接池和事务管理。

**主要方法：**

| 方法 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| `__init__` | `host`, `port`, `user`, `password`, `database` | - | 初始化连接池 |
| `aexecute` | `query`, `params` | `int` | 异步执行写操作 |
| `afetch_one` | `query`, `params` | `Optional[Dict]` | 异步获取单条记录 |
| `afetch_all` | `query`, `params` | `List[Dict]` | 异步获取所有记录 |
| `afetch_many` | `query`, `size`, `params` | `List[Dict]` | 异步获取多条记录 |
| `aexecute_many` | `query`, `params_list` | `int` | 批量执行 |
| `atransaction` | - | `ContextManager` | 异步事务上下文 |
| `aping` | - | `bool` | 测试连接 |

**使用示例：**

```python
from core.databases.mysql import MySQLService

# 初始化
mysql = MySQLService(
    host="localhost",
    port=3306,
    user="root",
    password="123456",
    database="test_db"
)

# 查询
results = await mysql.afetch_all("SELECT * FROM users WHERE status = %s", ("active",))

# 事务操作
async with mysql.atransaction() as conn:
    async with conn.cursor() as cursor:
        await cursor.execute("INSERT INTO orders (user_id) VALUES (%s)", (user_id,))
        await cursor.execute("UPDATE users SET order_count = order_count + 1 WHERE id = %s", (user_id,))
```

#### 3.1.3 Milvus 服务 (`core/databases/milvus/milvus.py`)

**类名：** `MilvusService`

**功能描述：** Milvus 向量数据库服务封装，支持稠密/稀疏向量检索。

**主要方法：**

| 方法 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| `create_database` | `db_name` | `None` | 创建数据库 |
| `create_schema` | `auto_id`, `description` | `CollectionSchema` | 创建集合模式 |
| `create_collection` | `collection_name`, `schema` | `None` | 创建集合 |
| `acreate_collection` | `collection_name`, `schema` | `None` | 异步创建集合 |
| `insert` | `collection_name`, `data` | `Dict` | 插入数据 |
| `asearch` | `collection_name`, `data`, `anns_field` | `Any` | 异步向量搜索 |
| `hybrid_search` | `dense_queries`, `sparse_queries` | `Any` | 混合检索 |
| `load_collection` | `collection_name` | `None` | 加载集合到内存 |
| `aload_collection` | `collection_name` | `None` | 异步加载集合 |

**使用示例：**

```python
from core.databases.milvus import MilvusService
from pymilvus import DataType

# 初始化
milvus = MilvusService(uri="http://localhost:19530")

# 创建数据库
milvus.create_database(db_name="ontology")

# 创建集合模式
schema = milvus.create_schema(auto_id=False, description="ontology instance schema")
schema.add_field(field_name="id", datatype=DataType.INT64, is_primary=True)
schema.add_field(field_name="dense_vector", datatype=DataType.FLOAT_VECTOR, dim=1024)

# 创建集合
await milvus.acreate_collection(collection_name="ontology_instances", schema=schema)

# 加载集合
await milvus.aload_collection(collection_name="ontology_instances")

# 插入数据
await milvus.ainsert(
    collection_name="ontology_instances",
    data=[{"id": 1, "dense_vector": [0.1] * 1024}]
)

# 搜索
results = await milvus.asearch(
    collection_name="ontology_instances",
    data=[[0.1] * 1024],
    anns_field="dense_vector",
    limit=10
)
```

#### 3.1.4 服务工厂 (`core/databases/service_factory.py`)

**类名：** `DatabaseServiceFactory`

**功能描述：** 数据库服务工厂，根据配置创建和管理数据库服务实例。

**工厂函数：**

| 函数 | 返回值 | 功能描述 |
|------|--------|----------|
| `create_mysql_service(config_override?)` | `MySQLService` | 创建 MySQL 服务 |
| `create_neo4j_service(config_override?)` | `Neo4jService` | 创建 Neo4j 服务 |
| `create_all_database_services()` | `dict` | 创建所有已配置的服务 |
| `test_database_connections()` | `dict` | 测试所有数据库连接 |

### 3.2 本体服务层 (`core/ontology.py`)

**类名：** `OntologyService`

**功能描述：** 高层本体操作服务，基于 Neo4j 提供本体特定的 CRUD 操作。

**主要方法：**

| 方法 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| `create_concept_node` | `name`, `properties`, `additional_labels` | `Dict` | 创建概念节点 |
| `create_instance_node` | `name`, `class_type`, `properties` | `Dict` | 创建实例节点，自动创建 IS_INSTANCE_OF 关系 |
| `create_property_node` | `name`, `type`, `domain`, `range` | `Dict` | 创建属性节点 |
| `create_subclass_relationship` | `subclass`, `superclass` | `Dict` | 创建子类关系 |
| `get_required_properties_for_concept` | `name`, `include_inherited` | `List[Dict]` | 获取概念必需属性（含继承） |
| `validate_instance_properties` | `concept_name`, `props` | `Dict` | 验证实例属性完整性 |
| `get_concept_properties` | `name`, `include_inherited` | `List[Dict]` | 获取概念的所有属性 |
| `get_ontology_summary` | - | `Dict` | 获取本体统计摘要 |
| `get_concept_hierarchy` | `root` | `List[Dict]` | 获取概念层级结构 |
| `validate_ontology` | - | `Dict` | 验证本体完整性 |

**使用示例：**

```python
from core.ontology import OntologyService

ontology = OntologyService()

# 创建用户实例
ontology.create_instance_node(
    instance_name="Tom",
    concept_type="User",
    properties={}
)

# 创建表实例
ontology.create_instance_node(
    instance_name="orders",
    concept_type="Table",
    properties={
        "tableId": "orders",
        "belongsToDataSource": "test_db"
    }
)

# 创建字段实例
ontology.create_instance_node(
    instance_name="order_id",
    concept_type="Field",
    properties={
        "fieldId": "order_id",
        "dataType": "varchar(100)",
        "belongsToTable": "orders"
    }
)

# 创建本体对象
ontology.create_instance_node(
    instance_name="<obj-001>订单信息",
    concept_type="Object",
    properties={
        "objectOwner": "Tom",
        "objectCreatedFrom": "orders",
        "objectId": "obj-001"
    }
)

# 创建本体对象字段
ontology.create_instance_node(
    instance_name="订单号",
    concept_type="ObjectField",
    properties={
        "isObjectFieldOf": "<obj-001>订单信息",
        "isObjectFieldFrom": "order_id"
    }
)
```

### 3.3 Agent 层

#### 3.3.1 工具定义 (`tools.py`)

**工具函数：**

| 工具 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| `@tool("query_by_cypher")` | `state`, `cypher`, `page`, `size` | `str` | 执行 Cypher 查询（仅读） |
| `@tool("search_for_precise_node_name")` | `state`, `node_name` | `str` | 向量检索精确节点名称 |
| `@tool("find_binding_data_of_object")` | `state`, `table`, `sql` | `str` | 查询对象绑定的真实数据 |

#### 3.3.2 Agent 实现 (`auto_agent.py`)

**类名：** `AutoAgent`

**功能描述：** 基于 LangGraph 的智能分析 Agent，支持多轮工具调用和任务推理。

**主要方法：**

| 方法 | 参数 | 返回值 | 功能描述 |
|------|------|--------|----------|
| `__init__` | - | - | 初始化工作流图 |
| `run` | `user_query` | `dict` | 运行 Agent 处理用户查询 |
| `decide_mission` | `state` | `dict` | 任务调度决策节点 |
| `auto_search_agent` | `state` | `dict` | 自动搜索代理节点 |
| `should_continue` | `state` | `str` | 条件边判断 |

**工作流结构：**

```
START → decide_mission → auto_search_agent ─┬─→ tools (循环)
                                           │
                                           └─→ END
```

---

## 4. 初始化脚本

### 4.1 Neo4j 初始化 (`graph_init.py`)

初始化 Neo4j 图数据库结构，创建本体所需的类和属性。

**功能：**
- 创建顶层概念（Agent, Activity, Entity, Class）
- 创建核心类（User, Task, Table, Field, Object, ObjectField 等）
- 创建属性定义（DataProperty, ObjectProperty）
- 建立类继承关系

### 4.2 MySQL 初始化 (`mysql_init.py`)

初始化 MySQL 测试表和数据。

**功能：**
- 创建 `test_db` 数据库
- 创建示例数据表（客户表、订单表、城市表等）
- 插入测试数据

### 4.3 Milvus 初始化 (`milvus_init.py`)

初始化 Milvus 向量数据库。

**功能：**
- 创建 `ontology` 数据库
- 创建 `ontology_instances` 集合
- 配置字段：
  - `instance_id`：主键
  - `sparse_vector`：稀疏向量（BM25）
  - `dense_vector`：稠密向量（1024维）
  - `instance_name`：实例名称
  - `instance_text`：文本内容
  - `instance_comment`：描述
  - `is_instance_of`：所属类
- 创建索引（HNSW + BM25）

### 4.4 示例数据导入 (`example.py`)

向 Neo4j 导入示例本体实例。

**功能：**
- 创建用户实例
- 创建表实例（tb_d_svc_is_a45034_unitntw_cust_comdt_ord_base_info 等）
- 创建字段实例
- 创建本体对象 `<obj-001>全网集团客户商品订购信息`
- 创建本体对象字段（映射到物理字段）

---

## 5. 依赖关系

### 5.1 项目依赖 (`pyproject.toml`)

```toml
[tool.poetry.dependencies]
python = "^3.12"

# AI/LLM 框架
langchain = "^0.3.27"
langchain-community = "^0.3.27"
langchain-experimental = "^0.3.4"
langgraph = "^0.6.2"
langchain-openai = "^0.3.28"
langchain-qdrant = "^0.2.0"
langchain-postgres = "^0.0.15"
langchain-milvus = "^0.2.1"

# Web 框架
fastapi = {extras = ["standard"], version = "^0.116.1"}

# 日志
loguru = "^0.7.3"

# 数据库驱动
aiomysql = "^0.2.0"
pymysql = "^1.1.1"
neo4j = "^5.28.2"
asyncpg = "^0.30.0"
pymilvus = "^2.6.0"

# 数据处理
sqlalchemy = "^2.0.43"
sqlmodel = "^0.0.24"

# 配置与序列化
pydantic = "^2.11.7"
pydantic-settings = "^2.10.1"
pyyaml = "^6.0.2"
cryptography = "^45.0.6"
```

### 5.2 依赖架构图

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层 (Application)                    │
│  auto_agent.py  │  tools.py  │  example.py  │  *_init.py   │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    核心服务层 (Core Services)                │
│  OntologyService  │  DatabaseServiceFactory                  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    数据库服务层 (Database Layer)              │
│  Neo4jService  │  MySQLService  │  MilvusService            │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                      第三方库 (Third-party)                  │
│  neo4j driver  │  aiomysql/pymysql  │  pymilvus            │
│  langchain  │  langgraph  │  fastapi  │  pydantic          │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. 运行方式

### 6.1 环境准备

#### 6.1.1 Docker 服务

```bash
# 启动 Neo4j
docker compose -f neo4j/docker-compose.yml up -d

# 启动 MySQL
docker compose -f mysql/docker-compose.yml up -d

# 启动 Milvus
docker compose -f milvus/docker-compose.yml up -d
```

#### 6.1.2 Python 环境

```bash
# 安装 Python 3.12+
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.12

# 安装 Poetry
curl -sSL https://install.python-poetry.org | python3 -

# 安装依赖
poetry shell
poetry install
```

### 6.2 配置

复制配置文件模板：

```bash
cd code
cp config/config.development.example.yaml config/config.development.yaml
```

编辑 `config.development.yaml`：

```yaml
databases:
  mysql:
    host: localhost
    port: 3306
    user: root
    password: 123456
    database: test_db
  neo4j:
    host: localhost
    port: 7687
    user: neo4j
    password: 123456
    database: neo4j
  milvus:
    uri: "http://localhost:19530"
    db_name: "ontology"

ai_services:
  default_llm: openai
  default_embedding: local
  llm:
    openai:
      api_key: sk-your-dev-key
      model: gpt-4o
  embedding:
    local:
      model: all-MiniLM-L6-v2
```

### 6.3 初始化数据库

```bash
# 初始化 Neo4j 图结构
python graph_init.py

# 初始化 MySQL 测试数据
python mysql_init.py

# 初始化 Milvus 向量库
python milvus_init.py
```

### 6.4 运行示例

```bash
# 导入示例数据
python example.py

# 启动 Agent 测试
python agent_test.py
```

---

## 7. 核心概念与关系

### 7.1 ODLM 核心类

| 类名 | 描述 | 继承自 |
|------|------|--------|
| `Entity` | 通用实体 | `prov:Entity` |
| `Activity` | 活动/任务 | `prov:Activity` |
| `Resource` | 资源 | `Entity`, `dcterms:Resource` |
| `DataSource` | 数据源 | `Resource`, `dcat:Catalog` |
| `Table` | 表 | `Dataset` |
| `Field` | 字段 | `Resource` |
| `Task` | 任务 | `Activity`, `Resource` |
| `Object` | 本体对象 | `Resource` |
| `ObjectField` | 本体对象字段 | `Resource` |

### 7.2 核心关系

| 关系 | 描述 | 传递性 |
|------|------|--------|
| `SUBCLASS_OF` | 类继承 | 是 |
| `IS_INSTANCE_OF` | 实例所属类 | 否 |
| `hasField` / `belongsToTable` | 表-字段关系 | 否 |
| `used` / `generated` | 任务-实体关系 | 否 |
| `dependsOn` | 表依赖 | 是 |
| `references` | 字段引用 | 是 |
| `OBJECTCREATEDFROM` | 对象映射源表 | 否 |
| `ISOBJECTFIELDFROM` | 对象字段映射源字段 | 否 |

### 7.3 查询模式示例

```cypher
# 查询表的所有字段
MATCH (t:Instance {name: 'orders'})<-[:FIELDFROMTABLE]-(f:Instance)
RETURN f.name

# 查询对象绑定的源表
MATCH (o:Instance {name: '<obj-001>订单信息'})-[:OBJECTCREATEDFROM]->(t:Instance)
RETURN t.name

# 血缘分析：查找表的上游来源
MATCH (t:Instance {name: 'summary_table'})<-[:GENERATED]-(task:Instance)-[:USED]->(source:Instance)
RETURN source.name

# 查找实例的所有属性
MATCH (n:Instance {name: 'orders'})-[r]->(v)
RETURN type(r) as relation, v.name as target
```

---

## 8. 最佳实践

### 8.1 命名规范

- **实例名称**：使用有意义的描述性名称
- **对象前缀**：本体对象使用 `<obj-NNN>` 前缀
- **关系类型**：使用大写下划线格式（如 `OBJECTCREATEDFROM`）

### 8.2 初始化流程

```
1. Neo4j 初始化 (graph_init.py)
   └── 创建本体结构（类、属性、概念）
       │
       ▼
2. MySQL 初始化 (mysql_init.py)
   └── 创建业务表和测试数据
       │
       ▼
3. Milvus 初始化 (milvus_init.py)
   └── 创建向量集合和索引
       │
       ▼
4. 示例数据导入 (example.py)
   └── 导入本体实例和关系
```

### 8.3 开发建议

1. **使用服务工厂**：通过 `create_*_service()` 函数创建服务实例
2. **异步优先**：优先使用异步方法（`a*` 方法）
3. **属性验证**：创建实例前使用 `validate_instance_properties` 验证
4. **错误处理**：所有数据库操作都应有异常捕获和日志记录
5. **连接管理**：使用上下文管理器自动释放资源

---

## 9. 版本信息

- **本体版本**：1.0
- **代码版本**：0.1.0
- **Python 版本**：^3.12
- **最后更新**：2025-08-30
