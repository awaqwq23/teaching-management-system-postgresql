# 关系模式与规范化分析

> 本文档为 AI 辅助撰写版本，与同目录下的原骨架文件并存，互不覆盖。文中所有类型、长度与约束均与 `sql/create_tables.sql` 一致。

## 1 E-R 模型到关系模型的转换规则

本次转换采用以下五条规则，均来自课程中的标准做法：

1. 每个实体转换为一个关系模式，实体的标识属性作为主键。
2. 1:N 联系不单独建表，把 1 端的主键作为外键放入 N 端。
3. M:N 联系单独转换为一个关系模式，两端主键的组合作为主键，联系自身的属性一并放入。
4. 多值属性另建关系模式（本设计不存在多值属性，故不适用）。
5. 每个关系模式另加一个代理键作为主键，业务编号保留为唯一候选键；M:N 联系表不再额外加代理键。

关于第 5 条需要说明：若严格按理论，实体主键应取业务编号（如学号）。本设计改用代理键，是因为业务编号在真实教务系统中可能因学制改革、编码重排而变更，而代理键不受影响；同时 `bigint` 比 `varchar` 更窄，作为外键索引效率更高。这一改动不改变函数依赖的实质，只改变键的表示形式。

## 2 关系模式清单

记号：下划线表示主键，斜体表示外键，`→` 前为该模式上成立的函数依赖左部。

### 2.1 院系 DP

DP(<u>department_id</u>, department_code, department_name)

| 属性 | 类型 | 长度/精度 | 值域与约束 |
| --- | --- | --- | --- |
| department_id | bigint identity | 64 位 | 主键 |
| department_code | varchar | 12 | 唯一、非空白 |
| department_name | varchar | 80 | 唯一、非空白 |

### 2.2 学生 ST

ST(<u>student_id</u>, student_no, student_name, *department_id*, email, admission_year)

| 属性 | 类型 | 长度/精度 | 值域与约束 |
| --- | --- | --- | --- |
| student_id | bigint identity | 64 位 | 主键 |
| student_no | varchar | 20 | 唯一、非空白 |
| student_name | varchar | 60 | 非空白 |
| department_id | bigint | 64 位 | 外键 → DP，删除受限，非空 |
| email | varchar | 120 | 可空；非空时唯一且非空白 |
| admission_year | smallint | 16 位 | 2000 至 2100 |

### 2.3 教师 TE

TE(<u>teacher_id</u>, teacher_no, teacher_name, *department_id*)

| 属性 | 类型 | 长度/精度 | 值域与约束 |
| --- | --- | --- | --- |
| teacher_id | bigint identity | 64 位 | 主键 |
| teacher_no | varchar | 20 | 唯一、非空白 |
| teacher_name | varchar | 60 | 非空白 |
| department_id | bigint | 64 位 | 外键 → DP，删除受限，非空 |

### 2.4 课程 CO

CO(<u>course_id</u>, course_code, course_name, credits, *department_id*)

| 属性 | 类型 | 长度/精度 | 值域与约束 |
| --- | --- | --- | --- |
| course_id | bigint identity | 64 位 | 主键 |
| course_code | varchar | 20 | 唯一、非空白 |
| course_name | varchar | 100 | 非空白 |
| credits | numeric | (3,1) | 大于 0 且不超过 10，精度 0.1 |
| department_id | bigint | 64 位 | 外键 → DP，删除受限，非空 |

### 2.5 教学班 TC

TC(<u>class_id</u>, class_code, *course_id*, *teacher_id*, semester, capacity, enrolled_count)

| 属性 | 类型 | 长度/精度 | 值域与约束 |
| --- | --- | --- | --- |
| class_id | bigint identity | 64 位 | 主键 |
| class_code | varchar | 24 | 唯一、非空白 |
| course_id | bigint | 64 位 | 外键 → CO，删除受限，非空 |
| teacher_id | bigint | 64 位 | 外键 → TE，删除受限，非空 |
| semester | varchar | 11 | 形如 `2026-2027-1`，年份连续，季次 1 或 2 |
| capacity | integer | 32 位 | 1 至 500 |
| enrolled_count | integer | 32 位 | 默认 0，0 至 capacity（受控冗余） |

