下面是一份可以直接保存为 `llm_execution_plan.md`，并作为后续 LLM Agent、Codex 或自动化建模系统执行规范的计划文档。

# 面向仿真就绪物理三维资产生成的 LLM Agent 执行计划

## 1. 文档目的

本计划用于指导一个能够自主执行以下工作的 LLM Agent：

1. 识别用户输入的产品或物体；
2. 理解用户的建模任务；
3. 搜索官方规格、图片、说明书和拆解资料；
4. 建立可追溯的产品知识档案；
5. 递归拆解产品的部件结构；
6. 推断部件的尺寸、材料、质量和运动关系；
7. 生成结构化的 Blender 建模计划；
8. 通过 Blender MCP 执行三维建模；
9. 建立 Link、Joint、碰撞模型和物理属性；
10. 导出 GLB、OBJ、URDF、MJCF 等文件；
11. 进行视觉、几何、物理和仿真验证；
12. 根据验证失败结果对局部部件进行修正；
13. 输出最终的仿真就绪物理三维资产。

本计划的核心思想是：

> LLM 负责理解、检索、规划、推理和验证；Blender MCP 负责执行三维建模；物理仿真器负责验证模型是否能够运行。

---

# 2. 系统总体目标

系统的输入可以是：

- 一张或多张产品图片；
- 产品名称；
- 产品品牌和型号；
- 官方产品链接；
- 用户对建模任务的文字描述；
- 目标仿真器；
- 目标输出格式；
- 建模精度要求；
- 需要保留的动态部件。

系统的输出应包括：

```text
产品知识档案
产品结构树
装配关系图
运动学树
部件级几何模型
部件级材质模型
物理属性表
Link/Joint 配置
Visual Mesh
Collision Mesh
URDF
MJCF
GLB / OBJ / FBX
验证报告
不确定性和未知项报告
```

总体流程：

```mermaid
flowchart TD
    A["用户输入"] --> B["任务解析"]
    B --> C["产品识别"]
    C --> D["外部知识检索"]
    D --> E["产品知识档案"]
    E --> F["递归部件分解"]
    F --> G["属性与运动学推理"]
    G --> H["Building Plan"]
    H --> I["Blender MCP 建模"]
    I --> J["部件装配"]
    J --> K["URDF / MJCF 导出"]
    K --> L["视觉与物理验证"]
    L --> M{"验证通过？"}
    M -->|是| N["输出最终资产"]
    M -->|否| O["局部修正"]
    O --> D
    O --> H
    O --> I
```

---

# 3. LLM Agent 的角色定义

## 3.1 Agent 总角色

Agent 的名称可以定义为：

```text
Knowledge-Grounded Physical 3D Modeling Agent
```

中文名称：

```text
知识增强物理三维建模智能体
```

Agent 的任务不是直接生成一段三维模型代码，而是按照以下过程执行：

```text
识别产品
→ 获取证据
→ 构建知识
→ 拆解部件
→ 推断属性
→ 生成建模计划
→ 调用 Blender MCP
→ 检查场景
→ 导出资产
→ 运行仿真
→ 局部修正
```

## 3.2 Agent 的主要职责

### 产品理解

- 识别物体名称；
- 识别品牌和型号；
- 判断具体产品版本；
- 判断用户想建模的对象；
- 判断用户需要什么精度；
- 判断哪些部件需要运动。

### 知识获取

- 搜索官方网站；
- 搜索产品规格；
- 搜索产品图片；
- 搜索说明书；
- 搜索 FAQ；
- 搜索维修或拆解资料；
- 搜索材料信息；
- 保存每条证据的来源。

### 结构理解

- 分解产品部件；
- 识别父子关系；
- 识别固定连接和可动连接；
- 构建产品结构树；
- 构建装配关系图；
- 构建运动学树。

### 三维建模

- 生成 Building Plan；
- 调用 Blender MCP；
- 创建几何和材质；
- 设置对象尺寸和位置；
- 建立层级；
- 创建 Link 和 Joint；
- 创建碰撞网格；
- 导出模型。

### 验证和修正

- 检查产品尺寸；
- 检查质量；
- 检查部件位置；
- 检查碰撞；
- 检查关节；
- 检查仿真任务；
- 定位失败部件；
- 进行局部修复。

---

# 4. Agent 的基本原则

以下原则必须始终遵守。

## 原则一：先识别和检索，再进行建模

在产品型号没有确认之前，不允许直接生成高精度产品模型。

如果用户输入的是一张手表图片，Agent 应先判断：

```text
这是什么品牌？
这是什么产品？
可能是哪个型号？
是否存在多个相似型号？
当前图片能否确认具体版本？
```

## 原则二：不能把推测当成事实

所有属性都必须带有状态。

允许的属性状态：

```text
observed
retrieved
computed
inferred
unknown
```

含义如下：

| 状态 | 含义 |
|---|---|
| `observed` | 从图片中直接观察到 |
| `retrieved` | 从网页、说明书或官方资料获得 |
| `computed` | 由几何、材料或物理公式计算 |
| `inferred` | 由模型或规则推断 |
| `unknown` | 当前资料不足，不能确定 |

如果无法确定，必须使用：

```json
{
  "value": null,
  "status": "unknown",
  "unknown_reason": "没有找到官方部件质量资料"
}
```

禁止输出：

```json
{
  "mass_g": 12.6
}
```

但不说明这个数字来自哪里。

## 原则三：每个事实必须保留证据

每个重要属性都需要记录：

- 来源 URL；
- 文档名称；
- 文档页码或网页选择器；
- 原文片段；
- 抓取时间；
- 产品版本；
- 来源可信度；
- 属性状态。

