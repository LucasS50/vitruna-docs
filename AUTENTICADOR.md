# Vitruna Security no navegador

Desde 16/12/2026, a versão de desenvolvimento permite trocar e revogar o navegador autorizado. O recurso protege a conta em todas as lojas em que ela tem acesso. A vitrine pública continua aberta ao consumidor sem cadastro.

## Primeiro acesso

1. Entre na conta no computador e abra `/seguranca`. Digite a senha atual e selecione **Vincular celular**.
2. Em outro navegador, sem uma sessão ativa do Vitruna, abra `/autenticador` e cole a chave. A chave vale uma vez por até dez minutos. Quem receber essa chave poderá iniciar a vinculação. Mantenha-a em sigilo.
3. Na mesma sessão do computador, digite a senha e os seis dígitos exibidos no celular. A central usa o horário do servidor e precisa de internet. Após o uso, aguarde a virada do minuto para ter outro código.
4. Guarde os dez códigos de recuperação fora do celular. O sistema os mostra uma única vez. Cada um serve para uma única verificação. A confirmação encerra todas as sessões da conta.

## Troca ou perda do aparelho

| Situação | Como proceder |
| --- | --- |
| Ainda tem acesso ao aparelho | Selecione **Trocar navegador**. Digite a senha e um código atual. Autorize o novo navegador e confirme com o código gerado nele. |
| Perdeu o aparelho e tem outro à mão | Use um código de recuperação para entrar. Em Segurança, use a senha e outro código de recuperação para começar a troca. Conclua a confirmação no novo navegador. |
| Precisa interromper o acesso imediatamente | Selecione **Revogar navegador**. Informe a senha e um segundo fator. Confirme que guardou pelo menos dois códigos ainda disponíveis depois dessa verificação. |
| A autorização venceu ou foi revogada | Use um código de recuperação para entrar e outro para vincular um navegador. A autorização do navegador dura 90 dias. |
| Usa o autenticador anterior | Selecione **Migrar para o navegador**. O fator anterior de 30 segundos funciona até a confirmação do novo navegador. |
| Não tem mais o navegador nem códigos de recuperação | Preserve uma sessão aberta, se houver, e procure o suporte. Esta versão não oferece desbloqueio apenas por senha nem remoção administrativa do segundo fator. |

**A troca** mantém o fator anterior válido até a confirmação. Nesse momento, a API substitui a chave, invalida a autorização antiga e os códigos de recuperação anteriores, gera dez novos códigos e encerra todas as sessões.

**A revogação** desautoriza o navegador imediatamente, invalida os códigos de seis dígitos associados àquela autorização, cancela qualquer vinculação pendente e encerra todas as sessões. A conta continua exigindo dois fatores. Os códigos de recuperação restantes continuam válidos. A API exige um saldo mínimo de dois códigos depois dessa operação. Se o saldo for insuficiente, faça a troca direta.

**O cancelamento** descarta a vinculação pendente. Quem já tinha um navegador autorizado continua com ele. O código usado para iniciar a operação permanece consumido. Se a chave se perder antes de autorizar o celular, cancele a vinculação na sessão original e comece outra. A expiração da chave e o encerramento da sessão original impedem a confirmação.

## Contrato da API

As rotas abaixo usam o prefixo `/api/v1/auth/mfa`. Nas operações com sessão, a API identifica a conta pelo cookie de sessão. Não aceite o identificador do usuário no corpo da requisição.

| Método e rota | Entrada e efeito |
| --- | --- |
| `GET /` | Retorna modo, validade do navegador, saldo de recuperação e situação da vinculação na sessão atual. |
| `POST /setup` | Recebe `password` para a primeira ativação. Recusa a operação se a conta já tem dois fatores ativos. |
| `POST /device/replace` | Recebe `password` e `code` do fator atual ou de recuperação. Inicia uma vinculação sem substituir o fator em uso. |
| `POST /device/pair` | Recebe `token` no navegador separado e grava o cookie HttpOnly de dispositivo. A chave só pode ser resgatada uma vez. |
| `GET /device/code` | Exige o cookie do navegador. Retorna o código, ou `null` para o período já usado, com os horários do servidor e da expiração. |
| `POST /confirm` | Recebe `password` e `code` do novo navegador na sessão de origem. Ativa a autorização e retorna o novo conjunto de recuperação. |
| `POST /cancel` | Cancela a vinculação da sessão atual. |
| `POST /device/revoke` | Recebe `password` e `code` do fator atual ou de recuperação. Remove o navegador e preserva a verificação em duas etapas. |

## Ambiente de testes e homologação

- Use um banco de testes. Gere o cliente Prisma com `npm run db:generate` e aplique as migrações com `npm run db:deploy`, incluindo `20261216173000_mfa_enrollment`.
- Configure `MFA_ENCRYPTION_KEY` na API com 32 bytes aleatórios em 64 caracteres hexadecimais. Preserve a chave entre reinícios e instâncias. Uma mudança sem migração impede a leitura dos segredos existentes. Não a envie ao cliente nem a registre em logs.
- Execute `npm run ops:preflight` na API antes da homologação. A verificação recusa chaves vazias ou fora do formato e não exibe o segredo. Ela não testa a correspondência da chave com registros anteriores.
- Confira `FRONTEND_ORIGIN`, `NEXT_PUBLIC_API_URL` e o prefixo da API. O cookie de dispositivo usa `SameSite=Strict` e o caminho `/api/v1/auth/mfa`. Em homologação externa, use HTTPS, `COOKIE_SECURE=true` e origens compatíveis com o envio desse cookie.
- A tabela `MfaEnrollment` guarda no máximo uma vinculação pendente por usuário. A remoção da sessão de origem elimina a vinculação. A expiração é validada no servidor. Uma tentativa expirada pode permanecer no banco até a limpeza da sessão ou a próxima vinculação.
- Os eventos de início, ativação, cancelamento, troca e revogação são registrados em `AdminAuditEvent` sem senhas, tokens ou códigos. O uso do fator é serializado por conta junto com a operação que o consome.

## Roteiro de verificação

1. Execute `npm run typecheck`, `npm test` e `npm run build` nos dois projetos. Execute também `npm run test:integration` na API.
2. Use três perfis de navegador separados para o computador, o celular atual e o novo. Confira o uso único da chave, a confirmação pela sessão original, a contagem regressiva e o login após o minuto mudar.
3. Cancele uma troca e valide o acesso anterior. Conclua outra e confirme a recusa do navegador e das recuperações antigas. Teste login com recuperação, revogação, encerramento das sessões e vinculação depois de uma revogação.
4. Em um ambiente HTTPS de homologação, repita com aparelhos físicos, duas contas e perfis de loja e de plataforma. Verifique o comportamento ao apagar cookies, voltar de uma aba suspensa e perder a conexão.

A validação local usou PostgreSQL 16, os módulos de autenticação do NestJS, as páginas de autenticação compiladas pelo Next.js e três contextos isolados do Chromium com dados sintéticos. Cobriu ativação, renovação na virada do minuto, login com seis dígitos e recuperação, cancelamento, troca e revogação. Também foi possível recuperar uma conta revogada com exatamente dois códigos, vincular outro navegador e entrar com o novo conjunto. A homologação em aparelhos físicos e em ambiente externo continua pendente.
