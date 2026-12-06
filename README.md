# Heitor Girotto

**Desenvolvimento de software sob medida: automação, segurança de dados, servidores, web e aplicativos.**
dev.girotto · [autarkia.com.br](https://autarkia.com.br)

Projeto, construo e mantenho software que roda em produção, do requisito ao deploy validado, com testes, segurança e documentação como parte da entrega. Meu trabalho está em uso na Autarkia, na Nota Perfumaria e no Grupo MultiLink.

## Áreas de atuação

| Área                | O que entrego                                                                        |
| ------------------- | ------------------------------------------------------------------------------------ |
| Software sob medida | Sistemas de gestão, e-commerce, painéis administrativos e integrações                |
| Automação           | Rotinas agendadas, integrações entre sistemas, pagamentos e agentes de IA            |
| Segurança de dados  | Controle de acesso no banco, segredos fora do código, backup com restauração testada |
| Servidores          | Deploy contínuo, hospedagem em nuvem e VPS, monitoramento e alertas                  |
| Web e aplicativos   | Sites, lojas virtuais e aplicativos instaláveis (PWA) com uso sem conexão            |

---

## Projetos

O código é privado por envolver dados de clientes e de operação. Arquitetura, fluxos e trechos podem ser apresentados em reunião.

### Autarkia · estúdio de desenvolvimento e hub de IA

[autarkia.com.br](https://autarkia.com.br)

Plataforma que sustenta os projetos do estúdio: site comercial, API, painel de operação e a base de componentes reutilizada em cada entrega.

- Site comercial e API em produção, com versionamento e registro de cada publicação.
- Painel de infraestrutura e consumo (ITM · Infra Tech Monitor), instalável como PWA: visão geral, segurança e alertas.
- Orquestração de agentes de IA com aprovação humana, registro de custos e pausa.
- Monorepo com biblioteca de componentes, kit WebGL/3D e template de site imersivo, cobertos por testes de unidade e ponta a ponta, incluindo acessibilidade.
- Contrato de API documentado em OpenAPI; integração contínua, guia de contribuição e política de segurança.

`TypeScript` `Node.js` `Fastify` `MySQL` `Three.js / WebGL` `Playwright` `Vitest` `OpenAPI`

### Nota Perfumaria · e-commerce

[notaperfumaria.com](https://notaperfumaria.com)

Loja virtual completa, do catálogo ao pós-venda, operada no dia a dia.

- Loja, painel administrativo e área de afiliados e revenda, com PWA que funciona sem conexão.
- Pagamentos integrados (Asaas), com camadas de prevenção a fraude no cartão.
- Funções serverless e banco PostgreSQL no Supabase, com controle de acesso por linha (RLS) em todas as tabelas.
- Mais de 600 testes automatizados a cada envio: regras de pagamento, frete e taxas, além do fluxo de compra em navegador real.
- Backup diário criptografado, com restauração testada automaticamente.

`JavaScript` `Node.js` `PostgreSQL` `Supabase` `Vercel` `Cloudflare Workers` `Playwright` `GitHub Actions`

### Grupo MultiLink · gestão de frotas e rastreamento

Plataformas para operação de frotas.

- Rastreamento em tempo real, cercas virtuais e alertas.
- Controle de viagens, abastecimento e manutenção.
- Cobrança automatizada e conferência entre contratos e faturamento.

`TypeScript` `React` `Supabase` `Traccar`

---

## Como trabalho

- **Entrega verificável.** Critério de aceite definido antes, testes no caminho afetado e validação em produção depois do deploy.
- **Segurança desde o início.** Segredos fora do código, acesso validado no servidor, controle de acesso no banco e backup com restauração testada.
- **Continuidade.** Estado do projeto, decisões e pendências ficam versionados junto com o código, para que qualquer pessoa consiga retomar.
- **Mudança mínima.** Reaproveito o que já existe e altero só o necessário para resolver o objetivo completo.

## Stack principal

| Área           | Tecnologias                                                    |
| -------------- | -------------------------------------------------------------- |
| Front-end      | TypeScript, React, Next.js, Tailwind CSS, Three.js             |
| Back-end       | Node.js, Fastify, funções serverless                           |
| Dados          | PostgreSQL, Supabase, MySQL                                    |
| Qualidade      | Testes de unidade, Playwright, GitHub Actions                  |
| Infraestrutura | Vercel, Cloudflare (Workers, R2), VPS Linux                    |
| Integrações    | Pagamentos (Asaas), rastreadores (Traccar), agentes de IA      |

## Contato

Para orçamento ou conversa sobre um projeto:

- E-mail: [heitor.frotista@gmail.com](mailto:heitor.frotista@gmail.com)
- WhatsApp: [(11) 98240-1983](https://wa.me/5511982401983)
- Instagram: [@dev.girotto](https://instagram.com/dev.girotto)
