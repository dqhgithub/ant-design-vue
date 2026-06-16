# Ant Design Vue 升级分析报告：1.7.8 → 4.2.6

> 面向对象：前端、UI、产品
> 目标：评估从 `ant-design-vue@1.7.8` 升级到 `ant-design-vue@4.2.6` 的交互与视觉变化，判断各组件「能否直接替换上线 / 需要 UI·产品确认 / 需要业务改造」。
> 说明：本报告基于官方 v1→v2 / v2→v3 / v3→v4 三段迁移文档、各版本 ChangeLog，以及本仓库（2.0 时代）的组件源码（如 `components/date-picker/RangePicker.tsx`、`components/calendar/index.tsx`）逐一比对得出。1.7.8 与 4.2.6 之间跨越了 **3 个大版本**，是一次累积性的破坏式升级。

---

## 0. 结论速览（先看这一节）

| 维度 | 1.7.8 | 4.2.6 | 影响面 |
| --- | --- | --- | --- |
| 框架基座 | **Vue 2** | **Vue 3.2+** | 🔴 全量重写，整站需先迁 Vue 3 |
| 日期库 | **moment.js** | **dayjs**（默认） | 🔴 所有日期相关业务值类型改变 |
| 样式方案 | Less + 全量 CSS | **CSS-in-JS**（动态主题，按需注入） | 🔴 主题/换肤/覆盖样式方式全变 |
| 图标 | 字符串 `<a-icon type="x"/>` | 按需引入 `<XOutlined/>` | 🔴 写法全改 |
| 表单 | `Form`(v-decorator) + `FormModel` | 合并为 `Form`（数据驱动） | 🔴 表单逻辑重写 |
| 浏览器 | 支持 IE | **不支持 IE** | 🟡 视业务而定 |
| 设计规范 | 圆角 4px / 主色 #1890ff | 多级圆角 / 主色 #1677ff | 🔴 全站视觉基线变化 |

**一句话给产品/UI**：这不是"小版本升级"，而是"换了一套实现 + 微调了一整套设计规范"。**绝大多数组件外观会有可感知的细微差异（颜色、圆角、阴影、间距、字色），少数组件交互被重做**（重点：**日期/范围选择器、Tree/TreeSelect、Table、Form、Cascader、Upload 列表**）。建议按下文「风险分级」分批回归与验收，不能"无脑替换全量上线"。

### 风险分级图例
- 🔴 **高**：交互或视觉有显著变化，**必须** UI + 产品验收，可能影响用户既有操作习惯。
- 🟡 **中**：以 API/写法变化为主，视觉小幅调整，开发改造为主，UI 抽查即可。
- 🟢 **低**：基本可直接替换，仅受全局设计规范的细微影响。

---

## 1. 升级路径与整体策略

官方不支持从 1.x 直接跳到 4.x，推荐"逐级升、看控制台 warning 改"。实际工程路径：

1. **先升到 1.x 最新版**，清理控制台 deprecation warning。
2. **把项目迁到 Vue 3.2+**（这是最大的一步工作量，和 antdv 无关，但 antdv 2.x 起强制 Vue 3）。
3. 升 `ant-design-vue@2`（兼容层版本，主要解决 Vue 3 适配）。
4. 升 `ant-design-vue@3`（性能/功能大改，日期库切 dayjs，DatePicker 交互重做）。
5. 升 `ant-design-vue@4`（CSS-in-JS、设计 token、API 收敛、移除若干旧 API）。

> 也可以一步到位升 4.2.6，但破坏点会一次性全部暴露，回归压力集中。是否分级取决于团队规模与回归资源。

---

## 2. 全局/跨组件的破坏性变化（影响所有组件）

这些是"无差别"作用于所有组件的变化，UI/产品需整体知晓。

