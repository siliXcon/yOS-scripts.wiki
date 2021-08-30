# yOS command documentation

Documentation for all the commands under the yOS operating system. Commands are divided into two groups. [Functional commands](#functional-commands) and [Code flow operators](#code-flow-operators). The first group includes all the commands except those that are somehow used to guide the code flow in a script, for example. These commands are in the second group.

## Notes about the documentation

- All arguments in `<>` brackets are mandatory and all arguments in `[]` brackets are optional.
- **rule of thumb:** If you are having issues with running some of the commands, make sure all options ALWAYS come before the arguments: ~~`ls foo -l`~~ => `ls -l foo`.

## Functional commands

### `help [command]`

Prints help text for the given `[command]`. If no `[command]` argument is given, it writes down help texts for all available commands in the active directory plus all help texts for commands in directory `/commands`. Each help text is ended by a new line.

Keep in mind that help texts are usually short because of the memory restrictions in the controller, if you want to learn more about a command preferably use this wiki page.

#### Return value

When called without an argument, returns the count of all printed out commands. If called with an argument (name of the command), will return `0` if the command is found and printed out and `1` if no command with the given name is found.

#### Example

```
AM-felix#>help version
-> version: print meta/version
AM-felix#>
```

---

### `reboot`

Reboot the system. This command has no arguments.

---

### `echo [arg1] [arg2] [arg3] ...`

Prints its arguments to the standard output, separated by space. Could be used in combination with **variable evaluation** and/or [**escape sequences**](https://en.wikipedia.org/wiki/Escape_sequences_in_C#Table_of_escape_sequences)(but as decimal numbers).

#### Examples

|          command             |                          output                          |
|:----------------------------:|:--------------------------------------------------------:|
| `echo $permanents/time`      | prints number of secondns since start to standard output |
| `echo run: $permanents/time` | same as first command, with *run:*  prepended. Example output: `run: 11290` |
| `echo \12`                   | clears terminal window                                   |
| `echo \27`                   | escape - closes terminal window                          |

---

### `delay <n>`

Pauses shell from parsing for `[n]` milliseconds. Argument `[n]` has to be a positive integer.

#### Return value

If called correctly returns `0`. Otherwise (for example no argument provided) returns `-1`.

#### Example

```
AM-felix#>delay 5000
<paused for 5 seconds>
AM-felix#>
```

---

### `logout`

Ends current session and ends shell. After that, auth key for a new administrator login is displayed followed by a usual login prompt. This command has no arguments.

#### Return value

Returns `0` if executed correctly.

---

### `whoami`

Prints 8-bit number in hexadecimal format. Write and read access rights of the currently logged user are reflected in this number. Bits 7 and 6 (counting from right to left) represent write rights, bits 5 and 4 represent read rights, and bits 3 to 0 are reserved for future use.

#### Return value

Returns the same number as it prints.

#### Example

```
AM-felix#>whoami
f1
```

Output `f1` in binary is `1111 0001`, so the first two bits (here first two 1s) represent write rights, the third and fourth bit (here also 1s) represents read rights, and the rest is unimportant as of now.

---

### `ls [-l] [-r] [-f<string>] [directory]`

Mimics the usual UNIX `ls` command. Lists items in `[directory]`. If no `[directory]` argument is given, lists active directory. Beware that in our filesystem, we don't use directories `.` and `..` as you'd expect in a UNIX system, so you can't include them in `[directory]`.

#### Options

- `-l` – list directory in long format (similar to UNIX `ls -l`)
- `-r` – will go through the directory recursively.
- `-f<string>` – only list state variables containing `<string>` in their name.

#### Return value

Returns the count of printed items or `-1` if given argument (directory) not found.

#### Examples

|            command           |                output                |
|:----------------------------:|:------------------------------------:|
| `ls`             | lists items in active directory in standard format |
| `ls -l misc`     | lists items in subdirectory `misc` in long format |
| `ls -ffoo`       | lists all items containing `foo` in their name in active directory |
| `ls -lrfbar dir` | goes through directory `dir` recursively and lists all items containing `bar` in their names in long format |

---

### `cd [directory]`

Changes active directory to the given argument `[directory]`. If no argument is given, change the active directory to the root directory. Command `cd ..` changes active directory to the current parent directory - goes up one level.

#### Example

```
AM-felix#>cd commands
AM-felix#/commands>cd ..
AM-felix#>cd permanents/total
AM-felix#/permanents/total>cd
AM-felix#>
```

---

### `dump [-h] <data item>`

Prints the given `<data item>` to standard output. Option `-h` writes the output in
hexadecimal format, bytes are delimited by space. Without this argument, the output is written as a string of ASCII characters, each character for one byte.

It goes from the first byte to the last byte, in a matter of a number
it means it goes from LSB to MSB – LSB will be the first written byte.

#### Return value

Returns the count of successfully dumped items.

#### Example

```
AM-felix#>dump permanents/totaltime
#~
AM-felix#>dump -h permanents/totaltime
2f 7e 00 00
AM-felix#>
```

---

### `version [-n] [-h] [-s] [-a] [-d]`

Prints version of the device – string consisting of *basename*, *HWID*, *SWID*, and *address* of the device. *Basename* and *HWID* are delimited by colon and space, other identifiers are delimited by comma and space. Only some parts can be printed, this is chosen by options. If multiple options are used, each part is printed on a new line.

#### Options:

- `-n` prints only the *basename*
- `-h` prints only the *HWID*
- `-s` prints only the *SWID*
- `-a` prints only the *address* of the device
- `-d` prints only the *type* of the device, in format `<class-signature>:<class-string>`.

#### Return value

If option `-a` is specified, returns the printed address. If option `-d` is specified, returns the class signature (in the printed string it's the part before the colon). Otherwise returns `0`.

#### Example

```
AM-felix#>version
AM-felix: esc3-am1f_06dxh0810-A10, VECTOR_2_generic Jun 21 2021, addr: 0
class 10: AM, build target: esc3-am1_default
AM-felix#>version -nha
AM-felix
esc3-am1f_06dxh0810-A10
0
AM-felix#>
```

---

### `uid`

Prints unique identifiers of the device – *UUID*, *SN*.

#### Return value

Returns the least significant part of *UUID*, see example

#### Example

```
AM-felix#>uid
UUID: 203932385642571100210034, S/N: 928VBW112134
AM-felix#>echo $vars/retval
2162740  // returned number in hexadecimal is 210034, which corresponds to the leftmost part of UUID
```

---

### `clock [-t<time>] [-d<date>]`

If called without the options, it prints the current time in the device. If called with either option (or both), you can set the current time and date. **This command will only work if RTC is available on the device.**

#### Options:

- `-t<input-time>` – set the time (hours, minutes, seconds).
- `-d<date>` – set the date similarly.

---

### `msgconf [-y] [interface] [cfg0] [cfg1] [cfg2] [cfg3]`

Prints or sets configuration of communication interfaces.

#### Printing the configurations

Command `msgconf [interface]` prints configuration of the given interface. Command `msgconf` prints all the interfaces and their configurations in a shorter format.

#### Setting the configurations

Command `msgconf [interface] [cfg0] [cfg1] [cfg2] [cfg3]` sets `[interface]` to
given configurations `[cfg0]`, `[cfg1]`, `[cfg2]` and `[cfg3]`. If the `[cfg1]` – `[cfg3]` values are not entered, zeroes are configured (as defaults). If only `[cfg0]` is given, it is taken as a single 32-bit number. The special values for this numbers are: `0` – disable the current interface and `?1` – set the given interface to release-specific default configuration.

- `[interface]` is a 4-bit number that identifies the communication interface. Numbers assignment is listed in the [table below](#interface-ids).

- `[cfg0]`, `[cfg1]`, `[cfg2]` and `[cfg3]` are four 8-bit numbers in range 0 – 255 that specifies setting of the communication interface. If these four numbers would be merged into one 32-bit number, `[cfg0]` would be the LSB, and `[cfg3]` would be the MSB.
- Option `-y` will auto-confirm the changes (otherwise a `(y/n) ?` prompt will appear).

#### Interface IDs

| `[interface]` number |         Interface         |
|:--------------------:|:--------------------------|
|           0          | SWD (disabled by default) |
|           1          | UART COM                  |
|           2          | UART EXT                  |
|           3          | CAN                       |
|           7          | USB                       |
|           8          | 2G4 NRF 24                |
|           9          | reserved *(bluetooth)*    |
|          10          | reserverd *(WiFi)*        |

#### CAN Interface

Description of how to read and set configuration for the **CAN Interface** (`[interface]` number 3).

- `[cfg0]` – indirectly sets the speed of the interface. It is a prescaler of the maximum CAN speed - 2 Mbps. Possible values and their meaning is in the table below.

| `[cfg0]` value |                      Speed                      |
|:--------------:|:-----------------------------------------------:|
|        1       | 2 Mbit/s                                        |
|        2       | **1 Mbit/s – default setting in most releases** |
|        4       | 500 kbit/s                                      |
|        5       | 400 kbit/s                                      |
|        8       | 250 kbit/s                                      |
|       10       | 200 kbit/s                                      |
|       16       | 125 kbit/s                                      |
|       20       | 100 kbit/s                                      |

- `[cfg1]` – configures the CAN timing. The value `0` is default and other values are reserved for further definition.
- `[cfg2]` – configures the `(n)` bits used for the transmitter address in the CAN ID for unicast and multicast messages. If this value is set to `0`, a default value of `n = 3` is used. Other values are reserved for further definition.
- `[cfg3]` – reserved for further definition.

#### UART Interface

- `[cfg0]` – sets baud rate of selected UART interface in the following way:

| `[cfg0]` value |  Baud rate |
|:--------------:|:----------:|
|        8       | 1200 bps   |
|        9       | 2400 bps   |
|       10       | 4800 bps   |
|       11       | 9600 bps   |
|       12       | 19200 bps  |
|       13       | 38400 bps  |
|       14       | 57600 bps  |
|       15       | 115200 bps |
|       16       | 230400 bps |
|       17       | 460800 bps |
|       18       | 921600 bps |

- `[cfg1]`, `[cfg2]` and `[cfg3]` – configure the UART mode and timings. The default values are `0` which denotes the `8` bits, no parity, and `1` stop bit. Other values are reserved for further definition.

#### Return value

When called with arguments, returns the current or set value of that interface. When called without arguments returns `0`.

#### Examples

| Command | Description |
|:-------:|:-----------:|
| `msgconf 3 8 0 4 6`  | sets speed od first CAN interface to `250` kbit/s with default timing, uses `4` bits for transmitter address in CAN 2.0a and `6` bits for transmitter address in CAN 2.0b |
| `msgconf 3 -1`       | sets the first CAN interface to release-specific default configuration |
| `msgconf 3 0`        | disables the first CAN interface |
| `msgconf 3 4`        | sets the speed of the first CAN interface to `500` kbit/s (other configuration remains default) |
| `msgconf 1 15 0 0 0` | sets UART COM to baud rate `115200` bps, `8` bits, no parity, and `1` stop bit (`115200` kbps is the default setting in most releases). Zeroes at the end could be omitted, command `msgconf 1 15` has the same effect |

---

### `msginit <interface> <cfg0> [cfg1] [cfg2] [cfg3] [-y]`

Works similarly to `msgconf` (for more info look above), but only for setting the configuration. The only difference is that `msginit` **DOES NOT** save the changes to flash memory. Meaning that the changes you make with `msginit` will be lost after reboot.

---

### `msghost [-e/-d] <dest> <interface>`

Changes the host address to `<dest>` and specifies over what interface will the communication take place. In other words, redirects the communication with the host (for example SWTools) to the specified address over the specified interface.

- `<dest>` – address of the target device. It is a number in range `0 – 255`.
- `<interface>` – number of the used interface. For more info on which number represents which interface, look at the [Interface IDs](#interface-ids) table.

With options `-e` (short for enable) / `-d` (short for disable), you can disable/enable the stream output from the controller to the host. The controller will save the unsent data to a buffer (buffer has limited storage), and send it after the stream output is enabled again (with `-e`). When not specified the option stays as is.

#### Return value

Returns `0` if and only if the command was successfully executed.

---

### `term <dest> <interface> [data]`

Starts remote terminal session over desired `<interface>` to given `<dest>`. Could be ended by writing `quit` in the remote terminal. `[data]` should be a command that we wish to run in the remote terminal. If present, only the given command is run and the remote terminal ends right after that. If `[data]` is not given, the remote terminal will stay open.

- `<dest>` – address of the target device. It is a number in range `0 – 255`.
- `<interface>` – number of the used interface. For more info on which number represents which interface, look at the [Interface IDs](#interface-ids) table.
- `[data]` – command we wish to run on the device we are connecting to. Can be multiple words (meaning spaces allowed).

#### Return value

Returns `0` if and only if the command was successfully executed.

#### Examples

```
AM-felix#>term 0 3 run 0 0
```

Will connect to a device at address `0` over CAN interface (more info in the [interface table](#interface-ids)), then runs command `run 0 0` and disconnect.

```
AM-felix#>term 0 3
```

Same as the upper example, but won't run any commands and will stay connected.

---

### `send -i<interface> [-n<mode>] -a<address> -f<flags> -s<SID> <data/variable>`

Send a message to the given address via the desired interface. The message can be just bytes represented by numbers in range `0 – 255` or a name of a variable, in that case, the whole variable is sent.

- `-i<interface>` – number of the interface that will be used to send the message. For number assignment to the desired interface refer to [Interface IDs](#interface-ids) table.
- `-n<mode>` – sets interface, but you are able to set multiple interfaces at once. For more information look [below](#difference-between--i-and--n).
- `-a<address>` – address of the receiver. It has to be a number in range `0 – 255`. Address `255` is used for broadcast messages.
- `-f<flags>` – flags for the message. It has to be a number in range `0 – 255`.
- `-s<SID>` – SID of the target service.
- `<data/variable>`
  - `data` – bytes of the message to be sent. You can send more than one byte. Bytes are separated by space. Each byte is represented by a number in range `0 – 255`.
  - `variable` – name of the variable we want to send.

#### Difference between `-i` and `-n`

You can declare which interface you want to use with both `-i` and `-n`, beware that the latter choice will overwrite the previous. For example, if you choose 3 interfaces with `-n` and then choose another interface *x* with `-i`, *x* will be the only selected interface.

As you know from the [Interface IDs](#interface-ids) table, each interface has its own number. In reality, these numbers represent bit-positions. For example, CAN has interface number `3`, which means that if bit number `3` is `1` then CAN interface will be selected.

When using the `-i`, you are selecting one interface number, and what internally happens is that we create a number that has `1` (in binary terms) in that specified bit. For example, if you declare `-i3`, the created number will be `1000` in binary (`1` left-bitshifted `3` times).

On the other hand, if you use the `-n` options, we let you create the final number and give it to us. For example, you can pass `-n10`. The given number is `10`, converted to binary `1010`, which means you selected two interfaces, interface numbers `3` and `1`.

#### Return value

Returns `0` if and only if the command was successfully executed.

#### Examples

```
AM-felix#>send -s2 -a7 -i3 15 15 84
```

Sends `3` bytes (values `15`, `15` and `84`) to a device o address `7` via interface number `3` and sid `2`.

```
AM-felix#>send -s2 -a7 -i3 vars/ticks
```

Sends variable `ticks` in directory `vars` over the same route.

---

### `receive -i<interface> [-n<mode>] -a<address> -f<flags> -s<sid> -t<sid2> [variable]`

Starts service that is waiting for messages incoming from a given address through a given interface. It can receive data (bytes) or variables. When receiving data (by not specifying `[variable]` argument) and a message comes, it is printed to the standard output (redirected usually to terminal). If `[variable]` is given and a message comes, the command will load `[variable]` with the received data.

Running service could be stopped by running the command `receive` without parameters.

- `-i<interface>` is a number of the interface that will be used to receive the message. For number assignment to the desired interface refer to [Interface IDs](#interface-ids) table.
- `-n<mode>` sets interface, but you are able to set multiple interfaces at once. For more information look at [Difference between `-i` and `-n`](#difference-between--i-and--n).
- `-a<address>` is the address of the sender. It is a number in range `0 – 255`.
- `-f<flags>` sets flags for receiving messages. It is a number in range `0 – 255`.
- `-s<sid>` sets `sid` and `sid2` of service that is listening to messages. It should not collide with existing SIDs. If you want `-t` to have any effect, use it after `-s`.
- `-t<sid2>` sets `sid2`.
- `[variable]` if we wish to receive a variable, `[variable]` should be the name of the variable in our controller we want to fill with the received data. The specified variable has to be a settable entry.

The syntax is similar to [send](#send--iinterface--nmode--aaddress--fflags--ssid-datavariable); we don't pass any arguments when receiving data.

#### Return value

Returns the number of received messages.

---

### `protoconf [-y] [interface] [conf]`

Command for viewing and changing service protocols for interfaces.

- `-y` option, if present no confirmation prompt is displayed.
- `[interface]` interface number according to [Interface IDs](#interface-ids) table.
- `[conf]` a number representing what services to enable and what to disable. A negative value means default configuration, otherwise, each bit in the number represents one service protocol, `1` for enable and `0` for disable. Look at the [table below](#protocols-number-assignment) to see the bit assignment.

The command can be run with `0` arguments, `1` argument, and `2` arguments. When run without arguments, lists all interfaces along with their configurations. If run with only one argument, prints configuration for given `[interface]` or if the argument is `-1` then sets all interfaces to the default configuration. If run with all arguments enables and disables service protocols for a given interface.

#### Protocols number assignment

| Bit position |                                   Service protocol                                   |
|:-------------|:-------------------------------------------------------------------------------------|
| 0            | **PWR** (power) – controls device power state.                                           |
| 1            | **FWR** (forward) – forwards messages from one interface to another.                     |
| 3            | **ID** (identification) – transfers device metadata (*HWID*, *SWID*, *UUID* ...).        |
| 4            | **FS** (filesystem) – filesystem transfer, used by *emGUI*.                              |
| 5            | **RPC** (remote procedure call) – executing commands in the controller, used by *emGUI*. |
| 6            | **STREAM** – default standard input/output streaming, used by *Terminal emulator*.       |

#### Return value

When called with arguments, returns the current/set value of the given service protocol.

#### Examples

```
AM-felix#>protoconf
<outputs 15 lines>
```

Prints configuration for each interface.

```
AM-felix#>protoconf -1
reset all protos to default (-1)
(y/n) ?
y
AM-felix#>
```

Sets all interfaces to default configurations.

```
AM-felix#>protoconf 3 0b11110111
configuring proto 3 as 247 (247)
(y/n) ?
y
AM-felix#>
```

Enables all service protocols except for *ID* service for interface-number `3` (CAN).

---

### `setaddr [-y] <new address>`

Sets address of the device to value of argument `<new address>`. An address is a number in range `0 – 255` and is used in any type of communication with the device. The default address of each device is `0`. If the address is changed, **change takes place after device restart**. Address change is immediately written to the flash memory, there is no need to save this change manually.

The range `0 – 255` is the maximum range, which can be further reduced by the used communication protocol. For example, CAN bus has only 3 bits reserved for address by default (more info in [msgconf](#msgconf-interface-cfg0-cfg1-cfg2-cfg3--y)). This results in an address range `0 – 7`. Setting device address beyond these limits will make the device not reachable via the communication interface.

After the device restarts, terminal (or other communication channel from which was the address changed) has to be reconfigured to communicate with the new address.

With `-y` option present, no confirmation prompt is displayed.

#### Return value

Returns `0` if and only if the command was successfully executed.

---

### `log [data]`

Can be called with or without arguments. When called without arguments, prints out the whole log. If `[data]` is present, `[data]` is logged to the device's internal flash memory. `[data]` can be multiple words (strings separated by whitespace).

If the log file is full, the oldest data will be overwritten.

#### Return value

Returns `0` if and only if the command was successfully executed.

---

### `proclog [r/p/s]`

Record or playback previously recorded plot activity.

- `proclog r` starts recording data redirected to it with `plot -l ...` continuously.
- `proclog p` playback the recorded data. You can view the data in scope. Playback will stop automatically when the data is fully transmitted.
- `proclog s` stops the recording or playback.

#### Return value

Returns proclog's status number. `1` is recording or occupied, `0` is ready/idle and so on... #TODO

---

### `vr [-r] [-f<string>] [path1] [path2] ... [pathN]`

Tool for printing *dynamic variables*. When run without any arguments prints all *dynamic variables* in directory `vars/`.

- `-r` – will go through the directory recursively.
- `-f<string>` – will only list variables that contain `<string>` in their names.
- `[path1] – [pathN]` – Can be a path to a directory, in that case, lists all *dynamic variables* in that directory, or can be a path to a *dynamic variable*, then lists just the one variable. Can be either path from `vars` or a relative path from the active directory. You can say it has a default value `vars`, meaning it will list directory `/vars` if no argument `[path]` is given.

#### Return value

Returns number of printed values. Return `-1` if no variable with the given name was found and `-2` if there exists an entry with the given name but it is not a dynamic variable.

---

### `var <name1> [name2] [name3] ... [nameN] [type]`

Create *dynamic variable* (or more variables) with name `<name1>` (`[name2]`, `[name3]` ... ) in directory `/vars`. Variable (variables) exists until yOS device is restarted. Created variable type is defined by the last parameter of command – `[type]` parameter. Supported variable types are:

#### Types

| type id |                           description                          |
|:-------:|:--------------------------------------------------------------:|
| int8    | signed, 8-bit integer, range `-128 – 127`                      |
| uint8   | unsigned, 8-bit integer, range `0 – 255`                       |
| int16   | signed, 16-bit integer, range `?32,768 – 32,767`               |
| uint16  | unsigned, 16-bit integer, range `0 – 65,536`                   |
| int32   | signed, 32-bit integer, range `?2,147,483,648 – 2,147,483,647` |
| uint32  | unsigned, 8-bit integer, range `0 – 4,294,967,296`             |
| float   | 32-bit number with floating decimal point                      |

*Note:* Allowed types are also `int64`, `uint64`, `double`, and `string`, but beware that these types are not fully supported yet and are mostly useless.

#### Return value

Returns `0` if and only if the command was successfully executed.

#### Arrays

With `var` you can also create arrays. To create an array of length `N` substitute any `[name]` with `[name-of-array].N`. So the final command can look something like this:

```
var myarray.10 int32
```

This creates an array of `10` `int32`s. To access elements in the array write `name-of-array.i` where `i` is the wanted index. Some examples of working with arrays:

```
AM-felix#>var myarray.10 int32
AM-felix#>set myarray.0 130
AM-felix#>set myarray.3 260
AM-felix#>echo $vars/myarray
130,0,0,260,0,0,0,0,0,0
AM-felix#>echo $vars/myarray.3
260
AM-felix#>
```

---

### `set <var1> [var2] [var3] ... [varN] <expression>`

Sets the variable to value specified by an expression. Overflows can happen! Also, remember that **no whitespace in `<expression>`** is allowed!

The expression is C-style string format which can contain braces, operators, variables, and constants. The expression is evaluated in a floating-point scalar and considered valid when the result is nonzero. If the bitwise operators are used in the expression, it is evaluated in a 32-bit fixed-point scalar. The operators can be: `*`, `:` (for division) , `+`, `-`, `>`, `<`, `>=`, `<=`, `==`, `!=`, `&&`, `||`, `&`, `|`, `^`. If the output should be a boolean value, we convert `1` for `true` and `0` for `false`. The expression is evaluated from the left to the right and operators are **not prioritized**. If a priority is required, the user must specify that with braces. `3+5*4` needs to be entered as `3+(5*4)`.

When setting an array of variables, values are delimited by `,` (comma) without any whitespaces. Following command starts to set values of variables in the array from the first position – position `0` (indexing starts from `0`):

```
set [name of array] value0,value1,value2...
```

Not all values have to be assigned, setting the first `3` values of an array with length `10` is ok, the remaining values will be untouched.

#### Return value

Negative values are for errors, if a positive value is returned then it represents the count of successfully set variables.

Some error code mappings, other codes can be expression parsing errors or others:

| retval |            meaning           |
|:------:|:----------------------------:|
| `-100` | no enough arguments          |
| `-101` | settable variable not found  |
| `-102` | write restricted             |
| `-105` | desired value too low        |
| `-106` | desired value too high       |
| `-107` | desired value is not allowed |

#### Examples

| command | description |
|:-------:|:------------|
| `set f (q/180)*3.141592654` | Converts value `q` from degrees to radians and saves it to `f`. |
| `set i i*i`                 | Squares `i` and saves it to `i`. |
| `set ret i>17`              | If `i` is greater than `17`, ret will be `1`. Otherwise `ret` will be `0`. |
| `set myarray 1,2,3`         | Sets first 3 values of `myarray` to `1`, `2` and `3`, assuming `myarray` is an array. |

---

### `format [-b<base>] [-p<precision>]`

Set default input/output format for the numbers in the *Term* tool. Different output formats can be selected by following options:

- `-b<base>` – set the base for input/output format of integer numbers. `-b8` for octal format, `-b16` for hexadecimal, and so on.
- `-p<precision>` – set the precision for float numbers. Positive values select the number of rounding digits. Negative values select the scientific notation, where the value selects the count of valid digits. `0` select default settings.

#### Return value

A negative value meaning an error occurred. `0` means successful execution.

---

### `pr [-r] [-f<string>] [-d] [path1] [path2] ... [pathN]`

Tool for printing *parameters*. When run without any arguments prints all *parameters* in the current directory.

- `-r` – will go through the directory recursively.
- `-f<string>` – will only list variables that contain `<string>` in their names.
- `-d` – won't print out parameters that have default values.
- `[path1] – [pathN]` – Can be a path to a directory, in that case, lists all *parameters* in that directory, or can be a path to a *parameter*, in that case, lists just the one parameter. Can be an absolute path (starting with `/`) or a relative path (without `/` at the beginning). If no `[path]` is given, lists all parameters from the current directory.

#### Return value

|        retval        |             meaning             |
|:--------------------:|:-------------------------------:|
| `-2`                 | given argument is not a param   |
| `-1`                 | given argument not found        |
| *any positive value* | number of printed parameters    |

#### Example

```
AM-felix#>pr # list all parameters
List of available params:
-> sampling_time uint8 : 100 (100), Interval for sending msg from driver API
-> mode_forward uint8 : 2 (2), Driver mode when cmd is positive
-> mode_reverse uint8 : 8 (8), Driver mode when cmd is negative

Total 3 entries
AM-felix#>pr -fmode # list only parameters containing "mode" in their name
List of available params:
-> mode_forward uint8 : 2 (2), Driver mode when cmd is positive
-> mode_reverse uint8 : 8 (8), Driver mode when cmd is negative

Total 2 entries
AM-felix#>pr -d # list only non-default parameters
List of available params:

Total 0 entries # all my parameters are default
```

---

### `restore [-y] [-r] [-f<string>] [-m] [-M] [-s] [-p<n>] [path1] [path2] ... [pathN]`

Restores the given parameters or directories to preset values. If run without arguments, it restores all parametric variables in the active directory recursively.

#### Options:

- `-y` – no confirmation prompt is displayed.
- `-r` – won't list parameters recursively.
- `-f<string>` – only list parameters containing `<string>` in their name.

#### Preset options:

- `-m` – will set parameters to the `min` preset.
- `-M` – will set parameters to the `max` preset.
- `-s` – will set parameters to the `step` preset.
- `-p<n>` – usable only if the given parameter has more presets than `default`, `min`, `max` and `step`. `-p1` will use the first extra preset, `-p2` the second and so on.

Arguments `[path1] [path2]... [pathN]` correspond to the directories and parameters we want to restore. If no argument is given the command goes through the active directory recursively.

#### Return value

|        retval        |            meaning            |
|:--------------------:|:-----------------------------:|
| `-1`                 | given parameter not found     |
| `0`                  | no parameters restored        |
| *any positive value* | number of parameters restored |

#### Example

```
AM-felix#>restore         # restore all params to default values, recursively
restore params to 0 (y/n)? : y
93 entries done.
AM-felix#>restore -ry     # restore params only in the active directory, and auto-confirm
3 entries done.
AM-felix#>restore -My     # restore all params to max value, where possible
40 entries done.
```

---

### `save  [-d] [-b] [-e] [-y] [parameter]`

Save parameters to backup or user storage. If `[parameter]` is not given will save all the parameters. When you specify `[parameter]`, the only option that will be significant is `-y` and you will always save into your userstorage.

#### Options:

- `-b` – if specified will save to `backup` instead of `main` storage.
- `-d` – will print hash size and hash as if it was saving the data to storage, but won't save anything. stands for *dummy*.
- `-e` – erase userstorage.
- `-y` – no confirmation prompt is displayed.

#### Return value

Negative values stand for errors while saving. When saving given parameters as arguments to userstorage, return value should be `0`. When saving everything (no arguments) returns the hash of the saved files.

#### Examples

```
AM-felix#>set mode_forward 3
AM-felix#>save
save params to main (y/n)? : y
309 bytes, #05f3 hash
AM-felix#>
```

Set `mode_forward` to `3` and save it to the main flash memory. If no `save` was run after the assignment, after reboot the change would be lost.

```
AM-felix#>pr mode_forward         # check the current parameter value
-> mode_forward uint8 : 3 (2), Driver mode when cmd is positive

Total 1 entries
AM-felix#>set mode_forward 5      # set mode_forward to a different value
AM-felix#>save -y mode_forward    # save the parameter to userstorage
saving 1 bytes
AM-felix#>reboot # reboot the device
...
AM-felix#>pr mode_forward         # check the parameter value after reboot
-> mode_forward uint8 : 3 (2), Driver mode when cmd is positive
                                  # i didn't save the value so the previous value got loaded after reboot
Total 1 entries
AM-felix#>load -y mode_forward    # load parameter from userstorage
AM-felix#>pr mode_forward
-> mode_forward uint8 : 5 (2), Driver mode when cmd is positive

Total 1 entries
```

Example using userstorage and the optional argument with `save` and `load`.

---

### `load [-b] [-d] [-y]`

Loads parameters saved in the flash memory. It restores recursively all parametric variables all directories and all subdirectories.

#### Options:

- `-b` – load values from `backup` instead from `main` storage.
- `-d` – will print hash size and hash as if it was loading the data from storage, but won't load anything. stands for *dummy*.
- `-y` – no confirmation prompt is displayed.

#### Return value

Negative values for errors, `0` when aborted at prompt and positive values for a number of bytes restored.

#### Examples

```
AM-felix#>set mode_reverse 40    # mistakenly set mode_reverse to 40
...
AM-felix#>load -y                # restore mode_reverse to its saved value
309 bytes, #5725 hash
AM-felix#>pr mode_reverse
-> mode_reverse uint8 : 8 (8), Driver mode when cmd is negative
                                 # mode_reverse is now back 8
Total 1 entries
AM-felix#>
```

---

### `st [-r] [-f<string>] [-p<period>] [path/state variable] ...`

Prints the given *state variable* or all *state variables* in a given directory. If no argument is given, the command prints all state variables in the active directory. The command can take multiple arguments.

- `-r` – will go through the directory recursively.
- `-f<string>` – only list state variables containing `<string>` in their name.
- `-p<period>` – prints the state variable(s) every `<period>` miliseconds. `<period>` has to be a positive number. The printing can be stopped with `Ctrl` + `c` or issuing command `st`.
- `[path/state variable]` – If specified, will print out that state variable, or if the path leads to a directory, all state variables in that directory. There can be more than one argument of both directories and variables. If no argument is given will use the active directory as default.

#### Return value

Returns number of printed values. Return `-1` if no state variable with the given name was found and `-2` if there exists an entry with the given name but it is not a state variable.


#### Examples

```
AM-felix#>st driver/energy -p500       # will print twice a second state variable driver/energy
AM-felix#>st -rfgpio                   # will list current values of all state variables with gpio in their name
```

---

### `plot [options] [variables]`

Command for plotting `[variables]` into plots. Plots can be viewed in real-time in the scope. Scope can be opened by clicking `Ctrl` + `S` while in the terminal of the controller. If no arguments and no options are specified, selects the next plot as active and prints out the active plot to the terminal (if the previous active plot was 3, selects plot 0). The format in which the data will be visualized can be further adjusted in the scope window or with the [`legend`](#legend) command.

Multiple variables can be entered, separated by spaces, and always at the end.

#### Options:

- `-p<number>` – sets active plot, acceptable values are `0 – 3`
- `-f<number>` – sets format in which are data plotted (if not specified, the default, usually the best option, will be used):
  - `0` – one byte (int8)
  - `1` – two bytes (int16)
  - `2` – four bytes (int32)
  - `3` – float
- `-d<number>` – sets sampling period in milliseconds
- `-l` – toggle on data logging. Flowing data is not shown in the plot but is redirected to flash memory. For further work with the data in flash memory and playback of this data take a look at [`proclog`](#proclog-rps) command
- `-w` – Synchronization option. If used, the command is blocking other execution until the current sample is sent (useful for more complex constructs).
- `-a` – plot array, X-axis are indices and Y-axis are values of an array.
- `-q` – quiet option, suppress textual output
- `-o` – stops periodic sampling and plots only the current value (one call of the command with `-o` options always plots one value)
- `-e` – clear all plots
- `-c` – clear the active plot

#### Return value

|         retval        |              meaning              |
|:---------------------:|:---------------------------------:|
| `-3`                  | unknown option                    |
| `-2`                  | error evaluating variable to plot |
| `-1`                  | error allocating plot             |
| *non-negative number* | returns number of current plot    |

#### Examples

```
AM-felix#/common>plot                 # print the active plot
current plot 1
AM-felix#/common>plot -p1 -d30 gpio0  # plot gpio0 to plot 2 with period 30ms
gpio0 (1) sampled in plot 1
AM-felix#/common>plot                 # the active plot was switched to plot 2 (with -p1)
current plot 2
```

When using the option `-p<index>` we are indexing the plot we want to use, meaning that plot 0 will be selected with `-p0`, plot 1 with `-p1` and so on up to plot 3.

```
AM-felix#>var array.10                     # create array of 10 ints
AM-felix#>set array 1,2,3,4,5,6,7,8,9,10   # populate the array
AM-felix#>vr array
-> array int32 : 1,2,3,4,5,6,7,8,9,10

Total 1 entries
AM-felix#>plot -a array                    # plot the array to the current (active) plot
array (1) sampled in plot 0
```

---

### `clear [arg]`

Clears the plot(s). If run without arguments clears the active (current) plot. If run with argument(s) (doesn't matter what argument, or arguments) clears all the plots. Works essentially the same as `plot -c` and `plot -e`.

#### Examples:

```
AM-felix#/common>clear
plot1 cleared
AM-felix#/common>clear something
all plots cleared
```

---

### `period [-p<n>] [-g/c] [number]`

Changes or prints the period of the selected plot. If no argument is given prints out the period of the active (current) plot or the selected plot by the `-p` option. If run with argument sets the period of the current or selected plot to the `[number]` argument.

#### Options:

- `-p<n>` – selects the plot of which we want to change the period. If left out, the active (current) plot is selected.
- `-g` – this option is only significant if no argument is given. If present, the command will return the group number (only when no argument is provided if used with an argument the option makes no change).
- `-c` – this option is only significant if no argument is given. If present, the command will return the current period along with the group in one int. period is saved in the lower two bytes and group in the upper two. Again if an argument is given, this option makes no change.

Options `-g` and `-c` cannot be used together.

#### Return value

Implicitly returns the current/set period, but can be changed with options, more information above. Look at options `-g` and `-c`.

---

### `legend`

This command sets attributes of the *Scope*. Scope is controlled by registers – part of memory, where actual settings of the Scope are saved. Command legend writes values to the registers. Registers are divided into several sections. Different
data types are located in different sections and are set by different parameters.

The command `legend` has two different syntaxes. One for setting registers that hold `int16` and `int32` values and another one for setting `control`, `float`, and `string` values.

#### First syntax option - setting `int16` and `int32` registers

The syntax prototype for setting/changing the integer register values:

`legend -p<plot-number> -s<int16-address>/-i<int32-address> <setmask> <clrmask>`

- `-p<plot-number>` – select which plot you want to edit
- `-s<int16-address>/-i<int32-address>` – select the address of the value you want to edit. More info on address matching is in the tables below.
- `<setmask>` – select which bits you want to turn from `0` to `1`. Has to be a number, what happens the number is converted to binary form and binary `OR` operation is made with the register.
- `<clrmask>` – select which bits you want to turn from `1` to `0`. Has to be a number, you can interpret it as `(~<clrmask>) | <register>`. Where `<clrmask>` has one, there will be zero in the register, in binary terms.

You cannot omit `<setmask>` or `<clrmask>`, but if you don't want to set any bits to 0, you can insert `0` for `<clrmask>`.

#### `int16` register address table

|   address   |  name  | notes                                                                                                                 |
|:-----------:|:------:|-----------------------------------------------------------------------------------------------------------------------|
| `20`        | flags  | hexadecimal masks and corresponding functions in plot<br>**INTER -- 0x01**<br>**SCROLL -- 0x02**<br>**MASTER -- 0x04**<br>**SLAVE -- 0x08**<br>**XSCALE -- 0x10**<br>**XOFFSET -- 0x20**<br>**TDRAW -- 0x40**<br>**TERASE -- 0x80** |
| `21`        | trends | disable displaying trends in plot (LSB is trend 1, MSB is trend 8) |

#### `int32` register address table

|    address    |             name             | notes                      |
|:-------------:|:----------------------------:|----------------------------|
| `28`          | memory size                  | number of scope samples    |
| `96` – `103` | trend `1` – `8` color and style, each address for one trend | 3 bytes RGB + 1 byte style |

#### Second syntax option - setting `control`, `float` and `string` registers

The syntax prototype:

`legend -p<plot-number> -c<control-address>/-f<float-address>/-l<string-address> <value1> [values]`

- `-p<plot-number>` – select which plot you want to edit
- `-c/-f/-l` – exactly one of these options has to be present, more info on address matching in the tables below:
  - `-c<control-address>` – select control register
  - `-f<float-address>` – select float register
  - `-l<string-address>` – select string register
- `<value1> [values]` – at least one value has to be present, which will be set into the addressed register (for strings, no spaces are allowed). If more values are given, separated by spaces, each new value is saved into register with `<address>++`.

#### `control` register address table

| address |   name  | notes                                                                                           |
|:-------:|:-------:|-------------------------------------------------------------------------------------------------|
| `16`    | control | Keypress emulation. A number of ASCII character that will be sent as if a key on a keyboard was pressed. |

#### `float` register address table

| address |   name  |
|:-------:|:-------:|
| `8`     | gainY   |
| `9`     | biasY   |
| `10`    | gainX   |
| `11`    | biasX   |
| `32`    | scaleY  |
| `33`    | offsetY |
| `34`    | scaleX  |
| `35`    | offsetX |

#### `string` register address table

|   address   |       name       |
|:-----------:|:----------------:|
| `72`        | figure name      |
| `74`        | plot name        |
| `76`        | unit name        |
| `78`        | Xunit name       |
| `80` – `87` | trend 1 – 8 name |

#### Return value

| retval |      meaning      |
|:------:|:-----------------:|
| `-3`   | unknown option    |
| `2`    | wrong syntax      |
| `-1`   | unspecified error |
| `0`    | success           |

#### Examples

```
AM-felix#>plot -p0 common/gpio0               # plot gpio0 to plot0
common/gpio0 (1) sampled in plot 0
AM-felix#>legend -p0 -s20 3 0                 # set the plot to interpolate and scroll
AM-felix#>legend -p0 -l72 watching-inputs     # change the figure name to "watching-inputs"
AM-felix#>legend -f33 30                      # set the offsetY to 30
```

---

### `pm [-r] [-f<string>] [path/permanent variable]`

Tool for printing *permanent variables* and their values. If an argument is specified, will print out that *permanent variable*, or if a path to a directory is given, all permanent variables in that directory will be printed. There can be more than one argument of both directories and variables. If no argument is given `pm` will use the directory `/permaments` as default.

#### Options

- `-r` – will go through the directory recursively.
- `-f<string>` – only list state variables containing `<string>` in their name.

#### Return value

Returns the number of printed permanent variables.

#### Examples

```
AM-felix#>pm                 # lists all perm. variables in /permanents
AM-felix#>pm -rfmax          # lists all perm. variables containing 'max' in their name recursively
AM-felix#>pm time ttl permanents/single_run
AM-felix#>                   # lists variable time, ttl, and all variables in permanents/single_run
```

---

### `pmlog`

Prints history of *permanent variables*. This command has no arguments.

#### Return value

Returns `0` when successfully executed, `-1` when an error occurred.

-#--

### `script [p/h/r/s/q/e]`

Tool for manipulating the internal script. If run without an argument will prompt the user to type the script and end it with `quit`. This action will overwrite the internal script if there is one present on the device.

Each device can hold only one internal script at a time, so if you want to run another script you have to overwrite the current one. A script is a list of yOS commands along with code flow operators.

#### Arguments

- `p` – prints out the current script, its size, and hash. Hash is also returned.
- `h` – prints out only the size of the script and its hash.
- `r` – returns script rights. Non-zero if the script is running.
- `s` – starts/restarts the script.
- `q` – quits the script.
- `e` – erase the current internal script.

#### Return value

Returned negative value stands for error either while executing or stopping the script or for passing an unknown argument. `0` is returned when executed successfully.

#### Example

```
AM-felix#>script           # create a new script and save it
enter internal script, type 'quit' to exit
echo ahoj
echo cus
quit                       # end the script with quit
total 20 bytes
AM-felix#>script p         # print the currently saved script
echo ahoj
echo cus
# total 19 bytes, #F3E7 hash
AM-felix#>script s         # run the internal script
ahoj
cus
AM-felix#>
```

## 2 Code flow operators

### `branch <arg>`

Branches (jumps) to a desired place in the running script. If the `branch` command is executed outside of a code block, the last entered main code block (if exists) is called and executed. Further determine where to branch with `<arg>`, which can be one of these (or combinations):

- `s` or `b` – branch to the beginning of the current block.
- `s-` – branch to one line before the beginning of the current block (can be used to create a while cycle).
- `s--` – branch to two lines before the beginning of the current block.
- `s---`, `s----` ...
- `s+` – branch to one line after the beginning of the current block.
- `s++`, `s+++` ...
- `e` – branch to the end of the current block.
- `q` – branch to the end of the main block.
- `p` – branch to the beginning of the parent block.
- `pe` – branch to the end of the parent block.
- `pp` – branch to the beginning of a parent parent block.
- `ppe`, `ppp` ...
- `n` – branch to the beginning of the next child block.
- `ne` – branch to the end of the next child block.
- `nn` - branch to the beginning of a next next child block.
- `nne`, `nnn` ...

#### Code blocks

Code blocks start with `{` and end with a pairing closing bracket `}`. Multiple sub-blocks and sub-sub-blocks could be created inside the main block of code. A Code block is considered to be the parent of the code blocks declared inside it. If a code block `A` is a parent of code block `B`, then code block `B` is a child of code block `A`. Further, the first child is considered a next child, the second is considered a next next child, and so on.

```
{ # start of the main block

  { # start of block 1

    { # start of block 2
      ...
    } # end of   block 2

    { # start of block 3

      { # start of block 4
        ...
      } # end of   block 4

    } # end   of block 3

  } # end   of block 1

  { # start of block 5
    ...
  } # start of block 5

} # end of   the main block
```

- block 1 is a parent of blocks 2 and 3
- block 3 is a parent of block 4
- block 2 is a next child of block 1
- block 3 is a next next child of block 1
- block 3 is a parent of block 4
- block 1 is a parent parent of block 4
- block 1 is the next child of the main block
- the main block is a parent parent parent of block 4

#### Example

This example implements a simple while cycle. This cycle will print out numbers from `10` to `1` and at the end print `this is the end`.

```
var a
set a 10
{
    if a {
        echo $a
        set a a-1
        branch s-
    }
    echo this is the end
}
```

---

### `call [func-name]`

Calls previously defined functions. If an argument is given, the command will try to call the function with the given name. If no argument is given, the command will call the last defined function. Beware that this holds only for the first `call` command after a function definition, every next `call` will print `func not found`.

#### Functions

Functions are essentially just blocks of code with a name, making writing scripts easier because we don't have to write all the commands again and again, we just call the functions and all the commands will be called for us.

In yOS, we create functions with this syntax: `.<func-name> { code }`. An example of creating a function called `greet`:

```
AM-felix#>.greet {
echo hello
echo ahoj
}
AM-felix#>
```

We created a function that upon calling will execute commands `echo hello` and then `echo ahoj` and end. We can then call it by executing `call greet`. Beware that functions are always saved only in memory, meaning all functions will be gone after the device is turned off.

#### Return value

`0` for successful execution, `-1` when error occurred.

#### Examples

```
AM-felix#>.func1 {    # define function func1
echo hi im func1
}
AM-felix#>.func2 {    # define function func2
echo hello im func2
}
AM-felix#>call        # call the last defined function, meaning func2
hello im func2
AM-felix#>call func1  # call func1
hi im func1
AM-felix#>
```

---

### `if <expression> <command(s)>`

This command evaluates the given expression and, if it yields true, executes the following `<command(s)>` part. `<command(s)>` can also be a whole block of commands (beginning with `{` and ending with `}`). Command `if` could be followed by command [`elif`](#TODO) or [`else`](#TODO).

The expression is C-style string format which can contain braces, operators, variables, and constants. The expression is evaluated in a floating-point scalar and considered valid when the result is nonzero. If the bitwise operators are used in the expression, it is evaluated in a 32-bit fixed-point scalar. The operators can be: `*`, `:` (for division) , `+`, `-`, `>`, `<`, `>=`, `<=`, `==`, `!=`, `&&`, `||`, `&`, `|`, `^`. Expression is `true` if the value is non-zero and `false` if zero. The expression is evaluated from the left to the right and operators are **not prioritized**. If a priority is required, the user must specify that with braces. `3+5*4` needs to be entered as `3+(5*4)`.

#### Examples

`if x>=3 echo $x` – prints the value of `x` only if it is greater than `3`.

`if (/driver/error != 0) echo Driver error!` – if the value of `/driver/error` is non-zero, print `Driver error!` to the terminal.

Example of finding a max element of an array:

```
var max i a.10
set i 0
set max 0

# now fill the array ...
set a.0 5
set a.1 2
set a.2 15
# ...

{
  if (a.$i<max) set max a.$i
  set i i+1
  if (i<10) branch s
}
echo max element is $max
```

---

### `else <command(s)>`

Works only if used right after `if` or `elif`. When the condition of `if` (or `elif`) is true, all command(s) in argument `<command(s)>` are skipped. When the condition is false, executes `<command(s)>`. Similar to `if`, single command in the argument can be replaced with a whole block of commands, beginning with `{` and ending with `}`.

#### Examples

```
if ((i<15)&&(0>-5)) set i i+1
else set i i-1
```

If the value of `i` is between `?5` to `15`, increment the value of `i` by `1`. Otherwise, decrement `i` by `1`.

---

### `elif <expression> <command(s)>`

This command is used for chained conditional execution. Works only if used right after `if` or another `elif`. When the condition of `if` (or `elif`) is true, all command(s) in argument `<command(s)>` are skipped. When the condition of the previous `if` or `elif` is false, executes the argument only if the given `<expression>` evaluates to true. Similar to `if`, single command in the argument can be replaced with a whole block of commands, beginning with `{` and ending with `}`.

#### Examples

```
if (i<0) echo i is a negative value
elif (i==0) echo i is is zero
else echo i is a positive value
```