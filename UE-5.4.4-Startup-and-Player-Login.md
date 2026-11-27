# UE 5.4.4 引擎启动、玩家创建与联网登录

范围为 Windows 上的 UE 5.4.4，跟踪普通 C++ 游戏、Dedicated Server、Listen Server 和编辑器内 PIE。源码位置对应本机 `C:\UE\UnrealEngine-5.4.4-release`。在 VS Code 打开本文，按 **Ctrl+Shift+V** 查看 Mermaid 时序图、流程图和 UML 类图。链接中的行号对应这份源码。 [VS Code Markdown 预览](https://code.visualstudio.com/docs/languages/markdown#_mermaid-diagram-rendering)

如果你要做的是**先显示登录界面，验证账号后再进入服务器分配的地图和出生点**，可以直接读[登录实现](#6-先登录再进游戏服务器的实现)。对普通联网客户端，UE 5.4.4 的顺序是 **连上游戏服务器 → 获得地图 → 客户端加载地图 → 发送 Join → 服务器创建玩家的权威 Controller → 客户端绑定收到的 Controller**。玩家坐标由服务器用来生成 Pawn。

[进程启动和载图](#1-从-windows-进程到游戏世界) · [单机和生成玩家](#2-单机专服与监听服) · [远程连接与接管](#3-远程客户端加入权威服务器) · [编辑器和 PIE](#4-编辑器启动点-play-与对照) · [类图和 Lyra](#5-uml-与类的责任) · [客户端与服务端实现](#6-先登录再进游戏服务器的实现)

## 1. 从 Windows 进程到游戏世界

```mermaid
flowchart TD
    A["WinMain"] --> B["LaunchWindowsStartup → GuardedMain"]
    B --> C["FEngineLoop::PreInit<br/>初始化运行环境并加载模块"]
    C --> D{"以编辑器模式运行？"}
    D -->|游戏或专服| E["EngineInit → FEngineLoop::Init<br/>创建 UGameEngine"]
    D -->|编辑器| F["EditorInit → FEngineLoop::Init<br/>创建 UUnrealEdEngine"]
    E --> G["UGameEngine::Init<br/>创建 GameInstance<br/>有视口时创建 LocalPlayer"]
    F --> H["打开编辑器地图"]
    G --> I["UGameEngine::Start → UGameInstance::StartGameInstance"]
    I --> J{"Browse 的 URL"}
    J -->|本地地图| K["LoadMap → 初始化 World"]
    J -->|远程游戏端点| L["创建 PendingNetGame<br/>初始化连接"]
    H --> N["EngineTick → GEngine::Tick"]
    K --> N["EngineTick → GEngine::Tick"]
    L --> N
    N -->|有网络加入请求| O["TickWorldTravel<br/>接收地图并 LoadMap"]
    N -->|编辑器收到 Play 请求| M["PIE 实例创建或连接自己的 Play World"]
```

上图按职责展开。编辑器先进入主循环，点击 Play 后由后续 Tick 消费排队的 PIE 请求。游戏如果以远程地址启动，也需要靠后续 Tick 推进连接和地图加载。

1. **平台入口。** `WinMain` 进入 `LaunchWindowsStartup`，常规 Windows 路径经 `GuardedMainWrapper` 进入 `GuardedMain`。这层处理命令行和进程级异常边界。 [WinMain · LaunchWindows.cpp:296](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Windows/LaunchWindows.cpp#L296) · [GuardedMain · Launch.cpp:88](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Launch.cpp#L88)
2. **进程初始化。** `FEngineLoop::PreInit` 分别执行启动画面前后的初始化阶段。模块、配置和运行环境在这个阶段准备。随后 `GuardedMain` 按 `GIsEditor` 选择 `EditorInit` 或 `EngineInit`。 [PreInit · LaunchEngineLoop.cpp:4466](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4466) · [编辑器与游戏分支 · Launch.cpp:136](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Launch.cpp#L136)
3. **选择 Engine 对象。** `FEngineLoop::Init` 根据 Engine 配置加载游戏或编辑器的 Engine 类，给全局 `GEngine` 赋值，再调用 `GEngine->Init(this)` 与 `GEngine->Start()`。主循环中的 `EngineTick` 转发到 `FEngineLoop::Tick`，后者调用具体 Engine 的 `Tick`。 [Engine 创建 · LaunchEngineLoop.cpp:4804](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4804) · [Init 调用:4876](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4876) · [Start 调用:4919](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4919) · [Tick 调用:5915](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L5915)
4. **先有 GameInstance 和 LocalPlayer。** `UGameEngine::Init` 按 `UGameMapsSettings::GameInstanceClass` 构造实例。`InitializeStandalone` 创建 `FWorldContext` 与一个临时 `UWorld`，再调用 `UGameInstance::Init`。客户端视口随后通过 `SetupInitialLocalPlayer` 调用 `CreateInitialPlayer`，传给 `CreateLocalPlayer` 的最后一个参数为 `false`。此时已经有本机玩家对象，游戏地图里的正式 Controller 还没创建。Dedicated Server 的常规启动路径没有这个本机视口和初始 LocalPlayer。 [UGameEngine::Init · GameEngine.cpp:1106](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1106) · [InitializeStandalone · GameInstance.cpp:189](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L189) · [SetupInitialLocalPlayer · GameViewportClient.cpp:2429](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameViewportClient.cpp#L2429) · [CreateInitialPlayer · GameInstance.cpp:797](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L797)
5. **选择第一张地图或游戏端点。** `UGameEngine::Start` 调用 `UGameInstance::StartGameInstance`。它从默认配置和适用的命令行覆盖得到 `FURL`。独立的 Dedicated Server 使用 `ServerDefaultMap` 的默认值分支，客户端/单机通常使用 `GameDefaultMap`。本地地图 URL 进入 `LoadMap`，网络 URL 进入 PendingNetGame 分支。 [UGameEngine::Start · GameEngine.cpp:1218](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1218) · [StartGameInstance · GameInstance.cpp:599](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L599) · [默认地图选择 · EngineSettingsModule.cpp:89](UnrealEngine-5.4.4-release/Engine/Source/Runtime/EngineSettings/Private/EngineSettingsModule.cpp#L89) · [Browse 分支 · UnrealEngine.cpp:14667](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14667)

下文标为 **主干伪代码** 的代码块以本机 UE 5.4.4 实现为准，保留影响这条路径的调用顺序、条件和状态写入。省略平台旁支、统计、日志、断言和与当前场景无关的特殊分支。代码里的辅助步骤名用于说明被折叠的实现。项目接入代码位于第 6 节。

### GuardedMain、PreInit 和 Engine 实例化

`GuardedMain` 把进程级初始化和游戏世界初始化分开。只有 `EnginePreInit(CmdLine)` 成功才走到编辑器或游戏的 `Init`。完成初始化后，循环执行 `EngineTick`，它最终把每帧交给 `GEngine->Tick`。所以 `UGameInstance::StartGameInstance` 可以在连接还在等待时返回，下一帧照样能继续处理网络。 [GuardedMain 的分支和主循环 · Launch.cpp:136](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Launch.cpp#L136)

**主干伪代码**

```cpp
// GuardedMain
int Result = EnginePreInit(CommandLine);
if (Result != 0 || IsEngineExitRequested())
    return Result;

Result = GIsEditor ? EditorInit(GEngineLoop) : EngineInit();
while (!IsEngineExitRequested())
    EngineTick();
return Result;
```

两个 `PreInit` 阶段解决的是后面 `LoadClass` 和 UObject 创建所需的前置条件。前半段解析进程模式，执行 `AppInit`、加载基础模块并在适用平台初始化 RHI。后半段进入启动模块加载，包含项目/插件加载阶段和 UObject 类注册相关处理。到 `FEngineLoop::Init` 才根据 Engine 配置选择 UObject 派生类。编辑器把同一个实例赋给 `GEngine`、`GEditor`、`GUnrealEd`。[PreInit 两段调用 · LaunchEngineLoop.cpp:4466](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4466) · [AppInit 调用:2884](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L2884) · [RHIInit 调用:3249](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L3249) · [启动模块:3999](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L3999)

| PreInit 中读到的函数 | 它为后面哪一步提供前置条件 |
| --- | --- |
| `WinMain`、`LaunchWindowsStartup`、`GuardedMainWrapper` | Windows 入口把实例句柄与命令行交给平台启动。平台层选择如何包裹通用入口，以便进程级退出和异常能走 Windows 路径。世界仍要等 GameEngine 建立。 [平台入口 · LaunchWindows.cpp:296](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Windows/LaunchWindows.cpp#L296) · [Windows 启动层:180](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Windows/LaunchWindows.cpp#L180) · [包装层:108](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Windows/LaunchWindows.cpp#L108) |
| `PreInitPreStartupScreen`、`AppInit` | 前者按平台和运行方式准备核心系统。AppInit 调平台预初始化、设置工作目录、初始化配置系统，并加载适用的 EarliestPossible 项目和插件模块。后续 `GConfig->GetString(..., GEngineIni)` 才能直接读取 Engine 类名。 [启动前阶段 · LaunchEngineLoop.cpp:1879](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L1879) · [AppInit:6422](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L6422) · [初始化配置:6494](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L6494) |
| `PreInitPostStartupScreen`、`LoadStartupCoreModules`、`LoadStartupModules` | 在启动画面阶段继续加载核心运行模块和项目设施，并按 PreDefault、Default、PostDefault 分阶段加载项目与插件模块。任一阶段失败会结束当前 PreInit。完成这些步骤后，`Init` 才能按 Engine 类路径构造实例。 [启动后阶段 · LaunchEngineLoop.cpp:3513](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L3513) · [启动核心模块:4570](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4570) · [项目与插件的默认阶段:4725](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4725) |

### FEngineLoop::Init 怎样初始化整个引擎

游戏的 `EngineInit()` 和编辑器的 `EditorInit()` 都进入这里。在进入这个函数之前，PreInit 已经准备好配置、类注册和启动加载界面。这个函数创建 Engine 实例，让它建立运行环境，加载最后一批启动模块，再调用 `Start()`。编辑器在它返回后还有 `FUnrealEdMisc::OnInit()` 等工作，随后才回到外层主循环。 [游戏入口 · Launch.cpp:49](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Launch.cpp#L49) · [编辑器入口 · UnrealEdGlobals.cpp:98](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/UnrealEdGlobals.cpp#L98) · [FEngineLoop::Init · LaunchEngineLoop.cpp:4804](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4804)

#### 从配置里的类名创建 GEngine

1. **选类名。** `GIsEditor` 表示进程当前的运行模式。游戏和专服读 `GameEngine`，编辑器读 `UnrealEdEngine`。两者都在合并后的 `GEngineIni` 里读取 `[/Script/Engine.Engine]`。默认分别是 `/Script/Engine.GameEngine` 和 `/Script/UnrealEd.UnrealEdEngine`。所以编辑器可执行文件以游戏模式启动时也能进入游戏 Engine 分支。 [默认配置 · BaseEngine.ini:138](UnrealEngine-5.4.4-release/Engine/Config/BaseEngine.ini#L138) · [选择分支 · LaunchEngineLoop.cpp:4819](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4819)
2. **加载反射类。** `StaticLoadClass(BaseClass, nullptr, ClassPath)` 把配置里的路径解析成 `UClass*`，并检查它符合预期的继承关系。游戏要求 `UGameEngine` 或其派生类，编辑器要求 `UUnrealEdEngine` 或其派生类。加载失败或类型不符会在这里终止启动。返回的 `UClass` 是类本身的反射描述，下一行才创建实例。 [游戏类检查 · LaunchEngineLoop.cpp:4823](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4823) · [编辑器类检查:4834](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4834)
3. **创建实例并赋值。** `NewObject<UEngine>(GetTransientPackage(), EngineClass)` 把反射类写入构造参数的 Class，把 `/Engine/Transient` 写入 Outer。模板参数确定返回指针的静态类型，`EngineClass` 决定实例的实际类型。编辑器将同一个实例赋给 `GEngine`、`GEditor`、`GUnrealEd`，使通用运行时和编辑器代码都能通过相应接口访问它。 [构造参数 · UObjectGlobals.h:1726](UnrealEngine-5.4.4-release/Engine/Source/Runtime/CoreUObject/Public/UObject/UObjectGlobals.h#L1726) · [创建临时包 · Obj.cpp:5321](UnrealEngine-5.4.4-release/Engine/Source/Runtime/CoreUObject/Private/UObject/Obj.cpp#L5321) · [创建实例 · LaunchEngineLoop.cpp:4830](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4830)

从上一节的 `Outer` 关系看，`GEngine` 位于临时包下。从 GC 的引用关系看，引擎实例在下面的 `UEngine::Init()` 中显式调用 `AddToRoot()`，后续还通过受跟踪的引用关联 GameInstance 等对象。地图空间层级应从当前 `UWorld` 往下看。 [引擎加入 GC 根 · UnrealEngine.cpp:2016](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2016) · [GameInstance 引用 · GameEngine.h:37](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Engine/GameEngine.h#L37)

```mermaid
flowchart TD
    A["GuardedMain：检查 EnginePreInit 返回值"] --> B{"成功且未请求退出？"}
    B -->|否| Z["结束启动"]
    B -->|是| C{"GIsEditor"}
    C -->|游戏或专服| D["读 GameEngine 配置<br/>验证类继承 UGameEngine"]
    C -->|编辑器| E["读 UnrealEdEngine 配置<br/>验证类继承 UUnrealEdEngine"]
    D --> F{"StaticLoadClass 成功？"}
    E --> F
    F -->|否| Z
    F -->|是| G["在 /Engine/Transient 构造实例<br/>设置 GEngine 和适用的编辑器指针"]
    G --> H["交还已有启动窗口 → ParseCommandline → InitTime"]
    H --> I["GEngine 的虚函数 Init<br/>初始化 Engine；游戏侧准备 GameInstance 和视口"]
    I --> J["OnPostEngineInit → 建立适用的实例发现服务"]
    J --> K{"项目与插件的 PostEngineInit 模块均成功？"}
    K -->|否| L["请求退出并返回 1"]
    K -->|是| M["标记启动模块加载完成<br/>广播 OnAllModuleLoadingPhasesComplete"]
    M --> N["GEngine 的虚函数 Start<br/>游戏侧进入首图或发起远程连接"]
    N --> O["收尾启动画面 → 设置 GIsRunning"]
    O --> P["OnFEngineLoopInitComplete<br/>EndOfEngineInit 注册 → 返回 0"]
    P --> Q["外层进入 Tick<br/>编辑器先完成自己的后续初始化"]
```

#### GEngine 已经指向实例后，Init 还做什么

| 阶段 | 函数内部的工作 | 写入的状态或后续用途 |
| --- | --- | --- |
| 交还启动窗口 | MoviePlayer 与存在的 PreLoadScreenManager 尝试把已有主窗口交给游戏 | 主窗口有效且实例是 `UGameEngine` 时，把窗口赋给 `GameViewportWindow`。游戏 Engine 建视口时通过它判断是否要另建窗口。 [交接调用 · LaunchEngineLoop.cpp:4853](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4853) · [实际赋值 · DefaultGameMoviePlayer.cpp:295](UnrealEngine-5.4.4-release/Engine/Source/Runtime/MoviePlayer/Private/DefaultGameMoviePlayer.cpp#L295) · [PreLoadScreen 交接 · PreLoadScreenManager.cpp:595](UnrealEngine-5.4.4-release/Engine/Source/Runtime/PreLoadScreen/Private/PreLoadScreenManager.cpp#L595) |
| 准备 Engine 参数与计时 | 先调 `ParseCommandline()` 解析 Engine 层参数，再调 `InitTime()` | 从平台时钟设置 `FApp::CurrentTime`、保存 `LastFrameCycles`、清零 Tick 时间累计和上限初值。特定构建还可应用运行时间和固定帧率参数。这些是进程 Tick 的初值，World 有自己的时间状态。 [ParseCommandline · UnrealEngine.cpp:2859](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2859) · [InitTime · LaunchEngineLoop.cpp:4754](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4754) |
| 初始化实际 Engine | 虚函数调用 `GEngine->Init(this)` | 传进去的 `this` 是 `FEngineLoop`。基类保存这个指针并建立引擎公共能力。游戏派生类继续创建 GameInstance、初始 WorldContext，以及适用的视口和本机玩家。 [调用 · LaunchEngineLoop.cpp:4876](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4876) · [保存指针 · UnrealEngine.cpp:1992](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L1992) |
| 通知 Engine 实例就绪 | `FCoreDelegates::OnPostEngineInit.Broadcast()` | 此时 Engine 的 `Init()` 已返回。已经注册的监听器现在能访问初始化后的 Engine。它早于 `PostEngineInit` 模块加载，也早于 `Start()`。 [广播位置 · LaunchEngineLoop.cpp:4882](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4882) |
| 建立实例发现服务 | 平台支持多线程时，非 Commandlet 尝试启动 SessionService，然后建立 EngineService | 服务在引擎消息总线上注册实例发现等消息，供工具识别运行中的进程。游戏 World 的监听和客户端连接由后续 NetDriver 路径建立。 [创建服务 · LaunchEngineLoop.cpp:4887](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4887) · [消息端点 · EngineService.cpp:17](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/EngineService.cpp#L17) |
| 加载最后一阶段的模块 | 依次让项目与启用的插件加载 `ELoadingPhase::PostEngineInit` 模块 | 任一加载失败都会请求退出并返回 `1`。成功则写 `GEngineStartupModuleLoadingComplete = true`，广播 `OnAllModuleLoadingPhasesComplete`。 [加载和失败分支 · LaunchEngineLoop.cpp:4907](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4907) · [标志位与事件 · CoreGlobals.cpp:300](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Core/Private/Misc/CoreGlobals.cpp#L300) · [项目和插件的模块阶段配置](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-modules) |
| 启动运行 | 调 `GEngine->Start()` | 游戏的 `UGameEngine::Start` 进入 `GameInstance->StartGameInstance()`，从这里开始加载首图或发起远程连接。基类 `UEngine::Start` 为空，编辑器点 Play 后另有 PIE 入口。 [调用 · LaunchEngineLoop.cpp:4919](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4919) · [游戏实现 · GameEngine.cpp:1218](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1218) · [基类实现 · UnrealEngine.cpp:2236](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2236) |
| 结束启动阶段 | 收尾引擎加载画面或等待启动影片退出，设置 `GIsRunning`，广播 `OnFEngineLoopInitComplete`，执行 `EndOfEngineInit` 延迟注册 | 返回成功后外层能进入正常 Tick。远程启动的 pending 连接可能仍需后续 Tick，编辑器也可能还没有开始第一次 PIE。 [画面收尾 · LaunchEngineLoop.cpp:4924](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4924) · [运行标志:4971](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4971) · [最后的信号与返回:4994](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4994) |

**主干伪代码**

```cpp
// FEngineLoop::Init，省略进度 UI、平台与工具旁支
if (!GIsEditor)
{
    UClass* Class = ReadAndLoadEngineClass("GameEngine", UGameEngine::StaticClass());
    GEngine = NewObject<UEngine>(GetTransientPackage(), Class);
}
else
{
    UClass* Class = ReadAndLoadEngineClass("UnrealEdEngine", UUnrealEdEngine::StaticClass());
    GEngine = GEditor = GUnrealEd = NewObject<UUnrealEdEngine>(GetTransientPackage(), Class);
}

ReturnExistingLoadingWindowToGameIfPresent();
GEngine->ParseCommandline();
InitTime();
GEngine->Init(this);
FCoreDelegates::OnPostEngineInit.Broadcast();
StartInstanceDiscoveryServicesWhenSupported();

if (!LoadPostEngineInitProjectAndPluginModules())
{
    RequestEngineExit(TEXT("One or more modules failed PostEngineInit"));
    return 1;
}
SetEngineStartupModuleLoadingComplete();
GEngine->Start();
FinishActiveLoadingScreen();
GIsRunning = true;
FCoreDelegates::OnFEngineLoopInitComplete.Broadcast();
FDelayedAutoRegisterHelper::RunAndClearDelayedAutoRegisterDelegates(EDelayedRegisterRunPhase::EndOfEngineInit);
return 0;
```

`OnPostEngineInit` 对应 Engine 实例的初始化，`OnAllModuleLoadingPhasesComplete` 对应模块加载收尾，`OnFEngineLoopInitComplete` 对应引擎循环的启动收尾。若关心的是某个玩家何时能操作，继续追该 World 的 Controller 绑定和 Pawn 接管。 [生命周期委托 · CoreDelegates.h:203](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Core/Public/Misc/CoreDelegates.h#L203)

这一函数里的 `FScopedSlowTask(100)` 用 `10 → 60 → 30` 划分 Engine 创建及前期准备、实例初始化与完成通知、剩余启动工作。每次 `EnterProgressFrame` 先结算上一阶段，再预留接下来的权重。函数返回时进度作用域自动结束，实际初始化由各条调用同步执行。 [分配初始权重 · LaunchEngineLoop.cpp:4812](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4812) · [后两段权重:4872](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4872) · [进度更新 · SlowTask.cpp:183](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Core/Private/Misc/SlowTask.cpp#L183)

#### UEngine::Init 建立哪些公共能力

| 函数或成员 | 实现作用及后续使用 |
| --- | --- |
| `RegisterEngineElements`、`EngineLoop = InEngineLoop` | 保存外层循环的接口，注册引擎使用的元素类型。游戏和编辑器派生类都在这套基础上工作。 [公共初始化 · UnrealEngine.cpp:1986](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L1986) |
| `FURL::StaticInit`、`EngineSubsystemCollection.Initialize` | 为 URL 解析建立默认值，建立以 Engine 为归属的子系统集合，后续 Travel 和引擎级功能可以使用。 [初始化入口 · UnrealEngine.cpp:1992](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L1992) · [URL 默认值 · URL.cpp:24](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/URL.cpp#L24) |
| `AddToRoot`、`AddReferencedObjects` | 当前 Engine 实例加入 GC 根集合，随后绑定 GC 前回调。GC 收集引用时，Engine 遍历 `WorldList`，让每个 `FWorldContext` 报告它持有的引用。 [根注册 · UnrealEngine.cpp:2016](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2016) · [引用汇报:3511](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L3511) |
| `LoadConfig`、`InitializeObjectReferences` | 把配置应用到 Engine，解析默认材质等公共资源引用。编辑器分支还创建空的 `EWorldType::Editor` World，写到它的上下文和 `GWorld`。 [配置与资源 · UnrealEngine.cpp:2055](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2055) · [编辑器临时 World:2087](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2087) |
| `FNetworkVersion::SetProjectVersion` 与失败委托 | 为后续 Hello 的版本计算设项目版本，绑定网络、Travel 失败与延迟状态处理函数。此时建立的是公共错误处理，实际连接随 PendingNetGame 或 World 创建。 [设置版本 · UnrealEngine.cpp:2097](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2097) · [绑定委托:2128](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2128) |
| `InitializeAudioDeviceManager`、`FinishInitialLoading` | 建立 Engine 音频设备管理器，加载 MovieScene、LevelSequence 等适用模块，最后通知 AssetManager 完成首轮加载。之后派生类才继续它自己的初始化步骤。 [音频与模块 · UnrealEngine.cpp:2155](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2155) · [AssetManager:2175](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L2175) |

### UGameEngine::Init 怎样建立 GameInstance、视口和 LocalPlayer

**主干伪代码**

```cpp
// UGameEngine::Init
UEngine::Init(InEngineLoop);
GetGameUserSettings()->LoadSettings();
GetGameUserSettings()->ApplyNonResolutionSettings();
GameInstance = NewObject<UGameInstance>(this, ConfiguredGameInstanceClass);
GameInstance->InitializeStandalone();

if (GIsClient)
{
    GameViewport = NewObject<UGameViewportClient>(this, GameViewportClientClass);
    GameViewport->Init(*GameInstance->GetWorldContext(), GameInstance);
    GameInstance->GetWorldContext()->GameViewport = GameViewport;
    const bool ReuseWindow = GameViewportWindow.IsValid();
    if (!ReuseWindow)
        GameViewportWindow = CreateGameWindow();
    CreateGameViewport(GameViewport);
    if (!ReuseWindow)
        SwitchGameWindowToUseGameViewport();
    GameViewport->SetupInitialLocalPlayer(Error);
    UGameViewportClient::OnViewportCreated().Broadcast();
}
bIsInitialized = true;

// UGameInstance::InitializeStandalone
WorldContext = &Engine->CreateNewWorldContext(EWorldType::Game);
WorldContext->OwningGameInstance = this;
UWorld* Dummy = UWorld::CreateWorld(EWorldType::Game, false);
Dummy->SetGameInstance(this);
WorldContext->SetCurrentWorld(Dummy);
Init();
```

- `WorldContext` 由 Engine 创建，作为这条运行轨道的上下文。 `SetCurrentWorld` 会更新当前 World 与挂在上下文上的外部 World 指针。GameInstance 的 `GetWorld()` 每次通过这个上下文取当前值。普通 Travel 换的是 World，已有的 GameInstance 和 LocalPlayer 可以继续工作。 [FWorldContext::SetCurrentWorld · UnrealEngine.cpp:1470](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L1470) · [UGameInstance::GetWorld · GameInstance.cpp:86](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L86)
- `InitializeStandalone` 只是函数名，游戏进程的初始化与连接前的准备都能走它。临时 World 有 GameInstance 关联，给早期初始化提供上下文。`Init` 含 Blueprint `ReceiveInit`、OnlineSession 与子系统初始化。此时对实际游戏地图 Actor 的查找还要等地图加载。 [InitializeStandalone · GameInstance.cpp:189](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L189) · [Init · GameInstance.cpp:96](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L96)
- `SetupInitialLocalPlayer` 向 GameInstance 请求平台主用户的 LocalPlayer。 `CreateLocalPlayer` 检查重复的 PlatformUserId 和本机分屏容量，从 `Engine->LocalPlayerClass` 创建对象。 `AddLocalPlayer` 写入 `LocalPlayers`，调用 `PlayerAdded` 并通知视口。首个玩家传 `bSpawnPlayerController = false`，所以在这里观察到的稳定对象是本机用户槽位。运行时再加分屏玩家时，`true` 才会使权威世界直接生成玩家，或使联网客户端发 `SendSplitJoin`。 [CreateInitialPlayer · GameInstance.cpp:797](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L797) · [CreateLocalPlayer:811](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L811) · [AddLocalPlayer:916](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L916) · [PlayerAdded · LocalPlayer.cpp:241](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LocalPlayer.cpp#L241)

`UGameEngine::Init` 在调用基类后先加载用户设置，应用其中与分辨率无关的选项。随后从 `UGameMapsSettings::GameInstanceClass` 解析实际类，未配置或加载失败就用原生 `UGameInstance`。`UGameViewportClient` 的引用保存到 Engine 和 WorldContext。窗口是 `SWindow`，里面用 `SViewport` 显示游戏内容，`FSceneViewport` 则把 Slate 视口与 ViewportClient 的绘制和输入接起来。有窗口时，首个 LocalPlayer 建立成功后广播 `OnViewportCreated`，最后设置 `bIsInitialized`。 [用户设置与类选择 · GameEngine.cpp:1127](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1127) · [建立 SceneViewport:249](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L249) · [视口就绪:1202](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1202)

#### 初始化完成后，一帧怎样走到 World

| 函数 | 每帧负责的事 |
| --- | --- |
| `EngineTick`、`FEngineLoop::Tick` | 入口转发到全局循环。循环更新进程时间与帧率，处理一帧的系统工作，传入 DeltaTime 和 idle 条件执行 `GEngine->Tick`，之后还有延迟命令等帧尾工作。 [入口 · Launch.cpp:59](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/Launch.cpp#L59) · [时钟 · LaunchEngineLoop.cpp:5775](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L5775) · [Engine Tick:5915](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L5915) |
| `UGameEngine::Tick`、`TickWorldTravel` | 对符合条件的 WorldContext 先处理 Travel。Travel 可能替换当前 World，因此随后使用更新过的 `Context.World()` 进行世界 Tick。 [世界 Tick 循环 · GameEngine.cpp:1774](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1774) |
| `UWorld::Tick` | 以当前 World 为单位推进时间、网络与 Tick 调度。这个对象同时提供查找该场景的 Level、Actor 和组件所需的上下文。 [World Tick · LevelTick.cpp:1272](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LevelTick.cpp#L1272) |

#### UGameInstance::Init、OnStart 和子系统分别什么时候运行

`UGameInstance::Init` 首先调用 Blueprint 的 `ReceiveInit`。常规进程里，随后从 `GetOnlineSessionClass` 创建 `UOnlineSession`，让它注册在线委托，再根据进程角色绑定游戏需要的输入设备与网络事件。直到函数尾部才调用 `SubsystemCollection.Initialize(this)`。所以 Blueprint 的 `ReceiveInit` 若要读整个子系统集合，时机需要按该类的初始化顺序安排。子系统集合负责选出适用的类、构造实例、记录它们，再调用各自的 `Initialize`。 [GameInstance::Init · GameInstance.cpp:96](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L96) · [初始化子系统集合 · SubsystemCollection.cpp:105](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Subsystems/SubsystemCollection.cpp#L105) · [单个子系统的安装:232](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Subsystems/SubsystemCollection.cpp#L232)

`BroadcastOnStart` 先发送全局 `FWorldDelegates::OnStartGameInstance`，再调用 GameInstance 的 `OnStart`。运行时通常从初次 `Browse` 返回后触发，即使 Browse 返回网络 Pending 也可能已触发。PIE 的 `StartPlayInEditorGameInstance` 在进入远程连接或权威 World 启动分支前就会广播。把跨图服务放到 GameInstance 初始化，把依赖正式角色的逻辑留到角色生命周期信号，能覆盖这几种不同的时序。 [BroadcastOnStart · GameInstance.cpp:701](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L701) · [PIE 广播位置:409](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L409)

### StartGameInstance、FURL 和 Browse 怎样分流

`StartGameInstance` 先从 `DefaultPlayer` 小节读入默认 URL 选项，再用启动参数或默认地图与 `LocalMapOptions` 拼成目的 URL。构造用 `TRAVEL_Partial`，允许从基准 URL 借用普通选项，但目的主机和地图要按这次输入解析。无效地图可以进入默认地图的失败恢复分支。网络地址返回 `Pending` 时，启动函数可以广播 `OnStart`，它早于后续的网络 Join。 [StartGameInstance · GameInstance.cpp:599](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L599) · [选择和使用启动 URL:643](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L643) · [BroadcastOnStart:701](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L701)

| FURL 的成员 | 读实现时关注什么 |
| --- | --- |
| `Protocol`、`Host`、`Port` | 解释本地地图和远程网络地址的分流。 `IsLocalInternal()` 要求内部协议且没有远程 Host |
| `Map`、`Portal` | Map 在地图 Travel 中指关卡包，Portal 是可传给 GameMode 的起点标签。游戏网关的区域 ID 应在服务端解析成关卡包或检查点 |
| `Op` | `?key=value` 选项数组，由 `FURL::AddOption` 合并同名选项。按项目的登录协议读取选项时，输入仍来自网络，需要校验 |
| TravelType | Absolute 从默认值和这次输入开始。Partial 从基准继承允许保留的选项。Relative 还继承基准的协议、主机、地图、端口和 Portal，再应用新输入 |

源码分别看 [FURL 构造函数 · URL.cpp:131](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/URL.cpp#L131) · [IsLocalInternal:640](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/URL.cpp#L640) · [AddOption:645](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/URL.cpp#L645)

**主干伪代码**

```cpp
// UEngine::Browse，省略关闭、恢复和其他 URL 分支
Context.TravelURL.Reset();
if (!URL.Valid)
    return Failure;

if (URL.IsLocalInternal())
    return LoadMap(Context, URL, nullptr, Error) ? Success : Failure;

if (URL.IsInternal() && GIsClient)
{
    CancelPreviousPendingConnectionIfAny(Context);
    ShutDownOldGameplayDriverIfRequired(Context);
    Context.PendingNetGame = NewObject<UPendingNetGame>();
    Context.PendingNetGame->Initialize(URL);
    Context.PendingNetGame->InitNetDriver();
    return PendingDriverExists(Context) ? Pending : Failure;
}
return Failure;
```

`Browse` 消费的是一次 Travel 请求。返回 `Success` 表示同步加载返回成功，`Pending` 表示已有临时连接对象可让引擎继续推进。在 `Pending` 情况下，地图包还要经过服务器 Welcome 与后续 LoadMap。需要在 UI 保留“正在连接”和“正在等角色”两个状态时，要从这里开始区分。 [Browse 清理请求 · UnrealEngine.cpp:14532](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14532) · [本地与联网分支:14667](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14667)

### 地图加载到 BeginPlay 的公共骨架

进入新世界时，`UEngine::LoadMap` 处理旧世界清理、地图包和当前 World 的切换。如果是联网客户端的 pending travel，`MovePendingLevel` 会先把已建立的 NetDriver 移到新 World。然后 `SetGameMode` 只在非 `NM_Client` 的世界创建权威 GameMode。运行时本地加载走到 Listen 条件时，专服或者带 `?listen` 的游戏启动 NetDriver 监听。随后是 `InitializeActorsForPlay`，遍历现有 LocalPlayer 调用 `SpawnPlayActor`，再调用 `UWorld::BeginPlay`。 [LoadMap · UnrealEngine.cpp:14956](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14956) · [接管 NetDriver 与 Listen 条件:15409](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15409) · [初始化 Actor、玩家及 BeginPlay:15491](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15491)

`UGameInstance::CreateGameModeForURL` 负责解析 GameMode 类，来源包括 URL 的 `game`、World Settings 的覆盖以及项目配置。GameMode 在初始化中准备 GameSession，组件初始化时建立 GameState。权威世界由 `GameMode::StartPlay` 驱动 `GameState::HandleBeginPlay` 和 `WorldSettings::NotifyBeginPlay`。在远程客户端，`GameState::OnRep_ReplicatedHasBegunPlay` 提供游戏开始的同步路径。**地图加载完成、Actor 的 BeginPlay、Controller 到达和 Pawn 可用是四个观察点**，UI 应按自己真正依赖的条件推进。 [GameMode 类选择 · GameInstance.cpp:1476](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L1476) · [SetGameMode · World.cpp:5101](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L5101) · [GameMode 初始化 · GameModeBase.cpp:81](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L81) · [StartPlay:203](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L203) · [客户端 BeginPlay 同步 · GameStateBase.cpp:214](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameStateBase.cpp#L214)

### LoadMap 哪些对象被丢弃，哪些被接到新世界

```mermaid
flowchart TD
    A["LoadMap 收到 WorldContext、URL，以及可选 Pending"] --> B["广播 PreLoadMap<br/>让资源与界面系统准备切换"]
    B --> C{"上下文已有旧 World？"}
    C -->|有| D["BeginTearingDown<br/>关闭旧 World 的驱动与流送"]
    D --> E["清除本机玩家引用的旧 Pawn 和 PC<br/>CleanupWorld → 清空 CurrentWorld"]
    C -->|无| F{"目标地图包已在内存？"}
    E --> F
    F -->|有| G["复用包引用"]
    F -->|无| H["LoadPackage"]
    G --> I["查找 UWorld 或跟随 World Redirector"]
    H --> I
    I --> J{"拿到有效 World？"}
    J -->|否| X["返回 false，填写 Error<br/>由 Browse 或 TickWorldTravel 处理恢复"]
    J -->|是| K["如需 PIE 实例化，复制或重命名 World"]
    K --> L["SetGameInstance → SetCurrentWorld<br/>必要时执行 InitWorld"]
    L --> M{"存在 PendingNetGame？"}
    M -->|是| N["MovePendingLevel<br/>接管同一 NetDriver 和连接"]
    M -->|否| O["保留本地载图分支"]
    N --> P["SetGameMode<br/>远程客户端跳过权威规则创建"]
    O --> P
    P --> Q{"非 Pending 且应监听？"}
    Q -->|是| R["UWorld::Listen<br/>创建并启动 GameNetDriver"]
    Q -->|否| S["准备流送、AI 和关卡 Actor"]
    R --> S
    S --> T["InitializeActorsForPlay<br/>注册组件、InitGame、RouteActorInitialize"]
    T --> U["写 LastURL 和适用的 LastRemoteURL"]
    U --> V["有 LocalPlayer 时逐个 SpawnPlayActor<br/>本地正式 PC 或远程占位 PC"]
    V --> W["BeginPlay → PostLoadMapWithWorld<br/>返回 true"]
```

**主干伪代码**

```cpp
// UEngine::LoadMap 的普通非无缝路径
PreLoadMapWithContext.Broadcast(Context, URL.Map);

if (UWorld* Old = Context.World())
{
    ShutdownWorldNetDriver(Old);
    FlushOldLevelStreaming(Old);
    DestroyLocalControllersAndTheirPawnsFromOldWorld(Old);
    Old->CleanupWorld();
    Context.SetCurrentWorld(nullptr);
}

UPackage* Package = FindOrLoadMapPackage(URL.Map);
UWorld* NewWorld = FindWorldInPackageOrFollowRedirector(Package);
if (!NewWorld)
    return false;

NewWorld = PreparePIEWorldIfRequired(NewWorld, Context);
NewWorld->SetGameInstance(Context.OwningGameInstance);
GWorld = NewWorld;
Context.SetCurrentWorld(NewWorld);
InitializeNewWorldIfNeeded(NewWorld);

if (Pending)
    MovePendingLevel(Context);

NewWorld->SetGameMode(URL);
if (!Pending && (!GIsClient || URL.HasOption(TEXT("Listen"))))
    NewWorld->Listen(URL);

PrepareStreamingAndAISystem(NewWorld);
NewWorld->InitializeActorsForPlay(URL, /*bResetTime=*/true, Components);
Context.LastURL = URL;
if (Pending)
    Context.LastRemoteURL = URL;

for (ULocalPlayer* LocalPlayer : ContextLocalPlayers)
    LocalPlayer->SpawnPlayActor(URL.ToString(), Error, NewWorld);

NewWorld->BeginPlay();
PostLoadMapWithWorld.Broadcast(NewWorld);
return true;
```

1. **旧世界。** 逐个销毁仍属于旧 World 的本机 Controller 和它控制的 Pawn，随后清理世界、解除当前世界指针。登录界面的 World、PC、Widget 关联都可能在这里结束。需要跨图的登录状态保留在 GameInstance 或其子系统。 `CleanupWorld` 还负责清理更广的世界资源。 [旧世界网络与流送 · UnrealEngine.cpp:15098](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15098) · [清理 LocalPlayer 的旧 Actor:15116](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15116) · [CleanupWorld:15143](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15143)
2. **加载包和找 World。** 引擎可以先复用已加载的包，找不到才 `LoadPackage`。包中需要能够找到 `UWorld` 或可跟随的 World redirector。PIE 会在这个过程准备自己的关卡包名和 World 实例。地图文件找不到和文件里无法得到 World 都会失败。 [查找和加载地图包 · UnrealEngine.cpp:15271](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15271) · [查找 World 或重定向:15299](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15299) · [设置当前 World:15379](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15379)
3. **换接 NetDriver。** 网络客户端的连接已经进入 `PendingNetGame->NetDriver`。 `MovePendingLevel` 把驱动挂到新 World，改名为 `GameNetDriver`，调用 `SetWorld`，并把同一驱动填给动态和静态 Level Collection。这个顺序解释了为什么客户端进入 `SetGameMode` 时能按 `NM_Client` 分支跳过创建权威 GameMode，也解释了后续仍能用同一条连接发 `Join`。 [MovePendingLevel · UnrealEngine.cpp:15677](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15677) · [复用连接后设置 GameMode:15409](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15409)
4. **世界加载状态。** `LastURL` 记录当前目的，因此以它为基准可构造后续 Travel。成功的远程地图也被记录在 `LastRemoteURL`。在遍历 LocalPlayer 创建 PC 时，客户端会进 `PendingLevelPlayerControllerClass` 分支。 `LoadMap` 已经准备视口所需的世界和占位玩家，正式服务器玩家还等 `Join`。 [保存 URL 和生成本机玩家 · UnrealEngine.cpp:15501](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15501)

### SetGameMode、InitializeActorsForPlay 和 BeginPlay 的内部边界

`UWorld::SetGameMode` 仅在 `!IsNetMode(NM_Client) && !AuthorityGameMode` 时执行创建，把返回的实例存到 `AuthorityGameMode`。`UGameInstance::CreateGameModeForURL` 先读取地图的 `DefaultGameMode`。可加载的 `?game=` 覆盖它。如果此时还无类，依次尝试地图名称前缀映射、全局默认 GameMode、原生 `AGameModeBase`。已解析的配置类还可交给 `OverrideGameModeClass`。最终在新 World 用 `SpawnActor` 生成临时标记的 GameMode Actor。 [SetGameMode · World.cpp:5101](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L5101) · [类选择与 SpawnActor · GameInstance.cpp:1476](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L1476)

**主干伪代码**

```cpp
// UWorld::InitializeActorsForPlay
URL = InURL;
ResetWorldClocksWhenRequested(bResetTime);
UpdateWorldComponents(ShouldRerunConstructionScripts, true, ComponentContext);

if (!AreActorsInitialized())
{
    for (ULevel* Level : Levels)
        Level->InitializeNetworkActors();

    bStartup = true;
    bActorsInitialized = true;
    if (AuthorityGameMode && !AuthorityGameMode->IsActorInitialized())
        AuthorityGameMode->InitGame(MapBaseName, URL.OptionsAsString(), Error);

    for (ULevel* Level : Levels)
        Level->RouteActorInitialize(ProcessAllActors);

    bStartup = false;
}
```

- `InitWorld` 先建立世界子系统、场景和 PersistentLevel 的归属，并设置 `bIsWorldInitialized`。到了 `InitializeActorsForPlay` 才注册/更新组件、初始化关卡网络 Actor，执行 Play 相关初始化。 `RouteActorInitialize` 在关卡里分阶段执行 Actor 的 `PreInitializeComponents`、`InitializeComponents` 和 `PostInitializeComponents`。 [InitWorld · World.cpp:2067](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L2067) · [InitializeActorsForPlay:5120](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L5120) · [RouteActorInitialize · Level.cpp:3381](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Level.cpp#L3381)
- `GameMode::InitGame` 保存 `OptionsString`，生成 GameSession 并调用 `InitOptions`。之后 GameMode 的 `PreInitializeComponents` 生成指定 `GameStateClass`，执行 `World->SetGameState`、设置其 `AuthorityGameMode` 并调用 `InitGameState`。把会话准入放在 GameSession、把客户端需要同步的公开比赛数据放在 GameState，正好对应这两个对象的职责。 [InitGame · GameModeBase.cpp:81](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L81) · [GameState 建立:115](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L115)
- `UWorld::BeginPlay` 先通知 WorldSubsystem，有权威 GameMode 时调用 `StartPlay`。基类将事件交给 GameState，GameState 设置 `bReplicatedHasBegunPlay`，再由 WorldSettings 遍历 Actor 触发 `DispatchBeginPlay`。远程客户端收到该字段以后的 `OnRep_ReplicatedHasBegunPlay` 也会走 WorldSettings。运行中刚生成的 Actor 则由 Spawn 路径决定何时进入自己的 BeginPlay。 [World BeginPlay · World.cpp:5307](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L5307) · [经典 BeginPlay 同步 · GameStateBase.cpp:214](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameStateBase.cpp#L214) · [Actor 广播 · WorldSettings.cpp:296](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/WorldSettings.cpp#L296) · [新 Actor 初始化 · Actor.cpp:3883](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Actor.cpp#L3883)

#### 世界对象和关卡里各函数的职责

| 读到的函数 | 它接收什么、修改什么 |
| --- | --- |
| `UEngine::CreateNewWorldContext(WorldType)` | 分配一条 Engine 维护的上下文记录并设置 WorldType、上下文句柄等基础数据。随后 `SetCurrentWorld` 替换当前 World，并更新跟随该上下文的外部 World 指针。 [创建上下文 · UnrealEngine.cpp:15823](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L15823) · [切换指针:1470](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L1470) |
| `UWorld::CreateWorld`、`InitializeNewWorld` | 用世界类型、包与初始化选项创建 World UObject，建立一个新 World 所需的 PersistentLevel、WorldSettings 等基础结构，再根据参数决定是否立刻执行 `InitWorld`。加载已保存的地图时，则从地图包解析已有的 World。 [创建 World · World.cpp:2438](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L2438) · [初始化新 World:2303](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L2303) |
| `UWorld::BeginTearingDown`、`CleanupWorld` | 前者标记 World 正在退出并通知拆除流程。后者按资源清理参数处理各关卡与世界运行设施。LoadMap 在这段期间处理旧连接、本机 Controller 和 Pawn，最后才换入新 World。 [标记拆除 · World.cpp:3499](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L3499) · [清理:5349](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L5349) |
| `ULevel::InitializeNetworkActors` | 按 World 的网络身份整理关卡中已放置的 Actor，使需要在客户端加载的启动 Actor 进入正确的网络状态。动态复制的 PC 和 Pawn 稍后走生成和复制流程。 [关卡网络 Actor · Level.cpp:3228](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Level.cpp#L3228) |
| `ULevel::RouteActorInitialize`、`AActor::PostActorConstruction` | 前者为已载入关卡的 Actor 分阶段运行组件初始化。后者是运行中 SpawnActor 完成构建时的另一入口，会根据 World 的初始化、BeginPlay 与复制状态安排该 Actor 的初始化和开局。 [关卡初始化 · Level.cpp:3381](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Level.cpp#L3381) · [动态 Actor 初始化 · Actor.cpp:3883](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Actor.cpp#L3883) |
| `AWorldSettings::NotifyBeginPlay`、`AActor::DispatchBeginPlay` | WorldSettings 遍历场景中的 Actor，让符合条件的对象进入 BeginPlay，记录 World 开始运行。Actor 的 Dispatch 层管理自己的 BeginPlay 状态，并调用虚函数 `BeginPlay`，使派生类与组件得到相应生命周期事件。 [世界通知 · WorldSettings.cpp:296](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/WorldSettings.cpp#L296) · [Actor 分派 · Actor.cpp:4173](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Actor.cpp#L4173) |

## 2. 单机、专服与监听服

### 单机的玩家创建时序

```mermaid
sequenceDiagram
    participant E as UGameEngine / UEngine
    participant LP as ULocalPlayer
    participant W as UWorld
    participant GM as AGameModeBase
    participant PC as APlayerController
    participant P as APawn
    E->>LP: SetupInitialLocalPlayer，暂缓生成 PC
    E->>W: LoadMap → SetGameMode → InitializeActorsForPlay
    E->>LP: SpawnPlayActor
    LP->>W: SpawnPlayActor(this, ROLE_SimulatedProxy, ...)
    W->>GM: Login(ULocalPlayer, ...)
    GM->>PC: SpawnPlayerController → InitNewPlayer
    W->>PC: SetPlayer(ULocalPlayer)
    W->>GM: PostLogin
    opt 游戏规则允许开局
        GM->>GM: HandleStartingNewPlayer → RestartPlayer
        GM->>P: 在选定 PlayerStart 生成 Pawn
        GM->>PC: FinishRestartPlayer → Possess(Pawn)
    end
    E->>W: BeginPlay
```

- **单机不走网络 PreLogin。** `ULocalPlayer::SpawnPlayActor` 的非客户端分支直接调用 `UWorld::SpawnPlayActor(this, ROLE_SimulatedProxy, ...)`。这里的 `ROLE_SimulatedProxy` 是传入的远端角色参数。本机生成的 Controller 的本地角色仍被设为 `ROLE_Authority`，也属于本机玩家。同一份 GameMode 规则照样运行。 [LocalPlayer::SpawnPlayActor · LocalPlayer.cpp:267](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LocalPlayer.cpp#L267) · [UWorld::SpawnPlayActor · LevelActor.cpp:1027](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LevelActor.cpp#L1027)
- **Controller 和 Pawn 分开创建。** `Login` 调用 `GameSession->ApproveLogin`、`SpawnPlayerController`、`InitNewPlayer`。Controller 采用 GameMode 的 `PlayerControllerClass`，初始化玩家状态和起点后，World 绑定 `UPlayer` 再调用 `PostLogin`。`PostLogin` 完成注册与通知，继而执行 `HandleStartingNewPlayer`。默认实现会检查是否观战、能否重生，成功后才用 `RestartPlayer` 找起点并生成默认 Pawn，最后 Possess。 [Login · GameModeBase.cpp:697](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L697) · [生成 Controller:756](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L756) · [InitNewPlayer:777](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L777) · [PostLogin:1006](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1006) · [HandleStartingNewPlayer:1071](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1071) · [RestartPlayer:1244](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1244) · [Possess 调用:1365](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1365)
- **专服启动时先有世界和监听。** `UWorld::Listen` 创建 `GameNetDriver` 并通过具体驱动的 `InitListen` 绑定监听端点。Dedicated Server 加载地图后等待玩家通过网络加入。Listen Server 还运行本机玩家路径。此时房主 Controller 既是本机控制器也有权威，客人的服务器端 Controller 由远程加入路径创建。 [UWorld::Listen · World.cpp:6793](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6793) · [UIpNetDriver::InitListen · IpNetDriver.cpp:1025](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpNetDriver.cpp#L1025)

### ULocalPlayer::SpawnPlayActor 和 UWorld::SpawnPlayActor 分别创建什么

两个函数同名，决策层次不同。LocalPlayer 版本先读取 World 的 NetMode。对单机和房主，它从 URL、昵称、登录选项及本机 Online ID 组装参数，把 `this` 作为 `UPlayer*` 交给 World 版本。对远程客户端，它在当前 World 用 LocalPlayer 的 `PendingLevelPlayerControllerClass` 创建临时 Actor，写 `NetPlayerIndex` 和 `Player` 指针，等复制进来后替换。这个占位分支在源码中没有调用完整的 `SetPlayer`，也没有经过权威 GameMode。 [LocalPlayer 的模式分支 · LocalPlayer.cpp:267](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LocalPlayer.cpp#L267)

**主干伪代码**

```cpp
// UWorld::SpawnPlayActor，适用于本地玩家和远程玩家的服务器端
AGameModeBase* Mode = GetAuthGameMode();
if (!Mode)
    return nullptr;

FString Options = CollectOptions(InURL.Op);
APlayerController* PC = Mode->Login(NewPlayer, RemoteRole, InURL.Portal, Options, Id, Error);
if (!PC)
    return nullptr;

PC->NetPlayerIndex = InNetPlayerIndex;
PC->SetRole(ROLE_Authority);
PC->SetReplicates(RemoteRole != ROLE_None);
if (RemoteRole == ROLE_AutonomousProxy)
    PC->SetAutonomousProxy(true);

PC->SetPlayer(NewPlayer);
Mode->PostLogin(PC);
return PC;
```

`RemoteRole` 是 World 创建权威 Actor 时用于配置对应远端的角色。传 `ROLE_SimulatedProxy` 的本机路径还会在 GameMode 生成 PC 时标记 `SetAsLocalPlayerController`。因此 `IsLocalController()` 和 `HasAuthority()` 能同时为真。远程来客的服务器 PC 仍是 Authority，它通过 `SetPlayer(UNetConnection*)` 绑定远端。 [World 创建并绑定 PC · LevelActor.cpp:1027](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LevelActor.cpp#L1027) · [本机标记 · GameModeBase.cpp:756](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L756)

### Login 如何组织 Controller、PlayerState 和连接绑定

```mermaid
flowchart TD
    A["ULocalPlayer 或网络 NMT_Join 发起 SpawnPlayActor"] --> B{"UWorld 有权威 GameMode？"}
    B -->|否| X["返回 nullptr"]
    B -->|是| C["取 URL 的 Options、Portal、UniqueId<br/>调用 GameMode Login"]
    C --> D{"GameSession 存在并且 ApproveLogin 通过？"}
    D -->|否| X
    D -->|是| E["选 PlayerControllerClass<br/>SpawnActor 延迟构建"]
    E --> F{"成功创建 PC？"}
    F -->|否| X
    F -->|是| G["本机分支标记本机 PC<br/>FinishSpawning → 初始化 PlayerState"]
    G --> H["InitNewPlayer<br/>注册会话、初始位置、玩家名和观战状态"]
    H --> I{"InitNewPlayer 返回错误？"}
    I -->|是| J["Destroy 刚创建的 PC → 返回 nullptr"]
    I -->|否| K["设置 NetPlayerIndex、Authority 和复制角色"]
    K --> L{"UPlayer 的实际类型"}
    L -->|ULocalPlayer| M["SetPlayer：绑定本机玩家并初始化输入"]
    L -->|UNetConnection| N["SetPlayer：绑定远程连接的 OwningActor"]
    M --> O["ReceivedPlayer → GameMode PostLogin"]
    N --> O
    O --> P["初始化 HUD、流送和会话状态<br/>DispatchPostLogin"]
    P --> Q["HandleStartingNewPlayer<br/>判断是否进入 Pawn 生成路径"]
```

**主干伪代码**

```cpp
// AGameModeBase::Login
if (!GameSession)
    return Fail(Error, "GameSession missing");

Error = GameSession->ApproveLogin(Options);
if (!Error.IsEmpty())
    return nullptr;

APlayerController* PC = SpawnPlayerController(RemoteRole, Options);
if (!PC)
    return Fail(Error, "Controller spawn failed");

Error = InitNewPlayer(PC, UniqueId, Options, Portal);
if (!Error.IsEmpty())
{
    PC->Destroy();
    return nullptr;
}
return PC;
```

1. **类与构建。** 普通玩家采用 `PlayerControllerClass`。 `SpawnPlayerControllerCommon` 以 `bDeferConstruction` 生成 PC，在适用时先标记本机身份，再调用 `FinishSpawningActor` 完成构建。这样项目的构建阶段能够看到已设置的本机属性。 [Login · GameModeBase.cpp:697](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L697) · [SpawnPlayerControllerCommon:756](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L756)
2. **PC 生成时建立 PlayerState。** `APlayerController::PostInitializeComponents` 在非客户端 World 调 `InitPlayerState`。后者从权威 GameMode 取 `PlayerStateClass` 并建立该 Actor。此事发生在 `Login` 返回前，因此后面的 `InitNewPlayer` 能检查 PlayerState、向 GameSession 注册、解析观战和名字，并用 `UpdatePlayerStartSpot` 设置 PC 的初始位置和 `StartSpot`。这里给 Controller 选好起点；开局钩子稍后才决定 Pawn。 [PC PostInitializeComponents · PlayerController.cpp:1028](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L1028) · [InitPlayerState · Controller.cpp:585](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Controller.cpp#L585) · [InitNewPlayer · GameModeBase.cpp:777](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L777) · [UpdatePlayerStartSpot:843](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L843)
3. **World 绑定 UPlayer。** `SetPlayer` 同时写 `PC->Player` 与 `UPlayer->PlayerController`。如果是 LocalPlayer，就标记本机身份并初始化本机 OnlineSession 和输入系统。如果是 NetConnection，就设置连接的 `OwningActor` 并更新适用的网络归属。随后更新当前状态使用的 InputComponent，最后调用虚函数 `ReceivedPlayer`。Actor 的 `BeginPlay` 可能发生在绑定前，因此读取连接归属或首次发送所属客户端 RPC 时，应选用合适的绑定钩子。 [SetPlayer · PlayerController.cpp:4885](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L4885)
4. **PostLogin 进入开局。** 此时服务端已经完成 `SetPlayer`。基类先做 `GenericPlayerInitialization`，包含 HUD、流送状态等公共初始化，再做本次加入的注册与通知，执行 `DispatchPostLogin` 后调用 `HandleStartingNewPlayer`。这样 Blueprint `OnPostLogin` 能拿到已绑定的 PC，而 Pawn 仍可能尚未生成。 [GenericPlayerInitialization · GameModeBase.cpp:978](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L978) · [PostLogin:1006](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1006) · [开局调用:1037](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1037)

### RestartPlayer 怎样挑出生点、生成 Pawn 和接管

```mermaid
flowchart TD
    A["HandleStartingNewPlayer"] --> B{"允许生成 Pawn？<br/>非强制观战且 PlayerCanRestart"}
    B -->|否| C["保留已绑定的 Controller，等待适用的开局条件"]
    B -->|是| D{"使用保存的权威 Transform？"}
    D -->|是| E["RestartPlayerAtTransform<br/>用服务器提供的位置与旋转"]
    D -->|否| F["RestartPlayer → FindPlayerStart"]
    F --> G{"有标签匹配或有效缓存起点？"}
    G -->|有| H["采用已有起点"]
    G -->|无| I["ChoosePlayerStart<br/>PIE 起点优先，再选无阻挡或可调整点"]
    I --> J["必要时使用 WorldSettings 兜底"]
    H --> K["RestartPlayerAtPlayerStart<br/>取位置与 Yaw"]
    J --> K
    E --> L{"已有有效 Pawn？"}
    K --> L
    L -->|有| P["复用 Pawn"]
    L -->|无| M["GetDefaultPawnClassForController<br/>在权威世界 SpawnDefaultPawnAtTransform"]
    M --> N{"Pawn 有效？"}
    N -->|否| O["FailedToRestartPlayer<br/>交给规则决定重试或退出"]
    N -->|是| P
    P --> Q["FinishRestartPlayer → Possess"]
    Q --> R["Pawn.PossessedBy 写入 Controller、Owner<br/>PC 进入 Playing 并发 ClientRestart"]
```

**主干伪代码**

```cpp
// AGameModeBase::HandleStartingNewPlayer_Implementation
if (!bStartPlayersAsSpectators && !MustSpectate(PC) && PlayerCanRestart(PC))
    RestartPlayer(PC);

// RestartPlayer / RestartPlayerAtPlayerStart 的正常分支
AActor* Start = FindPlayerStart(PC);
if (!Start)
    Start = PC->StartSpot.Get();
if (!Start || MustSpectate(PC))
    return;

if (!PC->GetPawn() && GetDefaultPawnClassForController(PC))
    PC->SetPawn(SpawnDefaultPawnFor(PC, Start));

if (!PC->GetPawn())
    FailedToRestartPlayer(PC);
else
{
    InitStartSpot(Start, PC);
    FinishRestartPlayer(PC, StartRotation);
}
```

- `FindPlayerStart` 先按 `IncomingName` 匹配 Actor 的 `PlayerStartTag`。找不到时可复用已缓存的 `StartSpot`，再调用 `ChoosePlayerStart`。如果默认选择没有结果，`FindPlayerStart` 回退到 `WorldSettings` Actor。 `ChoosePlayerStart` 优先取 PIE 的临时 `APlayerStartPIE`，普通场景用默认 Pawn 类的碰撞形状把候选分成无阻挡、可调整位置两组，优先从无阻挡组随机取一个。 [FindPlayerStart · GameModeBase.cpp:1152](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1152) · [ChoosePlayerStart:1096](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1096)
- `SpawnDefaultPawnFor` 从起点读位置，并只取 Yaw 来构造出生 Transform。 `SpawnDefaultPawnAtTransform` 则用调用者提供的 Transform 和为该 Controller 选出的 Pawn 类直接走 `SpawnActor`。出生点碰撞失败时，`FailedToRestartPlayer` 会通知 Controller。 `RestartPlayerAtTransform` 的参数是权威服务器做出的生成决定，可绕过默认 PlayerStart 的位置选取。已有 Pawn 时基类复用它，单纯再次调用该函数不会把已有 Pawn 传送到新坐标。 [SpawnDefaultPawnFor · GameModeBase.cpp:1217](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1217) · [RestartPlayerAtPlayerStart:1267](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1267) · [RestartPlayerAtTransform:1318](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1318)
- `FinishRestartPlayer` 调用 `Possess`，验证接管后 Pawn 仍有效，再设置控制旋转和玩家默认值并触发重生事件。普通 `AController::Possess` 在有 Authority 时进入 `OnPossess`。玩家 PC 在其中处理旧控制关系，调用 `Pawn->PossessedBy(this)`，再设当前 Pawn、控制旋转和游戏状态，并用 `ClientRestart` 通知所属客户端。 `APawn::PossessedBy` 把 Controller、所有者与适用的 PlayerState 关联起来。 [FinishRestartPlayer · GameModeBase.cpp:1365](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1365) · [AController::Possess · Controller.cpp:304](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Controller.cpp#L304) · [OnPossess · PlayerController.cpp:832](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L832) · [APawn::PossessedBy · Pawn.cpp:636](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Pawn.cpp#L636)

#### GameSession、GameState、PlayerState 各自在哪一步工作

| 对象或函数 | 哪些数据会被写入，读它可以确认什么 |
| --- | --- |
| `AGameSession::ApproveLogin` | 解析 `SpectatorOnly` 和 `SplitscreenCount`，检查服务器容量、单连接允许的分屏人数，成功返回空字符串。属于服务器 GameMode 的会话对象，项目账号验票在其上由 GameMode 扩展。 [ApproveLogin · GameSession.cpp:220](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameSession.cpp#L220) |
| `AGameSession::RegisterPlayer` | 给新 PC 的 `PlayerState` 赋服务器分配的 PlayerId、Online UniqueId，再让 PlayerState 向在线会话注册。这个时点位于 GameMode 的 `InitNewPlayer`。 [RegisterPlayer · GameSession.cpp:275](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameSession.cpp#L275) |
| `AGameStateBase::PostInitializeComponents` | 把自己写进 World。权威侧启动服务器时间更新，在两端都扫描已存在的 PlayerState，避免对象到达顺序不同漏掉玩家。 [GameState 初始化 · GameStateBase.cpp:54](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameStateBase.cpp#L54) |
| `APlayerState::PostInitializeComponents`、`GameState::AddPlayerState` | 新 PlayerState 如果发现已有 GameState，会主动登记。GameState 只加入活跃状态并去重。客户端的名单可以由收到的 PlayerState 组装起来。 [玩家状态登记 · PlayerState.cpp:145](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerState.cpp#L145) · [加入名单 · GameStateBase.cpp:122](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameStateBase.cpp#L122) |
| `GenericPlayerInitialization`、`DispatchPostLogin` | 前者建立 HUD、语音和流送等所属玩家状态，并可进入过场模式。后者派发 Blueprint 与 C++ 的 PostLogin 通知。这两步衔接了已绑定的 PC 和后续真正的开局条件。 [公共玩家初始化 · GameModeBase.cpp:978](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L978) · [派发通知:1043](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1043) |
| `AGameMode::StartPlay`、`HandleMatchHasStarted` | 如果项目选用了派生的 `AGameMode`，它把开局交给比赛状态机。进入相应状态时启动比赛、让符合条件的玩家重生并推进世界开局通知。直接基于 `AGameModeBase` 的项目走基础规则。 [比赛开始 · GameMode.cpp:132](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameMode.cpp#L132) · [比赛已开始处理:203](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameMode.cpp#L203) |

### UWorld::Listen 如何让 World 开始接收远程玩家

`UWorld::Listen` 首先检查自己的 `NetDriver`，再用 `CreateNamedNetDriver(this, GameNetDriver, GameNetDriver)` 按配置创建驱动。它为驱动设置 World，给相关 Level Collection 填入相同引用，最后用 `NetDriver->InitListen(this, InURL, ...)` 打开监听。如果监听失败，World 销毁这个命名驱动并清空对应引用。传给 `InitListen` 的第一个 `this` 是 `FNetworkNotify`，解释了服务器收到控制消息后为什么能回调到 `UWorld::NotifyControlMessage`。同一个 World 有 Authority 也可能没有 NetDriver，单机就是如此。 [Listen 建立与回收驱动 · World.cpp:6793](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6793) · [默认 IP 驱动的监听入口 · IpNetDriver.cpp:1025](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpNetDriver.cpp#L1025)

## 3. 远程客户端加入权威服务器

```mermaid
sequenceDiagram
    participant C as 客户端 Engine / PendingNetGame
    participant S as 服务器 UWorld / NetDriver
    participant M as 服务器 GameMode
    participant LP as 客户端 LocalPlayer
    Note over S,M: 服务器已加载地图并监听
    C->>C: ClientTravel → SetClientTravel → TickWorldTravel → Browse
    C->>C: InitNetDriver → InitConnect → PacketHandler 握手
    C->>S: NMT_Hello
    S-->>C: NMT_Challenge
    C->>S: NMT_Login，带玩家标识及登录选项
    S->>M: PreLoginAsync → 默认调用 PreLogin
    alt 登录拒绝
        S-->>C: NMT_Failure
    else 允许进入
        S-->>C: NMT_Welcome，服务器地图与 GameMode 名称
        C->>C: TickWorldTravel → LoadMap → MovePendingLevel
        C->>LP: SpawnPlayActor，建立临时 Controller
        C->>S: 加载完成后发送 NMT_Join
        S->>M: SpawnPlayActor → Login → SpawnPlayerController
        S->>S: 权威 PC.SetPlayer(UNetConnection)
        S->>M: PostLogin → HandleStartingNewPlayer
        opt 游戏规则允许生成 Pawn
            M->>M: RestartPlayer → Possess
        end
        S-->>C: 复制该连接拥有的 Controller 与相关游戏状态
        C->>LP: HandleClientPlayer → 绑定收到的 Controller
        S-->>C: Pawn 复制及所属客户端的重启/控制通知
    end
```

1. **发起 Travel。** `APlayerController::ClientTravel(Endpoint, TRAVEL_Absolute, false)` 经 `ClientTravelInternal` 转给 `UEngine::SetClientTravel`。它先登记 `FWorldContext::TravelURL`，由后续 `TickWorldTravel` 调用 `Browse`。网络地址使 `Browse` 创建 `UPendingNetGame` 并启动 `InitNetDriver`。`UNetDriver` 管理连接和网络调度，默认 IP 驱动为 `UIpNetDriver`，也可能由项目配置换成其他驱动。 [ClientTravel · PlayerController.cpp:5255](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L5255) · [SetClientTravel · UnrealEngine.cpp:14487](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14487) · [TickWorldTravel:14858](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14858) · [InitNetDriver · PendingNetGame.cpp:34](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L34) · [默认驱动 · BaseEngine.ini:306](UnrealEngine-5.4.4-release/Engine/Config/BaseEngine.ini#L306)
2. **握手与入场检查。** `BeginHandshake` 后发送 `NMT_Hello`。服务器做协议版本、功能与适用的加密检查，然后发送 Challenge。客户端在 Challenge 分支从 LocalPlayer 获取自定义选项 `GetGameLoginOptions()` 和 Online ID 并发送 `NMT_Login`。服务器用 `GameMode->PreLoginAsync` 做准入，基类默认调用同步的 `PreLogin`，回调成功后才由 `WelcomePlayer` 发地图信息。需要等后端异步回调时可覆盖 `PreLoginAsync`，保证成功、拒绝和超时分支都完成委托，且回到游戏线程。这个阶段还没有该连接的正式 Controller。 [开始握手 · PendingNetGame.cpp:94](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L94) · [服务器 Hello · World.cpp:6347](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6347) · [Challenge → Login · PendingNetGame.cpp:282](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L282) · [服务器 Login → PreLoginAsync · World.cpp:6457](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6457) · [默认 PreLoginAsync · GameModeBase.cpp:690](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L690) · [WelcomePlayer · World.cpp:6179](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6179)
3. **先加载服务器地图，再正式 Join。** `NMT_Welcome` 给 PendingNetGame 填入服务器地图，并标记握手成功。`TickWorldTravel` 用该 URL 加载已安装或已打包的地图。它把 Pending NetDriver 交给新 World，并在加载完成后通过 `UPendingNetGame::TravelCompleted → SendJoin` 发 `NMT_Join`。客户端从服务器收到的是地图名等连接信息，地图资源需要随客户端提供。 [Welcome 接收 · PendingNetGame.cpp:345](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L345) · [加载与等待 · UnrealEngine.cpp:14890](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14890) · [TravelCompleted · PendingNetGame.cpp:199](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L199) · [SendJoin:546](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L546)
4. **服务器创建并绑定正式 Controller。** `UWorld::NotifyControlMessage` 在 `NMT_Join` 分支读取之前缓存的 `Connection->RequestURL`，调用 `SpawnPlayActor(Connection, ROLE_AutonomousProxy, ...)`。与单机共用 `Login → SpawnPlayerController → SetPlayer → PostLogin`，这里的 `UPlayer*` 实际是服务器端 `UNetConnection`。这让 Controller 具备对应的网络归属，所属客户端有它的副本，其他客户端通常通过 PlayerState 和 Pawn 观察这个玩家。 [NMT_Join · World.cpp:6536](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6536) · [UWorld::SpawnPlayActor · LevelActor.cpp:1027](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LevelActor.cpp#L1027) · [绑定连接 · PlayerController.cpp:4885](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L4885)
5. **客户端更换占位 Controller。** 在 5.4.4 的 `LoadMap` 路径，`ULocalPlayer::SpawnPlayActor` 看到 `NM_Client` 会生成 `PendingLevelPlayerControllerClass` 的临时 Actor。正式 PC 通过复制到客户端，经典 Actor Channel 路径会进入 `APlayerController::OnActorChannelOpen → UNetConnection::HandleClientPlayer`。对同关卡的本地占位，后者销毁旧 Actor，将新 PC 标记为本机的 `ROLE_AutonomousProxy` 并用 `SetPlayer(LocalPlayer)` 关联到原本的本机玩家。客户端联机成功的判断可以绑定到正式 PC 的 `ReceivedPlayer`，可操作 Pawn 则继续等 Pawn 的复制和本地接管。 [占位 Controller · LocalPlayer.cpp:293](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LocalPlayer.cpp#L293) · [Actor Channel · DataChannel.cpp:3087](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L3087) · [OnActorChannelOpen · PlayerController.cpp:1361](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L1361) · [HandleClientPlayer · NetConnection.cpp:4711](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L4711) · [ClientRestart · PlayerController.cpp:783](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L783)

### SetClientTravel 和 TickWorldTravel 如何交接

```mermaid
flowchart TD
    A["前端调用 ClientTravel 或 SetClientTravel"] --> B["在该 World 的 FWorldContext 中写 TravelURL 和 TravelType"]
    B --> C["下一次 TickWorldTravel 构造 FURL"]
    C --> D["Browse 消费 TravelURL"]
    D --> E{"URL 指向哪里？"}
    E -->|本地地图| F["同步 LoadMap"]
    E -->|可连接的远程端点| G["取消旧 pending，按条件关闭旧驱动<br/>建立 PendingNetGame 和 PendingNetDriver"]
    E -->|无效或不支持| X["返回 Failure；按场景恢复并报告 TravelFailure"]
    G --> H["每帧 Tick PendingNetGame<br/>接收、发送和检查连接"]
    H --> I{"ConnectionError 非空？"}
    I -->|是| J["OnNetworkFailure → CancelPending"]
    I -->|否| KK{"地图已 LoadMapCompleted？"}
    KK -->|已完成| Q
    KK -->|未完成| K{"已收到 Welcome 且允许载图？"}
    K -->|否| H
    K -->|是| L{"客户端有目标地图包？"}
    L -->|否| N["恢复默认地图 → PackageMissing"]
    L -->|是| M["LoadMap：接管驱动，建立当前 World 和占位 PC"]
    M --> O{"LoadMapCompleted 成功？"}
    O -->|否| P["恢复默认地图 → LoadMapFailure"]
    O -->|是| Q{"允许完成 Pending Travel？"}
    Q -->|暂缓| H
    Q -->|允许| R["TravelCompleted → SendJoin<br/>清除 PendingNetGame，活动驱动留给新 World"]
```

`ClientTravel` 的普通首次连接路径把请求交给 `SetClientTravel`。后者取这个 World 所属的 `FWorldContext`，写 `TravelURL` 和 `TravelType`，并从 `LastURL` 清除 `Listen` 选项。具体创建连接要等 `TickWorldTravel` 消费 `TravelURL`。`Browse` 一进函数就清除该请求，因此同一条请求只执行一次。GameEngine 和 EditorEngine 分别在各自的 World 循环中调用 `TickWorldTravel`。 [SetClientTravel · UnrealEngine.cpp:14487](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14487) · [Browse:14532](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14532) · [GameEngine 的 travel tick · GameEngine.cpp:1774](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1774) · [PIE 的 travel tick · EditorEngine.cpp:1986](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp#L1986)

**主干伪代码**

```cpp
// UEngine::TickWorldTravel 的普通首次连接分支
if (!Context.TravelURL.IsEmpty())
{
    FURL Destination(&Context.LastURL, Context.TravelURL, Context.TravelType);
    Browse(Context, Destination, Error);
    return;
}

if (Context.PendingNetGame)
    Context.PendingNetGame->Tick(DeltaSeconds);

if (HasPendingConnectionError(Context))
{
    ReportConnectionFailure(Context);
    CancelPending(Context);
    return;
}

if (HasWelcomeAndNeedsMap(Context) && !GameInstanceWantsToDelayMap(Context))
{
    if (!IsMapAvailable(Context.PendingNetGame->URL.Map))
    {
        RecoverFromMissingMap(Context);
        return;
    }

    const bool Loaded = LoadMap(Context, Context.PendingNetGame->URL, Context.PendingNetGame, Error);
    if (!AcceptLoadResult(Context, Loaded, Error))
    {
        RecoverFromMapLoadFailure(Context);
        return;
    }
}

if (HasLoadedMap(Context) && !GameInstanceWantsToDelayJoin(Context))
{
    Context.PendingNetGame->TravelCompleted(this, Context);
    Context.PendingNetGame = nullptr;
}
```

这里有两个不同的延迟点。 `DelayPendingNetGameTravel` 控制何时开始地图加载。 `DelayCompletionOfPendingNetGameTravel` 控制加载完成后何时发 Join。两者通过不同的条件检查，中间已经可能把 NetDriver 接到了新 World。网络错误优先结束 pending，地图缺失和地图加载失败走各自的 TravelFailure 分支。完整函数前面还有 seamless travel 推进和服务器 `World->NextURL`，它们与客户端请求的 `Context.TravelURL` 分属不同入口。 [TickWorldTravel 优先级 · UnrealEngine.cpp:14803](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14803) · [地图加载与完成条件:14890](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14890)

### 从 NetDriver、UDP 端点到网络控制消息

下列描述对应默认的 `UIpNetDriver`。游戏项目改用其他驱动时，传输接入层会有差别，`UPendingNetGame` 与游戏登录判断仍是读这条流程的重要入口。

1. **Pending driver 的身份。** `UPendingNetGame::Initialize` 保存目的 URL，将成功连接、发送 Join、成功载图等状态设为初始值。 `InitNetDriver` 按 `GameNetDriver` 定义创建驱动，但实例名是 `PendingNetDriver`。 `InitConnect(this, URL, ConnectionError)` 把当前 PendingNetGame 注册为网络通知对象。它负责 Welcome 之前和加载过程中的客户端控制消息。 [Initialize 和 InitNetDriver · PendingNetGame.cpp:19](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L19)
2. **客户端连接对象。** `UIpNetDriver::InitConnect` 经 `InitBase` 准备 socket 和驱动，创建 `ServerConnection`，调用 `InitLocalConnection(..., USOCK_Pending)`，并准备初始频道。 `UIpConnection::InitLocalConnection` 会使用端点进行地址解析或初始化。默认 IP 驱动这条路是 UDP，`InitConnect` 返回成功只表示本机发起连接的设施已准备。 [InitBase · IpNetDriver.cpp:896](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpNetDriver.cpp#L896) · [InitConnect:985](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpNetDriver.cpp#L985) · [InitLocalConnection · IpConnection.cpp:135](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpConnection.cpp#L135)
3. **服务器接住新端点。** 默认 PacketHandler 的无状态握手先处理尚未关联到客户端连接的报文。通过后，驱动可为该远端创建连接，`InitRemoteConnection` 记录远端地址并加入驱动管理，然后用 `NotifyAcceptedConnection` 通知 World。这时已有连接对象，业务 GameMode 还没创建玩家。 [接收包 · IpNetDriver.cpp:1043](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpNetDriver.cpp#L1043) · [检查握手结果:1346](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpNetDriver.cpp#L1346) · [建立和通知新连接:1461](UnrealEngine-5.4.4-release/Engine/Plugins/Online/OnlineSubsystemUtils/Source/OnlineSubsystemUtils/Private/IpNetDriver.cpp#L1461)
4. **为什么收到包会调用 World。** Driver 把找到对应连接的报文交给 `ReceivedRawPacket`，Connection 处理包并分派到 Channel。Control Channel 在 `ReceivedBunch` 里读出消息类型、执行适用的校验，再通过 `Connection->Driver->Notify->NotifyControlMessage(...)` 将游戏消息交给注册的接收方。初始化监听时这个接收方是服务器 World，客户端临时驱动的接收方起初是 PendingNetGame。 `UPendingNetGame::Tick` 会主动调用驱动的 `TickDispatch` 和 `TickFlush`，所以前端世界还在，过网的数据也能持续处理。 [连接收包 · NetConnection.cpp:1847](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L1847) · [包层分派:2788](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L2788) · [Control 分派 · DataChannel.cpp:1890](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L1890) · [Pending tick · PendingNetGame.cpp:508](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L508)

### Hello、Challenge 和 Login 的代码分支

```mermaid
flowchart TD
    A["服务端 UIpNetDriver 已监听<br/>客户端 InitConnect 建立 ServerConnection"] --> B["PacketHandler 握手<br/>服务端将通过握手的地址关联 UNetConnection"]
    B --> C["客户端 SendInitialJoin 发 NMT_Hello"]
    C --> D{"网络版本、运行特性、加密约束均通过？"}
    D -->|否| E["发送 Upgrade 或 Failure<br/>关闭连接"]
    D -->|是| F["服务端期待 NMT_Login<br/>发送 NMT_Challenge"]
    F --> G["客户端去掉目的主机和地图<br/>读取 LocalPlayer 昵称、选项与 ID"]
    G --> H["NMT_Login → 服务器解析并缓存 RequestURL、PlayerId"]
    H --> I["PreLoginAsync<br/>基类执行 PreLogin 和会话准入"]
    I --> J{"连接仍有效且未被拒绝？"}
    J -->|否| K["拒绝时发送 Failure 并关闭<br/>连接已失效则结束回调"]
    J -->|是| L["WelcomePlayer<br/>决定当前或正在切换的地图包"]
    L --> M["发送 NMT_Welcome<br/>服务器登录状态设为 Welcomed"]
    M --> N["客户端写入 URL.Map 和 bSuccessfullyConnected"]
    N --> O["TickWorldTravel 检查地图、接管驱动并完成 LoadMap"]
    O --> P["客户端发 NMT_Join"]
    P --> Q{"服务器已有该连接的 PC？"}
    Q -->|有| R["保留已有 Controller"]
    Q -->|无| S["从缓存 URL 恢复参数<br/>UWorld::SpawnPlayActor → Login"]
    S --> T{"权威 PC 创建成功？"}
    T -->|否| K
    T -->|是| U["绑定连接、PostLogin<br/>记录 ReceivedJoin，启动复制"]
```

**主干伪代码**

```cpp
// 客户端 UPendingNetGame
Driver->InitConnect(this, URL, ConnectionError);
PreBeginHandshakeIfLocalPlayerExists();
if (Connection->Handler)
    Connection->Handler->BeginHandshaking(SendInitialJoin);
else
    SendInitialJoin();

// SendInitialJoin：包处理器握手完成后的引擎 Hello
SendHello(Endian, LocalNetworkVersion, EncryptionToken, NetworkFeatures);

// 客户端收到 NMT_Challenge
FURL LoginURL = URL;
LoginURL.Host.Reset();
LoginURL.Map.Reset();
LoginURL.Port = DefaultPort;
AddLocalPlayerNicknameAndGameLoginOptions(LoginURL);
Connection->PlayerId = LocalPlayer->GetPreferredUniqueNetId();
SendLogin(ClientResponse, LoginURL.ToString(), Connection->PlayerId, OnlinePlatformName);
```

- **名称容易误读。** `SendInitialJoin` 实际发的是 `NMT_Hello`，包含字节序、网络版本、加密 token 与运行特性。真正的 `NMT_Join` 由另一个 `SendJoin` 发送，要等载图成功。服务器收到 Hello 校验网络兼容性与适用的加密要求。兼容时调用 `SendChallengeControlMessage`，将期待的下个登录控制消息设成 `NMT_Login`。 `IsClientMsgTypeValid` 按登录阶段控制消息顺序。 [BeginHandshake 和 SendInitialJoin · PendingNetGame.cpp:94](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L94) · [服务器匹配版本与功能 · World.cpp:6347](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6347) · [SendChallengeControlMessage · NetConnection.cpp:5553](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L5553) · [验证消息顺序:5212](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L5212)
- **自定义票据的入口。** Challenge 到达时，客户端才调用 `LocalPlayer->GetGameLoginOptions()`。它把结果用 `FURL::AddOption` 加进实际的 Login URL。 `NMT_Login` 中的 Online ID 和选项只是发来的身份数据，GameMode 要用平台身份机制或自己的可信凭证完成验证。游戏登录票据和 Hello 里的可选传输加密 token 属于不同字段。 [拼装 Login · PendingNetGame.cpp:282](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L282) · [读取自定义选项:310](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L310)

### PreLogin 通过后，服务器怎样把地图交给客户端

**主干伪代码**

```cpp
// UWorld::NotifyControlMessage 的 NMT_Login 主线
ReceiveLogin(Bunch, ClientResponse, RequestURL, UniqueId, OnlinePlatformName);
FURL OptionsURL = ParseOptionsAndPortalFromRequest(RequestURL);
if (!OptionsURL.Valid)
    return RejectInvalidInput();

OptionsURL.AddOption(ServerComputedSplitscreenCount(Connection));
Connection->RequestURL = OptionsURL.ToString();
Connection->PlayerId = UniqueId;
Connection->SetPlayerOnlinePlatformName(OnlinePlatformName);
GameMode->PreLoginAsync(OptionsFromRequestURL, RemoteAddress, Connection->PlayerId,
                        BindPreLoginComplete(WeakConnection));

// 基类 PreLoginAsync
FString Error;
PreLogin(Options, Address, PlayerId, Error);
OnComplete.ExecuteIfBound(Error);

// PreLoginComplete
if (PreLoginCheckError(WeakConnection.Get(), Error))
    WelcomePlayer(WeakConnection.Get());
```

`UWorld` 对收到的 Login URL 去掉目的主机/地图等前部内容，从 `?` 或 `#` 起解析，再覆盖服务端计算的分屏数量，把整理好的 `RequestURL` 和 PlayerId 存在这条 Connection 上。这样之后的空载荷 `NMT_Join` 可以从同一 Connection 找回入场选项。`PreLogin` 基类先检查 UniqueId 类型兼容性并咨询 GameSession。异步完成委托持有连接的弱引用，连接消失时不用再 Welcome。失败返回 `NMT_Failure`、发送并关闭连接。 [服务端解析 Login · World.cpp:6457](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6457) · [PreLogin 默认实现 · GameModeBase.cpp:674](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L674) · [失败检查及完成 · World.cpp:6706](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6706)

`WelcomePlayer` 正常取当前关卡的包名。如果服务器正在 seamless travel，改取目的地图。GameInstance 可通过 `ModifyClientTravelLevelURL` 修改发给客户端的关卡 URL，GameMode 的 `GameWelcomePlayer` 可补重定向信息。发送 `NMT_Welcome(LevelName, GameName, RedirectURL)` 后，服务器把连接的登录状态设为 `Welcomed`。客户端解析这些字段，保存 `URL.Map`、重定向信息和选项，发 `NMT_Netspeed` 并设置 `bSuccessfullyConnected`。该布尔值是地图加载的门槛。 [服务器地图选择与 URL 钩子 · World.cpp:6179](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6179) · [Welcomed 状态:6242](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6242) · [客户端接收 · PendingNetGame.cpp:345](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L345)

### Join 前后双方分别写了哪些状态

| 函数 | 主干状态改变 | 该阶段结束时能依赖什么 |
| --- | --- | --- |
| 客户端处理 `NMT_Welcome` | 填 `PendingNetGame->URL.Map`，设 `bSuccessfullyConnected` | 地图目标已知，可尝试载入 |
| `LoadMap` → `MovePendingLevel` → `LoadMapCompleted` | 新 World 接管驱动，`bLoadedMapSuccessfully` 记录载图结果 | 有新客户端 World，具备继续请求入场的条件 |
| `TravelCompleted` → `SendJoin` | 发 `NMT_Join`，设 `bSentJoinRequest`，移除 pending 对驱动的引用 | 驱动由 gameplay World 持有 |
| 服务端 `NMT_Join` | 检查连接是否已有 PC，从 `RequestURL` 重建参数，`SpawnPlayActor` 成功后写 `Connection->PlayerController`、登录状态 `ReceivedJoin` | 玩家已在服务器世界完成权威入场 |
| 客户端 `HandleClientPlayer` | 换掉占位 PC，设置角色与连接，绑定原 `ULocalPlayer`，将连接状态设为 `USOCK_Open` | 客户端已能找到正式 PC，Pawn 可能继续等待 |

`MovePendingLevel` 调用驱动的 `SetWorld` 时，驱动把 `Notify` 改成新 World，并注册这个 World 的 Tick 事件。这样 pending 连接能连续转成游戏连接。 `TravelCompleted` 仍可在清理 pending 前用同一驱动发送 Join。 [UNetDriver::SetWorld · NetDriver.cpp:6611](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetDriver.cpp#L6611) · [LoadMapCompleted 和 TravelCompleted · PendingNetGame.cpp:188](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L188)

`NMT_Join` 是空载荷消息。服务器分支用已缓存的请求与 ID 调 `SpawnPlayActor`，如果 GameMode 拒绝或生成失败就发 Failure 并关闭。若服务器在这期间切换地图，成功分支也会检查客户端世界是否匹配，必要时再通知它 Travel。业务票据在 `PreLogin` 检查、在 `Login` 复核与消费，正好对应这两个引擎阶段。 [SendJoin · PendingNetGame.cpp:546](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L546) · [Join 分支 · World.cpp:6536](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6536)

### 正式 Controller 怎样出现在客户端，Pawn 怎样接管

```mermaid
flowchart TD
    A["服务器 SpawnPlayActor 绑定远程 PC<br/>GameMode 按规则生成并接管 Pawn"] --> B["所属客户端收到 PC 的 Actor Channel"]
    B --> C["SerializeNewActor 找到或创建复制 Actor"]
    C --> D["OnActorChannelOpen 读取 NetPlayerIndex"]
    D --> E{"主连接的本机玩家？"}
    E -->|否| F["定位对应分屏子连接和 LocalPlayer"]
    E -->|是| G["定位第一个 LocalPlayer"]
    F --> H{"同关卡已有旧 PC？"}
    G --> H
    H -->|本机占位 PC| I["销毁占位 PC"]
    H -->|上一个远程 PC| J["发送 PCSwap 并解绑旧 PC"]
    H -->|没有| K["设置 AutonomousProxy 和 NetConnection"]
    I --> K
    J --> K
    K --> L["SetPlayer 绑定 LocalPlayer<br/>初始化输入并触发 ReceivedPlayer"]
    L --> M["连接变为 USOCK_Open<br/>更新 PlayerController 与 OwningActor"]
    M --> N["客户端处理服务器的 ClientRestart"]
    N --> O{"Pawn 引用可解析？"}
    O -->|尚未到达| P["请求服务器重新检查接管<br/>等待复制或重试"]
    P --> N
    O -->|已到达| S{"Pawn 已 TearOff？"}
    S -->|是| T["清理本地接管并结束这次重启"]
    S -->|否| Q["AcknowledgePossession<br/>设 Pawn 的 Controller"]
    Q --> R["DispatchRestart → PawnClientRestart<br/>初始化输入、相机及项目回调"]
```

经典复制路径处理新的 Actor Channel 时，`UActorChannel::ProcessBunch` 通过 PackageMap 的 `SerializeNewActor` 解析或生成客户端 Actor，随后 `NotifyActorChannelOpen` 调 Actor 自己的 `OnActorChannelOpen`。PlayerController 的实现读取 `NetPlayerIndex`。主连接索引 0 进入 `Connection->HandleClientPlayer`，其他索引对应分屏子连接。 [创建复制 Actor · DataChannel.cpp:3087](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L3087) · [Actor 回调:2719](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L2719) · [APlayerController::OnActorChannelOpen · PlayerController.cpp:1361](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L1361)

**主干伪代码**

```cpp
// UNetConnection::HandleClientPlayer 的首个本机玩家
ULocalPlayer* LP = FindFirstLocalPlayer(Driver->GetWorld());
if (LP->PlayerController && LP->PlayerController->GetLevel() == PC->GetLevel())
{
    DetachOrDestroyPreviousController(LP);
}

LP->CurrentNetSpeed = CurrentNetSpeed;
PC->SetRole(ROLE_AutonomousProxy);
PC->NetConnection = this;
PC->SetPlayer(LP);
SetConnectionState(USOCK_Open);
PlayerController = PC;
OwningActor = PC;
```

同关卡旧 Controller 是本地 Authority 占位时将其销毁。若是之前的远端 Controller，分支会发 `NMT_PCSwap` 并解绑。 `SetPlayer(LP)` 内部触发 `ReceivedPlayer`，发生在上面最后的 `USOCK_Open` 与连接字段写入前。这个回调适合通知界面正式 Controller 已关联，也可以先保存所需引用。 [HandleClientPlayer · NetConnection.cpp:4711](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L4711) · [SetPlayer 启动本地输入和通知 · PlayerController.cpp:4908](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L4908)

服务器在 `OnPossess` 里发的 `ClientRestart(NewPawn)` 要等客户端有可解析的 Pawn。客户端实现先 `SetPawn`。如果 Pawn 尚未复制到本机，解析出来可为空，代码会发 `ServerCheckClientPossessionReliable` 并返回；以后有 Pawn 时， `AcknowledgePossession` 确认本地接管，为 Pawn 设好 Controller 关系并执行 `DispatchRestart(true)`，远程 PC 进入 `NAME_Playing` 并根据配置管理相机。项目需要等待输入映射、角色资产或能力系统时，应把这些项目专属条件也纳入就绪。 [ClientRestart_Implementation · PlayerController.cpp:783](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L783) · [AcknowledgePossession:888](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L888) · [服务器确认:1282](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L1282)

#### 网络代码里各对象和辅助函数的实际分工

| 类或方法 | 输入与输出 | 通过它看哪个阶段 |
| --- | --- | --- |
| `FURL` 与 `UEngine::SetClientTravel` | 前者保存 Host、Port、Map、Portal 和选项。后者把目标与类型写到所属 WorldContext，去掉 LastURL 里的 Listen 选项 | 记录请求时可返回调用者，连接要等 Travel Tick 建立。 [设置目标 · UnrealEngine.cpp:14487](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14487) |
| `UPendingNetGame::InitNetDriver`、`UNetDriver::SetWorld` | 初始把 PendingNetGame 设为通知接收者，接管时把通知者和 Tick 事件挂到新 World | 解释连接为何能跨过载图继续使用。 [初始化驱动 · PendingNetGame.cpp:34](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L34) · [改变驱动归属 · NetDriver.cpp:6611](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetDriver.cpp#L6611) |
| `MakeSureMapNameIsValid`、`CancelPending` | 校验目标地图名，或清理待连接对象、关闭待连接服务端连接及对应命名驱动 | 用于失败与重试，和正常接管驱动的分支分开。 [地图检查 · UnrealEngine.cpp:14453](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14453) · [取消 Pending:14742](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14742) |
| `UNetDriver::TickDispatch`、`TickFlush` | Dispatch 阶段推进收包和连接处理，Flush 阶段处理发送端与复制等后续网络工作。默认 IP Driver 再落实到 socket 收发 | 对照引擎一帧如何把网络数据交给 World。 [驱动接收 · NetDriver.cpp:2263](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetDriver.cpp#L2263) · [驱动发送:953](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetDriver.cpp#L953) |
| `FNetworkNotify`、`UControlChannel` | Notify 是 Driver 回调世界或 pending 对象的接口。Control Channel 读取消息编号，按握手阶段校验，再交给 Notify | 确定某个 `NMT_*` 会到达服务器 World 还是客户端 PendingNetGame。 [控制信道入口 · DataChannel.cpp:1708](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L1708) · [调用 Notify:1890](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L1890) |
| `FNetControlMessage<...>::Send/Receive` | 用约定的消息 ID 和字段类型来序列化控制消息。比如 `Welcome` 包含三个字符串，而 `Join` 只有消息类型 | 从这里核对地图、票据、连接参数分别在哪条消息出现。 [消息编解码 · DataChannel.h:96](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Public/Net/DataChannel.h#L96) · [消息定义:153](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Public/Net/DataChannel.h#L153) |
| `UNetConnection::FlushNet`、`SetClientLoginState` | 前者推进当前发送缓冲；后者改变服务器端对这条连接的登录阶段，供消息顺序判定使用 | 包已提交发送、连接已 Welcome、该连接已有 PC 是三个独立状态。 [FlushNet · NetConnection.cpp:2112](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L2112) · [登录状态:5162](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetConnection.cpp#L5162) |
| `UActorChannel`、`UPackageMapClient::SerializeNewActor` | Actor Channel 管理一条连接上的 Actor 数据。PackageMap 以网络 GUID 解析引用，动态 Actor 需要时使用序列化的原型和值在客户端 World 创建 | 用于经典复制的 Actor 生成，和控制信道的 Login/Join 分开。 [Actor Channel · DataChannel.cpp:3087](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L3087) · [解析 Actor · PackageMapClient.cpp:456](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PackageMapClient.cpp#L456) · [客户端构建:728](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PackageMapClient.cpp#L728) |
| `AActor::PostNetInit`、`APawn::PawnClientRestart` | 前者在复制 Actor 初始数据建立后，视 World 开局状态分派 Actor 的 BeginPlay。后者重启 Pawn，需要时为本机玩家创建输入组件并设置相机 | Actor 生命周期就绪与玩家接管分别在这里继续处理。 [网络 Actor 初始化 · Actor.cpp:4121](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Actor.cpp#L4121) · [Pawn 客户端重启 · Pawn.cpp:466](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Pawn.cpp#L466) |

### 三个容易看错的信号

| 信号 | 此时能确认什么 | 接下来可观察 |
| --- | --- | --- |
| `NMT_Welcome` | 服务器允许继续，客户端知道服务器的地图 | 客户端地图加载、`NMT_Join` |
| `PostLogin` / 客户端正式 PC 的 `ReceivedPlayer` | 前者表示服务器绑定该玩家，后者表示客户端已绑定收到的 PC | GameMode 的开局规则和客户端 Pawn 准备状态 |
| 客户端 `AcknowledgePossession` 收到有效 Pawn | 本机收到服务器控制的 Pawn，可以继续初始化依赖 Pawn 的界面和输入 | 项目特有的角色数据、能力和输入组件就绪 |

服务端接收控制消息由 `UControlChannel` 分派，Actor 复制是另一条路径。即使开发环境选择 Iris，仍可从 Controller 的接收与绑定代码追踪，Iris 的 Actor bridge 也会调用 `OnActorChannelOpen`。 [控制信道 · DataChannel.cpp:1708](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L1708) · [Iris Actor bridge · ActorReplicationBridge.cpp:758](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Net/Iris/ReplicationSystem/ActorReplicationBridge.cpp#L758)

## 4. 编辑器启动、点 Play 与对照

### 编辑器先启动，PIE 再启动

`EditorInit` 走编辑器的 Engine 类。打开的编辑器地图用于编辑。点击 Play 后，`UEditorEngine::Tick` 消费待启动的请求，`StartPlayInEditorSession` 根据 Play 设置创建对应的实例。当前进程内每个 PIE 实例有自己的 `FWorldContext`、`UGameInstance` 和 Play World。多人同进程测试共享进程与 `GEngine`，各世界仍分别承担服务器或客户端角色。 [EditorInit · UnrealEdGlobals.cpp:98](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/UnrealEdGlobals.cpp#L98) · [启动队列 · EditorEngine.cpp:1901](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp#L1901) · [StartPlayInEditorSession · PlayLevel.cpp:2541](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2541) · [CreateInnerProcessPIEGameInstance:2939](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2939)

```mermaid
flowchart TD
    A["打开编辑器<br/>Editor World 用于编辑"] --> B["Play 请求 → Editor Tick → StartPlayInEditorSession"]
    B --> C{"这个实例如何运行？"}
    C -->|当前进程| D["创建 PIE WorldContext 与 GameInstance"]
    C -->|外部进程| E["LaunchNewProcess<br/>进入对应游戏或服务器启动路径"]
    D --> F{"该实例是远程客户端？"}
    F -->|是| G["CreatePIEWorldFromEntry<br/>临时入口 World"]
    F -->|否| H["通常复制编辑器地图为 PIE World"]
    G --> I["Browse 127.0.0.1:端口<br/>走握手与 Join"]
    H --> J["设置 GameMode，初始化 Actor"]
    J --> K["如有 LocalPlayer，创建本机 Controller"]
    K --> L["如为 Listen 或专服侧，启动监听"]
    L --> M["World BeginPlay"]
```

- **PIE Standalone 与 Listen/Dedicated 的服务器侧。** `InitializeForPlayInEditor` 通常复制编辑器地图，也支持覆盖地图。 `StartPlayInEditorGameInstance` 在已创建的 Play World 上设置 GameMode、初始化 Actor、为存在的 LocalPlayer 生成 PC，再在 `PIE_ListenServer` 分支开启监听。内置专服实例可用 Listen 的 PIE 启动选项配合 `Params.bRunAsDedicated` 表达，没有本机玩家。与运行时 `LoadMap` 的显式 Listen 顺序比较时，请分别看这两条入口。 [PIE World 初始化 · GameInstance.cpp:278](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L278) · [PIE 本机玩家和 Listen:497](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L497) · [PIE 实例模式选择 · PlayLevel.cpp:2795](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2795)
- **PIE Client。** `InitializeForPlayInEditor` 先调用 `CreatePIEWorldFromEntry` 建立临时入口 World。启动后 `Browse` 到本机的 PIE 服务器端口，后续仍是 PendingNetGame、服务器发地图和 `NMT_Join`。编辑器 Tick 也会驱动 `TickWorldTravel`。PIE 地图包名前缀如 `UEDPIE_0_` 用于实例隔离，比较逻辑地图路径时可以用 `UWorld::RemovePIEPrefix`。 [PIE 客户端的入口 World · GameInstance.cpp:316](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L316) · [自动连接:413](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L413) · [PIE travel tick · EditorEngine.cpp:1986](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp#L1986) · [RemovePIEPrefix · World.cpp:8202](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L8202)
- **编辑器里的 Standalone Game 与 SIE。** 新进程的 Standalone Game 由编辑器构造命令行并启动游戏进程。SIE 是模拟与编辑查看路径，常规的本地玩家控制在切换到 Possess 后验证。编辑器的 `OnLoginPIEComplete` 属于编辑器启动中可选的 Online Subsystem 身份流程，你自己的 HTTPS 登录界面仍由游戏代码驱动。 [新进程入口 · PlayLevelNewProcess.cpp:12](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevelNewProcess.cpp#L12) · [OnLoginPIEComplete · PlayLevel.cpp:1563](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1563) · [Epic PIE 与 SIE](https://dev.epicgames.com/documentation/en-us/unreal-engine/ineditor-testing-play-and-simulate-in-unreal-engine)

### 编辑器点击 Play 后，PlayLevel 怎样分配实例

```mermaid
flowchart TD
    A["点击 Play → RequestPlaySession<br/>保存请求并复制 EditorPlaySettings"] --> B["下一次 Editor Tick 消费请求"]
    B --> C{"请求在哪运行？"}
    C -->|外部游戏进程| D["StartPlayInNewProcessSession<br/>组装 URL、项目路径和进程参数"]
    D --> E["LaunchNewProcess → 子进程走自身的 Engine 启动"]
    C -->|编辑器内| F["StartPlayInEditorSession"]
    F --> G{"Play As Client 或要求额外专服？"}
    G -->|否| H["按请求数分配实例"]
    G -->|是| I{"允许多进程？"}
    I -->|是| J["先启动外部专服<br/>计数时无需再加同进程专服"]
    I -->|否| K["额外分配一个同进程专服实例"]
    J --> H
    K --> H
    H --> L{"实例角色"}
    L -->|额外专服| M["Listen 启动参数，bRunAsDedicated=true<br/>无本机视口"]
    L -->|Listen 房主| N["首个游戏实例为 Listen<br/>有本机玩家"]
    L -->|远程客户端| O["PIE_Client<br/>建立临时入口 World"]
    L -->|独立本地| P["PIE_Standalone<br/>准备地图副本"]
    M --> Q["CreateNewPlayInEditorInstance"]
    N --> Q
    O --> Q
    P --> Q
    Q --> R["准备实际进程或 PIE 上下文<br/>适用时等待 Online PIE 登录回调"]
```

`StartQueuedPlaySessionRequestImpl` 根据请求把运行交给同进程的 `StartPlayInEditorSession`，或者交给 `StartPlayInNewProcessSession`。在 `StartPlayInEditorSession` 中，Play As Client 自带专服需求，Play Standalone 可以用 `bLaunchSeparateServer` 再启动一个服。若已经启动外部专服，循环只需安排所请求的游戏窗口。若同进程还要建专服，就多安排一个实例，给索引 0 传 `PIE_ListenServer` 启动值和 `bRunAsDedicated=true`。Listen 房主模式的索引 0 有本机玩家，后续窗口则转为 `PIE_Client`。 [请求分支 · PlayLevel.cpp:1071](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1071) · [是否需要专服:2794](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2794) · [实例 NetMode 分配:2836](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2836)

例如，选择两个 Play As Client 窗口且开启同进程时，常规结果是 **一个专服 World 加两个远程客户端 World**。三个 GameInstance 可以在一个进程里同时存在。项目若用进程级静态变量保存“当前账号、当前玩家或当前 World”，同进程 PIE 会共享这份变量。用 GameInstanceSubsystem 持有每个独立登录会话时，状态的归属才与各自的 WorldContext 一致。

**主干伪代码**

```cpp
// StartPlayInEditorSession 的实例分配
bool NeedsServer = (RequestedNetMode == PIE_Client) || LaunchSeparateServer;
bool AlreadyLaunchedServer = NeedsServer && !RunUnderOneProcess;
if (AlreadyLaunchedServer)
    LaunchNewProcess(Request, 0, PIE_ListenServer, /*Dedicated=*/true);

bool AddInProcessDedicated = NeedsServer && !AlreadyLaunchedServer;
int Count = Max(RequestedClients, 1) + (AddInProcessDedicated ? 1 : 0);
for (int Index = 0; Index < Count; ++Index)
{
    bool Host = Index == 0 && (RequestedNetMode == PIE_ListenServer || AddInProcessDedicated);
    EPlayNetMode Mode = RequestedNetMode;
    if (Host)
        Mode = PIE_ListenServer;
    else if (RequestedNetMode == PIE_ListenServer)
        Mode = PIE_Client;
    CreateNewPlayInEditorInstance(Request, Host && AddInProcessDedicated, Mode);
}
```

每个实例可能还先走编辑器 Online Subsystem 的 PIE 登录，或直接以已完成状态进创建回调。该回调的 `_Deferred` 版本使用游戏线程上的下一帧，之后才进入 `CreateInnerProcessPIEGameInstance`。外部进程有独立的启动循环，编辑器构造命令行时用相应的服务器或游戏参数，进程间没有共享 GameInstance。 [创建单个实例及等待登录 · PlayLevel.cpp:1753](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1753) · [异步登录回调:1563](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1563) · [外部进程命令行 · PlayLevelNewProcess.cpp:62](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevelNewProcess.cpp#L62)

### 一个 PIE 实例的 World 和 Viewport 如何接好

```mermaid
sequenceDiagram
    participant ED as UEditorEngine
    participant GI as 此实例的 UGameInstance
    participant PW as 此实例的 PIE World
    participant LP as Viewport 和 LocalPlayer
    ED->>GI: CreateInnerProcessPIEGameInstance
    GI->>GI: 绑定 PIE WorldContext 和角色参数
    alt PIE_Client
        GI->>PW: CreatePIEWorldFromEntry
    else 权威或单机 PIE
        GI->>PW: CreatePIEWorldByDuplication
    end
    GI->>PW: 设置当前 World 和初始 NetMode
    GI->>GI: Init
    ED->>PW: PostCreatePIEWorld → InitWorld
    opt 有本机玩家的实例
        ED->>LP: 初始化视口和 SetupInitialLocalPlayer
    end
    ED->>GI: StartPlayInEditorGameInstance
    alt 远程 PIE 客户端
        GI->>GI: Browse 本机游戏服务器地址
    else 权威或单机 PIE
        GI->>PW: SetGameMode → InitializeActorsForPlay
        opt 有本机玩家
            LP->>PW: SpawnPlayActor
        end
        opt 服务侧
            GI->>PW: EnableListenServer
        end
        GI->>PW: BeginPlay
    end
```

1. **先建立上下文。** `InitializeForPlayInEditor` 按实例 ID 找到或创建 `EWorldType::PIE` 的上下文，保存 `PIEInstance`、`RunAsDedicated` 和 `OwningGameInstance`。有这些字段之后，才能根据当前 PIE 实例构造正确的包名、区分运行角色。 [保存 PIE 上下文 · GameInstance.cpp:278](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L278)
2. **复制世界或造入口。** 单机/服务器侧通常调用 `CreatePIEWorldByDuplication`，把编辑器关卡映射到按实例命名的新包，并为流送关卡与软引用准备 PIE 重映射。 `CreatePIEWorldFromEntry` 则直接 `UWorld::CreateWorld` 作为网络客户端的临时入口，并写 PIE 实例信息。源代码虽然最后给 `PlayWorldMapName` 写了项目默认地图名，这个入口函数并不把默认地图完整加载来运行。 [复制 PIE World · PlayLevel.cpp:2282](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2282) · [空入口 World:2398](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2398)
3. **让初始化就能识别 NetMode。** GameInstance 先给新 World 设置初始 PIE NetMode，再绑定 `SetGameInstance` 和 `SetCurrentWorld`，调用自己的 `Init`，之后由 `PostCreatePIEWorld` 执行 `InitWorld`。 `UWorld::InternalGetNetMode` 在驱动还没创建时可使用 PIE 初始模式。驱动存在后，PIE 专服也能通过上下文的 `RunAsDedicated` 保持专服语义，即使进程本身是编辑器。 [初始 NetMode · GameInstance.cpp:350](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L350) · [PostCreatePIEWorld · PlayLevel.cpp:2370](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2370) · [World NetMode · World.cpp:8461](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L8461) · [Driver NetMode · NetDriver.cpp:1971](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/NetDriver.cpp#L1971)
4. **最后给有窗口的实例做本机输入。** `CreateInnerProcessPIEGameInstance` 判断 `bRunAsDedicated`，普通窗口走 Viewport 和 `SetupInitialLocalPlayer`。随后可应用 GameMode 覆盖并调用 `StartPlayInEditorGameInstance`。客户端分支组装 `127.0.0.1:端口` 并用 `TRAVEL_Absolute` 浏览。其他实例在已有 World 中启动规则和 Actor。 [专服与视口分支 · PlayLevel.cpp:2982](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L2982) · [创建 LocalPlayer:3051](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L3051) · [启动实例:3141](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L3141) · [客户端 Browse · GameInstance.cpp:413](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L413)

#### 编辑器辅助函数分别在何时改变状态

| 类或函数 | 输入和具体效果 |
| --- | --- |
| `UEditorEngine::Init`、`FUnrealEdMisc::OnInit` | 前者建立编辑器 Engine 的运行环境，后者在外层编辑器初始化中处理编辑器工具与适用的启动地图。启动地图供编辑器使用，点击 Play 后才生成相应的 PIE World。 [Editor Init · EditorEngine.cpp:1124](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp#L1124) · [编辑器启动地图 · UnrealEdMisc.cpp:373](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/UnrealEdMisc.cpp#L373) |
| `FRequestPlaySessionParams`、`RequestPlaySession` | 参数结构打包目标窗口、运行目的地、地图覆盖和起点等信息。请求函数保存它，并复制一份 EditorPlaySettings 到临时包，供本次启动调整选项。真正启动交给后续 Tick。 [请求类型 · PlayInEditorDataTypes.h:126](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Public/PlayInEditorDataTypes.h#L126) · [保存请求 · PlayLevel.cpp:949](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L949) |
| `FGameInstancePIEParameters`、`CreateNewPlayInEditorInstance` | 把某个实例的 NetMode、专服标记、地图覆盖等信息交给新建游戏实例的流程。适用的本进程实例会先记录自己的 PIE WorldContext 和等待登录标志，异步回调将来按句柄找到它。 [实例参数 · GameInstance.h:110](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Engine/GameInstance.h#L110) · [建立实例及参数 · PlayLevel.cpp:1753](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1753) |
| `OnLoginPIEComplete_Deferred` | 先通过句柄确认上下文仍存在，避免 PIE 已停止时继续创建对象。然后处理登录结果、建立实例，并在成功创建 GameInstance 后清除其等待 OnlineSubsystem 的标志。 [回调实现 · PlayLevel.cpp:1570](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1570) |
| `BuildPlayWorldURL`、`SpawnPlayFromHereStart` | 前者合并 PIE 地图名、观战和项目选项。后者读取本次请求的起点和旋转，按需创建临时 PIE 起点，影响默认 GameMode 的 PlayerStart 选择。 [URL 拼装 · PlayLevel.cpp:1382](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1382) · [起点覆盖:1403](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L1403) |
| `EnableListenServer` | 检查当前 World 及 NetMode，把端口覆盖和 Listen 选项写到持久 URL。没有 NetDriver 时才调用 `World->Listen`，已有监听则继续使用。 [启动监听 · GameInstance.cpp:1304](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L1304) |
| `UEditorEngine::Tick`、`EndPlayMap` | 编辑器 Tick 驱动每个符合条件的 PIE 上下文的 Travel 与世界运行。结束 PIE 时走清理 Play World 和会话引用的路径，编辑器场景仍由自己的上下文维护。 [PIE Tick · EditorEngine.cpp:1986](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp#L1986) · [结束 PIE · PlayLevel.cpp:222](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/PlayLevel.cpp#L222) |

| 模式 | 地图来源 | 权威 GameMode | 玩家 Controller 从哪来 | 是否走网络 PreLogin |
| --- | --- | --- | --- | --- |
| 打包单机或 `-game` 加载本地地图 | 默认地图或启动参数 | 本地 World | 本地 GameMode 创建自己的 PC | 本机玩家不走 |
| Listen Server 房主 | 启动地图，运行时可带 `?listen` | 房主的 World | 本机 PC 由本地路径创建，来客的 PC 由服务器 Join 路径创建 | 来客走 |
| Dedicated Server | ServerDefaultMap 或服务器参数 | 专服 World | 等待每个连接的 `NMT_Join` 后创建 | 远程玩家走 |
| 远程客户端 | 入场时由服务器 Welcome 指定 | 服务器 World | 本地临时 PC，随后绑定服务器复制来的正式 PC | 服务器对该客户端执行 |
| 一般 PIE Standalone | 编辑器地图的 PIE 副本 | PIE World | 本地 GameMode 创建 | 本机玩家不走 |
| 多人 PIE 客户端 | 先入口 World，再加载服务器地图的 PIE 版本 | PIE Listen/Dedicated World | 走远程客户端的接收与绑定路径 | 走 |

用 `GetWorld()->GetNetMode()`、`PC->HasAuthority()`、`PC->IsLocalController()` 区分世界、权威和本机控制。Listen 房主通常三个观察结果是 `NM_ListenServer / true / true`，远端玩家在服务端是 `NM_ListenServer 或 NM_DedicatedServer / true / false`，在所属客户端是 `NM_Client / false / true`。临时占位 PC 的角色是例外，识别真正的游戏 PC 可用你的正式子类加 `IsLocalController()`。

## 5. UML 与类的责任

```mermaid
classDiagram
    direction TB
    class FEngineLoop {
        +PreInit()
        +Init()
        +Tick()
    }
    class UEngine {
        +Browse()
        +LoadMap()
        +TickWorldTravel()
    }
    class UGameInstance
    class FWorldContext
    class UWorld
    class UPlayer
    class UGameViewportClient
    class ULocalPlayer
    class UNetConnection
    class UGameEngine
    class UEditorEngine
    class UUnrealEdEngine
    class UPendingNetGame
    class UNetDriver
    class AGameModeBase
    class AGameSession
    class AGameStateBase
    class APlayerController
    class APlayerState
    class APawn
    class APlayerStart
    UEngine <|-- UGameEngine
    UEngine <|-- UEditorEngine
    UEditorEngine <|-- UUnrealEdEngine
    UPlayer <|-- ULocalPlayer
    UPlayer <|-- UNetConnection
    FEngineLoop --> UEngine : drives
    UEngine *-- FWorldContext : manages
    FWorldContext --> UWorld : current World
    FWorldContext --> UGameInstance
    FWorldContext --> UPendingNetGame : while joining
    UGameInstance --> ULocalPlayer : local players
    UGameViewportClient --> ULocalPlayer : initializes
    UPendingNetGame --> UNetDriver : starts
    UWorld --> UNetDriver : active gameplay
    UNetDriver --> UNetConnection
    UWorld --> AGameModeBase : authority only
    AGameModeBase --> AGameSession : admission
    AGameModeBase --> AGameStateBase : initializes
    AGameModeBase --> APlayerController : creates
    AGameModeBase --> APlayerStart : chooses
    APlayerController --> UPlayer : binds
    APlayerController --> APlayerState : player data
    APlayerController --> APawn : possesses
    AGameStateBase --> APlayerState : PlayerArray
```

类图只标出启动、联网和生成所用的关系。 `FWorldContext` 是引擎管理的结构体，随 Travel 改变的是当前 `UWorld`。关联箭头表达这条流程中的引用关系。

| 类 | 用途和阅读入口 |
| --- | --- |
| `FEngineLoop`、`UEngine` | 驱动进程生命周期。Engine 管理世界上下文、加载地图、推进 travel。 [FEngineLoop::Init](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Launch/Private/LaunchEngineLoop.cpp#L4804) · [UEngine::Browse](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14532) |
| `UGameEngine`、`UEditorEngine`、`UUnrealEdEngine` | 运行游戏与编辑器的两类 Engine。编辑器的引擎派生类负责编辑器运行，PIE 由 UnrealEd 里的 PlayLevel 代码调度。 [GameEngine Tick](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L1644) · [EditorEngine Tick](UnrealEngine-5.4.4-release/Engine/Source/Editor/UnrealEd/Private/EditorEngine.cpp#L1573) |
| `FWorldContext`、`UWorld`、`AWorldSettings` | 上下文保存当前世界、待连接对象、travel URL 和 PIE 标识。World 承载关卡、Actor 与网络世界，WorldSettings 保存地图级设置并通知 Actor 开始游戏。 [FWorldContext](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Engine/Engine.h#L340) · [UWorld::InitWorld](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L2067) · [NotifyBeginPlay](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/WorldSettings.cpp#L296) |
| `UGameInstance`、`UGameInstanceSubsystem` | 跨普通地图切换保留会话对象，适合管理登录、配服与 Travel 状态。每个进程或 PIE 实例有自己的内存，客户端的普通 GameInstance 字段不会自动传给专服。 [GameInstance::Init](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L96) |
| `UGameViewportClient`、`ULocalPlayer`、`UPlayer` | 视口负责本机显示和本机玩家建立。LocalPlayer 表示某个本机参与者，跨普通 Travel 可以重新关联 PC。`UPlayer` 是 LocalPlayer 和 NetConnection 的公共基类，也是 `APlayerController::SetPlayer` 的参数。 [SetupInitialLocalPlayer](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameViewportClient.cpp#L2429) · [ULocalPlayer 声明](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Engine/LocalPlayer.h#L171) · [SetPlayer](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L4885) |
| `UPendingNetGame`、`UNetDriver`、`UNetConnection` | PendingNetGame 维护加入过程，NetDriver 管理连接和驱动网络通信，NetConnection 表示一条远端连接及其控制消息与频道。服务器端的 `PC->Player` 指向对应连接。 [PendingNetGame::InitNetDriver](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L34) · [UNetConnection 声明](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Engine/NetConnection.h#L273) |
| `AGameModeBase`、`AGameSession` | 权威规则、入场控制、Controller 类、默认 Pawn 与重生位置。GameSession 参与准入、注册和在线会话管理。 `AGameMode` 是带比赛状态机的派生版本，项目可再覆盖开局条件。 [PreLogin 与 Login](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L674) · [GameMode 声明](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/GameFramework/GameMode.h#L35) |
| `AGameStateBase`、`APlayerState` | 公共比赛状态和玩家公开状态的复制载体。客户端可通过 GameState 的 `PlayerArray` 观察玩家，私有账号票据和后端记录应留在服务器。 [AddPlayerState](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameStateBase.cpp#L122) · [PlayerState 初始化](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerState.cpp#L145) |
| `APlayerController`、`APawn`、`APlayerStart` | Controller 代表玩家的控制与所属连接，Pawn 是场景里被控制的实体，PlayerStart 提供出生候选点。角色的存档坐标应落在 Pawn 的权威生成流程中。 [ChoosePlayerStart](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1096) · [SpawnDefaultPawnAtTransform](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1228) · [AController::Possess](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Controller.cpp#L304) |

### 读这些类时要区分哪个层级

| 类或结构 | 负责保留或管理的数据 | 适合从这里回答的问题 |
| --- | --- | --- |
| `UClass`、`UObject`、`UPackage` | UClass 表示反射类，具体 UObject 实例有类、名字和 Outer。UPackage 提供顶层的对象路径和保存、装载边界，临时包提供运行时顶层归属 | 蓝图和配置选中的究竟是什么类，新建实例的 Outer 是谁，地图包里如何找到 World。 [反射类查找 · UObjectGlobals.cpp:1459](UnrealEngine-5.4.4-release/Engine/Source/Runtime/CoreUObject/Private/UObject/UObjectGlobals.cpp#L1459) · [UPackage 定义 · Package.h:146](UnrealEngine-5.4.4-release/Engine/Source/Runtime/CoreUObject/Public/UObject/Package.h#L146) |
| `UGameMapsSettings`、`UGameUserSettings` | 前者保存项目采用的默认地图、GameInstance 和 GameMode 类，后者读入机器上用于游戏运行的画质、窗口等用户设置 | 进程启动选什么地图和类，什么时候应用本机显示与性能设置。 [默认地图入口 · EngineSettingsModule.cpp:89](UnrealEngine-5.4.4-release/Engine/Source/Runtime/EngineSettings/Private/EngineSettingsModule.cpp#L89) · [用户设置定义 · GameUserSettings.h:38](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/GameFramework/GameUserSettings.h#L38) |
| `UEngineSubsystem`、`UGameInstanceSubsystem` | 把服务生命周期绑定到各自宿主。在同进程 PIE 里，Engine 级服务和每个 GameInstance 的会话服务属于不同层次 | 登录请求能否跨载图保留，多个 PIE 窗口的登录状态是否隔离。 [EngineSubsystem 定义](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Public/Subsystems/EngineSubsystem.h#L21) · [GameInstanceSubsystem 定义](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Public/Subsystems/GameInstanceSubsystem.h#L16) |
| `ULevel`、`AActor`、`USceneComponent` | Level 管理关卡中的 Actor。Actor 表示有世界生命周期的一项游戏对象。SceneComponent 持有能参与附着和变换的空间关系 | 地图、关卡、实体和空间父子关系在哪里查。武器附着到角色手上的关系通常从 SceneComponent 查。 [Level](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Engine/Level.h#L401) · [Actor](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/GameFramework/Actor.h#L195) · [SceneComponent](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Components/SceneComponent.h#L88) |
| `UGameViewportClient`、`SWindow`、`SViewport`、`FSceneViewport` | ViewportClient 管游戏视口的逻辑，窗口与视口控件通过 SceneViewport 接上具体绘制和输入接口 | 窗口已创建、LocalPlayer 已存在、游戏场景画面已可呈现，这些状态各自是什么。 [视口对象接线 · GameEngine.cpp:249](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameEngine.cpp#L249) · [SceneViewport 定义](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Public/Slate/SceneViewport.h#L34) |
| `AController`、`APlayerController`、`APawn` | Controller 管控制关系，PlayerController 增加本机输入与所属网络玩家的能力。Pawn 是能被接管的场景实体，可替换或重生 | 为什么玩家仍在线但角色死亡，为什么出生坐标应传到 Pawn 的创建逻辑。 [Controller](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/GameFramework/Controller.h#L40) · [Pawn](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/GameFramework/Pawn.h#L42) · [玩家接管 · PlayerController.cpp:832](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L832) |
| `UOnlineSession`、`AGameSession` | GameInstance 的 OnlineSession 对象负责项目的在线会话接口。GameMode 的 GameSession Actor 在权威 World 管容量、入场与玩家注册 | 首个 GameInstance 初始化了什么在线设施，某条远程连接为什么被规则接受或拒绝。 [GameInstance::Init · GameInstance.cpp:96](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameInstance.cpp#L96) · [GameSession 准入 · GameSession.cpp:220](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameSession.cpp#L220) |
| `UChannel`、`UControlChannel`、`UActorChannel` | Channel 在同一连接上划分数据语义。控制信道携带连接和入场消息，经典 Actor 信道携带复制对象的数据 | 连接建立、登录准入、Controller 复制分别走哪条信息通路。 [基础 Channel](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Classes/Engine/Channel.h#L56) · [控制消息 · DataChannel.cpp:1708](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L1708) · [Actor 数据处理:3087](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/DataChannel.cpp#L3087) |

### 结合你正在看的 Lyra

Lyra 配置选择 `L_LyraFrontEnd`、`B_LyraGameInstance` 与 `B_LyraGameMode`。你已经打开过的 `UCommonGameInstance` 是 Lyra 插件中的 GameInstance 扩展，提供用户会话、请求与错误处理等逻辑。Lyra 的 `ALyraGameMode::HandleStartingNewPlayer_Implementation` 等待 Experience 就绪，`OnExperienceLoaded` 再尝试启动先前已登录且没有 Pawn 的玩家。因此在 Lyra 上做这套登录时，应把可信出生信息保留到 **Experience 完成之后的服务器重生路径**。下文示例以原生 `AGameModeBase` 为基类，避免覆盖掉这些 Lyra 特有的规则。 [Lyra 启动配置 · DefaultEngine.ini:66](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Config/DefaultEngine.ini#L66) · [CommonGameInstance.h:24](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Plugins/CommonGame/Source/Public/CommonGameInstance.h#L24) · [OnExperienceLoaded · LyraGameMode.cpp:305](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L305) · [HandleStartingNewPlayer:391](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L391)

### Lyra 为什么 PostLogin 之后还可能没有 Pawn

- `ALyraGameMode::InitGame` 先走基类，安排下一帧解析 Experience。 `InitGameState` 这样就能先找到 GameState 上的 `ULyraExperienceManagerComponent`，安装或触发 Experience 就绪回调。待加载的 Experience 可以决定 PawnData 和默认 PawnClass。 [安排 Experience 初始化 · LyraGameMode.cpp:80](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L80) · [注册完成回调:452](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L452) · [默认 Pawn 类:332](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L332)
- 玩家先到时，`HandleStartingNewPlayer` 暂不调用基类。Experience 就绪后，`OnExperienceLoaded` 遍历世界的 PlayerController，检查 PC 存在、没有 Pawn 以及 `PlayerCanRestart`，然后调用 `RestartPlayer`。如果玩家到得更晚，`HandleStartingNewPlayer` 本身会进入基类的开局与重生。两个入口汇合于服务器重生链。 [先到玩家的重生 · LyraGameMode.cpp:305](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L305) · [后到玩家的开局门槛:391](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L391)
- Lyra 的 `ChoosePlayerStart` 可以委托给 GameState 上的 `ULyraPlayerSpawningManagerComponent`。若你的保存位置对应一个 Lyra 出生锚点，可以接进该组件的选点逻辑。若保存的是已校验的坐标，可在确认 Experience 与 `PlayerCanRestart` 后，从共同的重生入口接入 `RestartPlayerAtTransform`，保留 Lyra 的 `SpawnDefaultPawnAtTransform` 和 `FinishRestartPlayer`。消费初次出生记录时区分首次加入和后续复活。 [Lyra 的 Pawn Spawn:345](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L345) · [选点和完成重生:401](UnrealEngine-5.4.4-release/Samples/Games/Lyra/Source/LyraGame/GameModes/LyraGameMode.cpp#L401)
## 6. 先登录再进游戏服务器的实现

### 接口和数据的归属

前端启动在 `/Game/Maps/L_Login`，由本地的 `LoginGameMode` 和 `LoginPlayerController` 显示 UMG。普通前端地图已经有自己的本地 Controller，可操作按钮、光标和输入框。**登录前无需创建游戏服务器上的正式 Controller。** HTTP 请求本身也不依赖 Controller，下例由 GameInstanceSubsystem 持有登录状态，并直接在该 World 上调用 Engine 的 Travel API。

```mermaid
sequenceDiagram
    actor User as 玩家
    participant UI as L_Login / WBP_Login
    participant GI as 客户端 EntrySubsystem
    participant Auth as 登录与配服服务
    participant GS as 权威游戏服务器
    User->>UI: 提交账号和角色
    UI->>GI: SignIn
    GI->>Auth: HTTPS POST /v1/game/join
    Auth->>Auth: 验证身份，查角色存档，选地图和服
    Auth->>GS: 可信服务通道登记短期票据和出生信息
    GS-->>Auth: 确认地图已就绪、登记成功
    Auth-->>GI: 游戏端点、票据、地图和可选预览位置
    GI->>GS: UE Travel 及握手，NMT_Login 带票据
    GS->>GS: PreLogin 检查票据
    GS-->>GI: NMT_Welcome，当前地图
    GI->>GI: 客户端加载该地图
    GI->>GS: NMT_Join
    GS->>GS: Login 消费票据，创建并绑定正式 PC
    GS->>GS: HandleStartingNewPlayer → 按可信存档生成 Pawn 并 Possess
    GS-->>GI: PC 与 Pawn 到达本机
    GI-->>User: 切换为游戏输入
```

登录与配服服务可以和游戏服务器在同一台机器上，用不同的服务端口。典型部署中，客户端对登录服务发 HTTPS，随后对游戏服务端点建立 UE 游戏连接。登录服务查询该角色的存档，选一台已经加载指定地图的游戏服务器，并经服务间认证的通道登记保留信息。登记应先成功，再给客户端发成功响应。若服务器需要换图，配服服务等待它完成再发端点，或者分配一台已加载目标地图的新服。

示例接口 `POST /v1/game/join` 接收 `account`、`password`、`character_id`。由登录服务验证角色归属，并返回如下信息。示例中的票据字段是占位符，运行时由服务使用密码学安全随机源生成 32 字节，再编码为 64 个小写十六进制字符。

```json
{
  "host": "game-17.example.com",
  "port": 7777,
  "map": "/Game/Maps/L_Forest",
  "ticket": "<一次性票据>",
  "spawn_preview": { "x": 1200, "y": -450, "z": 210, "yaw": 90 }
}
```

```mermaid
flowchart TD
    A["前端 Level 的本机 PC 显示 WBP_Login"] --> B["Widget → GameEntrySubsystem.SignIn"]
    B --> C{"输入有效且当前没有登录或加入请求？"}
    C -->|否| D["保留当前请求或显示输入错误"]
    C -->|是| E["设置 ActiveRequest → Authenticating<br/>异步发送 HTTPS"]
    E --> F{"身份与角色归属通过？"}
    F -->|否| X["返回失败 → 前端可重新提交"]
    F -->|是| G["配服：选已加载目标地图的游戏实例"]
    G --> H["服务器解析可信出生点<br/>RegisterTrustedReservation"]
    H --> I{"游戏服务器确认登记成功？"}
    I -->|否| X
    I -->|是| J["返回 host、port、map、ticket"]
    J --> K{"OnJoinReply 对应当前请求？"}
    K -->|否| U["忽略过时回调"]
    K -->|是| V{"响应成功并且字段有效？"}
    V -->|否| X
    V -->|是| L["保存票据 → Connecting<br/>SetClientTravel 到游戏端点"]
    L --> M["连接与 Challenge<br/>LocalPlayer 在 NMT_Login 填入票据"]
    M --> N["继续下面的验证、载图和正式入场"]
```

| 字段 | 用法 |
| --- | --- |
| `host`、`port` | UE Travel 的游戏连接端点。示例支持 IPv4 和 DNS 域名 |
| `map` | 前端可显示的地图预期。实际地图以游戏服务器的 `NMT_Welcome` 为准，服务端要校验当前服确实承载该地图 |
| `ticket` | 只能进入目标服的短期一次性票据。放进 UE 游戏登录选项，服务端查到它对应的可信记录 |
| `spawn_preview` | 前端可选展示数据。下例不需要解析它。实际 Pawn 使用游戏服务器收到的可信位置或 Checkpoint ID |

如果你说的“地图位置”是世界地图上的区域 ID，可以由配服服务把区域 ID 映射为游戏实例，再把地图包名、出生锚点或坐标登记给该服。客户端只用这些信息展示等待界面。坐标例子用 UE 世界空间，单位厘米，偏航角用度。对于地形变化、World Partition 或存档版本变化，优先在服务器将稳定的 `CheckpointId` 解析成当前地图安全的 `FTransform`。

### 客户端 C++ 示例

以下头文件和实现可放在**你自己的 UE C++ 模块**。每个头文件的 `*.generated.h` 由该项目的 UHT 生成。已有游戏模块加入 `HTTP`、`Json` 依赖，保留原有依赖。示例的几个类都放在同一模块；跨模块调用时，为需要导出的类加项目的 `YOURMODULE_API`。

```csharp
// YourGame.Build.cs 构造函数中的增量
PrivateDependencyModuleNames.AddRange(new[] { "HTTP", "Json" });
```

```cpp
// GameEntry.h
#pragma once

#include "CoreMinimal.h"
#include "Engine/EngineBaseTypes.h"
#include "Engine/LocalPlayer.h"
#include "GameFramework/PlayerController.h"
#include "Interfaces/IHttpRequest.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "GameEntry.generated.h"

UENUM(BlueprintType)
enum class EEntryStage : uint8
{
    Idle, Authenticating, Connecting, ControllerReady, Playing, Failed
};

DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FEntryStageChanged, EEntryStage, Stage);

UCLASS()
class UGameEntrySubsystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:
    void Initialize(FSubsystemCollectionBase& Collection) override;
    void Deinitialize() override;

    UFUNCTION(BlueprintCallable)
    void SignIn(const FString& Account, const FString& Password, const FString& CharacterId);

    UPROPERTY(BlueprintReadOnly)
    EEntryStage Stage = EEntryStage::Idle;

    UPROPERTY(BlueprintReadOnly)
    FText StatusText;

    UPROPERTY(BlueprintAssignable)
    FEntryStageChanged OnStageChanged;

    FString GetJoinOption() const;
    void NotifyControllerReady();
    void NotifyPawnReady();

private:
    void OnJoinReply(FHttpRequestPtr Request, FHttpResponsePtr Response, bool bOk);
    void OnNetworkFailure(UWorld* World, UNetDriver* Driver, ENetworkFailure::Type Type,
        const FString& Error);
    void OnTravelFailure(UWorld* World, ETravelFailure::Type Type, const FString& Error);
    bool IsJoining() const;
    void SetStage(EEntryStage NewStage, const FText& Message);

    FHttpRequestPtr ActiveRequest;
    FString JoinTicket;
};

UCLASS()
class UEntryLocalPlayer : public ULocalPlayer
{
    GENERATED_BODY()
public:
    FString GetGameLoginOptions() const override;
};

UCLASS()
class AEntryPlayerController : public APlayerController
{
    GENERATED_BODY()
public:
    void ReceivedPlayer() override;
    void AcknowledgePossession(APawn* InPawn) override;
};
```

```cpp
// JoinTicketFormat.h
#pragma once
#include "CoreMinimal.h"

namespace GameEntry
{
    inline bool IsAsciiLetterOrDigit(TCHAR Ch)
    {
        return (Ch >= 'A' && Ch <= 'Z') || (Ch >= 'a' && Ch <= 'z') ||
            (Ch >= '0' && Ch <= '9');
    }

    inline bool IsTicket(const FString& Ticket)
    {
        if (Ticket.Len() != 64)
        {
            return false;
        }
        for (const TCHAR Ch : Ticket)
        {
            if (!(Ch >= '0' && Ch <= '9') && !(Ch >= 'a' && Ch <= 'f'))
            {
                return false;
            }
        }
        return true;
    }
}
```

```cpp
// GameEntry.cpp
#include "GameEntry.h"
#include "JoinTicketFormat.h"
#include "Dom/JsonObject.h"
#include "Engine/Engine.h"
#include "Engine/GameInstance.h"
#include "Engine/NetDriver.h"
#include "Engine/PendingNetGame.h"
#include "Engine/World.h"
#include "GameFramework/Pawn.h"
#include "HttpModule.h"
#include "Interfaces/IHttpResponse.h"
#include "Serialization/JsonReader.h"
#include "Serialization/JsonSerializer.h"
#include "Serialization/JsonWriter.h"

namespace
{
    bool IsGameHost(const FString& Host)
    {
        // This example expects an IPv4 address or a DNS name containing a dot.
        if (Host.Len() > 253 || !Host.Contains(TEXT(".")))
        {
            return false;
        }
        for (const TCHAR Ch : Host)
        {
            if (!GameEntry::IsAsciiLetterOrDigit(Ch) && Ch != '.' && Ch != '-')
            {
                return false;
            }
        }
        return true;
    }
}

void UGameEntrySubsystem::Initialize(FSubsystemCollectionBase& Collection)
{
    Super::Initialize(Collection);
    GEngine->OnNetworkFailure().AddUObject(this, &ThisClass::OnNetworkFailure);
    GEngine->OnTravelFailure().AddUObject(this, &ThisClass::OnTravelFailure);
}

void UGameEntrySubsystem::Deinitialize()
{
    if (GEngine)
    {
        GEngine->OnNetworkFailure().RemoveAll(this);
        GEngine->OnTravelFailure().RemoveAll(this);
    }
    if (ActiveRequest)
    {
        ActiveRequest->OnProcessRequestComplete().Unbind();
        ActiveRequest->CancelRequest();
        ActiveRequest.Reset();
    }
    JoinTicket.Reset();
    Super::Deinitialize();
}

void UGameEntrySubsystem::SignIn(const FString& Account, const FString& Password,
    const FString& CharacterId)
{
    if (ActiveRequest || IsJoining() || Stage == EEntryStage::Playing)
    {
        return;
    }
    if (Account.IsEmpty() || Password.IsEmpty() || CharacterId.IsEmpty())
    {
        SetStage(EEntryStage::Failed, FText::FromString(TEXT("请输入账号、密码和角色。")));
        return;
    }

    const TSharedRef<FJsonObject> Payload = MakeShared<FJsonObject>();
    Payload->SetStringField(TEXT("account"), Account);
    Payload->SetStringField(TEXT("password"), Password);
    Payload->SetStringField(TEXT("character_id"), CharacterId);
    FString Body;
    const auto Writer = TJsonWriterFactory<>::Create(&Body);
    FJsonSerializer::Serialize(Payload, Writer);

    const FHttpRequestRef Request = FHttpModule::Get().CreateRequest();
    Request->SetURL(TEXT("https://auth.example.com/v1/game/join")); // Replace with your HTTPS endpoint.
    Request->SetVerb(TEXT("POST"));
    Request->SetHeader(TEXT("Content-Type"), TEXT("application/json"));
    Request->SetContentAsString(Body);
    Request->SetTimeout(15.0f);
    Request->SetDelegateThreadPolicy(EHttpRequestDelegateThreadPolicy::CompleteOnGameThread);
    Request->OnProcessRequestComplete().BindUObject(this, &ThisClass::OnJoinReply);

    ActiveRequest = Request;
    SetStage(EEntryStage::Authenticating, FText::FromString(TEXT("正在登录和分配服务器…")));
    if (!Request->ProcessRequest() && ActiveRequest == Request)
    {
        ActiveRequest.Reset();
        SetStage(EEntryStage::Failed, FText::FromString(TEXT("无法发起登录请求。")));
    }
}

void UGameEntrySubsystem::OnJoinReply(FHttpRequestPtr Request, FHttpResponsePtr Response, bool bOk)
{
    if (ActiveRequest != Request)
    {
        return;
    }
    ActiveRequest.Reset();
    if (!bOk || !Response || Response->GetResponseCode() != 200)
    {
        SetStage(EEntryStage::Failed, FText::FromString(TEXT("登录或配服失败，请重试。")));
        return;
    }

    TSharedPtr<FJsonObject> Json;
    const FString ResponseBody = Response->GetContentAsString();
    const auto Reader = TJsonReaderFactory<>::Create(ResponseBody);
    FString Host, Ticket, Map;
    double Port = 0;
    if (!FJsonSerializer::Deserialize(Reader, Json) || !Json ||
        !Json->TryGetStringField(TEXT("host"), Host) || !IsGameHost(Host) ||
        !Json->TryGetNumberField(TEXT("port"), Port) || !(Port >= 1 && Port <= 65535) ||
        Port != FMath::FloorToDouble(Port) ||
        !Json->TryGetStringField(TEXT("map"), Map) || !Map.StartsWith(TEXT("/Game/")) ||
        !Json->TryGetStringField(TEXT("ticket"), Ticket) || !GameEntry::IsTicket(Ticket))
    {
        SetStage(EEntryStage::Failed, FText::FromString(TEXT("配服响应无效。")));
        return;
    }

    UWorld* World = GetGameInstance()->GetWorld();
    if (!GEngine || !World || !GetGameInstance()->GetFirstGamePlayer())
    {
        SetStage(EEntryStage::Failed, FText::FromString(TEXT("当前没有可用的本机玩家。")));
        return;
    }
    JoinTicket = MoveTemp(Ticket);
    const FString Endpoint = FString::Printf(TEXT("%s:%d"), *Host, static_cast<int32>(Port));
    SetStage(EEntryStage::Connecting, FText::FromString(FString(TEXT("正在进入 ")) + Map));
    GEngine->SetClientTravel(World, *Endpoint, TRAVEL_Absolute);
}

FString UGameEntrySubsystem::GetJoinOption() const
{
    return Stage == EEntryStage::Connecting && !JoinTicket.IsEmpty()
        ? FString(TEXT("JoinTicket=")) + JoinTicket : FString();
}

void UGameEntrySubsystem::NotifyControllerReady()
{
    if (Stage == EEntryStage::Connecting)
    {
        JoinTicket.Reset();
        SetStage(EEntryStage::ControllerReady, FText::FromString(TEXT("已进入地图，等待角色生成…")));
    }
}

void UGameEntrySubsystem::NotifyPawnReady()
{
    if (Stage == EEntryStage::ControllerReady)
    {
        SetStage(EEntryStage::Playing, FText::GetEmpty());
    }
}

bool UGameEntrySubsystem::IsJoining() const
{
    return Stage == EEntryStage::Connecting || Stage == EEntryStage::ControllerReady;
}

void UGameEntrySubsystem::SetStage(EEntryStage NewStage, const FText& Message)
{
    Stage = NewStage;
    StatusText = Message;
    OnStageChanged.Broadcast(Stage);
}

void UGameEntrySubsystem::OnNetworkFailure(UWorld* World, UNetDriver* Driver,
    ENetworkFailure::Type, const FString&)
{
    const FWorldContext* Context = GetGameInstance()->GetWorldContext();
    // PendingNetGame failures can be broadcast with a null World.
    const bool bThisWorld = World && World == GetGameInstance()->GetWorld();
    const bool bThisPending = Driver && Context && Context->PendingNetGame &&
        Context->PendingNetGame->NetDriver == Driver;
    if ((IsJoining() || Stage == EEntryStage::Playing) && (bThisWorld || bThisPending))
    {
        JoinTicket.Reset();
        SetStage(EEntryStage::Failed, FText::FromString(TEXT("游戏连接失败或已断开，请重新登录。")));
    }
}

void UGameEntrySubsystem::OnTravelFailure(UWorld* World, ETravelFailure::Type, const FString&)
{
    if (IsJoining() && World && World == GetGameInstance()->GetWorld())
    {
        JoinTicket.Reset();
        SetStage(EEntryStage::Failed, FText::FromString(TEXT("无法进入地图，请检查客户端内容版本。")));
    }
}

FString UEntryLocalPlayer::GetGameLoginOptions() const
{
    const UGameInstance* Instance = GetGameInstance();
    const auto* Entry = Instance ? Instance->GetSubsystem<UGameEntrySubsystem>() : nullptr;
    return Entry ? Entry->GetJoinOption() : FString();
}

void AEntryPlayerController::ReceivedPlayer()
{
    Super::ReceivedPlayer();
    if (IsLocalController() && GetNetMode() == NM_Client)
    {
        if (auto* Entry = GetGameInstance()->GetSubsystem<UGameEntrySubsystem>())
        {
            Entry->NotifyControllerReady();
            if (GetPawn())
            {
                Entry->NotifyPawnReady();
            }
        }
    }
}

void AEntryPlayerController::AcknowledgePossession(APawn* InPawn)
{
    Super::AcknowledgePossession(InPawn);
    if (IsValid(InPawn) && IsLocalController() && GetNetMode() == NM_Client)
    {
        if (auto* Entry = GetGameInstance()->GetSubsystem<UGameEntrySubsystem>())
        {
            Entry->NotifyPawnReady();
        }
    }
}
```

`SetClientTravel` 只传端点。等 UE 处理 `NMT_Challenge` 时，才会从项目的 `UEntryLocalPlayer` 取出票据选项。`GetGameLoginOptions()` 返回的是 `JoinTicket=...`，由 `FURL::AddOption` 组装。各项目子系统在自己的 WorldContext 上工作，所以同进程 PIE 也能通过 Pending NetDriver 识别是哪一个客户端连接失败。 `ReceivedPlayer` 用于区分正式游戏 PC，`AcknowledgePossession` 是示例里的角色就绪信号。 [拼接 Login 选项 · PendingNetGame.cpp:300](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L300) · [FURL::AddOption · URL.cpp:645](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/URL.cpp#L645) · [SetPlayer 调用 ReceivedPlayer · PlayerController.cpp:4940](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L4940)

#### 客户端各函数在哪个时点改状态

| 函数 | 读取和写入 | 为什么由这个函数做 |
| --- | --- | --- |
| `SignIn` | 校验输入，序列化登录请求，把 `ActiveRequest` 写在发包之前，状态进入 `Authenticating` | 单个实例同一时间只有一个进行中的 HTTPS 请求，回调可以用请求对象匹配 |
| `OnJoinReply` | 对比回调请求对象，清理正在进行标记，验证 host、port、map、票据格式，再保存 `JoinTicket` 和登记 Travel | 登录服务成功只表明分配完成。子系统此时仍在前端 World，之后才走 UE 网络状态机 |
| `GetGameLoginOptions` | 从 LocalPlayer 所属 GameInstance 取子系统，仅在 `Connecting` 时返回票据 | 引擎构造真正的 `NMT_Login` 时调用。票据存在 GameInstance 中，前端 Widget 释放也不影响它 |
| `ReceivedPlayer` | 只处理本机正式 `AEntryPlayerController` 的客户端实例。清空票据，进入 `ControllerReady` | 服务器创建同一个类时也可能进此函数，`NM_Client && IsLocalController()` 将状态更新限制在所属客户端 |
| `AcknowledgePossession` | 在收到有效的 Pawn 时推进 `Playing` | 此值表示示例所需的角色已到。若 HUD 还要等角色的输入资产或能力初始化，可再加项目自己的就绪事件 |
| `OnNetworkFailure`、`OnTravelFailure` | 匹配实例的 World 或 pending driver，清票据并更新失败状态 | Pending 失败有时没有 World 参数。同进程 PIE 必须按 driver 归属过滤，避免其他窗口的失败影响当前 UI |

如果只需要验证服务端是否创建了正式 Controller，界面可以停在 `ControllerReady`。如果界面需要显示角色血量、背包或启用依赖 Pawn 的输入，则等 `Playing` 或自己定义的角色就绪。Controller 的 `ReceivedPlayer` 和 Pawn 接管分别来自两条引擎路径。

### 服务端 C++ 示例

示例用当前地图 GameMode 内的短期表存放配服服务已签发的预约。让你的**可信服务接入层**调 `RegisterTrustedReservation`，等返回成功后再让客户端 Travel。这个函数接收的 `Spawn` 来自服务端已验证的角色存档或检查点，服务接入层要先做角色归属、服实例绑定、坐标范围以及地图可用性校验。如果接入层收到异步回调，先切回游戏线程。多进程生产服可用服务间接口或共享存储实现同样的登记与消费约定。

```cpp
// EntryGameMode.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "EntryGameMode.generated.h"

UCLASS()
class AEntryGameMode : public AGameModeBase
{
    GENERATED_BODY()

public:
    AEntryGameMode();

    bool RegisterTrustedReservation(const FString& Ticket, const FString& MapPackage,
        const FTransform& Spawn, FDateTime ExpiresUtc);

    void PreLogin(const FString& Options, const FString& Address,
        const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) override;

    APlayerController* Login(UPlayer* NewPlayer, ENetRole InRemoteRole, const FString& Portal,
        const FString& Options, const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage) override;

    void HandleStartingNewPlayer_Implementation(APlayerController* NewPlayer) override;

private:
    struct FReservation
    {
        FString MapPackage;
        FTransform Spawn;
        FDateTime ExpiresUtc;
        bool bUsed = false;
    };

    FReservation* FindValidReservation(const FString& Options);
    FString CurrentMapPackage() const;

    TMap<FString, FReservation> Reservations;
    TMap<APlayerController*, FTransform> InitialSpawns;
};
```

```cpp
// EntryGameMode.cpp
#include "EntryGameMode.h"
#include "GameEntry.h"
#include "JoinTicketFormat.h"
#include "Engine/NetConnection.h"
#include "Engine/World.h"
#include "Kismet/GameplayStatics.h"
#include "UObject/Package.h"

AEntryGameMode::AEntryGameMode()
{
    PlayerControllerClass = AEntryPlayerController::StaticClass();
}

FString AEntryGameMode::CurrentMapPackage() const
{
    return UWorld::RemovePIEPrefix(GetWorld()->GetOutermost()->GetName());
}

bool AEntryGameMode::RegisterTrustedReservation(const FString& Ticket,
    const FString& MapPackage, const FTransform& Spawn, FDateTime ExpiresUtc)
{
    const FDateTime Now = FDateTime::UtcNow();
    if (!GameEntry::IsTicket(Ticket) || MapPackage != CurrentMapPackage() ||
        ExpiresUtc <= Now || Spawn.ContainsNaN())
    {
        return false;
    }

    for (auto It = Reservations.CreateIterator(); It; ++It)
    {
        if (It.Value().ExpiresUtc <= Now)
        {
            It.RemoveCurrent();
        }
    }
    if (Reservations.Contains(Ticket))
    {
        return false;
    }
    Reservations.Add(Ticket, FReservation{MapPackage, Spawn, ExpiresUtc});
    return true;
}

AEntryGameMode::FReservation* AEntryGameMode::FindValidReservation(const FString& Options)
{
    const FString Ticket = UGameplayStatics::ParseOption(Options, TEXT("JoinTicket"));
    if (!GameEntry::IsTicket(Ticket))
    {
        return nullptr;
    }

    FReservation* Reservation = Reservations.Find(Ticket);
    if (!Reservation || Reservation->bUsed || Reservation->ExpiresUtc <= FDateTime::UtcNow() ||
        Reservation->MapPackage != CurrentMapPackage())
    {
        return nullptr;
    }
    return Reservation;
}

void AEntryGameMode::PreLogin(const FString& Options, const FString& Address,
    const FUniqueNetIdRepl& UniqueId, FString& ErrorMessage)
{
    Super::PreLogin(Options, Address, UniqueId, ErrorMessage);
    if (ErrorMessage.IsEmpty() && !FindValidReservation(Options))
    {
        ErrorMessage = TEXT("invalid_join_ticket");
    }
}

APlayerController* AEntryGameMode::Login(UPlayer* NewPlayer, ENetRole InRemoteRole,
    const FString& Portal, const FString& Options, const FUniqueNetIdRepl& UniqueId,
    FString& ErrorMessage)
{
    // Standalone and the local player on a listen server do not use a remote ticket.
    if (!Cast<UNetConnection>(NewPlayer))
    {
        return Super::Login(NewPlayer, InRemoteRole, Portal, Options, UniqueId, ErrorMessage);
    }

    FReservation* Reservation = FindValidReservation(Options);
    if (!Reservation)
    {
        ErrorMessage = TEXT("invalid_join_ticket");
        return nullptr;
    }

    const FTransform Spawn = Reservation->Spawn;
    Reservation->bUsed = true;
    APlayerController* PC = Super::Login(NewPlayer, InRemoteRole, Portal, Options, UniqueId, ErrorMessage);
    if (PC)
    {
        InitialSpawns.Add(PC, Spawn);
    }
    return PC;
}

void AEntryGameMode::HandleStartingNewPlayer_Implementation(APlayerController* NewPlayer)
{
    FTransform Spawn;
    if (!InitialSpawns.RemoveAndCopyValue(NewPlayer, Spawn))
    {
        Super::HandleStartingNewPlayer_Implementation(NewPlayer);
        return;
    }

    if (!bStartPlayersAsSpectators && !MustSpectate(NewPlayer) && PlayerCanRestart(NewPlayer))
    {
        RestartPlayerAtTransform(NewPlayer, Spawn);
        if (!IsValid(NewPlayer->GetPawn()))
        {
            // If that transform cannot spawn a pawn, use normal server-owned PlayerStarts.
            Super::HandleStartingNewPlayer_Implementation(NewPlayer);
        }
    }
}
```

这里在 `PreLogin` 检查票据，在 `Login` 重新检查和消费。客户端在两次检查之间可能花时间加载地图，第二次检查覆盖这一时间窗口和并行重放。票据一旦消费，连接重试就重新配服取新票。样例把 Transform 暂存在同一条 Join 调用链里，等 `PostLogin → HandleStartingNewPlayer` 使用；继续走引擎原生 `RestartPlayerAtTransform → SpawnDefaultPawnAtTransform → FinishRestartPlayer → Possess`。若坐标上的生成失败，回退到服务器该地图的正常 PlayerStart 选择。 [Login → 初始化 Controller · GameModeBase.cpp:697](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L697) · [PostLogin 调用开局钩子:1037](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1037) · [RestartPlayerAtTransform:1318](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1318)

如果担心默认 `InitNewPlayer` 仍会查找 PlayerStart，请在地图放置有效的兜底 PlayerStart，保留它的玩家初始化逻辑。`RestartPlayerAtTransform` 最终以你传入的 Transform 生成 Pawn。若设计要求必须到指定区域，替换兜底为该区域的服务器选点策略。对于 Lyra，把初始位置放在等 Experience 的服务器端记录里，再从 Lyra 的重生路径消费。

#### 服务端各函数在哪个时点改状态

```mermaid
flowchart TD
    A["游戏服收到 NMT_Login"] --> B{"基类 PreLogin 通过？<br/>ID 类型与游戏会话准入"}
    B -->|否| D
    B -->|是| C{"票据在本服、当前地图有效且未消费？"}
    C -->|否| D["填写 ErrorMessage<br/>拒绝加入并关闭连接"]
    C -->|是| E["保留预约 → WelcomePlayer 发地图"]
    E --> F["客户端成功载图并发送 NMT_Join"]
    F --> G["进入 GameMode.Login 再次验证票据"]
    G --> H{"仍然有效且没有被其他连接消费？"}
    H -->|否| D
    H -->|是| I["标记 bUsed<br/>复制可信 SpawnTransform"]
    I --> J["Super::Login 创建权威 PC 和 PlayerState"]
    J --> K{"创建成功？"}
    K -->|否| D
    K -->|是| L["暂存 PC 对应的 Transform"]
    L --> M["World.SetPlayer 绑定 NetConnection<br/>PostLogin"]
    M --> N["HandleStartingNewPlayer 取走 Transform"]
    N --> O{"允许生成 Pawn？"}
    O -->|否| P["保留已进入的 PC<br/>由项目规则决定后续开局"]
    O -->|是| Q["RestartPlayerAtTransform"]
    Q --> R{"在存档位置成功生成？"}
    R -->|否| S["走服务器默认 PlayerStart 兜底"]
    R -->|是| T["Possess → PC 与 Pawn 复制"]
    S --> W{"兜底成功？"}
    W -->|是| T
    W -->|否| P
    T --> U["客户端 ReceivedPlayer → ControllerReady"]
    U --> V["接管有效 Pawn → Playing"]
```

1. **登记出生预约。** `RegisterTrustedReservation` 只由服务端接入层调用。 `CurrentMapPackage` 取当前 World 包名，去掉 PIE 前缀用于逻辑对比。地图实例更换 GameMode 后原表随其销毁。若要在换图后继续接受票据，可在新地图加载后登记，或将存储上移并保留目标地图和实例校验。
2. **先允许客户端加载。** `PreLogin` 先执行基类规则，再看票据是否存在、未使用且未过期。这一步只读预约。客户端过了 PreLogin 可能还没完成加载就掉线，票据消费留到 Join。
3. **客户端发 Join 后认领。** `Login` 通过 `Cast<UNetConnection>(NewPlayer)` 区分远端玩家和本机 LocalPlayer。远程加入再次查询并设置 `bUsed = true`，然后让 `Super::Login` 分配 PC 和 PlayerState。GameMode 在游戏线程内串行处理，两个连接用同一票据时可能都到达 Welcome，但第一次认领后第二次进 Login 会被拒绝。 `Super::Login` 失败时仍按已消费处理，重试要从登录服务领新票。
4. **有权威 PC，再生成 Pawn。** `PC → SpawnTransform` 暂存只为了跨过当前 `UWorld::SpawnPlayActor` 里的 `SetPlayer`，交给紧随其后的 `PostLogin` 开局流程。 `HandleStartingNewPlayer_Implementation` 取走 Transform，沿用基类的观战与重生条件，再调用 `RestartPlayerAtTransform`。若项目允许观战后改为出战或要等 Experience，应把可信出生预约保留到真正调用重生的时点。

客户端只提供票据，位置只从服务器内存中的同一条预约拿。即使客户端修改前端展示的 `spawn_preview`，或在 URL 里附加位置参数，示例 GameMode 也只按 `JoinTicket` 查询服务器记录。地图有效性、等级权限和 Pawn 初始状态应由服务端业务数据决定。

#### 接入样例中每个类和辅助方法的分工

| 项目中的类或方法 | 做了什么 |
| --- | --- |
| `WBP_Login` 与登录地图的本机 Controller | 前端 PC 提供本机 UI 归属和输入模式。Widget 收集登录参数，显示状态，并把按钮事件转交子系统。离开前端地图后，持续存在的请求和票据由 GameInstanceSubsystem 管理。 |
| `UGameEntrySubsystem::Initialize / Deinitialize` | 建立时绑定 Engine 的网络和 Travel 委托。销毁时解除本实例绑定，解绑并取消正在进行的 HTTP 请求，再清掉票据，防止关闭实例后残留请求回调。 |
| `UGameEntrySubsystem::SetStage / IsJoining` | 统一更新时间点与可显示文本，并广播 `OnStageChanged`。连接中与等待 Pawn 的阶段都被视为正在加入，重复登录会被拦住。 |
| `UGameEntrySubsystem::GetJoinOption` 和 `UEntryLocalPlayer::GetGameLoginOptions` | LocalPlayer 从本机的 GameInstance 找到子系统，子系统只在 Connecting 阶段追加票据。这把“保存一次票据”和“握手到达时取出票据”接在一起。 |
| `AEntryPlayerController`、`NotifyControllerReady / NotifyPawnReady` | 正式 PC 的回调通知子系统。到 ControllerReady 时清除不再需要的票据，到 Playing 时准备切换到依赖 Pawn 的 UI 与输入。 |
| `FHttpModule`、`IHttpRequest`、`IHttpResponse` | 模块负责创建请求。Request 保存目标、方法、内容和回调，Response 提供状态码和内容用于解析。样例请求明确在游戏线程完成回调，才能修改 World 相关状态。 |
| `AEntryGameMode::FindValidReservation`、`CurrentMapPackage` | 从 Login 选项读取票据，查找权威记录，检查使用状态和过期时间。World 包名去掉 PIE 前缀后用于比对逻辑地图。这个查询供 PreLogin 和 Login 复用。 |
| `FReservation` 和 `InitialSpawns` | 预约记录保存地图、Transform、过期时刻和使用状态。取出来的 Transform 短暂以 PC 为索引存到 InitialSpawns，供接下来的 PostLogin 开局流程消费。 |
| `IsGameHost`、`GameEntry::IsTicket` | 校验客户端即将拼到 Travel 目标里的主机字段，以及示例所规定的票据字符格式。真正的准入仍由服务器查阅预约表确认。 |

如果接入代码在 `AcknowledgePossession` override 里收到有效 Pawn，示例会先发自己的 `Playing` 信号。引擎的 `ClientRestart_Implementation` 紧接着还要写回 Pawn 的 Controller、运行 `DispatchRestart`。如果 UI 操作依赖具体 Pawn 的输入组件已注册，应额外等 Pawn 自己的 Restart 或输入就绪事件。 [ClientRestart 顺序 · PlayerController.cpp:806](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L806) · [PawnClientRestart · Pawn.cpp:466](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/Pawn.cpp#L466)

### 把代码接到地图和界面

1. **项目设置。** 在 `Config/DefaultEngine.ini` 把本地玩家类设置为 `EntryLocalPlayer`，替换 `YourGame` 为真实模块名。入口地图和游戏地图都要纳入打包，客户端要有相应版本的资产。以下路径按示例地图命名。

   ```ini
   [/Script/Engine.Engine]
   LocalPlayerClassName=/Script/YourGame.EntryLocalPlayer

   [/Script/EngineSettings.GameMapsSettings]
   GameDefaultMap=/Game/Maps/L_Login
   ServerDefaultMap=/Game/Maps/L_Forest
   ```

2. **登录地图。** 在 `L_Login` 的 World Settings 指定前端 GameMode。前端 PC 的 `BeginPlay` 里检查 `Is Local Controller`，创建 `WBP_Login`，设为 UI 输入并显示光标。前端 GameMode 的 Default Pawn Class 可置空。登录按钮调用 `Get Game Instance Subsystem(GameEntrySubsystem) → Sign In`。Widget 初始化时读取当前 `Stage` 和 `StatusText`，订阅 `OnStageChanged`，离开 Widget 时解绑。发请求后清空密码框，根据状态禁用重复提交。
3. **游戏地图。** 在 `L_Forest` 指定 `AEntryGameMode` 的 Blueprint 子类，设置实际的角色 Pawn 类并放置 PlayerStart。沿用 `AEntryPlayerController` 或其子类。切图期间由项目显示过场或加载界面。进入 `Playing` 后，让本机正式 PC 恢复游戏输入和 HUD。纯观战项目可用 `ControllerReady` 加自己的观战就绪信号结束加载。
4. **后端。** 验证账号，读取角色存档，确定游戏服与地图，生成短期票据并登记 `RegisterTrustedReservation`。建议设置过期时间覆盖正常加载时长，由配服服务限制试错与发放频率。登记通道要认证服务身份。需要在正式 PC 上使用账号、角色 ID 或权限时，随预约保存并在服务器注入玩家数据。示例的储存表仅演示出生 Transform，没有给客户端复制账号私有信息。
5. **票据与传输。** 样例用低权限、单次、短寿命游戏票据，账号密码仅发往 HTTPS 登录端。UE 的 `NMT_Join` 日志在默认级别可能记录完整 `RequestURL`，即使 `ClientTravel` 只传了端点，日志仍可能包含登录选项。生产部署应过滤携带票据的诊断日志并保护游戏握手传输，或通过项目的认证与加密接入传递凭证。登录 HTTPS 和 UE 游戏连接分别配置。 [Join request 日志 · World.cpp:6542](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L6542) · [UE 游戏连接的加密协商 · PendingNetGame.cpp:109](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PendingNetGame.cpp#L109)

登录服务侧可以按以下顺序接入。配置服务器和查角色存档属于你的业务代码，`register_on_game_server` 是受信的服务间调用，最终在权威游戏实例的游戏线程调用上面的 C++ 登记函数。

```text
identity = verify_credentials(account, password)
character = load_character_owned_by(identity, character_id)
instance = assign_ready_game_server(character.region_id)
spawn = instance.resolve_saved_checkpoint(character.checkpoint_id)
ticket = secure_random_bytes(32).hex_lowercase()
expires = utc_now() + join_timeout

registered = register_on_game_server(instance, ticket, instance.map, spawn, expires)
if registered:
    return response_200(instance.host, instance.port, instance.map, ticket)
return retryable_error()
```

若你的需求是玩家已经在某台服内、所有人一起换地图，让当前服务器调用 `UWorld::ServerTravel`，客户端跟随。若配服服务把玩家分配给另一台服务器，由客户端用新的地址和票据发起 Travel。两种路径的生命周期不同，旧地图上的 Widget、Pawn 和 Controller 引用都要按实际 Travel 类型重新确认。 [Epic 多人地图切换](https://dev.epicgames.com/documentation/en-us/unreal-engine/travelling-in-multiplayer-in-unreal-engine)

### 已经进服后，ServerTravel 怎样和首次加入区分

`UWorld::ServerTravel` 先让权威 GameMode 的 `CanServerTravel` 检查目的和当前状态，再设 World 的 `NextTravelType`。可开始新切换时才记录 `NextURL`，并按选项调用 `ProcessServerTravel`。前端连接另一台游戏服务器的 `SetClientTravel` 则登记在客户端的 `FWorldContext::TravelURL` 上。看请求存放的位置，可以区分 TickWorldTravel 消费的是哪个入口。 [服务器请求 · World.cpp:8389](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L8389) · [客户端请求 · UnrealEngine.cpp:14487](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/UnrealEngine.cpp#L14487)

- `AGameModeBase::ProcessServerTravel` 标记离开当前地图，根据 `bUseSeamlessTravel`、URL 和 PIE 条件决定是否无缝切换。随后调用 `ProcessClientTravel`，将需要跟随的玩家按 PC 的 `UPlayer` 类型处理。远程 PC 收到 `ClientTravel` 通知，本机 PC 运行它的 `PreClientTravel`。 [选切换方式 · GameModeBase.cpp:467](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L467) · [通知玩家:392](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L392)
- 无缝切换时，`UWorld::SeamlessTravel` 把请求交给对应上下文的 `FSeamlessTravelHandler`，后者在 Tick 中推进地图装载与迁移。可延续的对象由具体流程和 GameMode 提供的列表决定。普通服务器切换保留 `World->NextURL` 给之后的 Tick 处理。首次进入另一台服务器则走本章前面的 Pending、Welcome、Join。 [无缝入口 · World.cpp:7999](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L7999) · [状态机 Tick:7486](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/World.cpp#L7486) · [选择迁移 Actor · GameModeBase.cpp:529](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L529)

## 7. 三条主干在哪些函数汇合

| 场景 | 首张 World 的入口 | 到达正式 Controller 的关键入口 | Pawn 开始的条件 |
| --- | --- | --- | --- |
| 本地单机与 Listen 房主 | `StartGameInstance → Browse → LoadMap` | `ULocalPlayer::SpawnPlayActor → UWorld::SpawnPlayActor`，传入 `ULocalPlayer` | 本地权威 GameMode 允许开始 |
| 同进程 PIE 单机和服务器 | `InitializeForPlayInEditor` 创建 PIE World，`StartPlayInEditorGameInstance` 在其上启动规则 | 有本机玩家时走 LocalPlayer 路径。专服或来客走 `NMT_Join` | PIE 的权威 World 使用同一 GameMode 重生链 |
| 远程客户端与 PIE Client | `Browse → PendingNetGame`，收到 `Welcome` 后用 `LoadMap` 接管驱动 | 权威端 `NMT_Join → UWorld::SpawnPlayActor`，传入 `UNetConnection`。客户端由复制创建并关联到 `ULocalPlayer` | 服务器重生，加上客户端收到并接管 Pawn |

主干的共用接口是 `UWorld::SpawnPlayActor(UPlayer*, ...)`。向这个接口交入本机玩家还是网络连接，决定 `SetPlayer` 建立本机输入还是网络归属。Pawn 的共用入口是 GameMode 的 Restart 路径，出生条件、出生 Transform 和接管行为从那里向下追。 [World 玩家入口 · LevelActor.cpp:1027](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/LevelActor.cpp#L1027) · [Player 绑定 · PlayerController.cpp:4885](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/PlayerController.cpp#L4885) · [默认重生 · GameModeBase.cpp:1244](UnrealEngine-5.4.4-release/Engine/Source/Runtime/Engine/Private/GameModeBase.cpp#L1244)

文中的 C++ 是独立项目接入示例。实际运行需要可编译的 UE 项目、两张地图、相关 Blueprint、客户端与游戏服务器，以及实现上述接口的登录和配服服务。
