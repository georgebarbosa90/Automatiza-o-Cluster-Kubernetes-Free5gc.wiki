<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/ansible01.png|alt=Ansible]]</p>

# ANSIBLE


<div></div>

## 1 INTRODUÇÃO
<p align="justify">Ferramenta opensource de automação de Tecnologia da Informação de simples implementação. Possui a capacidade e bastante utilizada para gerenciamento de configuração em ambiente on-premises (local), provisionamento em infraestrutura em nuvem, gerenciamento de serviço de redes e entre outras possibilidades.
Projetado para viabilizar a modelagem e gerenciamento de infraestrutura de TI, através de esquemas de relacionamento com alcance de vários hosts simultaneamente.
Diferente de outra ferramenta deste tipo ele não necessita de agentes instalados em seus clientes ou de qualquer camada de segurança de adicional de terceiros.
Você pode utilizar comandos ad hoc ou usar Playbooks.</p>

## 2 COMUNICAÇÃO
<p align="justify">A comunicação acontece através do protocolo SSH (default), onde será necessário fazer autenticação por chave ou senha. Porém, podemos admitir outras maneiras outros métodos de autenticação como Kerberos.</p>
<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/01.png|alt=Comunicação chaves SSH]]</p>
<p align="center">Comunicação chaves SSH</p>

<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/02.png|alt=Chaves públicas autorizadas SSH]]</p>
<p align="center">Chaves públicas autorizadas SSH</p>

## 3 INVENTÁRIO 
<p align="justify">Arquivo de texto simples, onde você pode lista sua maquinas a serem gerenciadas. Podendo ser classificadas em grupos para melhor aplicação dos playbooks, isto não impede de você ter mais de um inventário para usabilidade especifica.
Imprescindível salientar que poderá alterar a qualquer momento a lista de hosts gerenciados no inventário, sem a necessidade de atribuir configuração adicional.</p> 
<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/03.png|alt=Hosts atingíveis com Inventory]]</p>
<p align="center">Hosts atingíveis com Inventory</p>

## 4 COMANDOS
### 4.1 Ad Hoc
<p align="justify">Para que os comandos sejam acionados remotamente aos hosts gerenciados, basta que tenha comunicação entre Ansible server e demais hosts.
Exemplo abaixo descreve a simplicidade de implementação, usando os módulos Ansible para tratar os comandos disparados até os hosts destinatários. $ ansible-doc -l.</p>

```bash
sudo ansible all -m ping 
```

```bash
sudo ansible -i hosts -m ping
```

```bash
sudo ansible web_servers -m apt -a “name=apache state=installed”
```

### 4.2 Playbook
Em contraponto aos comandos executados em ad hoc, o playbook é um arquivo organizado em tarefas sequenciais para serem executadas nos hosts destinos. Escrito em YAML, sintaxe realmente simplificada, fácil de entender e sua leitura.
Os playbooks são altamente adaptáveis as demandas especificas, podemos criar vários playbooks com inúmeras tarefas e alcançável a diferentes grupos de hosts.
<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/05.png|alt=Playbook]]</p>
<p align="center">Aplicação de tarefas baseadas em estado</p>

<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/04.png|alt=Playbook]]</p>
<p align="center">Playbook executando tarefas localhost</p>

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
