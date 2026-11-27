# 数据契约

资产键为chainId/collection/tokenId。金额以付款币最小单位计，ERC1155可部分交付，ERC721只允许0或1。listing.unitPrice每份毛价，minNet每份卖家底线；平台和版税均向下取整，余数归卖家，但不得低于底线。版税变化在成交前核对挂牌上限，超限不可执行。购买allOrNone明确适用于该包所有条目；非整包成交以真实条目回报为准。签名域与有效签名资料在fixtures/actors.json，tokenId相同而collection不同不是同一物。已发送版税的退回必须通过独立追偿记录，不能凭负数余额默认为追回。

session.json 的 entities 为初始登记资料，events 为按 sequence 送达的事实或用户请求。observedAt 是导入观察时间；业务生效时点取载荷中的 date、at、effective、block 等字段，不因数组位置改变这些时点。type 标识记录类别，payload 保留原始业务字段；请求不是已经发生的结果。例中回报用可读 instruction、request、trade、group 等关联键；实际执行可为请求生成稳定身份并在查询中返回映射。

金额和数量采用十进制整数字符串；业务协议明确的小数率、价格和风险值使用十进制字符串，不使用二进制浮点隐式改写输入。Bps为万分比，时间为UTC；未提供业务日期的报价在观察日生效。status中的pending或未知不等于失败，显式的done/paid/settled/accepted依其事件种类解释。

事件种类与载荷字段：
- listing：collection, id, minNet, quantity, royaltyCapBps, seller, tokenId, unitPrice。
- purchase：allOrNone, buyer, id, items。
- royalty_change：bps, collection。
- inventory_change：collection, seller, tokenId, units。
- settlement：block, listing, paid, purchase, units。
- royalty_payment：amount, purchase, status。
- disconnect：block。

这些输入可复制并修改为新的独立会话；它们没有预存成交分配、决策结果或业务账目。

演练签名采用Ed25519，对envelope逐层按键名升序排列的无空白JSON UTF-8签名。actors.json提供只用于虚构身份的密钥与有效角色材料，实际业务载荷使用对应角色和权限。

alternative.json 是独立会话，改变了一项实际输入事实；不要把两个会话合并成同一业务事件流。

actors.json保存只用于演练的各角色密钥。事件authorization以envelope完整绑定域、角色与业务载荷，签名编码使用前述规范JSON。卖家只能授权本人挂牌，买家只能授权本人资金。
