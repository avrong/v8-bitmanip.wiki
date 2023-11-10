## Zba extension

#### add.uw

Add unsigned word

<pre>
add.uw <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

Replacement: `size = 32`
<pre>
slli <i>rd</i>, <i>rs1</i>, XLEN - size
add <i>rd</i>, <i>rd</i>, XLEN - size
</pre>

Use in OpenJDK:
```c++
// zero rigster
constexpr Register zr = x0;

// zero extend word
  inline void zext_w(Register Rd, Register Rs) {
    add_uw(Rd, Rs, zr);
  }

void MacroAssembler::zero_extend(Register dst, Register src, int bits) {
  if (UseZba && bits == 32) {
    zext_w(dst, src);
    return;
  }

  if (UseZbb && bits == 16) {
    zext_h(dst, src);
    return;
  }

  if (bits == 8) {
    zext_b(dst, src);
  } else {
    slli(dst, src, XLEN - bits);
    srli(dst, dst, XLEN - bits);
  }
}
```

#### shadd group

Shift left by (1/2/3) and add

<pre>
sh1add <i>rd</i>, <i>rs1</i>, <i>rs2</i>
sh2add <i>rd</i>, <i>rs1</i>, <i>rs2</i>
sh3add <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

Replacement: `size = 1 | 2 | 3`
<pre>
slli <i>rd</i>, <i>rs1</i>,  size
add <i>rd</i>, <i>rs2</i>, rd
</pre>

Use in OpenJDK:
```c++
// shift left by shamt and add
// Rd = (Rs1 << shamt) + Rs2
void MacroAssembler::shadd(Register Rd, Register Rs1, Register Rs2, Register tmp, int shamt) {
  if (UseZba) {
    if (shamt == 1) {
      sh1add(Rd, Rs1, Rs2);
      return;
    } else if (shamt == 2) {
      sh2add(Rd, Rs1, Rs2);
      return;
    } else if (shamt == 3) {
      sh3add(Rd, Rs1, Rs2);
      return;
    }
  }

  if (shamt != 0) {
    assert_different_registers(Rs2, tmp);
    slli(tmp, Rs1, shamt);
    add(Rd, Rs2, tmp);
  } else {
    add(Rd, Rs1, Rs2);
  }
}
```

#### shadd.uw group

Shift unsigned word left by (1/2/3) and add

<pre>
sh1add.uw <i>rd</i>, <i>rs1</i>, <i>rs2</i>
sh2add.uw <i>rd</i>, <i>rs1</i>, <i>rs2</i>
sh3add.uw <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

Replacement: `size = 32`
<pre>
slli <i>rd</i>, <i>rs1</i>, XLEN - size
slli <i>rd</i>, <i>rd</i>, 1
add <i>rd</i>, <i>rd</i>, XLEN - size
</pre>

Use in OpenJDK:
```c++
// Nowadays not used in OpenJDK
```

#### slli.uw

Shift-left unsigned word (Immediate)

<pre>
slli.uw <i>rd</i>, <i>rs1</i>, <i>shmat</i>
</pre>

Replacement:
<pre>
add.uw <i>rd</i>, <i>rs1</i>, rs2
slli <i>rd</i>, <i>rd</i>, shmat
</pre>

Use in OpenJDK:
```c++
// Nowadays not used in OpenJDK
```

## Zbb: Basic bit-manipulation

### Logical with negate

#### andn

AND with inverted operand

<pre>
andn <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

Replacement:
<pre>
not <i>rd</i>, <i>rs2</i>
and <i>rd</i>, <i>rs1</i>, <i>rd</i> 
</pre>
<pre>
xori <i>rd</i>, <i>rs2</i>, <i>-1</i>
and <i>rd</i>, <i>rs1</i>, <i>rd</i> 
</pre>

Use in OpenJDK:
```c++
// Rd = Rs1 & (~Rd2)
void MacroAssembler::andn(Register Rd, Register Rs1, Register Rs2) {
  if (UseZbb) {
    Assembler::andn(Rd, Rs1, Rs2);
    return;
  }

  notr(Rd, Rs2);
  andr(Rd, Rs1, Rd);
}
```

#### orn

OR with inverted operand

<pre>
orn <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

Replacement:
<pre>
not <i>rd</i>, <i>rs2</i>
or <i>rd</i>, <i>rs1</i>, <i>rd</i> 
</pre>
<pre>
xori <i>rd</i>, <i>rs2</i>, <i>-1</i>
or <i>rd</i>, <i>rs1</i>, <i>rd</i> 
</pre>

Use in OpenJDK:
```c++
// Rd = Rs1 | (~Rd2)
void MacroAssembler::orn(Register Rd, Register Rs1, Register Rs2) {
  if (UseZbb) {
    Assembler::orn(Rd, Rs1, Rs2);
    return;
  }

  notr(Rd, Rs2);
  orr(Rd, Rs1, Rd);
}
```

