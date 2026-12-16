# Parte 3 de 11 — NOTFEED-RFC-001 (Parte B): Plano de Controle Plugável (L2), Módulo Nostr, Orquestrador e Descoberta Dinâmica

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `03-rfc-001-b-plano-de-controle-e-descoberta.md`
> - **Identificador Normativo:** NOTFEED-RFC-001 (Parte B)
> - **Camada Coberta:** Camada 2 (L2) — Descoberta e Plano de Controle
> - **Status:** Normativo
> - **Escopo:** Plano de controle plugável em duas pistas complementares (**Nostr + WebRTC *ctrl-sync*** como Rede Rápida e **IPNS sobre Amino DHT global + LAN/mDNS** como Rede Lenta Determinística), topologias de canais declaradas em `channels`, acoplamento com o disjuntor de 10 minutos, Delegated Routing HTTP v1, *reprovide* colaborativo de raízes IPNS frias, Módulo Nostr (M2) e Orquestrador Interno de Manutenção (M3) no Nó Unificado, descoberta dinâmica em três camadas e blindagem contra *Eclipse* e vazamento de IP.

## 1. Escopo e Contrato de Fronteira da Camada 2

A **Camada 2 (L2)** é responsável exclusivamente por localizar, resolver e propagar artefatos de controle assinados — documentos de autoridade (`notfeed-auth/3`) e ponteiros operacionais `(epoch, seq_counter, PageRootCID)` — além de descobrir a infraestrutura comunitária disponível para a Camada 1.

- **Produtora não confiável de candidatos:** nenhum relay Nostr, nó Kademlia, servidor de roteamento delegado, diretório comunitário ou par WebRTC detém autoridade sobre o estado de uma página. Todo artefato obtido em L2 **DEVE** ser entregue à Camada 3 (Motor Zero-Trust) como candidato não confiável para validação criptográfica e ordenação.
- **Independência de disponibilidade (Transporte `1-de-K`):** embora documentos `notfeed-auth/3` sejam co-assinados localmente em quórum criptográfico offline `2 ≤ M < N ≤ 5` (piso mínimo `2-de-3`), a propagação na Camada 2 é estritamente assíncrona e independente. Basta **um único canal ativo** (IPNS, Nostr, WebRTC *ctrl-sync* ou `.car` Perfil B) para que o leitor valide todas as `≥ M` assinaturas localmente — inclusive assinaturas de Chaves Reserva offline que não possuem canal de rede.
- **Canais plugáveis desacoplados de L3:** a identidade e o quórum da Camada 3 não dependem de nenhum protocolo específico de L2. Cada página declara no bloco `channels` / `op_bindings` de `notfeed-auth/3` em quais redes opera na `epoch` vigente (IPNS + Nostr, Somente IPNS, Somente Nostr, URL estática `.car` Perfil B ou canais futuros).
- **Interface bidirecional com a Camada 3:** L2 alimenta L3 com candidatos descobertos e acata da Camada 3 duas diretivas operacionais: (a) **comandos de pausa *push* da pista rápida e reconciliação** (IPNS ou *pull* em conjuntos disjuntos de relays, conforme topologia) quando o disjuntor de 10 minutos dispara, e (b) **limites de cadência e congelamento** (disciplina de 10 minutos na redistribuição e bloqueio operacional de 24 horas).
- **Substituibilidade total:** a Rede Lenta Determinística adota a Amino DHT global somada a LAN/mDNS para alcance imediato e resistência a *Eclipse*, mantendo a fronteira L2 ↔ L3 preparada para acoplar novos protocolos de descoberta ou uma DHT comunitária paralela futura sem alterar L3, L4 ou L5.

## 2. Plano de Controle em Duas Pistas Complementares e Topologias de Canais

Na topologia padrão (**IPNS + Nostr**), a Camada 2 rejeita a visão hierárquica de "protocolo principal" versus "reserva passiva". **Nostr** e **IPNS** desempenham papéis estruturais distintos e complementares de mesmo nível arquitetural: um otimiza a velocidade de entrega; o outro garante previsibilidade e convergência determinística. Ao mesmo tempo, o desacoplamento de L3 permite que uma página opere com apenas uma das pistas (com múltiplas raízes independentes e infraestrutura disjunta) ou com múltiplos canais.

