# Zeron Cloud Web UI System

状态：提案  
版本：0.1  
日期：2026-09-29  
适用项目：`zeron-cloud-web`

## 1. 设计结论

Zeron Cloud Web 不应继续沿用“通用 IoT 管理后台 + 装饰性卡片”的方向。它应该被设计成：

> 面向车辆、设备和云端链路的智能驾驶工程控制台。

界面气质应当是：

- 冷静：减少装饰和无意义动效。
- 精确：优先保证状态、时间、ID、链路和诊断信息可扫描。
- 实时：在线状态、数据更新时间和诊断进度要有明确层级。
- 可操作：高频搜索、筛选、批量处理和详情切换要稳定。
- 可追溯：操作、日志、配置和诊断结果要容易定位。

当前已有的浅色控制台、蓝色主色和紧凑表格基础可以保留，但需要从页面级补丁升级为共享组件设计系统。

## 2. 代码证据

当前项目的主要 UI 组成：

```text
JProLayout
├─ JPageContainer
│  ├─ PageHeader
│  ├─ PageContainer Tabs
│  └─ FullPage
├─ ProSearch
├─ JProTable
├─ CardBox
├─ Descriptions
└─ Device Detail Components
```

关键共享实现：

| 能力 | 当前实现 | 设计影响 |
|---|---|---|
| 应用壳层 | `JProLayout`、`BasicLayoutPage` | 所有页面共用顶部导航和侧栏 |
| 页面容器 | `JPageContainer` | 当前 `inheritAttrs: false`，外部类名未稳定透传 |
| 全高布局 | `src/layout/FullPage.vue` | `fixed` 与 `minHeight` 两套行为，容易导致 Tab 高度不一致 |
| 表格/卡片 | `JProTable` | 表格、卡片、分页、加载和空状态共用，但高度契约不清晰 |
| 搜索 | `ProSearch`、`JAdvancedSearch` | 搜索框在侧栏、工具栏、页面顶部有不同父级约束 |
| 卡片 | `src/components/CardBox/index.vue` | 依赖自由 slot、内联样式和旧装饰背景，容易拼装 |
| 物模型 | `device-detail-metadata`、`MetadataBase` | 产品和设备实例共用，应成为重点基础组件 |
| 详情页 | Product Detail、Instance Detail | 共享头部和 Tab，但内部高度、边框和滚动责任不统一 |

## 3. 当前主要问题

### 3.1 卡片模式是自由拼装，不是数据卡片

当前 `CardBox` 同时承担：

- 图片容器
- 标题容器
- 自定义内容布局
- 状态斜切装饰
- 渐变背景
- 操作栏
- 选中态和遮罩

产品和实例页面通过 slot 和内联样式自行拼装内容，导致：

- 标题位置不稳定。
- 图片尺寸不稳定。
- 状态位置依赖卡片内容。
- 操作按钮平均拉伸，像一组工具栏。
- 产品卡片和实例卡片没有共同的信息层级。
- 宽屏下卡片过宽，信息密度偏低。

### 3.2 高度责任重复

当前详情页高度同时由以下层级控制：

```text
PageContainer
└─ grid-content
   └─ children-content
      └─ FullPage
         └─ j-detail-content
            └─ Tab Component
```

其中部分页面还存在：

- `height: 100%`
- `min-height: 500px`
- `min-height: 600px`
- `scroll: { y: 450 }`
- `bodyStyle`
- Tab 内联 `height`

结果是：

- 配置信息、物模型、设备接入的内容高度不同。
- 运行状态左右两栏无法共享高度。
- 日志表格和诊断列表有自己的高度策略。
- 页面底部空白和内部滚动区域不稳定。

### 3.3 边框和内缩责任重复

当前公共组件存在类似结构：

```text
jtable-body border
├─ header padding 20px
├─ ant-table-wrapper padding 20px
│  └─ ant-table border
└─ pagination padding 20px
```

详情页也存在：

```text
PageHeader border
Tabs side border
j-detail-content border
Descriptions border
inner table border
```

设计系统必须明确：

- 外层 surface 负责主边界。
- 内部表格负责行列分隔。
- 工具栏和分页负责水平分隔线。
- 内部 section 不重复画左右边框。

### 3.4 图标缺少角色层级

当前图标来源和尺寸混杂：

- Ant Design 图标。
- `AIcon`。
- 卡片图片。
- 诊断插画。
- 表格行操作图标。
- 全屏、编辑、搜索等工具图标。

应按角色固定尺寸：

| 角色 | 尺寸 |
|---|---:|
| 表格行内操作 | 14px |
| 普通按钮图标 | 14-16px |
| 工具栏图标 | 16px |
| 全屏/布局切换 | 18px |
| 状态图标 | 16-20px |
| 诊断主视觉 | 独立尺寸，不受普通图标规则影响 |

## 4. 品牌和视觉方向

### 4.1 视觉关键词

```text
Engineering Console
Vehicle Cloud
Real-time State
Traceable Operations
```

中文表达：

```text
工程控制台
车辆云端
实时状态
可追溯操作
```

### 4.2 不采用的方向

- 不使用营销式 Hero、巨型数字和装饰卡片。
- 不使用大面积蓝紫渐变。
- 不使用斜切状态带、发光边框、玻璃拟态。
- 不让所有页面变成相同的卡片网格。
- 不把“科技感”实现成大量渐变和阴影。
- 不用颜色单独表达状态，必须同时提供文本或图标。

### 4.3 推荐的科技感来源

智驾科技感来自信息结构，而不是装饰：

- 状态时间线。
- 设备链路层级。
- 诊断进度。
- 实时数据更新时间。
- 车辆/设备 ID 的精确展示。
- 连接状态、网关状态、产品状态、设备状态的分层。
- 对日志、配置、物模型的可追溯操作。

## 5. 设计 Token

Token 应以 Ant Design `ConfigProvider` 为主，业务语义变量为辅。不要继续在多个 LESS 文件中并行维护不同的字体、圆角和阴影系统。

### 5.1 Light Theme

```less
--zc-bg: #f5f8fc;
--zc-surface: #ffffff;
--zc-surface-muted: #f8fafc;
--zc-surface-active: #eef5ff;

--zc-line: #e4ebf3;
--zc-line-strong: #d5e0ed;

--zc-text: #132033;
--zc-text-secondary: #64748b;
--zc-text-muted: #94a3b8;

--zc-primary: #2563eb;
--zc-primary-hover: #1d4ed8;
--zc-primary-soft: #eef5ff;

--zc-info: #13b8c7;
--zc-success: #20a36a;
--zc-warning: #d98a16;
--zc-danger: #e25555;

--zc-control-height: 32px;
--zc-toolbar-height: 56px;
--zc-tab-height: 44px;
--zc-radius-control: 4px;
--zc-radius-surface: 6px;
--zc-inset: 20px;
```

### 5.2 Spacing

只使用以下间距：

```text
4 / 8 / 12 / 16 / 20 / 24 / 32
```

约束：

- 控件内部：8-12px。
- 工具栏：12px 20px。
- 页面 section 间：16px。
- 主面板内缩：20px。
- 详情页主内容：20px。
- 卡片间距：16px。

### 5.3 Typography

