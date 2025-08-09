# 设计系统规范

## 🎨 视觉基础

### 颜色系统

#### 主色调 (Primary Colors)
```css
/* 主品牌色 */
--primary-50: #f0f9ff;
--primary-100: #e0f2fe;
--primary-200: #bae6fd;
--primary-300: #7dd3fc;
--primary-400: #38bdf8;
--primary-500: #0ea5e9;  /* 主色 */
--primary-600: #0284c7;
--primary-700: #0369a1;
--primary-800: #075985;
--primary-900: #0c4a6e;
```

#### 辅助色系 (Secondary Colors)
```css
/* 成功色 */
--success-500: #10b981;
--success-100: #d1fae5;

/* 警告色 */
--warning-500: #f59e0b;
--warning-100: #fef3c7;

/* 错误色 */
--error-500: #ef4444;
--error-100: #fee2e2;

/* 信息色 */
--info-500: #3b82f6;
--info-100: #dbeafe;
```

#### 中性色系 (Neutral Colors)
```css
/* 文本色 */
--text-primary: #111827;    /* 主要文本 */
--text-secondary: #6b7280;  /* 次要文本 */
--text-tertiary: #9ca3af;   /* 辅助文本 */
--text-disabled: #d1d5db;   /* 禁用文本 */

/* 背景色 */
--bg-primary: #ffffff;      /* 主背景 */
--bg-secondary: #f9fafb;    /* 次背景 */
--bg-tertiary: #f3f4f6;     /* 辅助背景 */

/* 边框色 */
--border-primary: #e5e7eb;  /* 主边框 */
--border-secondary: #f3f4f6; /* 次边框 */
```

### 字体系统

#### 字体族
```css
/* 主字体 */
--font-family-primary: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;

/* 等宽字体 */
--font-family-mono: "SF Mono", Monaco, Inconsolata, "Roboto Mono", Consolas, "Courier New", monospace;
```

#### 字号规范
```css
/* 标题字号 */
--text-xs: 0.75rem;     /* 12px */
--text-sm: 0.875rem;    /* 14px */
--text-base: 1rem;      /* 16px - 基准字号 */
--text-lg: 1.125rem;    /* 18px */
--text-xl: 1.25rem;     /* 20px */
--text-2xl: 1.5rem;     /* 24px */
--text-3xl: 1.875rem;   /* 30px */
--text-4xl: 2.25rem;    /* 36px */
--text-5xl: 3rem;       /* 48px */
```

#### 字重规范
```css
--font-light: 300;
--font-normal: 400;
--font-medium: 500;
--font-semibold: 600;
--font-bold: 700;
```

#### 行高规范
```css
--leading-tight: 1.25;    /* 紧凑行高 */
--leading-normal: 1.5;    /* 正常行高 */
--leading-relaxed: 1.625; /* 宽松行高 */
```

### 间距系统

#### 基础间距单位
```css
/* 8px 基础单位系统 */
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-5: 1.25rem;   /* 20px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */
--space-20: 5rem;     /* 80px */
```

#### 组件内边距
```css
/* 按钮内边距 */
--btn-padding-sm: 0.5rem 0.75rem;   /* 8px 12px */
--btn-padding-md: 0.75rem 1rem;     /* 12px 16px */
--btn-padding-lg: 1rem 1.5rem;      /* 16px 24px */

/* 输入框内边距 */
--input-padding-sm: 0.5rem 0.75rem;
--input-padding-md: 0.75rem 1rem;
--input-padding-lg: 1rem 1.25rem;
```

### 圆角系统
```css
--radius-none: 0;
--radius-sm: 0.125rem;    /* 2px */
--radius-base: 0.25rem;   /* 4px */
--radius-md: 0.375rem;    /* 6px */
--radius-lg: 0.5rem;      /* 8px */
--radius-xl: 0.75rem;     /* 12px */
--radius-2xl: 1rem;       /* 16px */
--radius-full: 9999px;    /* 完全圆角 */
```

