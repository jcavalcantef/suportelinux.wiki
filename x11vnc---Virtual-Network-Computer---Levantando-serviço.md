x11vnc

####################
## SERVIÇO X11VNC ##
##  UBUNTU 16.04  ##
####################
X11VNC é um serviço para acesso remoto

1. Defina a senha para o serviço
~$ sudo x11vnc -storepasswd /etc/x11vnc.pass
Enter VNC passwor: << digite a senha: sel1234 >>
Verify password: << digite a senha: sel1234 >>
Write password to /etc/x11vnc.pass? [y]/n << digite y >>

2. Copie o arquivo 'x11vnc.service' para '/lib/systemd/system/'
~$ sudo mv x11vnc.service /lib/systemd/system/ && sudo chmod 777 /lib/systemd/system/x11vnc.service && sudo systemctl enable x11vnc.service && sudo systemctl daemon-reload