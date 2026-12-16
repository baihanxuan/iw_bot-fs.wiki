## 翻译表

### 旧的

`iw_bot` 定义了 `Matcher` 类，并将它叫作「适配器」。一个示例如下：

```json
{
  "message": {
    "key_limit": { // 字段限制
      "message_type": "group",
      "sub_type": [ "normal" ],
    },
    "plain_limit": { // 纯文本消息限制
      "sub": [ "subkey" ], // 部分匹配
      "ful": [ "fulkey" ]  // 全文匹配
    },
  }, // 需要订阅普通消息时填写，否则不填写
  "notice": { ... }, // 需要订阅通知消息时填写，否则不填写
  "request": { ... } // 需要订阅请求消息时填写，否则不填写
}
```

### 新的

「适配器」事实上是插件对信息的订阅。

对于 JSON 字段，我们将可能有歧义的 `*_limit` 直接删除，改成这样：

```ts
type SubscriptionConstraint = Record<string, string[]> & {
  plaintext?: { // 纯文本消息限制
    equals?: string[]; // 全文匹配
    contains?: string[]; // 部分匹配
  }
};

type Subscription = {
  message?: SubscriptionConstraint;
  notice?: SubscriptionConstraint;
  request?: SubscriptionConstraint;
};
```

除 `plaintext` 外的键值对都是字段限制。每个 `string[]` 值中只要有一个符合条件，则视为满足了订阅条件，`iw_bot-fs` 会调用订阅这一消息的第一个插件。