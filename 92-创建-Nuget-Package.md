> 本文介绍如何使用 dotnet CLI 来打包和发布 .NET Core nuget package。

如何使用 visual studio 2015/2017 打包和发布 Nuget package, 微软在这里有介绍：

[Create and publish a package](https://docs.microsoft.com/en-us/nuget/quickstart/create-and-publish-a-package)

对于只安装了 vs code 和 .net core sdk 的同学，可以参照本文利用 dotnet CLI 来打包和发布 .NET Core nuget package。

# 打包 Nuget Package

可以使用 dotnet pack 命令来打包已经完成的 .net core library，进入Project所在目录，运行 dotnet pack 命令，会产生如下效果：

1. 根据 .csproj 中定义的属性生成 .nuspec 文件，默认在 obj 路径下
2. 根据 .nuspec 文件，打包成 Nuget package，默认在 bin\debug 路径下

.nuspec文件定义了 Nuget package 需要的一些属性，比如 id，version等，内如如下：

```xml
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2012/06/nuspec.xsd">
  <metadata>
    <id>testnuget</id>
    <version>1.0.0</version>
    <authors>testnuget</authors>
    <owners>testnuget</owners>
    <requireLicenseAcceptance>false</requireLicenseAcceptance>
    <description>Package Description</description>
    <dependencies>
      <group targetFramework=".NETStandard1.4">
        <dependency id="NETStandard.Library" version="1.6.1" exclude="Build,Analyzers" />
      </group>
    </dependencies>
  </metadata>
  <files>
    <file src="xxx\testnuget\bin\Debug\netstandard1.4\testnuget.dll" target="lib\netstandard1.4\testnuget.dll" />
  </files>
</package>
```

这些属性是根据 .csproj 中的属性自动生成的，对应关系如下表：

Attribute/NuSpec Value| MSBuild Property | Default | Notes
--- | --- | --- | ---
Id|PackageId|AssemblyName|$(AssemblyName) from msbuild
Version|PackageVersion|Version|New $(Version) property from msbuild, is semver compatible. Could be “1.0.0”, “1.0.0-beta”, or “1.0.0-beta-00345”. 
Authors|Authors|username of the current user will be the default value|
Title|Title|empty|
Owners|N/A|Not present in NuSpec|
Description|Description|"Package Description"|
Copyright|Copyright|empty
RequireLicenseAcceptance|PackageRequireLicenseAcceptance|false
LicenseUrl|PackageLicenseUrl|empty
ProjectUrl|PackageProjectUrl|empty
IconUrl|PackageIconUrl|empty
Tags|PackageTags|empty
ReleaseNotes|PackageReleaseNotes|empty
RepositoryUrl|RepositoryUrl|empty
RepositoryType|RepositoryType|empty
PackageType|`<PackageType>DotNetCliTool, 1.0.0.0;Dependency, 2.0.0.0</PackageType>`||


## 维护 Nuget package 属性

打开 .csproj 文件，按照上表的对应关系，我们做如下修改：

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netstandard1.4</TargetFramework>
    <PackageId>supperxin.test</PackageId>
    <PackageVersion>1.0.1</PackageVersion>
    <Authors>Supperxin</Authors>
    <Title>Test for Nuget package</Title>
    <Description>This is a test nuget package.</Description>
    <PackageIconUrl>https://www.apple.com/ac/structured-data/images/knowledge_graph_logo.png</PackageIconUrl>
    <PackageProjectUrl>http://www.baidu.com</PackageProjectUrl>
    <RepositoryUrl>http://www.google.com</RepositoryUrl>
  </PropertyGroup>
  

</Project>
```

修改完成之后再次打包：dotnet pack，发现新生成的 nuspec 文件已经相应的更改：

```xml
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2012/06/nuspec.xsd">
  <metadata>
    <id>supperxin.test</id>
    <version>1.0.1</version>
    <title>Test for Nuget</title>
    <authors>Supperxin</authors>
    <owners>Supperxin</owners>
    <requireLicenseAcceptance>false</requireLicenseAcceptance>
    <projectUrl>http://www.baidu.com/</projectUrl>
    <iconUrl>https://www.apple.com/ac/structured-data/images/knowledge_graph_logo.png</iconUrl>
    <description>First time to test nuget perpoty</description>
    <repository url="http://www.google.com" />
    <dependencies>
      <group targetFramework=".NETStandard1.4">
        <dependency id="NETStandard.Library" version="1.6.1" exclude="Build,Analyzers" />
      </group>
    </dependencies>
  </metadata>
  <files>
    <file src="xxx\testnuget\bin\Debug\netstandard1.4\testnuget.dll" target="lib\netstandard1.4\testnuget.dll" />
  </files>
</package>
```

# 发布 Nuget package

发布 Nuget package的命令格式如下：

    dotnet nuget push [xxxx.nupkg] [api key] -Source https://www.nuget.org/api/v2/package

api key 可以在 Nuget 网站上注册账号之后获得：

图片：

# 调用 Nuget package


# 参考：

* [Adding nuget pack as a msbuild target](https://github.com/NuGet/Home/wiki/Adding-nuget-pack-as-a-msbuild-target)
* [Create and publish a package](https://docs.microsoft.com/en-us/nuget/quickstart/create-and-publish-a-package#publish-the-package)
* [dotnet-pack](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-pack)
* [適用於 .NET Core 之 csproj 格式的新增項目](https://docs.microsoft.com/zh-tw/dotnet/core/tools/csproj)