| Dimensão | Rede Rápida (*Fast Lane*) | Rede Lenta Determinística (*Canonical Lane*) |
| :--- | :--- | :--- |
| **Protocolos Ativos** | **Nostr** (`kind: 30078`) + **WebRTC *ctrl-sync*** | **IPNS** sobre **Amino DHT Global** (`/ipfs/kad/1.0.0`) + **LAN DHT** (`/ipfs/lan/kad/1.0.0`) / **mDNS** |
| **Objetivo Primário** | Entregar com latência mínima o ponteiro `PageRootCID` e dicas para busca imediata de blocos na Camada 1. | Fornecer âncora previsível e determinística da ponta canônica vigente da página e da sua autoridade. |
| **Critério Nativo da Rede** | Relays padrão substituem eventos endereçáveis comparando `created_at` (suscetível a dessincronia e rajadas). | Nós Kademlia ordenam registros nativamente pelo inteiro `Sequence` (`seq_counter` ou `epoch`), sem depender de relays ou relógios de terceiros. |
| **Comportamento sob Estresse** | Sujeita a relays heterogêneos atrasados, acúmulo de versões antigas e disparos em lote (*Batch Replay*). | Maior latência de propagação, porém imune a acúmulo arbitrário de relays e ideal como árbitro de reconciliação. |
| **Interação no Cliente** | Escuta ativa em operação normal; submetida ao **disjuntor de 10 minutos** ao apresentar rajadas. | Consultada de forma determinística na reconciliação acionada pelo disjuntor, em falhas de relays ou em checagens periódicas. |

### Topologias de Canais Suportadas na Camada 2

Os canais declarados em `channels` no `notfeed-auth/3` definem como clientes e nós comunitários acompanham a página (sempre sob quórum `2 ≤ M < N ≤ 5` na Camada 3, conforme [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md)):

