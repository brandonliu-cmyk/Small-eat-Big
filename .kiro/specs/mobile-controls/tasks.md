# 实现计划：手机触屏操作适配

## 概述

将大鱼吃小鱼游戏从鼠标操作适配为支持手机触屏操作。所有改动在单个 index.html 文件中完成，包括添加 HTML 控件元素、CSS 样式、JavaScript 触摸逻辑和横屏管理。

## 任务

- [x] 1. 添加触摸控件的 HTML 结构和 CSS 样式
  - [x] 1.1 在 index.html 中添加虚拟摇杆 HTML 元素（joystickContainer、joystickBase、joystickThumb）
    - 添加在 canvas 元素之前
    - _Requirements: 1.1_
  - [x] 1.2 在 index.html 中添加加速按钮 HTML 元素（sprintButton）
    - 圆形按钮，显示闪电图标 ⚡
    - _Requirements: 2.1_
  - [x] 1.3 在 index.html 中添加竖屏提示层 HTML 元素（landscapeOverlay）
    - 全屏遮罩，包含旋转设备提示文字和图标
    - _Requirements: 4.2_
  - [x] 1.4 在 `<style>` 中添加所有触摸控件的 CSS 样式
    - 虚拟摇杆：固定定位、半透明、圆形底座和摇杆头
    - 加速按钮：固定定位、圆形、按压状态样式（.pressed）、禁用状态样式（.disabled）
    - 竖屏提示层：全屏居中、高 z-index
    - 控件默认 display:none，由 JS 控制显示
    - _Requirements: 1.5, 1.6, 2.4, 2.5, 4.2_

- [x] 2. 实现设备检测和横屏管理
  - [x] 2.1 实现 isTouchDevice() 函数和 setupLandscapeMode() 函数
    - isTouchDevice 检测 ontouchstart 和 maxTouchPoints
    - setupLandscapeMode 尝试 Screen Orientation API 锁定横屏，失败时回退
    - 监听 orientationchange 和 resize 事件
    - _Requirements: 4.1, 5.1_
  - [x] 2.2 实现 handleOrientationChange() 函数
    - 竖屏时显示提示层，横屏时隐藏
    - 更新 Canvas 尺寸
    - 调用 updateControlPositions 重新计算控件位置
    - _Requirements: 4.2, 4.3, 4.4_

- [x] 3. 实现虚拟摇杆核心逻辑
  - [x] 3.1 定义 joystick 状态对象和 DOM 引用初始化
    - 包含 active、touchId、baseX、baseY、thumbX、thumbY、angle、magnitude、baseRadius、thumbRadius
    - _Requirements: 1.1_
  - [x] 3.2 实现 updateJoystick(touchX, touchY) 函数
    - 计算触摸偏移、限幅到 baseRadius、计算角度和归一化 magnitude
    - 将方向转换为 mouse.worldX/worldY（player 位置 + 方向 * 200 * magnitude）
    - 更新摇杆头 DOM 位置
    - _Requirements: 1.2, 1.3_
  - [x] 3.3 实现 resetJoystick() 函数和 updateJoystickDOM() 函数
    - 重置所有状态，摇杆头回到中心
    - 更新 DOM transform
    - _Requirements: 1.4_
  - [ ]* 3.4 编写属性测试：摇杆方向计算与限幅
    - **Property 1: 摇杆方向计算与限幅**
    - **Validates: Requirements 1.2, 1.3**

- [x] 4. 实现加速按钮核心逻辑
  - [x] 4.1 定义 sprintBtn 状态对象和 DOM 引用初始化
    - 包含 active、touchId、element
    - _Requirements: 2.1_
  - [x] 4.2 实现 sprintButtonDown(touchId) 和 sprintButtonUp() 函数
    - 设置 player.isSprinting，切换 CSS 类
    - _Requirements: 2.2, 2.3_
  - [x] 4.3 在游戏循环中添加加速按钮疲惫状态视觉更新
    - 检查 player.isExhausted，动态添加/移除 disabled 类
    - _Requirements: 2.5_
  - [ ]* 4.4 编写属性测试：加速按钮状态往返
    - **Property 2: 加速按钮状态往返**
    - **Validates: Requirements 2.2, 2.3**

