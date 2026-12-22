# Preparação para entrevista

Perguntas prováveis sobre o projeto e respostas curtas, para revisar e reescrever com minhas palavras a cada marco concluído.

## "Me conta sobre esse projeto."
É um sistema de agendamento e controle de atendimentos inspirado na rotina real de uma unidade CAPS, onde hoje tudo é feito em cadernos. Antes de codar, fiz uma descoberta do processo e descobri que a agenda não funciona por horários fixos, e sim por dia, turno e fila — isso moldou toda a modelagem. É meu projeto de portfólio para a transição de carreira, com dados fictícios.

## "Por que TypeScript, React e NestJS?"
TypeScript é a linguagem que mais estudei na faculdade e me permite usar a mesma linguagem no front e no back. React é o padrão de mercado para interfaces; NestJS traz estrutura de backend com módulos, injeção de dependência e guards de autorização, mais próximo do que empresas usam do que um Express solto.

## "Qual foi a regra de negócio mais interessante?"
A fila do dia: um paciente pode passar por vários profissionais no mesmo turno; se a vez dele chega numa fila enquanto está com outro profissional, a fila anda e a recepção decide a nova posição. Some a isso anti-duplicidade e auditoria, que atacam os erros concretos do caderno compartilhado.

## "Como você tratou privacidade?"
Só dados fictícios no código, no seed e na demonstração. O relatório de produção mensal, que no mundo real contém identificadores, é restrito ao perfil de coordenação e tem exportação auditada. Prontuário e conteúdo clínico ficaram fora do escopo de propósito.

## "O que você faria diferente / próximos passos?"
Lembretes automáticos para o retorno pendente, testes mais amplos das regras de fila e, se um dia houvesse uso real, adequação formal à LGPD e integração com os sistemas oficiais — hoje é um projeto de estudo.

## "Por que monorepo? E por que sem Turborepo/Nx?"
Front e back são do mesmo produto e evoluem juntos; um repositório só simplifica versionamento e portfólio. Comecei com npm workspaces, que já resolve dependências e scripts compartilhados. Turborepo ou Nx entram quando houver dor real — builds lentos, muitos pacotes —, não por antecipação.