- **IPNS + Nostr *(Padrão Oficial)*:** combina ambas as pistas (Amino DHT global/LAN + Relays Nostr + WebRTC *ctrl-sync*) com diversidade nativa de protocolo e infraestrutura.
- **Somente IPNS *(2+ Raízes em Uso IPNS + Reserva)*:** utiliza duas ou mais vizinhanças XOR independentes na Amino DHT + provedores distintos de Delegated Routing/*reprovide* + `.car` HTTP ou DHT paralela futura.
- **Somente Nostr *(2+ Raízes em Uso Nostr + Reserva)*:** utiliza duas ou mais contas raiz publicadas em **conjuntos disjuntos de relays** (ex.: Relays Comunitários A + Relays Públicos B), opcionalmente acompanhadas de URL estática `.car` Perfil B.
- **Multi-Canal *(3+ Redes / Coletivo / Institucional)*:** combina duas ou mais redes de descoberta independentes (ex.: IPNS + Nostr + canais futuros).

## 3. Operação da Rede Rápida (*Fast Lane*: Nostr + WebRTC *ctrl-sync*)

A Rede Rápida acelera a percepção de atualizações legítimas em segundos e oferece propagação lateral direta entre leitores.

### 3.1 Relays Nostr (`kind: 30078`)

- **Separação entre autoridade e operação:** documentos `notfeed-auth/3` circulam como eventos endereçáveis `kind: 30078` sob a(s) Chave(s) em Uso ancoradas em Nostr declaradas em `channels` (carregando o payload canônico e todas as `≥ M` assinaturas do quórum, incluindo eventuais Chaves em Uso de outros canais e Chaves Reserva offline), enquanto atualizações ordinárias da página circulam sob a chave operacional quente (`op_key`) vinculada àquele canal em `op_bindings`, contendo o inteiro `seq_counter` e o `PageRootCID`.
- **Piso monotônico de `created_at` no publicador:** como relays Nostr convencionais substituem eventos endereçáveis avaliando exclusivamente o campo `created_at`, o aplicativo publicador (e o Módulo M5 do Nó Unificado) **DEVE** consultar os relays ativos (quando online) antes de assinar uma publicação e definir `created_at` como o maior valor entre o relógio local atual e o maior `created_at` já observado para aquela página acrescido de um segundo. Essa regra impede que um dispositivo com relógio atrasado tenha sua nova versão silenciosamente descartada pelos relays.
- **Desacoplamento na leitura:** clientes leitores **NÃO DEVEM** utilizar `created_at` para eleger a versão vencedora. A decisão pertence exclusivamente à Camada 3 pela tupla `(epoch, seq_counter, PageRootCID)`.

### 3.2 Propagação Lateral via WebRTC *ctrl-sync*

- Leitores conectados simultaneamente em torno de uma mesma página na malha P2P **PODEM** trocar diretamente entre si certificados `notfeed-auth/3` e ponteiros assinados vigentes por meio de um canal leve de sincronização de controle (*ctrl-sync*).
- Esse canal atua como via ortogonal de alta resistência a censura: permite que uma rotação de época, recuperação atômica ou atualização chegue a leitores mesmo diante de bloqueio simultâneo de relays Nostr e degradação localizada da DHT.

### 3.3 Acoplamento com o Disjuntor de 10 Minutos por Topologia (Visão de L2)

- **Operação normal:** sob cadência legítima (no máximo uma atualização a cada 10 minutos), a Rede Rápida entrega a nova versão diretamente ao funil da Camada 3.
- **Disparo do disjuntor em páginas IPNS + Nostr:** ao receber uma **segunda versão válida distinta do mesmo `genesis_id` em menos de 10 minutos** pela Rede Rápida, a Camada 2 **DEVE** suspender imediatamente entregas *push* da Rede Rápida por 10 minutos para aquele `genesis_id` e executar uma **consulta direta à Rede Lenta Determinística (IPNS)** para reconciliar a ponta mais recente (sem *rollback*).
- **Disparo do disjuntor em páginas Somente Nostr:** ao receber a segunda versão distinta em menos de 10 minutos via *push*, a Camada 2 **DEVE** pausar entregas *push* por 10 minutos e reconciliar a ponta por consulta *pull* + *coalescing* cruzando os conjuntos disjuntos de relays declarados (e eventual URL estática `.car` Perfil B presente em `channels`).
- **Comportamento em páginas Somente IPNS:** o disjuntor da Rede Rápida permanece inativo (a pista opera integralmente sob ordenação determinística `Sequence`); a Camada 2 cruza as raízes IPNS em uso para detectar *Eclipse* em uma única vizinhança XOR.
- **Exceção de governança:** eventos `notfeed-auth/3` válidos sob quórum `2 ≤ M < N ≤ 5` (dentro do orçamento de governança de 2 rotações em 7 dias definido na [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)) **DEVEM** furar imediatamente a pausa de 10 minutos do disjuntor.

## 4. Operação da Rede Lenta Determinística (*Canonical Lane*: IPNS)

A Rede Lenta Determinística assegura convergência previsível, independência de operadores de relays e sobrevivência de longo prazo das identidades.

### 4.1 Topologia Dual: Amino DHT Global + LAN DHT / mDNS

- **Escopo WAN (Internet Global):** registros IPNS operam sobre a **Amino DHT pública (`/ipfs/kad/1.0.0`)**. Essa escolha elimina o problema de *Cold Start* em redes jovens, herda dezenas de milhares de nós globais contra ataques *Eclipse*/Sybil desde o primeiro usuário e camufla o tráfego de controle dentro da rede IPFS global.
- **Escopo LAN (Redes Locais sem Internet):** dispositivos na mesma rede local operam em paralelo com **LAN DHT (`/ipfs/lan/kad/1.0.0`)** e descoberta **mDNS**, mantendo a resolução determinística de páginas mesmo em ambientes desconectados da internet pública.
- **Ordenação nativa por inteiro:** registros de autoridade sob Chave(s) em Uso ancoradas em IPNS utilizam o inteiro **`epoch`** como campo `Sequence` do IPNS; registros operacionais sob a `op_key` IPNS vinculada em `op_bindings` utilizam o inteiro **`seq_counter`** como campo `Sequence`. No fluxo crescente normal, a própria DHT converge sem depender de relógios; o campo de validade temporal atua apenas como desempate transitório em caso raro de empate offline simultâneo, superado assim que `seq_counter + 1` é publicado.
- **Assimetria temporal e proteção anti-rollback:** como o IPNS propaga mais lentamente que relays Nostr, uma consulta acionada pelo disjuntor de 10 minutos pode retornar temporariamente um `seq_counter` inferior ao já validado localmente. A Camada 2 apenas entrega o candidato à Camada 3, cuja regra estrita de monotonicidade impede qualquer *rollback*, mantém a versão superior local e agenda nova conferência determinística ao fim da janela de 10 minutos.