### 2.6 选课 EN

EN(<u>student_id, class_id</u>, enrolled_at, grade)

| 属性 | 类型 | 长度/精度 | 值域与约束 |
| --- | --- | --- | --- |
| student_id | bigint | 64 位 | 复合主键之一，外键 → ST，删除受限 |
| class_id | bigint | 64 位 | 复合主键之一，外键 → TC，删除受限 |
| enrolled_at | timestamptz | 微秒精度 | 默认当前时间 |
| grade | numeric | (5,2) | 可空；非空时 0 至 100 |

## 3 函数依赖分析

### 3.1 语义依据

函数依赖必须由业务语义决定，不能只看字段名。本设计的依据逐条陈述如下：

1. 一名学生有唯一的姓名、唯一的学生院系、唯一的入学年份，因此 `student_id → student_name, department_id, admission_year`。学号是业务唯一标识，故 `student_no →` 上述全部属性。
2. 一名学生只在一个院系就读（转专业按学籍变更处理），因此 `department_id → department_name`，而不是反过来。
3. 一个院系有唯一名称与唯一编码，因此 `department_code → department_name, department_id` 成立。
4. 一门课程有唯一的名称、学分与开课院系，因此 `course_id → course_name, credits, department_id`。同一门课在不同学期可以由不同教师、不同院系开设吗？业务上不允许，课程的开课院系是课程固有属性，故该依赖成立。
5. 一个教学班由“课程 + 教师 + 学期 + 编号 + 容量”构成一次开课事实，因此 `class_id →` 上述全部属性；`class_code →` 同样成立。
6. 关键否定项：`course_id → teacher_id` **不成立**。同一门课程在不同学期由不同教师开设，甚至同一学期有多个平行班，教师由教学班决定。
7. 关键否定项：`semester →` 任何属性都**不成立**。同一学期存在大量教学班。
8. 关键否定项：`(course_id, semester) → class_code` **不成立**。同一门课在同一学期可以开多个平行班，这正是引入教学班实体的意义。
9. 成绩与选课时间依赖“学生 + 教学班”这一组合，单独的学生或单独的教学班都不能决定某条成绩，因此 `(student_id, class_id) → grade, enrolled_at`。
10. 关于可空唯一键的严格性说明：`email` 带唯一约束，可视为“填写时”的候选键，即 `email → student_id` 在 email 非空的子集上成立。由于 NULL 不参与唯一性判定，该依赖不能写成全关系上的函数依赖，分析范式时按“部分子集上的候选键”处理，不影响结论。

### 3.2 各模式的函数依赖集合与候选键

| 模式 | 非平凡函数依赖 | 候选键 | 主属性 | 非主属性 |
| --- | --- | --- | --- | --- |
| DP | department_id → code, name；department_code → id, name；department_name → id, code | department_id、department_code、department_name | 三个键中的全部属性 | 无（三属性互为决定因素） |
| ST | student_id → no, name, dept, email, year；student_no → id, name, dept, email, year；email → id, no, name, dept, year（非空子集） | student_id、student_no、email | 同上 | student_name、department_id、admission_year |
| TE | teacher_id → no, name, dept；teacher_no → id, name, dept | teacher_id、teacher_no | teacher_id、teacher_no | teacher_name、department_id |
| CO | course_id → code, name, credits, dept；course_code → id, name, credits, dept | course_id、course_code | course_id、course_code | course_name、credits、department_id |
| TC | class_id → code, course, teacher, semester, capacity, enrolled_count；class_code → id, course, teacher, semester, capacity, enrolled_count | class_id、class_code | class_id、class_code | class_code 之外的全部属性 |
| EN | (student_id, class_id) → enrolled_at, grade | (student_id, class_id) | student_id、class_id | enrolled_at、grade |

其中 `department_id → department_name`、`course_id → course_name`、`teacher_id → teacher_name` 这三条跨模式的依赖，是分解时最容易被忽略的部分，第 7 节会逐条核对它们是否被保留。