#### xnor

Exclusive NOR

<pre>
xnor <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

Replacement:
<pre>
not <i>rd</i>, <i>rs2</i>
xor <i>rd</i>, <i>rs1</i>, <i>rd</i> 
</pre>
<pre>
xori <i>rd</i>, <i>rs2</i>, <i>-1</i>
xor <i>rd</i>, <i>rs1</i>, <i>rd</i> 
</pre>

### Sign- and zero-extension

#### sext.b / sext.h

Sign-extend byte / halfword

<pre>
sext.b <i>rd</i>, <i>rs</i> / sext.h <i>rd</i>, <i>rs</i>
</pre>

Replacement: `size = 8 / 16`
<pre>
slli <i>rd</i>, <i>rs</i>, XLEN - size
srai <i>rd</i>, <i>rd</i>, XLEN - size
</pre>

Use in OpenJDK:
```c++
void MacroAssembler::sign_extend(Register dst, Register src, int bits) {
  if (UseZbb) {
    if (bits == 8) {
      sext_b(dst, src);
      return;
    } else if (bits == 16) {
      sext_h(dst, src);
      return;
    }
  }

  if (bits == 32) {
    sext_w(dst, src);
  } else {
    slli(dst, src, XLEN - bits);
    srai(dst, dst, XLEN - bits);
  }
}
```

#### zext.h

Zero-extend halfword

<pre>
zext.h <i>rd</i>, <i>rs</i>
</pre>

Replacement:
<pre>
slli <i>rd</i>, <i>rs</i>, XLEN - 16
srli <i>rd</i>, <i>rd</i>, XLEN - 16
</pre>

Use in OpenJDK:
```c++
void MacroAssembler::zero_extend(Register dst, Register src, int bits) {
  if (UseZba && bits == 32) {
    zext_w(dst, src);
    return;
  }

  if (UseZbb && bits == 16) {
    zext_h(dst, src);
    return;
  }

  if (bits == 8) {
    zext_b(dst, src);
  } else {
    slli(dst, src, XLEN - bits);
    srli(dst, dst, XLEN - bits);
  }
}
```

### Count leading/training zero bits

#### clz

Count leading zero bits

<pre>
clz <i>rd</i>, <i>rs</i>
</pre>

#### clzw

Count leading zero bits in word

<pre>
clzw <i>rd</i>, <i>rs</i>
</pre>

#### ctz

Count leading zero bits

<pre>
ctz <i>rd</i>, <i>rs</i>
</pre>

Use in OpenJDK:
```c++
// Count bits of trailing zero chars from lsb to msb until first non-zero element.
// For LL case, one byte for one element, so shift 8 bits once, and for other case,
// shift 16 bits once.
void MacroAssembler::ctzc_bit(Register Rd, Register Rs, bool isLL, Register tmp1, Register tmp2) {
  if (UseZbb) {
    assert_different_registers(Rd, Rs, tmp1);
    int step = isLL ? 8 : 16;
    ctz(Rd, Rs);
    andi(tmp1, Rd, step - 1);
    sub(Rd, Rd, tmp1);
    return;
  }

  assert_different_registers(Rd, Rs, tmp1, tmp2);
  Label Loop;
  int step = isLL ? 8 : 16;
  mv(Rd, -step);
  mv(tmp2, Rs);

  bind(Loop);
  addi(Rd, Rd, step);
  andi(tmp1, tmp2, ((1 << step) - 1));
  srli(tmp2, tmp2, step);
  beqz(tmp1, Loop);
}
```

#### ctzw

Count leading zero bits

<pre>
ctzw <i>rd</i>, <i>rs</i>
</pre>


### Integer minimum/maximum

#### max

Maximum

<pre>
max <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

Additional usage – absolute value of a signed integer:
<pre>
neg <i>rd</i>, <i>rs</i>
max <i>rd</i>, <i>rs</i>, <i>rd</i>
</pre>

#### maxu

Unsigned maximum

<pre>
maxu <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

#### min

Minimum

<pre>
min <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

#### minu

Unsigned minimum

<pre>
minu <i>rd</i>, <i>rs1</i>, <i>rs2</i>
</pre>

### Count population

#### cpop

Count set (1) bits

<pre>
cpop <i>rd</i>, <i>rs</i>
</pre>

Software Hint:\
This operation is known as *population count*, *popcount*, *sideways sum*, *bit summation*, or
*Hamming weight*.
The GCC builtin function `__builtin_popcount (unsigned int x)` is implemented by
`cpop` on RV32 and by `cpopw` on RV64. The GCC builtin function `__builtin_popcountl
(unsigned long x)` for LP64 is implemented by `cpop` on RV64.


#### cpopw

Count set (1) bits in word

<pre>
cpopw <i>rd</i>, <i>rs</i>
</pre>

## Zbb: Bitwise rotation