### 4.2 Clientes Leves e Delegated Routing HTTP v1

Operar como nó servidor completo na Amino DHT consome banda e CPU incompatíveis com navegadores, celulares e servidores comunitários enxutos. Por isso, a arquitetura distingue os modos de participação na Rede Lenta:

- **Clientes Web/PWA e Mobile:** **NÃO DEVEM** operar como servidores Kademlia na Amino DHT. Eles **DEVEM** resolver registros IPNS por meio de **Delegated Routing HTTP v1** encaminhado aos nós comunitários descobertos nos diretórios ativos (ou a endpoints delegados públicos compatíveis em cenário de emergência).
- **Clientes Desktop e Nós Comunitários Unificados:** **PODEM** atuar em modo cliente da Amino DHT (padrão recomendado) ou via roteamento delegado, reservando o modo servidor Kademlia completo apenas a operadores voluntários com banda dedicada.
- **Benefício de privacidade:** utilizar Delegated Routing por meio de servidores comunitários confiáveis da escolha do usuário — aliado ao uso da Rede Rápida no cotidiano — reduz a exposição direta do endereço IP do leitor a *crawlers* públicos da Amino DHT.

### 4.3 Sobrevivência de Raízes IPNS Frias: Validade Longa e *Reprovide* Colaborativo

Chaves em Uso ancoradas em IPNS permanecem frias em custódia offline, enquanto a Amino DHT pública expurga registros inativos de sua memória volátil em aproximadamente **24 a 48 horas**. Para conciliar ambos os requisitos sem jamais exigir acesso periódico às chaves frias:

1. **Validade estendida na emissão:** todo registro IPNS assinado por uma chave raiz IPNS em uso **DEVE** ser emitido com prazo de validade longo (referência normativa de **10 anos**).
2. ***Reprovide* colaborativo sem chave privada:** clientes Desktop em modo colaborativo consentido e Nós Comunitários Unificados `Node.js + (Helia + Nostr)` **DEVEM** re-anunciar periodicamente na Amino DHT os **bytes já assinados** dos registros IPNS vigentes (raízes IPNS em uso e chaves operacionais IPNS ativas) das páginas que sustentam. Como o *reprovide* apenas republica o envelope criptográfico intacto, **não exige acesso à chave privada**.
3. **Obsolescência exclusivamente por `epoch`:** a invalidação de um registro raiz IPNS antigo fundamenta-se exclusivamente na chegada de um documento `notfeed-auth/3` válido sob quórum `2 ≤ M < N ≤ 5` com número `epoch` superior — nunca na expiração do prazo de validade do registro anterior.

## 5. Operação do Nó Comunitário Unificado em L2: Módulo Nostr (M2) e Orquestrador Interno (M3)

No **Nó Comunitário Unificado `Node.js + (Helia + Nostr)`**, os módulos de controle atuam de forma transparente segundo os canais declarados em `channels` no `notfeed-auth/3` da página: mantêm *reprovide* para páginas Somente IPNS, relay e sincronização para páginas Somente Nostr ou ambos em paralelo para páginas IPNS + Nostr — sempre mediados exclusivamente pelo Motor Zero-Trust (L3).

### 5.1 Módulo Nostr Integrado (M2 — Relay Próprio + Sincronizador Externo)

- **Relay Nostr dedicado às páginas sustentadas:** o Módulo Nostr **PODE** expor um endpoint de relay Nostr mantendo persistentes e acessíveis os eventos `kind: 30078` (documentos `notfeed-auth/3` sob chaves raiz em uso e ponteiros operacionais sob `op_key` em `op_bindings`) correspondentes às páginas admitidas pela política do nó.
- **Sincronização ativa com relays externos:** o Módulo Nostr **DEVERIA** propagar periodicamente os eventos assinados mais recentes para o conjunto de relays comunitários ativos descobertos nos diretórios, evitando que políticas curtas de retenção de relays públicos façam desaparecer contas de baixa cadência de atualização.
- **Aplicação do anti-spam na ingestão do relay:** o relay embarcado no nó **DEVE** submeter eventos recebidos para o ecossistema notfeed às mesmas regras de deduplicação, *coalescing* (2–3s), janela deslizante de **10 versões inéditas em 6 horas → bloqueio operacional de 24 horas** e orçamento de **`AUTHORITY_BYPASS` (2 rotações em 7 dias)**.

