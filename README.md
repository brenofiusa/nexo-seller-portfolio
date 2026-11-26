# NEXO Seller

![Breno Fiusa Lopes — IA, automação e software](assets/portfolio-identity.png)


Estudo de caso técnico. [Português](README.md) · [English](README.en.md)

Projeto comercial desenvolvido com apoio de IA. Este repositório apresenta um recorte público, sem a implementação comercial.

## Problema

Apoiar vendedores na preparação de respostas para perguntas de pré e pós-venda, reduzindo o risco de responder sem informação suficiente.

## Solução e objetivos

SaaS em Python/Django com PostgreSQL, integrações REST e webhooks do Mercado Livre, provedores de LLMs via OpenRouter e pesquisa com Tavily. O fluxo combina conhecimento do produto, processamento em segundo plano, validação de respostas e encaminhamento humano.

Tecnologias: Python, Django, PostgreSQL, Supabase, Railway, OpenRouter, Tavily, APIs REST, Webhooks.

## Verificado em fontes ou artefatos

- Estrutura de lojas, produtos, conhecimento e histórico de atendimento.
- Recepção de eventos e integração OAuth/API do Mercado Livre.
- Fila persistida e worker por comando de gerenciamento Django.
- Adaptadores de LLMs, pesquisa contextual e contrato de resposta estruturada.
- Validação de confiança/alinhamento, memória factual e revisão humana.
- Configuração de execução web, worker e monitor em Railway.

## Arquitetura simplificada

![Arquitetura simplificada](docs/architecture-pt.svg)

O diagrama é uma visão conceitual de responsabilidades. Omite rotas internas, configurações operacionais e regras proprietárias.

## Desafio técnico

Coordenar eventos e tarefas sem duplicar envios, isolar dados por loja e tratar respostas sem evidência como casos de revisão.

## Aprendizados em evolução

Integração de APIs e LLMs, filas persistidas, tratamento de falhas, contratos estruturados e responsabilidade na automação.

Meu papel é de estudante na organização e no desenvolvimento de projetos com assistência de IA. O estudo não comprova domínio independente nem autoria exclusiva de todo o código.

## Estado atual e limites

Em evolução. Código e relatórios históricos registram atendimento integrado e implantação em nuvem. A operação atual não foi consultada em contas produtivas nesta auditoria; o README inicial descreve uma fase local anterior.

Controles de confiança e revisão reduzem riscos, mas não eliminam alucinações. Não há comprovação nesta auditoria de escala, precisão geral, disponibilidade contínua ou resultados comerciais. Não se afirma treinamento de modelo próprio.

## Escopo da evidência

Revisado em 25 de novembro de 2026 com fontes locais, dependências, testes e documentação. Resultados históricos pertencem às versões originais. Não se alegam novas operações comerciais de API nem métricas de negócio. As verificações executadas na preparação deste portfólio estão em VALIDATION.md.

## Imagens e demonstração

O diagrama é a apresentação visual pública. Telas de clientes e demonstrações operacionais não foram incluídas porque podem revelar dados comerciais. Nenhuma interface fictícia foi apresentada como captura real.

## Propriedade intelectual

Não inclui código comercial, credenciais, prompts internos, configuração produtiva, dados de clientes ou histórico Git original. Não há concessão de licença de código aberto para o produto. Exemplos genéricos de código foram omitidos por não comprovarem uma funcionalidade do produto.

[Breno Fiusa Lopes](https://github.com/brenofiusa123) · [LinkedIn](https://www.linkedin.com/in/breno-fiusa-lopes-1513762bb/)

[Estudo de caso interativo](https://brenofiusa123.github.io/cases/nexo-seller.html)
