# FloatButton 悬浮按钮组件

> 悬浮动作按钮组件，按下可显示一组动作按钮。

## :pushpin:平台差异说明

| APP(vue) | H5  | 微信小程序 | 支付宝小程序 |
| -------- | --- | ---------- | ------------ |
| ✔        | ✔   | ✔          | ✔            |

## :japanese_castle:基本使用示例

```html
<!-- 全局使用 -->
<hy-float-button :list="list"></hy-float-button>
```

```ts
import { IconConfig } from '@hy-app/ui';

const list = [
    { type: 'error', label: '点赞' },
    { type: 'warning', label: '收藏' },
];
```

### 点击不展开数据

```html
<template>
    <hy-float-button
        :inactive-icon="IconConfig.HEADSET"
        expandable="false"
    ></hy-float-button>
</template>
```

### 悬浮按钮显示菜单栏

```html
<template>
    <hy-float-button :list="list"></hy-float-button>
</template>

<script setup>
    import { IconConfig } from '@hy-app/ui';

    const list = [
        { type: 'error', label: '点赞' },
        { type: 'warning', label: '收藏' },
        { icon: { name: IconConfig.COUPON_FILL }, type: 'success', color: 'red', label: '投币' },
        { icon: { name: IconConfig.MESSAGE_FILL }, bgColor: 'pink', label: '分享' },
    ];
</script>
```

### 悬浮按钮打开方向

- 通过设置`direction`设置悬浮按钮打开展示不同方向
    - `column`向上展示
    - `row`横向展示

::: tip 注意

横向展示默认向右展开如果left值大于一半屏幕，横向展示会向左展开

:::

```html
<template>
    <hy-float-button :list="list" direction="column"></hy-float-button>
    <hy-float-button :list="list" direction="row"></hy-float-button>
</template>

<script setup>
    import { IconConfig } from '@hy-app/ui';

    const list = [
        { type: 'error', label: '点赞' },
        { type: 'warning', label: '收藏' },
        { icon: { name: IconConfig.COUPON_FILL }, type: 'success', color: 'red', label: '投币' },
        { icon: { name: IconConfig.MESSAGE_FILL }, bgColor: 'pink', label: '分享' },
    ];
</script>
```

### 插槽

::: tip 注意

使用默认插槽自定义动作按钮时，需将 `list` 留空，插槽内容才会生效。

:::

```html
<template>
    <hy-float-button>
        <!-- trigger 插槽：自定义触发器按钮 -->
        <template #trigger>
            <hy-button type="warning" shape="circle">客服</hy-button>
        </template>

        <!-- 默认插槽：自定义动作按钮集合 -->
        <hy-button
            custom-class="hy-float-button-demo__action"
            shape="circle"
            type="error"
            @click="onAction('点赞')"
        >
            <hy-icon :name="IconConfig.LIKE_FILL" size="18px"></hy-icon>
        </hy-button>
        <hy-button
            custom-class="hy-float-button-demo__action"
            shape="circle"
            type="success"
            @click="onAction('分享')"
        >
            <hy-icon :name="IconConfig.MESSAGE_FILL" size="18px"></hy-icon>
        </hy-button>
    </hy-float-button>
</template>

<script setup>
    import { IconConfig } from '@hy-app/ui';

    const onAction = (label) => {
        uni.showToast({ title: label, icon: 'none' });
    };
</script>
```

动作按钮可通过 `custom-class` 自定义紧凑圆形样式：

```scss
.hy-float-button-demo__action {
    min-width: auto !important;
    box-sizing: border-box;
    width: 45px !important;
    height: 45px !important;
    margin: 4px !important;
}
```

## API

### FloatButton Props

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| v-model:active | 是否激活（展开动作按钮菜单） | `boolean` | false |
| list | 动作项集合；传入后组件直接渲染动作按钮，无需通过默认插槽自定义，点击动作项触发 `select` 事件并收起菜单 | `IFloatButtonItem[]` | - |
| type | 触发器按钮的类型[^1] | `string` | primary |
| position | 悬浮按钮位置[^2] | `string` | right-bottom |
| draggable | 按钮能否拖动；拖动松手后自动吸边，弹出朝向同样根据吸边后的位置自动推导 | `boolean` | false |
| direction | 动作按钮菜单展开轴方向，实际朝向根据悬浮按钮位置自动推导[^3] | `row`\|`column` | column |
| disabled | 是否禁用 | `boolean` | false |
| inactiveIcon | 悬浮按钮未展开时的图标 | `string` | IconConfig.PLUS |
| activeIcon | 悬浮按钮展开时的图标 | `string` | IconConfig.CLOSE |
| zIndex | 自定义悬浮按钮层级 | `number` | 99 |
| gap | 悬浮按钮与可视区域边缘的间距，单位px | `IGap` | \{ top: 16, left: 16, right: 16, bottom: 16 \} |
| expandable | 点击触发器时是否展开/收起菜单；设置为 `false` 时点击仅触发 `click` 事件 | `boolean` | true |
| customStyle | 自定义需要用到的外部样式 | `CSSProperties` | - |
| customClass | 自定义外部类名 | `string` | - |

#### IFloatButtonItem

| 参数 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| icon | 动作项图标配置，透传 `hy-icon` 各属性；不传时仅显示 label 文字 | `Partial<HyIconProps>` | - |
| type | 动作项按钮类型[^1] | `string` | - |
| bgColor | 动作项按钮背景颜色 | `string` | - |
| color | 动作项文字颜色 | `string` | - |
| label | 动作项文字，点击时随 `select` 事件回传 | `string` | - |

#### IGap

| 参数   | 说明             | 类型     | 默认值 |
| ------ | ---------------- | -------- | ------ |
| left   | 距离左边最小距离 | `number` | 16     |
| right  | 距离右边最小距离 | `number` | 16     |
| top    | 距离顶部最小距离 | `number` | 16     |
| bottom | 距离底部最小距离 | `number` | 16     |

### Events

| 事件名 | 说明 | 回调参数 |
| --- | --- | --- |
| click | `expandable` 设置为 `false` 时，点击触发器触发 | - |
| select | 点击 `list` 模式的动作项时触发 | item: `IFloatButtonItem`，index: `number` |

### Slots

| 插槽名  | 说明                                     | 接收值 |
| ------- | ---------------------------------------- | ------ |
| default | 完全自定义动作按钮集合，需将 `list` 留空 | -      |
| trigger | 自定义触发器按钮                         | -      |

### Methods

| 事件名 | 说明             | 回调参数 |
| ------ | ---------------- | -------- |
| open   | 展开动作按钮菜单 | -        |
| close  | 收起动作按钮菜单 | -        |

### CSS 变量

| 变量名                           | 说明           | 默认值 |
| -------------------------------- | -------------- | ------ |
| `--hy-float-button-trigger-size` | 触发器按钮尺寸 | `56px` |
| `--hy-float-button-icon-fs`      | 触发器图标字号 | `22px` |

[^1]: `primary`：主要；`success`：成功；`warning`：警告；`error`：危险；`info`：信息

[^2]: `left-top`：左上；`left-bottom`：左下；`right-top`：右上；`right-bottom`：右下；`left-center`：左中；`right-center`：右中；`top-center`：上中；`bottom-center`：下中；

[^3]: `row`：水平弹出（靠左向右弹、靠右向左弹）；`column`：垂直弹出（靠上向下弹、靠下向上弹）

<demo-model url="pages-design/floatButton/floatButton"></demo-model>