### 5.2 Orquestrador Interno de Manutenção (M3 — Rotinas Periódicas Mediadas por L3)

O Orquestrador Interno executa um ciclo contínuo de saúde sobre todos os `genesis_id` ativos sob sua guarda (excluindo páginas em *tombstone* ou na *denylist* de `purge`):

1. **Manutenção na Rede Lenta Determinística (IPNS / Amino DHT):** para páginas com canais IPNS em `channels`, re-anuncia periodicamente os bytes já assinados das raízes IPNS em uso (validade estendida de 10 anos) e das `op_key` IPNS ativas antes da expiração do cache de 24–48 horas na Amino DHT, sem acesso a chaves privadas. Em substituições atômicas de raiz (`migration_chain`), encerra imediatamente o *reprovide* do canal expulso e passa a acompanhar o novo canal.
2. **Manutenção na Rede Rápida (Contas Nostr):** para páginas com canais Nostr em `channels`, verifica periodicamente a presença dos documentos `notfeed-auth/3` e ponteiros vigentes nos relays externos configurados, reenviando os envelopes já assinados quando algum relay os tiver expurgado.
3. **Cura cruzada interna desacoplada:** quando uma das pistas recebe um artefato válido com tupla `(epoch, seq_counter, PageRootCID)` superior à retida na outra pista, o Orquestrador submete o candidato ao Motor Zero-Trust (L3) e, somente após o `COMMIT`, agenda a atualização da pista atrasada e do Módulo de Espelhamento Externo (M4).
4. **Travamento de cadência e congelamento:** toda ação de cura cruzada, *rebroadcast* ou espelhamento externo disparada pelo Orquestrador **DEVE** obedecer estritamente à cadência máxima de **1 operação a cada 10 minutos por `genesis_id`** e **DEVE** ser imediatamente congelada enquanto vigorar bloqueio operacional de 24 horas (com exceção imediata apenas para `notfeed-auth/3` dentro do orçamento de 2 rotações em 7 dias).
5. **Reconciliação de integridade de disco:** audita periodicamente se todos os blocos com *refcount* ativo no GC permanecem íntegros no armazenamento local e se nenhum bloco órfão ou de `prev_cid` foi retido indevidamente.

## 6. Cura Cruzada e Disciplina de Redistribuição

Sempre que um canal entrega uma versão válida superior à retida por outro canal — por exemplo, quando o IPNS, um pacote `.car` Perfil B importado via Bluetooth ou o WebRTC *ctrl-sync* apresenta uma versão mais nova do que a armazenada em relays Nostr atrasados — clientes em modo emissor consentido e Nós Comunitários Unificados **DEVERIAM** executar **cura cruzada**, retransmitindo os artefatos assinados vigentes para alinhar os canais ativos.

Toda retransmissão e cura cruzada na Camada 2 subordina-se estritamente a duas travas:

- **Cadência de 10 minutos na redistribuição:** clientes emissores e nós comunitários **DEVEM** limitar a redistribuição e o *rebroadcast* de ponteiros a no máximo **uma versão a cada 10 minutos por `genesis_id`**, garantindo que a malha comunitária nunca amplifique rajadas.
- **Respeito ao congelamento operacional de 24 horas:** enquanto um `genesis_id` estiver sob bloqueio anti-spam de 24 horas na Camada 3, a Camada 2 **DEVE** suspender qualquer *rebroadcast* operacional de novas versões daquela época, liberando passagem imediata apenas para eventos `notfeed-auth/3` válidos dentro do orçamento de governança.

## 7. Descoberta Dinâmica de Infraestrutura em 3 Camadas

Para eliminar listas estáticas engessadas no binário dos aplicativos sem criar pontos centrais de censura ou sequestro, a descoberta de Nós Comunitários Unificados `Node.js + (Helia + Nostr)`, relays Nostr e espelhos Blossom opera em três camadas hierárquicas.

