<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/helm04.png|alt=Helm]]</p>

# HELM

<div></div>

## 1 INTRODUÇÃO
<p align="justify">Helm é uma ferramenta para gerenciar pacotes Kubernetes chamados gráficos (Chart). Gerencia os Deployments para Kubernetes.

Projeto criado na CNCF e é mantido pela comunidade Helm (Google, Microsoft, Bitmani,...)<img>[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/cloud_native.png|alt=cloud native computing foundation]]</p>

## 2 OBJETIVOS

> - Gerencia a complexidade
>
>  - Os gráficos descrevem até mesmo os aplicativos mais complexos, fornecem instalações de aplicativos repetíveis e servem como um único ponto de autoridade.
>
> - Compartilhamento simples
>
>  - Os gráficos são fáceis de versão, compartilhamento e host em servidores públicos ou privados
>
> - Atualizações fáceis
>
>  - Tire a dor das atualizações com atualizações in loco e ganchos personalizados
>
> - Reversões
>
>  - Use para reverter para uma versão mais antiga de uma versão com facilidade Helm rollback
>
## 3 POSSIBILIDADES

### O que consigo fazer com Helm?
 
> - Criar novos gráficos do zero.
>
> - Gráficos de pacotes em arquivos de arquivo de gráficos (tgz)>
>
> - Interagir com repositórios de gráficos onde os gráficos são armazenados.
>
> - Instalar e desinstalar os gráficos em um cluster Kubernetes existente.
>
> - Gerenciar o ciclo de lançamento de gráficos que foram instalados com Helm.
>
> - Controla versionamento.

## 4 ARQUITETURA
<p align="center">[[https://github.com/georgebarbosa90/Automatiza-o-Cluster-Kubernetes-Free5gc/blob/main/img/estrutura_diretorio.png|alt=diretory_helm]]</p>
<p align="center">Estrutura de Diretório Helm</p>

#### chart/:
>  - As dependências de gráficos gerenciadas manualmente podem ser colocadas neste diretório, embora seja tipicamente melhor usar para vincular dinamicamente dependências.requirements.yaml

#### templates/:
>  - Este diretório contém arquivos de modelo que são combinados com valores de configuração (da linha de comando) e renderizados em manifestos kubernetes. Os modelos usam o formato de modelo da linguagem de programação Go.values.yaml

#### chart.yaml:
>  - Um arquivo YAML com metadados sobre o gráfico, como nome e versão do gráfico, informações de manutenção, um site relevante e palavras-chave de pesquisa.

#### LICENÇA:
>  - Uma licença de texto simples para o gráfico.

#### README.md:
>  - Um arquivo readme com informações para usuários do gráfico.

#### requirements.yaml:
>  - Um arquivo YAML que lista as dependências do gráfico.

#### values.yaml:

>  - Um arquivo YAML de valores de configuração padrão para o gráfico.

