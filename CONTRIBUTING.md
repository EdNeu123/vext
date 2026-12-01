# Contribuindo com o Vext CRM

Bem-vindo! Aceitamos contribuições em português ou inglês, incluindo documentação, testes, acessibilidade e correções de código.

## Antes de começar

- Leia o [README](README.md), o [código de conduta](CODE_OF_CONDUCT.md) e a [política de segurança](SECURITY.md).
- Procure uma [issue aberta](https://github.com/EdNeu123/vext/issues) que combine com seus interesses. Issues com `good first issue` são pontos de partida.
- Comente na issue explicando brevemente o que pretende fazer; aguarde alinhamento se a alteração for grande ou houver outra pessoa trabalhando.
- Use apenas dados fictícios, um banco local descartável e credenciais próprias. Não conecte o ambiente de contribuição a serviços de produção.

## Ambiente e primeira contribuição

1. Faça um fork de [EdNeu123/vext](https://github.com/EdNeu123/vext/fork) e clone seu fork.
2. Adicione o upstream: `git remote add upstream https://github.com/EdNeu123/vext.git`.
3. Sincronize main: `git fetch upstream` e `git merge --ff-only upstream/main` na sua branch main.
4. Crie uma branch: `git switch -c fix/descricao-curta`.
5. Siga o setup Docker e as variáveis do README. Prefira Node.js 22 LTS, Git e Docker Compose v2. Use `npm ci` em backend e frontend.
6. No Windows PowerShell, use `Copy-Item .env.example .env` em vez de `cp` se necessário.
7. Faça uma mudança pequena e coerente, com testes ou passos de reprodução.
8. Revise `git diff`, faça commit e push da branch. Abra um PR para `EdNeu123/vext:main`.

## Verificação local

- Backend: em `backend/`, execute `npm ci`, `npm run generate`, `npm run build` e `npm test`. Configure as variáveis e banco local quando necessários.
- Frontend: em `frontend/`, execute `npm ci` e `npm run build`; teste visualmente as telas afetadas.
- Documentação: confira links, comandos e passos reproduzíveis.
- Se uma verificação não puder ser executada, diga por quê no PR. Não declare testes que não rodou.

## Padrões

Mantenha a arquitetura MVC, as regras de negócio nos services e os contratos existentes da API. Prefira mudanças pequenas, acessíveis e tipadas. Use Conventional Commits (`fix:`, `feat:`, `docs:`, `test:`). Não acrescente dependências ou custos sem justificar. Não versione segredos, dados pessoais, tokens ou dumps.

Ferramentas de IA podem auxiliar, mas o autor deve compreender, testar e revisar o código, indicar uso material de IA e respeitar licenças. Não aceitamos PRs artificiais, duplicados, spam ou alterações sem benefício verificável. Não fragmente uma correção apenas para gerar mais PRs.

Ao contribuir, você declara possuir os direitos necessários sobre a contribuição e concorda em disponibilizá-la sob a licença do projeto. Preserve avisos de direitos autorais e licenças de terceiros.

## Revisão

Um mantenedor verificará escopo, qualidade, segurança e testes. Mudanças podem receber solicitações de ajuste ou ser recusadas. Não há garantia de merge. Seja respeitoso e paciente.

English summary: choose an open issue, discuss your approach, fork, create a branch, follow the README for setup, run relevant checks, and open a focused PR. Contributions in English are welcome.
