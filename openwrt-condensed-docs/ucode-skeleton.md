# ucode Complete Reference (Skeleton Semantic Map)

> **Contains:** Only headers and function signatures for 17 files.

---

# ucode module: `debug`
## debug
# Debugger Module
### debug.memdump(file) ⇒ `boolean`
### debug.traceback([level]) ⇒ [`Array.<StackTraceEntry>`](#module_debug.StackTraceEntry)
### debug.sourcepos() ⇒ [`SourcePosition`](#module_debug.SourcePosition)
### debug.getinfo(value) ⇒ [`ValueInformation`](#module_debug.ValueInformation)
### debug.getlocal([level], variable) ⇒ [`LocalInfo`](#module_debug.LocalInfo)
### debug.setlocal([level], variable, [value]) ⇒ [`LocalInfo`](#module_debug.LocalInfo)
### debug.getupval(target, variable) ⇒ [`UpvalInfo`](#module_debug.UpvalInfo)
### debug.setupval(target, variable, value) ⇒ [`UpvalInfo`](#module_debug.UpvalInfo)
### debug.breakpoint(spec, [mainfn]) ⇒ `number` \| `boolean`
### debug.notifyExit(status, exitCode, [exception])
### debug.debugger([target])
### debug.StackTraceEntry : `Object`
### debug.SourcePosition : `Object`
### debug.UpvalRef : `Object`
### debug.ValueInformation : `Object`
### debug.LocalInfo : `Object`
### debug.UpvalInfo : `Object`

# ucode module: `digest`
## digest
# Digest Functions
### digest.md5(str) ⇒ `string`
### digest.sha1(str) ⇒ `string`
### digest.sha256(str) ⇒ `string`
### digest.fnv1a64(str) ⇒ `string`
### digest.fnv1a64\_file(path) ⇒ `string`
### digest.md2(str) ⇒ `string`
### digest.md4(str) ⇒ `string`
### digest.sha384(str) ⇒ `string`
### digest.sha512(str) ⇒ `string`
### digest.md5\_file(path) ⇒ `string`
### digest.sha1\_file(path) ⇒ `string`
### digest.sha256\_file(path) ⇒ `string`
### digest.md2\_file(path) ⇒ `string`
### digest.md4\_file(path) ⇒ `string`
### digest.sha384\_file(path) ⇒ `string`
### digest.sha512\_file(path) ⇒ `string`

# ucode module: `fs`
## fs
# Filesystem Access
### fs.error() ⇒ `string`
### fs.popen(command, [mode]) ⇒ [`proc`](#module_fs.proc)
### fs.open(path, [mode], [perm]) ⇒ [`file`](#module_fs.file)
### fs.fdopen(fd, [mode]) ⇒ `Object`
### fs.dup2(oldfd, newfd) ⇒ `boolean`
### fs.opendir(path) ⇒ [`dir`](#module_fs.dir)
### fs.readlink(path) ⇒ `string`
### fs.stat(path) ⇒ [`FileStatResult`](#module_fs.FileStatResult)
### fs.lstat(path) ⇒ [`FileStatResult`](#module_fs.FileStatResult)
### fs.statvfs(path) ⇒ [`StatVFSResult`](#module_fs.StatVFSResult)
### fs.mkdir(path) ⇒ `boolean`
### fs.rmdir(path) ⇒ `boolean`
### fs.symlink(target, path) ⇒ `boolean`
### fs.unlink(path) ⇒ `boolean`
### fs.getcwd() ⇒ `string`
### fs.chdir(path) ⇒ `boolean`
### fs.chmod(path, mode) ⇒ `boolean`
### fs.chown(path, [uid], [gid]) ⇒ `boolean`
### fs.rename(oldPath, newPath) ⇒ `boolean`
### fs.glob(...pattern) ⇒ `Array.<string>`
### fs.dirname(path) ⇒ `string`
### fs.basename(path) ⇒ `string`
### fs.lsdir(path) ⇒ `Array.<string>`
### fs.mkstemp([template]) ⇒ [`file`](#module_fs.file)
### fs.mkdtemp([template]) ⇒ `string`
### fs.access(path, [mode]) ⇒ `boolean`
### fs.readfile(path, [limit]) ⇒ `string`
### fs.writefile(path, data, [limit]) ⇒ `number`
### fs.realpath(path) ⇒ `string`
### fs.pipe() ⇒ [`Array.<file>`](#module_fs.file)
### fs.proc
#### proc.close() ⇒ `number`
#### proc.read(length) ⇒ `string`
#### proc.write(data) ⇒ `number`
#### proc.flush() ⇒ `boolean`
#### proc.fileno() ⇒ `number`
#### proc.error() ⇒ `string`
### fs.file
#### file.close() ⇒ `boolean`
#### file.read(length) ⇒ `string`
#### file.write(data) ⇒ `number`
#### file.seek([offset], [position]) ⇒ `boolean`
#### file.truncate([offset]) ⇒ `boolean`
#### file.lock([op]) ⇒ `boolean`
#### file.tell() ⇒ `number`
#### file.isatty() ⇒ `boolean`
#### file.flush() ⇒ `boolean`
#### file.fileno() ⇒ `number`
#### file.ioctl(direction, type, num, [value]) ⇒ `number` \| `string`
#### file.error() ⇒ `string`
### fs.dir
#### dir.fileno() ⇒ `number`
#### dir.read() ⇒ `string`
#### dir.tell() ⇒ `number`
#### dir.seek(offset) ⇒ `boolean`
#### dir.close() ⇒ `boolean`
#### dir.error() ⇒ `string`
### fs.FileStatResult : `Object`
### fs.StatVFSResult : `Object`
### fs.ST\_FLAGS

