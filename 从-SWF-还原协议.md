# 从 SWF 还原协议

563 个 opcode、873 个消息、5582 个字段，全是从客户端 SWF 里挖出来的。
游戏一更新就得重跑一遍。

```bash
python tools/extract_proto.py RedWar_2026073102.swf out
cp out/schema.json tankstorm/
cp out/redwar.proto out/opcodes.json docs/
```

---

## 混淆器动不了什么

SWF 过了 secureSWF，类名全变成 `_-4I4` 这种。但有两样东西它改不了：

- **字符串字面量**
- **数值常量**

整套还原就架在这两点上。

---

## 第一步：opcode 表

注册表在 `com.sincetimes.redwar.game.comnunicate.protocol:_-1JW::_-67s`，
里面有 563 次 `_-055(opcode, 消息类)` 调用，opcode 是 `base + offset` 形式的立即数。
把 `pushbyte/pushshort/pushint` 和紧跟的注册调用配对就能全取出来。

## 第二步：消息真名

protobuf-as3 生成的报错模板泄了底：

```
"Bad data format: RseHeroOpen.canUseCnt cannot be set twice."
```

这是字符串字面量，混淆器动不了。按类扫这些字符串，就能把 `_-5d3` 映射回
`RseHeroOpen`。

## 第三步：字段号和类型

`writeToBuffer` 里是标准形状：

```
WriteUtils.writeTag(output, wiretype, TAG)     ← TAG 是立即数
WriteUtils.write_TYPE_INT32(output, this._x)   ← 函数名给出类型
```

把立即数和紧跟的 `write_TYPE_*` 调用配对即可。WriteUtils 有一半方法名被混淆了，
靠方法体实测认出来：`_-yF` 写 `writeUTFBytes` 所以是 string，
`_-30c` 写单字节所以是 bool，等等。

## 第四步：字段名 ← 这里最容易翻车

字段真名同样来自报错模板。问题是**怎么把名字对到字段号上**。

### 错误做法：按顺序对齐

最初的做法是：把一个类里出现的所有模板名按出现顺序排成一列，
再和升序排列的字段号一一对齐。这个做法看着天经地义，结果是错的。

**repeated 字段不会生成这个模板**，它本来就允许被设置多次，
生成器不会为它插入"不能设置两次"的检查。于是每有一个 repeated 字段，
后面所有名字就整体前移一格。

`RseHeroVisit` 前面有两个 repeated 字段，它 3～18 号字段的名字因此**全部错位两格**：

| 字段号 | 真名 | 错位后被叫成 |
|---|---|---|
| 3 | `freeVisitCnt`（剩余免费次数数组） | `hasCreditVisit` |
| 4 | `finishVisitTime`（冷却时刻） | `getType` |
| 7 | `ret`（`RseWPCExplore` 的） | `discountType` |

这种错误特别阴险：**解出来的值全是对的，只是挂错了名字**。
下游代码"读到了数据、也解析成功了"，只是读的不是它以为的那个字段。
一度还为此加了个例外规则，理由是"这个消息的 ret 是 12672 这种大数，
装的是收益不是状态码"，那个数是 `leftTime`（冷却秒数），真正的 ret 在下一格。

全库 563 个 opcode 里，**198 个受影响**。

### 正确做法：按 case 分支绑定

`readExternal` 里每个字段一个 `lookupswitch` 分支，分支内既有该字段的读取代码、
也有它自己的报错模板，天然绑定，与位置无关。

实现上还有两个细节：

1. **先滤掉指向 default 的分支**。字段号未必从 1 开始
   （`RceAdmiralVisit` 就是从 2 开始的），有空洞的字段号对应的 case 直接指向 default。
   按"case 序号 = 字段号 - 1"去算，这个消息就会整体错一格。
2. **分支数必须和字段数严格相等才采用**，对不上就整条放弃、留 `fieldN`。
   宁可没名字，也不要一个看起来很像真的、其实错位的名字。

改用分支配对后，919 个消息的分支数与字段数**全部**吻合（0 例不匹配），
这个"全对得上"本身就是方法正确性的交叉验证。

### 怎么自查

repeated 字段没有模板，只能退回 `writeToBuffer` 里的存储槽名。
好在混淆器漏掉了不少槽名，正好当锚点：

- `_type` 必须落在 `type` 上，`_credit` 落在 `credit` 上，`_page` 落在 `page` 上
- 跨类还要一致：`_-0Ug` 在 `RceHeroVisit` 和 `RceAdmiralVisit` 里都得是 `itemID`

这几个锚点全对上了，才能相信这份表。

---

## 输出

| 文件 | 内容 |
|---|---|
| `docs/opcodes.json` | opcode → 类名 + 消息名 |
| `docs/redwar.proto` | 完整 .proto 定义，带字段号和类型 |
| `tankstorm/schema.json` | 紧凑版，供运行时解码用 |

---

## 反汇编工具

`tools/` 下有一套自己写的 ABC/SWF 解析器（不依赖 ffdec 之类）：

```bash
# 按类名反汇编，看某个类的全部方法
python tools/dump_class.py RedWar.swf Transport

# 全库交叉引用：谁引用了这个名字
python tools/xref.py RedWar.swf _-0EA
python tools/xref.py RedWar.swf --string 780511549720865
```

实测规模：4482 个类、62967 个方法、74216 条常量池字符串，
完整解析约 2.3 秒（带磁盘缓存，二次加载秒开）。

### 读混淆代码的心理准备

secureSWF 塞了大量**不透明谓词**（形如"某个恒为 false 的局部变量"的假分支），
让控制流图爆炸。人读的时候直接把这类跳转当成不存在：

```
1494  getlocal 5
1496  dup
1497  iffalse 3      -> 1504      ← local5 恒为 false，这一跳必走
1501  pop
1502  getlocal3
1503  convert_b
1504  iftrue 2565    -> 4069
```

真正有信息量的是 `getproperty` / `callproperty` 的名字和 `pushstring` 的内容。
