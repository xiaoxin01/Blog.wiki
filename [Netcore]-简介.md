# .NET Core

.NET Core是由微软官方维护的、开源免费的、跨平台(Windows, Linux, macOS)、跨架构（x86, x64, arm）的开发平台。

这意味着，.NET的开发者开发的应用程序，不用再和 windows server 和 IIS 绑定在一起，同一套应用程序，可以任意部署在windows、linux或者mac上，终于解放了。官方也提供了.NET Core的镜像，这样使得.NET的应用程式可以很方便的集成CI和自动测试与部署。

并且，有人做过简单的对比测试，在同样的硬件下，.NET Core 的性能是 .NET 的2倍，并且性能优于 Node 和 JAVA。

真的很振奋人心。

# .NET Core 包含

## .NET Runtime (CoreCLR)

提供类型系统、程序集加载、垃圾回收器、本机互操作和其他基本服务。

Github源码：
[https://github.com/dotnet/coreclr](https://github.com/dotnet/coreclr)

## Framework libraries (CoreFX)

框架类，包含 System.Collections, System.IO, System.Xml等类库

Github源码：
[https://github.com/dotnet/corefx](https://github.com/dotnet/corefx)


## .NET Core SDK

用于构建app或者library，包含Command Line tools（CLI）。

CLI的Github源码：
[https://github.com/dotnet/cli](https://github.com/dotnet/cli)

# 安装

可以直接安装  vs community 2017，或者 vs code 加上 .NET Core SDK。

可以参照.NET Core首页：
[https://www.microsoft.com/net/core](https://www.microsoft.com/net/core)

# 使用

## 查看CLI版本及使用帮助

启动cmd程序，运行如下命令会显示CLI的版本及用法。

    dotnet --help

显示类似如下信息：

```
.NET Command Line Tools (1.0.4)
Usage: dotnet [host-options] [command] [arguments] [common-options]

Arguments:
  [command]             The command to execute
  [arguments]           Arguments to pass to the command
  [host-options]        Options specific to dotnet (host)
  [common-options]      Options common to all commands

Common options:
  -v|--verbose          Enable verbose output
  -h|--help             Show help

Host options (passed before the command):
  -d|--diagnostics      Enable diagnostic output
  --version             Display .NET CLI Version Number
  --info                Display .NET CLI Info

Commands:
  new           Initialize .NET projects.
  restore       Restore dependencies specified in the .NET project.
  build         Builds a .NET project.
  publish       Publishes a .NET project for deployment (including the runtime).

  run           Compiles and immediately executes a .NET project.
  test          Runs unit tests using the test runner specified in the project.
  pack          Creates a NuGet package.
  migrate       Migrates a project.json based project to a msbuild based project
.
  clean         Clean build output(s).
  sln           Modify solution (SLN) files.

Project modification commands:
  add           Add items to the project
  remove        Remove items from the project
  list          List items in the project

Advanced Commands:
  nuget         Provides additional NuGet commands.
  msbuild       Runs Microsoft Build Engine (MSBuild).
  vstest        Runs Microsoft Test Execution Command Line Tool.
```

## 新建及运行console项目

运行如下命令，会建立console项目，并初始化一些代码：

```
mkdir HelloWorld
cd HelloWorld
dotnet new console
```

打开 Program.cs 文件，可以看到已经有初始化代码：
```C#
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("Hello World!");
    }
}
```

加载依赖包、构建并运行项目：

```
dotnet restore
dotnet run
```

输出：

    Hello World!