### 2.1 设计规范（视觉基线）——累积变化
| 项目 | 1.7.x | 2.x | 3.x | 4.x（4.2.6） |
| --- | --- | --- | --- | --- |
| 行高 | 1.5 (21px) | **1.5715 (22px)** | 同 2.x | 同 |
| 基础圆角 | 4px | **2px** | 2px | **多级 2/4/6/8px**（如默认按钮圆角变 6px） |
| 主色 Primary | #1890ff | #1890ff | #1890ff | **#1677ff** |
| 主文字色 | rgba(0,0,0,.65) | 同 | **rgba(0,0,0,.85)**（更深更清晰） | 同 |
| 分割线色 | #E8E8E8 | **#F0F0F0**（更浅） | 同 | 同 |
| 错误色 | #F5222D | 同 | **#FF4D4F**（更亮） | 同 |
| 选中/hover 底色 | 各异 | 各异 | **统一 选中 #E6F7FF / hover #FAFAFA** | token 化 |
| 阴影 | 三层 | 三层 | 三层 | **两层**（卡片类/弹出类各一套） |
| 线框（wireframe）用量 | 多 | 多 | 多 | **整体减少**（更"实心"风格） |
| Table 默认背景 | 透明 | **白色** | 白色 | 白色 |

> **给 UI 的提示**：即使一个组件"功能没变"，由于以上全局调整，**几乎每个页面的视觉都会有肉眼可见的细微差异**（字更黑、线更浅、角更圆/更方、主色偏蓝紫）。建议 UI 以 4.x 设计规范为准重新校对一遍设计稿。

### 2.2 图标 Icon（🔴 写法全改）
- 1.x：`<a-icon type="smile" />`、`<a-button icon="smile" />`（字符串命名，全量打包）。
- 2.x+：按需引入组件：`import { SmileOutlined } from '@ant-design/icons-vue'`，模板写 `<smile-outlined />`，按钮通过 `#icon` 插槽传入。
- 收益：默认包体积约减少 150KB（Gzipped）。
- **影响**：所有用到图标的地方都要改写；产品无感，但开发改动量大、易遗漏。

### 2.3 v-model 语义化（🔴 双向绑定全改）
Vue 3 取消了单一 `v-model`，antdv 改为具名 `v-model:xxx`：
- `v-model:checked`：Checkbox、Switch、CheckableTag
- `v-model:value`：Radio、Select、Mentions、CheckboxGroup、Rate、DatePicker、Input…
- `v-model:open`（4.x 统一，原 `visible`）：Modal、Drawer、Dropdown、Tooltip、Popover、Popconfirm
- `v-model:activeKey`：Tabs、Collapse
- `v-model:current`：Steps
- `v-model:selectedKeys`：Menu
- 原 `xxx.sync` → `v-model:xxx`

### 2.4 插槽与渲染函数（🔴 写法变化）
- `scopedSlots` 全部改为 `slots`。
- 所有 `renderXxx / xxxRender` 改为**单参数**：`itemRender`、`renderItem`、`customRender`、`dropdownRender`、`dateCellRender`、`dateFullCellRender`、`monthCellRender`、`renderTabBar` 等。
- `tabIndex`、`maxLength`、`readOnly`、`autoComplete`、`autoFocus` 等属性**改为全小写**。
- 配置对象扁平化：`{ props:{type:'x'}, on:{click:fn} }` → `{ type:'x', onClick:fn }`（如 `okButtonProps`、`cancelButtonProps`）。

### 2.5 弹层类 API 收敛（v4 统一）（🔴）
- **下拉/弹出层 className 统一为 `popupClassName`**，废弃 `dropdownClassName`：影响 Select、AutoComplete、Cascader、TreeSelect、TimePicker、DatePicker、Mentions、Dropdown。
- **受控显隐统一为 `open`**，废弃 `visible`：Modal、Drawer、Dropdown、Tooltip、Tag(直接移除)、Table 的 `filterDropdownVisible→filterDropdownOpen`、Slider 的 `tooltipVisible→tooltip.open`。
- `getPopupContainer` 保证返回唯一 div。