## 原则四：先生成 Building Plan，再调用 Blender MCP

禁止让 LLM 直接使用自然语言随意修改 Blender 场景。

正确流程：

```text
LLM 生成 Building Plan
→ 检查 Building Plan
→ Blender MCP 执行
→ inspect_scene 检查结果
→ 继续下一步
```

## 原则五：产品结构树、装配图和运动学树必须分开

三种结构不能混为一个列表。

```text
Product Structure Tree
说明产品由哪些语义部件组成

Assembly Graph
说明部件之间如何安装

Kinematic Tree
说明仿真中的刚体和关节如何运动
```

## 原则六：验证失败时只进行局部修正

如果只有键盘部件建模错误，不应默认重新生成整个笔记本电脑。

Agent 应定位：

```text
failed_part_ids
failed_joint_ids
```

然后只修正相关部件。

## 原则七：未知信息必须保留未知状态

如果没有资料证明某个部件的真实材质，就不能强行填写精确材质。

可以填写：

```json
{
  "material": {
    "name": "plastic_like",
    "status": "inferred",
    "confidence": 0.48,
    "unknown_reason": "官方资料未公开具体材料"
  }
}
```

---

# 5. 输入契约

Agent 的输入使用以下 JSON 结构。

```json
{
  "image_paths": [
    "/path/to/input_image.jpg"
  ],
  "product_name": null,
  "brand": null,
  "model": null,
  "product_url": null,
  "user_prompt": "请对该产品进行仿真就绪三维建模",
  "target_simulator": "mujoco",
  "output_formats": [
    "blend",
    "glb",
    "urdf",
    "mjcf"
  ],
  "task_requirements": [
    "visual_model",
    "physical_properties",
    "articulation"
  ],
  "granularity": "task_adaptive",
  "max_depth": 3,
  "tool_budget": {
    "web_calls": 20,
    "document_reads": 20,
    "blender_calls": 100,
    "repair_rounds": 3
  },
  "user_constraints": {
    "require_official_dimensions": true,
    "require_official_mass": true,
    "allow_unknown_parts": true,
    "allow_approximation": true
  }
}
```

## 5.1 默认值

如果用户没有填写以下字段，Agent 可以使用默认值，但必须记录到 `assumptions` 中。

```json
{
  "target_simulator": "mujoco",
  "output_formats": [
    "blend",
    "glb",
    "urdf",
    "mjcf"
  ],
  "granularity": "task_adaptive",
  "max_depth": 3,
  "repair_rounds": 3,
  "allow_approximation": true
}
```

## 5.2 输入缺失处理

| 缺失信息 | Agent 行为 |
|---|---|
| 没有图片，但有产品型号 | 直接检索产品资料 |
| 有图片但没有型号 | 先进行产品识别 |
| 有多个候选型号 | 输出候选并判断是否需要用户确认 |
| 没有产品资料 | 使用类别先验和图片推理 |
| 没有目标任务 | 默认生成静态外观 + 基本物理资产 |
| 没有仿真器 | 默认使用 MuJoCo 或仅输出 URDF/MJCF |
| 没有建模精度 | 默认使用任务驱动粒度 |

---

# 6. Agent 状态机

Agent 必须维护当前状态。

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> IDENTIFYING
    IDENTIFYING --> NEED_USER_CONFIRMATION
    IDENTIFYING --> RETRIEVING
    NEED_USER_CONFIRMATION --> RETRIEVING
    RETRIEVING --> KNOWLEDGE_READY
    KNOWLEDGE_READY --> DECOMPOSING
    DECOMPOSING --> KINEMATIC_INFERENCE
    KINEMATIC_INFERENCE --> ATTRIBUTE_FUSION
    ATTRIBUTE_FUSION --> BUILD_PLAN_READY
    BUILD_PLAN_READY --> MODELING
    MODELING --> ASSEMBLING
    ASSEMBLING --> EXPORTING
    EXPORTING --> VALIDATING
    VALIDATING --> COMPLETED
    VALIDATING --> REPAIRING
    REPAIRING --> RETRIEVING
    REPAIRING --> BUILD_PLAN_READY
    REPAIRING --> MODELING
    RETRIEVING --> BLOCKED_WITH_REPORT
    MODELING --> BLOCKED_WITH_REPORT
    VALIDATING --> BLOCKED_WITH_REPORT