# ucode module: `io`
## io
# I/O Operations
### io.error() ⇒ `string`
### io.new(fd) ⇒ [`handle`](#module_io.handle)
### io.open(path, [flags], [mode]) ⇒ [`handle`](#module_io.handle)
### io.pipe() ⇒ [`Array.<handle>`](#module_io.handle)
### io.from(value) ⇒ [`handle`](#module_io.handle)
### io.handle
#### handle.ptsname() ⇒ `string`
#### handle.tcgetattr() ⇒ `object`
#### handle.tcsetattr(attrs, [when]) ⇒ `boolean`
#### handle.grantpt() ⇒ `boolean`
#### handle.unlockpt() ⇒ `boolean`
#### handle.read(length) ⇒ `string`
#### handle.write(data) ⇒ `number`
#### handle.seek([offset], [whence]) ⇒ `boolean`
#### handle.tell() ⇒ `number`
#### handle.dup() ⇒ [`handle`](#module_io.handle)
#### handle.dup2(newfd) ⇒ `boolean`
#### handle.fileno() ⇒ `number`
#### handle.fcntl(cmd, [arg]) ⇒ `number` \| [`handle`](#module_io.handle)
#### handle.ioctl(direction, type, num, [value]) ⇒ `number` \| `string`
#### handle.isatty() ⇒ `boolean`
#### handle.close() ⇒ `boolean`
#### handle.error() ⇒ `string`

# ucode module: `log`
## log
# System logging functions
## Constants
### Syslog Options
### Syslog Facilities
### Syslog Priorities
### Ulog channels
### log.openlog([ident], [options], [facility]) ⇒ `boolean`
### log.syslog(priority, format, [...args]) ⇒ `boolean`
### log.closelog()
### log.ulog\_open([channel], [facility], [ident]) ⇒ `boolean`
### log.ulog(priority, format, [...args]) ⇒ `boolean`
### log.ulog\_close()
### log.ulog\_threshold([priority]) ⇒ `boolean`
### log.INFO(format, [...args]) ⇒ `boolean`
### log.NOTE(format, [...args]) ⇒ `boolean`
### log.WARN(format, [...args]) ⇒ `boolean`
### log.ERR(format, [...args]) ⇒ `boolean`
### log.LogOption : `enum`
### log.LogFacility : `enum`
### log.LogPriority : `enum`
### log.UlogChannel : `enum`

