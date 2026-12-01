# Política de segurança / Security policy

O Vext CRM está em desenvolvimento. Não há compromisso formal de suporte ou SLA. Use a branch principal como referência e mantenha as dependências atualizadas.

## Reportar uma vulnerabilidade

Utilize a opção **Report a vulnerability** na [aba Security](https://github.com/EdNeu123/vext/security), se disponível. Caso não esteja habilitada, solicite um canal privado ao mantenedor pelo perfil [EdNeu123](https://github.com/EdNeu123), sem publicar detalhes da falha.

Informe em privado a versão/commit afetado, impacto, passos mínimos de reprodução em ambiente autorizado e uma possível mitigação. Não inclua dados reais de clientes, credenciais ou tokens. Não teste sistemas de terceiros ou ambientes de produção sem autorização explícita.

Não abra issues públicas para vulnerabilidades ainda não corrigidas. O mantenedor fará a triagem conforme disponibilidade e coordenará a divulgação responsável.

## Desenvolvimento seguro

- Use banco e credenciais descartáveis em ambiente local isolado.
- Gere segredos JWT e refresh distintos e aleatórios; nunca reutilize exemplos de senha em produção.
- Mantenha o arquivo .env fora do Git; apenas exemplos sem segredos devem ser versionados.
- Não exponha portas do PostgreSQL/pgAdmin à internet; restrinja o acesso à máquina local.
- Revise autorização entre equipes, validação de entrada, logs e tratamento de dados antes de alterar endpoints.
- Caso uma credencial tenha sido versionada, revogue e rotacione-a; remover o arquivo não elimina o histórico.

English: report security issues privately via GitHub Security if enabled, or request a private contact method. Do not publish exploit details or real customer data.
