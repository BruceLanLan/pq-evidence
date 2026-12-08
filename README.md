# TapeOut PQ evidence · TapeOut post-quantum experiment data / TapeOut 抗量子实验数据

**What this is.** Data from a post-quantum experiment on the [TapeOut](https://tapeout.net) protocol (BNB Smart Chain). TapeOut's frozen core only checks `msg.sender` and never verifies a signature itself, so quantum resistance can be added from outside: a holder moves their transistors into a smart account that accepts only hash-based signatures (WOTS+C, keccak only, no elliptic curves), and that account tapes out through the unchanged TapeOut processor. These files measure what that costs in gas and whether it holds up against 18 kinds of attack. Data only: no source code, no bytecode.

**这是什么。** 这是 [TapeOut](https://tapeout.net) 协议（BNB 智能链）的抗量子实验数据。TapeOut 冻结的核心只认 `msg.sender`，自己从不验签，所以抗量子能力可以从外面加：持有者把晶体管转进一个只认哈希签名（WOTS+C，只用 keccak，不用椭圆曲线）的合约账户，再由这个账户通过原样的 TapeOut 处理器流片。这里的数据测的是这样做要多花多少 gas，以及能不能挡住 18 种攻击。只放数据，不含源码和字节码。

Research prototype · local BSC fork only · not audited by any third party (internal self-review only) · test keys · 0 mainnet transactions · no token · personal research, not an official TapeOut product.

研究原型 · 只在本地 BSC 分叉上 · 未经第三方审计（只做过内部自审）· 测试密钥 · 主网 0 笔 · 无代币 · 个人研究，非 TapeOut 官方。

## Files / 文件

| File / 文件 | Content / 内容 |
|---|---|
| `data.json` | Every number used in the stage-1 post, with the report field it comes from. 阶段 1 推文用到的每个数和它在报告里的字段。 |
| `runs.json` | The 7 distinct committed runs of the account experiment, oldest first (contract versions v2–v5), to show run-to-run spread. 账户实验提交过的 7 次运行，看得到每次之间的差异。 |
| `reports/pq-account.json` | Account experiment: migrate, tape out TAP-02 `nand` through the account, verify-only call, 18 attack cases (`true` would mean the attack got through). 账户实验：迁移、经账户流片、只验签、18 种攻击。 |
| `reports/aa.json` | The same account through ERC-4337 (EntryPoint v0.7) and direct relay; fee-bump and bundler checks. 同一账户走 ERC-4337 和直接中继。 |
| `reports/recovery.json` | Backup-key recovery: delay, cancel, finalize, rejected orderings. 备份钥匙恢复：等待期、取消、生效、被拒的顺序。 |
| `reports/migrate.json` | Moving a holder's transistors, BEM, circuit NFTs and BNB into the account (5 transactions); the old key loses control. 把持有者的资产搬进账户，旧钥匙失去控制。 |
| `reports/pod.json` | Proof-of-Design mining operated from the account: start, arm, claim, stop, with EOA baselines. 用账户操作 PoD 挖矿，对照 EOA。 |
| `reports/pq-kzg.json` | KZG opening vs keccak Merkle opening, with a quantum stand-in that forges the KZG path. KZG 开点对 keccak Merkle 开点。 |
| `reports/slh-primary.json` | SLH-DSA verifier vs WOTS+C, direct and via 4337. SLH-DSA 验证器对照。 |
| `reports/v4-vs-v3.json`, `reports/v5.json` | Contract version comparisons. 合约版本对比。 |
| `reports/gas-variants.json` | Parameter variants measured in forge. forge 里测的参数变体。 |
| `VERSION` | Commit and tree of the (private) experiment code that last wrote `reports/pq-account.json`. 最后一次写出账户报告的实验代码版本（私有仓库）。 |
| `SHA256SUMS` | SHA-256 of the other files here. 其余文件的 SHA-256。 |

## Why the post uses rounded numbers / 为什么推文写约数

Each signature uses a different one-time leaf and a different salt, so the calldata (and its zero bytes) changes, and so does the gas: in the v5 runs the tape-out differs by up to about 120 gas and the verify-only call by up to about 440. The two v5 runs in `runs.json` give 377,800 / +151,085 / 144,965 and 377,684 / +150,969 / 145,401; a third v5 regression run, in `reports/v5.json` (`fork.regression.pq_account_fork`), gives 377,696 / 145,040. The post therefore says "about 378k gas, about 151k more than a plain wallet (226,715)". The EOA baseline is identical in every run.

每次签名用不同的一次性叶子和盐，calldata 的零字节数不同，gas 也跟着变：v5 几次运行里，流片最多差约 120，只验签最多差约 440。`runs.json` 里两次 v5 运行分别是 377,800 / +151,085 / 144,965 和 377,684 / +150,969 / 145,401；`reports/v5.json` 里还有第三次 v5 回归，377,696 / 145,040。所以推文写“约 37.8 万，比普通钱包（226,715）多约 15.1 万”。EOA 基线每次都一样。

## How to check / 怎么核对

1. **Files unchanged**: `shasum -a 256 -c SHA256SUMS`.
2. **Every number has a source**: each value in `data.json` names its field in `reports/*.json`; the fork reports record the BSC block they ran at (`pq-kzg.json` and `gas-variants.json` are forge-only and have no block).
3. **Public contracts**: the EntryPoint, PoD, BEM and reference-circuit addresses in the reports are the public mainnet contracts; you can look them up.

## What was removed / 脱敏说明

- **Not published**: two reports that involve third parties' accounts. 涉及第三方账户的两份报告不公开。
- **No real holder**: the "old wallet" in these experiments is a synthetic test address (such as `0x…01d0` or `0x…bEEF`) whose BNB and transistor balances were written directly on the fork, and every circuit NFT was minted on the fork. Those circuit ids were later used on mainnet by unrelated people, so they appear here as `FORK_CIRCUIT_1/2/3`, and contracts deployed on the fork appear as `<fork-address-N>`. Balances are shown as they were on the fork. 实验里的“旧钱包”是合成的测试地址，余额直接写在分叉上，电路 NFT 也是在分叉上铸的，没有真实持有者。这些电路编号后来在主网上被别人用了，为免误会，改成 `FORK_CIRCUIT_1/2/3`。
- **Code**: no source or bytecode. Source file paths and branch names are replaced by `<private source>` / `<private branch>`; the circuit key and local run details are dropped. Plain-language method notes and contract/test names are kept so the numbers can be read. 不含源码和字节码；源码路径、分支名已替换，保留了说明测量方法的文字。

## What you cannot check / 核对不了的

- The contract and signer sources are not public, so you cannot rerun the fork yourself. 源码未公开，无法自己重跑。
- All on-chain tests ran on a local anvil fork of BSC with test keys; nothing was sent to a real network. 全部在本地分叉上，测试密钥，没有上链。
- Not audited by any third party; findings from our internal self-review are not a substitute. 未经第三方审计，内部自审不能替代审计。

Nothing here is investment advice. 本仓库不构成任何投资建议。