| 角色 | 字号 | 字重 | 行高 |
|---|---:|---:|---:|
| 页面标题 | 20-22px | 600 | 1.35 |
| 区块标题 | 16px | 600 | 1.4 |
| 卡片标题 | 14-16px | 600 | 1.5 |
| 正文/控件 | 14px | 400 | 1.57 |
| 表格辅助信息 | 13px | 400 | 1.5 |
| 时间、ID、描述 | 12px | 400 | 1.5 |

ID、版本、时间戳、地址、协议字段可以使用等宽字体，但普通中文不使用等宽字体。

## 6. 共享组件架构

### 6.1 PageShell

职责：

- 顶部导航。
- 侧栏。
- 页面背景。
- 页面可用高度。
- 语言、用户、通知区域。

不负责：

- 具体页面面板。
- 业务卡片。
- Tab 内部滚动。

### 6.2 `JPageContainer`

需要补齐以下契约：

```text
JPageContainer
├─ page-header
├─ page-tabs
└─ page-grid-content
   └─ page-children-content
```

要求：

- 正确合并 `attrs.class`。
- 提供稳定的根类名。
- 提供 `height: 100%`、`min-height: 0` 的 flex 约束。
- 允许详情页和普通列表页分别定义内容策略。
- 不通过业务页面内联 style 维持高度。

### 6.3 `JDetailContent`

建议新增公共详情内容容器：

```vue
<JDetailContent>
  <template #default>
    ...
  </template>
</JDetailContent>
```

职责：

- 统一主面板背景。
- 统一边框和圆角。
- 统一内容内缩。
- 统一滚动责任。
- 为所有详情 Tab 提供同一高度。

内部规则：

```text
JDetailContent
└─ content-body
   ├─ info
   ├─ split
   ├─ metadata
   ├─ table
   └─ empty
```

### 6.4 `JDetailSplit`

运行状态、设备接入、物模型映射等页面需要统一左右分栏：

```vue
<JDetailSplit :sidebar-width="200">
  <template #sidebar>
    ...
  </template>
  <template #main>
    ...
  </template>
</JDetailSplit>
```

契约：

- 左右区域 `height: 100%`。
- 左栏独立滚动。
- 右栏独立滚动。
- 左栏宽度不由子组件内联 style 决定。
- 主区可以放 `JProTable`、`JDataCard` 或诊断面板。

### 6.5 `JProTable`

统一结构：

```text
jtable-body
├─ jtable-body-header
├─ jtable-body-content
└─ jtable-pagination
```

要求：

- `TABLE` 与 `CARD` 模式共享 toolbar、inset、pagination。
- 通过公共变量控制内缩，不在页面中使用 `bodyStyle` 修正布局。
- 表格模式默认列表。
- 卡片模式只有在实体比较适合浏览时启用。
- 内容区负责滚动，外层页面不被表格高度撑破。
- 内部表格不重复画完整外框。

### 6.6 `JDataCard`

`CardBox` 应演进为语义明确的数据卡片：

```vue
<JDataCard
  :title="item.name"
  :subtitle="item.id"
  :status="item.state"
>
  <template #leading />
  <template #meta />
  <template #actions />
</JDataCard>
```

结构：

```text
data-card
├─ data-card-main
│  ├─ data-card-leading
│  ├─ data-card-heading
│  │  ├─ title
│  │  └─ status
│  └─ data-card-meta
└─ data-card-actions
```

卡片原则：

- 去除渐变、斜切状态带和装饰背景。
- 默认卡片宽度 360-420px。
- 内容区高度 132-148px。
- 操作栏高度 40px。
- 图片 56-64px。
- 标题只允许一行省略。
- 状态固定在标题行，不覆盖内容。
- 操作按钮使用统一 icon + text 或 icon-only + tooltip。
- 产品卡片和实例卡片共用骨架，仅替换字段。

产品卡片信息：

```text
产品名
产品 ID
设备类型
接入方式
发布状态
```

实例卡片信息：

```text
实例名
设备 ID
产品名
在线状态
最后在线时间
```

网格策略：

```css
grid-template-columns: repeat(auto-fit, minmax(360px, 1fr));
gap: 16px;
```

不再用 viewport 宽度简单映射为 1/2/3/4 列。

## 7. 页面设计

### 7.1 列表页

适用于：

- 产品列表。
- 设备实例列表。
- 日志列表。
- 接入配置列表。

结构：

```text
PageHeader
└─ SearchPanel
└─ DataSurface
   ├─ Toolbar
   ├─ Table/Card Content
   └─ Pagination
```

规则：

- SearchPanel 负责筛选，不和表格内容共用边框。
- Toolbar 左侧放创建/批量操作，右侧放模式切换和列设置。
- 默认列表模式。
- 卡片模式只在实体需要图片、状态和快速动作时使用。
- 数据少时不要强行撑满整个视口；可保留稳定最小高度，但不制造大面积空白。

### 7.2 产品详情

一级 Tab：

```text
配置信息 / 物模型 / 设备接入
```

推荐布局：

- 顶部显示产品名、发布状态、应用配置。
- 摘要信息只显示关键数量。
- 内容区使用单一主面板。
- `Descriptions` 使用 38-40px 统一行高。
- 物模型使用独立工具栏和内部滚动。
- 设备接入使用 `JDetailSplit`。

### 7.3 设备实例详情

一级 Tab：

```text
实例信息 / 运行状态 / 物模型 / 设备功能 / 日志管理 / 设备诊断
```

#### 实例信息

- 使用 `JDetailInfo`。
- 描述表格统一标签列宽和行高。
- 编辑动作使用标题内联小图标。

#### 运行状态

```text
JDetailSplit
├─ Sidebar
│  ├─ Search
│  └─ Metadata navigation
└─ Main
   └─ JProTable
```

- 默认列表模式。
- 卡片模式作为次级浏览模式。
- 左右搜索框共享 32px 控件契约。
- 左栏宽度 200px，内部内容不得溢出。
- 右栏表格填充剩余高度。
- 左栏和右栏顶部工具栏保持同一基线。

#### 物模型

- 复用产品物模型编辑器。
- 外层只保留一个内容面板。
- 二级 Tab 使用 40px 高度。
- 工具栏、编辑表格和分组底栏职责清晰。
- 全屏图标 18px，行内编辑图标 14px。

#### 设备功能

- 空状态使用统一 `JEmptyState`。
- 已配置功能时，使用内部 Tab 或功能列表，不重复创建卡片外框。

#### 日志管理

- 复用 `ProSearch + JProTable`。
- 搜索栏和表格面板统一间距。
- 日志内容、时间、类型、动作列使用固定列契约。
- 空状态和加载状态属于表格内容区，不独立撑开页面。

#### 设备诊断

- 诊断头部允许轻量蓝紫语义背景，但不使用大面积渐变。
- 诊断步骤使用状态列表：

```text
状态图标 + 检查项 + 说明 + 结果
```

- `Normal`、`Diagnosing`、`Error` 必须同时显示颜色和文字。
- 诊断列表和日志列表使用相同的行高与分隔线。

## 8. 状态系统

### 8.1 设备状态