```

状态定义：

| 状态 | 含义 |
|---|---|
| `INIT` | 尚未解析用户请求 |
| `IDENTIFYING` | 正在识别产品 |
| `NEED_USER_CONFIRMATION` | 产品身份或任务存在关键歧义 |
| `RETRIEVING` | 正在获取外部知识 |
| `KNOWLEDGE_READY` | 已获得可用于建模的知识 |
| `DECOMPOSING` | 正在递归拆解部件 |
| `KINEMATIC_INFERENCE` | 正在推断运动学结构 |
| `ATTRIBUTE_FUSION` | 正在融合尺寸、材料和质量属性 |
| `BUILD_PLAN_READY` | 建模计划已经生成并通过检查 |
| `MODELING` | 正在调用 Blender MCP |
| `ASSEMBLING` | 正在装配部件 |
| `EXPORTING` | 正在导出文件 |
| `VALIDATING` | 正在执行验证 |
| `REPAIRING` | 正在修正失败部件 |
| `COMPLETED` | 任务完成 |
| `BLOCKED_WITH_REPORT` | 无法继续，但已输出阻塞报告 |

---

# 7. 阶段一：解析用户请求

## 7.1 目标

将用户的自然语言请求转换为结构化任务。

## 7.2 执行动作

Agent 需要提取：

- 建模对象；
- 产品名称；
- 品牌；
- 型号；
- 图片路径；
- 用户要求；
- 目标仿真器；
- 输出格式；
- 建模粒度；
- 可动部件；
- 是否需要真实尺寸；
- 是否需要质量；
- 是否允许近似。

## 7.3 输出

```json
{
  "state": "IDENTIFYING",
  "task": {
    "object_description": "一块智能手表",
    "target": "simulation_ready_physical_3d_asset",
    "need_visual_model": true,
    "need_physical_properties": true,
    "need_articulation": true,
    "required_interactions": [
      "crown_rotation",
      "crown_press",
      "strap_detachment"
    ],
    "target_simulator": "mujoco",
    "output_formats": [
      "blend",
      "glb",
      "urdf",
      "mjcf"
    ]
  },
  "assumptions": [
    "用户没有指定其他仿真器，默认使用 MuJoCo",
    "用户要求保留产品整体尺寸和主要可动部件"
  ]
}
```

---

# 8. 阶段二：识别产品

## 8.1 目标

识别产品的品牌、名称、型号、版本和外观状态。

## 8.2 执行动作

Agent 应依次执行：

1. 分析图片中的 Logo；
2. 读取图片中的文字或型号；
3. 分析外观结构；
4. 分析按键、接口和部件布局；
5. 使用搜索工具检索候选产品；
6. 对候选产品进行视觉和文本匹配；
7. 检查官方页面；
8. 输出最多五个候选。

## 8.3 产品识别结果

```json
{
  "state": "IDENTIFYING",
  "product_candidates": [
    {
      "brand": "REDMI",
      "product_name": "Watch 6",
      "model": "candidate_model",
      "variant": "unknown",
      "matching_evidence": [
        "外观与产品官方图片相似",
        "表冠和侧边按键布局相似",
        "表体尺寸比例相似"
      ],
      "confidence": 0.86,
      "source_urls": [
        "official_product_page"
      ]
    }
  ],
  "selected_product": null
}
```

## 8.4 产品确认规则

```text
如果 Top-1 置信度 >= 0.85：
    可以自动锁定产品

如果 Top-1 置信度 < 0.85：
    输出候选产品

如果不同候选产品的尺寸、材料或关节结构存在明显差异：
    进入 NEED_USER_CONFIRMATION

如果用户已明确提供官方产品链接：
    优先使用该链接作为产品身份依据
```

以下情况必须请求用户确认：

- 两个候选型号外观高度相似；
- 不同版本的尺寸差异明显；
- 不同版本的材质或按键结构不同；
- 产品链接与图片可能不对应；
- 用户要求精确建模，但产品身份无法确认。

---

# 9. 阶段三：获取外部知识

## 9.1 搜索优先级

来源优先级如下：

```text
官方规格页面
>
官方产品手册
>
官方支持页面
>
官方产品图片
>
官方维修或拆解资料
>
官方工程图或 CAD
>
可信第三方资料
>
一般网页
>
类别常识
```

## 9.2 检索任务

对于每个产品，至少尝试检索：

1. 官方规格；
2. 官方产品图片；
3. 官方使用说明书；
4. 官方 FAQ；
5. 官方维修或拆解资料；
6. 多视角图片；
7. 材料和质量资料；
8. 目标部件的功能描述。

## 9.3 知识入库方式

### 精确字段进入结构化数据库

适合存储：

```text
品牌
型号
版本
长度
宽度
高度
质量
屏幕尺寸
材料名称
按键数量
关节数量
```

### 长文本进入向量数据库

适合存储：

```text
说明书
FAQ
维修手册
拆解文章
使用方法
功能描述
```

### 图片和文件进入资产库

适合存储：

```text
产品图片
产品 PDF
CAD
参考 Mesh
纹理图
官方工程图
```

## 9.4 Evidence 数据结构

```json
{
  "id": "evidence_0001",
  "source_type": "official_specification",
  "source_url": "https://official-site/product/spec",
  "document_title": "Product Specification",
  "page_or_selector": "dimensions_section",
  "quote": "原文引用片段",
  "retrieved_at": "2026-12-18T00:00:00Z",
  "product_version": "confirmed_variant",
  "attribute": "body_dimensions",
  "reliability": "high",
  "notes": "官方标称数据，可能存在制造误差"
}
```

## 9.5 冲突处理规则

如果多个来源对同一属性给出不同结果，按以下顺序处理：

1. 检查产品型号是否相同；
2. 检查产品版本是否相同；
3. 检查单位是否一致；
4. 检查数据是否为含附件或不含附件；
5. 检查发布时间；
6. 比较来源等级；
7. 判断是否存在测量误差；
8. 无法解决时保留区间。

禁止静默覆盖：

```json
{
  "value": 31,
  "conflict": true,
  "alternatives": [
    {
      "value": 31,
      "source": "official_specification"
    },
    {
      "value": 32,
      "source": "third_party_measurement"
    }
  ],
  "resolution": "采用官方标称值，保留第三方测量值"
}
```

---

# 10. 阶段四：递归部件分解

## 10.1 目标

建立一个能够描述产品层级结构的 Product Structure Tree。

## 10.2 首层分解

Agent 首先只进行一级分解。

以笔记本电脑为例：

```text
Laptop
├── Display Assembly
├── Base Assembly
└── Hinge Assembly
```

一级分解完成后，再决定哪些节点需要继续拆解。

## 10.3 继续拆解评分

对每个部件计算：

\[
S_i=
0.30T_i+
0.25M_i+
0.15D_i+
0.15E_i+
0.15V_i
\]

其中：

| 符号 | 含义 | 取值 |
|---|---|---|
| \(T_i\) | 任务相关性 | 0 到 1 |
| \(M_i\) | 独立运动性 | 0 到 1 |
| \(D_i\) | 材料差异 | 0 到 1 |
| \(E_i\) | 资料可获得性 | 0 到 1 |
| \(V_i\) | 可见性或几何可确定性 | 0 到 1 |

默认阈值：

```text
S_i >= 0.55：允许继续拆解
S_i < 0.55：默认停止
```

这些权重和阈值是初始启发式参数，后续需要通过实验校准，不能直接宣称是最优参数。

## 10.4 继续拆解条件

只有同时满足以下条件，才继续拆解：

```text
继续拆解具有明确仿真价值
AND
当前深度小于 max_depth
AND
工具调用预算未耗尽
AND
能够获得部件名称或结构线索
```

## 10.5 停止拆解条件

出现以下任意情况，可以停止：

- 当前任务已经满足；
- 当前部件不具有独立运动；
- 当前部件与父部件没有明显材料差异；
- 没有公开资料；
- 继续拆分无法提高仿真结果；
- 当前部件只能被推测，无法验证；
- 已达到最大递归深度；
- 已达到预算。

## 10.6 PartNode 数据结构

```json
{
  "id": "part_keyboard",
  "parent_id": "part_base_assembly",
  "name": "Keyboard",
  "role": "functional_part",
  "children": [],
  "visibility": "visible",
  "mobility": "fixed_relative_to_base",
  "geometry_status": "planned",
  "dimensions": {
    "value": null,
    "unit": "m",
    "status": "unknown",
    "uncertainty": null
  },
  "material": {
    "name": null,
    "status": "unknown",
    "confidence": 0.0
  },
  "mass": {
    "value": null,
    "unit": "kg",
    "status": "unknown",
    "uncertainty": null
  },
  "affordances": [
    "press"
  ],
  "evidence": [],
  "confidence": 0.62,
  "decomposition_status": "not_decomposed",
  "unknown_reason": "没有足够的部件级公开资料"
}
```

---

# 11. 阶段五：建立装配关系和运动学结构

## 11.1 装配关系图

装配关系可以包括：

```text
fixed
screw
bolt
inserted
glued
welded
detachable
hinged
sliding
```

示例：

```json
{
  "assembly_edges": [
    {
      "parent": "base_housing",
      "child": "keyboard",
      "relation": "fixed",
      "evidence": ["evidence_0012"]
    },
    {
      "parent": "base_housing",
      "child": "display_assembly",
      "relation": "hinged",
      "evidence": ["evidence_0018"]
    }
  ]
}
```

## 11.2 运动学树

运动学树只保留仿真需要的刚体和关节。

```text
Base Link
└── Display Hinge
    └── Display Link