### 2.6 样式工程（v4，🔴 影响构建与换肤）
- **移除全部 less 文件、不再导出 less 变量**；改用 CSS-in-JS（`theme` token 动态主题）。
- **产物不再包含 `antd.css`**；需要基础重置时引入 `ant-design-vue/dist/reset.css`，或用新 `App` 组件包裹避免污染全局。
- **不再需要/支持 `babel-plugin-import`**（CSS-in-JS 自带按需）。
- 旧的"通过覆盖 less 变量换肤 / 自定义主题"方案全部失效，需改用 ConfigProvider 的 `theme` token。
- 旧版 CSS 变量动态主题方案被移除。

### 2.7 国际化与全局上下文
- **`LocaleProvider` 在 v4 彻底移除**（v3 已废弃），统一用 `ConfigProvider :locale`。
- dayjs 的 locale 需要**手动 `import 'dayjs/locale/zh-cn'`** 等，否则日期组件可能不跟随语言切换（这是 dayjs 与 moment 的差异，常见坑）。
- 新增 **`App` 组件**（4.x）：提供 message/notification/Modal 的上下文（静态方法在 CSS-in-JS 下拿不到主题，推荐用 `App.useApp()`）。

---

## 3. 三段升级的重大变化汇总

### v1 → v2（兼容 Vue 3 为主）
- 强制 Vue 3；不再支持 IE 11 以下。
- 移除 `LocaleProvider`（→ ConfigProvider）、移除 `Tag.afterClose`。
- 合并 `Form` 与 `FormModel`：废弃 v-decorator，改数据驱动；`validateFields` 返回 Promise（不再回调）；`Form.Item` 用 `name` 替代 `prop`；嵌套字段用数组路径 `['user','name']`。
- 图标按需、v-model 具名、slots/render 改写（见第 2 节）。
- 视觉：行高、圆角 2px、分割线变浅、Table 背景变白。

### v2 → v3（性能 + 功能大改）
- 几乎所有组件用 **TS + Composition API 重构**。
- **DatePicker/TimePicker/Calendar：默认日期库 moment → dayjs；UI 交互对齐 antd 4.x（重做）**。
- **DatePicker 交互重做：面板与输入框解耦，范围选择可分别独立选择起止时间**（⬅ 用户重点关注项，详见第 5 节）。
- **Tree / TreeSelect**：新增虚拟滚动；废弃 `a-tree-node`/`a-tree-select-node` 子节点写法 → 用 `treeData`；废弃 `replaceFields` → `fieldNames`；废弃 slots 自定义 → `v-slot:title`。
- **Table**：移除 `rowSelection.hideDefaultSelections`（改用 `SELECTION_ALL`/`SELECTION_INVERT`）；移除 Column 上的 slots，改用 `v-slot:headerCell` / `bodyCell` / `customFilterDropdown` / `customFilterIcon`；新增 sticky、showSorterTooltip、rowExpandable、summary 等。
- **AutoComplete**：移除 `optionLabelProp`（直接设 Option `value`）；`dataSource` → `options`（对齐 Select）。
- **Form**：Form.Item 不再劫持子元素，改 provide/inject 自动收集；自定义控件需 `useInjectFormItemContext`；一个 Form.Item 只能收集一个表单项，否则用 `a-form-item-rest` 排除。
- 视觉：字色加深到 .85、错误色变亮、选中/hover 底色统一。
- 新增组件：**Typography 排版、Image 图片**。