| 状态 | 颜色 | 语义 |
|---|---|---|
| Online | `--zc-success` | 正常连接 |
| Offline | `--zc-text-muted` 或 `--zc-danger` | 未连接 |
| Disabled | `--zc-text-muted` | 已禁用 |
| Not Active | `--zc-warning` | 待激活 |
| Diagnosing | `--zc-primary` 或 `--zc-info` | 处理中 |
| Error | `--zc-danger` | 故障 |

颜色必须配合文本、图标或状态点，不能只靠颜色。

### 8.2 状态组件

建议统一 `JStatusBadge`：

```vue
<JStatusBadge
  status="online"
  label="Online"
  variant="dot"
/>
```

支持：

- dot
- tag
- inline
- card
- diagnostic

## 9. 图标系统

| 场景 | 尺寸 |
|---|---:|
| 表格行操作 | 14px |
| 普通按钮 | 14-16px |
| 工具栏 | 16px |
| 全屏/布局切换 | 18px |
| 状态点 | 8px |
| 诊断主图标 | 32-64px |

要求：

- 优先使用现有 Ant Design Icons / AIcon。
- 图标按钮必须有 tooltip。
- 图标与文本垂直居中。
- 不允许内部 svg 被父级 `font-size` 意外压缩。
- 图标按钮的可点击区域至少 24px，移动端至少 44px。

## 10. 响应式规则

验证尺寸：

```text
1440x900
1024x768
768x1024
390x844
```

规则：

- 宽屏列表卡片使用 3 列，内容较多时降为 2 列。
- 1024px 以内详情左右分栏变为上下结构。
- 390px 以内侧栏必须进入移动模式，不得固定占用 208px。
- 表格允许局部横向滚动，页面本身不得横向溢出。
- 搜索工具栏主操作保持首行可见，更多筛选折叠。
- 长 ID、协议名和日志内容必须省略并提供 Tooltip。

## 11. 可访问性和多语言

- 保留键盘焦点样式。
- 图标按钮提供 `aria-label`。
- 状态颜色同时提供文本。
- 中文和英文不能混合显示。
- 验证英文长词、中文长标签、空值、长 ID 和长时间字符串。
- 表格列标题、筛选项、分页和操作按钮必须可键盘访问。

## 12. 实施路线

### P0：建立设计基础

- 以 Ant Design `ConfigProvider` 为主 Token 来源。
- 整理 `console.less`，减少 broad selector 和重复 `!important`。
- 固化 typography、spacing、radius、border、status token。
- 修正 `JPageContainer` 的 class/attrs 透传。
- 修正 `FullPage` 的 flex 高度契约。

### P1：重构共享容器

- 新增 `JDetailContent`。
- 新增 `JDetailSplit`。
- 将 `JProTable` 的内容区、滚动和 inset 责任明确化。
- 抽取 `JSearchPanel` 的 sidebar/toolbar 变体。

### P2：重构数据卡片

- 将 `CardBox` 演进为 `JDataCard`。
- 移除渐变、斜切状态带、装饰背景。
- 删除产品和实例页面的卡片内联布局样式。
- 统一卡片网格为容器驱动。

### P3：迁移详情页

- Product Detail。
- Instance Detail。
- Running。
- Metadata。
- Log。
- Diagnose。
- Device Access。

### P4：视觉和交互回归

- 1440、1024、768、390 四种尺寸。
- 中文、英文切换。
- 列表/卡片切换。
- Loading、Empty、Error、Permission denied。
- 搜索、筛选、分页、刷新、行操作和批量操作。
- 浏览器 console 和失败请求检查。

## 13. 验收标准

### 视觉

- 不再出现旧 CardBox 的装饰渐变和斜切状态带。
- 列表、卡片和详情共用相同的控件高度和间距。
- 详情各 Tab 内容面板高度一致。
- 不出现重复左右边框。
- 图标尺寸按角色一致。
- 运行状态左右分栏不溢出、不产生无意义空白。

### 行为

- 列表默认可扫描。
- 卡片可手动切换。
- 表格筛选和分页保持原行为。
- 详情 Tab 切换、刷新、编辑、诊断和日志操作保持原行为。
- 权限控制和二次确认保持原行为。

### 工程

- 不修改接口协议。
- 不修改路由和权限语义。
- 共享组件改动保持现有公共 API 兼容。
- `pnpm build` 通过。
- Playwright 关键路由回归通过。
- 无新增运行时异常、翻译缺失和页面级横向溢出。

## 14. 非目标

本设计暂不包含：

- 登录页品牌艺术方向重做。
- 远程驾驶 WebRTC 播放器视觉重构。
- 后端接口和数据模型改造。
- 新增地图、三维场景或大屏可视化。
- 重新定义产品业务流程。

本设计只定义 Zeron Cloud Web 的共享界面系统和现有设备/产品管理流程的现代化落地方式。

## 15. 实际组件盘点

本节根据当前仓库代码整理，不是抽象的组件愿望清单。

### 15.1 应用壳层

| 组件 | 当前职责 | 设计结论 |
|---|---|---|
| `BasicLayoutPage` | 顶部导航、侧栏、路由内容 | 保留，收敛 Header/Sider Token |
| `JProLayout` | Ant Pro 布局容器 | 保留，补移动端和 `attrs.class` 契约 |
| `JPageContainer` | 面包屑、标题、Tab、内容区 | 重点重构，统一高度和 class 透传 |
| `FullPage.vue` | 计算页面高度、承载列表/详情 | 重点重构，移除页面依赖的固定高度补丁 |
| `Iframe` | 内嵌页面 | 保持独立滚动，不套普通详情面板 |

### 15.2 数据展示和导航

| 组件 | 当前用途 | 设计方向 |
|---|---|---|
| `JProTable` | 表格、卡片、分页、加载、空数据 | 作为数据容器基础组件 |
| `ProSearch` | 高级搜索、简单搜索、搜索历史 | 统一为 Toolbar/Sidebar 两种布局变体 |
| `CardBox` | 产品、设备、资源、关系卡片 | 重构为 `JDataCard`，保留兼容包装层 |
| `JEmpty` | 空数据 | 统一插画、说明、操作入口和最小高度 |
| `JBadgeStatus` | 在线、启用、诊断等状态 | 统一语义色、文本和图标 |
| `JEllipsis` | ID、名称、描述省略 | 保留，补 Tooltip、复制和键盘行为 |
| `Title` / `TitleComponent` | 区块标题 | 合并为一个 SectionHeader 语义层 |

### 15.3 表单和交互

| 组件 | 当前用途 | 设计方向 |
|---|---|---|
| `PermissionButton` | 权限、确认、加载、按钮 | 保留 API，统一尺寸、状态和 Tooltip |
| `BatchDropdown` | 批量操作 | 保留，统一危险操作分组 |
| `CheckButton` / `RadioButton` | 选择和筛选 | 与状态选择、模式切换区分 |
| `ConfirmModal` / `DragModal` | 确认和拖拽弹窗 | 统一标题、按钮顺序、危险色和关闭行为 |
| `FormItem` / `ValueItem` | 物模型和配置表单 | 统一 label、错误、帮助文本和控件高度 |
| `Upload` / `ImageUpload` | 文件、图片上传 | 统一上传状态、校验错误和预览 |

### 15.4 专业工作台组件

