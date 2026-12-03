# 实体属性表及联系说明

> 本文档为 AI 辅助撰写版本，与同目录下的原骨架文件和 `E-R图.png` 并存，互不覆盖。属性类型与约束均取自 `sql/create_tables.sql`，与实现保持一致。

## 1 建模约定

1. 实体用矩形表示，联系用连线加基数标记表示，属性列在实体框内。
2. 每个实体设置一个代理主键（`bigint GENERATED ALWAYS AS IDENTITY`），同时保留业务编号作为候选键并加唯一约束。理由是业务编号可能因历史原因变更（如学号重排、院系代码调整），代理键不受影响，且作为外键更窄、更稳定。
3. 可空性按业务语义确定：确实可能缺失的属性（如邮箱、成绩）允许为空；描述实体身份的属性一律非空。
4. 值域约束写在属性说明中，落到数据库时统一用 CHECK 实现。
5. 派生数据原则上不建属性，唯一例外是在册人数（见第 6 节与逻辑设计文档）。

## 2 实体与候选键总表

| 实体 | 中文名 | 候选键 | 选定主键 | 选定理由 |
| --- | --- | --- | --- | --- |
| departments | 院系 | department_id、department_code、department_name | department_id | 名称可能调整（如学院更名），编码可能随机构改革变化，代理键稳定 |
| students | 学生 | student_id、student_no、email（非空时） | student_id | 学号是业务唯一键但会出现在大量表与对外接口中，代理键避免级联改动 |
| teachers | 教师 | teacher_id、teacher_no | teacher_id | 同上 |
| courses | 课程 | course_id、course_code | course_id | 课程编号可能随培养方案改版重排 |
| teaching_classes | 教学班 | class_id、class_code | class_id | 教学班编号按学期生成，代理键避免格式耦合 |
| enrollments | 选课记录 | (student_id, class_id) | (student_id, class_id) | 业务主键即全部候选键，无需代理键；复合主键天然阻止重复选课 |

说明：`email` 之所以可作候选键，是因为它带唯一约束；但它在业务上允许为空，而空值不参与唯一性判定，因此只作为“填写时的候选键”记录，不作为主键候选。

## 3 实体属性明细

### 3.1 院系 departments

| 属性 | 含义 | 类型 | 可空 | 值域与约束 |
| --- | --- | --- | --- | --- |
| department_id | 院系代理主键 | bigint identity | 否 | 主键，自增 |
| department_code | 院系编码 | varchar(12) | 否 | 唯一，非空白字符串 |
| department_name | 院系名称 | varchar(80) | 否 | 唯一，非空白字符串 |

### 3.2 学生 students

| 属性 | 含义 | 类型 | 可空 | 值域与约束 |
| --- | --- | --- | --- | --- |
| student_id | 学生代理主键 | bigint identity | 否 | 主键，自增 |
| student_no | 学号 | varchar(20) | 否 | 唯一，非空白字符串 |
| student_name | 姓名 | varchar(60) | 否 | 非空白字符串 |
| department_id | 所属院系 | bigint | 否 | 外键指向 departments，删除受限 |
| email | 电子邮箱 | varchar(120) | 是 | 非空时唯一；不允许空白字符串 |
| admission_year | 入学年份 | smallint | 否 | 2000 至 2100 |

### 3.3 教师 teachers

| 属性 | 含义 | 类型 | 可空 | 值域与约束 |
| --- | --- | --- | --- | --- |
| teacher_id | 教师代理主键 | bigint identity | 否 | 主键，自增 |
| teacher_no | 工号 | varchar(20) | 否 | 唯一，非空白字符串 |
| teacher_name | 姓名 | varchar(60) | 否 | 非空白字符串 |
| department_id | 所属院系 | bigint | 否 | 外键指向 departments，删除受限 |

### 3.4 课程 courses