## 4 范式判定

按 1NF → 2NF → 3NF → BCNF 逐级判定，逐模式给出理由。

### 4.1 第一范式（1NF）

所有属性的取值都是不可再分的原子值：

1. 没有数组、集合或嵌套表类型。
2. 没有用逗号或分隔符存储多个值的字段（常见反例是把多门课的选课信息塞进一个“选课情况”字段，本设计用选课表避免）。
3. `semester` 虽然由“起止学年 + 季次”组成，但业务上作为学期标识整体使用，不参与任何拆分计算，且值域受格式约束，因此视为原子值。
4. `email` 允许为 NULL，NULL 与具体值一样是原子的，不构成重复组。

结论：六个模式均满足 1NF。

### 4.2 第二范式（2NF）

2NF 只对复合键有意义。六个模式中只有 EN 使用复合键，其余模式的键都是单属性，单属性键不存在部分依赖问题，自动满足 2NF。

对 EN 的检查：

1. `grade` 是否只依赖 student_id 或只依赖 class_id？不。学生的成绩取决于“该生在该班的修读”，同一学生在不同教学班有不同成绩，同一教学班不同学生成绩不同，因此 grade 完全依赖于组合键。
2. `enrolled_at` 是否可以由 student_id 单独决定？不可以，同一学生多次选课时间不同。
3. 因此不存在非主属性对候选键真子集的依赖。

结论：六个模式均满足 2NF。

### 4.3 第三范式（3NF）

3NF 要求不存在非主属性对候选键的传递函数依赖，即每个非主属性都直接依赖于键，而不是经由其他非主属性间接依赖。

逐模式检查：

1. DP 的三个属性全部是主属性（都是某个候选键的成员），不存在非主属性，故无传递依赖。达到 3NF。
2. ST 的非主属性为 student_name、department_id、admission_year。`department_id` 是外键，也是学生实体自身的属性，不由其他非主属性决定；`student_name` 与 `admission_year` 不由任何其他非主属性决定。未发现 `键 → 非主属性 A → 非主属性 B` 的链。达到 3NF。
3. TE 与 CO 同 ST，非主属性之间没有决定关系。达到 3NF。
4. TC 的非主属性为 course_id、teacher_id、semester、capacity、enrolled_count。是否存在 `class_id → course_id → 其他非主属性`？不存在，因为 course_id 不决定 teacher_id、semester、capacity（同一门课可由不同教师在不同学期开设，且可开多个平行班）。是否存在 `class_code → 某非主属性 → 另一非主属性`？不存在。达到 3NF。
5. EN 的非主属性为 enrolled_at、grade，二者都由组合键唯一决定，且彼此之间没有决定关系（同一成绩可以出现在不同时间）。达到 3NF。

一个需要特别说明的判定：`enrolled_count` 是否造成传递依赖？答案是**否**。函数依赖是 `class_id → enrolled_count`，左部是候选键，属于“键决定非主属性”的正常形态，不构成“键 → 非主属性 → 非主属性”的传递链。但它确实是可以由 EN 聚合计算得到的派生数据，这属于设计冗余问题而非范式问题，见第 5 节。

### 4.4 BCNF

BCNF 要求每个非平凡函数依赖的左部都是超键。各模式的非平凡依赖左部依次为：department_id、department_code、department_name（多个候选键，故都是超键）、student_id、student_no、email、teacher_id、teacher_no、course_id、course_code、class_id、class_code、(student_id, class_id)。全部是超键，因此六个模式均达到 BCNF。

结论：本设计的关系模式全部达到 BCNF，因而必然满足 3NF。结果是理想的，但必须强调这是逐条核对后的结论，而不是直接断言；如果把这六个模式合并成一张宽表，范式会立刻退化，第 6 节用反例说明。

## 5 派生列 enrolled_count 的专项论证

### 5.1 问题的提出

`teaching_classes.enrolled_count` 可以由 `SELECT count(*) FROM enrollments WHERE class_id = ?` 实时得到，属于派生数据。教科书原则是“不存储可推导数据”，因此它是一处设计冗余。本节说明为什么保留，以及保留后如何保证不出现异常。

