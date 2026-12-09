# ConfigProvider 全局配置

## :pushpin:平台差异说明

| APP(vue) | H5  | 微信小程序 | 支付宝小程序 |
| -------- | --- | ---------- | ------------ |
| ✔        | ✔   | ✔          | ✔            |

## :japanese_castle:基本使用示例

华玥组件通过丰富的 CSS 变量来组织样式，通过覆盖这些 CSS 变量，可以实现定制主题、动态切换主题等效果。

::: tip 温馨提示

`hy-config-provider` 最佳方法是放置在根目录下。可以下载模板参考[模板使用示例](/guide/start.html#脚手架快速搭建)

:::

```html
<template>
    <hy-config-provider>
        <!-- 页面内容 -->
        <view class="home-page"></view>
    </hy-config-provider>
</template>
```

### 深色模式

将 `ConfigProvider` 组件的 `theme` 属性设置为 `dark`，即可开启深色模式。深色模式会全局生效，使页面上的所有华玥组件变为深色风格。

::: tip 温馨提示

值得注意的是，开启华玥组件的深色模式只会影响华玥组件的 UI，并不会影响全局的文字颜色或背景颜色，你可以参考以下 CSS 来设置一些全局样式：

```vue
.hy-theme--dark body { color: #f5f5f5; background-color: #000000; }
```

:::

```html
<template>
    <hy-config-provider theme="dark">
        <!-- 应用内容 -->
    </hy-config-provider>
</template>
```

### 动态切换主题

```html
<template>
    <hy-config-provider :theme="currentTheme">
        <hy-button @click="toggleTheme">
            {{ currentTheme === 'dark' ? '切换浅色模式' : '切换深色模式' }}
        </hy-button>
    </hy-config-provider>
</template>

<script setup lang="ts">
    import { ref } from 'vue';

    const currentTheme = ref<'light' | 'dark'>('light');

    const toggleTheme = () => {
        currentTheme.value = currentTheme.value === 'light' ? 'dark' : 'light';
    };
</script>
```

---

### 配置主题色

通过 `themeColor` 属性配置主题色。组件会自动生成两个 CSS 变量：主色调 `--hy-theme-color`，以及浅色变体 `--hy-theme--light`（浅色模式下为主题色与白色按 80% 比例混合，深色模式下为主题色与黑色混合），按钮、标签等组件的浅色背景会自动适配，无需手动配置浅色值：

```html
<template>
    <hy-config-provider themeColor="#2979ff">
        <!-- 应用内容 -->
    </hy-config-provider>
</template>
```

### 自定义样式变量

通过 `customStyle` 属性传入自定义的 CSS 变量，实现更灵活的主题定制：

```html
<template>
    <hy-config-provider :custom-style="customStyle">
        <!-- 应用内容 -->
    </hy-config-provider>
</template>

<script setup lang="ts">
    import { ref, onMounted } from 'vue';

    const customStyle = ref<Record<string, string>>({});

    onMounted(() => {
        // 根据业务场景动态设置主题
        const theme = 'jindong'; // 可从后端或本地存储获取

        switch (theme) {
            case 'jindong':
                customStyle.value = {
                    '--hy-text-color': '#000000',
                    '--hy-theme-color': '#e53935',
                };
                break;
            case 'ali':
                customStyle.value = {
                    '--hy-text-color': '#ff4400',
                    '--hy-theme-color': '#ff4400',
                };
                break;
            default:
                customStyle.value = {
                    '--hy-text-color': '#1890ff',
                    '--hy-theme-color': '#1890ff',
                };
        }
    });
</script>
```

### 通过 CSS 覆盖变量

设置 `theme` 属性后，组件根节点会挂上 `hy-theme--light` 或 `hy-theme--dark` 类名，主题变量的默认值就定义在这两个类上（完整变量清单见组件库 `libs/css/_vars.scss`）。覆盖时请使用相同或更高优先级的选择器，例如：

```scss
/* 亮色主题变量覆盖 */
page .hy-theme--light {
    --hy-text-color: #000000;
    --hy-background: #f8f8f8;
}

/* 暗色主题变量覆盖 */
page .hy-theme--dark {
    --hy-text-color: #ffffff;
    --hy-background: #1b1b1f;
}
```

---

## API

| 参数        | 说明                     | 类型                                 | 默认值   |
| ----------- | ------------------------ | ------------------------------------ | -------- |
| theme       | 主题色，暗色或者默认白色 | `'dark'` \| `'light'`                | ''       |
| themeColor  | 主题颜色                 | `string`                             | #3c9cff  |
| padding     | 内边距，单位px           | `string` \| `number`                 | -        |
| customClass | 定义需要用到的主题类名   | `string`                             | -        |
| customStyle | 定义需要用到的外部样式   | `CSSProperties` \| `CSSProperties[]` | -        |

### ConfigProvider Slots

| 插槽名  | 说明                     | 接收值 |
| ------- | ------------------------ | ------ |
| default | 默认插槽，用于自定义内容 | -      |

<demo-model url="pages-design/configProvider/configProvider"></demo-model>
