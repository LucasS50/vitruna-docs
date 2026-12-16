# Vitruna — situação técnica e roadmap

O desenvolvimento segue na branch `dev/fase-1-fundacao` dos três repositórios. A `main` permanece reservada à entrega revisada. O sistema ainda precisa de homologação antes da produção.

## Etapa 19 em 16/12/2026

A [central de autenticação pelo navegador](AUTENTICADOR.md) permite ativar a verificação em duas etapas, trocar o navegador com confirmação no novo aparelho e revogar a autorização mantendo o segundo fator. A tela `/seguranca` gerencia a conta. A central `/autenticador` exibe códigos de seis dígitos em períodos de 60 segundos.

| Projeto | Versão e verificação |
| --- | --- |
| API | [64140cb](https://github.com/LucasS50/vitruna-backend/commit/64140cb4f8b32ef14fe287e438111b4eea64071d) · [CI aprovado](https://github.com/LucasS50/vitruna-backend/actions/runs/49861401145) com 27 migrações, 29 testes unitários, 66 de integração e compilação |
| Interface | [1bb4bf8](https://github.com/LucasS50/vitruna-frontend/commit/1bb4bf89bf7ad787b7edfe648576ec3a21229669) · [CI aprovado](https://github.com/LucasS50/vitruna-frontend/actions/runs/49860853814) com 10 testes, verificação de tipos e compilação |

O teste local no Chromium passou com três perfis independentes. A equipe ainda precisa repetir a jornada em aparelhos físicos e conferir o ambiente HTTPS. Os detalhes e as variáveis necessárias estão no roteiro da central.

**Próxima ação da etapa 19** — preparar a exigência de dois fatores para administradores da plataforma, incluindo o primeiro acesso e a recuperação de conta antes de tornar a regra obrigatória.

## Entregue no código e em testes automatizados

- API NestJS + PostgreSQL/Prisma, migrações versionadas, autenticação por sessão HttpOnly e confirmação/recuperação via tokens.
- Landing page responsiva, cadastro e login dos administradores.
- Vitrine pública por slug, sem login do consumidor, catálogo, variantes, busca, filtros e carrinho local por loja.
- Mensagem de WhatsApp com carrinho e total estimado; sem pagamento ou registro automático de pedido.
- Painel do proprietário: produtos, estoque por SKU, fotografias, galeria e configuração de WhatsApp.
- Upload seguro de JPG/PNG/WebP para storage compatível com S3, **dependente de credenciais externas**.
- Dashboard do lojista com KPIs reais e personalização básica de cores/texto.
- Cadastro de funcionários, perfis de gerente/atendente e permissões de catálogo/estoque aplicadas na API, com desativação de acesso por loja.
- Convites por e-mail com expiração de 48 horas, cancelamento, aceite de conta existente e cadastro de funcionário novo sem criar loja; exige SMTP configurado.
- ADM Vitruna global: CRUD inicial de planos, módulos, empresas, assinatura e recebimentos **manuais**.
- Contratação e renovação interna com protocolo, solicitação vinculada ao lojista verificado, fila comercial, atendimento via WhatsApp e confirmação manual sem publicação automática.
- Exclusividade de solicitação aberta por loja garantida no PostgreSQL (índice parcial) e primeiros eventos de auditoria de finanças no ADM.
- Publicação pública exige período pago ou carência válida, mesmo que exista vencimento futuro cadastrado.
- Testes de bloqueio por vencimento, suspensão, autorização global e isolamento entre lojas.
- Aplicação do módulo `catalog` no backend, nas operações do lojista e na vitrine pública.
- A suíte de integração também cobre pedidos, estoque, promoções, relatórios, operadores da plataforma, atendimento e financeiro manual.
- Edição manual dos módulos incluídos em planos, com alterações que afetam imediatamente as lojas assinantes.
- Documentação de manutenção e comentários nos arquivos mais importantes do sistema.

## Sem homologação / pendente

- Configuração e testes reais de SMTP, bucket e CDN.
- RLS no banco, role de execução restrita e política robusta de isolamento.
- Exigência de dois fatores para administradores, recuperação assistida por perda total dos fatores, auditoria ampla e homologação dos operadores SaaS.
- Auditoria de convites e permissões, proteção contra abuso distribuído e revisão da aplicação dos módulos por plano.
- Testes ponta a ponta no navegador em ambiente completo com múltiplas empresas.
- Homologar pedidos internos, baixa e estorno de estoque, conciliação e reversão de pagamentos manuais.
- Upload de logotipos e banners, personalização avançada, contraste e acessibilidade.
- Limitação comercial/planos aprovada pelo proprietário da plataforma.
- Deploy, backups, monitoramento, LGPD, termos e privacidade.

## Regras de identidade

| Área | Banco | Pode acessar |
|---|---|---|
| ADM Vitruna | User.platformRole=SUPERADMIN | todas as empresas, planos, módulos e financeiro manual |
| Operador da plataforma | User.platformRole=OPERATOR | somente as funções concedidas |
| Superadmin da loja | StoreMember.role=OWNER | somente sua própria loja |
| Equipe da loja | StoreMember.role=MANAGER/ATTENDANT | permissões restritas, ainda a detalhar |
| Consumidor | sem usuário | catálogo e carrinho sem autenticação |

## Qualidade e aceitação

- Migrations aplicáveis e builds no GitHub Actions.
- Testes unitários e PostgreSQL reais para isolamento de tenants.
- Homologação pelo navegador e revisão de segurança **ainda necessárias**.
- Não publicar credenciais nem ativar produção sem revisão de segurança.

## Critério de encerramento
Consulte [o roteiro de release no backend](https://github.com/LucasS50/vitruna-backend/blob/dev/fase-1-fundacao/docs/RELEASE_READINESS.md). Builds de GitHub Actions não substituem SMTP, storage, navegador real, HTTPS, backups, RLS e MFA validados no ambiente de produção.