| Camada de Descoberta | Fonte | Escopo de Uso | Mecanismo de Atualização |
| :--- | :--- | :--- | :--- |
| **1. Diretórios Comunitários Automatizados** | Múltiplas contas Nostr e endereços IPNS independentes publicando listas assinadas de infraestrutura. | **Global do cliente** (alimenta o pool comunitário ativo). | Sincronização periódica automática em segundo plano + sondagem local de saúde e latência. |
| **2. Indicações do Criador (`infra_hints`)** | Bloco opcional declarado no `manifest.json` da página. | **Isolado àquela página específica** e restrito a **fallback secundário**. | Herdado automaticamente ao abrir a página ou importar um pacote `.car` offline. |
| **3. Bootstrap Mínimo e Admissão** | Semente enxuta embutida apenas para o primeiro arranque + metadados de política dos nós. | **Inicialização virgem** do aplicativo. | Substituído progressivamente pela Camada 1 após a primeira sincronização. |

### 7.1 Multi-Curadoria e Sondagem Local nos Diretórios Comunitários

- **Proibição de diretório único obrigatório:** aplicativos **NÃO DEVEM** depender de um único endereço IPNS ou conta Nostr oficial como fonte exclusiva de infraestrutura. O usuário **DEVE** poder adicionar, remover ou priorizar diretórios comunitários independentes.
- **Verificação ativa local:** o cliente não confia cegamente na disponibilidade declarada em um diretório; ele sonda periodicamente latência, disponibilidade HTTP/WSS e compatibilidade dos nós listados antes de promovê-los ao seu pool ativo.

### 7.2 Perfis de Admissão de *Pinning* e Capacidades Modulares Anunciadas

Para impedir que servidores voluntários listados nos diretórios sofram spam de armazenamento ao se tornarem visíveis na rede, cada Nó Comunitário Unificado `Node.js + (Helia + Nostr)` declara explicitamente no diretório o seu **perfil operacional de admissão de *pinning***:

- **Público com cota e prioridade de Nível 1:** aceita *pinning* comunitário sujeito a cotas de espaço, janela anti-spam (`10 versões em 6h → bloqueio de 24h`) e retenção prioritária do Nível 1 em caso de pressão de disco.
- **Comunitário por *Web of Trust*:** fixa automaticamente apenas páginas vinculadas a identidades seguidas pelo operador ou por sua rede de confiança no Nostr.
- **Privado / *Allowlist*:** serve apenas um conjunto fechado de `genesis_id` autorizados pelo operador, podendo ainda oferecer leitura pública em cache.
- **Somente Relay / Bootstrap / Delegated Routing:** apoia conectividade (Circuit Relay v2 limitado e Delegated Routing HTTP v1) sem oferecer serviço aberto de *pinning* persistente.

Além do perfil de admissão, os metadados consultivos publicados nos Diretórios Comunitários declaram explicitamente quais serviços modulares o Nó Unificado oferece ao público:

- **Serviços Helia (L1/L2):** entrega HTTP *path-based* (`?tier=1`, `.car`, `theme/`, *raw*), Circuit Relay v2 limitado e Delegated Routing HTTP v1;
- **Serviços Nostr (L2):** endereço do Relay Nostr embarcado e política de aceitação de eventos notfeed;
- **Espelhos Públicos (L1):** URLs públicas de espelhos HTTP estáticos ou Blossom mantidos pelo operador (quando oferecidos para consulta aberta).

## 8. Guardrails de Segurança, Privacidade e Anti-*Eclipse* na Camada 2

### 8.1 Caráter Consultivo e Privacidade Passiva de `infra_hints`

1. **Zero autoridade criptográfica:** diretórios comunitários e `infra_hints` apenas sugerem *onde procurar dados*. O comprometimento total de um diretório não permite forjar, adulterar nem impor *rollback* em nenhuma página validada pela Camada 3.
2. **Acionamento estritamente em fallback secundário:** os relays e nós listados em `infra_hints` de uma página **NÃO DEVEM** ser consultados na abertura normal caso a malha comunitária e os diretórios padrão já tenham entregado o ponteiro e os blocos. Essa restrição impede que um autor malicioso colete o endereço IP real de cada leitor através de servidores sob seu controle.
3. **Isolamento de escopo:** entradas de `infra_hints` **NÃO DEVEM** ser promovidas automaticamente ao pool global de relays ou nós comunitários do usuário sem consentimento explícito, impedindo rastreamento cruzado do grafo completo de leitura do cliente.
4. **Limites rígidos anti-SSRF e anti-DDoS:** clientes **DEVEM** aceitar no máximo **3 relays Nostr** e **3 nós comunitários** por `manifest.json`, descartando obrigatoriamente qualquer endereço apontando para redes locais, *loopback*, endereços privados ou faixas reservadas.