- [x] 5. 实现多点触控输入管理器
  - [x] 5.1 实现 isInJoystickArea(x, y) 和 isInSprintButtonArea(x, y) 区域判断函数
    - 摇杆区域：距底座中心 2 倍半径内
    - 加速按钮区域：按钮 DOM 的 getBoundingClientRect
    - _Requirements: 3.1_
  - [x] 5.2 实现 handleTouchStart(e) 函数
    - 遍历 changedTouches，根据位置绑定到摇杆或加速按钮
    - 使用 Touch.identifier 追踪
    - e.preventDefault() 阻止默认行为
    - _Requirements: 3.1, 3.2_
  - [x] 5.3 实现 handleTouchMove(e) 和 handleTouchEnd(e) 函数
    - touchMove：仅更新与 joystick.touchId 匹配的触摸点
    - touchEnd：根据 identifier 分别释放对应控件
    - _Requirements: 3.3, 3.4_
  - [x] 5.4 替换现有的 touch 事件监听器为新的多点触控处理器
    - 移除旧的 touchstart/touchend/touchmove 监听器
    - 注册新的 handleTouchStart/handleTouchMove/handleTouchEnd
    - 保留所有鼠标事件监听器不变
    - _Requirements: 5.2, 5.3_
  - [ ]* 5.5 编写属性测试：触摸绑定持久性与独立释放
    - **Property 3: 触摸绑定持久性与独立释放**
    - **Validates: Requirements 3.1, 3.3, 3.4**

- [x] 6. Checkpoint - 确保核心触摸功能正常
  - 确保所有测试通过，如有问题请向用户确认。

- [x] 7. 实现控件布局自适应
  - [x] 7.1 实现 updateControlPositions() 函数
    - 根据视口尺寸计算摇杆和加速按钮位置
    - 摇杆：左 15%，底 20%；加速按钮：右 10%，底 20%
    - 更新 DOM 元素的 left/top 样式
    - _Requirements: 6.1, 6.3, 6.4_
  - [x] 7.2 实现 initTouchControls() 初始化函数
    - 检测触屏设备，显示/隐藏控件
    - 调用 setupLandscapeMode 和 updateControlPositions
    - 在 init() 函数中调用
    - _Requirements: 5.1, 6.2_
  - [ ]* 7.3 编写属性测试：控件位置与视口比例
    - **Property 4: 控件位置与视口比例**
    - **Validates: Requirements 6.3, 6.4**
  - [ ]* 7.4 编写属性测试：控件不与状态面板重叠
    - **Property 5: 控件不与状态面板重叠**
    - **Validates: Requirements 6.5**

- [x] 8. 集成与收尾
  - [x] 8.1 更新底部控制提示文字
    - 触屏设备显示"使用摇杆移动 / 按住⚡加速冲刺"
    - PC 设备保留原有提示"按住左键加速冲刺"
    - _Requirements: 5.1_
  - [x] 8.2 确保游戏结束/技能面板弹出时触摸控件正确隐藏或禁用
    - gameRunning 为 false 时忽略触摸输入
    - 技能面板显示时不响应摇杆和加速按钮
    - _Requirements: 2.2, 2.3_

- [x] 9. 最终 Checkpoint - 确保所有测试通过
  - 确保所有测试通过，如有问题请向用户确认。

## 备注

- 标记 `*` 的任务为可选任务，可跳过以加快 MVP 进度
- 每个任务引用了具体的需求编号以便追溯
- Checkpoint 任务确保增量验证
- 属性测试验证通用正确性属性
- 单元测试验证具体示例和边界情况
- 所有代码修改均在 index.html 单文件中完成，不创建额外文件（测试文件除外）
