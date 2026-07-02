# 栈与队列基础：括号匹配与表达式求值

> 核心一句话：**凡是"就近配对、后进先出、遇到闭合符号回头处理"的问题，都用栈 — 括号匹配、表达式求值、字符串解码是同一个套路的三种面孔。**
>
> 规律：「括号 / 嵌套 / 撤销 / 就近消除 / 表达式」→ 栈；「先进先出 / 按层处理」→ 队列

---

## 🎯 经典 LeetCode 题目

| #   | 题号                                                                          | 题目                 | 难度 | 核心考点                    | 推荐指数 |
| --- | ------------------------------------------------------------------------------ | -------------------- | :--: | --------------------------- | :------: |
| 1   | [20](https://leetcode.cn/problems/valid-parentheses/)                          | 有效的括号           |  🟢  | 左括号入栈，右括号匹配弹出  |    ⭐    |
| 2   | [1047](https://leetcode.cn/problems/remove-all-adjacent-duplicates-in-string/) | 删除字符串中的所有相邻重复项 |  🟢  | 栈顶相同就消除        |    ⭐    |
| 3   | [232](https://leetcode.cn/problems/implement-queue-using-stacks/)              | 用栈实现队列         |  🟢  | 双栈：in 栈 + out 栈        |    ⭐    |
| 4   | [225](https://leetcode.cn/problems/implement-stack-using-queues/)              | 用队列实现栈         |  🟢  | 入队后把前面元素轮转到队尾  |   ⭐⭐   |
| 5   | [150](https://leetcode.cn/problems/evaluate-reverse-polish-notation/)          | 逆波兰表达式求值     |  🟡  | 数字入栈，运算符弹两个      |    ⭐    |
| 6   | [227](https://leetcode.cn/problems/basic-calculator-ii/)                       | 基本计算器 II        |  🟡  | 栈处理乘除优先级            |  ⭐⭐⭐  |
| 7   | [224](https://leetcode.cn/problems/basic-calculator/)                          | 基本计算器           |  🔴  | 括号 = 符号入栈递归展开     |  ⭐⭐⭐  |
| 8   | [394](https://leetcode.cn/problems/decode-string/)                             | 字符串解码           |  🟡  | 双栈：数字栈 + 字符串栈     |  ⭐⭐⭐  |
| 9   | [71](https://leetcode.cn/problems/simplify-path/)                              | 简化路径             |  🟡  | 按 `/` 分割，`..` 弹栈      |   ⭐⭐   |
| 10  | [735](https://leetcode.cn/problems/asteroid-collision/)                        | 小行星碰撞           |  🟡  | 栈顶与新元素碰撞消除        |   ⭐⭐   |
| 11  | [32](https://leetcode.cn/problems/longest-valid-parentheses/)                  | 最长有效括号         |  🔴  | 栈存索引 / DP               |  ⭐⭐⭐  |
| 12  | [946](https://leetcode.cn/problems/validate-stack-sequences/)                  | 验证栈序列           |  🟡  | 模拟入栈出栈                |   ⭐⭐   |

> 单调栈（下一个更大元素）见 `18-monotonic-stack.md`，单调队列（滑动窗口最值）见 `36-monotonic-queue.md`，MinStack / FreqStack 等设计题见 `32-design-and-ood.md`。

---

## 📋 目录

1. [什么时候想到栈](#-什么时候想到栈)
2. [模板一：括号匹配](#-模板一括号匹配)
3. [模板二：就近消除](#-模板二就近消除)
4. [模板三：逆波兰表达式求值](#-模板三逆波兰表达式求值)
5. [模板四：基本计算器（含乘除与括号）](#-模板四基本计算器含乘除与括号)
6. [模板五：字符串解码（嵌套展开）](#-模板五字符串解码嵌套展开)
7. [双栈实现队列](#-双栈实现队列)
8. [复杂度速查表](#-复杂度速查表)
9. [易错点自查](#-易错点自查)
10. [刷题建议](#-刷题建议)

---

## 🧠 什么时候想到栈

```mermaid
flowchart TD
    START["看到什么特征?"] --> Q1{"就近配对 / 嵌套结构?"}
    Q1 -->|括号是否合法| P1["括号匹配模板<br/>20"]
    Q1 -->|嵌套展开 k[...]| P2["双栈解码模板<br/>394"]
    START --> Q2{"表达式求值?"}
    Q2 -->|后缀表达式| P3["逆波兰模板<br/>150"]
    Q2 -->|中缀 + 优先级 / 括号| P4["计算器模板<br/>227 / 224"]
    START --> Q3{"相邻元素互相抵消?"}
    Q3 -->|消消乐 / 碰撞| P5["就近消除模板<br/>1047 / 735"]
    START --> Q4{"下一个更大 / 更小?"}
    Q4 -->|是| P6["单调栈<br/>18"]
```

栈解决的核心矛盾：**处理当前元素时需要"最近一个还没处理完的元素"**。括号的右括号要找最近的左括号，`..` 要删除最近的目录，乘除要修改最近入栈的数 — 全是同一件事。

---

## 🔢 模板一：括号匹配

> LeetCode 20：左括号入栈，右括号必须匹配栈顶，否则非法。

```typescript
// valid-parentheses.ts
function isValid(s: string): boolean {
  const pairs: Record<string, string> = { ')': '(', ']': '[', '}': '{' };
  const stack: string[] = [];

  for (const c of s) {
    if (c === '(' || c === '[' || c === '{') {
      stack.push(c); // 左括号：等待被匹配
    } else {
      if (stack.pop() !== pairs[c]) return false; // 栈空或不配对都非法
    }
  }
  return stack.length === 0; // ⚠️ 剩余左括号也非法
}
```

```python
def is_valid(s: str) -> bool:
    pairs = {')': '(', ']': '[', '}': '{'}
    stack = []
    for c in s:
        if c in '([{':
            stack.append(c)
        elif not stack or stack.pop() != pairs[c]:
            return False
    return not stack  # 剩余左括号也非法
```

三个失败出口，缺一不可：

```
1. 右括号来了但栈是空的        → "]"
2. 右括号和栈顶左括号不配对    → "(]"
3. 扫完了栈里还有左括号        → "(("
```

---

## 🔢 模板二：就近消除

> LeetCode 1047 / 735：新元素和栈顶"发生反应"就弹栈，否则入栈。

```typescript
// remove-adjacent-duplicates.ts (LC 1047)
function removeDuplicates(s: string): string {
  const stack: string[] = [];
  for (const c of s) {
    if (stack.length && stack[stack.length - 1] === c) {
      stack.pop(); // 相邻相同 → 消除
    } else {
      stack.push(c);
    }
  }
  return stack.join('');
}
```

```python
# LC 735 小行星碰撞：只有「栈顶向右 + 新来向左」才碰撞
def asteroid_collision(asteroids: list[int]) -> list[int]:
    stack = []
    for a in asteroids:
        alive = True
        while alive and a < 0 and stack and stack[-1] > 0:
            if stack[-1] < -a:
                stack.pop()        # 栈顶被撞碎，继续和更早的比
            elif stack[-1] == -a:
                stack.pop()        # 同归于尽
                alive = False
            else:
                alive = False      # 新来的被撞碎
        if alive:
            stack.append(a)
    return stack
```

---

## 🔢 模板三：逆波兰表达式求值

> LeetCode 150：数字入栈，遇到运算符弹出两个数计算后压回。

```typescript
// evaluate-rpn.ts
function evalRPN(tokens: string[]): number {
  const stack: number[] = [];
  const ops: Record<string, (a: number, b: number) => number> = {
    '+': (a, b) => a + b,
    '-': (a, b) => a - b,
    '*': (a, b) => a * b,
    '/': (a, b) => Math.trunc(a / b), // ⚠️ 向零截断
  };

  for (const t of tokens) {
    if (t in ops) {
      const b = stack.pop()!; // ⚠️ 先弹出的是右操作数
      const a = stack.pop()!;
      stack.push(ops[t](a, b));
    } else {
      stack.push(Number(t));
    }
  }
  return stack[0];
}
```

```python
def eval_rpn(tokens: list[str]) -> int:
    stack = []
    for t in tokens:
        if t in ('+', '-', '*', '/'):
            b = stack.pop()   # 先弹出的是右操作数
            a = stack.pop()
            if t == '+': stack.append(a + b)
            elif t == '-': stack.append(a - b)
            elif t == '*': stack.append(a * b)
            else: stack.append(int(a / b))  # ⚠️ 向零截断，不能用 //
    return stack[0]
```

> ⚠️ 两个必错点：**弹栈顺序**（`6 3 -` 是 `6 - 3` 不是 `3 - 6`）和**除法向零截断**（Python `-7 // 2 == -4`，要用 `int(-7 / 2) == -3`）。

---

## 🔢 模板四：基本计算器（含乘除与括号）

> LeetCode 227：核心思想 — **把中缀表达式转成"待求和的数字列表"**。加减先入栈缓着，乘除立刻和栈顶结合。

```typescript
// basic-calculator-ii.ts (LC 227: 无括号，含 +-*/)
function calculate(s: string): number {
  const stack: number[] = [];
  let num = 0;
  let sign = '+'; // 记录当前数字前面的运算符

  for (let i = 0; i < s.length; i++) {
    const c = s[i];
    if (c >= '0' && c <= '9') num = num * 10 + Number(c);
    // ⚠️ 到运算符或末尾时结算：不能用 else，最后一个数也要结算
    if ((c !== ' ' && (c < '0' || c > '9')) || i === s.length - 1) {
      if (sign === '+') stack.push(num);
      else if (sign === '-') stack.push(-num);
      else if (sign === '*') stack.push(stack.pop()! * num);
      else stack.push(Math.trunc(stack.pop()! / num));
      sign = c;
      num = 0;
    }
  }
  return stack.reduce((a, b) => a + b, 0);
}
```

```python
# LC 224 基本计算器（含括号，只有 + -）：符号栈法
def calculate(s: str) -> int:
    res, num, sign = 0, 0, 1
    stack = []  # 保存进入括号前的 (res, sign)
    for c in s:
        if c.isdigit():
            num = num * 10 + int(c)
        elif c in '+-':
            res += sign * num
            num = 0
            sign = 1 if c == '+' else -1
        elif c == '(':
            stack.append((res, sign))  # 括号外的进度先存起来
            res, sign = 0, 1
        elif c == ')':
            res += sign * num
            num = 0
            prev_res, prev_sign = stack.pop()
            res = prev_res + prev_sign * res  # 括号结果并回外层
    return res + sign * num
```

```mermaid
flowchart LR
    IN["3 + 5 * 2 - 4"] --> S1["读 3, sign=+ → 栈 [3]"]
    S1 --> S2["读 5, sign=+ → 栈 [3, 5]"]
    S2 --> S3["读 2, sign=* → 弹 5, 压 10 → 栈 [3, 10]"]
    S3 --> S4["读 4, sign=- → 栈 [3, 10, -4]"]
    S4 --> SUM["求和 = 9"]
```

---

## 🔢 模板五：字符串解码（嵌套展开）

> LeetCode 394：`3[a2[c]]` → `accaccacc`。遇 `[` 保存现场，遇 `]` 恢复现场并展开 — 和计算器的括号处理是同一个思想。

```typescript
// decode-string.ts
function decodeString(s: string): string {
  const numStack: number[] = [];
  const strStack: string[] = [];
  let cur = '';
  let num = 0;

  for (const c of s) {
    if (c >= '0' && c <= '9') {
      num = num * 10 + Number(c); // ⚠️ 数字可能是多位数
    } else if (c === '[') {
      numStack.push(num);   // 保存现场
      strStack.push(cur);
      num = 0;
      cur = '';
    } else if (c === ']') {
      const k = numStack.pop()!;
      cur = strStack.pop()! + cur.repeat(k); // 恢复现场 + 展开
    } else {
      cur += c;
    }
  }
  return cur;
}
```

```python
def decode_string(s: str) -> str:
    num_stack, str_stack = [], []
    cur, num = '', 0
    for c in s:
        if c.isdigit():
            num = num * 10 + int(c)
        elif c == '[':
            num_stack.append(num)
            str_stack.append(cur)
            num, cur = 0, ''
        elif c == ']':
            cur = str_stack.pop() + cur * num_stack.pop()
        else:
            cur += c
    return cur
```

---

## 🔢 双栈实现队列

> LeetCode 232：in 栈只管进，out 栈只管出；out 空了才把 in 整个倒过来。均摊 O(1)。

```typescript
// queue-by-two-stacks.ts
class MyQueue {
  private inStack: number[] = [];
  private outStack: number[] = [];

  push(x: number): void {
    this.inStack.push(x);
  }

  pop(): number {
    this.ensureOut();
    return this.outStack.pop()!;
  }

  peek(): number {
    this.ensureOut();
    return this.outStack[this.outStack.length - 1];
  }

  empty(): boolean {
    return this.inStack.length === 0 && this.outStack.length === 0;
  }

  private ensureOut(): void {
    // ⚠️ 只有 out 空时才倒，否则顺序会乱
    if (this.outStack.length === 0) {
      while (this.inStack.length) this.outStack.push(this.inStack.pop()!);
    }
  }
}
```

```python
class MyQueue:
    def __init__(self):
        self.in_stack, self.out_stack = [], []

    def push(self, x: int) -> None:
        self.in_stack.append(x)

    def pop(self) -> int:
        self._ensure_out()
        return self.out_stack.pop()

    def peek(self) -> int:
        self._ensure_out()
        return self.out_stack[-1]

    def empty(self) -> bool:
        return not self.in_stack and not self.out_stack

    def _ensure_out(self) -> None:
        if not self.out_stack:  # 只有 out 空时才倒
            while self.in_stack:
                self.out_stack.append(self.in_stack.pop())
```

---

## 📊 复杂度速查表

| 问题                | 时间          | 空间  | 说明                           |
| ------------------- | ------------- | ----- | ------------------------------ |
| 括号匹配 (20)       | O(n)          | O(n)  | 每个字符最多进出栈一次         |
| 就近消除 (1047/735) | O(n)          | O(n)  | 均摊：每个元素最多弹一次       |
| 逆波兰求值 (150)    | O(n)          | O(n)  | 一次扫描                       |
| 计算器 II (227)     | O(n)          | O(n)  | 乘除即时结算                   |
| 计算器 I (224)      | O(n)          | O(n)  | 括号深度决定栈深               |
| 字符串解码 (394)    | O(n × 输出长) | O(n)  | repeat 代价计入输出            |
| 双栈队列 (232)      | 均摊 O(1)     | O(n)  | 每个元素最多被倒一次           |

---

## ⚠️ 易错点自查

```
[ ] 括号匹配：三个失败出口都写了吗？（栈空弹出 / 不配对 / 扫完栈非空）
[ ] RPN：弹栈顺序 b 后 a 先？除法向零截断（Python 用 int(a/b) 不是 a//b）？
[ ] 计算器：最后一个数字结算了吗？（i === s.length - 1 也要触发结算）
[ ] 计算器：多位数用 num = num*10 + digit 累积了吗？
[ ] 解码：k 是多位数（如 12[a]）处理了吗？
[ ] 双栈队列：只在 out 栈空时才倒 in 栈？
[ ] JS：用数组当栈 push/pop 是 O(1)，但 shift 是 O(n)，队列场景注意（见 snippets/gotchas.md）
```

---

## 💡 刷题建议

```
第一批（模板题）：20 → 1047 → 232 → 150
第二批（核心难点）：227 → 394 → 71 → 735
第三批（挑战）：224 → 32 → 946
```

---

> **关联阅读：** `18-monotonic-stack.md`（单调栈） → `36-monotonic-queue.md`（单调队列） → `32-design-and-ood.md`（MinStack / FreqStack）
