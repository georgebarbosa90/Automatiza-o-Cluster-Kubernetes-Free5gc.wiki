<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/00.png|alt=Ansible]]</p>

# ANSIBLE


<div></div>

## 5 INSTALAÇÃO ANSIBLE

> - Requisitos mínimos:
>   - Python 2 (versão 2.7) ou superior
>   - SSH

Instalação Ansible no Ubuntu

Adicione a seguinte linha a /etc/apt/sources.list:
```bash
deb http://ppa.launchpad.net/ansible/ansible/ubuntu trusty main
```

Em seguida, execute esses comandos:
```bash
sudo apt update
sudo apt install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

Qualquer que seja o método de instalação do Ansible escolhido, você pode testar que ele está instalado corretamente com um comando ping:
```bash
sudo ansible all -m ping --ask-pass
```
Você também pode usar "sudo make install"


## 6 CONFIGURAÇÃO CHAVES SSH

```bash
sudo ssh-keygen
``` 
