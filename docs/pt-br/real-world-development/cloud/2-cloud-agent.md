---
title: "Exercício 2 - Agente do GitHub Copilot na nuvem"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

É provável que poucas organizações — se houver alguma — não enfrentem dívida técnica. Ela pode incluir problemas de segurança não resolvidos, código legado que precisa de atualização ou solicitações de recursos esquecidas na lista de pendências por falta de tempo para implementá-las. O agente do GitHub Copilot na nuvem foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Quando termina o trabalho, ele gera um PR de rascunho para que um desenvolvedor possa revisá-lo. Assim, tarefas tediosas podem ser delegadas, o desenvolvimento pode ser acelerado e os desenvolvedores ficam livres para se concentrar em objetivos mais amplos.

Você vai explorar os seguintes tópicos com o agente do Copilot na nuvem:

- personalizar o ambiente de geração de código.
- garantir que as operações sejam executadas com segurança.
- entender a importância de problemas bem delimitados.
- atribuir problemas ao Copilot.

## Cenários

A Tailspin Toys tem dívida técnica para resolver. As pessoas contratadas inicialmente para criar a primeira versão do site deixaram a documentação em uma situação inadequada — você vai perceber que ela está completamente ausente. Como primeira etapa, a equipe quer adicionar comentários de documentação TSDoc a todas as funções exportadas no aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Cada página de detalhes de um jogo deve mostrar jogos relacionados — outros títulos da mesma categoria — para que as pessoas continuem explorando. A equipe ainda não precisa de uma implementação refinada; quer algo que possa usar para testar a experiência de usuário. Isso é um bloqueio no momento, mas há problemas de prioridade mais alta.

Esses dois exemplos podem ser facilmente adiados e são boas tarefas para atribuir ao agente do Copilot na nuvem. Ele pode trabalhar nelas de forma assíncrona enquanto o desenvolvedor se dedica a outras tarefas e, depois, revisar o trabalho e confirmar se está correto.

## Apresentação do agente do GitHub Copilot na nuvem

