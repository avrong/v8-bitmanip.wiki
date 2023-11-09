## Zba extension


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

### Обозначения

* rs, rs1, rs2, ..., rsi – регистры с входными данными (source register)
* rd – регистр, куда будет записан результат операции (destination register)
* shamt – число бит для сдвига (shift amount)
* xlen – размер регистров в битах (e.g. 32, 64)

### Rotate left (Register)

- Название: `rol`
- Входные параметры: `rs1`, `rs2`
- Выходные данные: `rd`

#### Принцип работы:

Псевдокод и описание инструкции в доке расходятся.
С учетом псевдокода для `rolw`, думаю, что правильно так:

- Берем 5 или 6 (в зависимости от разрядности) младших бит `rs2`
- Получившееся двоичное число является значением `shamt`
- Циклически сдвигаем биты в `rs1`: `(rs1 << shamt) | (rs1 >> (xlen - shamt))`

#### Поддержка:

- RV32
- RV64

### Rotate left Word (Register)

- Название: `rolw`
- Входные параметры: `rs1`, `rs2`
- Выходные данные: `rd`

#### Принцип работы:

- Берем 5 младших бит `rs2`
- Получившееся двоичное число является значением `shamt`
- Старшие 32 бита в `rs1` зануляем
- Циклически сдвигаем биты в `rs1`: `(rs1 << shamt) | (rs1 >> (32 - shamt))`
- В получившемся после сдвига числе старшие 32 бита выставляем в 1

#### Поддержка:

- RV64

### Rotate right (Register)

- Название: `ror`
- Входные параметры: `rs1`, `rs2`
- Выходные данные: `rd`

#### Принцип работы:

Аналогично `rol`, непонятно, каким образом получается циклический сдвиг
в приведенном псевдокоде. Наверное, правильно так:

- Берем 5 или 6 (в зависимости от разрядности) младших бит `rs2`
- Получившееся двоичное число является значением `shamt`
- Циклически сдвигаем биты в `rs1`: `(rs1 >> shamt) | (rs1 << (xlen - shamt))`

#### Поддержка:

- RV64
- RV32

### Rotate right (Immediate)

- Название: `rori`
- Входные параметры: `rs1`, `shamt`
- Выходные данные: `rd`

#### Принцип работы:

- 27 или 58 (в зависимости от разрядности) старших бит `shamt` зануляем
- Циклически сдвигаем биты в `rs1`: `(rs1 >> shamt) | (rs1 << (xlen - shamt))`

#### Поддержка:

- RV64
- RV32

### Rotate right Word (Immediate)

- Название: `roriw`
- Входные параметры: `rs1`, `shamt`
- Выходные данные: `rd`

#### Принцип работы:

- 59 старших бит `shamt` зануляем
- Старшие 32 бита в `rs1` зануляем
- Циклически сдвигаем биты в `rs1`: `(rs1 >> shamt) | (rs1 << (32 - shamt))`
- В получившемся после сдвига числе старшие 32 бита выставляем в 1

#### Поддержка:

- RV64

### Rotate right Word (Register)

- Название: `rorw`
- Входные параметры: `rs1`, `rs2`
- Выходные данные: `rd`

#### Принцип работы:

- 59 старших бит `rs2` зануляем
- Получившееся двоичное число является значением `shamt`
- Старшие 32 бита в `rs1` зануляем
- Циклически сдвигаем биты в `rs1`: `(rs1 >> shamt) | (rs1 << (32 - shamt))`
- В получившемся после сдвига числе старшие 32 бита выставляем в 1

#### Поддержка:

- RV64

### OR Combine

- Название: `orc.b`
- Входные параметры: `rs`
- Выходные данные: `rd`

#### Принцип работы:

Тут опять в псевдокоде какая-то лажа. Могу только предполагать, что работает так:

- Делим `rs` на чанки по 8 бит
    - `rs[31..24], rs[23..16], ..., rs[7..0]`
- Если в чанке хотя бы один из битов равен 1, то остальные его биты приравниваем к 1
    - `map (byte => byte != 0 ? 0xFF : byte) rs[31..24], rs[23..16], ..., rs[7..0]`

#### Поддержка:

- RV64
- RV32

### Byte-reverse

- Название: `rev8`
- Входные параметры: `rs`
- Выходные данные: `rd`

#### Принцип работы:

- Делим `rs` на чанки по 8 бит
    - `rs[31..24], rs[23..16], ..., rs[7..0]`
- Записываем в `rd` чанки в обратном порядке
    - `rs[7..0], rs[15..8], ..., rs[31..24]`

#### Поддержка:

- RV64
- RV32

### В какие функции можно добавить инструкции из ZBB Bitwise Rotation

- MacroAssembler::ByteSwap – `rev8`
- MacroAssembler::Ror (для RV32) – `ror/rori`
- MacroAssembler::Ror (для RV64) – `rorw/roriw`
- MacroAssembler::Dror – `ror/rori`