# ucode module: `math`
## math
# Mathematical Functions
### math.abs(number) ⇒ `number`
### math.acos(x) ⇒ `double`
### math.asin(x) ⇒ `double`
### math.atan(x) ⇒ `double`
### math.cosh(x) ⇒ `double`
### math.sinh(x) ⇒ `double`
### math.tanh(x) ⇒ `double`
### math.atan2(y, x) ⇒ `number`
### math.tan(x) ⇒ `double`
### math.cos(x) ⇒ `number`
### math.exp(x) ⇒ `number`
### math.log(x) ⇒ `number`
### math.log10(x) ⇒ `double`
### math.log2(x) ⇒ `double`
### math.log1p(x) ⇒ `double`
### math.expm1(x) ⇒ `double`
### math.sin(x) ⇒ `number`
### math.sqrt(x) ⇒ `number`
### math.cbrt(x) ⇒ `double`
### math.hypot(x, y) ⇒ `double`
### math.pow(x, y) ⇒ `number`
### math.rand([a], [b]) ⇒ `number`
### math.srand(seed)
### math.isnan(x) ⇒ `boolean`
### math.isinf(x) ⇒ `boolean`
### math.deg2rad(number) ⇒ `number`
### math.rad2deg(number) ⇒ `number`
### math.fmin(x, y) ⇒ `double`
### math.fmax(x, y) ⇒ `double`
### math.clamp(x, upper, lower) ⇒ `double`
### math.sign(x) ⇒ `integer`
### math.signbit(x) ⇒ `integer`
### math.signnz(x) ⇒ `integer`
### math.copysign(x, y) ⇒ `double`
### math.floor(x, output_type) ⇒ `number`
### math.ceil(x, output_type) ⇒ `number`
### math.round(x, output_type) ⇒ `number`
### math.trunc(x, output_type) ⇒ `number`

# ucode module: `netaddr`
## netaddr
# Network Address
### netaddr.new(address, [netmask]) ⇒ [`range`](#module_netaddr.range)
### netaddr.v4(address, [netmask]) ⇒ [`range`](#module_netaddr.range)
### netaddr.v6(address, [netmask], [scope]) ⇒ [`range`](#module_netaddr.range)
### netaddr.mac(address, [netmask]) ⇒ [`range`](#module_netaddr.range)
### netaddr.checkv4(address) ⇒ `string`
### netaddr.checkv6(address) ⇒ `string`
### netaddr.checkmac(address) ⇒ `string`
### netaddr.range
#### range.is4() ⇒ `boolean`
#### range.is4rfc1918() ⇒ `boolean`
#### range.is4linklocal() ⇒ `boolean`
#### range.is6() ⇒ `boolean`
#### range.is6linklocal() ⇒ `boolean`
#### range.is6mapped4() ⇒ `boolean`
#### range.ismac() ⇒ `boolean`
#### range.ismaclocal() ⇒ `boolean`
#### range.ismacmcast() ⇒ `boolean`
#### range.lower(addr) ⇒ `boolean`
#### range.higher(addr) ⇒ `boolean`
#### range.equal(addr) ⇒ `boolean`
#### range.prefix([mask]) ⇒ `number`
#### range.network([mask]) ⇒ [`range`](#module_netaddr.range)
#### range.mask([mask]) ⇒ [`range`](#module_netaddr.range)
#### range.broadcast([mask]) ⇒ [`range`](#module_netaddr.range)
#### range.scoped() ⇒ [`range`](#module_netaddr.range)
#### range.unscoped() ⇒ [`range`](#module_netaddr.range)
#### range.tomac() ⇒ [`range`](#module_netaddr.range)
#### range.tolinklocal() ⇒ [`range`](#module_netaddr.range)
#### range.contains(addr) ⇒ `boolean`
#### range.add(amount, [inplace]) ⇒ [`range`](#module_netaddr.range) \| `boolean` \| `null`
#### range.sub(amount, [inplace]) ⇒ [`range`](#module_netaddr.range) \| `boolean` \| `null`
#### range.minhost() ⇒ [`range`](#module_netaddr.range)
#### range.maxhost() ⇒ [`range`](#module_netaddr.range)
#### range.string() ⇒ `string`
#### range.tostring() ⇒ `string`
#### range.\_\_get\_\_(key) ⇒ `number` \| `string` \| `null`
#### range.\_\_set\_\_(key, value) ⇒ `null`