| 属性 | 含义 | 类型 | 可空 | 值域与约束 |
| --- | --- | --- | --- | --- |
| course_id | 课程代理主键 | bigint identity | 否 | 主键，自增 |
| course_code | 课程编号 | varchar(20) | 否 | 唯一，非空白字符串 |
| course_name | 课程名称 | varchar(100) | 否 | 非空白字符串 |
| credits | 学分 | numeric(3,1) | 否 | 大于 0 且不超过 10，精度 0.1 |
| department_id | 开课院系 | bigint | 否 | 外键指向 departments，删除受限 |

### 3.5 教学班 teaching_classes

| 属性 | 含义 | 类型 | 可空 | 值域与约束 |
| --- | --- | --- | --- | --- |
| class_id | 教学班代理主键 | bigint identity | 否 | 主键，自增 |
| class_code | 教学班编号 | varchar(24) | 否 | 唯一，非空白字符串 |
| course_id | 所授课程 | bigint | 否 | 外键指向 courses，删除受限 |
| teacher_id | 授课教师 | bigint | 否 | 外键指向 teachers，删除受限 |
| semester | 学期 | varchar(11) | 否 | 形如 `2026-2027-1`，两学年连续，季次为 1 或 2 |
| capacity | 容量上限 | integer | 否 | 1 至 500 |
| enrolled_count | 在册人数 | integer | 否 | 默认 0，取值 0 至 capacity；受控冗余，见第 6 节 |

### 3.6 选课记录 enrollments（多对多联系转化）

| 属性 | 含义 | 类型 | 可空 | 值域与约束 |
| --- | --- | --- | --- | --- |
| student_id | 选课学生 | bigint | 否 | 复合主键之一，外键指向 students，删除受限 |
| class_id | 所选教学班 | bigint | 否 | 复合主键之一，外键指向 teaching_classes，删除受限 |
| enrolled_at | 选课时间 | timestamptz | 否 | 默认当前时间，用于审计 |
| grade | 成绩 | numeric(5,2) | 是 | 0 至 100；为空表示待录，与 0 分区分 |

## 4 联系说明

| 编号 | 联系 | 参与实体 | 基数 | 参与可选性 | 联系属性 | 实现方式 |
| --- | --- | --- | --- | --- | --- | --- |
| L1 | 归属（院系—学生） | departments、students | 1:N | 学生侧全参与，院系侧部分参与 | 无 | students.department_id 外键 |
| L2 | 归属（院系—教师） | departments、teachers | 1:N | 教师侧全参与，院系侧部分参与 | 无 | teachers.department_id 外键 |
| L3 | 开设（院系—课程） | departments、courses | 1:N | 课程侧全参与，院系侧部分参与 | 无 | courses.department_id 外键 |
| L4 | 授课（教师—教学班） | teachers、teaching_classes | 1:N | 教学班侧全参与，教师侧部分参与 | 无 | teaching_classes.teacher_id 外键 |
| L5 | 开课（课程—教学班） | courses、teaching_classes | 1:N | 教学班侧全参与，课程侧部分参与 | 无 | teaching_classes.course_id 外键 |
| L6 | 选课（学生—教学班） | students、teaching_classes | M:N | 学生侧部分参与（可未选课），教学班侧部分参与（可无人选） | grade、enrolled_at | 独立关系表 enrollments，复合主键 |

### 4.1 关于“全参与”的判定依据

1. 学生必须归属院系：转专业期间可能短暂“待定”，但业务上仍需挂靠一个院系，因此建模为非空外键。
2. 课程必须有开课院系：否则院系统计会出现“无主课程”，口径失效。
3. 教学班必须有课程与教师：教学班是“某教师开某课”的实例，缺一不可。
4. 学生可以不选任何课：新生未开选课权限时即为此状态，因此学生侧为部分参与，不设“必须至少选一门”的约束。

### 4.2 关于基数的判定依据

