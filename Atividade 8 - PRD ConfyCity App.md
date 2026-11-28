# PRD — [PLANEJAR] Buscar rota — ConfyCity App

**Responsáveis:** Caio Sampaio, Isaque Falcão e Otávio Luiz  
**Data:** 28/11/2026  
**Status:** Rascunho para validação  
**Versão:** MVP operacional

## 1. Visão geral

Esta feature permite que passageiros planejem um deslocamento na Região Metropolitana de São Paulo, comparem rotas de metrô, trem e ônibus, consultem os detalhes de uma opção e acompanhem a viagem até a chegada. A busca também considera conexões a pé.

Ao contrário dos protótipos apresentados como referência visual, esta versão deve depender de dados operacionais reais. Os fornecedores e a cobertura efetiva dos dados ainda precisam ser validados; o produto não deve apresentar conteúdo simulado como se fosse atual.

## 2. Contexto e problema

Lotação, desconforto físico, imprevisibilidade e informações dispersas podem dificultar a escolha de um trajeto. Nas entrevistas qualitativas do projeto, Yara relata não conseguir embarcar em um trem lotado, e Camila afirma que aceitaria uma rota mais longa para viajar sentada e com ar-condicionado. Esses relatos ilustram experiências individuais e não são generalizáveis para todos os passageiros.

O One-Pager também aponta a necessidade de comparar alternativas além do menor tempo, mas registra como hipótese a disponibilidade, cobertura e confiabilidade de informações atuais de lotação e operação. A feature deve comunicar essas limitações e não inventar dados ausentes.

**Fontes do projeto:** [One-Pager](./Atividade%205%20-%20ConfyCity%20App%20OnePager.md), [PRD anterior](./Atividade%206%20-%20PRD%20ConfyCity%20App.md), [Metas de Usabilidade](./Atividade%205%20-%20Metas%20de%20Usabilidade%20ConfyCity.md), [Jornada — Valmir](./Atividade%204%20-%20Jornada%20do%20Usu%C3%A1rio%201%20Valmir%20Vasko.md) e [Jornada — Eduarda](./Atividade%204%20-%20Jornada%20do%20Usu%C3%A1rio%202%20Eduarda%20Rebelo.md).

## 3. Referências visuais

Os prints abaixo representam o fluxo e os elementos de interface a considerar. Os dados e valores exibidos neles são demonstrativos, não requisitos de precisão operacional.

- [Busca de rota](<./Print [PLANEJAR] Buscar rota.png>)
- [Comparação de rotas](<./Print Comparar rotas — ConfyCity (protótipo).png>)
- [Detalhes da opção B](<./Print Opção B Trem até a Luz Metrô — ConfyCity (protótipo).png>)
- [Chegada](<./Print Chegada — ConfyCity (protótipo).png>)

## 4. Público e proposta de valor

**Público-alvo:** pessoas que usam transporte público na Região Metropolitana de São Paulo e precisam escolher entre alternativas considerando duração, custo, baldeações e, quando houver informação confiável, lotação estimada.

**Proposta de valor:** tornar as alternativas e seus trade-offs compreensíveis antes e durante a viagem, sem declarar uma rota universalmente melhor nem prometer condições que os dados não confirmem.

## 5. Objetivos e métricas

### Objetivo principal

Permitir que a pessoa encontre rotas utilizáveis, entenda as diferenças entre elas e escolha uma opção com informação suficiente sobre duração, custo, baldeações, lotação disponível e ocorrências relevantes.

### Indicadores

Instrumentar e acompanhar:

- conclusão de buscas válidas;
- tempo entre solicitar a busca e apresentar resultados;
- visualização dos resultados, abertura de detalhes e seleção de rota;
- buscas sem resultado e respectivos motivos;
- erros de validação, falhas de integração e indisponibilidade de dados;
- conclusão ou interrupção da viagem acompanhada;
- compreensão dos indicadores e da atualidade das informações em testes com usuários.

Não há baseline ou metas numéricas validadas. Definir thresholds após um piloto, usando os indicadores acima. A taxa de concessão de permissão de localização não deve ser tratada isoladamente como métrica de sucesso.

## 6. Escopo

### Incluído

