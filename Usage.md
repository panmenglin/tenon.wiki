## 主应用

### 安装

```
yarn add tenon-maker

or

npm install -S tenon-maker
```

### 挂载

在基座应用的代码中使用 `<TenonContainer />` 传入区块的配置信息（block）即可实现区块的挂载，例如：

```javascript
import { TenonContainer } from 'tenon';

export const Workbenh: FC = (props: Props) => {
  return (
    <div className="container">
      <TenonContainer
        key={config.key}
        block={config.block}
        style={{
          ...config.style,
        }}
        history={props.history}
        data={{
          ...config.props,
        }}
      />
    </div>
  );
};
```

#### API

| 参数      | 说明     | 类型                  | 默认值 | 版本 |
| :-------- | :------- | :-------------------- | :----- | :--- |
| `block`   | 区块信息 | `Block`               | ''     |      |
| `style`   | 容器样式 | `CSSProperties`       | `{}`   |      |
| `history` | history  | `History`             | '-'    |      |
| `data`    | 组件参数 | `Record<string, any>` | `{}`   |      |

### 通信

主应用下可以使用 `globalState` 订阅状态变化或查询、修改全局状态。

```javascript

import { globalState } from 'tenon-maker';

useEffect(() => {
  globalState.set({
    userInfo: {
      headImage: 'http://xxx.png',
      userName: 'name',
    },
  });
}, []);

```

#### API

| 参数                  | 说明                                  | 类型                                                              | 默认值 | 版本 |
| :-------------------- | :------------------------------------ | :---------------------------------------------------------------- | :----- | :--- |
| `getGlobalState`      | 获取全局状态                          | `() => Record<string, any>`                                       | -      |      |
| `setGlobalState`      | 设置状态                              | `(state: Record<string, any>) => boolean`                         | -      |      |
| `onGlobalStateChange` | 监听状态变化，changeKeys 为要监听的值 | `(callback: (state, prev) => void, changeKeys: string[]) => void` | -      |      |


## 微应用

### 安装

微应用下安装 [tenon-webpack-plugin](https://github.com/panmenglin/tenon-webpack-plugin) 便于在打包微应用或组件时输出可供主营用加载的入口文件。

```
yarn add -D tenon-webpack-plugin

or

npm install -D tenon-webpack-plugin
```

### 导出挂载方法

增加打包的入口文件，导出微应用的挂载方法，例如：

React

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import { Todo } from './todo';

const blocks = {
  Todo: {
    mount: (el, props) => {
      ReactDOM.render(<Todo {...props}></Todo>, el);
    },
  }
};

export default blocks;
```

Vue

```javascript
import Vue from 'vue';
import Todo from './todo';

const blocks = {
  Todo: {
    mount: (el, props) => {
      new Vue({
        render: (h) => h(Todo),
      }).$mount(el);
    }
  },
};

export default blocks;
```

Vue3

```javascript
import { createApp } from 'vue';
import Todo from './todo.vue';

const blocks = {
  mount: {
    Todo: (el) => {
      const app = createApp(Todo);
      app.mount(el);
    }
  },
};

export default blocks;
```

### 打包

输出 `umd` 格式, `webpack` 配置如下：

```javascript
output: {
  ...
  globalObject: 'window', // 全局对象
  library: 'Library Name', // 自定义包名，暴露全局变量
  libraryExport: 'default', // 对应入口文件中导出的变量
  libraryTarget: 'umd', // 暴露全局变量
}
```

通过 `tenon-webpack-plugin`，打包后输出 `entry.json`。

```
plugins: [
  new TenonWebpackPlugin({
    blocks: ["Todo"],
    externals: {
      js: [
        `http://unpkg.com/react@17.0.2/umd/react.production.min.js`,
        `http://unpkg.com/react-dom@@17.0.2/umd/react-dom.production.min.js`,
        `http://unpkg.com/moment@2.25.3/min/moment-with-locales.min.js`,
        `http://unpkg.com/antd@4.16.13/dist/antd.min.js`,
      ],
      css: [
        `http://unpkg.com/antd@4.16.13/dist/antd.min.css`,
      ],
    },
  }),
]
```

**blocks**： 导出的 mount 方法；

**extrnals**：需要额外加载的 js 或 css 文件。

### 应用间通信

子应用可订阅状态变化或查询、修改全局状态。

```javascript

export const Demo: FC = (props: Props) => {
  const { onGlobalStateChange, setGlobalState, getGlobalState } = props;

  // 订阅全局状态中 userInfo 字段的变化
  onGlobalStateChange(
    (state, prev) => {
      if (state.userInfo) {
        setUserInfo(state.userInfo);
      }
    },
    ['userInfo'],
  );

  // 一次性获取当前的全局状态
  useEffect(() => {
    const globalState = getGlobalState();
    const { userInfo } = globalState;
  }, []);

  // 更新全局状态值
  const setState = () => {
    setGlobalState({
      title: 'Demo'
    })
  }

  return ...
}

```

#### API

| 参数                  | 说明                                  | 类型                                                              | 默认值 | 版本 |
| :-------------------- | :------------------------------------ | :---------------------------------------------------------------- | :----- | :--- |
| `getGlobalState`      | 获取全局状态                          | `() => Record<string, any>`                                       | -      |      |
| `setGlobalState`      | 设置状态                              | `(state: Record<string, any>) => boolean`                         | -      |      |
| `onGlobalStateChange` | 监听状态变化，changeKeys 为要监听的值 | `(callback: (state, prev) => void, changeKeys: string[]) => void` | -      |      |

### 其他注意事项

1、微应用入口文件及相关资源需支持主营用跨域访问；

2、微应用中接口请求需要支持主应用跨域访问。