1. 一名学生同一时刻只在一个院系，故 L1 为 1:N 而非 M:N；学生的转专业历史属于学籍沿革，未纳入本次范围（见需求文档 Q6）。
2. 一门课程可以开设多个教学班（不同学期、不同教师、同一学期多个平行班），故 L5 为 1:N，且不在 `(course_id, semester)` 上加唯一约束，否则无法开设平行班。
3. 一名教师可以为多门课程开课，因此 L4 为 1:N；课程与教师之间不建立直接联系，具体授课关系由教学班承载。
4. 学生与教学班之间是多对多：一名学生可选多个教学班，一个教学班有多名学生，且该联系带有成绩与选课时间两个属性，必须转为独立关系表。

## 5 为什么把“教学班”建成实体

这是本设计中最关键的一处取舍，四个候选方案对比如下。

| 方案 | 结构 | 优点 | 缺点 | 结论 |
| --- | --- | --- | --- | --- |
| A | 学生直接多对多选课程 | 表结构最简单 | 无法表达学期、授课教师、容量；同一门课重修只能覆盖原成绩 | 淘汰 |
| B | 课程与教师建多对多联系，选课挂在课程上 | 能表达“谁教这门课” | 联系上无法再挂容量与学期；同一课程同一学期的平行班无法区分；选课无法定位到具体授课者 | 淘汰 |
| C | 教学班作为实体，同时挂课程与教师 | 学期、教师、容量、在册人数都有归属；选课粒度精确到班；重修天然支持 | 多一张表，查询需多一次连接 | 采用 |
| D | 教学班 + 单独的开课计划表 | 可进一步表达培养方案 | 本次业务无培养方案需求，属过度设计 | 暂不采用 |

结论：方案 C 既满足“至少一个多对多联系”的要求，又把学期、容量等属于“一次开课”的事实放在正确的粒度上，避免了这些属性在选课记录中重复存储。

## 6 联系属性的处理与冗余核查

### 6.1 联系属性

1. `grade`（成绩）属于选课联系：成绩随“某学生修读某教学班”这一事实存在，既不依赖学生单独存在，也不依赖教学班单独存在。若把成绩放进学生表则违反 1NF（需要多值列），放进课程表则无法区分同一课程的不同修读记录。
2. `enrolled_at`（选课时间）同样属于选课联系，用于审计与后续的退课窗口判断。
3. `capacity`（容量）不属于选课联系，而属于教学班：它约束的是“这个班能收多少人”，与具体学生无关。

### 6.2 冗余与遗漏核查

| 核查项 | 结论 | 依据 |
| --- | --- | --- |
| 是否存在重复实体 | 否 | 院系、学生、教师、课程、教学班五类对象语义互不重叠 |
| 是否存在 1:1 联系 | 否 | 业务中没有一对一关系，未强行制造 |
| 是否遗漏多对多联系 | 否 | 学生—教学班已识别为 M:N 并转为关系表 |
| 联系属性是否放错位置 | 否 | 成绩、选课时间在联系上；容量在实体上 |
| 是否存在多值属性 | 否 | 无数组、无逗号串；若未来需要“学生电话”“课程先修”应另建表 |
| 是否存在派生属性 | 是，仅一处 | `teaching_classes.enrolled_count` 可由选课记录聚合得到，理由见 6.3 |
| 是否重复存储业务属性 | 接近但可控 | 教学班同时存 course_id 与 teacher_id 是必要的，因为二者构成“一次开课”的事实，不属于冗余 |

### 6.3 关于 enrolled_count 的受控冗余

严格按“不存储可推导数据”的原则，在册人数应由 `COUNT(*)` 实时计算。本设计仍保留该列，原因有三点：

1. 并发控制需要单行原子更新：选课时的占位操作必须是 `UPDATE teaching_classes SET enrolled_count = enrolled_count + 1 WHERE class_id = ? AND enrolled_count < capacity`，一条语句即可完成“判断 + 占位”，无需额外加锁。若改为实时聚合，则必须锁父行或提升隔离级别，代价更高。
2. 该列的一致性有数据库级保障：插入与删除由触发器维护，提交时由可延迟约束触发器复核真实条数，另有 CHECK 约束限制取值范围，直接篡改无法通过提交。
3. 它不引入新的函数依赖问题：`class_id → enrolled_count` 的左部已是主键，不影响范式判定（详见逻辑设计文档第 5 节）。

