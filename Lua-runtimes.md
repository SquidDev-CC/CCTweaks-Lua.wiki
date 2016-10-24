Vanilla ComputerCraft uses a Lua implementation written in Java known as LuaJ. This page describes alternative Lua implementations and extensions to the current one which can be used.

**Warning:** These runtimes are pretty stable but if you encounter an issue with CCTweaks or ComputerCraft, please test with the default Lua implementation before reporting.

# Cobalt
[Cobalt](https://github.com/SquidDev/Cobalt) is a fork of LuaJ with several features added and many fixed bugs.

## Configuration
Cobalt can be enabled with `Computer.cobalt`. The custom timeout handler can be enabled with `Cobalt.timeoutError`.

## Features

#### Each computer is perfectly sandboxed from the others
LuaJ has a bug where the string metatable is shared across computers. ComputerCraft removes the possibility of this bug being exploited but Cobalt fixes it at the root. This also means the `debug` library is perfectly safe to use as it cannot touch other computers.

#### Improved comparability with vanilla Lua
Cobalt passes many more of Lua's tests than conventional LuaJ meaning many programs can be run without modification under Cobalt.

#### Improved error messages
Calling `pront()` under Cobalt will include information about the context like vanilla Lua. In this case you would get `attempt to call global 'pront' (a nil value)`.

#### (Optional) Improved timeout errors
ComputerCraft terminates code if it has been running for too long without yielding. However when you are stuck in an infinite loop which doesn't touch ComputerCraft code (such as `while true do end`) this error is not processed and so the computer shuts down. 

Cobalt adds an option (`Computer.timeoutError`) to terminate directly after the time has elapsed. This timeout will also occur within some library code (such as long pattern matches).

# LuaJC
[LuaJC](https://github.com/SquidDev/luaj.luajc) is an extension to LuaJ and Cobalt which compiles Lua code to Java bytecode. This provides performance gains of up to 2x faster.

## Configuration
LuaJC can be enabled with the `Computer.LuaJC.enabled` flag. Bytecode verification can be enabled using `Computer.LuaJC.verify`. Do not enable this unless reporting bugs as there is a major performance hit when compiling.

## Reporting bugs and a warning
Compiling Lua to Java is a complicated task there may be programs which do not run correctly or crash. Whilst I believe all the bugs have been fixed, if you do find a bug please report it to the [LuaJC repo](https://github.com/SquidDev/luaj.luajc).

Before doing so please enable `Computer.luaJCVerify` and rerun the problematic script. Please include the versions of CCTweaks/CCTweaks-Lua being used, whether Cobalt is enabled, the script and your log files.

# Rembulan
[Rembulan](https://github.com/mjanicek/rembulan) is an implementation of Lua 5.3 for the JVM. Lua 5.3 allows you to use the latest features of Lua such as binary operators, `_ENV` and `goto` (please don't). However, some programs will be incompatible as Lua 5.2 and above have removed the `getfenv` and `setfenv` functions.