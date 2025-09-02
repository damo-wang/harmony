# ArkTS

## 基础语法

### 声明
- let 声明变量
```
let hi: string = 'hello';
hi = 'hello, world';
```

- const 声明常量
```
const hello: string = 'hello';
```

- 如果变量声明包含初始值，则可以省略类型，ArkTS会自动推断类型。
```
let hi1: string = 'hello';
let hi2 = 'hello, world';
```

### 类型

- 基本类型
    - number：任何整数和浮点数都可以被定义为number类型，都会以64bit double存储。
        - 十进制：117、235
        - 十六进制: 0x或0X开头。 0-F，0-f。
        - 八进制：0o或0O开头，0-7 
        - 二进制：0b或0B开头，
    - boolean：true false
    - string：单引号或双引号都可以。
        - 字符串字面量还有一特殊形式，是用反向单引号（`）括起来的模板字面量。
            ```
            let s1 = 'Hello, world!\n';
            let s2 = "this is a string";
            let a = 'Success';
            let s3 = `The result is ${a}`;
            ```
- 引用类型
    - void：只有一个值void
    - object: 
        所有引用类型的基类型，
        任何类型都可以赋值给object对象
        基础类型也可以赋值给object（会被自动装箱）
    - array: 数组
        ```
            let names: string[] = ['Alice', 'Bob', 'Carol'];
        ```
    - enum：枚举
        ```
            enum ColorSet { Red, Green, Blue }
            let c: ColorSet = ColorSet.Red;
        ```
    - union: 联合, 用 |
    - aliases: 用type,表示重命名.
        ```type Animal = Cat | Dog | Frog | number | string | null | undefined;```
        上述示例, 表示给一个联合类型重命名.

### 运算符

- 赋值运算符
    - =
    - 可以合并为如下复合运算符
        +=、-=、*=、/=、%=、<<=、>>=、>>>=、&=、|=、^=
- 比较运算符
    - == != > < >= <= 
    - === !===  恒等,要求数值和类型都相等. ==和!=只比较数值.
- 算术运算符
    - 一元 - + -- ++
    - 二元 + - * / %  除是浮点除法,会除尽,有小数.

- 位运算符
    - 会把number先强转为32位整数,再进行位运算.
    - & | ^ ~ << 
    - >> 算术右移,补符号
    - >>> 逻辑右移,补0
- 逻辑运算符
    - && || !
    - 任何类型都可以参与逻辑运算, false, 0,  NaN, "", '', null, undefined会被看作false,其他都是true.
    - 只有!的结果是boolean, 其他两个操作符的结果是源操作数. 
---
### 语句

- if
- switch
- 条件表达式:三目运算符
- for
- for of
    ```typescript
        for (forVar of IterableExpression) {
            // process forVar
        }
    ```
- while
- do-while
    注意最后没有;
- break
- continue
- throw和try
    ```typescript
        class ZeroDivisor extends Error {}

        function divide (a: number, b: number): number{
        if (b == 0) throw new ZeroDivisor();
        return a / b;
        }

        function process (a: number, b: number) {
            try {
                let res = divide(a, b);
                console.info('result: ' + res);
            } catch (x) {
                console.error('some error');
            }
        }

        //支持finally
        function processData(s: string) {
            let error: Error | null = null;

            try {
                console.info('Data processed: ' + s);
                // ...
                // 可能发生异常的语句
                // ...
            } catch (e) {
                error = e as Error;
                // ...
                // 异常处理
                // ...
            } finally {
                // 无论是否发生异常都会执行的代码
                if (error != null) {
                console.error(`Error caught: input='${s}', message='${error.message}'`);
                }
            }
        }
    ```

---

### 函数


### 类
### 接口
### 模块
### 关键字
### 注解
