# myiptv
自用北京联通组播地址，仅个性化家庭内网ip  
源组播地址来自：https://raw.githubusercontent.com/qwerttvv/Beijing-IPTV/refs/heads/master/IPTV-Unicom.m3u  
仅修改我家旁路由的ip地址：192.168.31.151  
如果你也只是希望换成自己的ip，fork本仓库，修改.github/workflow/里面的sync.yml文件中的上述ip地址为自己的ip即可。  
记得UDPXY插件的工作端口必须是23234  
修改后记得手动run一下flow。  