### v3 → v4（设计 token + CSS-in-JS + API 收敛）
- 设计规范：主色 #1677ff、多级圆角、阴影两层、线框减少（见 2.1）。
- CSS-in-JS、移除 less/css 产物、移除 babel-plugin-import（见 2.6）。
- 弹层 API 统一 `popupClassName` / `open`（见 2.5）。
- **移除 `LocaleProvider` 目录**、**移除栅格 `xxxl` 断点**、**`BackTop` 废弃并合并进 `FloatButton`**。
- Drawer 的 `style`/`class` 迁移到面板节点，根节点改用 `rootClassName`/`rootStyle`。
- Tag 移除 `visible`。
- **新增 5 个组件**：Segmented 分段控制器、Watermark 水印、QRCode 二维码、FloatButton 悬浮按钮、Tour 漫游引导；后续 4.x 小版本还新增 **App、Flex**。

---

## 4. 逐组件分析（交互 / 样式 / 风险 / 能否直接替换）

> 说明：未单独点名"交互重做"的组件，交互逻辑基本保持，但仍受第 2 节全局视觉规范影响（字色/圆角/线色/阴影/间距微调），故"纯视觉直接替换上线前建议 UI 抽查"。

### 4.1 通用 General
| 组件 | 交互变化 | 样式变化 | 主要 API 破坏 | 风险 | 能否直接替换 |
| --- | --- | --- | --- | --- | --- |
| Button | 无明显交互变化；波纹动画在 4.x 可配置 | 圆角默认 6px、主色变化、线框减少 | `icon` 由字符串改插槽 | 🟡 | 改图标写法后可替换，UI 抽查圆角/主色 |
| Icon | 由 `type` 字符串 → 组件按需引入 | 同字形 | 整体写法重写 | 🔴 | 需逐处改写，不可直接替换 |
| Typography（v3 新增） | 新能力（省略、可编辑、复制） | — | 1.x 无此组件 | 🟢(新增) | 新功能，按需采用 |
| FloatButton（v4 新增，含 BackTop） | **BackTop 从独立组件并入 FloatButton.BackTop** | 新视觉 | `BackTop` 用法变化 | 🟡 | 用到 BackTop 需改引入路径/用法 |

### 4.2 布局 Layout
| 组件 | 交互 | 样式 | API 破坏 | 风险 | 能否直接替换 |
| --- | --- | --- | --- | --- | --- |
| Grid（Row/Col） | gutter 支持响应式/数组 | 间距/断点微调 | **移除 `xxxl` 断点** | 🟡 | 用过 xxxl 需改造 |
| Layout | 无 | 线色/背景微调 | — | 🟢 | 可替换 |
| Divider | 无 | **分割线变浅** | — | 🟢 | 可替换（UI 知悉线色变化） |
| Space | 同 | 间距 token 化 | — | 🟢 | 可替换 |
| Flex（4.x 新增） | 新组件 | — | — | 🟢(新增) | 按需采用 |

### 4.3 导航 Navigation
| 组件 | 交互 | 样式 | API 破坏 | 风险 | 能否直接替换 |
| --- | --- | --- | --- | --- | --- |
| Affix | 无 | — | — | 🟢 | 可替换 |
| Anchor | 无明显 | — | render 单参数 | 🟢 | 可替换 |
| Breadcrumb | 无 | 间距/分隔符微调 | `itemRender` 单参数 | 🟢 | 可替换 |
| Dropdown | `visible`→`open`(v-model)；`dropdownClassName`→`popupClassName` | 阴影两层、圆角 | 见左 | 🟡 | 改 API 后可替换 |
| Menu | 重构；inline/弹出行为更稳 | 选中/hover 底色统一、缩进微调 | `v-model:selectedKeys`；slots 写法 | 🟡 | 改 API 后 UI 抽查 |
| PageHeader | 无 | 间距微调 | — | 🟢 | 可替换 |
| Pagination | 无 | 圆角/选中色 | `itemRender` 单参数 | 🟢 | 可替换 |
| Steps | 无 | 视觉微调 | `v-model:current` | 🟢 | 改 v-model 后可替换 |

