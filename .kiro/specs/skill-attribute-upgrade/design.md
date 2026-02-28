# 设计文档：技能属性升级系统

## 概述

本设计在现有"大鱼吃小鱼"游戏的单HTML文件架构上，增加经验值/等级系统、技能点分配机制和属性加成计算。设计原则是最小化改动，在现有 `Entity` / `Player` 类基础上扩展，保持单文件结构不变。

核心设计思路：
- 复用现有的 `eat()` 方法作为经验值来源，食物的 `val` 值同时作为经验值
- 在 `Player` 类上新增等级、经验值、技能点、属性加成字段
- 重写 `updateStats()` 方法，使最终属性 = 基础属性 + 加成属性
- 新增 HTML/CSS 属性面板覆盖层，用于技能点分配
- 游戏暂停/恢复通过控制 `gameRunning` 标志实现

## 架构

```mermaid
graph TD
    A[玩家吃食物/敌人] --> B[eat方法: 累加stomach + 累加EXP]
    B --> C{EXP >= 升级阈值?}
    C -->|是| D[等级+1, 技能点+1, 重置EXP进度]
    D --> E[暂停游戏, 显示属性面板]
    E --> F[玩家分配技能点]
    F --> G{还有未分配点数?}
    G -->|是| F
    G -->|否| H[关闭面板, 恢复游戏]
    C -->|否| I[继续游戏]
    H --> I
    
    J[updateStats方法] --> K[基础属性 = 体型 × 系数]
    J --> L[加成属性 = 技能点 × 每点加成值]
    K --> M[最终属性 = 基础 + 加成]
    L --> M
```

## 组件与接口

### 1. 等级系统（集成在 Player 类中）

扩展 `Player` 类，新增以下字段和方法：

```javascript
// Player 类新增字段
this.level = 1;           // 当前等级
this.exp = 0;             // 当前经验值
this.skillPoints = 0;     // 未分配技能点

// 新增方法
Player.prototype.addExp = function(amount) {
    // 累加经验值，检查是否升级
}

Player.prototype.getExpToNextLevel = function() {
    // 返回当前等级升级所需总经验值
    // 公式: 50 + (level - 1) * 30
}
```

升级阈值公式：`expNeeded = 50 + (level - 1) * 30`
- 1级→2级: 50 EXP
- 2级→3级: 80 EXP
- 3级→4级: 110 EXP
- 以此类推，线性递增

### 2. 技能点属性加成（集成在 Player 类中）

```javascript
// Player 类新增字段
this.bonusPoints = { hp: 0, atk: 0, def: 0, spd: 0 };

// 每点加成常量（添加到 CONFIG）
CONFIG.pointBonusHp = 15;    // 每点HP加成
CONFIG.pointBonusAtk = 3;    // 每点ATK加成
CONFIG.pointBonusDef = 2;    // 每点DEF加成
CONFIG.pointBonusSpd = 0.3;  // 每点SPD加成
```

### 3. 属性计算（重写 Player.updateStats）

```javascript
Player.prototype.updateStats = function() {
    // 基础属性（体型派生，与现有逻辑一致）
    let baseAtk = Math.floor(this.radius * CONFIG.atkMultiplier);
    let baseDef = Math.floor(this.radius * CONFIG.defMultiplier);
    let baseMaxHp = Math.floor(this.radius * 10);

    // 加成属性（技能点派生）
    let bonusAtk = this.bonusPoints.atk * CONFIG.pointBonusAtk;
    let bonusDef = this.bonusPoints.def * CONFIG.pointBonusDef;
    let bonusMaxHp = this.bonusPoints.hp * CONFIG.pointBonusHp;
    let bonusSpd = this.bonusPoints.spd * CONFIG.pointBonusSpd;

    // 最终属性
    this.atk = baseAtk + bonusAtk;
    this.def = baseDef + bonusDef;
    let oldMaxHp = this.maxHp;
    this.maxHp = baseMaxHp + bonusMaxHp;
    
    // HP同比例调整
    if (oldMaxHp > 0) {
        this.hp = Math.floor(this.hp * (this.maxHp / oldMaxHp));
    }
    this.hp = Math.min(this.hp, this.maxHp);

    // 速度
    this.moveSpeed = CONFIG.baseSpeed + bonusSpd;
}
```

### 4. 属性面板 UI

新增 HTML 覆盖层，在升级时显示：

```html
<div id="skillPanel" style="display:none;">
    <h3>升级! 分配技能点 (<span id="spRemain">0</span>)</h3>
    <div class="skill-row">
        <span>HP (+15/点)</span>
        <span id="spHp">0</span>
        <button onclick="allocate('hp')">+</button>
    </div>
    <!-- ATK, DEF, SPD 同理 -->
</div>
```

面板逻辑：
- 升级时设置 `gameRunning = false`，显示面板
- 每次点击 `+` 按钮：`skillPoints--`，对应 `bonusPoints[attr]++`，调用 `updateStats()`
- 当 `skillPoints === 0` 时：隐藏面板，设置 `gameRunning = true`，恢复游戏循环

### 5. eat() 方法修改

在现有 `eat()` 方法中增加经验值累加：

```javascript
Player.prototype.eat = function(xp) {
    this.stomach += xp;
    this.isDigesting = true;
    this.digestTimer += xp * 2;
    ui.digestBox.style.opacity = "1";
    
    // 新增：累加经验值
    this.addExp(xp);
}
```

### 6. 移动速度应用

修改 `Player.update()` 中的移动逻辑，使用 `this.moveSpeed` 替代硬编码的 `CONFIG.baseSpeed`：