1. Busca de origem, destino e horário de partida no dia atual.
2. Autocomplete de locais por serviço externo, com origem e destino editáveis.
3. Sugestão da localização atual para preencher a origem, mediante permissão.
4. Busca multimodal de metrô, trem e ônibus, com conexões a pé, na Região Metropolitana de São Paulo.
5. Apresentação de todas as alternativas disponíveis para a consulta, com ordenação por menor duração, menor custo ou menor lotação estimada quando houver dado.
6. Comparação de duração, custo, baldeações e lotação estimada; mapa esquemático de apoio, sem promessa de navegação cartográfica.
7. Detalhes da rota selecionada, incluindo etapas, conexões, fonte e atualidade dos dados disponíveis.
8. Consideração de ocorrências atuais e identificáveis no resultado e na explicação do trajeto.
9. Início e acompanhamento da rota com localização em segundo plano durante a viagem ativa, mediante consentimento e permissão do sistema.
10. Detecção de possível chegada, com confirmação da pessoa antes de encerrar a viagem.
11. Alternativa manual quando a pessoa não conceder localização ou preferir não usar o acompanhamento automático.

### Fora de escopo

- Salvar ou consultar rotas salvas.
- Criar ou enviar alertas/notificações.
- Compra de bilhetes, pagamentos, reservas ou recarga.
- Garantia de lugar sentado, nível de lotação ou acessibilidade física.
- Navegação turn-by-turn ou garantia de posição cartográfica em tempo real.
- Modos particulares ou micromobilidade.
- Definição de um fornecedor específico antes da validação técnica, comercial, legal e de cobertura.

## 7. Fluxo principal

```mermaid
flowchart TD
  A[Abrir Planejar] --> B{Permissão para localização}
  B -->|Concedida| C[Preencher origem atual, editável]
  B -->|Negada| D[Informar origem pelo autocomplete]
  C --> E[Informar ou selecionar destino e horário]
  D --> E
  E --> F{Busca válida?}
  F -->|Não| G[Indicar campos ou locais inválidos]
  G --> E
  F -->|Sim| H[Consultar rotas e dados disponíveis]
  H --> I[Comparar e ordenar alternativas]
  I --> J[Consultar detalhes e selecionar rota]
  J --> K[Iniciar viagem e consentir com localização]
  K --> L[Acompanhar etapas ou usar progresso manual]
  L --> M{Possível chegada detectada}
  M -->|Sim| N[Solicitar confirmação]
  N --> O[Encerrar viagem após confirmação]
  M -->|Não| L
```

## 8. Requisitos funcionais

| ID | Requisito | Prioridade |
|---|---|---|
| RF-01 | Ao abrir Planejar, explicar a finalidade da localização e solicitar permissão para sugerir a origem atual. | P0 |
| RF-02 | Se a localização for concedida, preencher a origem com valor editável; não sobrescrever uma origem já informada. Se negada, manter a busca manual. | P0 |
| RF-03 | Permitir buscar e selecionar origem e destino por autocomplete externo. | P0 |
| RF-04 | Permitir informar horário de partida no dia atual; validar origem, destino e horário antes da busca. | P0 |
| RF-05 | Consultar rotas de metrô, trem e ônibus, incluindo conexões a pé, na área geográfica definida. | P0 |
| RF-06 | Exibir todas as alternativas retornadas e disponíveis para a consulta, sem limitar arbitrariamente a lista a três opções. | P0 |
| RF-07 | Permitir ordenar por menor duração, menor custo e menor lotação estimada. | P0 |
| RF-08 | Apresentar duração, custo, baldeações e lotação estimada, com rótulos textuais e sem depender apenas de cor. | P0 |
| RF-09 | Apresentar custo como estimativa quando aplicável; indicar indisponibilidade quando não houver dado confiável, sem ocultar a rota. | P0 |
| RF-10 | Exibir lotação somente quando houver dado confiável; se ausente ou sem atualidade verificável, indicar indisponibilidade e manter a rota na lista. | P0 |
| RF-11 | Considerar ocorrências apenas quando atuais e identificáveis; informar fonte e horário quando disponíveis. | P0 |
| RF-12 | Permitir abrir detalhes, revisar etapas/conexões e iniciar a rota selecionada. | P0 |
| RF-13 | Solicitar autorização apropriada para localização em segundo plano ao iniciar o acompanhamento; permitir pausar ou parar. | P0 |
| RF-14 | Acompanhar a rota ativa por localização em segundo plano somente enquanto autorizada; oferecer progresso manual quando a permissão for negada ou revogada. | P0 |
| RF-15 | Ao detectar proximidade do destino, sugerir chegada e pedir confirmação antes de encerrar a viagem; permitir corrigir uma detecção incorreta. | P0 |
| RF-16 | Exibir estados de carregamento, validação, local não encontrado, ausência de rota, serviço indisponível e dados desatualizados. | P0 |
| RF-17 | Apresentar fonte e horário dos dados operacionais sempre que forem disponibilizados pelo fornecedor. | P0 |

## 9. Histórias de usuário

