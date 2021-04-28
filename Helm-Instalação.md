# INSTALAÇÃO HELM

<div></div>

Requisitos mínimos:
>   - Cluster kubernetes
>   - curl (opcional)

<p align="justify">Para instalação utilizaremos o 'curl' que verifica no repositório versão atualizado do Helm. Em seguida, iremos seta a permissão para o arquivo em bash para executar a instalação do Helm v3. Ao longo deste documento teremos outras formas de obter o helm.</p>
 
```bash
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
``` 

ou

Instalação de pacotes para 'APT' Debian/Ubuntu.

```bash
curl https://baltocdn.com/helm/signing.asc | sudo apt-key add -
sudo apt-get install apt-transport-https --yes
echo "deb https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
``` 

## Utilizando Helm v3

Já com o gerenciador de pacotes para kubernetes instalado, podemos verifica alguns charts prontos disponíveis e seus status.

```bash
helm repo add stable https://charts.helm.sh/stable
``` 


```bash
helm search repo stable
NAME                                    CHART VERSION   APP VERSION                     DESCRIPTION
stable/acs-engine-autoscaler            2.2.2           2.1.1                           DEPRECATED Scales worker nodes within agent pools
stable/aerospike                        0.2.8           v4.5.0.5                        A Helm chart for Aerospike in Kubernetes
stable/airflow                          4.1.0           1.10.4                          Airflow is a platform to programmatically autho...
stable/ambassador                       4.1.0           0.81.0                          A Helm chart for Datawire Ambassador
``` 


```bash
$ helm repo update              # Make sure we get the latest list of charts
$ helm install stable/mysql --generate-name
Released smiling-penguin
```


<p align="justify">No exemplo acima, o gráfico foi lançado, e o nome do nosso novo lançamento é .stable/mysqlsmiling-penguin</p>

<p align="justify"></p>Você tem uma ideia simples das características deste gráfico MySQL executando . Ou você pode correr para obter todas as informações sobre o gráfico.helm show chart stable/mysqlhelm show all stable/mysql

<p align="justify"></p>Sempre que você instala um gráfico, uma nova versão é criada. Assim, um gráfico pode ser instalado várias vezes no mesmo cluster. E cada um pode ser gerenciado e atualizado de forma independente.

## Principais Comandos

Busca por gráficos:
```bash
helm search
``` 

Baixa um gráfico para seu diretório local:
```bash
helm pull
``` 

Instala um gráfico para Cluster K8s
```bash
helm install
``` 
Lista as versões de um gráfico:
```bash
helm list
``` 
