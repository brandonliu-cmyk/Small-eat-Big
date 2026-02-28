# 设计文档：手机触屏操作适配

## 概述

本设计将大鱼吃小鱼 HTML5 Canvas 游戏从纯鼠标键盘操作适配为支持手机触屏操作。核心改动包括：在 Canvas 上方叠加虚拟摇杆和加速按钮的 HTML 控件层，实现多点触控输入管理，以及强制横屏显示。所有代码保持在单个 `index.html` 文件中。

设计原则：
- 触摸控件通过 HTML/CSS 绝对定位实现，不在 Canvas 上绘制，避免影响游戏渲染性能
- 输入管理器统一抽象鼠标和触摸输入，游戏核心逻辑（Player.update）无需修改
- 通过 Touch.identifier 实现多点触控，确保摇杆和加速按钮可同时操作

## 架构

```mermaid
graph TD
    subgraph 输入层
        A[鼠标事件] --> D[Input_Manager]
        B[触摸事件] --> D
    end

    subgraph 控件层
        E[虚拟摇杆 Joystick]
        F[加速按钮 Sprint_Button]
    end

    B --> E
    B --> F
    E --> D
    F --> D

    D --> G[mouse.worldX / mouse.worldY]
    D --> H[player.isSprinting]

    G --> I[Player.update 移动逻辑]
    H --> I

    subgraph 横屏管理
        J[Screen Orientation API]
        K[竖屏提示层]
        L[resize 事件处理]
    end

    J --> L
    L --> E
    L --> F
```

整体架构分为三层：
1. **输入层**：统一处理鼠标和触摸事件，输出标准化的移动方向和冲刺状态
2. **控件层**：虚拟摇杆和加速按钮的 UI 渲染与触摸交互
3. **横屏管理**：设备方向检测、提示和布局自适应

关键设计决策：
- 虚拟摇杆通过修改 `mouse.worldX` / `mouse.worldY` 来驱动鱼的移动，复用现有的 Player.update 移动逻辑，无需修改游戏核心代码
- 加速按钮直接设置 `player.isSprinting`，与现有鼠标左键逻辑完全一致
- 触摸控件使用 HTML div 元素而非 Canvas 绘制，利用 CSS 实现半透明、动画等视觉效果

## 组件与接口

### 1. 设备检测工具函数

```javascript
function isTouchDevice() {
    return ('ontouchstart' in window) || (navigator.maxTouchPoints > 0);
}
```

用于判断是否显示触摸控件。在页面加载时调用一次，决定是否创建控件层。

### 2. 虚拟摇杆（Joystick）

**HTML 结构**：
```html
<div id="joystickContainer">
    <div id="joystickBase">
        <div id="joystickThumb"></div>
    </div>
</div>
```

**状态**：
```javascript
const joystick = {
    active: false,          // 是否正在操作
    touchId: null,          // 绑定的触摸点 identifier
    baseX: 0,              // 底座中心 X（屏幕坐标）
    baseY: 0,              // 底座中心 Y（屏幕坐标）
    thumbX: 0,             // 摇杆头当前 X 偏移
    thumbY: 0,             // 摇杆头当前 Y 偏移
    angle: 0,              // 当前方向角度（弧度）
    magnitude: 0,          // 偏移量（0~1 归一化）
    baseRadius: 60,        // 底座半径
    thumbRadius: 25,        // 摇杆头半径
};
```

**核心逻辑**：
```javascript
function updateJoystick(touchX, touchY) {
    let dx = touchX - joystick.baseX;
    let dy = touchY - joystick.baseY;
    let dist = Math.hypot(dx, dy);
    let maxDist = joystick.baseRadius;

    if (dist > maxDist) {
        dx = (dx / dist) * maxDist;
        dy = (dy / dist) * maxDist;
        dist = maxDist;
    }

    joystick.thumbX = dx;
    joystick.thumbY = dy;
    joystick.angle = Math.atan2(dy, dx);
    joystick.magnitude = dist / maxDist;

    // 将摇杆方向转换为世界坐标，驱动鱼的移动
    let moveDistance = 200 * joystick.magnitude;
    mouse.worldX = player.x + Math.cos(joystick.angle) * moveDistance;
    mouse.worldY = player.y + Math.sin(joystick.angle) * moveDistance;
}

function resetJoystick() {
    joystick.active = false;
    joystick.touchId = null;
    joystick.thumbX = 0;
    joystick.thumbY = 0;
    joystick.magnitude = 0;
    // 更新 DOM：摇杆头回到中心
    updateJoystickDOM();
}
```

### 3. 加速按钮（Sprint_Button）

**HTML 结构**：
```html
<div id="sprintButton">⚡</div>
```

**状态**：
```javascript
const sprintBtn = {
    active: false,
    touchId: null,
    element: null,  // DOM 引用
};
```

**核心逻辑**：
```javascript
function sprintButtonDown(touchId) {
    sprintBtn.active = true;
    sprintBtn.touchId = touchId;
    if (player && !player.dead) player.isSprinting = true;
    sprintBtn.element.classList.add('pressed');
}

function sprintButtonUp() {
    sprintBtn.active = false;
    sprintBtn.touchId = null;
    if (player) player.isSprinting = false;
    sprintBtn.element.classList.remove('pressed');
}
```