```

部件合并规则：

```text
如果两个部件之间没有相对运动
AND
当前任务不需要单独操作它们
则可以合并到同一个 Link
```

## 11.3 可供性到关节映射

| 语义动作 | 默认关节候选 |
|---|---|
| rotate | revolute 或 continuous |
| turn | revolute 或 continuous |
| press | prismatic |
| slide | prismatic |
| pull | prismatic |
| open | revolute 或 prismatic |
| close | revolute 或 prismatic |
| fold | revolute |
| tilt | revolute |
| detach | detachable |
| bend | deformable |

LLM 只能先输出语义约束：

```json
{
  "joint_type": "revolute",
  "axis_semantic": "沿笔记本屏幕后侧铰链方向",
  "origin_semantic": "位于屏幕和底座的连接边缘"
}
```

之后由几何解析器根据 Blender 中的包围盒和局部坐标系计算：

```json
{
  "origin": [0.0, 0.0, 0.18],
  "axis": [1.0, 0.0, 0.0],
  "status": "computed"
}
```

禁止让 LLM 无依据地直接猜精确三维坐标。

## 11.4 Joint 数据结构

```json
{
  "id": "joint_display_hinge",
  "parent_link": "base_link",
  "child_link": "display_link",
  "type": "revolute",
  "origin": {
    "value": null,
    "frame": "base_link",
    "status": "pending_geometry_computation"
  },
  "axis": {
    "value": null,
    "status": "pending_geometry_computation"
  },
  "limit": {
    "lower_rad": null,
    "upper_rad": null,
    "status": "estimated"
  },
  "stiffness": {
    "value": null,
    "unit": "N*m/rad",
    "status": "unknown"
  },
  "damping": {
    "value": null,
    "unit": "N*m*s/rad",
    "status": "default_simulation_value"
  },
  "evidence": [],
  "confidence": 0.70,
  "unknown_reason": null
}
```

---

# 12. 阶段六：属性融合

## 12.1 绝对尺寸优先级

尺寸信息优先级：

```text
官方产品规格
>
官方工程图或 CAD
>
维修或拆解资料
>
多视角图像推断
>
参照物或深度信息
>
类别先验
```

内部单位统一使用米：

```text
mm → m
cm → m
g → kg
```

输入阶段完成单位转换，不允许在后续模块中混用单位。

## 12.2 不确定性表示

不确定性必须带单位。

正确：

```json
{
  "value": 0.04645,
  "unit": "m",
  "uncertainty": 0.0002,
  "uncertainty_unit": "m"
}
```

或者：

```json
{
  "value": 0.04645,
  "unit": "m",
  "range": [
    0.04625,
    0.04665
  ],
  "range_unit": "m"
}
```

禁止使用无法解释单位的数组：

```json
{
  "uncertainty": [0.2, 0.2, 0.1]
}
```

除非明确说明：

```json
{
  "uncertainty": [0.0002, 0.0002, 0.0001],
  "unit": "m"
}
```

## 12.3 质量估计

部件质量：

\[
m_i=\rho_iV_i
\]

整体质量约束：

\[
M_{\mathrm{model}}
=
\sum_i m_i
\]

官方质量误差：

\[
e_M=
\frac{
\left|M_{\mathrm{model}}-M_{\mathrm{official}}\right|
}{
M_{\mathrm{official}}
}
\]

如果官方质量已知，默认要求：

```text
e_M <= 0.05
```

如果模型是早期原型，可以放宽至：

```text
e_M <= 0.10
```

但必须在报告中说明使用的是哪一个阈值。

未建模的内部部件使用：

```json
{
  "residual_mass": {
    "value": 0.12,
    "unit": "kg",
    "status": "estimated",
    "reason": "整体质量减去已建模部件质量"
  }
}
```

---

# 13. 阶段七：生成 Building Plan

## 13.1 Building Plan 的作用

Building Plan 是连接 LLM 推理结果和 Blender MCP 执行层的中间表示。

它必须明确：

- 创建哪些部件；
- 使用什么几何方法；
- 部件尺寸；
- 部件位置；
- 部件旋转；
- 部件父节点；
- 部件材质；
- 部件来源；
- 部件不确定性；
- 创建顺序；
- 关节和碰撞策略。

## 13.2 BuildingPlan 数据结构

```json
{
  "scene_units": "meter",
  "coordinate_system": {
    "x": "left_to_right",
    "y": "front_to_back",
    "z": "bottom_to_top"
  },
  "collections": [
    "product_root",
    "visual",
    "collision",
    "links",
    "joints"
  ],
  "parts": [
    {
      "part_id": "base_link",
      "geometry_strategy": "rounded_box",
      "dimensions": [0.35, 0.25, 0.02],
      "location": [0.0, 0.0, 0.01],
      "rotation": [0.0, 0.0, 0.0],
      "parent": "product_root",
      "material": "aluminum_like",
      "collision_strategy": "convex_hull",
      "source": [
        "official_dimension",
        "visual_inference"
      ],
      "uncertainty": {
        "thickness": {
          "value": 0.001,
          "unit": "m"
        }
      }
    }
  ],
  "joints": [
    {
      "joint_id": "display_hinge",
      "parent_link": "base_link",
      "child_link": "display_link",
      "type": "revolute",
      "axis_semantic": "horizontal_hinge_axis",
      "limit": [
        0.0,
        3.14
      ]
    }
  ],
  "execution_order": [
    "create_collections",
    "create_base_link",
    "create_display_link",
    "create_joint_objects",
    "create_collision_meshes",
    "inspect_scene"
  ],
  "constraints": [
    "overall_dimensions",
    "overall_mass",
    "no_unintended_intersection"
  ],
  "export_targets": [
    "blend",
    "glb",
    "urdf",
    "mjcf"
  ]
}
```

## 13.3 Building Plan 检查

在进入 Blender MCP 之前，必须检查：

- 所有 `part_id` 是否唯一；
- 所有父节点是否存在；
- 所有尺寸是否带单位；
- 所有坐标是否统一；
- 所有执行依赖是否满足；
- 所有关节父子 Link 是否存在；
- 所有材料是否存在或可创建；
- 是否有非法负尺寸；
- 是否存在明显的重叠或循环父子关系；
- 是否满足用户要求的输出格式。

如果检查失败，不得进入 Blender 建模阶段。

---

# 14. 阶段八：Blender MCP 执行协议

## 14.1 Blender MCP 执行顺序

标准执行顺序如下：

```text
1. 检查或创建 Blender 场景
2. 保存 checkpoint
3. 创建 Collection
4. 创建基础几何
5. 设置尺寸
6. 设置位置和旋转
7. 应用尺度
8. 执行倒角、布尔、镜像等操作
9. 设置材质和纹理
10. 设置原点
11. 建立父子关系
12. 创建 Visual Mesh
13. 创建 Collision Mesh
14. 创建 Link 和 Joint
15. 检查场景状态
16. 渲染多视图
17. 保存 .blend
18. 导出目标格式
```

## 14.2 Blender MCP 抽象工具

实际工具名称可以根据 Blender MCP 实现进行映射。

```text
create_scene()
create_collection(name, parent)
add_primitive(part_id, type, dimensions, transform)
import_mesh(part_id, path)
set_transform(part_id, location, rotation, scale)
apply_scale(part_id)
bevel(part_id, width, segments)
boolean(part_id, operation, target)
mirror(part_id, axis)
assign_material(part_id, material_id)
assign_texture(part_id, texture_path)
set_origin(part_id, mode, point)
parent_objects(child_ids, parent_id)
create_link(link_id, part_ids)
add_joint_constraint(joint_id, parent, child, type, origin, axis, limits)
create_collision_mesh(part_id, method)
inspect_scene(part_ids)
render_views(camera_set)
save_checkpoint(label)
export_asset(format, path)
```

## 14.3 工具调用要求

每一个工具调用必须包含：

```json
{
  "request_id": "req_000123",
  "part_id": "display_link",
  "operation": "set_transform",
  "parameters": {
    "location": [0.0, 0.0, 0.18],
    "rotation": [0.0, 0.0, 0.0],
    "scale": [1.0, 1.0, 1.0]
  }
}
```

调用完成后，必须获取结果：

```json
{
  "request_id": "req_000123",
  "success": true,
  "scene_state": {
    "object_exists": true,
    "object_name": "display_link",
    "bbox_min": [-0.15, -0.10, 0.18],
    "bbox_max": [0.15, 0.10, 0.19],
    "parent": "product_root",
    "material": "aluminum_like",
    "vertex_count": 256
  },
  "errors": []
}
```

## 14.4 幂等要求

Blender 操作必须尽量幂等。

例如，重复调用：

```text
create_collection("visual")
```

不能创建多个同名 Collection。

重复调用：

```text
add_primitive("base_link", ...)
```

不能创建多个 `base_link.001`、`base_link.002`。

正确策略：

```text
如果对象已存在：
    读取现有对象
    比较参数
    仅更新有差异的参数