### 8.2 Mitigação de *Eclipse Attack* e Extensibilidade Futura

Embora operar o IPNS na Amino DHT global eleve drasticamente o custo de ataques *Eclipse* em comparação a uma DHT isolada pequena, a Camada 2 combina defesas complementares para blindar a resolução contra censura direcionada ou isolamento regional:

- **Escala global da Amino DHT:** exige que o censor controle dezenas de nós próximos em uma tabela Kademlia de dezenas de milhares de participantes globais.
- **Consultas por caminhos disjuntos e cruzamento de raízes:** implementações que consultam a DHT diretamente **DEVERIAM** empregar buscas por rotas independentes; em páginas Somente IPNS, o cliente cruza múltiplas vizinhanças XOR das raízes em uso; em páginas Somente Nostr, cruza conjuntos disjuntos de relays.
- **Cruzamento oportunista via diretórios e WebRTC *ctrl-sync*:** clientes cruzam respostas da DHT com consultas HTTP aos nós comunitários dos diretórios ativos e com trocas laterais entre leitores da página.
- **Penalidade por divergência de frescor:** quando um grupo de pares da DHT ou relays devolve ausência (404) ou versões antigas contraditas por um candidato criptograficamente válido e mais recente obtido em outro canal, a Camada 3 registra penalidade de *peer scoring* contra esses intermediários.
- **Caminho limpo para evolução futura:** caso a Amino DHT degrade ou passe a filtrar registros do ecossistema, uma DHT comunitária paralela dedicada (como `/notfeed/kad/1.0.0`) ou novos protocolos de descoberta **PODEM** ser adicionados em L2 por meio de `channels` sem exigir qualquer alteração em `genesis_id`, no quórum `2 ≤ M < N ≤ 5`, em `seq_counter` ou no formato das páginas.

## 9. Checklist de Conformidade da Camada 2 (Parte 3)

1. Canais de descoberta (Nostr + WebRTC *ctrl-sync* como Rede Rápida e IPNS sobre Amino DHT global + LAN/mDNS como Rede Lenta Determinística) operam sob transporte assíncrono `1-de-K` e de forma plugável conforme `channels` em `notfeed-auth/3` (IPNS + Nostr, Somente IPNS, Somente Nostr ou multi-canal).
2. O publicador aplica o piso monotônico de `created_at` nos relays Nostr; o leitor ignora `created_at` na eleição da versão vencedora.
3. Ao comando do disjuntor de 10 minutos, L2 pausa entregas *push* da pista rápida por 10 minutos e reconcilia a ponta conforme a topologia (IPNS em páginas duplas; *pull* + *coalescing* em conjuntos disjuntos de relays e URL `.car` Perfil B em páginas Somente Nostr; cruzamento de vizinhanças XOR em páginas Somente IPNS), sem causar *rollback*.
4. Clientes Web/PWA e Mobile consultam a Amino DHT via Delegated Routing HTTP v1, sem rodar servidores Kademlia completos.
5. Registros IPNS de chaves raiz em uso são emitidos com validade longa (referência de 10 anos) e mantidos vivos na Amino DHT por *reprovide* colaborativo sem chave privada conduzido por Desktops consentidos e Nós Comunitários Unificados.
6. No Nó Comunitário Unificado, o Módulo Nostr (M2) e o Orquestrador Interno de Manutenção (M3) operam estritamente mediados pelo Motor Zero-Trust (L3), aplicando cadência máxima de **1 operação a cada 10 minutos por `genesis_id`** e congelamento sob bloqueio de 24 horas (liberando passagem apenas a `notfeed-auth/3` dentro de 2/7d).
7. A descoberta dinâmica suporta múltiplos diretórios comunitários com sondagem local, declara perfis de admissão de *pinning* e capacidades modulares dos nós (Helia, Nostr e espelhos) e restringe `infra_hints` a fallback secundário passivo, isolado por página, limitado a 3 relays e 3 nós comunitários e livre de endereços locais ou privados.
