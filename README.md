# Compras e Estoque

API de compras e estoque construída como laboratório prático de 12 semanas:
do modelo de dados ao deploy, com testes, CI e documentação em cada etapa.

A regra de negócio vem de operação real. Comprar, receber, estocar e baixar
sem perder o controle do saldo é o problema que este sistema resolve, com as
regras críticas tratadas como contrato, não como detalhe.

> **Status:** semana 1 de 12. Estrutura do repositório e fluxo de trabalho
> prontos; modelagem do domínio é a próxima entrega. A API nasce na semana 2.

## O que o sistema vai fazer

- Cadastro de fornecedores, produtos e setores
- Pedidos de compra com itens, aprovação e recebimento
- Movimentações de estoque com saldo sempre consistente
- Totais calculados no servidor, nunca confiando no cliente
- Relatórios de consumo e posição de estoque

## Regras críticas do domínio

Estas são as regras que o sistema não pode quebrar, e cada uma vira teste
automatizado quando a API nascer:

1. **Estoque nunca fica negativo.** Saída maior que o saldo é recusada e o
   saldo permanece o mesmo.
2. **Recebimento é idempotente.** Confirmar o mesmo recebimento duas vezes
   não duplica a entrada no estoque.
3. **Quem pede não aprova.** O solicitante de um pedido de compra não pode
   ser o aprovador dele.
4. **Totais são calculados no servidor.** Valor enviado pelo cliente é
   conferido, nunca aceito como verdade.
5. **Pedido aprovado não se edita.** Correção vira novo documento, com
   histórico preservado.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Linguagem | Python 3.12 |
| API | FastAPI |
| Banco de dados | PostgreSQL |
| ORM e migrações | SQLAlchemy e Alembic |
| Testes | pytest |
| Ambiente | Docker |
| CI | GitHub Actions |

## Roadmap das 12 semanas

- [x] **Semana 1:** ambiente, GitHub, estrutura do repositório e portfólio
- [ ] **Semanas 2–3:** modelagem, primeira API FastAPI com autenticação e
      deploy inicial
- [ ] **Semanas 4–6:** regras de negócio completas, pytest e CI
- [ ] **Semana 7:** Docker com um comando e documentação da API
- [ ] **Semanas 8–9:** SQL analítico, Excel e Pandas, dashboard em Power BI
- [ ] **Semana 10:** front-end essencial em TypeScript consumindo a API
- [ ] **Semana 11:** segunda stack e revisão de código
- [ ] **Semana 12:** README final, roteiro de entrevista e fechamento

## Como o trabalho é organizado

Fluxo de time desde a primeira entrega: cada mudança nasce numa branch,
entra por pull request com descrição do que muda e por quê, e só depois é
integrada à `main`. O histórico deste repositório é parte da entrega.

## Autor

**Mario Toda Ribeiro**, desenvolvedor de soluções digitais em Fortaleza, CE.

- Portfólio: [mariotoda.github.io](https://mariotoda.github.io)
- LinkedIn: [linkedin.com/in/mariotodaribeiro](https://www.linkedin.com/in/mariotodaribeiro)
- GitHub: [github.com/MarioToda](https://github.com/MarioToda)

---

*Purchases and inventory API built as a 12-week hands-on lab: data modeling,
FastAPI, PostgreSQL, automated tests, CI and Docker, with business rules
treated as contract. Week 1 of 12: repository structure and workflow ready,
domain modeling next.*