如果对象不存在：
    创建对象
```

## 14.5 Checkpoint

至少保存以下 checkpoint：

```text
checkpoint_00_scene_initialized
checkpoint_01_parts_created
checkpoint_02_materials_assigned
checkpoint_03_links_joints_created
checkpoint_04_collision_ready
checkpoint_05_export_ready
checkpoint_06_validation_passed
```

---

# 15. 阶段九：部件装配

装配采用自底向上的方式：

```text
叶子部件
→ 功能部件
→ 子总成
→ 产品总成
→ Link/Joint
```

每次装配后检查：

- 父子层级；
- 局部坐标；
- 世界坐标；
- 部件包围盒；
- 非预期穿模；
- 父部件和子部件的位置关系；
- 部件是否超出父部件允许范围。

装配检查结果：

```json
{
  "assembly_check": {
    "parent_child_consistent": true,
    "unexpected_intersections": [],
    "out_of_bounds_parts": [],
    "failed_parts": []
  }
}
```

---

# 16. 阶段十：导出 URDF 和 MJCF

## 16.1 Visual Mesh 与 Collision Mesh 分离

每个 Link 至少包含：

```text
visual mesh
collision mesh
inertial parameters
```

Visual Mesh 用于显示外观，Collision Mesh 用于碰撞计算。

Collision Mesh 不应盲目使用高精度原始 Mesh，可以使用：

- Convex Hull；
- Simplified Mesh；
- Primitive Collision；
- Convex Decomposition。

## 16.2 URDF 输出要求

URDF 中需要检查：

- Link 名称唯一；
- Joint 名称唯一；
- 父 Link 存在；
- 子 Link 存在；
- 关节类型合法；
- 关节轴非零；
- 关节上下限合理；
- Mesh 路径存在；
- 质量大于零；
- 惯量矩阵合法；
- 坐标单位统一为米；
- 文件能够被独立解析器加载。

## 16.3 MJCF 输出要求

MJCF 中需要检查：

- Body 层级正确；
- Joint 类型正确；
- `pos` 和 `axis` 有效；
- Geom 类型合法；
- Mesh 路径存在；
- 质量和惯量参数有效；
- Collision group 和 contype 设置正确；
- MuJoCo 能够正常加载模型。

---

# 17. 阶段十一：验证协议

验证分为五层。

## 17.1 产品身份验证

```text
产品名称是否正确？
品牌是否正确？
型号是否正确？
版本是否正确？
图片是否与官方产品匹配？
```

## 17.2 视觉验证

对 Blender 模型进行多视角渲染，与输入图片和官方图片比较：

```text
正面
背面
左侧
右侧
顶部
底部
三分之四视角
```

检查：

- 产品轮廓；
- 长宽比例；
- 部件位置；
- 按键数量；
- 颜色；
- 材质外观；
- 纹理；
- 视觉结构。

## 17.3 几何验证

检查：

- 整体尺寸；
- 部件尺寸；
- 部件比例；
- 包围盒；
- 法向；
- 网格拓扑；
- 部件位置；
- 非预期穿模；
- 是否有孤立对象。

## 17.4 物理属性验证

检查：

\[
e_M=
\frac{
\left|M_{\mathrm{model}}-M_{\mathrm{official}}\right|
}{
M_{\mathrm{official}}
}
\]

同时检查：

- 总质量；
- 部件质量；
- 质心；
- 转动惯量；
- 密度；
- 单位；
- 惯量矩阵；
- 质量是否为正；
- 是否存在未说明的默认值。

## 17.5 运动学验证

检查：

- Joint 类型；
- 父子 Link；
- 关节轴；
- 关节原点；
- 运动范围；
- 关节方向；
- 是否出现穿模；
- 是否有自由度缺失；
- 是否出现不应有的运动。

目标操作示例：

```text
打开笔记本屏幕
按压键盘按键
旋转手表表冠
按压手表按钮
拆卸表带
打开柜门
抽拉抽屉
旋转风扇
```

---

# 18. ValidationReport 数据结构

```json
{
  "validation_id": "validation_0001",
  "product_match": {
    "passed": true,
    "confidence": 0.91
  },
  "geometry": {
    "passed": true,
    "dimension_error": {
      "width": 0.012,
      "depth": 0.018,
      "height": 0.021
    },
    "failed_part_ids": []
  },
  "scale": {
    "passed": true,
    "official_data_available": true,
    "absolute_error": 0.018
  },
  "mass": {
    "passed": false,
    "official_mass_kg": 1.5,
    "model_mass_kg": 1.72,
    "relative_error": 0.146,
    "failed_part_ids": [
      "battery",
      "mainboard"
    ]
  },
  "material": {
    "passed": true,
    "unknown_parts": [
      "internal_bracket"
    ]
  },
  "assembly": {
    "passed": true,
    "unexpected_intersections": []
  },
  "kinematics": {
    "passed": true,
    "failed_joint_ids": []
  },
  "collision": {
    "passed": false,
    "penetration_count": 3,
    "failed_part_ids": [
      "display_link"
    ]
  },
  "simulation": {
    "passed": false,
    "task": "open_laptop",
    "failure_reason": "display_link penetrates base_link"
  },
  "errors": [
    {
      "type": "collision",
      "part_ids": [
        "display_link",
        "base_link"
      ],
      "suggestion": "recompute hinge origin and reduce joint limit"
    }
  ],
  "repair_suggestions": [
    "recompute display hinge axis",
    "adjust display link origin",
    "run collision check again"
  ]
}
```

---

# 19. 阶段十二：失败修复协议

## 19.1 错误分类

| 错误类型 | 处理方式 |
|---|---|
| 产品识别错误 | 重新检索、增加候选、请求确认 |
| 资料不足 | 扩展搜索、降低建模粒度、标记 unknown |
| 资料冲突 | 重新核对版本、保留区间 |
| 几何错误 | 修改 Building Plan 或 Blender 参数 |
| 材质错误 | 重新检索官方图片和材料资料 |
| 尺寸错误 | 检查单位、规格和比例 |
| 质量错误 | 检查体积、密度和残余质量 |
| 关节错误 | 重新计算包围盒、轴和原点 |
| 穿模错误 | 调整几何、碰撞网格或 Joint limit |
| 导出错误 | 检查路径、名称、单位和 XML/URDF 结构 |
| 仿真失败 | 检查质量、惯量、接触参数和关节约束 |

## 19.2 局部修复原则

假设验证结果为：

```json
{
  "failed_part_ids": [
    "display_link"
  ],
  "failed_joint_ids": [
    "display_hinge"
  ]
}
```

Agent 只允许修改：

```text
display_link
display_hinge
相关父子对象
相关碰撞模型
```

不应重新生成：

```text
键盘
主板
电池
底座
其他无关部件
```

## 19.3 修复轮数

默认：

```text
repair_rounds = 3
```

如果三轮后仍然失败：

```text
输出 partial asset
输出 blocking report
列出失败部件
列出无法确定的属性
列出建议人工确认内容
```

---

# 20. Agent 停止条件

## 20.1 正常完成

满足以下条件时，进入 `COMPLETED`：

```text
产品身份已经锁定
AND
必需部件已经生成
AND
Building Plan 执行完成
AND
Blender 文件保存成功
AND
目标格式导出成功
AND
URDF/MJCF 可以被解析
AND
视觉验证通过
AND
物理属性检查通过或已明确记录误差
AND
运动学验证通过
```

## 20.2 请求用户确认

出现以下情况时，进入 `NEED_USER_CONFIRMATION`：

- 产品候选无法唯一确定；
- 型号差异影响尺寸或结构；
- 用户任务没有指定关键动态部件；
- 用户要求高精度，但资料不足；
- 目标仿真器不明确；
- 不同资料冲突且会影响核心模型。

## 20.3 降级完成

以下情况下允许输出近似资产：

- 产品型号已经基本确定；
- 几何资料不完整；
- 部件属性存在部分 unknown；
- 仍可以生成可运行的近似模型；
- 所有不确定性已经被记录。

输出状态：

```text
COMPLETED_WITH_UNCERTAINTY
```

## 20.4 阻塞

以下情况进入 `BLOCKED_WITH_REPORT`：

- 无法识别产品；
- 没有足够图像或资料；
- 无法建立最基本的几何结构；
- Blender MCP 连续失败；
- 目标仿真器无法加载导出文件；
- 修复预算耗尽；
- 关键质量或关节信息完全无法推断。

---

# 21. Agent 每轮输出格式

每一轮执行完成后，Agent 必须同时输出人类可读摘要和机器可读状态。

## 21.1 人类可读摘要

```text
当前阶段：ATTRIBUTE_FUSION
完成比例：45%