### 阴影系统
```css
--shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
--shadow-base: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
--shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
--shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
--shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
--shadow-2xl: 0 25px 50px -12px rgb(0 0 0 / 0.25);
```

## 🧩 组件规范

### 按钮 (Button)

#### 尺寸规范
- **小号 (Small)**: 32px 高度，12px 内边距
- **默认 (Medium)**: 40px 高度，16px 内边距  
- **大号 (Large)**: 48px 高度，24px 内边距

#### 状态规范
- **Default**: 默认状态
- **Hover**: 鼠标悬浮，背景色变深 10%
- **Active**: 点击状态，背景色变深 20%
- **Disabled**: 禁用状态，透明度 50%
- **Loading**: 加载状态，显示加载图标

#### 类型变体
- **Primary**: 主要按钮，使用品牌主色
- **Secondary**: 次要按钮，使用边框样式
- **Tertiary**: 文本按钮，仅文字无背景
- **Danger**: 危险按钮，使用错误色

### 输入框 (Input)

#### 尺寸规范
- **小号**: 32px 高度
- **默认**: 40px 高度
- **大号**: 48px 高度

#### 状态规范
- **Default**: 默认状态，边框色 `--border-primary`
- **Focus**: 聚焦状态，边框色为主色，添加阴影
- **Error**: 错误状态，边框色为错误色
- **Disabled**: 禁用状态，背景色变灰

### 卡片 (Card)

#### 基础规范
- **背景**: 白色背景
- **边框**: 1px 实线边框
- **圆角**: 8px 圆角
- **阴影**: 基础阴影效果
- **内边距**: 24px

#### 状态变体
- **Default**: 默认卡片样式
- **Hover**: 悬浮状态，阴影加深
- **Selected**: 选中状态，边框变为主色

## 📱 响应式设计

### 断点系统
```css
/* 移动端 */
@media (max-width: 640px) { /* sm */ }

/* 平板端 */
@media (min-width: 641px) and (max-width: 1024px) { /* md */ }

/* 桌面端 */
@media (min-width: 1025px) { /* lg */ }

/* 大屏幕 */
@media (min-width: 1280px) { /* xl */ }
```

### 布局网格
- **移动端**: 4px 栅格，16px 边距
- **平板端**: 8px 栅格，24px 边距  
- **桌面端**: 12px 栅格，32px 边距

### 内容宽度限制
```css
--container-sm: 640px;
--container-md: 768px;
--container-lg: 1024px;
--container-xl: 1280px;
--container-2xl: 1536px;
```

## 🎭 动效系统

### 缓动函数
```css
--ease-linear: linear;
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
```

### 时长规范
```css
--duration-fast: 150ms;     /* 快速动效 */
--duration-normal: 250ms;   /* 正常动效 */
--duration-slow: 350ms;     /* 慢速动效 */
```

### 常用动效
- **淡入淡出**: opacity 变化，150ms ease-out
- **滑动效果**: transform translateY，250ms ease-out  
- **缩放效果**: transform scale，200ms ease-in-out
- **旋转效果**: transform rotate，300ms ease-in-out

## 🔧 使用指南

### CSS 变量使用
```css
/* 正确使用 */
.button {
  background-color: var(--primary-500);
  padding: var(--btn-padding-md);
  border-radius: var(--radius-base);
}

/* 避免硬编码 */
.button {
  background-color: #0ea5e9; /* ❌ 不推荐 */
  padding: 12px 16px;        /* ❌ 不推荐 */
}
```

### 组件继承
```css
/* 基础组件 */
.btn-base {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: var(--font-medium);
  border-radius: var(--radius-base);
  transition: all var(--duration-fast) var(--ease-out);
}

/* 继承扩展 */
.btn-primary {
  composes: btn-base;
  background-color: var(--primary-500);
  color: white;
}
```

### 响应式实现
```css
.container {
  padding: var(--space-4);
  
  @media (min-width: 768px) {
    padding: var(--space-8);
  }
  
  @media (min-width: 1024px) {
    padding: var(--space-12);
  }
}
```