### 4. 多点触控输入管理器

触摸事件处理的核心是通过 `Touch.identifier` 将每个触摸点绑定到对应的控件：

```javascript
function handleTouchStart(e) {
    e.preventDefault();
    for (let touch of e.changedTouches) {
        let x = touch.clientX;
        let y = touch.clientY;

        // 判断触摸点落在哪个控件区域
        if (isInJoystickArea(x, y) && joystick.touchId === null) {
            joystick.touchId = touch.identifier;
            joystick.active = true;
            updateJoystick(x, y);
        } else if (isInSprintButtonArea(x, y) && sprintBtn.touchId === null) {
            sprintButtonDown(touch.identifier);
        }
    }
}

function handleTouchMove(e) {
    e.preventDefault();
    for (let touch of e.changedTouches) {
        if (touch.identifier === joystick.touchId) {
            updateJoystick(touch.clientX, touch.clientY);
        }
        // 加速按钮不需要处理 move
    }
}

function handleTouchEnd(e) {
    for (let touch of e.changedTouches) {
        if (touch.identifier === joystick.touchId) {
            resetJoystick();
        }
        if (touch.identifier === sprintBtn.touchId) {
            sprintButtonUp();
        }
    }
}
```

**区域判断**：
```javascript
function isInJoystickArea(x, y) {
    let dx = x - joystick.baseX;
    let dy = y - joystick.baseY;
    return Math.hypot(dx, dy) <= joystick.baseRadius * 2;
}

function isInSprintButtonArea(x, y) {
    let rect = sprintBtn.element.getBoundingClientRect();
    return x >= rect.left && x <= rect.right && y >= rect.top && y <= rect.bottom;
}
```

### 5. 横屏管理

```javascript
function setupLandscapeMode() {
    // 尝试使用 Screen Orientation API 锁定横屏
    if (screen.orientation && screen.orientation.lock) {
        screen.orientation.lock('landscape').catch(() => {
            // API 不可用时回退到提示方式
        });
    }

    // 监听方向变化
    window.addEventListener('orientationchange', handleOrientationChange);
    window.addEventListener('resize', handleOrientationChange);

    // 初始检查
    handleOrientationChange();
}

function handleOrientationChange() {
    let isPortrait = window.innerHeight > window.innerWidth;
    let overlay = document.getElementById('landscapeOverlay');

    if (isPortrait && isTouchDevice()) {
        overlay.style.display = 'flex';
    } else {
        overlay.style.display = 'none';
        // 重新计算控件位置
        updateControlPositions();
    }

    // 更新 Canvas 尺寸
    w = canvas.width = window.innerWidth;
    h = canvas.height = window.innerHeight;
}
```

**竖屏提示层 HTML**：
```html
<div id="landscapeOverlay">
    <div class="rotate-hint">
        <span class="rotate-icon">📱</span>
        <p>请旋转设备至横屏模式</p>
    </div>
</div>
```

### 6. 控件位置自适应

```javascript
function updateControlPositions() {
    let vw = window.innerWidth;
    let vh = window.innerHeight;

    // 摇杆：左下方，距左 15%，距底 20%
    joystick.baseX = vw * 0.15;
    joystick.baseY = vh * 0.80;

    // 加速按钮：右下方，距右 10%，距底 20%
    let sprintX = vw * 0.90;
    let sprintY = vh * 0.80;

    // 更新 DOM 位置
    let joystickEl = document.getElementById('joystickContainer');
    joystickEl.style.left = (joystick.baseX - joystick.baseRadius) + 'px';
    joystickEl.style.top = (joystick.baseY - joystick.baseRadius) + 'px';

    sprintBtn.element.style.left = (sprintX - 35) + 'px';
    sprintBtn.element.style.top = (sprintY - 35) + 'px';
}
```

## 数据模型

本功能不引入新的持久化数据模型。所有状态均为运行时内存状态：

### 运行时状态

| 状态对象 | 字段 | 类型 | 说明 |
|---------|------|------|------|
| joystick | active | boolean | 摇杆是否正在被操作 |
| joystick | touchId | number \| null | 绑定的触摸点 ID |
| joystick | baseX, baseY | number | 底座中心屏幕坐标 |
| joystick | thumbX, thumbY | number | 摇杆头偏移量（像素） |
| joystick | angle | number | 方向角度（弧度） |
| joystick | magnitude | number | 偏移归一化值（0~1） |
| sprintBtn | active | boolean | 按钮是否被按下 |
| sprintBtn | touchId | number \| null | 绑定的触摸点 ID |

### 与现有系统的接口

触摸控件通过修改以下现有全局变量与游戏核心逻辑交互：

- `mouse.worldX` / `mouse.worldY`：虚拟摇杆输出的目标世界坐标，Player.update 中的移动逻辑直接读取
- `player.isSprinting`：加速按钮设置的冲刺状态，Player.update 中的体力系统直接读取