O [agente do GitHub Copilot na nuvem](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, de forma semelhante a um desenvolvedor. Assim como no trabalho com uma pessoa desenvolvedora, há várias maneiras de usá-lo, incluindo [atribuir um problema do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois de receber a atribuição, o Copilot cria um pull request de rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode acompanhar a sessão enquanto ela está em andamento ou depois de concluída. Quando a solução estiver pronta para revisão, o Copilot mencionará você no pull request.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot — não dá para pular a etapa de pensar. Até operações aparentemente simples ficam complexas quando examinadas em detalhes. Por isso, [defina cuidadosamente o escopo das tarefas para o agente do Copilot na nuvem][cloud-agent-best-practices]. Trate-o como um parceiro de programação com IA: trabalhe em etapas, aprenda, experimente e adapte. Os fundamentos do desenvolvimento de software não mudam com a chegada da IA generativa.

## Instruções personalizadas neste repositório

Nos exercícios anteriores, você conheceu as instruções personalizadas e como elas orientam o Copilot. Se já fez a atividade prática sobre instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para examiná-lo rapidamente. Antes de atribuir trabalho ao agente do Copilot na nuvem, leia os arquivos de instruções incluídos neste repositório para observar o efeito deles depois.

Abra os arquivos a seguir na interface Web do GitHub ou em um Codespace em execução:

- `.github/copilot-instructions.md` — examine a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` — observe o frontmatter `applyTo`, que limita essas instruções a arquivos `**/*.test.ts`.

Ao atribuir o problema `Code lacks documentation` ao agente na nuvem na próxima seção, procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário no pull request resultante. Essas orientações vêm dos arquivos de instruções que você acabou de revisar. Voltaremos a esse assunto ao revisar os PRs em uma atividade posterior.

## Configure o ambiente de desenvolvimento do agente do Copilot na nuvem

Criar código, independentemente de quem o faça, normalmente exige um ambiente específico e a execução de alguns scripts para preparar as ferramentas e dependências. Isso também se aplica ao Copilot, que executa tarefas de forma semelhante a uma pessoa engenheira de software.

O agente na nuvem usa o [GitHub Actions][github-actions] para preparar o ambiente. Você pode personalizá-lo com um [workflow de configuração especial][setup-workflow], definido no arquivo `.github/workflows/copilot-setup-steps.yml`, executado antes do início do trabalho. Assim, o agente tem acesso às ferramentas e dependências necessárias. Esse workflow já foi configurado para facilitar a atividade e permitir que você aprenda com ela. Ele disponibiliza Node.js, dependências do projeto, binários de navegador para testes de ponta a ponta e o banco de dados SQLite migrado e preenchido da aplicação Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões mínimas necessárias para as suas etapas. O Copilot receberá um token próprio para suas operações.
    permissions:
      # Para clonar o repositório durante a configuração, por exemplo para instalar dependências, é necessária a permissão contents: read. Se você não clonar o repositório, o Copilot fará isso automaticamente depois que as etapas terminarem.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do front-end/aplicativo: Node.js (o aplicativo agora é todo Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra e preenche o banco de dados SQLite local para que as compilações e os testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo se parece com qualquer outro workflow do GitHub, mas tem alguns pontos importantes:

- Ele contém um único trabalho chamado `copilot-setup-steps`, executado no GitHub Actions antes de o Copilot começar a trabalhar no pull request.
- Observe o gatilho `workflow_dispatch`, que permite executar o workflow manualmente na guia **Actions** do repositório. Isso é útil para testar se o workflow funciona sem precisar esperar o Copilot executá-lo.

## Adicione documentação

Embora todos reconheçam a importância da documentação, a maioria dos projetos tem informações desatualizadas ou não tem documentação alguma. Esse tipo de dívida técnica costuma ficar sem solução, reduzindo a produtividade e dificultando a manutenção do código ou a integração de novos desenvolvedores. Felizmente, o Copilot é muito útil para criar documentação, e este é um problema ideal para atribuir ao agente do Copilot na nuvem. Ele trabalhará em segundo plano para gerar a documentação necessária. Você voltará mais tarde para revisar o trabalho.

1. Em uma nova guia do navegador, acesse seu repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo de criação de problema.
4. Selecione **Blank issue**.
5. Defina o campo **Title** como `Code lacks documentation`.
6. Defina o campo **Description** como:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecione **Create** para criar o problema.
8. No lado direito, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

  ![Atribuição do Copilot a um problema](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.
10. Selecione a guia **Pull Requests**.
11. Abra o pull request (PR) recém-gerado, com um título semelhante a `[WIP]: Code lacks documentation`. Se o PR ainda não aparecer na lista, espere alguns minutos e atualize a janela do navegador.
12. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

> [!NOTE]
> A lista de tarefas pode levar alguns minutos para aparecer no PR. O Copilot está criando o ambiente (executando o workflow mencionado anteriormente), analisando o projeto e definindo a melhor abordagem para o problema.

13. Revise a lista e as tarefas que o Copilot pretende concluir.
14. Role a linha do tempo do pull request para baixo. Deve aparecer uma atualização informando que o Copilot começou a trabalhar no problema.
15. Selecione o botão **View session**.

  ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Percorra a sessão em tempo real e observe como o Copilot resolve o problema. Isso inclui explorar o código e entender o estado do projeto, pausar para pensar e definir a abordagem adequada e criar código.

Esse processo provavelmente levará alguns minutos. Um dos principais objetivos do agente do Copilot na nuvem é executar tarefas de forma assíncrona e deixar você livre para se concentrar em outras coisas. Vamos aproveitar esse recurso atribuindo outra tarefa ao agente e, em seguida, escreveremos código para adicionar funcionalidades ao aplicativo.

## Adicione uma seção de jogos relacionados à página de detalhes do jogo

Uma grande vantagem do agente do Copilot na nuvem é a possibilidade de dividir o trabalho: enquanto você se concentra em um conjunto de tarefas, ele pode se dedicar a outro. Talvez adicionar uma seção de jogos relacionados para a equipe de design não leve muito tempo, mas ainda é tempo que você poderia usar em outras tarefas. Vamos atribuir essa tarefa ao agente do Copilot na nuvem.

1. Volte ao repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo de criação de problema.
4. Selecione **Blank issue** para usar o modelo em branco.
5. Defina o campo **Title** como `Show related games on the game details page`.
6. Defina o campo **Description** como:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. Selecione **Create** para criar o problema.
8. No lado direito, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

  ![Atribuição do Copilot a um problema](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, você verá um conjunto de 👀 no primeiro comentário do problema, indicando que o Copilot começou a trabalhar.

![O Copilot usa o emoji de olhos para indicar que está trabalhando no problema](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot já está trabalhando na segunda solicitação. O agente na nuvem trabalha de forma semelhante a uma pessoa engenheira de software, então você não precisa acompanhá-lo ativamente. Basta revisar o trabalho depois de concluído. Agora, vamos nos concentrar em criar e usar agentes personalizados.

## Resumo e próximas etapas

Nesta lição, você explorou o [agente do GitHub Copilot na nuvem][copilot-agents]. Com ele, você pode atribuir problemas ao Copilot para que trabalhe de forma assíncrona. Você pode usá-lo para resolver dívida técnica, criar recursos ou ajudar a migrar código entre frameworks.

Você explorou estes conceitos:

- personalizar o ambiente de geração de código.
- garantir que as operações sejam executadas com segurança.
- entender a importância de problemas bem delimitados.
- atribuir problemas ao Copilot.

Enquanto o agente na nuvem trabalha em segundo plano, vamos criar e usar agentes personalizados. O [agente do Copilot na nuvem também pode usar servidores MCP][cloud-agent-mcp] e tem acesso às instruções personalizadas que você explorou nos módulos anteriores.

## Recursos

- [Sobre os agentes do Copilot][copilot-agents]
- [Atribuir problemas do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o workflow de configuração do agente do Copilot na nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
