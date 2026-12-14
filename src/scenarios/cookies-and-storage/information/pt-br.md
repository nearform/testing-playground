Quase todo site real mostra um banner de consentimento de cookies na primeira visita, e ele cobre a página até ser respondido, por isso é a primeira coisa que atrapalha um teste de ponta a ponta. Aqui o banner só aparece um segundo depois de a página carregar, como acontece com banners adicionados por um script de terceiros, então verificar que ele não está lá logo após o carregamento passa cedo demais.

## Onde o estado é guardado

- A escolha fica guardada no cookie `tp_cookie_consent` (`accepted`, `rejected` ou `custom`), e as escolhas de análise e marketing ficam no `localStorage` em `tp:cookie_preferences`, então ambas sobrevivem a um recarregamento.
- O caminho do cookie é `/testing-playground`, então ao defini-lo em um teste informe esse caminho além do domínio; um cookie em `/` só é usado quando não há nenhum no caminho do playground.
- A nota de sessão no `sessionStorage` (`tp:session_note`) permanece após recarregar a página. Uma aba aberta de forma independente ou um novo contexto do navegador começa sem nota. Se o exercício abrir uma aba da mesma origem com `window.open(location.href)` e mantiver o acesso à aba de origem, a nova aba recebe uma cópia da nota. Salvar outra nota na nova aba deixa a original intacta. Use `window.open(location.href, '_blank', 'noopener')` para começar sem nota.

## Mantendo os testes independentes

- Testes que compartilham um contexto do navegador vazam esse estado entre si, então comece cada teste com um contexto limpo ou use Limpar tudo.
- Clicar no banner em todo teste é lento e frágil; em vez disso, prepare o estado antes de a página carregar, com `context.addCookies`, `page.addInitScript` ou um `storageState` salvo no Playwright, ou com `cy.setCookie` e `onBeforeLoad` no Cypress, como mostrado no fim da página.
- Para comparar a primeira visita com uma visita posterior, mantenha a aba atual aberta e acesse o exercício em um perfil de navegador novo ou em um [navegador isolado](https://cloudbrowser.tv/browser-sandbox). Após o atraso, o banner de consentimento deve aparecer e a nota salva deve estar vazia.

## Inspecionando e limpando o armazenamento

- A visualização ao vivo só lê o armazenamento quando esta página o altera, então, depois de alterar o armazenamento a partir de um teste, clique em Atualizar ou recarregue a página.
- Limpar tudo remove apenas o que este cenário armazena; as configurações de idioma e tema do próprio site são mantidas.
