<p align="center">
  <img src="docs/icon.png" width="110" alt="Ícone do app Carteira">
</p>

<h1 align="center">Carteira</h1>
<p align="center">Seu dinheiro organizado, sozinho ou dividido.</p>
<p align="center"><em>Personal finance and shared expenses app</em></p>

<p align="center">
  <a href="https://carteira.zundralorbeer.workers.dev"><strong>🔗 Abrir o Carteira</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-0.74-61DAFB?logo=react&logoColor=black" alt="React Native 0.74">
  <img src="https://img.shields.io/badge/Expo-SDK_51-000020?logo=expo&logoColor=white" alt="Expo SDK 51">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Firebase-Auth_+_Firestore-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/deploy-Cloudflare-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare">
  <img src="https://img.shields.io/badge/código-privado-lightgrey" alt="Código privado">
</p>

---

> **Este repositório é uma vitrine.** O código-fonte do Carteira é privado. Aqui estão as telas, as funcionalidades e as decisões do projeto, e o link para usar o app.
>
> *This is a showcase repository: the source code is private. Below are the app's screens, features and design decisions, plus a link to use it.*

> **English summary:** Carteira is a personal finance app (installable web app and mobile) for tracking accounts, credit cards and their bills, installments, recurring expenses, monthly budgets and savings goals. It also supports shared profiles (e.g. a household): each member pays with their own account and the app works out who owes whom. Built with React Native + Expo (TypeScript), Firebase Authentication and Cloud Firestore protected by tested security rules, deployed on Cloudflare. Light and dark themes. The interface is in Portuguese.

## De onde veio

O Carteira nasceu como o trabalho final da disciplina **Tópicos Especiais da Informática**, no Técnico em Informática Integrado ao Ensino Médio do IFPR – Campus Cascavel, feito em dupla com Emanuella Bedim Zaniolo. A proposta era um app de controle financeiro em React Native com Firebase.

Depois da entrega, **eu continuei o projeto por conta própria** e transformei o trabalho num app para usar no dia a dia. Nessa segunda versão:
- refiz o modelo de dados, que tinha um limite escondido de 30 categorias;
- escrevi e testei as regras de segurança do banco;
- criei a identidade visual nova, com tema claro e escuro;
- acrescentei cartão de crédito com faturas, compras parceladas, gastos fixos, divisão em proporções, login com Google, ajuda dentro do app e instalação como aplicativo;
- coloquei testes automáticos e publiquei o app.

## Telas

> As telas abaixo são uma **simulação**, com uma conta de demonstração e dados fictícios.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/inicio.png" width="200" alt="Tela inicial com gastos fixos do mês para lançar, saldo das contas e fatura do cartão"><br><sub>Início</sub></td>
    <td align="center"><img src="docs/screenshots/novo-lancamento.png" width="200" alt="Novo lançamento no cartão de crédito parcelado em 6 vezes"><br><sub>Compra parcelada no cartão</sub></td>
    <td align="center"><img src="docs/screenshots/cartao.png" width="200" alt="Cartão de crédito com fatura atual, limite e faturas para pagar"><br><sub>Cartão de crédito</sub></td>
    <td align="center"><img src="docs/screenshots/orcamento.png" width="200" alt="Orçamento do mês com planejado e gasto por categoria"><br><sub>Orçamento</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/gastos-fixos.png" width="200" alt="Lista de gastos fixos com o status de cada um no mês"><br><sub>Gastos fixos</sub></td>
    <td align="center"><img src="docs/screenshots/divisao.png" width="200" alt="Divisão de gastos personalizada (60/40) mostrando quem deve para quem"><br><sub>Divisão 60/40</sub></td>
    <td align="center"><img src="docs/screenshots/ajustes.png" width="200" alt="Ajustes com aviso de orçamento, gastos fixos, conta padrão e tema"><br><sub>Ajustes</sub></td>
    <td align="center"><img src="docs/screenshots/tema-escuro.png" width="200" alt="Tela do cartão de crédito no tema escuro"><br><sub>Tema escuro</sub></td>
  </tr>
</table>

## Como usar