### 4.4 数据录入 Data Entry（变化最集中，重点关注）
| 组件 | 交互变化 | 样式变化 | API 破坏 | 风险 | 能否直接替换 |
| --- | --- | --- | --- | --- | --- |
| **DatePicker / RangePicker** | **交互重做**：面板与输入框解耦；范围选择**可独立选起止**、可分别键入；输入框默认可编辑（旧版只读不可输入） | 面板样式、单元格 hover 区间高亮逻辑变化 | **moment→dayjs**；`v-model:value`；`popupClassName`；`ranges`→`presets`；新增 `order`/`allowEmpty` 等 | 🔴 | **不可直接替换**，必须 UI+产品确认交互（详见第 5 节） |
| **TimePicker** | 重做，对齐新面板 | 面板视觉 | moment→dayjs；`popupClassName` | 🔴 | 同 DatePicker，需验收 |
| **Calendar** | 基于新日期面板重构 | 单元格/头部样式 | moment→dayjs；`dateCellRender`等单参数；`v-model:value` | 🔴 | 需验收日期渲染与选择 |
| **Cascader** | 重构；展开/搜索交互更新 | 弹层视觉 | `dropdownClassName`→`popupClassName`；`fieldNames`/options 规范 | 🟡 | 改 API 后 UI 抽查 |
| Select | 重构；虚拟滚动、搜索/多选体验提升 | 选中/标签视觉、圆角 | `v-model:value`；`dropdownClassName`→`popupClassName` | 🟡 | 改 API 后可替换，多选/标签建议抽查 |
| AutoComplete | **`dataSource`→`options`**；`optionLabelProp` 移除 | 同 Select | 见左；`popupClassName` | 🟡 | 需改数据源写法 |
| TreeSelect | 重构 + 虚拟滚动 | 弹层视觉 | 子节点写法弃用→`treeData`；`replaceFields`→`fieldNames`；`v-slot:title` | 🔴 | 节点构造方式变化，需改造 |
| **Form** | **数据驱动重写**（provide/inject 收集）；不再 v-decorator | 校验/反馈样式微调 | 合并 FormModel；`prop`→`name`；嵌套用数组；`validateFields` 返回 Promise；自定义控件需 `useInjectFormItemContext` | 🔴 | **不可直接替换**，表单逻辑需重写 |
| Input / Textarea | 无明显 | 圆角/边框/字色 | `maxLength` 等小写；`v-model:value` | 🟢 | 改 v-model 后可替换 |
| InputNumber | 重构 | 视觉微调 | `v-model:value` | 🟢 | 可替换 |
| Checkbox | 无 | 选中色 | `v-model:checked` | 🟢 | 改 v-model 后可替换 |
| Radio | 无 | 选中色、按钮型圆角 | `v-model:value` | 🟢 | 可替换 |
| Switch | 无 | 视觉微调 | `v-model:checked` | 🟢 | 可替换 |
| Slider | 无 | 视觉微调 | **`tooltipVisible`/`tipFormatter` 等收敛到 `tooltip` 对象** | 🟡 | 用过 tooltip 系列需改造 |
| Rate | 无 | — | `v-model:value` | 🟢 | 可替换 |
| Mentions | 重构 | 弹层视觉 | `v-model:value`；`popupClassName` | 🟡 | 改 API 后可替换 |
| Transfer | 无明显 | 视觉微调 | render 单参数 | 🟢 | 可替换 |
| **Upload** | 列表渲染与重试/预览交互更新（图片墙、`itemRender`） | 列表/卡片样式调整 | render 单参数；事件/受控写法 | 🟡 | 文件列表与自定义渲染需抽查 |

