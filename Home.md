### 在ts中引用ts文件

首先ts的模块机制比较多样，我们一般使用e6的模块机制。

比如一个模块使用export导出:
```ts
export function add(a: number, b: number): number {
    return a + b;
}
```

另一个使用import导入:
``` ts
import {add} from "../src/math";
```

这是最基本的用法

## 在ts中引用js文件
如果我们想在ts中引入一个js文件，我们就需要编写类型声明文件

比如说我们有这样的js文件，名为math.js
```js
module.exports.add = function(a, b) {
    return a + b;
};
```

我们在ts文件中是不能直接引用js代码的，因为ts讲究的是静态类型推导，而js是动态类型。所以需要我们编写`.d.ts`文件。

就是说在math.js的同目录下，编写一个math.d.ts文件。这个命名是固定的： xx.js --> xx.d.ts

这样，我们就可以编写出这样的代码
```ts
export function add(a: number, b: number): number;
```
这个文件中，我们只需要为我们在js代码中导出的函数做函数声明就行了，而不需要写函数的实现。

这样，我们的编译器就可以做类型推导了，其他的ts文件也就可以正常使用了。
```ts
import {add} from "./math";

console.log(add(1, 2));
```

ts在编译时，如果发现我们引入了`"./math"`这个文件，它就会首先尝试寻找math.ts, 如果没有找到，就尝试寻找math.js和math.d.ts。

它在编译阶段会使用math.d.ts做类型推导，真正运行时使用math.js。

## 为第三方模块做类型声明
ts的发力相对较晚，npm上大多数的包都是使用js编写的，如果我们在ts代码中引入这些模块，我们有两种选择
- 为第三方模块编写xx.d.ts文件

  这就像之前说的一样，知道我们编写了xx.d.ts，ts就可以做类型推导，比如我们的axios就是采取这个策略

- 编写@types/xx

  因为前者需要把xx.d.ts写到人家原来的代码仓库中，可能有点麻烦。这时候你可以编写一个@types/xx来做类型声明。
  比如我们的node的标准库就没有类型声明，但是微软为它编写了@types/node 它的作用和 xx.d.ts一样

## 编写ts模块
如果我们想用ts编写node模块，那么我们还是需要把它们编译成js代码，但是我们在编译时可以为在我们的tsconfig.json文件中
配置这个编译选项

``` json
{
    "compilerOptions": {
        "declaration": true
    }
}
```
这样tsc在编译时就会通过词法分析，生成js代码的同时为我们生成xx.d.ts文件，这样我们的模块就可以同被别人的js代码和ts代码使用了### 