### 5.2 保留的三条理由

1. 并发控制需要单行原子操作。选课必须回答“还有名额吗”并占位，最优形态是一条语句：

   `UPDATE teaching_classes SET enrolled_count = enrolled_count + 1 WHERE class_id = ? AND enrolled_count < capacity`

   影响行数为 0 即表示名额已满或教学班不存在，数据库的行锁天然保证互斥。若改为实时聚合，就必须先 `SELECT count(*)` 再插入，两条语句之间存在窗口期，并发下必然超卖；或者对父行加显式锁，并配合可串行化隔离级别，实现更复杂、吞吐更低。
2. 该列的一致性由数据库而非程序保证。设计上有三重防护：插入与删除由 BEFORE 触发器同步维护；`CHECK (enrolled_count BETWEEN 0 AND capacity)` 限制取值范围；可延迟约束触发器在事务提交时比对缓存值与真实条数，不一致即抛出异常并拒绝提交。因此“程序忘了更新”或“有人手工改数”都无法落地。
3. 它不破坏范式。如 4.3 节所述，其左部是候选键，不构成传递依赖。

### 5.3 一致性保障与验证

| 防护层 | 机制 | 覆盖的风险 | 验证用例 |
| --- | --- | --- | --- |
| 写入同步 | BEFORE INSERT/DELETE 触发器 | 选课、退课后计数不同步 | `successfulEnrollmentUpdatesRecordAndCounter`、`withdrawalReleasesCapacity` |
| 容量控制 | 带条件的原子 UPDATE | 超卖 | `fullClassRejectsEnrollment`、`concurrentEnrollmentCannotOversellLastSeat` |
| 范围约束 | CHECK (0 至 capacity) | 负数、超容量 | `capacityCannotBeLoweredBelowEnrollmentCount` |
| 提交复核 | CONSTRAINT TRIGGER ... DEFERRABLE INITIALLY DEFERRED | 直接篡改计数 | `directCounterTamperingCannotCommit` |
| 唯一性 | 复合主键 | 重复选课导致重复计数 | `duplicateEnrollmentDoesNotLeakCapacity` |

### 5.4 若不保留该列的代价

| 方案 | 优点 | 缺点 | 适用场景 |
| --- | --- | --- | --- |
| 实时聚合 | 无冗余，绝对一致 | 每次选课与统计都要聚合；并发下需锁父行或提升隔离级别 | 低并发、班级规模小 |
| 保留计数列 + 触发器 | 选课路径最短，统计零成本 | 需维护触发器，写路径有额外开销 | 高并发选课（本项目的场景） |
| 物化视图 | 查询快，逻辑集中 | 刷新时机难控，选课瞬间的一致性无法保证 | 报表型只读场景 |

结论：本项目的瓶颈在选课写入，选择第二方案，并把一致性责任交给数据库。

## 6 未规范化会造成的数据异常

为了说明分解的必要性，把六个模式反规范化成一张选课登记宽表：

SC(sno 学号, sname 姓名, sdno 学生院系号, sdname 学生院系名, clsid 教学班号, cno 课程号, cname 课程名, credit 学分, cdno 课程开课院系号, tno 教师号, tname 教师名, tdno 教师院系号, sem 学期, cap 容量, grade 成绩)

以下异常均可用初始化数据中的真实行说明。初始数据里，学号 S2026001 即“学生01”，属计算机学院；课程 C001 为“数据库系统”，4.0 学分；教学班 CLS2026001 由教师01 讲授，学期 2026-2027-1，容量 30；该生在该班的成绩为 71.00。

### 6.1 插入异常

1. 新增院系“人工智能学院”，此时尚无学生与课程。宽表中没有学号、课程号就无法插入，只能靠 NULL 占位，而 NULL 会污染主键，语义上等于“这个院系不存在”。
2. 新增课程 C011，但本学期尚未开课。同理无法插入，课程目录信息无法独立维护。
3. 新增教学班但尚无学生选课，也无法插入，容量与学期信息无处存放。

### 6.2 删除异常

