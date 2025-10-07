[WebAssembly 1.0 Core Specification](https://www.w3.org/TR/wasm-core-1/#numeric-instructions)

# Instructions

## [Numeric instructions](https://www.w3.org/TR/wasm-core-1/#numeric-instructions)

| Instruction | |
| --- | --- |
| i*nn*.const *inn* | ✅ |
| f*nn*.const f*nn* | ✅ |
| i*nn*.*iunop* | ✅ |
| f*nn*.*funop* | ✅ |
| i*nn*.*binop* | ✅ |
| f*nn*.*fbinop* | ✅ |
| i*nn*.*itestop* | ✅ |
| i*nn*.*irelop* | ✅ |
| f*nn*.*frelop* | ✅ |
| i32.wrap_i64 | ✅ |
| i64.extend_i32_*sx* | ✅ |
| i*nn*.trunc_f*mm*_*sx* | ✅ |
| f32.demote_f64 | ✅ |
| f64.promote_f32 | ✅ |
| f*nn*.convert_i*mm*_*sx* | ✅ |
| i*nn*.reinterpret_f*nn* | ✅ |
| f*nn*.reinterpret_i*nn* | ✅ |

## [Parametric instructions](https://www.w3.org/TR/wasm-core-1/#parametric-instructions)

| Instruction | |
| --- | --- |
| drop | ✅ |
| select | ❌ |

## [Variable instructions](https://www.w3.org/TR/wasm-core-1/#variable-instructions)

| Instruction | |
| --- | --- |
| local.get *localidx* | ✅ |
| local.set *localidx* | ✅ |
| local.tee *localidx* | ❌ |
| global.get *globalidx* | ❌ |
| global.set *globalidx* | ❌ |

## [Memory instructions](https://www.w3.org/TR/wasm-core-1/#memory-instructions)

| Instruction | |
| --- | --- |
| i*nn*.load *memarg* | ✅¹ |
| f*nn*.load *memarg* | ✅¹ |
| i*nn*.store *memarg* | ✅² |
| f*nn*.store *memarg* | ✅² |
| i*nn*.load8_*sx* *memarg* | ❌ |
| i*nn*.load16_*sx* *memarg* | ❌ |
| i64.load32_*sx* *memarg* | ❌ |
| i*nn*.store8 *memarg* | ❌ |
| i*nn*.store16 *memarg* | ❌ |
| i64.store32 *memarg* | ❌ |
| memory.size | ❌³ |
| memory.grow | ❌³ |

¹Via ref.load.<br>
²Via ref.store.<br>
³Managed by the runtime.

## [Control instructions](https://www.w3.org/TR/wasm-core-1/#control-instructions)

| Instruction | |
| --- | --- |
| nop | ✅ |
| unreachable | ✅ |
| block *resulttype* *instr*\* end | ✅ |
| loop *resulttype* *instr*\* end | ✅ |
| if *resulttype* *instr*\* else *instr*\* end | ✅ |
| br *labelidx* | ✅ |
| br_if *labelidx* | ❌ |
| br_table *vec*(*labelidx*) *labelidx* | ❌ |
| return | ✅ |
| call *funcidx* | ✅ |
| call_indirect *typeidx* | ✅ |

# Other features

* No host calls
* No declaring or importing memories or tables
* No start function