```javascript
let moveSpeed = this.moveSpeed; // 替代原来的 CONFIG.baseSpeed
if (this.isDigesting) moveSpeed *= CONFIG.digestSlowDown;
```

## 数据模型

### Player 扩展字段

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| level | number | 1 | 当前等级 |
| exp | number | 0 | 当前经验值 |
| skillPoints | number | 0 | 未分配技能点 |
| bonusPoints.hp | number | 0 | HP属性已分配点数 |
| bonusPoints.atk | number | 0 | ATK属性已分配点数 |
| bonusPoints.def | number | 0 | DEF属性已分配点数 |
| bonusPoints.spd | number | 0 | SPD属性已分配点数 |
| moveSpeed | number | 5 | 当前移动速度（基础+加成） |

### CONFIG 新增常量

| 常量 | 值 | 说明 |
|------|-----|------|
| pointBonusHp | 15 | 每技能点HP加成 |
| pointBonusAtk | 3 | 每技能点ATK加成 |
| pointBonusDef | 2 | 每技能点DEF加成 |
| pointBonusSpd | 0.3 | 每技能点SPD加成 |
| expBase | 50 | 1级升级所需基础经验值 |
| expPerLevel | 30 | 每级递增经验值 |

### 升级阈值表（示例）

| 等级 | 升级所需EXP | 累计EXP |
|------|------------|---------|
| 1→2 | 50 | 50 |
| 2→3 | 80 | 130 |
| 3→4 | 110 | 240 |
| 4→5 | 140 | 380 |
| 5→6 | 170 | 550 |


## 正确性属性

*正确性属性是指在系统所有有效执行中都应成立的特征或行为——本质上是关于系统应该做什么的形式化陈述。属性是人类可读规范与机器可验证正确性保证之间的桥梁。*

以下属性基于需求文档中的验收标准推导而来，经过冗余分析合并后保留具有独立验证价值的属性。

### 属性 1：经验值累加正确性

*对于任意*食物营养值序列，玩家吃掉每个食物后，累计经验值应等于所有已吃食物营养值之和（对升级重置取模后的当前等级内经验值）。

**验证需求: 1.1**

### 属性 2：升级与技能点奖励

*对于任意*经验值增量，当玩家累计经验值达到或超过当前等级的升级阈值时，玩家等级应恰好增加1级，且未分配技能点应恰好增加1点。

**验证需求: 1.2, 1.4**

### 属性 3：升级阈值严格递增

*对于任意*两个等级 L1 < L2，等级 L2 的升级所需经验值应严格大于等级 L1 的升级所需经验值。

**验证需求: 1.3**

### 属性 4：技能点分配守恒

*对于任意*属性类型和分配前状态，执行一次技能点分配后，未分配技能点应减少1，目标属性已分配点数应增加1，其他属性已分配点数应保持不变。

**验证需求: 2.2**

### 属性 5：最终属性计算公式

*对于任意*鱼体型半径和任意技能点分配组合（hp, atk, def, spd），最终属性应满足：
- ATK = floor(radius × atkMultiplier) + bonusPoints.atk × pointBonusAtk
- DEF = floor(radius × defMultiplier) + bonusPoints.def × pointBonusDef
- maxHP = floor(radius × 10) + bonusPoints.hp × pointBonusHp
- moveSpeed = baseSpeed + bonusPoints.spd × pointBonusSpd

**验证需求: 3.1, 3.3, 3.4, 3.5, 3.6**

### 属性 6：HP同比例调整

*对于任意*当前HP值和当前maxHP值，当maxHP因技能点分配或体型增长而变化时，当前HP应按 `newHp = floor(oldHp × (newMaxHp / oldMaxHp))` 调整，且不超过新的maxHP。

**验证需求: 3.2**

## 错误处理

| 场景 | 处理方式 |
|------|----------|
| 技能点为0时点击分配按钮 | 忽略操作，不做任何改变 |
| 经验值溢出（一次吃到大量经验） | 支持连续升级，循环检查阈值直到经验值不足以再升级 |
| 属性面板显示时玩家死亡 | 关闭面板，显示游戏结束界面 |
| 负数或零值食物 | 忽略，不累加经验值 |

## 测试策略

### 双重测试方法

本功能采用单元测试与属性测试相结合的方式：

- **单元测试**：验证具体示例、边界条件和错误处理
  - 升级阈值的具体数值验证
  - 技能点为0时的分配操作
  - 连续多次升级的场景
  - UI面板的显示/隐藏状态

- **属性测试**：验证跨所有输入的通用属性
  - 使用 [fast-check](https://github.com/dubzzz/fast-check) 作为属性测试库
  - 每个属性测试至少运行100次迭代
  - 每个测试用注释标注对应的设计文档属性编号

### 属性测试标注格式

```javascript
// Feature: skill-attribute-upgrade, Property 1: 经验值累加正确性
// Feature: skill-attribute-upgrade, Property 2: 升级与技能点奖励
// ...
```

### 测试文件结构

由于游戏是单HTML文件，测试需要提取核心逻辑函数为可测试的纯函数：
- `getExpToNextLevel(level)` — 纯函数，可直接测试
- `calculateStats(radius, bonusPoints)` — 提取为纯函数进行测试
- `allocatePoint(skillPoints, bonusPoints, attr)` — 提取为纯函数进行测试
- `addExp(currentExp, currentLevel, amount)` — 提取为纯函数进行测试

测试文件使用独立的 `.test.js` 文件，通过 Node.js 环境运行 fast-check 属性测试。
