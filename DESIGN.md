# serialize.lobster: the design every card copies

serialize.lobster ports serialize, the open-source bitpacking serializer, to
[Lobster](https://github.com/aardappel/lobster). It is the bottom layer under
schema's Lobster leg. This page settles every decision, so each family card
after it fills one set of files and decides nothing. Sections (a) to (g) are
the contract.

**The oracle.** serialize.c v2.2.0 (`9fba24370a02a4857c951040f9ce478f14c0647c`),
format 2.1, is the reference. This port matches it byte for byte and refusal for refusal.
serialize.luau
(`e9acef6fee5efbb1c7b33a25843dba9aa59f6b22`) is the closest worked port and
shaped this page. Both are read and never imported. STANDARD.md's
Implementation Law says sibling ports are never sources, so where the Luau page
and serialize.c disagree, serialize.c and STANDARD.md decide.

**The vendored standard.** `STANDARD.md`, `IMPLEMENTING.md`, `conformance/`
and `conformance-controls/` are copied
VERBATIM from mas-bandwidth/serialize at `0ecb1471b012cd55120243ea31bb47b68393d73c`:
format 2.1, the wire of serialize v2.3.0. Format 2.1 changed one operation:
`int_relative`'s five bounded tiers hold exactly 4, 16, 256, 4096 and 65536
values (2 to 5, 6 to 21, 22 to 277, 278 to 4373, 4374 to 69909), one bit less
each than format 2.0, and the two formats misread each other's `int_relative`
fields. They carry the 2.1.1
rulings: one
write-misuse mechanism, the trap (U9); a measure checks what a write checks
(U6); `serialize_copy_string` backs off to a whole character and the exports
ruling (U15). Before it the pins were tag v2.1.4, tag v2.1.3, tag v2.1.1
(`bd3d67e23c8acc2c45eff69633dbe16c029a2cba`), tag v2.1.0
(`884bc3098c9619d67308d9c6b5cdf38593d98b69`: format 2.0, standard 2.1, the
`rejected` reason and the uniform rules U1 to U16), tag v2.0.1 (`b812b75cc0a75dd925af74103ab1f155b9431ac1`),
and tag v2.0.0 (merge `8dae4cc08b7b46c9b5fcf08dad5e99ad1348b76b`).
`tools/revendor.sh <tag-or-commit>` copies them from a fetch of the ref and
diffs each one, and the CI `corpus` job diffs all four against the ref
(`SERIALIZE_REF`) on every run. The corpus holds 18 files: format 2.0 removed
`wstring.txt` and added `end.txt`.

Nothing here edits them; a change arrives by re-vendoring from a new ref.

**The pin.** Lobster v2026.8 is pinned through its release zip, with the sha256
below. The tag `v2026.8` is the annotated tag object
`0921f7dd57458e1373a054880b84ceb9b5d719a5`, which points at commit
`acc66d71978ae5525be1356aa622fbaa9a57e848`. `0921f7dd5745` is the tag object,
not a commit; the `--cpp` leg checks out the commit. The setup is
`make dist-lobster`, described in (g).

## (a) THE API

`import serialize` brings in the whole library. The test runner and `make bench`
stage `src/` beside the program; see (g).

**One spelling for three streams.** serialize.c spells every operation three
times, as `serialize_write_X`, `serialize_read_X` and `serialize_measure_X`,
because C has no templates. Lobster has the next best thing. A function whose
argument has no type is specialized at compile time for each type it is called
with, which is the C++ library's template model. So this port gives each
operation ONE name, `serialize_X`, defined on all three stream classes with the
same signature. A message is written once, as a function over an untyped
stream:

    def serialize(m::message, s) -> bool:
        m.health = s.serialize_int(m.health, 0, 100)
        m.alive = s.serialize_bool(m.alive)
        return s.ok()

A message serialized through a top-level function must be a `class`, not a
`struct`: a Lobster `struct` is passed by value, so the writes land on a copy
and are lost.

That one definition compiles three ways. STANDARD.md, "Read-only and write-only
forms", says the API surface is not constrained, and that one stream
abstraction with read, write and measure conformers is admitted. The
`serialize_` prefix is kept from serialize.c. Lobster's `namespace` does not
apply to methods called with dot syntax (measured: `s.serialize_int` fails to
resolve when the definition sits in a namespace), so the library uses the
prefix and declares no namespace.

**Values move by return.** Lobster has no out parameters. Every value operation
takes the destination's current value and returns two things: the new value,
and `ok`, which is `true` on success and `false` on a refusal.

- A write returns its input unchanged.
- A read returns the decoded value. On a refusal it returns the input
  unchanged, so a refused read leaves the destination as it was (STANDARD.md,
  Reader Obligations).
- A measure returns its input.

Lobster discards a return value that has no variable to receive it, so
`m.x = s.serialize_int(m.x, 0, 7)` is the usual form. The read latch, (e),
makes it safe to check `s.ok()` once at the end; a write or a measure has no
latch, because its misuse traps at the call (IMPLEMENTING.md U9).
Operations that carry no value (`serialize_align`, `serialize_end`,
`serialize_object`) return `ok` alone.

**A packet ends with its end.** STANDARD.md, end: a reader reads
`s.serialize_end()` after the last field of the packet's top-level object,
over a stream holding exactly the bytes the writer reported. It refuses a
whole byte or more left over as `trailing_data` and a set bit in the final
byte's unused bits as `nonzero_padding`. A writer's end emits nothing and a
measure's costs nothing, so the same message function serves all three:

    def serialize(m::message, s) -> bool:
        m.health = s.serialize_int(m.health, 0, 100)
        m.alive = s.serialize_bool(m.alive)
        s.serialize_end()
        return s.ok()

### The streams (src/serialize_stream.lobster)

| Lobster | serialize.c | notes |
|---|---|---|
| `serialize_write_stream(buffer:string)` | `serialize_write_stream_init` | the capacity is `length(buffer)`, which must be a multiple of 8 (else abort) |
| `serialize_read_stream(data:string, bytes:int)` | `serialize_read_stream_init` | in place; `length(data) >= bytes + 8`, the slack contract (else refused at initialization as `value_out_of_range`) |
| `serialize_read_stream_padded(data:string)` | `serialize_read_stream_init_padded` | copies `data` into a fresh string with 8 zero bytes of slack |
| `serialize_measure_stream()` | `serialize_measure_stream_init` | |
| `s.flush()` (write) | `serialize_write_flush` | call once, after the final write |
| `s.bits_processed()`, `s.bytes_processed()` | `serialize_*_bits_processed`, `_bytes_processed` | |
| `s.bits_available()` (write) | `serialize_write_bits_available` | |
| `s.bits_remaining()` (read) | `serialize_read_bits_remaining` | |
| `s.align_bits()` (write, read) | `serialize_write_align_bits`, `serialize_read_align_bits` | |
| `s.error()`, `s.ok()` | `serialize_*_error` | `ok()` is `not error()` |
| `s.fail(reason)` | `serialize_write_fail`, `serialize_read_fail` | on a read it latches the stream with a reason and returns `false`; only the first reason is kept; no reason, or a value outside the closed list, records `rejected` (U14); on a write or a measure it returns `false`, records nothing and never traps (U6, U9) |
| `s.reject()` | (C++ `serialize_reject`) | the caller's own refusal: on a read it latches `rejected` through `fail`; on a write or a measure it is misuse and traps (U2, U9) |
| `s.refusal`, `s.refusal_name()` | `serialize_read_refusal`, `serialize_refusal_name` | the first refusal's reason, `serialize_refusal_none` (`"none"`) before one |
| `s.is_writing()`, `s.is_reading()` | (C++ `IsWriting`, `IsReading`) | added, see below |

Deviations, each with its reason:

- **Write buffer.** A write buffer is a multiple of 8 bytes, as the whole
  family requires (IMPLEMENTING.md U1), and the constructor aborts otherwise.
  Each word is stored with `write_int64_le`, and Lobster's `write_int64_le`
  GROWS a string when the store runs past its end, so a final 8-byte store
  into a shorter tail would silently resize the caller's buffer.
- **Flush is required.** The caller's buffer is unspecified until `flush()`
  stores the partial word (IMPLEMENTING.md U11).
- **Read slack.** `serialize_read_stream` checks the slack contract once, at
  construction. A Lobster read past a string's end is a VM error, not
  undefined behaviour, so a broken contract would otherwise trap later, at a
  point decided by data. A caller that breaks it, or names a negative byte
  count, gets a stream refused at initialization as `value_out_of_range` over
  no bits: every read on it refuses, and nothing traps (IMPLEMENTING.md U7).
- **No re-initialization.** A stream is created fresh, and a failed stream is
  discarded. STANDARD.md, "Failure is terminal", says "An implementation with
  no re-initialization discards." Re-initialization is optional
  (IMPLEMENTING.md U13), and this port has none.
- **Direction.** `is_writing()` and `is_reading()` are added (the measure
  stream answers false to both). One function that serves three streams
  sometimes has to branch on direction, as the C++ `Stream` interface allows.
- **The failed read cursor.** serialize.c poisons a failed read stream's
  cursor to `num_bits + 1`. This port keeps the latch in the `failed` field
  instead, and the cursor stays where the last successful operation left it.
  Lobster's per-read cost is the same either way: every read tests the latch
  first, as STANDARD.md requires of zero-bit reads.

### The operations (every stream)

| method | value type | serialize.c | family file |
|---|---|---|---|
| `serialize_bits(value, bits)` | int in [0,2^32); bits in [1,32] | `serialize_*_bits` | bitpacker |
| `serialize_bits64(value, bits)` | int (u64 pattern); bits in [1,64] | `serialize_*_bits64` | bitpacker |
| `serialize_bool(value)` | bool | `serialize_*_bool` | stream |
| `serialize_align()` | returns ok | `serialize_*_align` | stream |
| `serialize_end()` | returns ok | `serialize_*_end` | stream |
| `serialize_uint8(value)`, `serialize_uint16`, `serialize_uint32` | int | `serialize_*_uint8/16/32` | stream |
| `serialize_uint64(value)` | int (u64 pattern) | `serialize_*_uint64` | stream |
| `serialize_int(value, min, max)` | int; min, max int32 | `serialize_*_int` | int |
| `serialize_int64(value, min, max)` | int | `serialize_*_int64` | int |
| `serialize_int_relative(previous, current)` | int; returns current | `serialize_*_int_relative` | int |
| `serialize_uint128(value)` | `serialize_uint128` | `serialize_*_uint128` | int128 |
| `serialize_int128(value, min, max)` | `serialize_int128` | `serialize_*_int128` | int128 |
| `serialize_float(value)` | float (a float32 on the wire) | `serialize_*_float` | float |
| `serialize_double(value)` | float | `serialize_*_double` | float |
| `serialize_fixed32(value, integer_bits, fraction_bits, min, max)` | int (int32 raw) | `serialize_*_fixed32` | fixed |
| `serialize_fixed64(value, integer_bits, fraction_bits, min, max)` | int (int64 raw) | `serialize_*_fixed64` | fixed |
| `serialize_fixed128(value, integer_bits, fraction_bits, min, max)` | `serialize_int128` raw; min, max int | `serialize_*_fixed128` | fixed |
| `serialize_compressed_float(value, min, max, res)` | float | `serialize_*_compressed_float` | compressed_float |
| `serialize_compressed_float_precomputed(value, max_integer_value, bits, delta, min)` | float | `serialize_*_compressed_float_precomputed` | compressed_float |
| `serialize_bytes(data, bytes)` | string; returns data | `serialize_*_bytes` | bytes |
| `serialize_string(value, buffer_size)` | string | `serialize_*_string` | bytes |
| `serialize_object(object)` | returns ok | (STANDARD.md, object) | object |
| `reject()` | returns `false` | (C++ `serialize_reject`; STANDARD.md, Refusal reasons) | stream |

The measure forms take the same arguments as the write forms. A measure's
width comes from what sets it: the bounds, `bits`, and the value only for
int_relative and string. It makes every check a write makes on the value and
the declaration, except the room left in a buffer it does not have, by the
same trap (IMPLEMENTING.md U6).

### The free functions

| Lobster | serialize.c | family file |
|---|---|---|
| `serialize_format_version` (`"2.1"`) | STANDARD.md, Format version | stream |
| `serialize_refusal` (enum), `serialize_refusal_name(r)`, `serialize_refusal_names` | `serialize_refusal_t`, `serialize_refusal_name` | stream |
| `serialize_float32_bits_are_finite(u)`, `serialize_float64_bits_are_finite(u)` | (C++ `float_bits_are_finite`, `double_bits_are_finite`) | float |
| `serialize_bits_required(min, max)` | `serialize_bits_required` (the uint32 domain) | bitpacker |
| `serialize_bits_required64(min, max)` | `serialize_bits_required64` (u64 patterns) | bitpacker |
| `serialize_uint128 { lo, hi }`, `serialize_int128 { lo, hi }` | `serialize_uint128_t`, `serialize_int128_t` | int128 |
| `serialize_uint128_make(hi, lo)`, `serialize_int128_make(hi, lo)` | `serialize_uint128_make`, `serialize_int128_make` (hi first, as C) | int128 |
| `serialize_int128_from_int64(v)` | `serialize_int128_from_int64` | int128 |
| `serialize_uint128_equal(a, b)`, `serialize_int128_equal(a, b)` | same | int128 |
| `serialize_int128_compare(a, b)` (-1, 0, 1, signed) | same | int128 |
| `serialize_compressed_float_params(min, max, res)` returns `max_integer_value, bits, delta` | `serialize_compressed_float_params` (out parameters become three returns) | compressed_float |
| `serialize_float32_round(x)`, `serialize_float32_bits(x)`, `serialize_float32_from_bits(u)`, `serialize_float64_bits(x)`, `serialize_float64_from_bits(u)` | (the routes in (c)) | float |
| `serialize_ult`, `serialize_ule`, `serialize_mask`, `serialize_shr`, `serialize_shl` | (the number model, (c); internal, no promise: (e), "The public surface") | stream |

`serialize_copy_string(source, dest_size)` (IMPLEMENTING.md U15) returns the
copy a fixed-size destination of `dest_size` bytes holds, on the source's
bytes: those before its first NUL; if there are more than `dest_size - 1`,
the first `dest_size - 1`, then bytes dropped from the end while the first
byte left out is a UTF-8 continuation byte (`10xxxxxx`), so the copy never
ends inside a character and `serialize_string` with `buffer_size =
dest_size` accepts it. A Lobster string is a value, so the prefix is returned
rather than written through a pointer. `dest_size < 1` is write misuse and
traps (U9).

**serialize_object.** serialize.c has no object operation; STANDARD.md does.
`s.serialize_object(o)` refuses on a failed stream before calling anything
(STANDARD.md, Reader Obligations: zero-bit reads consult the latch). Otherwise
it calls `o.serialize(s)`. That is the caller's own generic function, which is
specialized per stream and returns `true` on success. When it returns `false`
on a read, the stream latches through `s.fail(serialize_refusal_rejected)`, so
a refused object leaves the stream terminal: a refusal inside the object keeps
its own first reason, and an object that refuses a decoded value of its own,
with no stream refusal, reports `rejected` (standard 2.1; IMPLEMENTING.md U2).
On a write or a measure it records nothing and answers `false` (U6, U9). The operation adds no
bytes of its own. A caller refusing outside any object calls `s.reject()`.

**bool.** A Lobster `bool` is an enum. A read returns `bool(bit)`.

**Refusal reasons.** Every refusal names its rule from STANDARD.md's closed
list, spelled by `serialize_refusal_name` exactly as STANDARD.md spells it:
`past_end`, `value_out_of_range`, `nonzero_padding`, `trailing_data`,
`non_finite_float`, `invalid_utf8`, `embedded_nul`, `non_canonical`, and
`rejected` (standard 2.1: the caller's own refusal, appended last so no other
member moves). The stream latches the FIRST reason; a later refusal on a
failed stream is its echo and keeps it, and a refused stream never reports
`none`. The idiom is an accessor, `s.refusal_name()`, next to the latch.

**wstring is gone.** Format 2.0 removed it: text is UTF-8 and only UTF-8.

## (b) BIT ORDER AND ENDIANNESS

Exactly as serialize.c. STANDARD.md, General Conventions, quoted:

> All multi-byte quantities are **little-endian**.
>
> The stream is accumulated in a **64-bit scratch word**. Bits are packed
> **least-significant-bit first**: the first value written occupies the lowest
> bits of the first word. When the scratch fills, the 64-bit word is copied to
> the buffer in host byte order on little-endian machines, and byte-swapped on
> big-endian machines. The result is the same bytes on the wire everywhere.
>
> A value of `n` bits, written when the scratch already holds `s` bits, occupies
> bits `[s, s+n)` of the current word. A value that would cross the 64-bit
> boundary is split: the low `64-s` bits complete the current word, and the
> remainder begins the next.
>
> **Flush.** After the final value, any partially filled scratch word is written
> out. The stream therefore always occupies a whole number of 8-byte words in the
> writer's buffer, but the meaningful length is the number of bytes actually
> required, rounded up to a byte.

The rules for this library:

- **The scratch word** is one Lobster `int`: `scratch`, `scratch_bits`,
  `word_index` and `bits_written` on the write stream. A full word is stored
  with `write_int64_le(buffer, word_index * 8, scratch)`. Lobster's
  `write_int64_le` is little-endian by definition, so no store consults the
  host.
- **The reader** loads a 64-bit window at byte granularity, with
  `read_uint64_le(data, bits_read >> 3)`, then shifts right by `bits_read & 7`
  and masks, as serialize.c's reader does. A window load may cover up to 8
  bytes past `bytes`, which is the slack contract (d). Those bytes are loaded
  and never interpreted: every bit the reader keeps lies below
  `8 * bytes`, because the read gate (e) checked the whole width first.
- **Widths over 32.** A `bits > 32` value is written as the low 32 bits first,
  as a 32-bit group, then the `bits - 32` high bits (STANDARD.md bits).
  `serialize_uint64` is the low 32 bits, then the high 32.
- **128-bit values.** A uint128 or int128 offset is the low 64-bit lane first,
  then the high lane. Each lane goes as `serialize_bits(half, 64)` (STANDARD.md
  uint128, int128).
- **Flush and length.** `flush()` stores the partial word.
  `bytes_processed()` is `(bits_processed() + 7) >> 3`.
- **Trailing bits.** The writer writes zeros, because the flushed scratch above
  the bit index is zero by construction. A reader never looks at them
  (STANDARD.md, Reader Obligations, Trailing bits).
- **Alignment.** `align_bits()` is `(8 - (bit_index & 7)) & 7`, and an already
  aligned align writes nothing.

## (c) THE NUMBER MODEL

Measured on a 64-core Linux bench with the pinned release binary, 2026-10-19:

- **One integer type.** Lobster's `int` is signed 64-bit, and every value of
  64 bits or fewer lives in it. That covers bits, uint8 to uint64, int, int64,
  int_relative, raw fixed values, quantized compressed floats and lengths. A
  u64 (uint64, `serialize_bits64`, the 128-bit lanes) is held as its
  two's-complement bit pattern, so `read_uint64_le` of eight 0xFF bytes is
  `-1`. Spell an unsigned constant in hex.
- **Right shifts.** `>>` is arithmetic: `0x8000000000000000 >> 63` is `-1`.
  Lobster has no logical shift, so every right shift of a word is followed by
  its mask, written as `serialize_shr(v, n)`.
- **Shift counts.** A shift count is taken mod 64: `1 << 64` is `1`. Every
  count that can reach 0 or 64 is therefore guarded, through `serialize_shl`,
  `serialize_shr` and `serialize_mask(bits)`. `serialize_mask(64)` is `-1`
  and `serialize_mask(0)` is `0`.
- **Unsigned order.** Comparing two u64 patterns flips the sign bit and then
  compares signed: `serialize_ult(a, b)` and `serialize_ule(a, b)`. Signed
  values (int64, fixed raw, the int128 high lane) use `<` directly.
- **Wrapping.** Lobster's `+`, `-` and `*` on `int` wrap two's-complement and
  never trap, so offsets such as `value - min` are taken in that arithmetic and
  then read unsigned. This is STANDARD.md's "uses wrapping operations on the
  read path".
- **128 bits.** Lobster has no 128-bit integer, so a 128-bit value is two int
  lanes, `{ lo, hi }`. This is serialize.c's own emulation (`serialize_u128_*`)
  and is the same wire.
- **popcount** exists and may serve bit length.
- **The int32 domain.** A parameter whose C type is `int32` (the bounds of
  `serialize_int` and `serialize_fixed32`, and `previous` in int_relative) is
  checked as an int32 at the call, and anything else traps on a write or a
  measure, (e). A value the C type could hold but the operation refuses traps
  too: write misuse has one mechanism (IMPLEMENTING.md U9).

**float32.** Lobster's `float` is f64 only. A float32 is rounded, and its bits
are produced, through a 16-byte scratch string the float family owns,
allocated once and reused. Two rounding routes and two bit routes were timed
over 10,000,000 calls each, under the JIT and under `--cpp` with clang -O2, on
a 64-core Linux bench on 2026-10-19 (the program is in "The timing" below). Run 1 drove the
binaries directly. Run 2 was `make bench`, at nice 19 with the bench's load
average near 24 on 64 cores.

| route | JIT ns/op (run 1 / run 2) | --cpp ns/op (run 1 / run 2) |
|---|---|---|
| f32 bits: `write_float32_le` + `read_uint32_le` into the scratch | 37.9 / 18.3 | 4.31 / 5.27 |
| f32 bits: `vector_to_buffer([x], 4)` + `read_uint32_le` | 149.8 / 71.3 | 34.3 / 50.5 |
| round to f32: `write_float32_le` + `read_float32_le` | 44.5 / 21.1 | 4.45 / 4.67 |
| round to f32: store into a `float<32>` struct field, read it back | 28.6 / 20.6 | 1.11 / 1.09 |
| f32 from bits: `write_int32_le` + `read_float32_le` | 42.7 / 21.3 | 4.21 / 4.63 |
| f64 bits: `write_float64_le` + `read_uint64_le` | 40.2 / 19.5 | 4.12 / 4.59 |

Decided:

- `serialize_float32_bits(x)` and `serialize_float32_from_bits(u)` go through
  the scratch string. It is the fastest route to the bits, 4x faster than
  `vector_to_buffer` under the JIT and 8x to 10x faster under `--cpp`.
- `serialize_float32_round(x)` goes through a `float<32>` field. It is never
  slower than the string under the JIT, and 4x faster under `--cpp`. Both
  routes produced the same sum over the 10,000,000 values.
- compressed_float's float32 arithmetic is emulated by `serialize_float32_round`
  after every float32 operation, in serialize.c's order. A double result
  carries more than 2p+2 bits, so each rounding of a double operation on
  float32 operands equals the float32 operation.
- `serialize_double` moves its bits through `write_float64_le` and
  `read_uint64_le`, and back the reverse way.
- A float32 read never converts: the 32 wire bits are tested for a finite
  pattern on the RAW bits, then become the value through
  `serialize_float32_from_bits`, so every finite pattern, negative zero and
  the subnormals included, is the value read. Format 2.0 carries finite
  values only, so no NaN payload needs to survive anything.

## (d) BYTES

- **The type.** Bytes are a Lobster `string` used as a byte buffer. A string
  is a reference value with copy-on-write semantics: the `write_*_le`,
  `write_substring` and `ensure_size` builtins return the string they stored
  into, which is a fresh copy when the argument is read-only or shared. A
  uniquely owned buffer, such as one built with `ensure_size`, is mutated in
  place and returned as the same string; a read-only or shared one is left
  untouched, so the caller must keep the returned string.
- **Writing.** The write stream stores its words directly into the caller's
  buffer, which is the zero-copy way out. After `flush()`, the caller's own
  string holds the message in its first `bytes_processed()` bytes. The caller
  builds the buffer with `ensure_size(string_with_capacity(n), n, 0)`, `n` a
  multiple of 8, and reuses it across messages. The constructor proves with a
  one-byte probe, restored immediately, that the buffer is writable in place,
  and traps otherwise.
- **Reading.** The read stream reads the caller's string in place with no copy
  when the caller holds the slack contract: `length(data) >= bytes + 8`. This
  is serialize.c's fast path. `serialize_read_stream_padded(data)` is the
  admitted copying entry (STANDARD.md, Reader Obligations, "A copying entry
  point ... is admitted"). It takes exact-length data and pays one copy.
- **serialize_bytes(data, bytes).** On write it sends the first `bytes` bytes
  of `data`, which must be at least that long (else abort). On read it stores
  the bytes into `data` at offset 0 and returns the resulting string: `data`
  itself when it is writable in place, a fresh string otherwise, which the
  caller must keep. `data` must already be at least `bytes` long (else the
  read refuses `value_out_of_range`).
  After a refusal its contents are unspecified, as STANDARD.md allows. The
  aligned body moves through `pack_bytes` and `unpack_bytes` (bitpacker),
  using whole 64-bit words where the run allows.
- **Strings.** A string's payload is its bytes, and `length(s)` is its byte
  length. On a write, a string longer than `buffer_size - 1` traps (e). A
  read returns a fresh string, because Lobster strings are values, so the
  read costs one copy. The reader refuses a NUL in the payload and malformed
  UTF-8 by its own check, equal to serialize.c's. Lobster's
  `string_to_unicode` is not used: it is not that check.

## (e) WRITER AND READER

**The writer is STRICT.** For every value, it emits exactly the bytes
serialize.c v2.2.0 emits. serialize.c's write path is trusted and asserts in
debug builds only (its ERRORS block, STANDARD.md's writes-trusted doctrine).
This port has no NDEBUG and no unchecked build: every Lobster build runs the
same code, so it is a checked build, always, and traps in every run
(IMPLEMENTING.md U9).

**One write-misuse mechanism: the trap (IMPLEMENTING.md U9).** Every write
and measure misuse traps at the call, before any bit of the operation is
written. The trap is `serialize_abort` in src/serialize_stream.lobster: it
prints `serialize: <rule>` and exits 70, through `return from program`, so
`--runtime-no-asserts` cannot remove it. Write misuse never latches: a write
stream has no refusal state for misuse to set, no misuse records a reason or
makes a later operation fail, and none returns `false`. `value_out_of_range`,
`non_finite_float`, `invalid_utf8`, `embedded_nul` and `past_end` are a
reader's reasons only. Write misuse is:

- a value outside its range or its bit width: `value` outside `[min, max]`
  (int, int64, int128, fixed), a bits value not below `2^bits`, a uint8,
  uint16 or uint32 outside `[0, 2^n)`, an int_relative `current` past
  2^31 - 1 or not above `previous`, all checked on the caller's value as
  passed, before anything narrows it (U8);
- a float or double that is NaN or an infinity, tested on the bits after
  the narrowing (a finite double past FLT_MAX narrows to an infinity, and
  that is what would be sent), and a compressed_float value that is not
  finite, which traps and is never clamped;
- text that holds a NUL (checked first, as on read), is not well-formed
  UTF-8, or does not fit `buffer_size - 1` (U3, U4);
- an operation that does not fit the room left in the buffer, checked once
  with the whole operation's width, align and payload included, before any
  bit moves (`write_gate(bits)`; U10);
- a write buffer that is not a multiple of 8 bytes (U1);
- `reject()` on a write or a measure;
- a bad declaration (U16):
  - bits outside [1,32] (`serialize_bits`) or [1,64] (`serialize_bits64`)
  - `min > max` on any ranged operation (int, int64, int128, fixed)
  - an int32 parameter outside int32 (U5)
  - a bad Q format: `integer_bits < 1`, `fraction_bits < 0`, or
    `integer_bits + fraction_bits` other than 8, 16, 32, 64 or 128 for the
    storage (STANDARD.md fixed)
  - compressed_float with `min >= max` or `res <= 0`, or a non-finite delta or
    value count (serialize.c's asserts); and a declaration whose top integer
    decodes non-finite (`min + delta` rounded once to float32: STANDARD.md
    compressed_float). A reader never traps on it: it refuses the decode as
    `non_finite_float`.
  - precomputed constants with `max_integer_value` outside `[1, 4294967040]`
    (`serialize_bits_required` works in the uint32 domain, so a wider value
    would pass with a masked width: the audit of 2026-10-27), `bits` other
    than `serialize_bits_required(0, max_integer_value)`, or `delta <= 0` or
    non-finite
  - an int_relative `previous` outside [0, 2^31 - 1]
  - `buffer_size < 1`, and `serialize_copy_string`'s `dest_size < 1`
  - a negative `bytes`, or `bytes` past the data's length

A measure makes every one of these checks except room and the buffer's size,
which it does not have, by the same trap, and latches nothing (U6).

`fail(reason)` on a write or a measure returns `false`, records nothing, and
never traps: it is the path every refusal takes, so a serialize function
shared by the read and write sides can call it. A nested object whose
serialize returns `false` on a write or a measure makes `serialize_object`
return `false`, and records nothing.

On a READ stream the same misuse never traps: it refuses `value_out_of_range`
before any bit moves, and a stream that already failed keeps its first
reason (U7, U16). A read that breaks the slack contract is refused at
initialization, never trapped.

**Reads forgive nothing.** Every value has exactly one encoding (STANDARD.md,
Reader Obligations), so a reader refuses every stream a conforming writer
cannot produce. The final byte's padding and any trailing bytes are checked
by `serialize_end`, which a packet reader calls after the top-level object.

**Security trumps** (STANDARD.md, Reader Obligations and Implementation Law):

- **Every refusal is made, for its stated reason.** These are the refusals
  STANDARD.md and serialize.c state:
  - a read past the end (`past_end`)
  - a decoded value outside `[min, max]`, an offset outside its span, a string
    length above `buffer_size - 1`, a compressed integer above
    `max_integer_value`, an int_relative reconstruction outside
    `[0, 2^31 - 1]` or not above `previous`, read in a width that cannot wrap
    (`value_out_of_range`)
  - nonzero align padding, including inside bytes and string, checked BEFORE
    the payload's length; and a set bit in the final byte at the end
    (`nonzero_padding`)
  - a whole byte or more after the end, checked before the padding
    (`trailing_data`)
  - a float or double whose exponent field is all ones, tested on the raw
    bits, and a compressed float whose decode is not finite
    (`non_finite_float`)
  - a string with a zero byte (`embedded_nul`), scanned over the whole payload
    BEFORE the UTF-8 check; malformed UTF-8: overlongs, surrogates D800-DFFF,
    anything above U+10FFFF, truncated sequences (`invalid_utf8`)
  - an int_relative absolute tier carrying a current in the domain, above
    `previous` and no more than 69909 above it (`non_canonical`), after the
    domain and ordering rule
- **A claimed length is checked before it is allocated.** A string read
  aligns, checks the padding, and holds the claimed length against the bytes
  that remain (`past_end`) before it allocates the payload, so a short stream
  claiming a huge length allocates nothing.
- **A refused primitive read leaves its destination unwritten.** The read
  returns its input value. A read into a caller's buffer (`serialize_bytes`)
  leaves the buffer unspecified, as STANDARD.md allows.
- **The stream is terminal after a refusal.** The first refusal sets
  `failed` and its reason through `s.fail(reason)`. Every later operation tests it before anything
  else, zero-bit ones included (a degenerate range, an aligned align,
  zero-count bytes, object, end), and returns `false` with its input value,
  consuming nothing.
- **A reader never aborts.** Hostile bytes never abort, and neither does
  caller misuse on a read: it refuses `value_out_of_range` (IMPLEMENTING.md
  U7). An abort is decided by the caller's own arguments on a write or a
  measure, never by data.
- **No read touches memory past the data's end.** The read gate refuses
  `bits_read + n > num_bits` before any load. The one load that runs ahead,
  the 64-bit window, stays inside the slack that the constructor checked
  (or that the padded constructor allocated), so no Lobster bounds error can
  fire on data.

**The uniform rules (IMPLEMENTING.md U1 to U16, standard 2.1).** Each is
proved by a unit test in test/uniform/ (or the test named), and each rule
this port changed for 2.1 has a reversed witness in tools/controls/witnesses.txt.

| rule | in this port |
|---|---|
| U1 | write buffers are a multiple of 8 bytes, else abort (TestWriteBufferMustBeWords) |
| U2 | `s.reject()` and `serialize_object` latch `rejected` on a read, terminal, first reason wins (TestU2Reject, TestU2ObjectLatchesRejected; the `reject-reason` and `object-latch-rejected` controls) |
| U3, U4 | a string with a NUL or not well-formed UTF-8 traps on a write and on a measure, and writes nothing; a Lobster string is bytes and goes on the wire as given, with no codec (TestU9WriteStringNulTraps, TestU9WriteStringBadUtf8Traps, TestU3U4MeasureFollowsTheWriter, TestU6MeasureString*Traps) |
| U5 | `serialize_int` bounds outside int32 abort on a write or a measure and refuse on a read (TestU5IntBoundsOutsideInt32AbortOnWrite, TestU7ReadMisuseRefuses) |
| U6 | a measure makes every check a write makes, except room, by the trap, and latches nothing; its `fail` and a refusing object return `false` and record nothing (TestU6Measure*Traps, TestU6MeasureRefusesNothing, TestU6MeasureFailAndObjectRecordNothing) |
| U7, U16 | read misuse and bad declarations refuse `value_out_of_range` (TestU7ReadMisuseRefuses, TestU16PrecomputedMaxIntegerValueDomain); bytes of zero count aligns and copies nothing on every stream, and a Lobster string is never nil (TestU7ZeroLengthBytesAligns); every read's destination is typed (`int` is 64 bits, `bool` takes one bit, the 128-bit carriers, a string whose length the bytes read checks), so the scalar destination width rule has nothing to check |
| U8 | an over-wide value traps on a write, checked on the caller's value (TestU9WriteBitsOverWideTraps, TestBitpackerWriteOverWideTraps) |
| U9 | one mechanism, the trap (`serialize_abort`, exit 70), in every run: values, declarations, room and `reject` on a write or a measure; never a latch; `fail` and a refusing object return `false` and record nothing (test/uniform/u9_test.lobster) |
| U10 | the whole operation's width is gated before a bit moves, and an operation that does not fit traps (TestU10WholeOperationRoom, TestU9WriteStringPayloadPastEndTraps) |
| U11 | flush is required; a write after a flush that stored a partial word traps in `pack_bits` and `pack_bytes` (TestBitpackerWriteBitsAfterFlush8Traps and its three siblings) |
| U12 | `serialize_end` on a write or a measure returns `true` (TestU12EndOnWriteAndMeasure) |
| U13 | no re-initialization |
| U14 | `serialize_refusal_name`, `"none"` for none, and a public `fail`; no reason or one outside the list records `rejected` (TestU14RefusalNamesAndFail) |
| U15 | the extra is `serialize_bits64`; `serialize_compressed_float_precomputed` and `serialize_copy_string` exist, and the copy backs off to a whole character (TestU15CopyString, TestU15CopyStringBacksOffToACharacter, TestU15CopyStringFeedsSerializeString); the public surface is below |

**The public surface (IMPLEMENTING.md U15, "Exports beyond the reference
operations").** Lobster has no private names, so every top-level name in
src/ is reachable. These, and only these, are the public surface, and the
port promises their behaviour:

- **The reference operations** in the operations table above, on all three
  streams, with `serialize_bits64` as the allowed extra, and
  `serialize_object_base`, the class an object derives from.
- **The three streams**: `serialize_write_stream`, `serialize_read_stream`,
  `serialize_read_stream_padded`, `serialize_measure_stream`, and the
  accessors the reference streams carry: `bits_processed`,
  `bytes_processed`, `bits_available`, `bits_remaining`, `align_bits`,
  `flush`, `ok`, `error`, `refusal`, `refusal_name`, `fail`, `reject`,
  `is_writing`, `is_reading`.
- **The refusal list and its name function**: `serialize_refusal` and its
  members, `serialize_refusal_name` (U14).
- **`serialize_copy_string`.**
- **The reference's public helpers**: `serialize_bits_required`,
  `serialize_bits_required64`, `serialize_bits_required128`,
  `serialize_float32_bits_are_finite`, `serialize_float64_bits_are_finite`,
  `serialize_compressed_float_params`, `string_utf8_valid` (the reference's
  `string_is_valid_utf8`), and `serialize_format_version` (STANDARD.md,
  Format version).
- **`serialize_version`**: this port's release, `"2.2.0"`; its tag is
  `v2.2.0`, and `make check-ci` refuses a release tag that differs.
- **Language necessities**, each one because Lobster lacks what the
  reference's types give C++: the 128-bit carriers `serialize_uint128` and
  `serialize_int128` with `serialize_uint128_make`, `serialize_int128_make`,
  `serialize_int128_from_int64`, `serialize_uint128_equal`,
  `serialize_int128_equal` and `serialize_int128_compare` (Lobster's int is
  64 bits); and the float32 rounding and bit casts `serialize_float32_round`,
  `serialize_float32_bits`, `serialize_float32_from_bits`,
  `serialize_float64_bits`, `serialize_float64_from_bits` (Lobster's float is
  f64 only, (c)).

Everything else is internal, with no promise of name, signature or
behaviour, and may change in any release: the number model helpers
(`serialize_ult`, `serialize_ule`, `serialize_mask`, `serialize_shr`,
`serialize_shl`, `serialize_sign_bit`, `serialize_bit_length64`), the
bitpacker primitives (`pack_bits`, `pack_bits64`, `pack_bytes`, `flush_bits`,
`unpack_bits`, `unpack_bits64`, `unpack_bytes`), the gates (`write_gate`,
`read_gate`, `measure_bits`, `serialize_read_misuse`), the trap and the stub
(`serialize_abort`, `serialize_stub`), every `serialize_check_*` helper,
`serialize_fixed_width_write`, the 128-bit arithmetic (`serialize_u128_*`,
`serialize_write_u128_bits`, `serialize_read_u128_bits`), every
`serialize_fixed_*` helper, `serialize_int32_fits`, `serialize_check_int32`,
`serialize_int32_min`, `serialize_int32_max`, `serialize_int_relative_bits`,
`serialize_int_relative_bounded_max`, the compressed_float helpers
(`serialize_compressed_float_derive`, `_validate_precomputed`,
`_precomputed_ok`, `_check_top`, `_is_finite`, `_write_precomputed`,
`_read_precomputed`, `_values_high`, the `_abort_*` functions),
`string_has_nul`, `string_payload_refusal`, `serialize_float_scratch`,
`serialize_float32_holder`, `serialize_refusal_is_reason`,
`serialize_refusal_names`, `serialize_reference_version`, and the stream
classes' fields other than `refusal` (`failed`, the cursors, the scratch
word).

## (f) THE FILE LAYOUT

| file | holds | card |
|---|---|---|
| `src/serialize.lobster` | the entry: imports every file below, ends with declarations (see below) | serialize-lobster-design (this card) |
| `src/serialize_stream.lobster` | the three stream classes and their constructors; the latch (`failed`, `ok`, `error`, `fail`); `is_writing`, `is_reading`; accounting (`bits_processed`, `bytes_processed`, `bits_available`, `bits_remaining`, `align_bits`, `flush`); the gates `write_gate`, `read_gate`, `measure_bits`; bool, uint8, uint16, uint32 and uint64 on every stream; align on every stream; the number model helpers; `serialize_abort` and `serialize_stub`; `serialize_format_version` | serialize-lobster-design (this card), IMPLEMENTED |
| `src/serialize_bitpacker.lobster` | `pack_bits`, `pack_bits64`, `flush_bits`, `pack_bytes`, `unpack_bits`, `unpack_bits64`, `unpack_bytes`; `serialize_bits` and `serialize_bits64` on every stream; `serialize_bits_required`, `serialize_bits_required64` | serialize-lobster-bitpacker |
| `src/serialize_int.lobster` | `serialize_int`, `serialize_int64` and `serialize_int_relative` on every stream | serialize-lobster-integers |
| `src/serialize_int128.lobster` | the types `serialize_uint128` and `serialize_int128` (final here); make, from_int64, equal, compare; `serialize_uint128` and `serialize_int128` on every stream | serialize-lobster-integers |
| `src/serialize_float.lobster` | `serialize_float` and `serialize_double` on every stream; the float32 and float64 routes (c) | serialize-lobster-floats |
| `src/serialize_fixed.lobster` | `serialize_fixed32`, `serialize_fixed64` and `serialize_fixed128` on every stream | serialize-lobster-floats |
| `src/serialize_compressed_float.lobster` | `serialize_compressed_float` and `serialize_compressed_float_precomputed` on every stream; `serialize_compressed_float_params` | serialize-lobster-floats |
| `src/serialize_bytes.lobster` | `serialize_bytes` and `serialize_string` on every stream | serialize-lobster-strings |
| `src/serialize_object.lobster` | `serialize_object` on every stream | serialize-lobster-strings |

Every signature in the family files is final and every body is implemented.
`serialize_stub("<name>")` remains, aborting with
`serialize: <name> not implemented`, for the smoke test. Each card put its
tests in its own `test/<name>/` (one directory per card) and any make target in
its own `make/<card>.mk`. Every function that implements a rule cites its
STANDARD.md section, and this page's section where one applies.

**How an arm is written.** A family arm takes the stream as `s:<class>`, with
a single colon. With `s::<class>`, the stream's fields come into scope, and a
parameter with a field's name (`data`, `buffer`) fails to compile. An arm does
the whole operation in this order:

1. Check for misuse (e) first: on a write or a measure it traps through
   `serialize_abort`, the declaration and the value alike (U9); on a read
   it refuses `value_out_of_range` through `s.serialize_read_misuse()`,
   which keeps a failed stream's first reason.
2. On a read, return `value, false` when `s.failed`.
3. Check the whole width once, with `s.write_gate(bits)` or
   `s.read_gate(bits)`. The write gate traps past the end (U9, U10); the
   read gate returns `false` and latches past the end.
4. Move the bits with the bitpacker primitives.
5. A read checks the decoded value, refusing through `s.fail()`, and returns
   it last.

A measure adds the width with `s.measure_bits(bits)`. The fixed-width aliases
in src/serialize_stream.lobster are the worked example.

**Dependencies.** Each family file imports `.serialize_stream`, plus the
families it names:

- int imports bitpacker.
- int128 imports bitpacker.
- fixed imports bitpacker and int128.
- compressed_float imports bitpacker and float.
- bytes imports bitpacker and int.

Every family's tests need the bitpacker at run time, so every family card
depends on serialize-lobster-bitpacker.

**Lobster quirks the layout works around** (measured with the pin):

- An `import` on the LAST line of an imported file fails to compile, with
  ``illegal start of expression: `end of include` ``. The entry therefore ends
  with declarations, `serialize_version` and `serialize_reference_version`, and
  no family file may end with an import.
- A program that imports a test file type-checks every function that file
  defines.

**The smoke test and the stub.** test/smoke's `TestStubAborts` proves the
stub mechanism, through the runner, by its exit code and message: it calls
`serialize_stub("serialize_object")` directly, which keeps the proof of the
message format.

## (g) THE RUNNER

- **Setup.** `make dist-lobster` fetches
  https://github.com/aardappel/lobster/releases/download/v2026.8/lobster_linux_release.zip.
  It REFUSES by name any archive whose sha256 is not
  `2f03fb96fdaf6935469c99e43ffb182cab0d797faec7b26eccc9a732df32ad31`, before
  anything is unpacked, then unzips into `dist/lobster-v2026.8/` (`bin/lobster`,
  with `modules/` beside it). dist/ and build/ are gitignored. This is setup:
  run it once, never from a test.
- **The pin.** `LOBSTER ?= dist/lobster-v2026.8/bin/lobster` can be overridden
  (CI fetches the same pin). `make toolchain-lobster` refuses by name a
  `LOBSTER` that does not resolve.
- **Running tests.** `make test` runs every `test/*/*_test.lobster`, and
  `make test T=<name>` runs only the files of `test/<name>/`, both through
  `tools/run_tests.sh`. The runner refuses with a named FAIL, and never a
  skip, in these cases:
  - a missing `test/<name>/` (`FAIL test/nosuch/ is missing`)
  - an empty one (`FAIL test/<name>/ is empty (no *_test.lobster)`)
  - a test file that declares no test
  - an empty `src/`
- **A test.** Each `def Test<Name>():` at the start of a line in a
  `*_test.lobster` file is one test, and runs in its own process under the
  JIT, `$LOBSTER <driver>.lobster`. The process runs in `build/run/<name>/`,
  which holds copies of `src/*.lobster`, every `.lobster` file of
  `test/<name>/` and `conformance/`. The driver is
  `import <x>_test` / `Test<Name>()` / `print "serialize-test-done"`, and a
  test file holds only declarations. A test fails by `assert`.
- **Pass and fail.** The runner prints `RUN Test<Name>`, then
  `--- PASS Test<Name>` when the process exits 0 and printed the done line,
  else `--- FAIL Test<Name>` with the output indented. A test whose `def` is
  directly preceded by `// expect-abort: <message>` passes only when the
  process exits nonzero, printed `<message>` as a whole line, and never
  reached the done line. That is how an abort (a stub, API misuse) is proved.
  The last line is `ok N test directories` or `FAIL k of N test directories`,
  with a nonzero exit on any FAIL.
- **Timed programs** run both ways with `make bench F=<file>`. The file is
  staged beside a copy of `src/` (so `import serialize` resolves) and run
  under the JIT. It is then compiled with `--cpp` and built by clang -O2
  (`CMAKE_*_FLAGS_RELEASE=-O2 -DNDEBUG`) against `build/lobster-src`, a
  checkout of aardappel/lobster at commit
  `acc66d71978ae5525be1356aa622fbaa9a57e848` (refused by name otherwise),
  through the `dev/` tree's own `LOBSTER_TOCPP` CMake build, and run. The
  generator is that checkout's `bin/lobster`, built with
  `LOBSTER_ENGINE=OFF`. The release binary's `--cpp` output carries the
  engine's builtin library, and an engine-less `compiled_lobster` refuses it
  with "code compiled with mismatching builtin function library" (measured).
  `make lobster-cpp` builds both trees once, in about two minutes on a 64-core Linux bench.
  clang's linker `lld` is found beside clang (`/usr/lib/llvm-18/bin` on Ubuntu
  24.04), as the CMake build's `-fuse-ld=lld` needs.
- **Unit tests** use no real time, no sockets, no network and no outside
  services. A test clock, where one is ever needed, is an argument starting at
  1000.0. Only `make bench` programs read `seconds_elapsed()`, and they are not
  tests.
- **Conformance.** test/conformance reads every vector of
  `conformance/<name>.txt` (staged beside the run) and checks every record
  against this library, byte for byte and refusal for refusal, each refusal for
  the reason the vector states, every stream behind eight bytes of non-zero
  slack (STANDARD.md, "What a runner checks").
- **Controls.** `make controls` (tools/controls/controls.sh) runs, for every
  `conformance-controls/<rule>.expected`, a staged copy of `src/` with that ONE
  rule deleted by the line replacement in tools/controls/table.txt, and
  requires its corpus failures to be exactly the listed vectors. It also runs
  the reversed witnesses of tools/controls/witnesses.txt (the old behaviour of
  a write-side rule planted back must turn its unit test red) and the
  harness's own control (an unsabotaged reader must fail a control).
- **Zero warnings.** tools/run_tests.sh fails any test whose program the
  compiler warned about, src/ and test code alike; `make fuzz` refuses a
  driver that compiles with warnings, and builds the C host with `-Werror`.

### The timing

This is the program behind the float32 table in (c), run with
`make bench F=<file>`:

    struct f32box:
        v:float<32>
    let n = 10000000
    let scratch = ensure_size(string_with_capacity(16), 16, 0)
    def bits_scratch(x:float) -> int:
        write_float32_le(scratch, 0, x)
        let u = read_uint32_le(scratch, 0)
        return u
    def bits_vector(x:float) -> int:
        let b = vector_to_buffer([x], 4)
        let u = read_uint32_le(b, 0)
        return u
    def fround_scratch(x:float) -> float:
        write_float32_le(scratch, 0, x)
        let f = read_float32_le(scratch, 0)
        return f
    def fround_struct(x:float) -> float:
        let b = f32box { x }
        return b.v
    // ... from_bits_scratch (write_int32_le + read_float32_le) and
    // bits64_scratch (write_float64_le + read_uint64_le) alike; each route
    // runs n times over i * 0.37 (or i), summed, timed with seconds_elapsed().
