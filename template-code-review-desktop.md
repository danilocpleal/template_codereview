# 🖥️ Template de Code Review para Soluções Desktop (Versão 2)

Este template foi projetado para guiar revisores e autores na avaliação de aplicações desktop, garantindo excelente experiência do usuário (UX), segurança local e robustez, sem jargões de desenvolvimento web.

---

## 🧑‍💻 Guia de Postura e Empatia
Antes de começar a revisar, lembre-se:
*   **Foco no código, nunca na pessoa:** Avalie a implementação, não a capacidade do colega. Prefira *"O código se comporta de forma X..."* em vez de *"Você implementou errado aqui..."*. [3]
*   **Sugira, não ordene:** Use perguntas para incentivar a reflexão. Exemplo: *"O que acha de mover essa tarefa para uma thread separada para não travar a tela?"* [3, 119]
*   **Elogie boas soluções:** Se encontrar um trecho elegante, um bug bem tratado ou uma boa sacada, comente e elogie! [3, 123]
*   **Classifique seus feedbacks com etiquetas claras:** [130, 133]
    *   `[elogio]` Para destacar soluções criativas e bem escritas. [135]
    *   `[sugestao]` Melhorias de legibilidade ou alternativas saudáveis que não bloqueiam a aprovação. [133]
    *   `[ajuste-estetico]` Pequenos detalhes de estilo, nomes ou digitação (não bloqueantes). [135]
    *   `[obrigatorio]` Erros funcionais, travamento de tela ou falhas de segurança que precisam de correção imediata antes do merge. [29]

---

## 📋 Checklist de Revisão (Foco em Desktop)

### 1. Fluidez da Tela (Interface Responsiva)
*   [ ] **A tela congela em tarefas demoradas?** Leituras de arquivos pesados, chamadas de rede ou consultas densas ao banco de dados não devem rodar na thread principal (que desenha a tela) [26]. Se o app exibir a mensagem "(Não respondendo)" do Windows ou travar temporariamente, a operação precisa ser movida para execução em segundo plano [26].
*   [ ] **Existe indicação visual de progresso?** Para ações que demoram mais de 1 segundo, o aplicativo exibe um indicador (como uma barra de progresso ou ampulheta) para avisar ao usuário que o processamento está em andamento?

### 2. Segurança e Privacidade do Usuário Local
*   [ ] **Dados e segredos estão protegidos?** Aplicativos instalados na máquina do cliente podem ser inspecionados ou descompilados. Verifique se chaves de API, senhas do banco de dados ou chaves de criptografia não estão gravadas em texto limpo no código [25].
*   [ ] **Gravação e permissões locais:** O aplicativo grava arquivos e configurações somente em diretórios apropriados (como `AppData` ou pasta de dados do usuário)? Ele evita solicitar privilégios de administrador (UAC) desnecessários?

### 3. Funcionamento Offline e Resiliência
*   [ ] **O aplicativo lida com oscilação de internet?** Em caso de falha de conexão, o app exibe uma mensagem clara e amigável ou simplesmente crasha? Ele consegue enfileirar operações ou trabalhar offline quando necessário?
*   [ ] **Preservação de dados locais em atualizações:** Se esta alteração altera a estrutura de arquivos de salvamento ou tabelas locais (ex: SQLite), existe um script de atualização que migra as informações atuais sem apagar os dados existentes do cliente? [28]

### 4. Robustez e Tratamento de Erros
*   [ ] **Tratamento de exceções locais:** Falhas críticas do sistema operacional (como arquivo não encontrado, falta de espaço em disco ou erro de rede) são capturadas de forma que o aplicativo exiba um aviso útil e continue rodando, em vez de fechar abruptamente? [5, 23]
*   [ ] **Logs de suporte seguros:** Se o programa apresentar um problema na máquina de um cliente, os logs gerados localmente contêm detalhes úteis para o suporte técnico resolver o problema, mas **sem registrar dados sensíveis ou senhas** do usuário? [25, 28]

### 5. Experiência de Uso Local (UX) e Consistência
*   [ ] **Redimensionamento e layout responsivo:** Se a janela for redimensionada ou aberta em resoluções de tela muito baixas ou monitores com alta densidade de pixels (DPI), todos os botões, tabelas e textos continuam visíveis e utilizáveis, sem quebras?
*   [ ] **Acessibilidade básica via teclado:** O usuário consegue usar o aplicativo de forma ágil navegando com a tecla `Tab` entre os campos e acionando ações primárias com `Enter` e `Esc`?

---

## 🚀 Como usar este template
1. **Copie o conteúdo acima** e salve-o como `.github/pull_request_template.md` (or equivalent in your repository).
2. Incentive os desenvolvedores a usarem o checklist ao abrirem um Pull Request para garantir um fluxo assertivo e sem atritos antes da revisão humana! [31]