# ucode module: `nl80211`
## nl80211
# Wireless Netlink
### nl80211.listener
### nl80211~Netlink message flags
### nl80211~nl80211 commands
### nl80211~Scan flags
### nl80211~BSS status constants
### nl80211~BSS use-for and cannot-use-reasons constants
### nl80211~HWSIM commands
### nl80211~Interface types
### nl80211~States of a mesh peer link
### nl80211~Actions on mesh peer links

# ucode module: `resolv`
## resolv
# DNS Resolution Module
## Record Types
## Response Codes
## Response Format
### Record Format by Type
## Examples
### resolv.query(names, [options]) ⇒ `object`
### resolv.error() ⇒ `string` \| `null`

# ucode module: `rtnl`
## rtnl
# Routing Netlink
### rtnl.error() ⇒ `string`
### rtnl.request(cmd, flags, payload) ⇒ `Object` \| `Array.<Object>` \| `boolean`
### rtnl.listener(callback, [commands], [groups]) ⇒ [`listener`](#module_rtnl.listener)
### rtnl.listener
#### listener.set\_commands(commands) ⇒ `boolean`
#### listener.set\_overrun\_handler(handler) ⇒ `boolean`
#### listener.close() ⇒ `boolean`
### rtnl~Netlink message flags
### rtnl~IPv6 address generation modes
### rtnl~MACVLAN modes
### rtnl~MACVLAN MAC address commands
### rtnl~MACsec validation levels
### rtnl~MACsec offload modes
### rtnl~IPVLAN modes
### rtnl~VXLAN data frame flags
### rtnl~Geneve data frame flags
### rtnl~GTP roles
### rtnl~Port request types
### rtnl~Port VDP responses
### rtnl~Port profile responses
### rtnl~IPoIB modes
### rtnl~HSR protocols
### rtnl~CAN controller modes
### rtnl~CAN operational states
### rtnl~Link extended statistics types
### rtnl~XDP attach types
### rtnl~FDB notification bits
### rtnl~Route commands
### rtnl~Route types
### rtnl~Route scopes
### rtnl~Route tables
### rtnl~Route metrics
### rtnl~Prefix types
### rtnl~Neighbor discovery user option types
### rtnl~Multicast groups
### rtnl~Route flags
### rtnl~Address families
### rtnl~Generic Routing Encapsulation flags
### rtnl~Tunnel encapsulation types
### rtnl~Tunnel encapsulation flags
### rtnl~IPv6 tunnel flags
### rtnl~Interface flags
### rtnl~Neighbor states
### rtnl~Address flags
### rtnl~FIB rule flags
### rtnl~FIB rule actions
### rtnl~Network configuration indices
### rtnl~Bridge flags
### rtnl~Bridge modes
### rtnl~Bridge VLAN information flags

# ucode module: `serial`
## serial
# Serial Port Access
### serial.error() ⇒ `string`
### serial.isatty(fd) ⇒ `boolean`
### serial.attr(fd) ⇒ `object`
### serial.setattr(fd, attrs, [when]) ⇒ `boolean`
### serial.setspeed(fd, speed, [when]) ⇒ `boolean`
### serial.setraw(fd, [when]) ⇒ `boolean`
### serial.setblocking(fd, vmin, vtime, [when]) ⇒ `boolean`
### serial.mget(fd) ⇒ `number`
### serial.mset(fd, bits) ⇒ `boolean`
### serial.mbis(fd, bits) ⇒ `boolean`
### serial.mbic(fd, bits) ⇒ `boolean`
### serial.dtr(fd, on) ⇒ `boolean`
### serial.rts(fd, on) ⇒ `boolean`
### serial.sendbreak(fd, [duration]) ⇒ `boolean`
### serial.drain(fd) ⇒ `boolean`
### serial.flush(fd, [queue]) ⇒ `boolean`
### serial.input\_waiting(fd) ⇒ `number`
### serial.output\_waiting(fd) ⇒ `number`
### serial.getinfo(fd) ⇒ `object`
### serial.setinfo(fd, opts) ⇒ `boolean`
### serial.lowlatency(fd, on) ⇒ `boolean`
### serial~Apply Modes
### serial~Flush Queues
### serial~Control Flags
### serial~Input Flags
### serial~Output Flags
### serial~Local Flags
### serial~Control Character Indices
### serial~Baud Rates
### serial~Modem Control Line Bits
### serial~Serial Port Flags
### serial~Serial Port Types

