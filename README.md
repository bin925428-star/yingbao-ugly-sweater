# Yingbao Ugly Sweater

Fly.io Hack-mas 参赛 demo：丑毛衣生成器单页应用。

输入名字、心情和待办，生成确定性毛衣图案和土味祝福，并展示 Open-Meteo 天气数据行，可一键复制祝福。

## 部署

Fly.io app `yingbao-ugly-sweater`（sin 区，shared-cpu-1x / 256mb，auto_stop 省额度），Dockerfile 基于 nginx:alpine，监听 8080。
