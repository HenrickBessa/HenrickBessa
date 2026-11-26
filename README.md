<div align="center">

# Henrick Bessa

**Desenvolvedor Full Stack · Fundador da [AplicarOn](https://www.aplicaron.com.br)**

Sites, sistemas e automação com IA para empresas. Joinville/SC, Brasil.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-henrick--bessa-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/henrick-bessa-16788a153/)
[![Site da AplicarOn](https://img.shields.io/badge/AplicarOn-aplicaron.com.br-0B1A2E?style=for-the-badge)](https://www.aplicaron.com.br)
[![AplicarOn no LinkedIn](https://img.shields.io/badge/AplicarOn_no_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/aplicaron)

</div>

## Sobre

Bacharel em Engenharia de Software pela Católica de Santa Catarina. Desde 2023 toco a AplicarOn, onde faço o projeto de ponta a ponta: levantamento com o cliente, banco de dados, back-end, front-end, testes e publicação.

Na telemedicina, fui gestor de projetos e desenvolvedor de uma plataforma com app em React Native e cobrança por Asaas e Stripe.

Aberto a vagas full stack ou front-end: presenciais ou híbridas em Joinville/SC, e remotas.

## Stack principal

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)

**Dados e back-end**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

**Qualidade e entrega**

![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=flat-square&logo=sentry&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**IA no fluxo de desenvolvimento:** Claude Code e GitHub Copilot, com revisão humana antes de cada mudança ir ao ar.

## Como eu trabalho

Exemplos do site da AplicarOn, que está no ar:

- **Banco com regra de acesso testada:** RLS em todas as tabelas, funções no Postgres e testes pgTAP a cada migração.
- **Servidor no meio:** o navegador não fala direto com o banco, e toda entrada é validada com Zod.
- **Testes em três níveis:** unitários (Vitest), integração contra o banco local e ponta a ponta (Playwright, com axe para acessibilidade).
- **Privacidade (LGPD):** dado pessoal fora de logs e de e-mails de notificação, e anonimização de registros vencidos.
- **Cobrança:** eventos de webhook do Asaas gravados de forma idempotente, porque o mesmo evento pode chegar mais de uma vez.
- **CI com scan de segredos:** o build falha se uma chave secreta aparecer no repositório.

## AplicarOn

### Serviços

| Serviço | O que entrega |
| --- | --- |
| [Sites](https://www.aplicaron.com.br/servicos/sites) | Site institucional e landing page rápidos no celular, otimizados para o Google e com contato direto no WhatsApp |
| [Sistemas](https://www.aplicaron.com.br/servicos/sistemas) | Sistema sob medida para substituir planilhas: agenda, pedidos, estoque, painéis e portais com acesso seguro |
| [Aplicativos](https://www.aplicaron.com.br/servicos/aplicativos) | Aplicativos para Android e iOS, do protótipo à publicação nas lojas |
| [Automação com IA](https://www.aplicaron.com.br/servicos/automacao-ia) | Chatbot de WhatsApp com IA, triagem de documentos e integração entre sistemas |

### Produtos

| Produto | O que é | Situação |
| --- | --- | --- |
| [Agenda + Cobrança](https://www.aplicaron.com.br/produtos/agenda-cobranca) | Agenda online, lembrete no WhatsApp e cobrança automática de atrasados | Disponível |
| [AplicarSaúde](https://www.aplicaron.com.br/produtos/aplicarsaude) | App para o idoso registrar glicemia e pressão com uma foto do aparelho, com painel para a família | Em piloto |
| [AplicarAgro](https://www.aplicaron.com.br/produtos/aplicaragro) | Controle de rebanho a pasto: lotes, pesagem e custo por arroba, mesmo sem sinal no campo | Em piloto |

### Projetos

| Projeto | O que foi feito | Stack |
| --- | --- | --- |
| [AGI Incorporações](https://www.aplicaron.com.br/clientes/agi) | Site da incorporadora, experiência interativa do San Remo e painel de leads | Next.js · TypeScript · Tailwind CSS · Supabase |
| [Bazar Bike Motos](https://www.aplicaron.com.br/clientes/bazar-bike-motos) | Catálogo com preço, pedido pelo WhatsApp e painel da loja | Next.js · TypeScript · Tailwind CSS · Supabase |
| [Emer](https://www.aplicaron.com.br/clientes/emer) | Plataforma web de teleconsulta: vídeo no navegador, agendamento e prontuário eletrônico | Next.js · TypeScript · FastAPI · PostgreSQL |
| [Clínica Kavaná](https://www.aplicaron.com.br/clientes/kavana) | Site e sistema da clínica: agenda, prontuário eletrônico e área do paciente | Next.js · TypeScript · FastAPI · PostgreSQL |
| [Atacado das Cestas](https://www.aplicaron.com.br/clientes/atacado-das-cestas) | Site e catálogo com pedido de orçamento para vendas a empresas | React · Vite · JavaScript |
| [AplicarOn](https://www.aplicaron.com.br) | Site da empresa com captação de leads e painel administrativo com MFA | Next.js · TypeScript · Supabase · pgTAP · Playwright |

Outros projetos: site do Studio Dental Bessa e site de atendimento da Clínica Delfos.

### Demonstrações públicas

Telas reais com dados fictícios, em repositórios abertos:

- [AplicarSaúde](https://github.com/HenrickBessa/aplicarsaude-landing)
- [AplicarAgro](https://github.com/HenrickBessa/aplicaragro-apresentacao)
- [AGI Incorporações](https://github.com/HenrickBessa/agi-incorporacoes-apresentacao)
- [Clínica Kavaná](https://github.com/HenrickBessa/kavana-apresentacao)
- [Emer](https://github.com/HenrickBessa/emer-apresentacao)

> O código dos clientes fica em repositórios privados. Posso mostrar em chamada, com o projeto rodando.

<div align="center">

**Tem uma vaga ou um projeto?** Me chama no [LinkedIn](https://www.linkedin.com/in/henrick-bessa-16788a153/).

</div>