### 4.5 数据展示 Data Display
| 组件 | 交互变化 | 样式变化 | API 破坏 | 风险 | 能否直接替换 |
| --- | --- | --- | --- | --- | --- |
| **Table** | 列筛选/排序/选择交互更新；新增 sticky、可展开控制、汇总行 | 表头/斑马/边框/背景（默认白）视觉 | **Column slots → `bodyCell`/`headerCell`/`customFilter*`**；移除 `hideDefaultSelections`；`filterDropdownVisible`→`filterDropdownOpen` | 🔴 | **不可直接替换**，列渲染/筛选需重写 |
| **Tree** | 新增虚拟滚动；展开/勾选交互更稳 | 缩进/连接线视觉 | 子节点写法弃用→`treeData`；`replaceFields`→`fieldNames`；`v-slot:title` | 🔴 | 节点构造方式变化，需改造 |
| Tabs | 重构；可滑动/可编辑 | 指示条/间距视觉 | `v-model:activeKey`；`renderTabBar` 单参数 | 🟡 | 改 API 后 UI 抽查 |
| Tag | 无 | 圆角/色板 | **移除 `visible`/`afterClose`**（用 `v-if`） | 🟡 | 用过 visible 需改 v-if |
| Badge | 无 | 视觉微调 | — | 🟢 | 可替换 |
| Avatar | 无 | 视觉微调 | — | 🟢 | 可替换 |
| Card | 无 | **阴影两层、线框减少** | — | 🟢 | 可替换（UI 知悉阴影变化） |
| Carousel | 无 | — | — | 🟢 | 可替换 |
| Collapse | 无 | 视觉微调 | `v-model:activeKey` | 🟢 | 可替换 |
| Comment | — | — | **v4 废弃**（迁出到 `@ant-design-vue/...` 或自实现） | 🟡 | 需替换实现 |
| Descriptions | 无 | 边框/背景视觉 | — | 🟢 | 可替换 |
| Empty | 无 | 插画/间距 | — | 🟢 | 可替换 |
| List | 无 | 间距/分割线 | `renderItem` 单参数 | 🟢 | 可替换 |
| Popover/Tooltip/Popconfirm | `visible`→`open`(v-model) | 阴影两层、箭头视觉 | 见左 | 🟡 | 改 API 后可替换 |
| Statistic | 无 | — | — | 🟢 | 可替换 |
| Timeline | 无 | 视觉微调 | — | 🟢 | 可替换 |
| Image（v3 新增） | 预览/缩放/翻转 | — | 1.x 无 | 🟢(新增) | 按需采用 |
| Segmented / Watermark / QRCode / Tour（v4 新增） | 全新组件 | — | 1.x 无 | 🟢(新增) | 按需采用 |

### 4.6 反馈 Feedback
| 组件 | 交互变化 | 样式变化 | API 破坏 | 风险 | 能否直接替换 |
| --- | --- | --- | --- | --- | --- |
| Modal | `visible`→`open`(v-model) | 圆角/阴影/线框 | `okButtonProps` 等扁平化；静态方法建议配合 `App` | 🟡 | 改 API 后可替换 |
| Drawer | `visible`→`open` | **`style`/`class` 迁移到面板，根用 `rootClassName/rootStyle`** | 见左 | 🟡 | 用过根样式需改造 |
| message / notification | 静态调用在 CSS-in-JS 下拿不到主题 → 推荐 `App.useApp()` | 视觉微调 | 推荐改 `App` 上下文用法 | 🟡 | 可继续静态用，但主题/换肤场景需改 |
| Alert | 无 | 色板/圆角 | — | 🟢 | 可替换 |
| Progress | 无 | 配色微调 | — | 🟢 | 可替换 |
| Result | 无 | 插画/间距 | — | 🟢 | 可替换 |
| Skeleton | 无 | 动画/圆角 | — | 🟢 | 可替换 |
| Spin | 无 | — | — | 🟢 | 可替换 |

### 4.7 全局/配置
| 组件 | 变化 | 风险 | 能否直接替换 |
| --- | --- | --- | --- |
| ConfigProvider | 承接全部全局配置：locale、`theme` token（替代 less 变量换肤）、`getPopupContainer`、wave 等 | 🔴 | 换肤/主题方案需重写 |
| LocaleProvider | **v4 移除**，改 ConfigProvider | 🔴 | 必改 |
| App（v4 新增） | 提供 message/Modal/notification 上下文 | 🟢(新增) | 推荐引入 |