学生04 在初始数据中只有一条选课记录（教学班 4，成绩待录）。若该生退课，整行被删除，教学班 4 的课程、教师、学期、容量信息随之消失。也就是说，删一条“选课事实”顺手删掉了“开课事实”，这是典型的信息丢失。

### 6.3 更新异常

1. 教学班 CLS2026001 的容量从 30 调整为 40，宽表需要更新该班所有选课行（当前 2 行）。若漏改一行，同一个教学班在表里会同时存在容量 30 与容量 40 两种说法，“在册人数是否超容量”的判断随之失效。
2. 教师01 更名，需要更新其所有授课记录行；漏改则同一教师出现两个姓名。
3. 课程学分由 4.0 调整为 3.5，需要更新所有引用该课程的行，漏改会导致成绩单与培养方案口径不一致。

### 6.4 冗余代价

宽表中院系名、课程名、教师名、学分、学期、容量都在每个选课行重复存储。以十万条选课记录估算，仅教师姓名一项就重复十万次，空间浪费显著，且每次重命名都要全表更新。

以上四类异常共同论证了第 7 节分解的必要性。

## 7 关系分解

### 7.1 分解目标与顺序

从宽表 SC 出发，逐步分解为第 2 节的六个模式。每次只做二元分解，并保证公共属性是其中一侧的超键，这样由判定定理可保证每一步都无损，从而整体无损。

为便于推导，属性使用短名，并把“院系号”按语义拆成三个不同角色：sdno（学生所属院系）、cdno（课程开课院系）、tdno（教师所属院系），避免同名属性混淆。宽表记为 U：

U(sno, sname, sdno, sdname, clsid, cno, cname, credit, cdno, tno, tname, tdno, sem, cap, grade)

函数依赖集 F：

1. sno → sname, sdno
2. sdno → sdname
3. clsid → cno, tno, sem, cap
4. cno → cname, credit, cdno
5. tno → tname, tdno
6. (sno, clsid) → grade

### 7.2 逐步分解

**第一步：拆出学生基本信息。** 取 ST0(sno, sname, sdno, sdname)，其余属性保留在 U1：

U1(clsid, cno, tno, sem, cap, cname, credit, cdno, tname, tdno, sno, grade)

公共属性为 {sno}。在 ST0 中，sno 是候选键（sno → sname, sdno，再由 sdno → sdname），因此 {sno} 是 ST0 的超键，本步无损。函数依赖 1、2 保留在 ST0 中。

**第二步：拆出课程目录。** 取 CO0(cno, cname, credit, cdno)，其余属性保留在 U2：

U2(clsid, cno, tno, sem, cap, tname, tdno, sno, grade)

公共属性为 {cno}，是 CO0 的候选键，本步无损。函数依赖 4 保留在 CO0 中，依赖 3 的左部 clsid 与所需的 cno 仍在 U2 中，未被切断。

**第三步：拆出教师信息。** 取 TE0(tno, tname, tdno)，其余属性保留在 U3：

U3(clsid, cno, tno, sem, cap, sno, grade)

公共属性为 {tno}，是 TE0 的候选键，本步无损。函数依赖 5 保留在 TE0 中。

**第四步：拆出教学班。** 取 TC0(clsid, cno, tno, sem, cap)，其余属性保留在 U4：

U4(sno, clsid, grade)

公共属性为 {clsid}，是 TC0 的候选键，本步无损。函数依赖 3 保留在 TC0 中，依赖 6 完整保留在 U4 中。

**第五步：拆分学生信息的传递依赖。** 把 ST0 拆成 ST(sno, sname, sdno) 与 DP0(sdno, sdname)。公共属性为 {sdno}，是 DP0 的候选键，本步无损。函数依赖 1 保留在 ST 中，依赖 2 保留在 DP0 中。

**第六步：合并等价模式。** 整理得到：DP0 与院系的其余属性合并为 DP，CO0 与 course_code 合并为 CO，TE0 与 teacher_no 合并为 TE，TC0 与 class_code、enrolled_count 合并为 TC，U4 与 enrolled_at 合并为 EN，ST 与 email、admission_year 合并为 ST。

