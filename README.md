# clone-lin-uniswap-v4-lpfee

Experimental **LIN** clone of Uniswap v4 `LPFeeLibrary` dynamic-fee sentinel,
static-fee validation, and hook override flag (`isDynamicFee` / `isValid` /
`getInitialLPFee` / `isOverride` / `removeOverrideFlag` /
`removeOverrideFlagAndValidate`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `0f17b65aa61edee384d5129b7ea080f22905faa0`
  - `src/libraries/LPFeeLibrary.sol` sha256 `e96c3fa7deac991dc09b6c5e560a340d01d6c68ccba483d4b29f8a66e5aa44e0` blob `5a68f963e6346082ebf5633c8c5cc7ce5501cc22`
  - License MIT (SPDX on that file). This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_lpfee.lin`](src/lin_uniswap_v4_lpfee.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_lpfee_c11.c`](test/oracles/uniswap_v4_lpfee_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_lpfee_kernel.c`](test/oracles/uniswap_v4_lpfee_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_lpfee/` and `make uniswap-v4-lpfee-proof`
- **Class:** EXPERIMENTAL. Pips are native (`MAX_LP_FEE=1e6` fits i64). Not `Pool.swap`. Not a production Uniswap v4 replacement.

Named goldens (pips, 1e6 = 100%):

| id | inputs | result |
|---|---|---|
| dynamic flag | self=8388608 | **dyn=1** |
| 0.30% static | self=3000 | **dyn=0 initial=3000** |
| dynamic initial | self=8388608 | **initial=0** |
| 100% cap | self=1e6 | **valid=1** |
| over max | self=1000001 | **valid=0** |
| override strip | self=0x400000\|3000 | **3000** |
| override too large | self=0x400000\|1000001 | **0** |
| 0.05% static | self=500 | **initial=500** |

Packed `self` is an argument (`CustomRevert` is not executed). `7e18+3e18`
fail-closes while naive i64 wraps. Distinct from Uniswap v4 ProtocolFeeLibrary
packed 12+12 compose, V2 mint/burn, and V3 sqrt/tick clones.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-lpfee-proof
```

## Not claimed

`Pool.swap` / hook `beforeSwap` / `PoolManager` storage. LIN replacing Uniswap
or the EVM. TVL or dollar savings. zk soundness. Host `CustomRevert` /
`uint24` execution. uint256 host type.