---

## 5. 重点深挖：日期 / 范围选择器交互差异（源码级）

用户特别指出"日历范围组件的交互差异非常大"，这是本次升级**最需要产品/UI 拍板**的部分。

### 5.1 旧版（1.7.8 / 2.x）实现与交互
旧版 `RangePicker` 基于 `vc-calendar` 的 `RangeCalendar`（见本仓库 `components/date-picker/RangePicker.tsx`），其交互特征源码可佐证：

```373:398:components/date-picker/RangePicker.tsx
    const input = ({ value: inputValue }) => {
      const [start, end] = inputValue;
      return (
        <span class={props.pickerInputClass}>
          <input
            disabled={props.disabled}
            readonly
            value={formatDate(start, props.format)}
            placeholder={startPlaceholder}
            class={`${prefixCls}-range-picker-input`}
            tabindex={-1}
          />
          <span class={`${prefixCls}-range-picker-separator`}> {separator} </span>
          <input
            disabled={props.disabled}
            readonly
            value={formatDate(end, props.format)}
            placeholder={endPlaceholder}
            class={`${prefixCls}-range-picker-input`}
            tabindex={-1}
          />
```

由源码可读出旧版关键交互：
1. **两个输入框都是 `readonly` 且 `tabindex={-1}`**——用户**不能直接键盘输入**起止日期，只能点开面板选择。整个组件是一个可聚焦的 `span`。
2. **起止日期在同一套联动双月面板里"先点起点、再点终点"连续选择**，鼠标 hover 时整段区间高亮预览（`handleHoverChange`/`sHoverValue`）。
3. **强制起 ≤ 止**：若选出的 `start > end`，源码直接把 `end` 置空：

```159:164:components/date-picker/RangePicker.tsx
      if (value[0] && value[1] && value[0].diff(value[1]) > 0) {
        value[1] = undefined;
      }
      const [start, end] = value;
      this.$emit('change', value, [formatDate(start, this.format), formatDate(end, this.format)]);
```

4. 快捷区间通过 `ranges`（对象，`{ '本周': [...] }`）以 Tag 形式展示在 footer，hover 预览、点击即选。
5. 值类型是 **`moment` 对象数组**（源码里若传入非 moment 会直接抛错）。

### 5.2 新版（3.x / 4.2.6）交互
3.x 起 DatePicker 全系基于 rc-picker 思路重写，官方明确：「**DatePicker 交互重做，面板与输入框分离，范围选择现在可以分别选择开始和结束时间**」「UI 对齐 antd 4.x 规范」。具体差异：
1. **两个输入框相互独立、默认可直接键盘输入**（`inputReadOnly` 默认 false），并有一个"激活态高亮条"在起/止输入框之间滑动，指示当前正在编辑哪一端。
2. **可单独修改起点或终点**：点击起始输入框只改起点、点击结束输入框只改终点，不必每次都从头连续选两个。
3. 面板与输入解耦，键入与面板选择可混用；非法输入有不同的纠正策略。
4. 快捷项从 `ranges`（对象）改为 **`presets`（数组 `[{ label, value }]`）**；新增 `order`（是否自动排序起止）、`allowEmpty`（允许只填一端）等能力。
5. 弹层 className 由 `dropdownClassName` 改为 `popupClassName`（v4）。
6. **值类型由 `moment` 改为 `dayjs`**——所有 `disabledDate`、`format`、回调里的值、业务侧对日期的运算都要从 moment API 迁到 dayjs API（两者 API 相近但**不完全等价**，如插件化、`weekday`、部分解析行为不同）。