- Como passageiro, quero informar origem e destino por autocomplete para encontrar rotas sem depender de grafias exatas.
- Como passageiro, quero comparar duração, custo, baldeações e lotação disponível para escolher segundo minhas prioridades.
- Como passageiro, quero entender a fonte e a atualidade dos dados para avaliar o que está confirmado e o que está indisponível.
- Como passageiro, quero iniciar uma rota e acompanhar suas etapas, com opção manual caso não conceda localização.
- Como passageiro, quero confirmar a chegada sugerida pelo app para evitar que um erro de localização encerre a viagem.

## 10. Critérios de aceite

1. **Permissão e origem:** Dado que a pessoa abre Planejar, quando concede localização, então a origem atual é sugerida em campo editável; quando nega, então consegue informar a origem manualmente.
2. **Autocomplete:** Dado que a pessoa digita um local, quando o serviço retorna correspondências, então pode selecionar uma origem ou destino; se não houver correspondência, recebe uma mensagem clara e pode editar a consulta.
3. **Validação:** Dado que origem, destino ou horário estão ausentes ou inválidos, quando a pessoa solicita a busca, então o sistema indica o campo a corrigir e não apresenta resultados como válidos.
4. **Busca multimodal:** Dada uma consulta válida, quando há alternativas disponíveis, então o sistema apresenta rotas de metrô, trem e ônibus com conexões a pé conforme a cobertura dos dados contratados.
5. **Sem resultados:** Dada uma consulta válida sem rotas disponíveis, quando a busca termina, então a interface informa que não encontrou alternativas e permite revisar origem, destino ou horário.
6. **Comparação:** Dado que há rotas, quando a pessoa compara opções, então consegue identificar duração, custo, baldeações e lotação, sem depender apenas de cor.
7. **Ordenação:** Dado que há mais de uma alternativa, quando a pessoa escolhe uma ordenação, então a lista é reorganizada pelo critério selecionado; valores ausentes não são apresentados como zero ou estimativas inventadas.
8. **Dados ausentes:** Dada uma rota sem dado confiável de custo ou lotação, quando ela é exibida, então o atributo aparece como indisponível e a rota continua acessível para comparação.
9. **Ocorrência:** Dada uma ocorrência operacional atual e identificável que afeta uma alternativa, quando os resultados são exibidos, então o possível impacto e a fonte/atualidade são informados; dados desatualizados não são apresentados como atuais.
10. **Detalhes:** Dada uma alternativa selecionada, quando a pessoa abre os detalhes, então encontra as etapas, conexões e informações disponíveis sobre a rota.
11. **Acompanhamento:** Dado que a pessoa inicia uma rota, quando autoriza localização em segundo plano, então o app acompanha somente a viagem ativa e disponibiliza controles para pausar ou parar.
12. **Fallback de localização:** Dado que a pessoa nega ou revoga a permissão, quando continua a jornada, então consegue usar o progresso manual sem perder a rota selecionada.
13. **Chegada:** Dada uma possível proximidade do destino, quando o app detecta chegada, então pede confirmação; a viagem não é encerrada automaticamente sem essa confirmação.
14. **Falha de serviço:** Dada uma indisponibilidade de provedor, quando a consulta ou o acompanhamento falha, então a interface explica o estado, evita dados com aparência de atuais e oferece uma ação de recuperação apropriada.

## 11. Regras de negócio e dados

- O horário informado é de partida e pertence ao dia atual; a interpretação deve considerar o fuso horário local da consulta.
- Resultados, duração, custo, lotação e ocorrências devem vir de fontes operacionais autorizadas. Não usar os valores fictícios dos prints.
- Não apresentar uma rota como universalmente melhor. A pessoa pode escolher entre duração, custo e lotação estimada quando disponível.
- Ausência de custo, lotação, ocorrência ou horário de atualização deve ser explícita; ausência não significa zero, baixa lotação ou ausência de ocorrências.
- Ordenação por lotação deve tratar valores indisponíveis separadamente, sem inferir uma classificação.
- A estimativa de tarifa deve informar que pode variar conforme regras tarifárias e integrações aplicáveis.
- Exibir fonte e horário de atualização quando a fonte fornecer esses metadados. Definir comportamento de dado stale conforme SLA e política do fornecedor antes do lançamento.
- A localização é usada para sugerir origem e, após início consentido da viagem, acompanhar a rota ativa. Não manter histórico preciso de coordenadas após o uso necessário.
- O acompanhamento deve encerrar quando a pessoa confirmar a chegada ou parar a viagem. Não manter rastreamento em segundo plano fora de uma rota ativa.
- A permissão de localização não pode ser requisito para consultar rotas ou usar o progresso manual.
- A feature não envia alertas ou notificações e não salva rotas.

## 12. Dados, integrações e dependências

### Integrações necessárias