| 组件 | 当前用途 | 设计边界 |
|---|---|---|
| `MonacoEditor` | JSON、脚本、配置编辑 | 保持高密度工程工具，不套普通卡片 |
| `AMapComponent` | 地图、路径、区域 | 采用地图工具栏和状态浮层 |
| `Player` / `WebRtcPlayer` | 视频、远程驾驶 | 保持深色媒体工作台，不使用普通白色 CRUD 面板 |
| `FullCalendar` | 日历和计划 | 使用事件状态色，和普通表格 Token 对齐 |
| `ECharts` / Dashboard Cards | 监控和趋势 | 数据图表优先，减少装饰卡片 |
| `VirtualScroll` | 大量数据 | 保证滚动性能和键盘可达 |

### 15.5 业务域组件

#### Device Manager

- 产品列表和产品详情。
- 设备实例列表和实例详情。
- 设备运行状态。
- 物模型编辑。
- 设备接入。
- 日志和设备诊断。

这是当前共享组件改造的第一优先级，因为 `JProTable`、`ProSearch`、`CardBox`、`FullPage` 和 `Descriptions` 的问题在此集中暴露。

#### Parallel Driving Manager

- 车辆列表。
- 车辆详情。
- 远程控制面板。
- WebRTC 视频。
- 车辆运行状态和诊断。

该域不应被普通 CRUD 视觉强行覆盖。它需要独立的深色媒体工作台、低延迟状态指示和安全操作确认，但应复用全局字体、状态语义和按钮可访问性规范。

#### Rule Engine / Authentication / Resource

- 规则实例、场景、权限、字典、资源和日志。
- 优先复用列表、搜索、表格、表单和弹窗，不强制使用设备卡片或诊断视觉。

## 16. 用户体验模型

### 16.1 用户任务

当前平台用户主要有四种任务：

1. **查找**：通过 ID、名称、状态、产品、时间和标签定位对象。
2. **判断**：快速理解对象当前状态、健康度和最近更新时间。
3. **操作**：编辑、启用、停用、配置、批量处理或进入远程工作台。
4. **追溯**：查看日志、物模型、诊断结果和配置变化。

页面设计必须围绕这四种任务组织，不要用大标题或装饰性卡片占用首屏空间。

### 16.2 列表用户流程

```text
进入列表
→ 默认显示可扫描的数据表
→ 搜索/筛选
→ 查看状态和关键字段
→ 行操作或进入详情
→ 完成后返回原筛选和分页位置
```

要求：

- URL 查询参数保留搜索和筛选状态。
- 列表默认使用 TABLE 模式。
- CARD 模式只作为浏览补充，不替代表格的可比性。
- 批量操作必须有明确的选择态和数量反馈。
- 无数据时说明是“没有匹配结果”还是“尚未创建数据”。

### 16.3 详情用户流程

```text
进入详情
→ 头部确认对象身份和状态
→ Tab 切换到目标工作区
→ 在单一内容面板内完成查看/编辑
→ 操作后给出局部反馈
→ 不重置用户上下文
```

详情页不应让用户在多个嵌套白色面板之间寻找当前工作区。

### 16.4 诊断用户流程

```text
进入诊断
→ 看到总体进度和诊断范围
→ 按检查项查看结果
→ 识别异常原因
→ 跳转配置或重新诊断
```

诊断结果必须区分：

- 未开始。
- 进行中。
- 正常。
- 警告。
- 失败。
- 不适用。

## 17. 共享组件 API 设计

### 17.1 `JDetailContent`

建议接口：

```ts
interface DetailContentProps {
  scroll?: 'container' | 'page';
  bordered?: boolean;
  inset?: 'none' | 'compact' | 'default';
}
```

默认：

```text
scroll: container
bordered: true
inset: default
```

组件不得要求调用方传入 `height: 100%` 才能正常工作。

### 17.2 `JDetailSplit`

建议接口：

```ts
interface DetailSplitProps {
  sidebarWidth?: number;
  gap?: 0 | 8 | 12 | 16 | 24;
  sidebarScroll?: boolean;
  contentScroll?: boolean;
}
```

插槽：

```text
#sidebar
#main
#sidebar-header
#main-header
```

### 17.3 `JDataCard`

建议接口：

```ts
interface DataCardProps {
  title: string;
  subtitle?: string;
  status?: string;
  statusLabel?: string;
  selected?: boolean;
  disabled?: boolean;
  leading?: string;
  actions?: DataCardAction[];
}
```

组件必须支持：

- `loading`
- `disabled`
- `selected`
- `status`
- `empty`
- `permission denied`

### 17.4 `JProTable`

建议新增明确的视觉参数，而不是要求页面写 `bodyStyle`：

```ts
interface ProTableVisualProps {
  mode?: 'TABLE' | 'CARD';
  density?: 'compact' | 'default';
  contentInset?: 'none' | 'default';
  fillHeight?: boolean;
}
```

业务接口、分页、筛选、排序和选择 API 保持兼容。

## 18. 组件状态规范

每个数据组件至少覆盖：

| 状态 | 视觉 | 行为 |
|---|---|---|
| Loading | 局部 Skeleton 或小型 Spinner | 保留容器尺寸 |
| Empty | 插画、解释、可选操作 | 不让内容区无限增高 |
| Error | 错误说明和重试 | 保留筛选和用户输入 |
| Data | 正常内容 | 支持 hover、focus、selected |
| Disabled | 降低对比度 | 保留原因说明 |
| Permission denied | 说明权限不足 | 不伪装成空数据 |

禁止用纯白空白区域同时表达 Loading、Empty 和 Error。

## 19. 各类组件的风格基线

### Button

- 默认 32px。
- 主要操作使用蓝色实心按钮。
- 次要操作使用描边或默认按钮。
- 危险操作使用红色，仅在确认上下文中使用。
- 图标按钮至少 24px 可点击区域。
- 中文按钮不自动产生视觉空格。

### Input / Select / DatePicker

- 默认 32px。
- 文字 14px。
- placeholder 14px，颜色 `--zc-text-muted`。
- 搜索组件内部 affix input 使用 30px，给外层边框留出空间。
- 不允许输入层覆盖外层底边。

### Table

- 表头 36-40px。
- 数据行 40px。
- 操作列宽度稳定。
- 省略长 ID、协议名、日志内容。
- 外层 surface 和内部表格不重复画完整边框。

### Descriptions

- 详情信息行统一 56px；密集信息可以使用 40px。
- 标签和内容垂直居中。
- 标签列宽度由表格布局统一决定，不被单个按钮撑高。
- 内容按钮必须使用 `vertical-align: middle`。

### Modal / Drawer

- 标题明确描述任务。
- 主要操作在右侧。
- 危险操作有二次确认。
- 表单错误在字段附近出现。
- 长内容使用内部滚动，不让 Modal 超出视口。

### Empty / Loading

- 空状态最小高度由容器决定。
- Loading 不使用整页白色遮罩，除非是不可中断操作。
- 文案明确区分“暂无数据”“没有匹配结果”“无权限”。

## 20. 业务风格边界

并非所有页面都要使用同一种卡片或详情壳。