1. Acesse **[carteira.zundralorbeer.workers.dev](https://carteira.zundralorbeer.workers.dev)** pelo celular ou pelo computador.
2. Crie uma conta com nome, e-mail e senha. Ela já vem com categorias prontas (todas editáveis).
3. Cadastre suas contas (banco, poupança, carteira) e comece a lançar pelo botão **+**.
4. Para dividir gastos, crie um perfil compartilhado (por exemplo, "Casa") e convide a outra pessoa pelo e-mail.

## Funcionalidades

**Dia a dia**
- Botão **+** em qualquer tela para lançar um gasto ou uma entrada
- Valor com máscara de dinheiro, categorias mais usadas primeiro, atalhos Hoje/Ontem e a conta já marcada
- Compras parceladas: uma parcela por mês, cada uma na fatura certa
- Gastos fixos (aluguel, internet, salário): todo mês aparecem no Início para lançar com um toque, ou pular
- Lista por mês, agrupada por dia, com busca em todos os meses, filtros e exportação para planilha
- Desfazer ao excluir

**Contas e cartões**
- Contas com saldo calculado: saldo inicial + receitas − despesas ± transferências
- Cartão de crédito com fechamento, vencimento e limite. Mostra as faturas para pagar, as próximas (parcelas) e as pagas
- "Pagar fatura": o dinheiro sai da conta só quando a fatura é paga

**Planejamento**
- Orçamento por mês e categoria, com "copiar do mês anterior"
- Aviso opcional quando a categoria chega a 80%, 90% ou 100% do planejado
- Metas com sugestão de quanto guardar por mês
- Gráfico dos últimos 6 meses e gastos por grupo

**Gastos divididos**
- Perfis compartilhados por convite de e-mail
- Divisão igual ou em proporções (ex.: 60/40)
- Cálculo de quem deve para quem, resumido em poucos pagamentos
- Registro do pagamento: quem pagou lança, quem recebeu confirma

**Conta e privacidade**
- Ajuda dentro do app (botão **?**), com perguntas e respostas e busca
- Login por e-mail e senha ou com Google (quem entrou com Google pode criar uma senha, para usar no app instalado do iPhone)
- Olhinho para esconder os valores (ou abrir sempre escondido)
- Tema claro, escuro ou automático
- Instalável na tela inicial do celular (PWA)
- Excluir a conta e todos os dados

## Como funciona

```mermaid
flowchart LR
    U[Celular ou computador<br/>React Native + Expo] -- Auth --> A[Firebase<br/>Authentication]
    U -- tempo real --> F[(Cloud Firestore)]
    R[Regras de segurança] -. protegem .-> F
    N[Cloudflare] -- entrega o app web --> U
```

- O app fala **direto com o Firestore**, sem servidor próprio. Quem decide o que cada pessoa pode ler e gravar são as **regras de segurança** do banco, escritas e versionadas junto com o código.
- Os dados de cada perfil são escutados **uma vez só** e compartilhados entre as telas. Trocar de tela não faz novas leituras no banco.
- As gravações aparecem na tela na hora (cache local). Se o servidor recusar, o app avisa.

## Algumas decisões

**Um limite escondido do banco.** Na primeira versão, o app buscava os lançamentos de um perfil filtrando pela lista de categorias (`in`). O Firestore aceita no máximo 30 valores nesse filtro, então, a partir da 31ª categoria, lançamentos simplesmente sumiam das telas e dos saldos, sem nenhum erro. Na versão atual, cada lançamento guarda o perfil a que pertence, e a busca é uma igualdade simples, sem limite.

**Segurança dos convites.** Para entrar num perfil compartilhado, a regra do banco confere três coisas:
- existe um convite pendente para o e-mail da pessoa;
- esse e-mail foi **confirmado**. Sem isso, alguém poderia criar uma conta com o e-mail de outra pessoa e "pegar" o convite dela;
- a pessoa está adicionando apenas a si mesma ao perfil.

**Cartão de crédito de verdade.** O gasto no cartão conta no orçamento no mês da compra, mas só sai da conta quando a fatura é paga. Pagar a fatura é uma transferência da conta para o cartão, e os pagamentos quitam as faturas da mais antiga para a mais nova. As regras (em qual fatura cai cada compra, fechamento no dia 31 em fevereiro…) têm testes automáticos.

**Quem pagou não muda.** Num perfil compartilhado, qualquer membro pode corrigir um gasto, mas nunca trocar quem pagou nem a conta usada. Na primeira versão, editar um gasto fazia o pagador virar quem estava editando, e isso desequilibrava a divisão.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| App | React Native 0.74 + Expo SDK 51 + Expo Router |
| Linguagem | TypeScript |
| Web | react-native-web, exportado como SPA |
| Autenticação | Firebase Authentication (e-mail e senha, Google, confirmação de e-mail, recuperação de senha) |
| Banco de dados | Cloud Firestore, com regras de segurança |
| Instalável | PWA (manifesto + service worker) |
| Testes | Vitest e testes das regras do Firestore no emulador, rodando no GitHub Actions |
| Hospedagem | Cloudflare (Workers, só arquivos estáticos) |

## Autora

**Laura Radünz Pedro**, formada no Técnico em Informática Integrado ao Ensino Médio pelo IFPR – Campus Cascavel (2026).

[laurarp.dev@gmail.com](mailto:laurarp.dev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/lauraradunzpedro) · [GitHub](https://github.com/LauraRadunz)

---

© 2026 Laura Radünz Pedro. Todos os direitos reservados. O código-fonte não é público.
