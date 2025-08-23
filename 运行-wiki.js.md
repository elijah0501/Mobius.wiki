将 Image `elijah0501/wiki:1.0` 初始化为容器：
`docker run -d --shm-size 1024G --gpus all -p 3000:3000 -it -v /data2/hzhang4:/data2/hzhang4 -w /data2/hzhang4 --name elijah_wiki --restart unless-stopped elijah0501/wiki:1.0`

进入容器：
`docker exec -it elijah_wiki /bin/zsh`

启动 wiki.js 服务
`/opt/start-wiki.sh & sleep 15`

***

若需要在局域网之外访问，服务器3000端口映射到本机8080：
`ssh -f -N -L 8080:localhost:3000 hzhang4@it090285`