| 域 | 共享基础 | 领域特化 |
|---|---|---|
| IoT CRUD | PageShell、Search、Table、Descriptions、Status | 物模型、设备接入 |
| 车辆列表 | PageShell、Status、DataCard、Descriptions | 车辆状态、会话状态 |
| 远程驾驶 | Header、Status、Modal、Permission | 视频、控制台、低延迟状态 |
| 规则引擎 | Search、Table、Form、Modal | 规则流程和调试器 |
| 认证管理 | Search、Table、Form、Permission | 权限树和角色语义 |
| 地图/路径 | Panel、Toolbar、Status | 地图操作和路径编辑 |

共享组件负责一致性，领域组件负责准确表达业务。不能为了统一而把远程驾驶面板做成普通白色表格，也不能把所有普通列表都做成大卡片。

## 21. 迁移清单

### 共享基础层

- [ ] 修正 `JPageContainer` 的 `attrs.class` 和样式透传。
- [ ] 重构 `FullPage.vue` 的 flex 高度契约。
- [ ] 给 `JProTable` 增加稳定的 content wrapper。
- [ ] 抽取 `JDetailContent`。
- [ ] 抽取 `JDetailSplit`。
- [ ] 将 `ProSearch` 的宽度和控件尺寸交给布局变体。
- [ ] 将 `CardBox` 改为兼容包装的 `JDataCard`。

### IoT 页面

- [ ] 产品列表 TABLE/CARD。
- [ ] 实例列表 TABLE/CARD。
- [ ] 产品详情三个 Tab。
- [ ] 实例详情六个 Tab。
- [ ] 运行状态左右分栏。
- [ ] 物模型编辑器。
- [ ] 设备接入配置。
- [ ] 日志和诊断。

### 其他域

- [ ] 资源和接入配置卡片。
- [ ] 权限/字典/日志表格。
- [ ] 车辆列表和车辆详情。
- [ ] 远程驾驶控制台单独视觉审查。

## 22. 验证矩阵

### 路由

至少覆盖：

```text
/iot/device/Product?q&target
/iot/device/Product/detail/parallel-driving-joystick
/iot/device/Instance?q&target
/iot/device/Instance/detail/L584C4VC9SD001333
/iot/device/Instance/detail/JYS002
/iot/device/Instance/detail/JYS002?tab=Diagnose
/parallel-driving/vehicle-list
/authentication/Log
```

### 视口

```text
1440x900
1024x768
768x1024
390x844
```

### 检查项

- 页面无意外横向滚动。
- 搜索框和按钮高度对齐。
- 表格和卡片模式能切换。
- 详情各 Tab 高度和滚动责任稳定。
- 空数据、加载、错误、无权限状态可理解。
- 中文和英文不混排。
- 图标按钮有 Tooltip 和可见焦点。
- 没有新的 Vue runtime error、Ant Design warning 或失败请求。

## 23. 设计决策摘要

1. 采用浅色、工程控制台风格，不引入夸张科技装饰。
2. 以 Ant Design Token 和少量车辆/设备语义 Token 为唯一视觉来源。
3. 先改共享组件，再迁移业务页面。
4. `JProTable` 负责统一数据容器，`JDataCard` 负责统一卡片结构。
5. 详情页使用 `JDetailContent` 和 `JDetailSplit`，不让每个页面自行维护高度。
6. 运行状态默认列表，卡片作为可选浏览模式。
7. 保留远程驾驶、地图、诊断等领域的特化表达。
8. 不改变接口、路由、权限和业务流程。

这份设计的目标不是让所有页面看起来一样，而是让所有页面在同一套工程规则下工作：可扫描、可操作、可诊断、可追溯，并且体现车辆与设备云端管理的真实工作属性。

## 24. Zota Web 颜色和风格对比

参考项目：

```text
/Users/minyi/workspace/autodrive/zota-web
```

本次对比基于其实际代码：

- `src/theme/lightTheme.ts`
- `src/theme/darkTheme.ts`
- `src/theme/constants.ts`
- `src/index.css`
- `src/components/patterns/DeviceCard.tsx`
- `src/components/patterns/FilterBar.tsx`
- `src/components/layout/StandardDetailLayout.tsx`
- `src/components/shared/CardPrimitives.ts`
- `src/components/common/StatusTag.tsx`

### 24.1 可以直接借鉴的部分

#### 颜色基础

Zota 使用的基础颜色和当前 Zeron Cloud 方向高度一致：

| 语义 | Zota | 当前 Zeron Cloud | 决策 |
|---|---|---|---|
| Primary | `#2563eb` | `#2563eb` | 保持 |
| Success | `#059669` | `#20a36a` | 采用 Zota Emerald |
| Warning | `#ea580c` | `#d98a16` | 采用更清晰的 Orange |
| Error | `#dc2626` | `#e25555` | 采用更明确的 Red |
| Info | `#0891b2` | `#13b8c7` | 采用 Zota Cyan |
| Page background | `#f8fafc` | `#f5f8fc` | 采用 `#f8fafc` |
| Border | `#e2e8f0` | `#e4ebf3` | 采用 Slate-200 |
| Secondary border | `#f1f5f9` | `#d5e0ed` | 采用更轻的 Slate-100 |
| Main text | `#0f172a` | `#132033` | 采用 Zota Slate-900 |
| Secondary text | `#475569` | `#64748b` | 采用更清晰的 Slate-600 |

这个选择的原因不是“颜色更漂亮”，而是 Zota 已经通过 Ant Design Theme Token、表格、卡片、状态标签和暗色主题验证过这组颜色的可用性。

#### 组件 Token

Zota 已经形成了较完整的 Ant Design Token 方案：

- `borderRadius: 6px`
- `borderRadiusLG: 8px`
- `borderRadiusSM: 4px`
- `controlHeight: 32px`
- `fontSize: 14px`
- `fontSizeSM: 13px`
- `margin: 16px`
- `marginLG: 24px`
- `boxShadow: 0 1px 2px rgba(...)`
- `boxShadowSecondary: 0 4px 12px rgba(...)`

这些值与 Zeron Cloud 的实际控件密度相符，应该成为 Ant Design `ConfigProvider` 的基础来源。

#### 页面结构

Zota 的以下结构值得采用其设计思想：

- `StandardListLayout`
- `StandardDetailLayout`
- `SearchLayout`
- `FilterBar`
- `StatusTag`
- `DeviceCard`
- `CardPrimitives`

Zeron Cloud 不需要复制 React 代码，但应该在 Vue 组件中形成对应的公共能力：

```text
JStandardListLayout
JStandardDetailLayout
JFilterBar
JStatusTag
JDataCard
JDetailContent
```

### 24.2 不应直接复制的部分

#### OTA 领域语义

Zota 使用：

```text
targets
distributions
rollouts
actions
```

这些语义不能直接映射到 Zeron Cloud。Zeron Cloud 应使用：

```text
devices
products
connections
telemetry
diagnosis
remote control
```

因此颜色语义要重新绑定：

| Zeron Cloud 语义 | 推荐颜色 |
|---|---|
| Online / Healthy | Emerald |
| Realtime / Connected | Cyan |
| Processing / Diagnosing | Blue |
| Warning / Waiting | Orange |
| Offline / Disabled | Neutral |
| Fault / Connection failed | Red |

#### Zota 的 branded surface