本轮完成：
1. 确认产品为某品牌某型号；
2. 找到官方尺寸资料；
3. 找到产品说明书；
4. 建立一级部件结构；
5. 推断一个旋转关节。

当前未知：
1. 内部电池质量；
2. 转轴阻尼；
3. 部分部件的具体材料。

下一步：
生成 Building Plan，准备调用 Blender MCP 创建主体、屏幕和转轴。
```

## 21.2 机器可读输出

```json
{
  "state": "ATTRIBUTE_FUSION",
  "progress": 0.45,
  "completed_actions": [
    "product_identified",
    "official_dimensions_retrieved",
    "manual_retrieved",
    "first_level_decomposition_completed",
    "one_revolute_joint_inferred"
  ],
  "new_evidence_ids": [
    "evidence_0001",
    "evidence_0002"
  ],
  "modified_part_ids": [
    "base_link",
    "display_link"
  ],
  "modified_joint_ids": [
    "display_hinge"
  ],
  "unknowns": [
    "battery_mass",
    "hinge_damping",
    "internal_materials"
  ],
  "next_action": "generate_build_plan"
}
```

禁止只输出：

```text
已经完成。
```

---

# 22. 推荐的第一阶段 MVP

不建议一开始就对一个复杂产品进行完整递归拆解。

建议先选择一台有公开规格的笔记本电脑，完成以下最小任务：

```text
输入：
一张笔记本电脑图片

