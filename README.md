Windows端串流软件
| 选型 | 方案 | 说明 |
| :--- | :--- | :--- |
| 语言/构建 | C++ / MSVC / Visual Studio（`.sln` + `.vcxproj`），x64 Debug | Windows 独占，无跨平台考虑 |
| 传输框架 | **Microsoft NetworkDirect（ND）RDMA** | `ndspi.h`、`IND2Adapter`、`IND2QueuePair` 这一套，微软的 RDMA 用户态 API |
| 辅助库 | `ndutil/`（微软 ND 官方示例工具库） | `ndsupport.h`、`ndaddr.h`、`ndprov.h`、`ndfrmwrk.h`，保留着 MIT 版权头 |
| 数据传输模型 | **单边 RDMA Write（`ND_MR_FLAG_ALLOW_REMOTE_WRITE`）** | 服务端注册内存给对端直接写，绕过内核与 CPU 拷贝 |
| 异步 I/O | `OVERLAPPED` + `ND_PENDING` + `GetOverlappedResult`，`CreateOverlappedFile` | 典型的 Windows 重叠 I/O 模式，但实际都用了阻塞等待 |
| 控制面 | Winsock 2（`WSAStartup(2,2)`、`sockaddr_in`、`WSAStringToAddress`、`InetNtopW`） | 只用来解析和打印地址，真正的连接走 ND |
| 连接建立 | `IND2Listener::Bind` / `Listen` → `GetConnectionRequest` → `Accept` | 私有数据（private data）里带窗口元信息 |
| 元数据结构 | `Window{id, title, width, height, pixel_count}`、`RemoteFrameRegion{token, address}` | 前者描述要采的窗口，后者是远端内存句柄 |
| 像素格式 | 每像素 3 字节（`pixel_count * 3`），即 24bpp 打包 RGB | 无压缩、无编码 |
| 进程入口 | `launcher.cpp`，`-s` / `-c` 切换角色，`NdStartup` / `NdCleanup` | 单可执行文件双角色 |

## 原理

1. 客户端（采集端）列出窗口，把 `Window` 结构塞进 ND 私有数据，发起连接。
2. 服务端 `GetConnectionRequest` 收到后取出 `Window`，按 `pixel_count * 3` 分配缓冲区，`CreateMemoryRegion` 注册并开放远端写权限。
3. 服务端建 `IND2CompletionQueue` 和 `IND2QueuePair`，把 `{token = GetRemoteToken(), address = 缓冲地址}` 通过 `Accept` 的私有数据回给客户端。
4. 客户端拿到后，直接把整帧像素 **RDMA Write 到服务端内存**；服务端轮询完成队列即可拿帧显示。

核心优点是**零拷贝 + 内核旁路**：一帧 1080p 的 24bpp 原始数据约 5.9 MiB，60fps 就是约 373 MB/s。走 TCP 会吃掉大量 CPU，走 RDMA 才能把大块像素内存直接推过去。
选择 RDMA 而不是 H.264 编码，因为目标场景是**局域网内极低延迟、不介意带宽**（比如同机架的第二屏、采集卡替代、VR / 投屏实验），而不是广域网远程桌面。
