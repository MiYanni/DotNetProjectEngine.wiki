## Project System
In an admin developer command prompt:

#### Build
```dos
build.cmd
```

## CPS
In an admin developer command prompt:

#### Init
```dos
msbuild /t:restore MSBuild\MSBuildDependencies\MSBuildDependencies.csproj
msbuild MSBuild\MSBuildDependencies\MSBuildDependencies.csproj
msbuild /t:restore src/cps.sln
```

#### Build
```dos
msbuild src/cps.sln
```

## VS
#### Init
- **NOTE**: This process creates `C:\NugetCache` which will total nearly **40 gigs**.

![image](https://user-images.githubusercontent.com/17788297/103805268-355a4180-5008-11eb-88f3-ca2ee07be0ca.png)

- **NOTE**: The initialize processes **will max your hard drive/SSD writing**. Even modern M.2 SSDs will hit 100% for periods of time, causing issues with system responsiveness. It is suggested that you run this process and **leave the PC alone** until it finishes.
- Commands to run in Windows PowerShell with Admin priv.
  - Note: `init.ps1` does need to run twice. The first time initializes the repo with all the defaults properly. The second time will add additional packages. It will not succeed if only ran with additional packages.
  - Note 2: `init.ps1` takes a while. Can be at least **30 mins** or more. The second run will take less time.
```powershell
cd <VS repo>
.\init.ps1
.\profile.cmd -set CoreXT -value Default,vcls,tests
.\profile.cmd -set ExportsCache -value VCLS
.\profile.cmd -list
.\init.ps1
```

- List should show:
```powershell
Set NugetMachineInstallRoot to C:\NugetCache

Profile          Value              Description                                                    Multiselect
-------          -----              -----------                                                    -----------
Components       Default            Does not download component manifests                                False
CoreXT           Default,vcls,tests                                                                       True
ExportsCache     VCLS               Visual C++ Language Services exports                                 False
InternalApis     Default            Gets all InternalApis and syncs to the last official build tag       False
Localization     Default            Does not create a Localization Git repo                              False
OptimizationData Default            Does not download any OptimizationData                               False
Test             Default            Does not create a Test workspace                                     False
```

- Lastly, run Razzle which will initialize and open the build environment.
- Note: The Razzle initialization will ask you to sign in 3 times during the process. So for this initialization, you should remain at your PC.
```powershell
.\src\tools\razzle.ps1
```

#### Build
- Need to have [.NET Core 3.1.200](https://dotnet.microsoft.com/download/dotnet-core/thank-you/sdk-3.1.200-windows-x64-installer) installed.
- To build, open launch Razzle (`.\src\tools\razzle.ps1`) if it isn't already open. Then,
```powershell
cd <project directory>
b / bm <b=verbose/bm=minimal>
```