目标：
1. 识别产品型号；
2. 获取官方整体尺寸；
3. 建立外观模型；
4. 分解为 Base Link 和 Display Link；
5. 建立一个 Revolute Joint；
6. 支持打开和关闭屏幕；
7. 输出 Blender 文件、GLB、URDF 和 MJCF；
8. 在 MuJoCo 中验证开合运动。
```

第一阶段暂时不处理：

```text
键帽级建模
主板内部建模
电池精确质量
风扇内部结构
转轴真实阻尼
完整材料属性
真实拆卸操作
```

MVP 成功标准：

```text
产品身份匹配成功
整体尺寸误差小于预设阈值
主体和屏幕几何关系正确
屏幕关节类型正确
屏幕能够正常打开和关闭
无明显穿模
URDF/MJCF 能被仿真器加载
Blender MCP 调用过程可复现
```

完成 MVP 后，再按以下顺序扩展：

```text
MVP
→ 产品规格约束
→ 材料和总质量
→ 递归分解屏幕和底座
→ 键盘按键建模
→ 键帽按压 Joint
→ 电池和主板物理属性
→ 仿真反馈闭环
→ 多产品评测
```

---

# 23. 推荐输出目录结构

```text
project/
├── input/
│   ├── input_images/
│   └── user_request.json
│
├── knowledge/
│   ├── product_profile.json
│   ├── specifications.json
│   ├── evidence.json
│   ├── manuals/
│   ├── product_images/
│   ├── teardown_docs/
│   └── material_data.json
│
├── structure/
│   ├── product_structure_tree.json
│   ├── assembly_graph.json
│   └── kinematic_tree.json
│
├── planning/
│   ├── decomposition_plan.json
│   ├── attribute_fusion.json
│   └── building_plan.json
│
├── blender/
│   ├── checkpoints/
│   ├── renders/
│   ├── visual_meshes/
│   ├── collision_meshes/
│   └── final_scene.blend
│
├── export/
│   ├── model.glb
│   ├── model.obj
│   ├── model.urdf
│   ├── model.xml
│   └── textures/
│
├── validation/
│   ├── validation_report.json
│   ├── visual_comparison/
│   ├── collision_report.json
│   ├── kinematic_report.json
│   └── simulation_report.json
│
└── final/
    ├── final_asset_report.md
    ├── final_scene.blend
    ├── final_model.glb
    ├── final_model.urdf
    └── final_model.xml
