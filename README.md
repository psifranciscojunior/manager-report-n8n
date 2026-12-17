<p align="center"><b>Português</b> · <a href="README.en.md">English</a></p>

# Relatório do Gestor

<img src="https://img.shields.io/badge/tipo-estudo_de_caso-a371f7?style=flat-square&labelColor=0d1117" alt="tipo: estudo de caso">

> [!NOTE]
> Este repositório é um estudo de caso. O código pertence à organização onde foi desenvolvido; aqui estão escopo, arquitetura e aprendizados, com dados fictícios.

## O problema

Para acompanhar a própria equipe, os gestores dependiam de pedir os números ao RH, que montava relatórios à mão, um por um.

## A solução

- Workflow no n8n disparado por agendamento ou manualmente, para teste
- Busca os dados por requisições HTTP
- Calcula os indicadores de cada gestor em nós de código
- Uma condição decide se aquele gestor recebe envio
- Monta um e-mail HTML a partir de um template e envia
- Rota de pré-visualização: o RH abre no navegador o relatório que seria enviado, antes de enviar

## Como funciona

```mermaid
flowchart LR
  A[Agendamento] --> C[Busca de dados]
  B[Disparo manual] --> C
  C --> D[Indicadores por gestor]
  D --> E{Tem dados?}
  E -- sim --> F[Template HTML]
  F --> G[E-mail ao gestor]
  E -- não --> H[Sem envio]
  P[Pré-visualização] --> Q[Gerar relatório]
  Q --> R[HTML no navegador]
```

## Resultados

- Cada gestor recebe os indicadores da equipe sem precisar pedir ao RH
- O RH deixa de montar relatórios à mão
- Pré-visualização antes do envio, para conferir o conteúdo

## Privacidade e LGPD

Cada gestor recebe só os dados da própria equipe. Credenciais e endereços ficam no gerenciador de credenciais do n8n, nunca no fluxo. A imagem do workflow nesta página foi redesenhada, sem credenciais nem endereços reais.

## Telas (dados fictícios)

<img src="docs/01-email.png" width="100%" alt="E-mail recebido pelo gestor">

<sub>E-mail recebido pelo gestor</sub>

<img src="docs/02-workflow.png" width="100%" alt="Workflow redesenhado de forma simplificada">

<sub>Workflow redesenhado de forma simplificada</sub>

## Stack

`n8n` · `JavaScript` · `E-mail HTML` · `HTTP`
