# serialize.lobster

A simple bitpacking serializer for [Lobster](https://github.com/aardappel/lobster), wire compatible with the C++ [serialize](https://github.com/mas-bandwidth/serialize) library and [serialize.c](https://github.com/mas-bandwidth/serialize.c): the same values produce the same bytes.

If you would rather not write serialize functions by hand, [Schema](https://github.com/mas-bandwidth/schema) generates them for Lobster and many other languages from one definition of your data. The packet code it generates for Lobster uses this library as its runtime: Schema carries a pinned copy and writes it out beside the generated modules.

The wire format is serialize's STANDARD.md, format version 2.1 (serialize v2.3.0): the wire carries only integers and bytes, and every value has exactly one encoding. Floats and doubles are finite only, text is UTF-8 only (wstring is gone), and every refusal names its reason (`s.refusal_name()`, from STANDARD.md's closed list). A caller refuses a value it decoded with `s.reject()`, or by returning `false` from an object's `serialize`, and the stream reports `rejected`. A read never aborts: caller misuse on a read refuses `value_out_of_range`. Write and measure misuse (a value outside its range or width, a non-finite float, text that is not well-formed UTF-8 or holds a NUL or is too long, a bad declaration, a write that does not fit the buffer, `reject()` on a writer) traps in every run: `serialize_abort` prints the rule and exits 70, and nothing is latched (IMPLEMENTING.md U9). Names not listed in DESIGN.md, "The public surface", are internal (U15). A packet reader calls `s.serialize_end()` after the packet's top-level object, which refuses trailing bytes and set padding:

Release v2.2.0 is the first with format 2.1, which changed `int_relative` alone: a 2.1 endpoint and a 2.0 endpoint (v2.1.x and earlier) misread each other's `int_relative` fields, so both ends of a protocol that uses it upgrade together.

A message serialized through a top-level `serialize` function must be declared as a `class`, not a `struct`: a Lobster `struct` is passed by value, so the function writes to a copy and the caller never sees the decoded values. The exported `serialize_version` is this port's release, `"2.2.0"`; [CHANGELOG.md](CHANGELOG.md) lists each release's behaviour.

```lobster
import serialize

class message : serialize_object_base
    health:int = 0
    alive:bool = false

def serialize(m::message, s) -> bool:
    m.health = s.serialize_int(m.health, 0, 100)
    m.alive = s.serialize_bool(m.alive)
    return s.ok()

def read_packet(data:string) -> message?:
    let s = serialize_read_stream_padded(data)
    let m = message {}
    s.serialize_object(m)
    s.serialize_end()
    if not s.ok():
        print "refused: " + s.refusal_name()
        return nil
    return m
```

The conformance runner passes every vector of the format 2.1 corpus, each refusal for its stated reason, and `make controls` proves each refusal rule is load-bearing: a copy of the library with that one rule deleted fails exactly the vectors the reference lists for it. The pinned compiler is Lobster v2026.8 (commit acc66d71978a).

BSD 3-Clause license.
