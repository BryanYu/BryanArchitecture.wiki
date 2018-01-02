# 環境：
* Windows Server 2016

# 工具：
* Jenkins 2.98
* Visual Studio 2017 Community 

# 步驟：
* [下載與安裝Visual Studio 2017 Community](https://www.visualstudio.com/zh-hant/downloads/)
* 安裝Jenkins MSBuild Plugin 
* 設定MSBuild.exe位置 


## 安裝Jenkins MSBuild Plugin 
* 點選管理Jenkins，管理外掛程式
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-msbuild01.jpg)
* 尋找MSBuild Plugin ，並安裝完成即可使用
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-msbuild02.jpg)


## 設定MSBuild.exe位置 
* 點選管理Jenkins，右邊選Global Tool Configuration
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-msbuild03.jpg)
* 設定MSbuild.exe相關資訊
 1. 名稱
 2. 路徑位置(在Jenkins上的MSBuild.exe的路徑位置：%ProgramFiles(x86)%/Microsoft Visual Studio/2017/Community/MSBuild/15.0/Bin/MSBuild.exe)
 3. 預設參數
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-msbuild04.jpg)




