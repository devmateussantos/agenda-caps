# Agenda CAPS

> Projeto de estudo e portfólio, sem vínculo oficial com nenhuma unidade de saúde ou com o SUS. Todos os dados usados no desenvolvimento e na demonstração são fictícios.

## O problema

Em muitas unidades de atenção psicossocial, o agendamento e o acompanhamento dos atendimentos ainda são feitos em cadernos, de forma manual. Na rotina que inspirou este projeto, isso gera problemas concretos:

- o mesmo paciente pode ser marcado duas vezes para o mesmo profissional, porque mais de uma pessoa escreve no mesmo caderno;
- não há como saber quem fez ou alterou um agendamento;
- letras ilegíveis e dados não coletados — como o telefone, necessário para avisar sobre cancelamentos — só aparecem quando já é tarde;
- a indicação de retorno fica registrada apenas no prontuário, e a marcação depende de o paciente lembrar de comparecer no dia mensal de marcações;
- fechar a produção mensal de cada profissional exige reler os cadernos e contar tudo à mão.

## O que a descoberta da rotina mostrou

Antes de escrever código, o processo real foi mapeado. Os achados que moldam o sistema:

- **A agenda não é de horários fixos.** O psiquiatra atende em um dia da semana, manhã e tarde, sem tempo fixo por atendimento. A agenda precisa ser por **dia, turno e posição na fila**, com capacidade aproximada.
- **Existe um dia mensal de marcações** para o mês seguinte — e ele pode mudar quando cai em feriado. A data precisa ser configurável, com o motivo da exceção registrado.
- **Um paciente pode passar por mais de um profissional no mesmo dia.** Se a vez dele chega em uma fila enquanto está com outro profissional, a fila anda; a recepção decide a nova posição conforme urgência e prioridades.
- **Falta vira encaixe.** Quem não comparece libera vaga para quem precisa de atendimento sem agendamento.
- **A entrada tem triagem.** Quem chega pela primeira vez traz encaminhamento de clínico geral; em urgência, conversa com o enfermeiro e pode entrar na fila do psiquiatra. A triagem tem desfechos claros: encaixe, aguardar o dia de marcações ou buscar a UBS do bairro.
- **Pacientes intensivos participam de oficinas diárias** (artesanato pela manhã, pedagógica à tarde), com presença registrada em caderno.
- **Todo mês, a coordenação envia a produção de cada profissional** à Secretaria Municipal de Saúde.

## A proposta

Uma aplicação web que substitui os cadernos por registros estruturados, com:

- agendamento por dia/turno com fila, **anti-duplicidade** e telefone obrigatório validado;
- fila do dia por profissional, com paciente "pulado temporariamente" e reordenação pela recepção;
- **auditoria** de quem criou ou alterou cada registro;
- encaminhamento e triagem com desfecho;
- **retorno pendente** administrativo, para a recepção enxergar quem deveria ter agendado;
- presença nas oficinas dos pacientes intensivos;
- relatório de produção mensal por profissional, restrito à coordenação;
- perfis de acesso: coordenação, recepção, profissional e técnica de enfermagem (marcação substituta).

Fora do escopo: prontuário, evolução clínica, diagnóstico, prescrição e integração com sistemas oficiais do SUS.

## Stack

TypeScript de ponta a ponta:

- **Frontend:** React + Vite
- **Backend:** NestJS
- **Banco de dados:** PostgreSQL + Prisma
- **Infraestrutura de desenvolvimento:** Docker Compose
- **CI:** GitHub Actions (lint, testes e build)

## Roadmap

- [ ] **Marco 0 — Fundação:** repositório, monorepo, Docker Compose e CI
- [ ] **Marco 1 — Banco, autenticação e cadastros:** schema, seed fictício, login com perfis, profissionais, escalas e pacientes
- [ ] **Marco 2 — Agenda e fila do dia:** agendamento com anti-duplicidade, fila, falta e encaixe, cancelamento por ausência do profissional
- [ ] **Marco 3 — Entrada, retornos e oficinas:** triagem, retorno pendente e presença nas oficinas
- [ ] **Marco 4 — Relatórios e apresentação:** produção mensal, auditoria, testes, deploy de demonstração e README final

## Estrutura do repositório

```text
apps/
  web/   Frontend React + Vite + TypeScript
  api/   Backend NestJS + TypeScript
docs/    Decisões técnicas, diário de aprendizado e preparação para entrevista
```

Monorepo simples com npm workspaces: um `package.json` na raiz coordena os dois apps, sem ferramenta extra de monorepo por enquanto.

## Como rodar

Pré-requisito: Node.js 20 ou superior.

```bash
npm install        # instala as dependências dos dois apps
npm run dev:api    # API NestJS em http://localhost:3000
npm run dev:web    # Frontend Vite em http://localhost:5173
npm run build      # build dos dois apps
npm run lint       # lint dos dois apps
npm test           # testes da API
```

O banco de dados (PostgreSQL via Docker Compose) chega na próxima etapa do Marco 0.

## Privacidade

Este é um projeto de aprendizado. Nenhum dado real de paciente entra no código, no seed ou nas demonstrações. Um eventual uso real em uma unidade dependeria de autorização da gestão, adequação à LGPD e compatibilidade com os sistemas oficiais do SUS.

## Autor

Mateus — estudante de Análise e Desenvolvimento de Sistemas, construindo este projeto para aprender com um problema real e montar portfólio para a transição de carreira em tecnologia.
