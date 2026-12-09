---
title: "Exercício 6 - Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lição anterior: Monitorar e gerenciar agentes][previous-lesson] |
| :-- |

## Revise o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário. Usou o modo de agente para adicionar filtros no cliente e no servidor, o servidor Playwright MCP para testar manualmente o recurso no navegador e, em seguida, um agente personalizado para implementar recursos de acessibilidade — controles dos modos de alto contraste e claro —, orientando a sessão durante a execução. Agora, você publicará o trabalho local e o revisará como faria com sua equipe.

### Cenário

Os fundamentos do design de software e do DevOps não mudam com a inclusão da IA generativa. Ainda é necessário revisar o que o Copilot produz. Vamos enviar as alterações de acessibilidade do Codespace, abrir um pull request e revisar o diff antes de envolver o restante da equipe.

## Publique os recursos de acessibilidade

Os controles dos modos de alto contraste e claro implementados pelo agente personalizado de acessibilidade nos [Exercícios 4][exercise-4] e [5][exercise-5] estão no Codespace como alterações com commit. Vamos enviá-los em uma branch e abrir um pull request para que a equipe possa revisá-los.

1. Volte ao Codespace.
2. Abra a visualização **Source Control** no VS Code.
3. Confirme que as alterações de acessibilidade estão em commits. Se houver alterações sem commit do Exercício 5, prepare-as e faça commit agora com uma mensagem descritiva, como `Add high-contrast and light-mode toggles`.
4. Publique a branch selecionando **Publish Branch** (ou use o menu **...** → **Push**).
5. O VS Code oferecerá abrir a nova branch no github.com. Aceite o aviso ou acesse manualmente o repositório e selecione **Compare & pull request** no banner da branch.
6. Defina um título claro, como `Add high-contrast and light-mode toggles`, e uma breve descrição do que foi feito e por quê.
7. Selecione **Create pull request**.
8. Depois de abrir o PR, selecione a guia **Files changed** e revise o trabalho de ponta a ponta. Preste atenção especial a:
   - componentes da interface para alternar entre os modos.
   - uso do armazenamento local para manter as preferências do usuário.
   - alterações de CSS ou estilo para os modos de alto contraste e claro.
   - atributos de acessibilidade (rótulos ARIA, navegação pelo teclado etc.).
   - código JavaScript/TypeScript que controla a alternância de modos.
9. Volte à guia **Conversation**.
10. Se algum workflow estiver aguardando aprovação, selecione **Approve and run workflows**.

    ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

11. Aguarde a conclusão dos workflows. Se tudo der certo, eles serão aprovados.

> [!TIP]
> Quer uma segunda opinião sobre o trabalho de acessibilidade? Mencione `@copilot` em um comentário no PR com uma solicitação, como "revise este PR para encontrar outros problemas de WCAG" ou "sugira melhorias para a navegação pelo teclado". O Copilot iniciará uma nova sessão para tratar do comentário.

## Exercício opcional - continue explorando localmente

Trabalhar de forma iterativa com um agente no IDE exige prática, e a única maneira de desenvolver essa habilidade é usá-la. Algumas ideias para outras sessões no VS Code:

- Criar um formulário para manifestar interesse em apoiar o jogo na página de detalhes.
- Implementar paginação na página de listagem de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados em `src/lib/`.
- Ampliar o escopo do agente de acessibilidade, por exemplo, para auditar a ordem de foco do teclado no site inteiro.

## Resumo

Parabéns, você concluiu o percurso do VS Code. Neste laboratório, você:

- **Usou o Playwright MCP para testar manualmente o recurso.** Adicionou o servidor Playwright MCP e deixou que o Copilot controlasse um navegador para verificar a filtragem antes de abrir um pull request.
- **Usou o modo de agente para coordenar alterações em várias camadas.** Em uma única sessão, adicionou uma funcionalidade de filtragem que afetou o cliente, o servidor e os testes.
- **Usou um agente personalizado.** Selecionou o agente de acessibilidade na lista e acompanhou a implementação do modo de alto contraste conforme as instruções do repositório.
- **Gerenciou e orientou uma sessão de agente.** Revisou as alterações propostas no chat, aceitou as desejadas e ampliou a sessão com um pedido complementar para o modo claro.
- **Concluiu o fluxo com um pull request.** Publicou o trabalho local e revisou tudo de ponta a ponta, como faria com a equipe.

## Revisão e próximos passos

O percurso obrigatório do VS Code terminou; você pode concluir o workshop aqui.

Se quiser ampliar sua compreensão dos recursos de agente do Copilot, os outros percursos apresentam cenários relacionados em ambientes diferentes:

- 💻 **[Percurso do CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills, um agente personalizado de QA, Playwright MCP, Agent Merge e transferências de contexto.
- ☁️ **[Percurso do agente de nuvem](../../cloud/)** — atribua issues ao agente de nuvem, monitore sessões pela página de agentes e itere de forma assíncrona sobre pull requests.

Você também pode continuar o trabalho iniciado. O [awesome-copilot][awesome-copilot] é uma ótima fonte de arquivos de instruções, agentes personalizados e skills que podem ser adaptados aos seus projetos.

Como extensão opcional, [Opcional: Incorporar o Foundry][exercise-7] usa o VS Code e o Microsoft Foundry Toolkit para preparar um modelo, implantar o Backer Concierge e conectá-lo ao site.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Monitorar e gerenciar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
