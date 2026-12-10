<p align="center">
  <img src="docs/icon.png" width="110" alt="Ícone do app Carteira">
</p>

<h1 align="center">Carteira</h1>
<p align="center">Seu dinheiro organizado, sozinho ou dividido.</p>
<p align="center"><em>Personal finance and shared expenses app</em></p>

<p align="center">
  <a href="LINK_DO_NETLIFY"><strong>🔗 Abrir o Carteira</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-0.74-61DAFB?logo=react&logoColor=black" alt="React Native 0.74">
  <img src="https://img.shields.io/badge/Expo-SDK_51-000020?logo=expo&logoColor=white" alt="Expo SDK 51">
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Firebase-Auth_+_Firestore-FFCA28?logo=firebase&logoColor=black" alt="Firebase">
  <img src="https://img.shields.io/badge/deploy-Netlify-00C7B7?logo=netlify&logoColor=white" alt="Netlify">
  <img src="https://img.shields.io/badge/código-privado-lightgrey" alt="Código privado">
</p>

---

> **Este repositório é uma vitrine.** O código-fonte do Carteira é privado. Aqui estão as telas, as funcionalidades e as decisões do projeto, e o link para usar o app.
>
> *This is a showcase repository: the source code is private. Below are the app's screens, features and design decisions, plus a link to use it.*

> **English summary:** Carteira is a personal finance app (web and mobile) for tracking accounts, expenses, monthly budgets and savings goals. It also supports shared profiles (e.g. a household): each member pays with their own account and the app works out who owes whom. Built with React Native + Expo (TypeScript), Firebase Authentication and Cloud Firestore protected by security rules, deployed on Netlify. Light and dark themes. The interface is in Portuguese.

O Carteira começou como o trabalho final da disciplina Tópicos Especiais, feito em dupla. Depois do curso, eu reformulei o app para ele ser de fato usável no dia a dia: refiz o modelo de dados, escrevi as regras de segurança do banco, redesenhei a interface e coloquei no ar.

## Telas

> As telas abaixo são uma **simulação**, com uma conta de demonstração e dados fictícios.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/inicio.png" width="200" alt="Tela inicial com saldo das contas, receitas e despesas do mês e gastos por grupo"><br><sub>Início</sub></td>
    <td align="center"><img src="docs/screenshots/lancamentos.png" width="200" alt="Lista de lançamentos do mês agrupada por dia, com busca e filtros"><br><sub>Lançamentos</sub></td>
    <td align="center"><img src="docs/screenshots/novo-lancamento.png" width="200" alt="Formulário de nova despesa com valor em destaque e categorias mais usadas"><br><sub>Novo lançamento</sub></td>
    <td align="center"><img src="docs/screenshots/orcamento.png" width="200" alt="Orçamento do mês com planejado e gasto por categoria"><br><sub>Orçamento</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/divisao.png" width="200" alt="Divisão de gastos de um perfil compartilhado mostrando quem deve para quem"><br><sub>Divisão de gastos</sub></td>
    <td align="center"><img src="docs/screenshots/metas.png" width="200" alt="Metas com barra de progresso e sugestão de quanto guardar por mês"><br><sub>Metas</sub></td>
    <td align="center"><img src="docs/screenshots/inicio-escuro.png" width="200" alt="Tela inicial no tema escuro"><br><sub>Tema escuro</sub></td>
    <td align="center"><img src="docs/screenshots/lancamentos-escuro.png" width="200" alt="Lista de lançamentos no tema escuro"><br><sub>Tema escuro</sub></td>
  </tr>
</table>

## Como usar

1. Acesse o **[Carteira](LINK_DO_NETLIFY)** pelo celular ou pelo computador.
2. Crie uma conta com nome, e-mail e senha. Ela já vem com categorias prontas (todas editáveis).
3. Cadastre suas contas (banco, poupança, carteira) e comece a lançar pelo botão **+**.
4. Para dividir gastos, crie um perfil compartilhado (por exemplo, "Casa") e convide a outra pessoa pelo e-mail.

## Funcionalidades

**Dia a dia**
- Botão **+** em qualquer tela para lançar um gasto ou uma entrada
- Valor com máscara de dinheiro, categorias mais usadas primeiro, atalhos Hoje/Ontem e última conta já marcada
- Lista por mês, agrupada por dia, com busca em todos os meses e filtros por tipo e conta
- Tocar num lançamento abre a edição (o excluir fica lá dentro)

**Contas e planejamento**
- Contas com saldo calculado: saldo inicial + receitas − despesas ± transferências
- Transferências entre as próprias contas
- Orçamento por mês e categoria, com planejado × gasto e "copiar do mês anterior"
- Metas que acompanham o saldo de uma conta ou um valor informado, com sugestão de quanto guardar por mês

**Gastos divididos**
- Perfis compartilhados por convite de e-mail
- Cada pessoa paga com a própria conta, e o gasto sai do saldo dela
- Cálculo de quem deve para quem, resumido em poucos pagamentos
- Registro do pagamento: quem pagou lança, quem recebeu confirma e escolhe a conta de destino

**Interface**
- Tema claro, escuro ou automático
- Funciona no navegador do celular e do computador, e no app Expo
- Cache local: as telas abrem na hora, mesmo com internet lenta

## Como funciona

```mermaid
flowchart LR
    U[Celular ou computador<br/>React Native + Expo] -- Auth --> A[Firebase<br/>Authentication]
    U -- tempo real --> F[(Cloud Firestore)]
    R[Regras de segurança] -. protegem .-> F
    N[Netlify] -- entrega o app web --> U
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

**Quem pagou não muda.** Num perfil compartilhado, qualquer membro pode corrigir um gasto, mas nunca trocar quem pagou nem a conta usada. Na primeira versão, editar um gasto fazia o pagador virar quem estava editando, e isso desequilibrava a divisão.

## Tecnologias

| Camada | Tecnologia |
|---|---|
| App | React Native 0.74 + Expo SDK 51 + Expo Router |
| Linguagem | TypeScript |
| Web | react-native-web, exportado como SPA |
| Autenticação | Firebase Authentication (e-mail e senha, confirmação de e-mail, recuperação de senha) |
| Banco de dados | Cloud Firestore, com regras de segurança |
| Hospedagem | Netlify |

## Autora

**Laura Radünz Pedro**, formada no Técnico em Informática Integrado ao Ensino Médio pelo IFPR – Campus Cascavel (2026).

[laurarp.dev@gmail.com](mailto:laurarp.dev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/lauraradunzpedro) · [GitHub](https://github.com/LauraRadunz)

---

© 2026 Laura Radünz Pedro. Todos os direitos reservados. O código-fonte não é público.