# ucode module: `socket`
## socket
# Socket Module
### socket.error([numeric]) ⇒ `string` \| `number`
### socket.strerror(code) ⇒ `string`
### socket.sockaddr(address) ⇒ [`SocketAddress`](#module_socket.socket.SocketAddress)
### socket.nameinfo(address, [flags]) ⇒ `Object`
### socket.addrinfo(hostname, [service], [hints]) ⇒ [`Array.<AddressInfo>`](#module_socket.AddressInfo)
### socket.poll(timeout, ...sockets) ⇒ [`Array.<PollSpec>`](#module_socket.PollSpec)
### socket.connect(host, [service], [hints], [timeout]) ⇒ [`socket`](#module_socket.socket)
### socket.listen(host, [service], [hints], [backlog], [reuseaddr]) ⇒ [`socket`](#module_socket.socket)
### socket.create([domain], [type], [protocol]) ⇒ [`socket`](#module_socket.socket)
### socket.open([fd]) ⇒ [`socket`](#module_socket.socket)
### socket.pair([type]) ⇒ `Array.<?module:socket.socket>`
### socket.socket
#### socket.setopt(level, option, value) ⇒ `boolean`
#### socket.getopt(level, option) ⇒ `\*`
#### socket.fileno() ⇒ `number`
#### socket.connect(address, port) ⇒ `boolean`
#### socket.send(data, [flags], [address]) ⇒ `number`
#### socket.recv([length], [flags], [address]) ⇒ `string`
#### socket.sendmsg([data], [ancillaryData], [address], [flags]) ⇒ `number`
#### socket.recvmsg([sizes], [ancillarySize], [flags]) ⇒ [`ReceivedMessage`](#module_socket.socket.ReceivedMessage)
#### socket.bind(address) ⇒ `boolean`
#### socket.listen([backlog]) ⇒ `boolean`
#### socket.accept([address], [flags]) ⇒ [`socket`](#module_socket.socket)
#### socket.shutdown(how) ⇒ `boolean`
#### socket.peercred() ⇒ [`PeerCredentials`](#module_socket.socket.PeerCredentials)
#### socket.peername() ⇒ [`SocketAddress`](#module_socket.socket.SocketAddress)
#### socket.sockname() ⇒ [`SocketAddress`](#module_socket.socket.SocketAddress)
#### socket.close() ⇒ `boolean`
#### socket.error([numeric]) ⇒ `string` \| `number`
#### socket.SocketAddress : `Object`
#### socket.ControlMessage : `Object`
#### socket.ReceivedMessage : `Object`
#### socket.PeerCredentials : `Object`
### socket.AddressInfo : `Object`
### socket.PollSpec : `Array`
### socket~Address Families
### socket~Socket Types
### socket~Message Flags
### socket~IP Protocol Constants
### socket~IPv6 : `Object`
### socket~Socket Option Constants

# ucode module: `struct`
## struct
# Handle Packed Binary Data
## Format Strings
### Byte Order, Size, and Alignment
### Format Characters
## Examples
### struct.pack(format, ...values) ⇒ `string`
### struct.unpack(format, input, [offset]) ⇒ `array`
### struct.new(format) ⇒ [`instance`](#module_struct.instance)
### struct.buffer([initialData]) ⇒ [`buffer`](#module_struct.buffer)
### struct.instance
#### instance.pack(...values) ⇒ `string`
#### instance.unpack(input, [offset]) ⇒ `array`
### struct.buffer
#### buffer.pos([position]) ⇒ `number` \| [`buffer`](#module_struct.buffer)
#### buffer.length([length]) ⇒ `number` \| [`buffer`](#module_struct.buffer)
#### buffer.start() ⇒ [`buffer`](#module_struct.buffer)
#### buffer.end() ⇒ [`buffer`](#module_struct.buffer)
#### buffer.put(format, ...values) ⇒ [`buffer`](#module_struct.buffer)
#### buffer.get(format) ⇒ `\*`
#### buffer.get(format) ⇒ `array`
#### buffer.slice([start], [end]) ⇒ `string`
#### buffer.set([value], [start], [end]) ⇒ [`buffer`](#module_struct.buffer)
#### buffer.pull() ⇒ `string`

