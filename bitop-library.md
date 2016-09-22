The `bitop` library provides an extended set of functions to operator on the bits of integers. Its is also twice as fast as vanilla's library as it does not have to go through CC's conversion mechanism.

## Examples
```lua
local value = tonumber(read())
local masked = bitop.band(0xff, value)

print(bitop.tohex(masked, 2))
```

## Configuration
The `bitop` library can be enabled or disabled using the `APIs.bitop` config option.

## Documentation
The API is modelled off of [LuaJIT's `bit` library](http://bitop.luajit.org/api.html) and so there are differences to the [vanilla `bit` library](http://www.computercraft.info/wiki/Bit_(API)).
 - More than two values can be passed for `band`, `bor`, and `bxor`.
 - `lshift`, `rshift` and `arshift` instead of `blshift`, `blogic_rshift` and `brshift` (like the `bit32` API).
 - Added `tobit`, `tohex`, `rol`, `ror` and `bswap`