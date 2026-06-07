# Estudo de Caso Time X

## Contexto

Este documento apresenta o estudo de caso e a justificativa técnica para a migração das funções **AWS Lambda** para **Amazon EKS (Elastic Kubernetes Service)** pelo time x em call realizada.
---

## Métricas de Uso da Plataforma Informada

| Métrica | Valor |
|---|---|
| DAU (Daily Active Users) | ~10.000 usuários/dia |
| MAU (Monthly Active Users) | ~80.000 usuários/mês |
| Pico de requisições (abertura de mercado) | **100 req/s** |
| Número de Lambdas no pico | **~500 instâncias simultâneas** |

> **Observação:** Os picos ocorrem de forma concentrada no horário de abertura de mercado, exigindo escalonamento rápido e previsível.

---

## Problemas Identificados com a Arquitetura Lambda

### 1. Escalabilidade e Cold Start

- Com **500 instâncias simultâneas** no pico, o modelo serverless do Lambda passa a ter comportamento imprevisível devido ao **cold start** em .NET.
- O controle fino de concorrência e alocação de recursos torna-se difícil de gerenciar em escala.

### 2. Custo em Cenários de Alta Concorrência
- Com ~500 Lambdas simultâneas, os custos de execução e memória alocada crescem de forma não linear.
- Em volumes elevados e sustentados de requisições, o modelo de precificação por invocação do Lambda se torna menos competitivo em relação a workloads contínuos em containers.

### 3. Incidente de Segurança — Comprometimento do STS e Impossibilidade de Rotação Imediata de Credenciais

- Foi identificada uma **invasão via AWS STS (Security Token Service)**, onde credenciais temporárias foram utilizadas de forma maliciosa.
- A resposta imediata exigida foi a **troca do `client_id` da aplicação** (variável de ambiente) para invalidar o acesso comprometido.
- No Lambda, atualizar uma variável de ambiente via `UpdateFunctionConfiguration` aplica a mudança apenas em **novas invocações**. As ~500 instâncias aquecidas (warm containers) em execução **continuam usando o valor antigo** até que a AWS recicle os containers naturalmente — processo fora do controle da equipe.
- Isso criou uma **janela de exposição incontrolável**: não havia como garantir que todas as instâncias parassem imediatamente de usar o `client_id` comprometido.
- No **ECS ou EKS**, a solução seria um simples rolling update (`kubectl rollout restart deployment` ou atualização da task definition no ECS), que força a substituição imediata e controlada de todos os containers com a nova variável — encerrando a exposição em segundos.
- A ausência desse controle no Lambda foi o fator crítico que prolongou o impacto do incidente.
---