最终结果与第 2 节的六个模式完全一致：

DP(department_id, department_code, department_name)
ST(student_id, student_no, student_name, department_id, email, admission_year)
TE(teacher_id, teacher_no, teacher_name, department_id)
CO(course_id, course_code, course_name, credits, department_id)
TC(class_id, class_code, course_id, teacher_id, semester, capacity, enrolled_count)
EN(student_id, class_id, enrolled_at, grade)

关于第六步中“新增属性”的说明：`course_code`、`teacher_no`、`enrolled_at`、`email`、`admission_year`、`class_code`、`enrolled_count` 等属性在宽表中未参与跨模式的函数依赖推导，它们各自只由所属模式的候选键决定（如 class_id → class_code，student_id → email）。把这类属性加回对应模式不改变公共属性与超键关系，因此不影响无损连接与依赖保持的结论。

### 7.3 无损连接性证明

使用二元分解的判定定理：若 R 分解为 R1 与 R2，且 R1 ∩ R2 是 R1 或 R2 的超键，则该分解是无损连接分解。逐步代入：

| 步骤 | R1 | R2 | R1 ∩ R2 | 是否为某侧超键 | 结论 |
| --- | --- | --- | --- | --- | --- |
| 1 | ST0(sno, sname, sdno, sdname) | U1 | {sno} | 是，sno 为 ST0 候选键 | 无损 |
| 2 | CO0(cno, cname, credit, cdno) | U2 | {cno} | 是，cno 为 CO0 候选键 | 无损 |
| 3 | TE0(tno, tname, tdno) | U3 | {tno} | 是，tno 为 TE0 候选键 | 无损 |
| 4 | TC0(clsid, cno, tno, sem, cap) | U4(sno, clsid, grade) | {clsid} | 是，clsid 为 TC0 候选键 | 无损 |
| 5 | ST(sno, sname, sdno) | DP0(sdno, sdname) | {sdno} | 是，sdno 为 DP0 候选键 | 无损 |

由于每一步都是无损分解，而无损性对分解具有传递性，整体分解必然无损。

**反向验证：错误的分割方式为何不可取。** 若把 U 直接切成“学生部分 ST0(sno, sname, sdno, sdname)”与“其余全部(clsid, cno, ..., grade)”，公共属性集为空。空集不是任何一侧的超键（除非某侧只有一行），连接运算退化为笛卡尔积，学生与选课的对应关系被彻底打散，无法还原原表。这正说明分解必须让公共属性承担“连接桥梁”的角色，而桥梁必须是某一侧的键。

**用具体数据验证无损性。** 以学号 S2026001 为例：分解后 ST 中有 (S2026001, 学生01, D01)，DP 中有 (D01, 计算机学院)，EN 中有 (S2026001, CLS2026001, 71.00) 与 (S2026001, CLS2026009, 91.00)，TC 中有 (CLS2026001, C001, T001, 2026-2027-1, 30, 2)，CO 中有 (C001, 数据库系统, 4.0, D01)，TE 中有 (T001, 教师01, D01)。按原表语义连接回去，恰好得到两行宽表记录（数据库系统 71 分、大学语文 91 分），行数与内容均与原表一致，没有多出行也没有少行。

### 7.4 保持函数依赖性

判定方法：对 F 中的每一条依赖 X → Y，检查是否存在某个子模式同时包含 X 与 Y；若全部满足，则分解保持函数依赖。

| 编号 | 函数依赖 | 承担的成员模式 | 是否保持 |
| --- | --- | --- | --- |
| 1 | sno → sname, sdno | ST | 是 |
| 2 | sdno → sdname | DP | 是 |
| 3 | clsid → cno, tno, sem, cap | TC | 是 |
| 4 | cno → cname, credit, cdno | CO | 是 |
| 5 | tno → tname, tdno | TE | 是 |
| 6 | (sno, clsid) → grade | EN | 是 |

六条依赖全部落在某一子模式内，因此分解保持函数依赖。

需要说明的是，实务中常见两种破坏依赖保持的分解方式，本设计都避开了：

