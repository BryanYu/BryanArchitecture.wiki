# 環境：
* Windows Server 2012R2

# 工具：

* IIS
* Web platform installer 

# 步驟：
* [下載與安裝Web platform installer 工具](https://www.microsoft.com/web/downloads/platform.aspx)
* 安裝Web Deploy
* 設定IIS站台允許遠端佈署

## 下載與安裝Web platform installer 工具

## 安裝Web Deploy
1. 搜尋Web Deploy
2. 安裝
* Web Deploy 3.6
* Web Deploy 3.6 for Hosting Servers
* Web Deploy 3.6 without bundled SQL Support
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy01.jpg)

## 設定IIS站台允許遠端佈署

* 確認IIS Server允許遠端連線
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy02.jpg)
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy03.jpg)

* 建立IIS Manager User(要用來部署的User帳號密碼)
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy04.jpg)
1. 新增使用者
2. 使用者名稱
3. 密碼
4. 確認密碼
5. 確定新增
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy05.jpg)

* 新增原則對應
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy06.jpg)

1. 新增原則
2. 選擇Deploy Applications with Content
3. 確定provider有contentPath、createApp、iisApp、setAcl
4. 確定新增
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy07.jpg)
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy08.jpg)
將剛剛新增的IIS Manager User加入進來
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy09.jpg)

* 設定使用者與站台部署權限
1. 在站台按右鍵
2. 選擇Deploy
3. 選擇Configure Web Deploy Publishing
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy10.jpg)

1. 設定使用者部署權限
2. 選擇IIS Manager
3. 按Select
4. 在清單中選擇我們剛剛之前步驟所建立的IIS Manager User
5. 確定
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy11.jpg)

1. 確定好選擇的Users
2. 按SetUp
3. Results會顯示設定的資訊，並產生PublishSettings檔案
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-deploy12.jpg)