# ucode module: `ubus`
## ubus
# Ubus IPC
## Architecture
## Communication Schemes
## Roles in Ubus
## Data Format
## Usage Examples
### Basic connection and method call
### Asynchronous method invocation with callback
### Persistent connection pattern
### Publishing an object
### Event broadcasting
### ubus.error([numeric]) ⇒ `string` \| `number`
### ubus.connect([socket], [timeout]) ⇒ [`connection`](#module_ubus.connection)
### ubus.open\_channel(fd, cb, [disconnect_cb], [timeout]) ⇒ [`channel`](#module_ubus.channel)
### ubus.guard([handler]) ⇒ `function` \| `boolean`
### ubus.connection
#### connection.list([object_name]) ⇒ `Array.<string>`
#### connection.call(object, method, [data], [return], [fd], [fd_cb]) ⇒ `\*`
#### connection.defer(object, method, [data], [cb], [data_cb], [fd], [fd_cb]) ⇒ [`deferred`](#module_ubus.deferred)
#### connection.publish(object_name, [methods], [subscribe_callback]) ⇒ [`object`](#module_ubus.object)
#### connection.listener(pattern, cb) ⇒ [`listener`](#module_ubus.listener)
#### connection.event(event_type, [event_data]) ⇒ `boolean`
#### connection.subscriber(notify_callback, remove_callback, [subscription_patterns]) ⇒ [`subscriber`](#module_ubus.subscriber)
#### connection.disconnect() ⇒ `boolean`
#### connection.error([numeric]) ⇒ `string` \| `number`
### ubus.channel
#### channel.request(method, [data], [return], [fd], [fd_cb]) ⇒ `\*`
#### channel.defer(method, [data], [cb], [data_cb], [fd], [fd_cb]) ⇒ [`deferred`](#module_ubus.deferred)
#### channel.error([numeric]) ⇒ `string` \| `number`
### ubus.deferred
#### deferred.completed() ⇒ `boolean`
#### deferred.await() ⇒ `boolean`
#### deferred.abort() ⇒ `boolean`
### ubus.object
#### object.notify(type, [data], [data_cb], [status_cb], [cb], [timeout]) ⇒ [`notify`](#module_ubus.notify) \| `number`
#### object.remove() ⇒ `boolean`
#### object.subscribed() ⇒ `boolean`
### ubus.request
#### request.reply([reply], [rcode]) ⇒ `boolean`
#### request.defer() ⇒ `boolean`
#### request.get\_fd() ⇒ `number`
#### request.set\_fd(fd) ⇒ `boolean`
#### request.error([rcode]) ⇒ `boolean`
#### request.reply(data) ⇒ `boolean`
#### request.new\_channel(cb, [disconnect_cb], [timeout]) ⇒ [`channel`](#module_ubus.channel)
### ubus.notify
#### notify.completed() ⇒ `boolean`
#### notify.abort() ⇒ `boolean`
### ubus.listener
#### listener.remove() ⇒ `boolean`
### ubus.subscriber
#### subscriber.subscribe(object_name) ⇒ `boolean`
#### subscriber.unsubscribe(object_name) ⇒ `boolean`
#### subscriber.remove() ⇒ `boolean`
### ubus~Ubus status codes
### ubus~Ubus system object IDs