1. 把 course_id 与 teacher_id 从教学班中拆到单独的“授课”表，却把 semester、capacity 留在教学班。此时 `class_id → semester` 与 `class_id → course_id` 分居两表，虽然各自的依赖还在，但“同一教学班的课程与学期必须同属一次开课”这一组合语义无法用函数依赖表达，重建时容易产生错配。
2. 把成绩单独拆成“成绩表”，键只保留 student_id 与 grade。此时 `(student_id, class_id) → grade` 的左部 class_id 丢失，依赖被破坏，同一学生的多门成绩无法区分。

### 7.5 分解结论

1. 六个模式全部达到 BCNF，因此满足 3NF 要求。
2. 分解是无损连接分解，可由五步二元分解逐步证明。
3. 分解保持函数依赖，六条依赖全部有归属。
4. 相比原宽表，消除了 6.1 至 6.3 节列出的全部插入、删除与更新异常。
5. 唯一的派生冗余 `enrolled_count` 已在第 5 节单独论证，并配有数据库级一致性保障。

## 8 完整性约束的归位

规范化只处理函数依赖，完整性约束需要另行归位。本设计的约束分为四类：

| 类别 | 约束内容 | 实现手段 | 与函数依赖的关系 |
| --- | --- | --- | --- |
| 实体完整性 | 六个模式的主键非空且唯一；业务编号唯一 | PRIMARY KEY、UNIQUE | 主键即候选键，是范式判定的基础 |
| 参照完整性 | 学生属院系、课程属院系、教师属院系、教学班属课程与教师、选课属学生与教学班 | FOREIGN KEY，全部 ON DELETE RESTRICT | 外键不决定非主属性，不影响范式 |
| 域完整性 | 学号等非空白、学分 0 至 10、容量 1 至 500、成绩 0 至 100、入学年份 2000 至 2100、学期格式与年份连续 | CHECK | 域约束限制取值，不产生新的函数依赖 |
| 跨行与跨表约束 | 在册人数不超过容量、缓存计数与真实条数一致、选课主键列不可就地修改、批量选课原子性 | 触发器、可延迟约束触发器、事务 | 属业务规则，无法用单一函数依赖表达 |

特别说明 `CHECK (enrolled_count BETWEEN 0 AND capacity)`：这是一条元组级断言，跨两个属性，但不是函数依赖（函数依赖讨论的是“相等则相等”的决定关系，此处讨论的是数值大小关系）。把它与范式分析分开叙述，可以避免“用 CHECK 论证范式”这类常见错误。

## 9 人工修订记录

| 编号 | 修订点 | 常见模型输出的做法 | 存在的问题 | 本设计的处理 |
| --- | --- | --- | --- | --- |
| N1 | 函数依赖的来源 | 仅凭字段名推断，如看到教学班同时有课程号与教师号就断言 course_id → teacher_id | 与业务语义矛盾：同一课程可由不同教师在不同学期开设 | 每条依赖都给出语义陈述，并显式列出三条“不成立”的依赖作为反证 |
| N2 | 对派生列的处理 | 判定 enrolled_count 违反范式，建议直接删除 | 删除后并发占位退化为“先查后插”，必然超卖 | 保留并论证，用触发器 + 延迟约束保证一致，给出三方案代价对比 |
| N3 | 范式结论的给出方式 | 只给“满足 3NF”的结论 | 无法判断推导是否正确，且忽略 BCNF | 逐模式、逐级给出 1NF 至 BCNF 的判定理由 |
| N4 | 分解的证明 | 只列分解结果，声称“无损” | 缺少公共属性为超键的判定 | 五步二元分解逐条验证，并给出一个反例说明错误分割为何有损 |
| N5 | 可空唯一键 | 认为 email 是全关系上的候选键 | NULL 不参与唯一性判定，该依赖只在非空子集成立 | 明确标注为“非空子集上的候选键”，不影响范式结论 |
| N6 | 学期字段 | 认为 semester 可作为教学班候选键的一部分 | 同一课程同一学期存在平行班，该组合不是候选键 | 在 3.1 节第 8 条给出显式否定 |