1. **Autocomplete/geocodificação:** sugestões de locais e resolução de origem/destino.
2. **Planejamento multimodal:** rede, linhas, horários e combinações de metrô, trem, ônibus e trechos a pé.
3. **Tarifas:** valores ou regras suficientes para estimar custo total por pessoa quando disponíveis.
4. **Ocorrências e operação:** interrupções ou impactos atuais, com fonte e horário.
5. **Lotação:** feed confiável, se disponível; esse dado é opcional para a busca e deve ser identificado como indisponível quando não existir.
6. **Localização do dispositivo:** permissão de uso em primeiro plano para sugerir origem e permissão adequada de segundo plano durante viagem ativa.

### Dependência em aberto

Nenhum fornecedor foi definido. Antes da implementação, selecionar e validar provedores para autocomplete e roteamento, além das fontes disponíveis para tarifas, lotação e ocorrências. A avaliação deve cobrir:

- cobertura geográfica e dos modos de transporte;
- precisão, atualização, latência e disponibilidade;
- licenças de uso, atribuição obrigatória e condições comerciais;
- disponibilidade de metadados de fonte/atualização;
- tratamento de dados de origem, destino e localização;
- comportamento em falhas, limites de uso e estratégia de continuidade.

Não assumir que um único fornecedor cobre todos esses dados. A seleção de fornecedores e a confirmação de cobertura são bloqueadores para estimar custo, prazo e compromissos de desempenho.

## 13. Requisitos não funcionais

- **Privacidade:** explicar a finalidade da localização antes de solicitar permissão; pedir autorização adequada para uso em segundo plano; permitir revogação/pausa; minimizar dados enviados; não reter histórico preciso de coordenadas.
- **Transparência:** distinguir dado atual, estimado, desatualizado e indisponível. Nunca apresentar dados de protótipo como dados operacionais.
- **Acessibilidade:** interface responsiva, estrutura semântica, foco visível, operação por teclado quando possível, textos legíveis e contraste adequado. Não depender apenas de cor para lotação ou ocorrências.
- **Resiliência:** falhas de uma fonte de lotação ou ocorrência não devem derrubar toda a busca, desde que ainda seja possível apresentar rotas válidas e indicar dados faltantes.
- **Desempenho:** estabelecer metas de latência após validar as APIs, limites e baseline; informar carregamento e falhas em vez de apresentar resultado parcial como completo.
- **Localização:** respeitar permissões e restrições do sistema operacional, limitar rastreamento a uma rota ativa e oferecer controle explícito durante o acompanhamento.

## 14. Riscos e pendências

### Riscos

- Pode não existir cobertura autorizada e atual de lotação para todos os modos e trechos.
- A cobertura multimodal, tarifas, horários e ocorrências pode variar entre fornecedores.
- Dados atrasados ou imprecisos podem induzir decisões inadequadas se a interface não expuser sua atualidade.
- Permissão de localização em segundo plano pode ser negada, revogada ou limitada pelo sistema operacional; o fluxo manual precisa permanecer utilizável.
- A disponibilidade de múltiplas fontes pode criar divergência entre tempos, tarifas e estados de operação.

### Pendências antes do lançamento

- Selecionar e contratar/autorizar fornecedores, validar cobertura e termos de uso.
- Definir critérios de atualidade (“staleness”) por tipo de dado e o comportamento para cada fonte.
- Validar com passageiros se entendem as comparações e os limites das estimativas.
- Testar consumo de bateria, detecção de etapa/chegada, precisão e fallback do acompanhamento em segundo plano.
- Definir metas quantitativas após baseline e piloto.
- Validar requisitos de privacidade, consentimento e retenção com as áreas responsáveis antes de coletar localização.

## 15. Decisões confirmadas

- O PRD descreve um **MVP operacional com dados reais**, não um protótipo simulado.
- A área inicial é a Região Metropolitana de São Paulo; os modos são metrô, trem e ônibus, com conexões a pé.
- A busca usa autocomplete externo e horário de partida no dia atual.
- Todas as opções disponíveis devem ser apresentadas e comparáveis por duração, custo, baldeações e lotação quando disponível.
- Lotação ausente não bloqueia a busca; tarifas podem ser estimadas ou explicitamente indisponíveis; ocorrências só são consideradas quando atuais e identificáveis.
- Localização pode preencher a origem, permanecendo editável. O acompanhamento em segundo plano ocorre somente durante uma rota ativa, com consentimento, controle e fallback manual.
- A chegada é sugerida por proximidade e depende de confirmação da pessoa.
- Salvar rota e criar alertas estão fora desta feature.
- A escolha dos fornecedores e as metas numéricas dependem de validação posterior.
