# Changelog

Todas as mudanças relevantes do StockLab estão neste arquivo.

O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).

## [1.5.0] - 2026-12-09

### Adicionado

- Preço unitário por produto e card "Valor em estoque" na visão geral.
- Estoque mínimo configurável em cada produto, com alerta de "Estoque baixo" e lista "Estoque em atenção".
- Campo "Responsável" em cada movimentação e coluna correspondente no histórico.
- Filtros do histórico de movimentações por operação, produto e data.
- Coluna "Estoque mínimo" na exportação CSV.
- Página de login (`login.html`) com três modos: entrar, solicitar acesso e configuração inicial do primeiro administrador.
- Página de configurações da conta (`conta.html`): alterar nome e senha, manter conectado, sair e excluir a própria conta.
- Solicitação de acesso com aprovação: novas pessoas ficam pendentes até um administrador aprovar ou recusar, com escolha do perfil (usuário ou administrador).
- Proteção das páginas por login (`auth.js`) e botão "Sair" com avatar no painel.
- Servidor Node sem dependências (`server.js`) e `package.json` com os comandos `npm start` e `npm run dev`.
- Arquivos `auth.css`, `.gitignore`, `LEIA-ME.txt` e este `CHANGELOG.md`.

### Alterado

- Busca de produtos sem diferenciar maiúsculas de minúsculas.
- Exclusão de produto passa a pedir confirmação.
- Preço e demais campos são salvos corretamente ao editar um produto.
- O SKU de cada produto é único, sem diferenciar maiúsculas de minúsculas, no cadastro e na edição.

### Corrigido

- Saldo de estoque: a saída agora diminui o saldo e a entrada aumenta (`p.stock += type === 'entrada' ? quantity : -quantity`).
- Valor em estoque calculado com preço × quantidade.
- Trecho quebrado na exportação CSV (criação do link de download).

### Segurança

- Nomes e observações digitados por usuários são exibidos como texto, sem interpretar HTML.
- Senhas guardadas com hash e bloqueio temporário após várias tentativas erradas.
- O servidor Node só entrega arquivos do site (`.html`, `.css`, `.js` e imagens) e bloqueia acesso a `server.js`, `package.json` e a pastas fora do projeto.

### Limitações conhecidas

- Os dados ficam no navegador (localStorage): cada computador tem seus próprios produtos e contas, e um pedido de acesso não chega ao administrador em outro computador.
- Não há recuperação de senha por e-mail.
- Persistência compartilhada entre usuários ainda é uma ideia pendente.

[1.5.0]: https://github.com/macielexpedito/StockLab/tree/main