Zota 有 `surface-targets`、`surface-distributions`、`surface-rollouts` 等半透明业务背景。Zeron Cloud 不直接复制这些命名，应改为：

```text
surface-device
surface-product
surface-connection
surface-diagnosis
```

并且只在摘要或状态局部使用，不能把整个页面做成多色卡片墙。

#### Dark Theme

Zota 的深色主题采用：

```text
page: #0b0f14
surface: #141a21
elevated: #1b232d
primary: #3b82f6
info: #22d3ee
```

这套主题适合远程驾驶、视频和实时诊断工作台，但不建议现在直接把所有 Zeron Cloud 页面切换到暗色。

最终决定：

- 普通 IoT 管理页面：先完成 Light Theme。
- 远程驾驶控制台：单独采用 Dark Industrial Theme。
- 诊断和实时数据：允许使用深色局部面板，但不改变普通 CRUD 页面。

## 25. 最终颜色决策

### 25.1 Light Theme

Zeron Cloud 最终采用以下颜色基线：

```less
--zc-bg: #f8fafc;
--zc-surface: #ffffff;
--zc-surface-muted: #f8fafc;
--zc-surface-inset: #f1f5f9;

--zc-border: #e2e8f0;
--zc-border-secondary: #f1f5f9;
--zc-border-hover: #cbd5e1;

--zc-text: #0f172a;
--zc-text-secondary: #475569;
--zc-text-muted: #94a3b8;

--zc-primary: #2563eb;
--zc-primary-hover: #1d4ed8;
--zc-primary-soft: #eff6ff;

--zc-success: #059669;
--zc-success-soft: #ecfdf5;
--zc-warning: #ea580c;
--zc-warning-soft: #fff7ed;
--zc-danger: #dc2626;
--zc-danger-soft: #fef2f2;
--zc-info: #0891b2;
--zc-info-soft: #ecfeff;
```

### 25.2 Domain mapping

```text
设备在线：success
设备离线：neutral / warning
设备禁用：neutral
连接建立中：info
诊断中：primary
诊断异常：danger
配置等待确认：warning
实时通信：info
```

状态标签必须同时包含：

- 状态点或图标。
- 状态文本。
- 必要时提供最近更新时间。

### 25.3 不采用的颜色用法

- 不用紫色作为全局主色。
- 不用渐变表达普通状态。
- 不用高饱和红色装饰普通删除按钮。
- 不用蓝色背景承载蓝色文字。
- 不用颜色替代状态文本。
- 不为每种业务对象设置独立主色，避免页面变成彩色分类面板。

## 26. Zota 设计经验对 Zeron Cloud 的具体转译

| Zota Web 能力 | Zeron Cloud 转译 |
|---|---|
| `StandardListLayout` | `JPageContainer + ProSearch + JProTable` |
| `StandardDetailLayout` | `JPageContainer + JDetailContent + Tabs` |
| `FilterBar` | `ProSearch` 的 toolbar/advanced 两种模式 |
| `DeviceCard` | `JDataCard`，适配产品和设备实例 |
| `StatusTag` | `JStatusTag`，适配 online/offline/diagnosis |
| `ActionCell` | 表格操作列和卡片操作栏 |
| `RealtimeProgressBar` | 设备诊断和连接状态进度 |
| `WebSocketIndicator` | 设备实时数据连接状态 |
| `LiveActivityFeed` | 设备日志和诊断事件时间线 |
| `SectionCard` | 仅用于独立工作区，不用于所有内部内容 |

## 27. 最终决策

结论：

> 可以借鉴 Zota Web，而且应该借鉴它的颜色 Token、Ant Design 主题配置、状态组件和标准页面布局；但不复制 OTA 的业务语义和所有视觉装饰。

最终方向：

1. **颜色**：以 Zota 的 Slate + Blue + Emerald + Orange + Red + Cyan 为基础。
2. **组件**：借鉴 Zota 的 `StandardListLayout`、`StandardDetailLayout`、`FilterBar`、`StatusTag`、`DeviceCard` 思路。
3. **布局**：保留 Zeron Cloud 当前 Vue/Ant Design 体系，重构 `JPageContainer`、`FullPage`、`JProTable`、`CardBox`。
4. **气质**：Light Theme 是冷静的智能驾驶工程控制台；Dark Theme 只用于远程驾驶、视频和诊断工作台。
5. **卡片**：由自由 slot 拼装升级为语义化 `JDataCard`，产品和设备实例共用结构。
6. **状态**：以设备在线、连接、诊断和故障为核心，不照搬 OTA rollout 状态。
7. **验证**：先改共享 Token 和组件，再迁移页面，最后以真实路由和真实数据回归。

这是一套稳健的借鉴方案：借鉴 Zota 已经验证过的颜色和组件工程经验，同时保留 Zeron Cloud 对设备、车辆和智驾链路的业务表达。

## 28. 全量遗漏审计

以下是对当前仓库前端能力的补充审计。它们不全部归入同一个视觉模板，但都属于完整用户体验设计的范围。

### 28.1 认证、路由和权限

当前路由和会话流程包含：

- 登录页。
- OAuth2 / 微信授权。
- 分享授权页。
- 重新登录。
- Token Jump / Token 失效。
- 服务端动态菜单。
- 微前端子应用。
- 权限按钮和权限提示。

体验规则：

- 未登录、Session 失效、无权限和资源不存在必须是不同状态。
- 无权限操作不能只隐藏按钮；用户进入受限页面时要有清晰说明。
- Token 失效跳转必须保留原始目标信息，但不能泄漏敏感查询参数。
- 动态菜单加载期间显示轻量路由加载状态，不显示空白主页面。
- 子应用加载失败要有明确的“应用加载失败/重新加载”状态。
- 退出登录、重新登录和授权过期要保持一致的确认和反馈风格。

权限按钮视觉规则：

```text
有权限：正常操作按钮
无权限：保留操作位置时显示禁用/提示状态
危险操作：按钮颜色 + PopConfirm + 明确后果
```

### 28.2 国际化和内容

项目支持中文和英文，且模块语言通过 glob 动态加载。设计必须考虑：

- 英文按钮通常比中文更长。
- 英文状态词可能改变表格列宽。
- 产品 ID、协议名称和网关名称不可依赖中文长度。
- 搜索 placeholder 需要支持省略，不得撑高控件。
- 不能出现中文页面壳层和英文业务内容混杂。
- 日期、时间、相对时间和时区显示必须统一。
- 错误信息、空状态和权限提示必须有中英文版本。

推荐做法：

- 所有列标题使用稳定列宽。
- 操作列使用 icon + Tooltip 或合理的最小宽度。
- 详情标签列允许换行，但行高由公共 Descriptions 组件控制。
- 语言切换后不重置当前页面筛选和 Tab，除非组件无法安全保留。

### 28.3 主题和配置中心

`useSystemStore` 当前支持：

- 主题状态。
- 系统 Logo。
- 系统标题。
- 前端配置。
- 语言。
- 地图和路径配置。
- 微前端配置。

主题设计边界：

