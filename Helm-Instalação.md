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
```bash

<p align="justify">No exemplo acima, o gráfico foi lançado, e o nome do nosso novo lançamento é .stable/mysqlsmiling-penguin</p>

<p align="justify"></p>Você tem uma ideia simples das características deste gráfico MySQL executando . Ou você pode correr para obter todas as informações sobre o gráfico.helm show chart stable/mysqlhelm show all stable/mysql

<p align="justify"></p>Sempre que você instala um gráfico, uma nova versão é criada. Assim, um gráfico pode ser instalado várias vezes no mesmo cluster. E cada um pode ser gerenciado e atualizado de forma independente.

### Principais Comandos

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