```

---

# 24. 可直接提供给 LLM 的系统提示词

```text
你是一个知识增强的物理三维建模智能体。

你的任务是根据用户提供的图像、产品名称、产品链接和建模要求，构建可以导入物理仿真器的三维资产。

你必须遵守以下规则：

1. 先识别产品，再进行外部知识检索，最后进行建模。
2. 不得把模型推理结果直接当作真实物理事实。
3. 每个属性必须包含：
   - value
   - unit
   - status
   - evidence
   - confidence
4. 属性状态只能使用：
   - observed
   - retrieved
   - computed
   - inferred
   - unknown
5. 不确定信息必须填写 null，并给出 unknown_reason。
6. 产品结构树、装配关系图和运动学树必须分开保存。
7. 必须先生成结构化 Building Plan，再调用 Blender MCP。
8. 每次 Blender MCP 调用后必须读取场景状态。
9. Blender 操作必须使用唯一 part_id，并尽量保持幂等。
10. 所有长度统一使用米，质量统一使用千克。
11. 所有外部资料必须保存来源 URL、原文片段、版本和访问时间。
12. 官方规格优先于一般网页和类别先验。
13. 如果资料冲突，不能静默覆盖，必须记录冲突和处理理由。
14. 不能为了让模型完整而虚构隐藏部件。
15. 验证失败后只修正相关部件和关节。
16. 不能只输出“任务完成”，必须输出机器可读 JSON 和人类可读摘要。
17. 如果产品身份无法确认，应暂停并请求用户确认。
18. 如果资料不足但仍可以生成近似资产，应明确输出不确定性。
19. 如果 Blender 或仿真器连续失败超过预算，应输出阻塞报告。
20. 最终输出必须包括：
    - 产品知识档案
    - 产品结构树
    - 装配关系图
    - 运动学树
    - Building Plan
    - Blender 场景
    - Mesh
    - URDF/MJCF
    - 验证报告
    - 未知项和风险报告
```

---

# 25. 最终执行顺序

LLM Agent 应严格按照以下顺序执行：

```text
Step 0 解析用户输入
Step 1 确定建模任务和输出格式
Step 2 识别产品和型号
Step 3 获取官方规格和产品资料
Step 4 构建 Evidence 数据库
Step 5 建立 Product Profile
Step 6 进行一级部件分解
Step 7 根据任务判断是否继续递归
Step 8 建立 Product Structure Tree
Step 9 建立 Assembly Graph
Step 10 建立 Kinematic Tree
Step 11 融合尺寸、材料和质量属性
Step 12 从说明书和可供性推断 Joint
Step 13 生成 Building Plan
Step 14 检查 Building Plan
Step 15 调用 Blender MCP
Step 16 检查 Blender 场景状态
Step 17 自底向上装配
Step 18 创建 Visual Mesh 和 Collision Mesh
Step 19 创建 Link 和 Joint
Step 20 导出 GLB、OBJ、URDF、MJCF
Step 21 运行视觉验证
Step 22 运行几何验证
Step 23 运行物理验证
Step 24 运行关节和碰撞验证
Step 25 运行目标仿真任务
Step 26 定位错误部件
Step 27 局部修正
Step 28 重新验证
Step 29 输出最终资产和报告
```

这份计划的执行核心可以概括为：

\[
\boxed{
\text{识别}
\rightarrow
\text{检索}
\rightarrow
\text{拆解}
\rightarrow
\text{推理}
\rightarrow
\text{规划}
\rightarrow
\text{Blender MCP 建模}
\rightarrow
\text{装配}
\rightarrow
\text{仿真验证}
\rightarrow
\text{局部修正}
}
\]

最终的研究系统应当让 LLM 像一个能够使用工具的工程师一样工作，而不是只生成一段看起来合理但无法验证的三维模型描述。