### Legend

* rs, rs1, rs2, ..., rsi – source registers (registers with input data)
* rd – destination register (register with output data)
* shamt – shift amount (number of bits for shift operation)
* xlen – size of registers in bits (e.g. 32, 64)

### Rotate left (Register)

- Op Name: `rol`
- Input params: `rs1`, `rs2`
- Output params: `rd`

#### Operating principle:

Pseudocode and instruction description differs.
According to `rolw` specification, I think that the steps below are correct:

- Get 5 or 6 least significant bits of `rs2`: `rs2 & (xlen - 1)`
    - `shamt = rs2 & (xlen - 1)`
- Rotate bits in `rs1`
    - `rd = (rs1 << shamt) | (rs1 >> (xlen - shamt))`

#### Platforms:

- RV32
- RV64

### Rotate left Word (Register)

- Op Name: `rolw`
- Input params: `rs1`, `rs2`
- Output params: `rd`

#### Operating principle:

- Get 5 least significant bits of `rs2`
    - `shamt = rs2 & 0b11111`
- Set 32 most significant bits of `rs1` to 0
    - `rs1 = rs1 & 0xFFFFFFFF`
- Rotate bits in `rs1`
    - `rd = (rs1 << shamt) | (rs1 >> (32 - shamt))`
- Set 32 most significant bits of `rd` to 1
    - `rd = rd | 0xFFFFFFFF00000000`

#### Platforms:

- RV64

### Rotate right (Register)

- Op Name: `ror`
- Input params: `rs1`, `rs2`
- Output params: `rd`

#### Operating principle:

Pseudocode and instruction description differs (imho).
I think that the steps below are correct:

- Get 5 or 6 least significant bits of `rs2`
    - `shamt := rs2 & (xlen - 1)`
- Rotate bits in `rs1`
    - `rd = (rs1 >> shamt) | (rs1 << (xlen - shamt))`

#### Platforms:

- RV64
- RV32

### Rotate right (Immediate)

- Op Name: `rori`
- Input params: `rs1`, `shamt`
- Output params: `rd`

#### Operating principle:

- Set 27 or 58 most significant bits of `shamt` to 0
    - `shamt = shamt & (xlen - 1)`
- Rotate bits in `rs1`
    - `rd = (rs1 >> shamt) | (rs1 << (xlen - shamt))`

#### Platforms:

- RV64
- RV32

### Rotate right Word (Immediate)

- Op Name: `roriw`
- Input params: `rs1`, `shamt`
- Output params: `rd`

#### Operating principle:

- Set 59 most significant bits of `shamt` to 0
    - `shamt = shamt & 0b11111`
- Set 32 most significant bits of `rs1` to 0
    - `rs1 = rs1 & 0xFFFFFFFF`
- Rotate bits in `rs1`
    - `rd = (rs1 >> shamt) | (rs1 << (32 - shamt))`
- Set 32 most significant bits of `rd` to 1
    - `rd = rd | 0xFFFFFFFF00000000`

#### Platforms:

- RV64

### Rotate right Word (Register)

- Op Name: `rorw`
- Input params: `rs1`, `rs2`
- Output params: `rd`

#### Operating principle:

- Set 59 most significant bits of `rs2` to 0
    - `shamt = rs2 & 0b11111`
- Set 32 most significant bits of `rs1` to 0
    - `rs1 = rs1 & 0xFFFFFFFF`
- Rotate bits in `rs1`
    - `rd = (rs1 >> shamt) | (rs1 << (32 - shamt))`
- Set 32 most significant bits of `rd` to 1
    - `rd = rd | 0xFFFFFFFF00000000`

#### Platforms:

- RV64

### OR Combine

- Op Name: `orc.b`
- Input params: `rs`
- Output params: `rd`

#### Operating principle:

Pseudocode and operation description differs (again).
I hope the below steps are correct.

- Split `rs` into 8-bit chunks
    - `rs[31..24], rs[23..16], ..., rs[7..0]`
- If any of bits in the chunk equals to 1, then set all bits to 1
    - `map (byte => byte != 0 ? 0xFF : byte) rs[31..24], rs[23..16], ..., rs[7..0]`

#### Platforms:

- RV64
- RV32

### Byte-reverse

- Op Name: `rev8`
- Input params: `rs`
- Output params: `rd`

#### Operating principle:

- Split `rs` into 8-bit chunks
    - `rs[31..24], rs[23..16], ..., rs[7..0]`
- Reverse order of chunks
    - `rs[7..0], rs[15..8], ..., rs[31..24]`

#### Platforms:

- RV64
- RV32

### Possible usages

- MacroAssembler::Ror (для RV32) – `ror/rori`
- MacroAssembler::Dror – `ror/rori`
- MacroAssembler::Ror (для RV64) – `rorw/roriw`
- MacroAssembler::ByteSwap – `rev8`
