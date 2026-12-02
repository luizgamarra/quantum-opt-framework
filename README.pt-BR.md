# Quantum Opt Framework (tradução do README)

> **Estado: fase inicial. O código do framework ainda não foi escrito.** Este repositório guarda o desenho e o roteiro. O código vai entrar passo a passo, com testes, a partir dos scripts de dez mini-projetos simulados do meu mestrado. Nada aqui rodou em hardware quântico real, e não afirmamos vantagem quântica.

## Por que isto existe
A otimização quântica tem uma grande promessa. Hoje ela é difícil de usar, de comparar e de conferir. Cada problema novo precisa de uma tradução feita à mão, pequenas escolhas mudam muito os resultados, e resultados quânticos quase nunca aparecem ao lado de um solver clássico forte. E ainda há o erro: nas minhas simulações com ruído, a partir de 120 locais a chance de rodar sem nenhum erro foi zero. Quase ninguém sabe dizer quanto custaria vencer esse erro num circuito de aplicação real.

## A visão: uma ponte
O [MiroFish](https://github.com/666ghj/MiroFish) tornou a simulação multiagente algo que qualquer pessoa roda a partir de uma descrição simples. **Queremos fazer isso pela otimização quântica, com prova embutida.**

Este framework quer ser a ponte entre:
- **quem tem problemas difíceis** (cidades, empresas, pesquisadores, estudantes),
- **os agentes de IA que já escrevem o código dessas pessoas**, e
- **o hardware quântico.**

Você (ou seu assistente de código com IA) descreve um problema. O framework **traduz**, **escolhe o caminho** (clássico, quântico ou híbrido), **mostra o custo real** (inclusive de correção de erros) e **prova** o que fez com um recibo que qualquer pessoa pode reproduzir. Quando a quântica ainda não compensa, ele diz isso.

Como os agentes entram (desenho): cada ação do SDK é descrita como ferramenta em JSON Schema, então qualquer LLM com tool calling pode usá-la, e o assistente embutido (camada 7) funciona com provedores trocáveis (Claude, OpenAI, Grok ou modelo local). O LLM só pede; quem executa é o framework, e gasto ou hardware real sempre exigem o OK de uma pessoa. Um servidor MCP é uma extensão possível mais adiante.

O primeiro tijolo é um estimador de custo de QEC proposto ao [Deltakit](https://github.com/Deltakit/deltakit): [LINK PENDENTE].

## Sete camadas (desenho)
| # | Camada | Pergunta | Entrada → saída planejada |
|---|---|---|---|
| 1 | Domínio | Qual é o problema? | dados + regras → instância canônica (JSON/YAML com esquema) |
| 2 | Compilação | Como escrever para cada máquina? | instância → MILP, QUBO, Ising/Hamiltoniano (inclusive ordem maior), circuito (OpenQASM 3) |
| 3 | Roteador | Vale tentar quântica? | modelos + orçamento → plano (clássico, quântico ou híbrido, com o motivo) |
| 4 | Backends | Quem roda? | plano → resultados brutos (HiGHS, heurísticas, NumPy, Qiskit Aer; hardware só com aprovação explícita) |
| 5 | Verificação e benchmark | Está certo? Foi justo? | resultados → conferência independente, baseline clássico, recibo |
| 6 | SDK, CLI, API | Como uso? | biblioteca Python primeiro |
| 7 | Assistente de chat | Me explica e me guia? | explica e sugere; só age depois do OK; provedor de LLM trocável; nunca escreve número que não esteja num recibo |

Módulos planejados incluem um **catálogo de mixers e penalidades que respeitam restrições** e um **módulo de custo de QEC** (estimativa de distância de código e qubits físicos para circuitos de aplicação, proposto ao Deltakit: [LINK PENDENTE]).

## Princípios
1. O clássico é a régua, sempre ligado. 2. Toda seta tem um teste. 3. Cada restrição fica onde é mais barata. 4. Resultado negativo também é resultado. 5. Números só vêm de recibos. 6. Gasto e hardware real só com aprovação humana explícita. 7. Explicar é parte do produto.

## Estado atual (honesto)
**Já existe (fora deste repo, em preparação para publicar):** dez mini-projetos simulados, cada um com relatório, código e testes; catálogo de 280+ fichas de Hamiltonianos com IDs conferidos por script no arXiv e Crossref. O que mostram até agora (simulador ideal): colocar a restrição dentro do mixer elevou a chance do QAOA achar o ótimo de 12,5% para 92,6% num caso de MIS urbano; em todos os tamanhos testados, o clássico (HiGHS) ainda venceu.
**Ainda não feito:** a biblioteca do framework, o roteador, o assistente de chat, campanha pública de benchmark.

## Roteiro (fases F0–F6; datas a definir)
Igual à tabela do README em inglês: F0 Alinhamento → F1 Fundamentos e contrato → F2 Núcleo do framework → F3 Generalização → F4 Ruído, backends e interface → F5 Campanha → F6 Escrita e publicação.

## Licença
Apache 2.0 — ver [LICENSE](LICENSE).