这种设计确保游戏核心逻辑（Player 类、碰撞检测、AI 等）完全不需要修改。


## 正确性属性

*属性是指在系统所有有效执行中都应成立的特征或行为——本质上是关于系统应该做什么的形式化陈述。属性是人类可读规范与机器可验证正确性保证之间的桥梁。*

以下属性基于需求文档中的验收标准推导而来，每个属性都包含明确的"对于所有"量化陈述。

### Property 1: 摇杆方向计算与限幅

*对于任意*触摸位置（相对于摇杆底座中心的偏移 dx, dy），调用 updateJoystick 后：
- 输出的 `joystick.angle` 应等于 `Math.atan2(dy, dx)`
- 输出的 `joystick.thumbX` 和 `joystick.thumbY` 的距离应不超过 `joystick.baseRadius`
- 输出的 `mouse.worldX` 和 `mouse.worldY` 应位于 player 位置沿 angle 方向、距离为 `200 * magnitude` 的位置

**Validates: Requirements 1.2, 1.3**

### Property 2: 加速按钮状态往返

*对于任意*玩家状态（alive 且非 dead），执行 sprintButtonDown 后 `player.isSprinting` 应为 true，随后执行 sprintButtonUp 后 `player.isSprinting` 应为 false，且最终状态与初始状态一致。

**Validates: Requirements 2.2, 2.3**

### Property 3: 触摸绑定持久性与独立释放

*对于任意*两个不同的触摸标识符分别绑定到摇杆和加速按钮，当其中一个触摸点释放时，仅该触摸点对应的控件状态被重置，另一个控件的 active 状态和 touchId 保持不变。且在触摸拖拽过程中，即使触摸点移出控件区域，绑定关系也不会改变。

**Validates: Requirements 3.1, 3.3, 3.4**

### Property 4: 控件位置与视口比例

*对于任意*视口尺寸 (vw, vh)，调用 updateControlPositions 后：
- `joystick.baseX` 应等于 `vw * 0.15`
- `joystick.baseY` 应等于 `vh * 0.80`
- 加速按钮中心 X 应等于 `vw * 0.90`
- 加速按钮中心 Y 应等于 `vh * 0.80`

**Validates: Requirements 6.3, 6.4**

### Property 5: 控件不与状态面板重叠

*对于任意*视口尺寸 (vw, vh)，虚拟摇杆和加速按钮的边界矩形不应与左上角状态面板（uiLayer）的边界矩形相交。

**Validates: Requirements 6.5**

## 错误处理

| 场景 | 处理方式 |
|------|---------|
| Screen Orientation API 不可用 | catch 异常，回退到竖屏提示层方式 |
| 触摸事件中 Touch.identifier 为 undefined | 忽略该触摸点，不绑定到任何控件 |
| 玩家在游戏结束状态下触摸控件 | 检查 gameRunning 和 player.dead 状态，忽略输入 |
| 浏览器不支持 touch 事件 | isTouchDevice() 返回 false，不创建触摸控件，仅使用鼠标输入 |
| resize 事件频繁触发 | 使用 requestAnimationFrame 或简单节流，避免频繁重新计算布局 |
| 触摸点在 touchstart 时未命中任何控件 | 忽略该触摸点，不进行任何绑定 |

## 测试策略

### 双重测试方法

本功能采用单元测试和属性测试相结合的方式：

- **单元测试**：验证具体示例、边界情况和错误条件
- **属性测试**：验证在所有输入上成立的通用属性

### 属性测试

使用 [fast-check](https://github.com/dubzzz/fast-check) 作为属性测试库（JavaScript 生态中成熟的 PBT 库）。

每个属性测试配置：
- 最少运行 100 次迭代
- 每个测试用注释标注对应的设计文档属性编号
- 标签格式：**Feature: mobile-controls, Property {number}: {property_text}**

属性测试覆盖：
1. **Property 1**：生成随机触摸坐标（包括底座内、底座外、极远距离），验证方向角度和限幅
2. **Property 2**：生成随机玩家状态，验证 press/release 往返
3. **Property 3**：生成随机触摸序列（多个 identifier），验证绑定独立性
4. **Property 4**：生成随机视口尺寸（从 320x480 到 2560x1440），验证位置比例
5. **Property 5**：生成随机视口尺寸，验证控件与状态面板无重叠

### 单元测试

单元测试覆盖以下场景：
- 触屏设备检测：isTouchDevice() 在不同环境下的返回值
- 虚拟摇杆释放后回弹到中心（thumbX=0, thumbY=0）
- 加速按钮在疲惫状态下的视觉样式
- 竖屏时显示提示层、横屏时隐藏提示层
- PC 端不显示触摸控件
- 多点触控同时操作摇杆和加速按钮的具体场景

### 测试文件结构

由于所有代码在单个 index.html 中，测试需要提取可测试的纯函数（如 updateJoystick、updateControlPositions、isInJoystickArea）到可独立测试的形式。测试文件：

- `tests/mobile-controls.test.js`：包含所有单元测试和属性测试
- 使用 jsdom 或类似环境模拟 DOM