代价是写入路径多了一次触发器开销，并需要额外维护两段 PL/pgSQL 逻辑；这部分代价已在测试中覆盖（计数篡改、容量下调、并发抢课三个用例）。

## 7 E-R 图

图形文件见同目录 `E-R图.png`。该图采用“实体框 + 属性 + 基数标记”的表格化画法，与 Chen 记法的实体矩形、联系菱形、属性椭圆一一对应：连线上的 1:N 与 M:N 标注即联系的基数，选课框内的 grade 与 enrolled_at 即联系属性。

下图给出等价的 Mermaid 源码，便于后续修改后重新出图。

```mermaid
erDiagram
    departments ||--o{ students : "L1 归属"
    departments ||--o{ teachers : "L2 归属"
    departments ||--o{ courses : "L3 开设"
    courses ||--o{ teaching_classes : "L5 开课"
    teachers ||--o{ teaching_classes : "L4 授课"
    students ||--o{ enrollments : "L6 选课"
    teaching_classes ||--o{ enrollments : "L6 被选"

    departments {
        bigint department_id PK
        varchar department_code UK
        varchar department_name UK
    }
    students {
        bigint student_id PK
        varchar student_no UK
        varchar student_name
        bigint department_id FK
        varchar email UK
        smallint admission_year
    }
    teachers {
        bigint teacher_id PK
        varchar teacher_no UK
        varchar teacher_name
        bigint department_id FK
    }
    courses {
        bigint course_id PK
        varchar course_code UK
        varchar course_name
        numeric credits
        bigint department_id FK
    }
    teaching_classes {
        bigint class_id PK
        varchar class_code UK
        bigint course_id FK
        bigint teacher_id FK
        varchar semester
        integer capacity
        integer enrolled_count
    }
    enrollments {
        bigint student_id PK_FK
        bigint class_id PK_FK
        timestamptz enrolled_at
        numeric grade
    }
```

说明：Mermaid 的 `erDiagram` 只能表达 1:1、1:N、M:N 三种基数，无法表达参与可选性，因此在图中仅标注基数，可选性以本文第 4 节的表格为准。

## 8 与业务规则的对应

| 需求规则 | 落地位置 |
| --- | --- |
| R01、R03、R04 | students 的实体属性与值域 |
| R02、R05、R07 | L1、L2、L3 的参照完整性 |
| R06、R10、R11 | courses.credits、teaching_classes.capacity 与 enrolled_count 的值域 |
| R08、R09 | teaching_classes 的唯一键与学期值域 |
| R12 | enrollments 的复合主键（M:N 转化的直接结果） |
| R14、R15、R23 | enrollments 的联系属性 grade、enrolled_at |
| R16、R17、R24 | 各外键的删除策略 |
| R18 | enrollments 主键列不可更动的约束 |
| R19、R20、R22 | enrollments 与 teaching_classes 之间的事务性约束 |

## 9 人工修订记录

| 编号 | 修订点 | 初始设想 | 问题 | 最终方案 |
| --- | --- | --- | --- | --- |
| E1 | 选课粒度 | 学生与课程多对多 | 无法表达学期、教师、容量，重修会覆盖旧成绩 | 引入教学班实体，选课挂在教学班（方案 C） |
| E2 | 课程与教师关系 | 单独建“授课”多对多 | 与教学班重复，且容量、学期无处安放 | 不建直接联系，授课关系由教学班承载 |
| E3 | 成绩位置 | 作为学生属性，按课程分列 | 列数不确定，违反 1NF | 作为选课联系属性 |
| E4 | 在册人数 | 实时 `COUNT(*)` | 热点班级统计代价高，并发占位无法原子化 | 保留受控冗余列并加双重校验 |
| E5 | 学期表示 | 自由文本 | 写法不统一，统计口径分裂 | 受控格式 + 连续性校验 |
| E6 | 主键策略 | 全部使用业务编号 | 编号变更会牵连多表 | 代理主键 + 业务唯一键 |