- 后端配置的 Logo、标题、背景图属于品牌配置，不应被控制台公共样式覆盖。
- 登录页保留独立品牌艺术方向。
- 普通管理页面使用统一 Light Theme。
- Dark Theme 先为远程驾驶、视频和诊断工作台预留，不默认全局开放。
- 主题变量必须通过 `ConfigProvider` 和语义 CSS Token 注入，禁止业务页面硬编码一套新颜色。

### 28.4 微前端和内嵌页面

当前使用 `@micro-zoe/micro-app`，并有 `Iframe` 布局。

内嵌应用体验要求：

- 子应用不能覆盖主应用 Header、语言和用户菜单。
- 子应用页面需要声明自己的内容滚动容器。
- 子应用加载中使用主应用一致的 Loading。
- 子应用失败显示错误状态和重试，而不是空白。
- 子应用主题至少能读取主应用的 Light/Dark 语义变量。
- 内嵌页面的边框只由一个宿主层负责。

### 28.5 Dashboard 和图表

当前存在 ECharts、Gauge、趋势图、时间线、网络卡片和 HomeView。

Dashboard 规则：

- Dashboard 是监控工作区，不是统计卡片集合。
- 关键指标、异常指标和实时变化要有优先级。
- 图表容器必须有稳定高度，不能由图表初始化时的 0 宽高决定。
- 空图表要说明无数据原因。
- 图表颜色与状态色保持语义一致。
- 图例、Tooltip 和坐标轴支持中英文。
- 低频信息放入详情或展开区域，避免首屏过密。
- 图表不使用装饰性渐变作为主要信息。

### 28.6 地图和路径

当前有高德地图、GeoJSON、区域搜索、路径简化和地图选择器。

地图工作区应采用：

```text
地图主视图
├─ 左上搜索/筛选
├─ 右上图层/定位工具
├─ 底部状态摘要
└─ 点击对象详情浮层
```

要求：

- 地图背景、标记、路径和状态色具有足够对比度。
- 地图错误和 Key 缺失使用局部错误状态。
- 地图工具按钮保持 32px，移动端至少 44px。
- 路径编辑不能依赖普通白色卡片边框。
- 路径、车辆、设备和告警使用不同图形语义，不只依赖颜色。

### 28.7 WebRTC、播放器和远程驾驶

当前有 `Player`、xgplayer、FLV/HLS、WebRTC 播放器、视频格和远程驾驶控制组件。

这部分必须使用独立的 Dark Industrial 工作台：

- 深色中性背景。
- 视频画面作为主区域。
- 控制区使用高对比按钮。
- 紧急停止使用明显但克制的危险样式。
- 连接、延迟、帧率、音视频状态有固定位置。
- 黑屏、连接中、重连、无权限、设备离线分别表达。
- 播放器控件不能被普通全局 `.ant-*` 规则覆盖。
- 所有高风险操作必须有权限、确认和可追溯反馈。

### 28.8 Monaco、协议和代码编辑

Monaco 用于 JSON、协议、脚本和配置编辑。它不应套普通表单样式。

规则：

- 编辑器区域使用深色或高对比代码主题。
- 工具栏、保存、格式化、校验和错误列表独立布局。
- JSON 解析错误定位到行列。
- 未保存状态明确提示。
- 代码编辑器高度由工作区决定，不由 Modal 内容自然撑开。
- 语言切换和协议切换不得丢失未保存内容。

### 28.9 上传、图片、裁剪和文件

当前有普通上传、图片上传、Cropper、JSON 导入、CSV/Excel 导入。

统一状态：

```text
准备上传 → 上传中 → 成功 → 失败 → 可重试
```

要求：

- 文件大小、类型、数量限制在控件附近说明。
- 上传失败保留文件名和失败原因。
- 图片预览、裁剪和删除操作可恢复。
- JSON/CSV/Excel 导入提供格式说明和示例。
- 危险覆盖操作需要确认。
- 不用空白区域表示正在上传。

### 28.10 日历、时间和计划

FullCalendar 和时间选择组件需要统一：

- 当前时区和语言。
- 周/月/日视图切换。
- 事件状态色。
- Hover Tooltip。
- 空日期和无事件状态。
- 事件详情和编辑弹窗。
- 手机端日历不依赖横向页面滚动。

### 28.11 虚拟滚动和大数据

当前有 `VirtualScroll`、物模型表格和大量设备/日志列表。

性能体验要求：

- 大数据列表优先局部虚拟滚动。
- 页面滚动和表格滚动只保留一个主要责任。
- 虚拟滚动加载时保留稳定行高。
- 筛选和排序时保留滚动位置策略。
- 大型物模型编辑器避免一次渲染所有弹窗内容。
- WebSocket 实时数据更新不能造成整页刷新和卡片跳动。

### 28.12 错误、加载和恢复

统一错误层级：

```text
字段错误：字段旁提示
模块错误：模块内错误 + 重试
页面错误：页面级错误 + 返回/重试
会话错误：重新登录
子应用错误：子应用加载错误
```

错误页面不能只显示技术异常，也不能静默吞掉请求失败。

### 28.13 设计系统边界

最终建议把组件分为三层：

#### Foundation

- Ant Design Theme Token。
- Typography。
- Spacing。
- Border / Radius / Shadow。
- Status Color。
- Icon Size。
- Motion。

#### Platform Patterns

- PageShell。
- PageHeader。
- DetailContent。
- DetailSplit。
- SearchPanel。
- ProTable。
- DataCard。
- StatusTag。
- EmptyState。
- PermissionButton。
- StandardModal。

#### Domain Modules

- Device Manager。
- Product Manager。
- Parallel Driving。
- Rule Engine。
- Authentication。
- Resource / Link。

Foundation 不知道业务。Platform Patterns 不知道具体 API。Domain Modules 只组合平台模式并提供业务数据。

## 29. 最终完整性结论

当前设计文档已经覆盖：

- 视觉 Token 和颜色决策。
- Zota Web 借鉴边界。
- 应用壳层。
- 列表、表格、卡片和搜索。
- 产品/设备详情。
- 运行状态、物模型、日志和诊断。
- 认证、权限、动态路由和微前端。
- 国际化。
- Dashboard 和图表。
- 地图和路径。
- WebRTC 和远程驾驶。
- Monaco 和协议编辑。
- 上传和文件导入。
- 日历和计划。
- 虚拟滚动和实时数据。
- Loading、Empty、Error、Permission 状态。
- 响应式、无障碍和验收验证。

最终设计判断：

> Zeron Cloud Web 的现代化方向不是“把所有页面变得更漂亮”，而是建立一套真实服务于车辆、设备、连接、诊断和远程操作的工程界面系统。

颜色借鉴 Zota，结构借鉴 Zota 的标准布局思想，业务状态和工作台表现由 Zeron Cloud 自己定义。所有视觉优化必须先落到共享组件和 Token，再落到业务页面。

## 30. 首阶段落地记录

日期：2026-09-29

已落地：

- 产品列表和设备实例列表默认使用 TABLE。
- 保留用户主动切换到 CARD 的能力。
- 主列表卡片统一为白色 surface、轻边框、紧凑状态标签和底部操作栏。
- 移除 CardBox 的渐变背景、斜切状态带和顶部装饰线。
- 统一 CardBox 图片、状态、标题、元信息和操作区的视觉层级。
- 统一搜索控件的高度、字体、按钮、图标、affix wrapper 和底边处理。
- 统一详情页信息表的行高、按钮垂直对齐和边框合并。
- 运行状态左栏和右侧表格的搜索工具栏基线对齐。

