# Fase 5 — Acompanhamento

Este arquivo acompanha a execução da Fase 5 sem substituir seu planejamento
em `fase-05.md`.

## Organização no GitHub

- Issue-mãe: [#1 — Implementação funcionalidades principais do Bora Doguinho Etapa 5](https://github.com/rennansilva16/bora-doguinho/issues/1)
- Subissues: #2 a #14

| Ordem | Issue | Situação no GitHub | Estado no projeto |
| --- | --- | --- | --- |
| 5.1 | [#2 — Modelo DoguinhoRequest](https://github.com/rennansilva16/bora-doguinho/issues/2) | Fechada | Modelo e estados existem em `Models/DoguinhoRequest.swift`. |
| 5.2 | [#3 — Criar DoguinhoRequestService](https://github.com/rennansilva16/bora-doguinho/issues/3) | Fechada | Criação transacional, observação de pedido enviado e recebido, resposta transacional e expiração persistida. Regras publicadas, 10 testes do Emulator aprovados e compilação iOS aprovada. |
| 5.3 | [#4 — Implementar criação do pedido](https://github.com/rennansilva16/bora-doguinho/issues/4) | Fechada | Home cria o pedido pelo serviço após validar sessão, conexão e pet selecionado; mostra carregamento, bloqueia toques repetidos e só muda a interface após confirmação do Firestore. |
| 5.4 | [#5 — Implementar estado "levando"](https://github.com/rennansilva16/bora-doguinho/issues/5) | Fechada | Home observa o pedido enviado, mostra o pet persistido e deriva os estados levando, retorno e expiração do Firestore, inclusive ao reaparecer. |
| 5.5 | [#6 — Detectar pedidos recebidos](https://github.com/rennansilva16/bora-doguinho/issues/6) | Fechada | Home observa apenas o pedido pendente destinado ao usuário e identifica o pet persistido; a modal real permanece para a Issue #7. |
| 5.6 | [#7 — Conectar a modal ao pedido real](https://github.com/rennansilva16/bora-doguinho/issues/7) | Fechada | Modal exibe remetente e pet do pedido real, abre uma vez por ID e registra as três respostas pelo serviço com carregamento e erro. |
| 5.7 | [#8 — Implementar resposta "Sim!"](https://github.com/rennansilva16/bora-doguinho/issues/8) | Aberta | Implementada pela modal real: atualiza para `accepted` e grava `answeredAt`; aguarda teste manual. |
| 5.8 | [#9 — Implementar resposta "Daqui a 15 minutos"](https://github.com/rennansilva16/bora-doguinho/issues/9) | Aberta | Implementada pela modal real: atualiza para `delayed`, sem agendar novo pedido; aguarda teste manual. |
| 5.9 | [#10 — Implementar resposta "Agora não posso"](https://github.com/rennansilva16/bora-doguinho/issues/10) | Aberta | Implementada pela modal real: atualiza para `declined`; aguarda teste manual. |
| 5.10 | [#11 — Implementar expiração após 15 minutos](https://github.com/rennansilva16/bora-doguinho/issues/11) | Aberta | Serviço e Home verificam e persistem `expired` ao consultar, responder ou alcançar o prazo em primeiro plano; aguarda teste manual. |
| 5.11 | [#12 — Impedir pedidos duplicados](https://github.com/rennansilva16/bora-doguinho/issues/12) | Aberta | Transação, ponteiro `pendingDoguinhoRequestId`, regras `getAfter()` e bloqueio visual já implementados; aguarda teste manual. |
| 5.12 | [#13 — Implementar retorno do doguinho](https://github.com/rennansilva16/bora-doguinho/issues/13) | Aberta | Home mostra feedback distinto por quatro segundos e libera o pet em seguida; aguarda teste manual. |
| 5.13 | [#14 — Testar o fluxo completo](https://github.com/rennansilva16/bora-doguinho/issues/14) | Aberta | Pendente: executar os cenários entre duas contas/dispositivos e registrar evidências. |

## Próximo passo

Executar a Issue #14 com duas contas reais. A implementação das Issues #8 a
#13 está concluída, mas nenhuma delas deve ser fechada antes dos cenários de
aceite, adiamento, recusa, expiração, duplicidade, reabertura e concorrência.

## Decisão confirmada

O prazo oficial para expiração de uma solicitação pendente é de **15 minutos**.
As referências locais divergentes foram corrigidas nesta atualização. As issues
do GitHub que ainda mencionam 14 minutos devem ser atualizadas em uma ação
separada, caso o responsável autorize essa alteração externa.

## Validação automatizada de regras

O arquivo `scripts/test/firestore.rules.test.js` cobre leitura pelos dois
participantes e por terceiro, resposta autorizada e não autorizada, bloqueio
de segunda resposta, expiração antes/depois do prazo e a criação atômica que
depende de `getAfter()`. Ele usa exclusivamente o projeto fictício local
`demo-bora-doguinho`.

Em 3 de novembro de 2026, os 10 testes foram executados pelo responsável e
todos passaram. Isso inclui a transação que cria o pedido e atualiza
`pendingDoguinhoRequestId` com `getAfter()`.

## Conclusão local da Issue #3

Em 3 de novembro de 2026, `DoguinhoRequestService` passou a concentrar a
camada de acesso do fluxo: cria um pedido de modo atômico, observa o pedido
enviado pelo campo `pendingDoguinhoRequestId`, observa pedidos pendentes
recebidos, responde de forma transacional e registra a expiração quando um
pedido vencido é consultado. Os listeners não entregam um pedido pendente já
vencido para a interface: solicitam primeiro a atualização para `expired` no
Firestore.

O projeto compilou com sucesso para iOS Simulator após a implementação. A
validação manual entre duas contas continua pendente e será realizada quando a
Home e a modal estiverem conectadas nas próximas issues.
