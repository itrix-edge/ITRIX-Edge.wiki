# Weekly work report:
### Jupyter Hub Introduction
JupyterHub is the best way to serve Jupyter notebook for multiple users. It can be used in a class of students, a corporate data science group or scientific research group. It is a multi-user Hub that spawns, manages, and proxies multiple instances of the single-user Jupyter notebook server.
Four subsystems make up JupyterHub:
* a Hub (tornado process) that is the heart of JupyterHub
* a configurable http proxy (node-http-proxy) that receives the requests from the client’s browser
* multiple single-user Jupyter notebook servers (Python/IPython/tornado) that are monitored by Spawners
* an authentication class that manages how users can access the system
![](https://i.imgur.com/UDQtPrX.png)

JupyterHub performs the following functions:
* The Hub launches a proxy
* The proxy forwards all requests to the Hub by default
* The Hub handles user login and spawns single-user servers on demand
* The Hub configures the proxy to forward URL prefixes to the single-user notebook servers

### Jupyter Hub with K8S
![](https://i.imgur.com/WtWfqCS.png)
以資料科學開發介面的 Jupyter Notebook 來說，符合這個特性的選項有三個：
* Google Colab：Google 文件版的 Jupyter Notebook，可以即時互動、協作，缺點是沒有終端機介面、沒有文字編輯器介面、不能將資料與筆記本一起共享；
* BinderHub：奠基於 repo2docker 技術的 JupyterHub，可以開啟終端機、使用文字編輯器以及共享資料集；缺點是無持續性（Non-persistent）以及閒置斷線時間過短（10 分鐘），不過這算是無可厚非的，畢竟 BinderHub 並不需要使用者註冊登入且沒有收費；
* JupyterHub：多人版本的 Jupyter 伺服器，可以開啟終端機、使用文字編輯器、共享資料集、有持續性（Persistent）以及閒置斷線時間可以由管理員設定。

![](https://i.imgur.com/RDEidLf.png)

* Login Jupyter Hub
![](https://i.imgur.com/fhkeSbe.png)
* Login Success
![](https://i.imgur.com/xIFmiGa.png)

### Jupyter Hub vs DNN Farm
1. User不能透過SSH連線至Container內部，只能透過Jupyter NoteBook頁面進行操作。
2. User需自行透過pip install進行Tensortflow等環境安裝。
3. 目前環境尚缺乏LoadBalancer服務及StorageClass。
4. 目前規畫透過使用MetalLb建立LoadBalancer服務。
5. 目前規畫將NFS轉為StorageClass型態提供Jupyter Hub使用。

# Reference
[Jupyter Hub](https://zero-to-jupyterhub.readthedocs.io/en/latest/index.html)
[JupyterHub with K8s 步驟一到六] (https://medium.com/datainpoint/jupyterhub-with-k8s-in-6-steps-ba504179aed3)

