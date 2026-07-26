# Tencent-Rhino-bird-Open-source-Training-Program-TDesign-big-program
1.配色系统实现 使用TypeScript，实现一个函数功能，给定一个主色，可以生成一套完整的10色色阶，可以考虑到由浅到深的合理过渡2.使用Miora+Codebuddy，基于TDesign实现一个完整小应用/小程序

## 配色生成与任务管理双实战
页面分为两个核心功能区域，您可以直接体验配色生成与任务管理：

### 配色系统（实战内容 1）
顶部区域展示了从主色生成10色色阶的完整流程。您可以通过颜色选择器或直接输入HEX值（如 #0052D9）来更换主色，系统会自动生成从浅到深过渡的色阶，并在第5位（索引4）标记主色。每个色块下方显示其HEX值，底部还展示了每个颜色的HSL数值，方便您观察色彩变化规律。

### 任务管理器（实战内容 2）
下方区域是一个基于TDesign设计体系构建的完整任务管理小应用。您可以通过输入框添加任务，使用复选框标记完成状态，并利用“全部/进行中/已完成”筛选器快速查看不同状态的任务。顶部统计卡片会实时更新任务总数、进行中、已完成数量和完成率，帮助您直观掌握任务进度。


## 一、配色系统（实战内容 1）
### 1. 目标与核心算法
给定一个主色（HEX格式，如 #0052D9），生成一套完整的 10色色阶，从浅到深合理过渡，且主色固定在第5位（索引4）。核心是在HSL色彩空间中，保持色相（H）不变，通过调整饱和度（S）和明度（L）来生成等差序列。

### 2. 实现步骤拆解
(1) 颜色空间转换：HEX ↔ HSL
hexToHsl(hex)：将HEX字符串转为 { h, s, l } 对象。
关键：先将HEX转RGB（归一化到0-1），再用标准公式计算HSL。

hslToHex(hsl)：反向转换，将HSL转回HEX字符串（用于输出）。

为什么选择HSL？因为HSL更符合人类对颜色“深浅”的感知，调整明度L即可控制亮度，调整饱和度S控制鲜艳程度。

(2) 生成策略（插值法）
我们让色阶的两端分别是“极浅色”和“极深色”，中间均匀分布，主色位于第5位。具体算法：

浅色端（索引0~3）：从 L=96%, S=18% 线性过渡到主色的 (S主, L主)。
公式：

L[i] = 96 - (i+1)/4 * (96 - L主) （i=0..3）

S[i] = 18 + (i+1)/4 * (S主 - 18)
这样得到的颜色从接近白色（高亮、低饱和）逐渐逼近主色。

主色（索引4）：直接使用输入的主色，保持原样。

深色端（索引5~9）：从主色的 (S主, L主) 线性过渡到 S=94%, L=10%（极暗色）。
公式：

L[4+j] = L主 - j/5 * (L主 - 10) （j=1..5，对应索引5~9）

S[4+j] = S主 + j/5 * (94 - S主)
这样从主色逐渐变为低明度、高饱和的深色。

边界保护：对 S 和 L 进行 clamp 限制在 0~100，防止溢出。

(3) 输出
返回一个长度为10的HEX颜色数组，供前端渲染。

### 3. 代码结构（关键函数）
typescript
function generateColorPalette(mainColor: string): string[] {
  const hsl = hexToHsl(mainColor);
  const { h, s, l } = hsl;
  const palette: string[] = [];

  // 浅色端（0~3）
  for (let i = 0; i < 4; i++) {
    const t = (i + 1) / 4;
    const newL = 96 - t * (96 - l);
    const newS = 18 + t * (s - 18);
    palette.push(hslToHex({ h, s: clamp(newS), l: clamp(newL) }));
  }

  // 主色
  palette.push(mainColor);

  // 深色端（5~9）
  for (let i = 0; i < 5; i++) {
    const t = (i + 1) / 5;
    const newL = l - t * (l - 10);
    const newS = s + t * (94 - s);
    palette.push(hslToHex({ h, s: clamp(newS), l: clamp(newL) }));
  }

  return palette;
}
### 4. 为什么这样设计？
主色居中：便于在设计系统中作为品牌色，浅色用于背景/边框，深色用于强调/文字。

平滑过渡：线性插值在HSL空间保证了视觉上的均匀变化，避免突兀。

可扩展：可以轻松调整两端参数（如更亮或更暗）来适应不同风格。

## 二、任务管理器（实战内容 2）
这是一个基于 Vue 3 + TDesign 设计规范 的完整小应用，虽然未显式导入TDesign Vue组件库（为了轻量），但布局、颜色、字体、间距均遵循TDesign设计语言，并使用了类似TDesign的交互模式。

### 1. 整体架构
状态管理：使用 Vue 3 的 ref 和 computed 管理任务列表、筛选条件、UI状态。

数据持久化：通过 watch 监听任务列表变化，自动保存到 localStorage，刷新页面数据不丢失。

组件化：未拆分独立组件（便于单文件展示），但逻辑已按功能划分：统计、添加、筛选、列表、操作。

### 2. 核心功能与数据流
(1) 任务数据结构
typescript
interface Task {
  id: number;          // 时间戳
  title: string;
  done: boolean;
  createdAt: string;   // ISO时间
}
(2) 增删改查（CRUD）
添加：addTask() 读取输入框内容，push 新任务到 tasks 数组。

切换完成状态：toggleTask(id) 通过 find 找到任务，反转 done 属性。

删除：deleteTask(id) 使用 filter 移除任务。

清除已完成：clearCompleted() 过滤掉 done === true 的任务。

(3) 筛选与统计
筛选器：filter 变量（'all' | 'active' | 'done'），结合 computed 的 filteredTasks 返回对应列表。

统计卡片：利用 computed 实时计算总数、进行中、已完成和完成率。

(4) 本地存储同步
javascript
watch(tasks, (val) => {
  localStorage.setItem('tdesign_tasks', JSON.stringify(val));
}, { deep: true });
当任务列表变化时，自动序列化保存。

### 3. TDesign 设计风格的融入
颜色系统：主色 #0052D9 与配色系统生成的色阶保持一致，应用于按钮、复选框、统计数字等。

组件样式：模拟了 TDesign 的 Card、List、Tag、Input、Button 等组件的视觉风格（圆角、阴影、间距、字体）。

交互反馈：按钮 hover 状态、输入框 focus 状态、复选框颜色等均符合 TDesign 设计规范。

### 4. 可扩展方向
引入真实 TDesign 组件库：可使用 tdesign-vue-next 替换原生元素，获得更丰富的交互（如对话框、消息提示）。

后端接口：将 localStorage 替换为 API 请求（axios），实现多用户数据共享。

任务优先级/标签：扩展 Task 结构，增加筛选维度。

拖拽排序：集成 vuedraggable 实现任务顺序调整。

## 三、两个任务的共同价值
配色系统 是设计系统的基础设施，所有组件颜色都可基于此扩展。
任务管理器 是设计系统在实际业务中的落地示例，展示了如何利用 TDesign 的规范快速构建界面。
两者结合，完美呼应了导师寄语中“设计与工程融合”的理念——既要有设计审美，也要有工程实现能力。
仅为初步参考
