# 環境：
* Windows Server 2016


# 工具：

* Visual Studio 2017 Community

# 步驟：
* 設定Web專案遠端部署

## 設定Web專案遠端部署
在專案上按右鍵，點選發行
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-project01.jpg)

選擇IIS、FTP等，按發行
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-project02.jpg)

填入相關資訊
1. Publish Method：選擇Web Deploy
2. 伺服器：IIS Server位置
3. 網站名稱：即站台名稱
4. 使用者名稱：即IIS Manager User名稱
5. 密碼：即IIS Manager User密碼
6. 目的地URL：站台的Url
7. 會出現憑證錯誤的視窗，直接按接受即可
8. 點選驗證連線，會建立測試連線，看是否可以連線到站台
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-project03.jpg)

1. 確定連線成功後，會有綠色的勾勾
2. 按下儲存，就會開始發行到遠端站台
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-project04.jpg)

下面的建置輸出畫面，會顯示遠端部署的資訊，完成後會自動打開剛剛設定的目的地URL
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-project05.jpg)

遠端站台也有我們剛剛透過Web Deploy部署上去的檔案
![](https://github.com/BryanYu/BryanArchitecture/blob/master/JenkinsSetUp/Jenkins-project06.jpg)