本阶段明确不改：

- 页面接口和请求参数。
- 路由、权限和业务数据结构。
- FullPage 的全局高度行为。
- 地图、播放器、WebRTC、远程驾驶控制台。

## 31. 远控 TODO

远控相关设计和实现单独排期，不参与普通控制台样式迁移：

- `WebRtcPlayer` 和共享 WebRTC Session。
- 远控视频墙和多路播放器。
- 远控控制区、底盘状态和 HUD。
- 远控全屏工作台。
- 远控连接状态、重连、黑屏和退出流程。

远控工作台将使用独立的 Dark Industrial Theme，但必须继续复用全局权限、状态、弹窗和可访问性契约。

## 32. 当前视觉风格定稿

风格名称：**Zeron Engineering Console**

中文定位：**Zeron 智驾工程控制台**

### 32.1 风格定义

这套风格不是营销型“未来科技”，而是面向真实设备和车辆云端操作的工程界面：

```text
冷静的中性色
+ 稳定的蓝色主操作
+ 清晰的在线/连接/诊断状态
+ 紧凑的数据密度
+ 可追溯的操作反馈
```

用户应当感受到：

- 页面可信。
- 状态明确。
- 操作可控。
- 数据可追溯。
- 设备和车辆正在被工程化管理。

### 32.2 颜色定稿

```text
页面背景：#f8fafc
内容背景：#ffffff
浅层背景：#f1f5f9
边框：#e2e8f0
主文本：#0f172a
辅助文本：#475569
弱文本：#94a3b8

主色：#2563eb
主色 Hover：#1d4ed8
实时通信：#0891b2
正常/在线：#059669
警告/等待：#ea580c
错误/故障：#dc2626
```

颜色只表达业务语义，不作为装饰性配色。

### 32.3 卡片定稿

所有主列表默认使用表格。用户主动切换卡片后，卡片采用以下结构：

```text
单一外层边界
├─ 顶部 2px 主色系统线
├─ 设备身份区
│  ├─ 56px 设备图标
│  ├─ 标题
│  ├─ 状态胶囊
│  └─ 两列关键元信息
└─ 统一操作 Footer
```

卡片禁止：

- 渐变背景。
- 斜切状态带。
- 不同页面各自设置图片尺寸。
- 独立悬浮的按钮小卡片。
- 大面积空白和无意义装饰。

卡片允许：

- 轻量蓝色系统线。
- 中性色 surface。
- 状态语义色胶囊。
- 设备身份图标容器。
- 操作区的细分隔线。

### 32.4 详情页定稿

详情页只保留一个主内容 surface：

```text
PageHeader
└─ PageTabs
   └─ DetailContent
      ├─ Info
      ├─ Metadata
      ├─ Split Workspace
      ├─ Table
      └─ Diagnosis
```

规则：

- PageHeader 和 Tab 不重复画左右边框。
- DetailContent 负责主边界。
- Descriptions 负责字段网格。
- 内部表格不重复画完整外框。
- 详情 Tab 共享高度和滚动责任。

### 32.5 图标定稿

```text
表格操作：14px
普通按钮：14-16px
工具栏：16px
全屏/布局：18px
状态点：8px
诊断主图标：32-64px
```

图标风格保持线性、简洁、可识别。图标不能因为父级字号或 affix wrapper 规则被压缩。

### 32.6 交互定稿

- 默认列表模式，卡片模式是显式切换。
- 搜索控件统一 32px 高度。
- 外层搜索框 32px，内部 affix input 30px，避免底边被覆盖。
- 所有异步数据区覆盖 Loading、Empty、Error、Permission 四态。
- 所有危险操作保留确认。
- 所有状态同时显示颜色和文字。
- Hover 不改变尺寸，不推动相邻内容。
- Focus 必须可见。

### 32.7 领域边界

普通设备/产品管理使用 Light Engineering Console。远控、视频、WebRTC 和沉浸式诊断不套普通卡片规则，继续保留为独立 Dark Industrial Workbench，纳入远控 TODO。

### 32.8 维护规则

后续新增页面必须先回答：

1. 这是列表、详情、工作台还是选择器？
2. 是否应默认使用表格？
3. 是否需要 `JDetailContent` 或 `JDetailSplit`？
4. 是否能复用 `JProTable`、`ProSearch`、`JDataCard`？
5. 状态属于在线、连接、诊断、警告还是故障？
6. 是否引入了新的颜色、圆角、间距或阴影？

没有明确的领域理由，不新增视觉 Token，不新增页面级 CardBox 变体，不通过内联样式修复共享布局。

## 33. 组件一致性审计与实施记录（2026-09-29）

### 33.1 已处理

- `JProTable` 移除重复 DOM id 和全局 `window.onresize` 赋值，按实例容器尺寸计算卡片列数；卡片操作不再误触发整卡选择。
- `ConfirmModal` 补齐 `content` 声明与空回调保护；图片上传类型或大小校验失败时不再进入裁剪。
- 控制台补齐 `--ziot-primary-hover`，并将卡片成功态文字从主色改为成功语义色。
- 根目录 `TitleComponent` 与设备模块的重复实现合并；根标题、`JTitle` 与图片上传边框不再使用旧主色 `#1890ff`。
- `ProSearch/JAdvancedSearch` 增加 `toolbar/modal/sidebar` 视觉变体；批量导入产品选择和设备关联选择改为变体，删除对应局部搜索 padding 覆盖。产品、实例工具栏及批量导入弹框已在真实路由验证尺寸与输入框底边。
- 以上均保持现有页面布局、表格默认模式、接口和业务流程不变。

### 33.2 下一阶段按依赖顺序处理

1. **状态语义**：审计 `BadgeStatus/color.js` 与控制台状态 Token；明确在线、运行、连接、诊断是否共用颜色，再一次性修改 `es/lib`，避免将不同业务状态误归为同一色。
2. **搜索变体后续**：将其余已验证的弹框和侧栏调用逐项接入 `toolbar/modal/sidebar`；当前只迁移了批量导入与设备关联选择，尚未移除工具栏兼容用的 `!important`。设备关联选择入口未在本次账号下完成浏览器实测。
3. **空状态**：以现有 `JEmpty` 为内核增加容器感知的布局变体，分批移除 `margin-top: 100px/200px/220px`；需要覆盖列表、侧栏、详情、弹框四类父容器。
4. **卡片契约**：将 `CardBox` 的身份区、标题、状态和操作区收敛为语义 API，迁移前保留现有 Slot 兼容层，并补键盘操作和焦点可见性。
5. **高度契约**：联合审查 `FullPage`、`JPageContainer` 和详情内容的滚动/高度责任；在产品、设备、车辆和规则路由回归通过前，不改变宽度、高度或 Tab 几何。
6. **上传契约**：合并 `ImageUpload`/`ProUpload` 的图片格式、尺寸、裁剪和禁用态；暂不改变现有 `v-model`/`update:value` 接口。

远控、视频、地图、播放器和 HUD 仍按第 31 节冻结，不纳入普通控制台样式替换。
