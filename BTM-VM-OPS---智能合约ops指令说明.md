# 常见数值操作码

| 关键字                | 值（十六进制） | 描述                                         |
| --------------------- | -------------- | -------------------------------------------- |
| OP_1ADD               | 0x8b           | 输入值加1                                    |
| OP_1SUB               | 0x8c           | 输入值减1                                    |
| OP_2MUL               | 0x8d           | 输入值乘2                                    |
| OP_2DIV               | 0x8e           | 输入值除2                                    |
| OP_NEGATE             | 0x8f           | 输入值符号取反                               |
| OP_ABS                | 0x90           | 输入值符号取正                               |
| OP_NOT                | 0x91           | 如果输入值为0或1，则输出1或0；否则输出0      |
| OP_0NOTEQUAL          | 0x92           | 输入值为0输出0；否则输出1                    |
| OP_ADD                | 0x93           | 输出输入两项之和                             |
| OP_SUB                | 0x94           | 输出输入（第二项减去第一项）之差             |
| OP_MUL                | 0x95           | 禁用（输出输入两项的积）                     |
| OP_DIV                | 0x96           | 禁用（输出用第二项除以第一项的倍数）         |
| OP_MOD                | 0x97           | 禁用（输出用第二项除以第一项得到的余数）     |
| OP_LSHIFT             | 0x98           | 禁用（左移第二项，移动位数为第一项的字节数） |
| OP_RSHIFT             | 0x99           | 禁用（右移第二项，移动位数为第一项的字节数） |
| OP_BOOLAND            | 0x9a           | 两项都不会为0，输出1，否则输出0              |
| OP_BOOLOR             | 0x9b           | 两项有一个不为0，输出1，否则输出0            |
| OP_NUMEQUAL           | 0x9c           | 两项相等则输出1，否则输出为0                 |
| OP_NUMEQUALVERIFY     | 0x9d           | 和 NUMEQUAL 相同，如结果为0运行OP_VERIFY     |
| OP_NUMNOTEQUAL        | 0x9e           | 如果栈顶两项不是相等数的话，则输出1          |
| OP_LESSTHAN           | 0x9f           | 如果第二项小于栈顶项，则输出1                |
| OP_GREATERTHAN        | 0xa0           | 如果第二项大于栈顶项，则输出1                |
| OP_LESSTHANOREQUAL    | 0xa1           | 如果第二项小于或等于第一项，则输出1          |
| OP_GREATERTHANOREQUAL | 0xa2           | 如果第二项大于或等于第一项，则输出1          |
| OP_MIN                | 0xa3           | 输出栈顶两项中较小的一项                     |
| OP_MAX                | 0xa4           | 输出栈顶两项中较大的一项                     |
| OP_WITHIN             | 0xa5           | 如果第三项的数值介于前两项之间，则输出1      |

# 加密和散列操作码

| 关键字           | 值（16进制） | 描述                                                         |
| ---------------- | ------------ | ------------------------------------------------------------ |
| OP_SHA256        | 0xa8         | 返回栈顶项 SHA256 哈希值                                     |
| OP_SHA3          | 0xaa         | 使用SHA3算法散列栈顶元素并将其代替                           |
| OP_HASH160       | 0xab         | 栈顶的输入散列两次，先用SHA-256，再用RIPEMD-160              |
| OP_CHECKSIG      | 0xac         | 交易所用的签名必须是哈希值和公钥的有效签名，如果为真，则返回1 |
| OP_CHECKMULTISIG | 0xad         | 对于每个签名和公钥对，OP_CHECKSIG都会被执行。所有的签名要与公钥匹配，如果所有签名都有效，则输出 1 ，否则返回 0 |
| OP_TXSIGHASH     | 0xae         | 计算当前对象对应的事务签名哈希，等于  SHA3-256(entryID \|\| txID) |

# VM检查操作码

这些指令会导致VM立即停止并返回false 。

| 关键字         | 值（16进制） | 描述                                                         |
| -------------- | ------------ | ------------------------------------------------------------ |
| OP_CHECKOUTPUT | 0xc1         | 从数据堆栈中弹出六项进行检查：index，data，amount，assetid，version，prog |
| OP_ASSET       | 0xc2         | 检查输出资产，有三种情况：（1）如果输出对象是有Issuance1则推送value.AssetID;（2）如果是Spend1，则推送SpentOutput.Source.Value.AssetID;（3）如果是Nonce，则验证AnchoredEntry字段是否有Issuance1，有则推送value.AssetID。【注：如果都不是Nonce，Issuance1或Spend1则执行失败】 |
| OP_AMOUNT      | 0xc3         | 检查输入额度，也有三种情况：（1）如果输出对象是有Issuance1则推送 value.Amount alue. Value.Amount ;（2）如果是Spend1，则推送SpentOutput.Source.Value.Amount;（3）如果是Nonce，则验证AnchoredEntry字段是否有Issuance1，有则推送value.Amount。【注：如果都不是Nonce，Issuance1或Spend1则执行失败】 |
| OP_PROGRAM     | 0xc4         | 根据当前输入对象的类型和上下文推送程序，包含：               |
| OP_INDEX       | 0xc9         | 将当前输入对象的ValueDestination.position推送到数据堆栈      |
| OP_ENTRYID     | 0xca         | 在数据堆栈中推送当前输入对象的ID                             |
| OP_OUTPUTID    | 0xcb         | 把已消费过的输出ID推送到数据堆栈                             |
| OP_BLOCKHEIGHT | 0xcd         | 从数据堆栈上推送块高                                         |