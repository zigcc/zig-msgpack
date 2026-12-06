# zig-msgpack

[![CI](https://github.com/zigcc/zig-msgpack/actions/workflows/test.yml/badge.svg)](https://github.com/zigcc/zig-msgpack/actions/workflows/test.yml)

Zig 编程语言的 MessagePack 实现。此库提供了一种简单高效的方式来使用 MessagePack 格式序列化和反序列化数据。

相关介绍文章: [Zig Msgpack](https://emdash.nvimer.org/posts/zig-msgpack)

## 特性

- **完整的 MessagePack 支持**: 实现了所有 MessagePack 类型，包括时间戳扩展类型。
- **时间戳支持**: 完整实现 MessagePack 时间戳扩展类型 (-1)，支持所有三种格式（32位、64位和96位）。
- **生产级安全解析器**: 迭代式解析器防止深度嵌套或恶意输入导致的栈溢出。
- **安全加固**: 可配置的限制保护，防御 DoS 攻击（深度炸弹、大小炸弹等）。
- **高效**: 设计追求高性能，内存开销最小。
- **类型安全**: 利用 Zig 的类型系统确保序列化和反序列化期间的安全性。
- **简单的 API**: 提供直观易用的编码和解码 API。
- **泛型 Map 键**: 支持任意 Payload 类型作为 map 键，不仅限于字符串（使用高效的 HashMap 实现）。
- **性能优化**: 高级优化包括 CPU 缓存预取、分支预测提示和 SIMD 操作，实现最大吞吐量。
- **跨平台**: 在所有主流平台（Windows、macOS、Linux）和架构（x86_64、ARM64等）上测试和优化，具有平台特定的优化。

## 平台支持

本库在所有主流平台和架构上经过测试和优化：

| 平台 | 架构 | CI 状态 | SIMD 优化 |
|----------|--------------|-----------|-------------------|
| **Windows** | x86_64 | ✅ 已测试 | SSE2/AVX2 预取 |
| **macOS** | ARM64 (Apple Silicon) | ✅ 已测试 | ARM NEON + PRFM |
| **Linux** | x86_64 | ✅ 已测试 | SSE2/AVX2 预取 |
| **Linux** | ARM64/aarch64 | ✅ 已测试 | ARM NEON + PRFM |
| **其他** | RISC-V、MIPS 等 | ✅ 已测试 | 优雅降级 |

### 架构特定优化

- **x86/x64**: 利用 SSE/AVX 预取指令（`PREFETCHT0/1/2`、`PREFETCHNTA`）实现缓存感知的内存访问
- **ARM64**: 使用 ARM PRFM（预取内存）指令在 Apple Silicon 和 ARM 服务器上实现最佳性能
- **跨平台**: 编译时自动检测 CPU 特性，零运行时开销
- **安全降级**: 在不支持的架构上优雅地降级为标准操作

## 安装

### 版本兼容性

| Zig 版本             | 库版本   | 状态              |
| -------------------- | -------- | ----------------- |
| 0.15.x 及更早版本     | 0.0.17   | 旧版支持          |
| 0.16.0               | 当前版本 | 支持 |
| 0.17.0               | 当前版本 | 支持 |

> **注意**: 如需支持 Zig 0.15.x 及更早版本，请使用本库的 `0.0.17` 版本。
> **注意**: 当前库支持 Zig `0.16.0` 和 `0.17.0`，最低要求版本仍为 `0.16.0`。
> **注意**: 两个受支持版本均使用 `std.Io.Reader` / `std.Io.Writer`。基于回调的 `Pack` API 仍可使用 `msgpack.compat.BufferStream` 适配器。

对于 Zig `0.16.0` 和 `0.17.0` 版本，请按以下步骤操作：

1. **添加为依赖项**:
   将库添加到您的 `build.zig.zon` 文件中。您可以获取特定的提交或分支。

   ```sh
   zig fetch --save https://github.com/zigcc/zig-msgpack/archive/{COMMIT_OR_BRANCH}.tar.gz
   ```

2. **配置您的 `build.zig`**:
   将 `zig-msgpack` 模块添加到您的可执行文件中。

   ```zig
   const std = @import("std");

   pub fn build(b: *std.Build) void {
       const target = b.standardTargetOptions(.{});
       const optimize = b.standardOptimizeOption(.{});

       const exe = b.addExecutable(.{
           .name = "my-app",
           .root_module = b.createModule(.{
               .root_source_file = b.path("src/main.zig"),
               .target = target,
               .optimize = optimize,
           }),
       });

       const msgpack_dep = b.dependency("zig_msgpack", .{
           .target = target,
           .optimize = optimize,
       });

       exe.root_module.addImport("msgpack", msgpack_dep.module("msgpack"));

       b.installArtifact(exe);
   }
   ```

## 使用方法

### 使用 std.Io.Reader 和 std.Io.Writer

`PackerIO` 和 `packIO()` 保持原有签名和行为，继续受支持。
`Encoder` / `Decoder` 是新增 API，现有调用不需要迁移。

`Encoder` 和 `Decoder` 相互独立：编码器只需要 writer，解码器只需要 reader。
它们借用接口指针，不拥有 I/O 对象或缓冲区，也不会自动刷新。使用期间，具体的
I/O 对象及其缓冲区必须保持存活，且不能被移动。

```zig
const std = @import("std");
const msgpack = @import("msgpack");

pub fn main(init: std.process.Init) !void {
    const allocator = init.gpa;
    var buffer: [1024]u8 = undefined;
    var writer = std.Io.Writer.fixed(&buffer);
    const encoder: msgpack.Encoder = .{ .writer = &writer };

    var map = msgpack.Payload.mapPayload(allocator);
    defer map.free(allocator);
    try map.mapPut("姓名", try msgpack.Payload.strToPayload("小明", allocator));
    try map.mapPut("年龄", msgpack.Payload.uintToPayload(25));
    try encoder.write(map); // 编码本身不需要分配器。

    // 只读取已编码的字节，不暴露缓冲区中未初始化的容量。
    var reader = std.Io.Reader.fixed(writer.buffered());
    const decoder: msgpack.Decoder = .{ .reader = &reader };
    const decoded = try decoder.read(allocator);
    defer decoded.free(allocator);

    const name = (try decoded.mapGet("姓名")).?.str.value();
    const age = (try decoded.mapGet("年龄")).?.uint;
    std.debug.print("姓名: {s}, 年龄: {d}\n", .{ name, age });
}
```

每次 `Decoder.read(allocator)` 只读取一个 payload，返回的数据由调用方拥有，
须通过 `Payload.free(allocator)` 释放。它不要求流结束，可以再次调用以读取后续
payload。省略 `.limits` 时使用默认解析限制；也可以在运行时传入限制：

```zig
fn readLimited(
    reader: *std.Io.Reader,
    allocator: std.mem.Allocator,
    limits: msgpack.ParseLimits,
) !msgpack.Payload {
    const decoder: msgpack.Decoder = .{ .reader = reader, .limits = limits };
    return decoder.read(allocator);
}
```

### 类型化编解码

`Encoder.writeValue` / `Decoder.readAs` / `Decoder.parseAs` 直接把 Zig 值序列化，
不再构造中间 `Payload` 树。`parseAs` 返回的 `Parsed(T)` 内部持有 arena，调用一次
`deinit` 即可释放值及其所有嵌套分配。

```zig
const User = struct {
    id: u64,
    name: []const u8,
    tags: []const []const u8,
    active: bool = true,
};

var buffer: [1024]u8 = undefined;
var writer = std.Io.Writer.fixed(&buffer);
const encoder: msgpack.Encoder = .{ .writer = &writer };
try encoder.writeValue(User{ .id = 1, .name = "Alice", .tags = &.{ "admin", "dev" } });

var reader = std.Io.Reader.fixed(writer.buffered());
const decoder: msgpack.Decoder = .{ .reader = &reader };
var parsed = try decoder.parseAs(User, allocator);
defer parsed.deinit();
std.debug.print("{s}\n", .{parsed.value.name});
```

类型映射：

- 整数和浮点使用最小的无损 MessagePack 格式；
- `[]const u8` / `[]u8` 编码为 `str`，需要 `bin` 时使用 `msgpack.Bin`；
- 切片、数组、向量编码为 array，元组编码为 array；
- 具名结构体默认编码为以字段名为 key 的 map
  （`ValueOptions.struct_as_map = false` 可改为 array）；
- 枚举默认编码为整数 tag
  （`ValueOptions.enum_as_string = true` 可改为字符串名）；
- optional 使用 `nil`；带标签 union 编码为单条目 map `{ "tag": payload }`；
- 直接支持 `msgpack.Str`、`msgpack.Bin`、`msgpack.EXT`、`msgpack.Timestamp`
  和 `msgpack.Payload`。

解码时结构体同时接受 map 和 array 两种形式，枚举同时接受整数和字符串两种形式。
未知结构体字段会被跳过；缺失字段使用默认值，没有默认值则报错。`ParseLimits`
（包括 `max_depth`）同样作用于类型化解码。

自定义类型可以声明自己的编解码：

```zig
const Id = struct {
    bytes: [16]u8,

    pub fn msgpackWrite(self: Id, w: anytype) !void {
        try w.writeBinaryValue(&self.bytes);
    }

    pub fn msgpackRead(r: anytype, allocator: std.mem.Allocator) !Id {
        const bytes = try r.readBinary(allocator);
        defer allocator.free(bytes);
        if (bytes.len != 16) return error.InvalidType;
        return .{ .bytes = bytes[0..16].* };
    }
};
```

`readAs(T, allocator)` 是更节省的变体：出错时不会释放已部分解码的值
（与 `std.json.parseFromSliceLeaky` 类似），因此请传入 arena allocator 或优先
使用 `parseAs`。

### 标量辅助函数与 EXT 数据体

有些协议会把一个 MessagePack 标量嵌在另一个值里，例如 `EXT` 数据体中的整数。
`Encoder` 和 `Decoder` 提供了无需分配器的单标量读写辅助函数：

```zig
var buffer: [msgpack.MAX_SCALAR_LEN]u8 = undefined;
var writer = std.Io.Writer.fixed(&buffer);
const encoder: msgpack.Encoder = .{ .writer = &writer };
try encoder.writeInt(-42); // 还有 writeUint、writeBool、writeFloat

var reader = std.Io.Reader.fixed(writer.buffered());
const decoder: msgpack.Decoder = .{ .reader = &reader };
const value = try decoder.readInt(); // 还有 readUint、readBool、readFloat
```

`EXT` 上的便捷封装基于同一组辅助函数。编码写入调用方提供的缓冲区；解码要求
ext 数据体恰好包含一个标量：

```zig
var ext_buffer: [msgpack.MAX_SCALAR_LEN]u8 = undefined;
const ext = try msgpack.extFromInt(0, value, &ext_buffer);
const decoded = try ext.decodeInt(); // decoded == value
```

另外还提供 `extFromUint`、`extFromBool`、`extFromFloat`、`EXT.decodeUint`、
`EXT.decodeBool` 和 `EXT.decodeFloat`。

### 双向读写 API

现有代码可以继续使用 `PackerIO.init(reader, writer)`，或等价的
`packIO(reader, writer)`。两者使用默认解析限制，借用 I/O 对象，由调用方负责刷新。

```zig
var buffer: [128]u8 = undefined;
var writer = std.Io.Writer.fixed(&buffer);
var reader = std.Io.Reader.fixed(&.{});
var packer = msgpack.PackerIO.init(&reader, &writer);
// 也可以使用：var packer = msgpack.packIO(&reader, &writer);

try packer.write(msgpack.Payload.uintToPayload(42));
reader = std.Io.Reader.fixed(writer.buffered());
const decoded = try packer.read(allocator);
defer decoded.free(allocator);
```

### 文件操作

```zig
const std = @import("std");
const msgpack = @import("msgpack");

pub fn main(init: std.process.Init) !void {
    const allocator = init.gpa;
    const io = init.io;
    const file = try std.Io.Dir.cwd().createFile(io, "data.msgpack", .{ .read = true });
    defer file.close(io);

    var reader_buf: [4096]u8 = undefined;
    var reader = file.reader(io, &reader_buf);
    var writer_buf: [4096]u8 = undefined;
    var writer = file.writer(io, &writer_buf);
    const encoder: msgpack.Encoder = .{ .writer = &writer.interface };
    const decoder: msgpack.Decoder = .{ .reader = &reader.interface };

    var payload = msgpack.Payload.mapPayload(allocator);
    defer payload.free(allocator);
    try payload.mapPut("消息", try msgpack.Payload.strToPayload("你好，MessagePack！", allocator));
    try encoder.write(payload);

    // 由应用程序显式刷新，再重置 reader 的逻辑位置。
    try writer.interface.flush();
    try reader.seekTo(0);
    const decoded = try decoder.read(allocator);
    defer decoded.free(allocator);
    const message = (try decoded.mapGet("消息")).?.str.value();
    std.debug.print("消息: {s}\n", .{message});
}
```

`Encoder.write` 成功时，输出仍可能留在缓冲区内。应用程序负责最后的
`writer.interface.flush()`，且刷新可能在编码成功之后独立失败。接口会传播
`error.WriteFailed`、`error.ReadFailed` 和 `error.EndOfStream`。文件读写的详细
错误保存在具体对象的 `reader.err` / `writer.err` 中；这些字段属于
`std.Io.File.Reader` / `std.Io.File.Writer`，而不是它们的 `.interface`。

### 自定义回调 I/O

`Pack` 和 `PackWithLimits` 继续作为独立的泛型 API 支持自定义读写回调。
`Pack` 使用默认解析限制，`PackWithLimits` 在编译期接收限制。每次回调必须完整
处理所请求的字段，或返回错误；不足长度的传输不会自动重试。

```zig
const std = @import("std");
const msgpack = @import("msgpack");

pub fn main() !void {
    const allocator = std.heap.page_allocator;
    var buffer: [1024]u8 = undefined;

    // 为基于回调的 Pack API 使用内存流适配器
    const compat = msgpack.compat;
    var write_buffer = compat.fixedBufferStream(&buffer);
    var read_buffer = compat.fixedBufferStream(buffer[0..0]);

    const BufferType = compat.BufferStream;
    var packer = msgpack.Pack(
        *BufferType, *BufferType,
        BufferType.WriteError, BufferType.ReadError,
        BufferType.write, BufferType.read,
    ).init(&write_buffer, &read_buffer);

    // 创建和编码数据
    var map = msgpack.Payload.mapPayload(allocator);
    defer map.free(allocator);
    try map.mapPut("姓名", try msgpack.Payload.strToPayload("小明", allocator));
    try map.mapPut("年龄", msgpack.Payload.uintToPayload(25));
    try packer.write(map);

    // 解码
    read_buffer = compat.fixedBufferStream(buffer[0..write_buffer.pos]);
    const decoded = try packer.read(allocator);
    defer decoded.free(allocator);

    const name = (try decoded.mapGet("姓名")).?.str.value();
    const age = (try decoded.mapGet("年龄")).?.uint;
    std.debug.print("姓名: {s}, 年龄: {d}\n", .{ name, age });
}
```

### 数据类型

```zig
// 基础类型
const nil_val = msgpack.Payload.nilToPayload();
const bool_val = msgpack.Payload.boolToPayload(true);
const int_val = msgpack.Payload.intToPayload(-42);
const uint_val = msgpack.Payload.uintToPayload(42);
const float_val = msgpack.Payload.floatToPayload(3.14);

// 字符串和二进制数据
const str_val = try msgpack.Payload.strToPayload("你好", allocator);
const bin_val = try msgpack.Payload.binToPayload(&[_]u8{1, 2, 3}, allocator);

// 数组
var arr = try msgpack.Payload.arrPayload(2, allocator);
try arr.setArrElement(0, msgpack.Payload.intToPayload(1));
try arr.setArrElement(1, msgpack.Payload.intToPayload(2));

// 扩展类型
const ext_val = try msgpack.Payload.extToPayload(5, &[_]u8{0xaa, 0xbb}, allocator);

// 使用字符串键的 Map（向后兼容）
var map = msgpack.Payload.mapPayload(allocator);
try map.mapPut("键1", msgpack.Payload.intToPayload(42));

// 使用任意类型键的 Map（新特性）
var generic_map = msgpack.Payload.mapPayload(allocator);
try generic_map.mapPutGeneric(msgpack.Payload.intToPayload(1), msgpack.Payload.strToPayload("值1", allocator));
try generic_map.mapPutGeneric(msgpack.Payload.boolToPayload(true), msgpack.Payload.strToPayload("真值", allocator));
```

### 使用组织化的常量

库提供了语义化的常量结构，提高代码清晰度：

```zig
// MessagePack 格式限制
const max_fixstr = msgpack.FixLimits.STR_LEN_MAX;  // 31
const max_fixarray = msgpack.FixLimits.ARRAY_LEN_MAX;  // 15

// 整数边界
const uint8_max = msgpack.IntBounds.UINT8_MAX;  // 0xff
const int8_min = msgpack.IntBounds.INT8_MIN;  // -128

// 固定扩展类型长度
const ext4_len = msgpack.FixExtLen.EXT4;  // 4

// 时间戳常量
const ts_type = msgpack.TimestampExt.TYPE_ID;  // -1
const ts32_len = msgpack.TimestampExt.FORMAT32_LEN;  // 4
const max_nano = msgpack.TimestampExt.NANOSECONDS_MAX;  // 999_999_999

// 标记基础值
const fixarray_base = msgpack.MarkerBase.FIXARRAY;  // 0x90
const fixstr_mask = msgpack.MarkerBase.FIXSTR_LEN_MASK;  // 0x1f
```

### 时间戳用法

```zig
// 创建时间戳
const ts1 = msgpack.Payload.timestampFromSeconds(1234567890);
const ts2 = msgpack.Payload.timestampToPayload(1234567890, 123456789);

// 写入和读取时间戳
try packer.write(ts2);
read_buffer.pos = 0;
const decoded_ts = try packer.read(allocator);
defer decoded_ts.free(allocator);

std.debug.print("时间戳: {}秒 + {}纳秒\n",
    .{ decoded_ts.timestamp.seconds, decoded_ts.timestamp.nanoseconds });
std.debug.print("浮点数形式: {d}\n", .{ decoded_ts.timestamp.toFloat() });
```

### 错误处理

解码时，保留标记 `0xc1` 会返回 `MsgPackError.TypeMarkerReading`，包括数组元素和
map 的键、值位置。只有 `0xc0` 表示 `nil`。此限制仅针对类型标记，不影响数据内容
或长度字段中的同值字节。

```zig
// 类型转换与错误处理
const int_payload = msgpack.Payload.intToPayload(-42);
const uint_result = int_payload.getUint() catch |err| switch (err) {
    msgpack.MsgPackError.InvalidType => {
        std.debug.print("无法将负数转换为无符号整数\n", .{});
        return;
    },
    else => return err,
};

// 严格类型转换（无自动转换）
const strict_int = payload.asInt() catch |err| {
    // 只接受 .int 类型，即使 .uint 值适合也会拒绝
    return err;
};

// 类型检查
if (payload.isNil()) {
    std.debug.print("值是 nil\n", .{});
}
if (payload.isNumber()) {
    std.debug.print("值是数字（int/uint/float）\n", .{});
}
if (payload.isInteger()) {
    std.debug.print("值是整数（int/uint）\n", .{});
}
```

### 安全特性（解析不可信数据）

本库包含可配置的安全限制，用于防护恶意或损坏的 MessagePack 数据：

```zig
// 默认限制（推荐用于大多数场景）
const decoder: msgpack.Decoder = .{ .reader = &reader };
// 自动防护：
// - 深度嵌套攻击（最大 1000 层）
// - 大数组/Map 攻击（最大 100 万元素）
// - 内存耗尽（最大 100MB 字符串）

// 可在运行时传入更严格的解码限制。
const limits: msgpack.ParseLimits = .{
        .max_depth = 50,                      // 限制嵌套到 50 层
        .max_array_length = 10_000,           // 最大 1 万个数组元素
        .max_map_size = 10_000,               // 最大 1 万个 map 键值对
        .max_string_length = 1024 * 1024,     // 最大 1MB 字符串
        .max_bin_length = 1024 * 1024,        // 最大 1MB 二进制数据
        .max_ext_length = 512 * 1024,         // 最大 512KB 扩展类型数据
};
const strict_decoder: msgpack.Decoder = .{ .reader = &reader, .limits = limits };

// 自定义回调 API 则在编译期接收限制。
const StrictPacker = msgpack.PackWithLimits(
    *Writer, *Reader,
    Writer.Error, Reader.Error,
    Writer.write, Reader.read,
    limits,
);
```

**安全保证**:

- ✅ **永不崩溃** - 任何畸形或恶意输入都不会导致崩溃
- ✅ **无栈溢出** - 无论嵌套深度如何（迭代式解析器）
- ✅ **内存可控** - 通过可配置限制控制内存使用
- ✅ **快速拒绝** - 无效数据被立即拒绝（无资源耗尽）

可能的安全错误：

```zig
msgpack.MsgPackError.MaxDepthExceeded    // 嵌套过深
msgpack.MsgPackError.ArrayTooLarge       // 数组声称过多元素
msgpack.MsgPackError.MapTooLarge         // Map 声称过多键值对
msgpack.MsgPackError.StringTooLong       // 字符串过长
msgpack.MsgPackError.BinDataLengthTooLong // 二进制数据过大
msgpack.MsgPackError.ExtDataTooLarge     // 扩展类型数据过大
```

## API 概览

- **`msgpack.Encoder`**: 借用 `*std.Io.Writer`；`write(payload)` 不需要分配器，也不隐式刷新；`writeInt` / `writeUint` / `writeBool` / `writeFloat` 写入单个标量。
- **`msgpack.Decoder`**: 借用 `*std.Io.Reader`；`read(allocator)` 读取一个由调用方拥有的 payload，支持运行时 `.limits`，省略时各字段均采用默认值。`readInt` / `readUint` / `readBool` / `readFloat` 无需分配器即可解码单个标量。
- **`msgpack.PackerIO`**: 双向标准 I/O 编解码器；保留原有 `init(reader, writer)`、`write(payload)` 和 `read(allocator)` API。
- **`msgpack.packIO`**: 等价于 `PackerIO.init` 的便捷构造函数。
- **`msgpack.Pack`**: 基于泛型回调的编码器/解码器，使用默认解析限制。
- **`msgpack.PackWithLimits`**: 基于泛型回调的编码器/解码器，在编译期接收解析限制。
- **`msgpack.Payload`**: 表示任何 MessagePack 类型的联合体。提供创建和与不同数据类型交互的方法（例如 `mapPayload`、`strToPayload`、`mapGet`）。
- **`msgpack.EXT`**: 扩展类型值；`decodeInt` / `decodeUint` / `decodeBool` / `decodeFloat` 读取标量数据体，`extFromInt` / `extFromUint` / `extFromBool` / `extFromFloat` 将标量编码到调用方拥有的缓冲区。
- **`msgpack.ParseLimits`**: 解析器安全限制的配置结构体。
- **常量结构体**: `FixLimits`、`IntBounds`、`FixExtLen`、`TimestampExt`、`MarkerBase` - 组织化的常量，提高代码清晰度；`MAX_SCALAR_LEN` 是单个标量的最大编码长度。

### 类型转换方法

**宽松转换**（允许类型转换）：
- `getInt()` - uint 可以转换为 i64（如果在范围内）
- `getUint()` - 正数 int 可以转换为 u64

**严格转换**（不允许类型转换）：
- `asInt()`、`asUint()`、`asFloat()`、`asBool()`、`asStr()`、`asBin()`

**类型检查**：
- `isNil()`、`isNumber()`、`isInteger()`

### Map 操作

**字符串键**（向后兼容）：
- `mapPut(key: []const u8, value: Payload)`
- `mapGet(key: []const u8) ?Payload`

**泛型键**（任意 Payload 类型）：
- `mapPutGeneric(key: Payload, value: Payload)`
- `mapGetGeneric(key: Payload) ?Payload`

**所有权转移**：
- `fetchRemove(key: Payload) ?KeyValuePair` - 删除条目并把存储的 key 和 value 交给调用方

### 所有权模型

一个 payload 及其内部所有嵌套值都使用同一个分配器分配，即解码器或构造函数
收到的那个分配器。这是稳定保证：

- 标量（`nil`、`bool`、`int`、`uint`、`float`、`timestamp`）不拥有堆内存。
- `str`、`bin` 和 `ext` 各自恰好拥有一段字节切片。
- `arr` 恰好拥有其元素切片。
- `map` 拥有哈希表以及表中存储的 key/value payload。

`Payload.free(allocator)` 释放整棵树。如果只需要保留树的一部分（例如把 RPC
信封中的元素交给调用方），请先把子节点摘出来：

```zig
// 信封：[type, msgid, method, params]
var frame = try decoder.read(allocator);
defer frame.free(allocator); // 被摘走的槽位已是 nil，这里始终安全。

const params = try frame.take(3);
defer params.free(allocator);
const method = try frame.take(2);
defer method.free(allocator);
// frame 仍然拥有 type 和 msgid；frame.free 会释放它们。
```

- `Payload.take(index) !Payload` 摘走一个数组元素，并把该位置替换为 `.nil`。
- `Map.fetchRemove(key) ?KeyValuePair` 删除一个 map 条目，同时返回存储的 key 和 value。
- `Payload.freeShallow(allocator)` 只释放节点自身的存储（字符串/二进制字节、
  数组切片或 map 哈希表），不碰子节点，然后把 payload 重置为 `.nil`。在摘走需要
  保留的子节点之后使用它即可释放剩余的外壳。

## 实现说明

### 安全架构

本库使用**迭代式解析器**（非递归）提供强大的安全保证：

**迭代式解析**：

- 解析器使用显式栈（堆上）而非递归函数调用
- 栈深度恒定，与输入嵌套深度无关
- 完全防止栈溢出攻击

**安全限制**：

- fixstr、str8、str16、str32 均在分配字符串内存、读取正文**之前**检查长度。
- 超限字符串返回 `StringTooLong`；此时仅消费了类型标记和长度前缀，正文尚未读取。
- 可配置限制允许针对特定环境调整（嵌入式、服务器等）

**内存安全**：

- `Payload.free(allocator)` 无需分配新内存或递归即可释放其拥有的数据，即使分配器已耗尽也能完成清理。
- 所有错误路径包含完整清理（`errdefer` + `cleanupParseStack`）
- 零内存泄漏（测试中由 GPA 验证）
- 可安全解析来自网络、文件或用户输入的不可信数据

### Zig 0.16 和 0.17 兼容性

两个受支持版本均直接使用 `std.Io.Reader` / `std.Io.Writer`，以及显式传入分配器的
`std.ArrayList` 方法。旧编译器的兼容分支已移除。

`src/compat.zig` 仍保留 `BufferStream` 和 `fixedBufferStream`，作为基于回调的 `Pack`
API 的内存流适配器。它们在 Zig 0.16.0 和 0.17.0 上使用相同实现，不提供旧编译器支持。

最低支持版本仍为 Zig `0.16.0`。CI 固定测试 Zig `0.16.0` 和 `0.17.0` 两个稳定版本。代码格式检查仍固定使用 Zig `0.16.0`，以保持与最低支持编译器的兼容性。

## 测试

要运行此库的单元测试，请使用以下命令：

```sh
zig build test

# 获取更详细的测试输出
zig build test --summary all
```

综合测试套件包括：

- **87 个测试** 覆盖所有功能
- **恶意数据测试**：验证针对精心构造的攻击（数十亿元素数组、极端嵌套等）的防护
- **模糊测试**：随机输入验证，确保任意数据都不会崩溃
- **大数据测试**：1000+ 元素的数组、500+ 键值对的 map
- **内存安全**：严格分配器测试验证零泄漏

## 性能基准测试

运行性能基准测试：

```sh
# 运行基准测试（默认构建模式）
zig build bench

# 使用优化模式运行以获得准确的性能测量结果
zig build bench -Doptimize=ReleaseFast
```

基准测试套件包括：

- 基本类型（nil、bool、整数、浮点数）
- 不同大小的字符串和二进制数据
- 数组和映射表（小型、中型、大型）
- 扩展类型和时间戳
- 嵌套结构和混合类型载荷

输出提供每个操作的吞吐量（ops/sec）和延迟（ns/op）指标。

## 性能

本库在所有支持的平台上都经过深度性能优化。优化是架构感知的，在编译时自动适应您的目标平台。

### 优化特性

1. **CPU 缓存预取**
   - 平台特定的预取指令（x86: `PREFETCH*`，ARM: `PRFM`）
   - 智能预取 ≥256 字节的容器数据
   - 多级缓存提示（L1/L2/L3）实现最佳缓存利用
   - 非时序数据访问的流式预取

2. **SIMD 操作**
   - 自动检测可用的 SIMD 特性（AVX-512、AVX2、SSE2、NEON）
   - 向量化字符串比较（16-64 字节块）
   - 向量化内存拷贝与对齐优化
   - 向量化字节序转换（大端 ↔ 小端）
   - 批量整数数组转换（u32/u64）

3. **内存对齐优化**
   - 自动对齐检测和快速路径选择
   - 支持类型的对齐内存读写
   - 更好 SIMD 性能的内存对齐预处理
   - 大数据拷贝优化（≥64 字节）

4. **分支预测优化**
   - 常见情况的热路径注解
   - O(1) 标记字节转换的查找表（256 项预计算表）
   - 使用 switch 表达式而非 if-else 链（跳转表优化）
   - 优化的错误处理路径

5. **基于 HashMap 的 Map**
   - O(1) 平均情况的键查找（vs O(n) 线性搜索）
   - 高效的哈希函数与深度限制
   - 支持任意 Payload 类型作为键
   - `getOrPut` 优化（单次哈希计算）

### 性能特征

相对于基线实现的测量性能提升：

| 操作类型                  | 性能提升    | 吞吐量                   | 关键优化                                  |
| ------------------------- | ----------- | ------------------------ | ----------------------------------------- |
| 小型/简单数据             | 5-10%       | ~2000万 次操作/秒        | 分支预测、查找表                          |
| 大字符串（≥256B）         | 15-25%      | ~2-5 GB/秒               | 预取、SIMD 比较                           |
| 大二进制（≥256B）         | 15-25%      | ~3-6 GB/秒               | 预取、SIMD memcpy                         |
| 整数数组（100+）          | 10-20%      | ~50-100万 数组/秒        | 批量转换、预取                            |
| Map 查找（100+ 键）       | 50-90%      | ~500-1000万 查找/秒      | HashMap O(1) vs 线性 O(n)                 |
| 嵌套结构                  | 8-15%       | ~10-50万 结构/秒         | 组合优化                                  |
| 混合类型数据              | 10-15%      | 根据数据变化             | 自适应优化                                |

> **注意**: 性能因平台、CPU 型号、数据大小和编译器优化级别（`ReleaseFast` vs `ReleaseSafe`）而异。
> 测量数据基于现代 CPU（Intel Core i7/i9、Apple M1/M2、AMD Ryzen）。

### 平台特定优化

| 平台 | SIMD 特性 | 预取指令 | 字符串比较 | 内存拷贝 |
|----------|---------------|----------------------|-------------------|-------------|
| **x86_64 (AVX-512)** | 512 位向量 | `PREFETCHT0/1/2/NTA` | 64 字节块 | 64 字节块 |
| **x86_64 (AVX2)** | 256 位向量 | `PREFETCHT0/1/2/NTA` | 32 字节块 | 32 字节块 |
| **x86_64 (SSE2)** | 128 位向量 | `PREFETCHT0/1/2/NTA` | 16 字节块 | 16 字节块 |
| **ARM64 (NEON)** | 128 位向量 | `PRFM PLD/PST` | 16 字节块 | 16 字节块 |
| **其他** | 标量回退 | 无预取 | 标准 `memcmp` | 标准 `memcpy` |

所有优化都是**编译时检测**的，零运行时开销。库自动使用目标平台的最佳可用特性。

### 运行性能测试

```sh
# 标准基准测试套件
zig build bench -Doptimize=ReleaseFast

# 示例输出：
# 基准测试名称                             | 迭代次数   | ns/操作  | 操作/秒
# ------------------------------------------------------------------------
# Nil 写入                                 |  1000000   |       45 |  22222222
# 小整数写入                               |  1000000   |       52 |  19230769
# 大字符串写入（1KB）                      |   100000   |     1250 |    800000
# Map 查找（100 键）                       |   500000   |      180 |   5555555
```

## 文档

要生成此库的文档：

```sh
zig build docs
```

## 贡献

欢迎贡献！请随时提出问题或提交拉取请求。

## 相关项目

- [getty-msgpack](https://git.mzte.de/LordMZTE/getty-msgpack)
- [znvim](https://github.com/jinzhongjia/znvim)

## 许可证

此项目在 MIT 许可证下许可。详情请参阅 [LICENSE](LICENSE) 文件。
