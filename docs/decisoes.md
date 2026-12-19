# Decisões técnicas

Registro curto das escolhas do projeto e do porquê de cada uma. Serve para revisar antes de entrevistas e para não reabrir o que já foi decidido sem motivo novo.

## D1 — TypeScript de ponta a ponta
- **Decisão:** React + Vite (frontend), NestJS (backend), PostgreSQL + Prisma (banco).
- **Por quê:** é a linguagem que mais estudei na faculdade; uma linguagem só no front e no back reduz o custo de aprendizado com pouco tempo livre e é uma stack comum no mercado.
- **Alternativas consideradas:** Express puro (mais simples, menos estrutura) e Next.js com rotas de API (menos separação entre front e back). NestJS mostra arquitetura backend mais próxima do mercado: módulos, injeção de dependência, guards e validação.

## D2 — Monorepo simples
- **Decisão:** um repositório com `apps/web` e `apps/api`, sem Turborepo no início.
- **Por quê:** front e back evoluem juntos no portfólio; ferramenta de monorepo adicionaria complexidade antes de existir necessidade.

## D3 — Agenda por dia/turno/fila, não por horário fixo
- **Decisão:** agendamento tem data, turno e posição na fila, com capacidade aproximada por turno.
- **Por quê:** a descoberta da rotina mostrou que o psiquiatra atende sem tempo fixo por paciente. Modelar slots de 30 minutos seria modelar um problema que não existe e ignorar o que existe: fila, paciente pulado temporariamente, falta virando encaixe.

## D4 — Somente dados fictícios
- **Decisão:** nenhum dado real de paciente no código, seed, telas ou GitHub.
- **Por quê:** dados de saúde mental são especialmente sensíveis (LGPD). O projeto é estudo/portfólio, sem vínculo oficial; uso real dependeria de autorização da gestão e compatibilidade com sistemas do SUS.

## D5 — Anti-duplicidade e auditoria como regras centrais
- **Decisão:** impedir agendamento ativo repetido do mesmo paciente para o mesmo profissional no mesmo dia/turno e registrar quem criou/alterou cada registro.
- **Por quê:** são os dois retrabalhos concretos do caderno único compartilhado: duplicidade sem autor identificável.
