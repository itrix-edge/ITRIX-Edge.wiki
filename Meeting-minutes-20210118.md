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