### 5.3 对用户习惯的影响（给产品的话）
- 旧用户习惯"打开面板连续点两下选区间"；新版**更鼓励"点哪端改哪端 + 可直接键入"**，区间连续选择仍支持，但激活态与可编辑输入是**新的视觉与操作语义**，老用户需要适应。
- "只选一端"、"先选结束再选开始"等场景，新旧行为不同（旧版强制起≤止并清空，新版可配置 `order`/`allowEmpty`）。
- 快捷区间从对象写法变数组，**展示位置与样式也变化**（旧版是 footer 蓝色 Tag）。
- Calendar、WeekPicker、MonthPicker、QuarterPicker 等衍生形态一并受 dayjs + 新面板影响。

> **结论**：日期/范围/日历相关组件 **不能直接替换上线**，需 UI 出新交互稿、产品确认操作语义变化，并安排专门的日期业务回归（尤其是 disabledDate、格式化、跨时区、起止纠正逻辑）。

---

## 6. 升级落地建议与回归清单

### 6.1 分批策略（按风险）
- **第 1 批（🟢 可先替换）**：Layout/Divider/Space/Card/Badge/Avatar/Alert/Progress/Result/Skeleton/Spin/Empty/Statistic/Timeline/List/Descriptions 等纯展示组件——改完全局写法即可上，UI 抽查视觉基线。
- **第 2 批（🟡 改 API）**：Button/Icon、Select/Cascader/AutoComplete、Tabs/Menu/Dropdown、Modal/Drawer/Tooltip/Popover/Popconfirm、Tag、Slider、Upload、message/notification——以开发改造为主，UI 抽查。
- **第 3 批（🔴 必须验收）**：**DatePicker/RangePicker/TimePicker/Calendar（dayjs+交互重做）、Form（重写）、Table（列渲染/筛选重写）、Tree/TreeSelect（节点构造重写）、ConfigProvider 换肤体系**——需 UI 新稿 + 产品确认 + 专项回归。

### 6.2 必做的工程改造清单
- [ ] 项目迁移到 Vue 3.2+。
- [ ] 全量 moment → dayjs（含业务侧日期运算、locale 手动 import）。
- [ ] 图标全量改按需引入。
- [ ] `v-model` → `v-model:xxx`；`visible` → `open`；`dropdownClassName` → `popupClassName`。
- [ ] 表单重写（name/数组路径/Promise 校验/自定义控件 inject）。
- [ ] Table 列改用 `bodyCell`/`headerCell`/`customFilter*`。
- [ ] Tree/TreeSelect 改 `treeData` + `fieldNames` + `v-slot:title`。
- [ ] 换肤：去 less 变量，改 ConfigProvider `theme` token；引入 `reset.css` 或 `App` 包裹。
- [ ] 去掉 `babel-plugin-import`。
- [ ] BackTop → FloatButton.BackTop；去掉 `xxxl` 断点；Comment 替换实现。

### 6.3 回归验收重点
- 日期类：区间选择/单选、键盘输入、disabledDate、格式、快捷项、跨时区、Calendar 渲染。
- 表单：校验时机/提示、嵌套字段、动态表单项、自定义控件、提交数据结构。
- 表格：自定义列渲染、筛选/排序/选择、固定列/sticky、展开行、汇总。
- 全站视觉基线：主色、字色、圆角、阴影、分割线、间距（建议 UI 整体走查一遍）。

---

## 7. 参考来源
- 官方 V1→V2 迁移：`https://2x.antdv.com/docs/vue/migration-v2-cn`
- 官方 V2→V3 迁移：`https://antdv.com/docs/vue/migration-v3`
- 官方 V3→V4 迁移：`https://antdv.com/docs/vue/migration-v4`
- 官方 ChangeLog：`https://antdv.com/docs/vue/changelog`
- 本仓库源码：`components/date-picker/RangePicker.tsx`、`components/calendar/index.tsx` 等（2.0 时代实现，用于佐证旧版交互）。