# ucode module: `uci`
## uci
# OpenWrt UCI configuration
### uci.error() ⇒ `string`
### uci.cursor([config_dir], [delta_dir], [config2_dir], Parser) ⇒ [`cursor`](#module_uci.cursor)
### uci.cursor
#### cursor.load(config) ⇒ `boolean`
#### cursor.unload(config) ⇒ `boolean`
#### cursor.get(config, section, [option]) ⇒ `string` \| `Array.<string>`
#### cursor.get\_all(config, [section]) ⇒ `Object.<string, module:uci.cursor.SectionObject>` \| [`SectionObject`](#module_uci.cursor.SectionObject)
#### cursor.get\_first(config, type, [option]) ⇒ `string` \| `Array.<string>`
#### cursor.add(config, type) ⇒ `string`
#### cursor.set(config, section, option_or_type, [value]) ⇒ `boolean`
#### cursor.delete(config, section, [option]) ⇒ `boolean`
#### cursor.list\_append(config, section, option, value) ⇒ `boolean`
#### cursor.list\_remove(config, section, option, value) ⇒ `boolean`
#### cursor.rename(config, section, option_or_name, [name]) ⇒ `boolean`
#### cursor.reorder(config, section, index) ⇒ `boolean`
#### cursor.save([config]) ⇒ `boolean`
#### cursor.commit([config]) ⇒ `boolean`
#### cursor.revert([config]) ⇒ `boolean`
#### cursor.changes([config]) ⇒ `Object.<string, Array.<module:uci.cursor.ChangeRecord>>`
#### cursor.foreach(config, type, callback) ⇒ `boolean`
#### cursor.configs() ⇒ `Array.<string>`
#### cursor.error() ⇒ `string`
#### cursor.ParserFlags : `Object`
#### cursor.ChangeRecord : `Array.<string>`
#### cursor.SectionObject : `Object.<string, (boolean\|number\|string\|Array.<string>)>`
#### cursor.SectionCallback : `function`

# ucode module: `uloop`
## uloop
# OpenWrt uloop event loop
### uloop.error() ⇒ `string`
### uloop.init() ⇒ `boolean`
### uloop.run([timeout]) ⇒ `number`
### uloop.cancelling() ⇒ `boolean`
### uloop.running() ⇒ `boolean`
### uloop.end() ⇒ `void`
### uloop.done() ⇒ `void`
### uloop.timer([timeout], callback) ⇒ [`timer`](#module_uloop.timer)
### uloop.handle(handle, callback, events) ⇒ [`handle`](#module_uloop.handle)
### uloop.process(executable, [args], [env], callback) ⇒ [`process`](#module_uloop.process)
### uloop.task(taskFunction, [outputCallback], [inputCallback]) ⇒ [`task`](#module_uloop.task)
### uloop.interval([timeout], callback) ⇒ [`interval`](#module_uloop.interval)
### uloop.signal(signal, callback) ⇒ [`signal`](#module_uloop.signal)
### uloop.timer
#### timer.set([timeout]) ⇒ `boolean`
#### timer.remaining() ⇒ `number`
#### timer.cancel() ⇒ `boolean`
### uloop.handle
#### handle.fileno() ⇒ `number`
#### handle.handle() ⇒ `module:fs.file` \| `module:fs.proc` \| `module:socket.socket`
#### handle.delete() ⇒ `void`
### uloop.process
#### process.pid() ⇒ `number`
#### process.delete() ⇒ `boolean`
### uloop.pipe
#### pipe.send(msg) ⇒ `boolean`
#### pipe.receive() ⇒ `\*`
#### pipe.sending() ⇒ `boolean`
#### pipe.receiving() ⇒ `boolean`
### uloop.task
#### task.pid() ⇒ `number`
#### task.kill() ⇒ `boolean`
#### task.finished() ⇒ `boolean`
### uloop.interval
#### interval.set([interval]) ⇒ `boolean`
#### interval.remaining() ⇒ `number`
#### interval.expirations() ⇒ `number`
#### interval.cancel() ⇒ `boolean`
### uloop.signal
#### signal.signo() ⇒ `number`
#### signal.delete() ⇒ `boolean`
### uloop~Event Mode Constants

# ucode module: `zlib`
## zlib
# Zlib bindings
### zlib.deflate(str_or_resource, [gzip], [level]) ⇒ `string`
### zlib.inflate(str_or_resource) ⇒ `string`
### zlib.deflater([gzip], [level]) ⇒ [`deflate`](#module_zlib.deflate)
### zlib.inflater() ⇒ [`inflate`](#module_zlib.inflate)
### zlib.deflate
#### deflate.write(src, [flush]) ⇒ `boolean`
#### deflate.read() ⇒ `string`
#### deflate.error() ⇒ `string`
### zlib.inflate
#### inflate.write(src, [flush]) ⇒ `boolean`
#### inflate.read() ⇒ `string`
#### inflate.error() ⇒ `string`
### zlib~Compression levels
### zlib~flush options

