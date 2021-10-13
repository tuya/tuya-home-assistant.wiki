本文介绍如何通过 Docker 方式在 Windows 10 电脑上安装 Home Assistant。


## 安装步骤

### 安装 Docker

1. 访问 [Docker 官网](https://www.docker.com/products/docker-desktop) 下载并安装 Windows 版本 Docker。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16294379437f9b4967b5e.png" width="60%">

2. 在安装过程中，勾选 **Instal required Windows components for WSL 2**。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1629438210cbadad5d03c.png" width="60%">

3. 安装完成后，启动 Docker。

4. 根据界面提示，单击链接跳转至微软官方文档页面。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/162943810491fb68c88b9.png" width="60%">

5. 根据页面介绍下载并安装 WSL 2 Linux 内核更新包。

6. 安装完成后，重启电脑再启动 Docker。

### 拉取 Home Assistant 镜像

1. 打开命令提示符。

2. 查找镜像。

    ```
    docker search home-assistant
    ```

3. 拉取 Star 数量最高的镜像。

    ```
    docker pull homeassistant/home-assistants
    ```

    镜像拉取完成后，在 Docker 中可以看到该镜像。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16294415206496628c0af.png" width="60%">

### 运行镜像

1. 创建容器并运行镜像。

    ```
    docker run -d --name="Hass" -v C:\hass_config:/config -p 8123:8123 homeassistant/home-assistant
    ```

    >**说明**：示例中的 `Hass` 为容器名，`C:\hass_config` 为上文 **前提条件** 中存放 Home Assistant 容器配置文件的路径。

2. 在 Docker 中查看运行情况。

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1629442177626bf869943.png" width="60%">

### 启动 Home Assistant

在浏览器中输入 `http://homeassistant.local:8123`、 `http://localhost:8123` 或 `http://X.X.X.X:8123`（X.X.X.X 为电脑的 IP 地址）来登录 Home Assistant。

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1629442403f215436d02e.png" width="60%">