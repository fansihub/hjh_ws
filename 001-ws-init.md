# clash 网络

## Vscode
clash 记得开启局域网连接

setting.json
```
    "http.proxy": "http://127.0.0.1:7890",
    "http.noProxy": [
        "http://127.0.0.1:7890"
    ],
    "http.proxySupport": "on",
    "terminal.integrated.defaultProfile.linux": "bash",
    "terminal.integrated.env.linux": {
        "HTTPS_PROXY":"http://127.0.0.1:7890/",
        "HTTP_PROXY":"http://127.0.0.1:7890/"

    }
```

# 使用 Claude Code 
## 1. 安装 Node.js（Claude Code 依赖）：                                  
                                                          
  tar -xJf ~/Desktop/hjh_ws/node-v24.15.0-linux-arm64.tar.xz              
  sudo mv node-v24.15.0-linux-arm64 /usr/local/node                       
  echo 'export PATH=/usr/local/node/bin:$PATH' >> ~/.bashrc               
  source ~/.bashrc                                                        
  node --version        

# SSH 配置

~/.ssh/config 中已经配置好了 lubancat

## 免密登陆

有 SSH 密钥（id_ed25519），但没有                                       
  sshpass。需要你手动输入一次密码来配置免密登录。                         
                                                                          
  请在终端运行这条命令（密码是 forlinx）：                             
                      
  ssh-copy-id lubancat

  # gitea 

  ## 避免每次都输入密码

  git config --global credential.helper store

  然后下一次 git push 输入一次用户名和 Token，以后会自动保存。