# Parte 5 de 11 — NOTFEED-RFC-002 (Parte B): Agilidade de CID, `seq_counter`, Disjuntor de 10 Minutos por Topologia, Cadência e Anti-Spam

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md`
> - **Identificador Normativo:** NOTFEED-RFC-002 (Parte B)
> - **Camada Coberta:** Camada 3 (L3) — Núcleo Protocolar (*Cintura Estreita*)
> - **Status:** Normativo
> - **Escopo:** Agilidade criptográfica de CIDs (`sha2-256` padrão e `sha3-512` opcional), ordenação determinística sem relógio por `(epoch, seq_counter, PageRootCID)`, disciplina de 10 minutos na publicação e redistribuição, Disjuntor da Rede Rápida adaptado por topologia, consolidação em lote (*coalescing*), envelope físico de cadência com folga de *clock skew*, defesa anti-spam (`10 em 6h → 24h`), orçamento de `AUTHORITY_BYPASS` (2 rotações em 7 dias) e mitigação de *Ghost CIDs*.

## 1. Escopo e Papel desta Parte na Cintura Estreita (Camada 3)

Enquanto a [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) definiu *quem* possui autoridade criptográfica sobre uma página (`root_keys`, quórum `2 ≤ M < N ≤ 5`, `notfeed-auth/3`, `op_bindings` e `genesis_id`), esta segunda parte da **NOTFEED-RFC-002** especifica *quais algoritmos de integridade são aceitos*, *como versões concorrentes convergem sem dependência de relógios* e *quais barreiras matemáticas e operacionais protegem a rede contra exaustão de contador, rajadas de relays e abuso de banda*.

Todas as regras desta seção são avaliadas localmente pelo Motor Zero-Trust na Camada 3, independentemente de o candidato ter sido recebido pela Rede Rápida (Nostr / WebRTC *ctrl-sync*), pela Rede Lenta Determinística (IPNS sobre Amino DHT / LAN) ou por pacote offline `.car` Perfil B.

## 2. Agilidade Criptográfica de CID (Allowlist Fechada)

Para conciliar adoção imediata na rede global com longevidade matemática frente a avanços criptanalíticos ou quânticos, a Camada 3 adota **agilidade de hash sob allowlist fechada**.

| Algoritmo de *Multihash* | Papel Normativo | Família Matemática | Motivação Arquitetural |
| :--- | :--- | :--- | :--- |
| **`sha2-256`** | **Padrão Global Recomendado** | SHA-2 (Merkle–Damgård, 256 bits) | Interoperabilidade imediata com a Amino DHT global, nós comunitários e ecossistema IPFS/IPLD padrão. |
| **`sha3-512`** | **Opcional Nativo Previsto** | SHA-3 / Keccak (Esponja, 512 bits) | Diversidade estrutural genuína em relação à família SHA-2 e 256 bits de resistência a colisões frente a algoritmos quânticos. |

### 2.1 Regras Normativas de Integridade de Árvore

1. **Allowlist fechada e rejeição imediata:** todo `PageRootCID` e todo bloco interno da árvore de uma página **DEVE** ser um CIDv1 utilizando exclusivamente `sha2-256` ou `sha3-512`. Qualquer algoritmo fora dessa allowlist (incluindo hashes legados, algoritmos experimentais ou blocos *identity* acima de metadados triviais) **DEVE** sofrer rejeição imediata (`REJECT`) na Camada 3 antes do download do Nível 1.
2. **Homogeneidade estrita por versão:** todos os blocos alcançáveis a partir de um `PageRootCID` (bloco raiz, Nível 1 e subárvore opcional Nível 2) **DEVEM** utilizar o mesmo algoritmo de *multihash* declarado no `PageRootCID`. Misturar blocos `sha2-256` e `sha3-512` dentro de uma mesma versão é **PROIBIDO** e invalida integralmente a versão candidata.
3. **Transição limpa entre versões:** um criador **PODE** alternar sua página de `sha2-256` para `sha3-512` (ou vice-versa) ao publicar uma nova geração (`seq_counter + 1`). A nova árvore inteira é construída no algoritmo escolhido, enquanto o Garbage Collector por *refcount* recolhe naturalmente os blocos antigos sem deixar resíduos.
4. **Imutabilidade do `genesis_id`:** alternar o algoritmo de CID da árvore da página **NÃO DEVE** alterar o `genesis_id` (fixado no nascimento da identidade), preservando intactos o histórico anti-rollback, o estado de bloqueio anti-spam e a *denylist* local.
5. **Desacoplamento do transporte Blossom (L1):** conforme estabelecido na [Parte 2](02-rfc-001-a-plano-de-dados-e-topologia.md), o hash SHA-256 utilizado por servidores Blossom para endereçar um arquivo `.car` completo atua exclusivamente como integridade de transporte na Camada 1, não restringindo o uso de árvores internas em `sha3-512` na Camada 3.

## 3. Ordenação Determinística e Convergência Sem Relógio (`seq_counter`)

Para manter a auditoria simples, legível entre runtimes distintos e completamente imune a manipulação de carimbos temporais, o protocolo adota um contador lógico sequencial simples associado ao identificador de conteúdo.

### 3.1 Contador Unificado (`seq_counter`)

- **Definição:** `seq_counter` é um inteiro positivo sem sinal de 32 bits (iniciando em `1` a cada nova `epoch` e incrementando de uma unidade a cada nova publicação da página).
- **Unicidade de representação entre camadas:** exatamente o mesmo inteiro `seq_counter` **DEVE** constar no `manifest.json` (Camada 4), na tag de versão do evento Nostr, no campo nativo `Sequence` do registro IPNS e nos envelopes `.car` Perfil B. Valores menores que `1` ou superiores ao teto de 32 bits (`4.294.967.295`) **DEVEM** ser rejeitados.
- **Conferência obrigatória pós-download:** após baixar e validar a integridade do Nível 1, o Motor Zero-Trust **DEVE** confirmar que o `seq_counter` gravado no `manifest.json` é idêntico ao `seq_counter` anunciado no ponteiro de controle. Qualquer divergência aciona rejeição dura (`REJECT`).

### 3.2 Regra de Eleição e Desempate Lexicográfico

Todos os canais da Camada 2 (Nostr, IPNS, WebRTC *ctrl-sync* e `.car` Perfil B) convergem no mesmo comparador na Camada 3:

- **Critério exclusivo de frescor:** o Motor Zero-Trust **NÃO DEVE** utilizar `created_at` (Nostr) nem datas de validade (IPNS) para eleger qual versão de uma página é mais recente. Entre dois candidatos criptograficamente válidos, vence estritamente a maior tupla lexicográfica **`(epoch, seq_counter, PageRootCID)`**.
- **Imunidade a relógios no fluxo normal:** sempre que `epoch` ou `seq_counter` diferem, a decisão é integralmente independente de relógio tanto nos clientes leitores quanto na ordenação nativa de `Sequence` na Amino DHT.
- **Desempate determinístico em escrita concorrente offline:** se dois dispositivos do mesmo autor publicarem offline exatamente na mesma geração `seq_counter` gerando conteúdos distintos (`PageRootCID_A` e `PageRootCID_B`), a comparação lexicográfica sobre a representação canônica do CIDv1 elege o mesmo vencedor determinístico em todos os leitores — inclusive quando um dispositivo publicou em `sha2-256` e outro em `sha3-512` — sem qualquer possibilidade de manipulação dos bits do hash.
- **Comportamento transitório e reconciliação via `prev_cid`:** durante a janela curta de um empate offline simultâneo antes da geração seguinte, relays Nostr retêm pelo `created_at` (protegido pelo piso monotônico do publicador) e nós IPNS retêm pelo prazo de validade. Ao reconectar, o dispositivo cuja versão foi preterida detecta que o `prev_cid` da versão remota vencedora não aponta para o seu `PageRootCID` local e oferece reconciliação ao criador na geração `seq_counter + 1`, convergindo imediatamente toda a malha independentemente de relógio.

## 4. Disciplina de 10 Minutos e Disjuntor da Rede Rápida por Topologia

A cadência de **10 minutos (600 segundos)** é o ritmo estrutural da Arquitetura de Distribuição de Páginas. Ela atua em três frentes coordenadas: na disciplina do autor, na redistribuição comunitária e na proteção dos leitores contra rajadas na Rede Rápida.

### 4.1 Disciplina no Publicador e Fluxo de Rascunho Local

- **Rascunhos locais ilimitados:** aplicativos publicadores **DEVEM** manter edições de conteúdo, layout e mídia em estado de rascunho local (com pré-visualização responsiva e validação prévia de todos os limites da Camada 4 e Camada 5) até que o criador confirme estar pronto para publicar.
- **Trava explícita de 10 minutos:** após uma publicação operacional bem-sucedida, o aplicativo publicador — bem como o Módulo Publicador Autorizado (M5) do Nó Unificado — **DEVE** impedir nova assinatura operacional para aquele `genesis_id` durante **10 minutos (600 segundos)**, exibindo claramente o tempo restante e o consumo atual da janela de 6 horas.

### 4.2 Disciplina de 10 Minutos na Redistribuição pelos Clientes e Nós Comunitários

- A regra de 10 minutos estende-se normativamente aos clientes emissores (Desktop, Web opcional e Mobile condicional) e ao Orquestrador Interno (M3) / Módulo de Espelhamento (M4) dos Nós Comunitários Unificados: ao redistribuir (*seeding*, *rebroadcast*, cura cruzada ou espelhamento externo) versões de uma página, **DEVEM** limitar novas redistribuições a no máximo **uma versão a cada 10 minutos por `genesis_id`**.
- Essa disciplina garante que a própria malha de leitores e servidores comunitários nunca se transforme em amplificadora de rajadas ou de publicações abusivas originadas por um cliente modificado.

### 4.3 Disjuntor da Rede Rápida (10 Minutos) Adaptado por Topologia

Na recepção, relays Nostr podem estar dessincronizados ou acumular diversas versões antigas e dispará-las em sequência rápida (*Batch Replay*). Em vez de rejeitar versões válidas ou penalizar imediatamente um autor honesto, o cliente aciona o **Disjuntor da Rede Rápida** conforme a topologia de canais declarada em `channels` no `notfeed-auth/3`:

1. **Topologia IPNS + Nostr *(Padrão Oficial)*:**
   - **Operação normal (1ª versão na janela):** a primeira versão válida distinta recebida pela Rede Rápida (Nostr ou WebRTC *ctrl-sync*) dentro de uma janela de 10 minutos é aceita e processada normalmente com baixa latência.
   - **Disparo do disjuntor (2ª versão em menos de 10 minutos):** ao receber uma **segunda versão válida distinta** do mesmo `genesis_id` pela Rede Rápida em **menos de 10 minutos** após a primeira, o cliente **DEVE** fechar a recepção *push* da Rede Rápida por **10 minutos** para aquele `genesis_id` e **consultar diretamente a Rede Lenta Determinística (IPNS)** para obter de forma canônica a ponta mais recente da página.
   - **Proteção estrita anti-rollback sob atraso do IPNS:** se o IPNS devolver versão **superior**, o cliente salta diretamente para ela (sem baixar intermediários); se devolver versão **inferior ou igual** (ainda em propagação), o cliente **NÃO DEVE** retroceder sua versão local — mantém o estado validado, preserva a Rede Rápida pausada pelo restante dos 10 minutos e agenda nova conferência determinística ao término da janela.
2. **Topologia Somente IPNS *(2+ Raízes em Uso IPNS)*:**
   - Opera integralmente sob ordenação determinística `Sequence` nativa da Amino DHT, mantendo o disjuntor da Rede Rápida inativo;
   - O cliente cruza as múltiplas raízes IPNS em uso para detectar *Eclipse* em uma única vizinhança XOR, preservando integralmente ativos o *coalescing* (2–3s), os ticks de 10 minutos e a macro-proteção anti-spam (`10 em 6h → 24h`).
3. **Topologia Somente Nostr *(2+ Raízes em Uso Nostr)*:**
   - Ao receber a **2ª versão válida distinta em menos de 10 minutos** via *push*, o disjuntor **DEVE** pausar entregas *push* por **10 minutos** para aquele `genesis_id` e reconciliar a ponta por consulta ***pull* + *coalescing*** cruzando os **conjuntos disjuntos de relays** declarados (e eventual URL estática `.car` Perfil B declarada em `channels`), mantendo proteção estrita anti-rollback pela tupla `(epoch, seq_counter, PageRootCID)`.
4. **Exceção de governança (todas as topologias):** um evento `notfeed-auth/3` válido sob quórum `2 ≤ M < N ≤ 5` (dentro do orçamento de *bypass* da Seção 7) **DEVE** furar imediatamente a pausa de 10 minutos do disjuntor.

## 5. Consolidação em Lote (*Coalescing*) e Envelope Físico de Cadência

### 5.1 Consolidação em Lote (*Coalescing*) contra *Batch Replay DoS*

Complementando o Disjuntor da Rede Rápida, o Motor Zero-Trust aplica consolidação na entrada para neutralizar ataques em que um relay hostil ou peer malicioso entrega versões antigas legítimas em sequência crescente para tentar disparar falsamente o bloqueio anti-spam de 24 horas contra um autor honesto:

- **Microjanela de coleta:** ao abrir sincronização simultânea entre múltiplos canais (relays, IPNS, WebRTC e `.car`), o cliente agrupa candidatos recebidos em uma breve janela de consolidação (**2 a 3 segundos**), seleciona **exclusivamente a maior tupla válida `(epoch, seq_counter, PageRootCID)` do lote**, descarta as versões intermediárias sem baixar seus blocos e contabiliza **no máximo 1 atualização** na janela anti-spam de 6 horas.
- **Isenção de carga inicial:** na primeira carga de uma página (`seq_counter` local igual a zero) ou no primeiro salto consolidado após retorno de longo período offline, apenas a ponta vencedora é comitada e contabilizada.

### 5.2 Envelope Físico de Ticks de 10 Minutos (Horizonte de ~81.660 Anos)

Para tornar matematicamente inviável que uma `op_key` roubada esgote o espaço de 32 bits do `seq_counter` com saltos gigantes (por exemplo, saltando diretamente para `4.294.967.295`), o protocolo vincula o avanço aceito de versões à taxa física de **1 tick a cada 10 minutos (600 segundos)** — o que estende a vida útil teórica do contador para cerca de **81.660 anos** — usando duas barreiras ancoradas em relógios que uma `op_key` comprometida não consegue falsificar:

| Barreira de Salto | Âncora Temporal (Imune à `op_key`) | Fórmula Normativa | Ação ao Ultrapassar |
| :--- | :--- | :--- | :--- |
| **Teto Absoluto da Época** *(sempre aplicado, inclusive na 1ª leitura)* | `epoch_started_at` selado pelo quórum frio em `notfeed-auth/3`. | `BASE_FLOOR (10)` + ticks de 10 min desde `epoch_started_at` + **folga de *clock skew* de 7 dias (1.008 ticks)**. | **Acima da folga de 7 dias:** Rejeição Dura (`REJECT`). **Entre o limite estrito e a folga de 7 dias:** Quarentena Visual com alerta de relógio desregulado. |
| **Teto Relativo Dinâmico** *(aplicado em leituras recorrentes na mesma época)* | Relógio local verificado do leitor na última versão comitada (`last_received_local`). | `BASE_FLOOR (10)` + ticks de 10 min decorridos desde `last_received_local`. | **Quarentena Visual** exigindo confirmação manual do usuário (bloqueia ataques silenciosos sem travar leitores que importaram um `.car` antigo via Bluetooth e sincronizaram segundos depois). |

- **Proteção contra recuo do relógio local:** em ambas as fórmulas, qualquer diferença temporal negativa (causada por ajuste retroativo de NTP ou relógio local desregulado) **DEVE** ser limitada ao mínimo zero (`0`), preservando sempre a folga `BASE_FLOOR = 10` para impedir travamento de páginas legítimas.
- **Absorção natural de leitores offline:** como o teto relativo cresce continuamente à taxa de 144 ticks por dia (6 ticks por hora), um leitor que permaneça meses sem abrir o aplicativo recebe automaticamente orçamento proporcional ao tempo decorrido, sem exigir tetos arbitrários de salto.

## 6. Defesa Anti-Spam nos Receptores (Macro-Proteção: 10 em 6h → Bloqueio de 24h)

Enquanto o Disjuntor de 10 minutos protege o cliente individual contra rajadas curtas na Rede Rápida, a **Janela Anti-Spam de 6 horas** protege a banda, o disco e a bateria de toda a malha (Nós Comunitários Unificados `Node.js + (Helia + Nostr)` e clientes) contra abuso sustentado — incluindo autores maliciosos ou chaves roubadas operando clientes modificados que ignorem a trava local de 10 minutos e publiquem diretamente na Amino DHT ou nos relays.

### 6.1 Janela Deslizante Local e Deduplicação Estrita

- **Relógio monotônico do observador:** nós comunitários e clientes **DEVEM** manter, por `genesis_id` na época ativa, uma janela deslizante de **6 horas (21.600 segundos)** medida estritamente pelo **relógio monotônico local do próprio observador** (jamais confiando no carimbo temporal informado pelo remetente).
- **Deduplicação obrigatória (anti-enquadramento):** um candidato só incrementa a contagem da janela de 6 horas quando satisfaz simultaneamente: (a) assinatura operacional válida na época ativa; (b) `PageRootCID` pertencente à allowlist; (c) passagem pelo *coalescing* de entrada; e (d) `seq_counter` **estritamente inédito** e superior ao estado já conhecido pelo observador. *Rebroadcasts* repetidos do mesmo `seq_counter` **NÃO DEVEM** ser contabilizados, impedindo que terceiros maliciosos reenviem o mesmo evento válido 11 vezes para forçar o bloqueio de um criador inocente.
- **Gatilho de penalização:** ao registrar a **11ª atualização válida distinta** dentro da janela deslizante de 6 horas, o observador **DEVE** ativar um **bloqueio operacional de 24 horas (86.400 segundos)** sobre aquele `genesis_id` na época vigente.

### 6.2 Efeitos do Bloqueio Operacional de 24 Horas

Durante o período de bloqueio ativo:

- **Nós Comunitários Unificados `Node.js + (Helia + Nostr)`:** congelam o último `PageRootCID` válido aceito antes do disparo, suspendem novos *pins*, recusam novas atualizações operacionais em cache HTTP e no relay Nostr embarcado e pausam *reprovide* operacional, cura cruzada, sincronização Nostr e espelhamento externo (M4) da época bloqueada.
- **Clientes Leitores:** mantêm acessível e íntegra a última versão válida já comitada em cache, mas pausam downloads automáticos do Nível 2, *seeding* WebRTC de novas versões e *rebroadcast* operacional, apresentando aviso transparente de pausa temporária por excesso de frequência.

## 7. Orçamento de `AUTHORITY_BYPASS` e Mitigação de *Ghost CIDs*

### 7.1 `AUTHORITY_BYPASS` com Orçamento Anti-Loop (2 Rotações em 7 Dias)

Se um invasor com a `op_key` roubada disparar intencionalmente 11 atualizações em 6 horas para acionar o bloqueio de 24 horas e tentar impedir a resposta do criador, o dono legítimo precisa conseguir recuperar sua página imediatamente usando suas chaves raiz frias. Por outro lado, um bypass ilimitado permitiria que um **autor malicioso** (detentor do próprio quórum) zerasse o bloqueio de 24 horas em *loop* rotacionando épocas indefinidamente para drenar servidores comunitários.

Para conciliar ambas as defesas, a arquitetura impõe o **Orçamento de Governança por `genesis_id`**:

- **Privilégio de resgate (1ª e 2ª rotações em 7 dias):** todo documento `notfeed-auth/3` válido sob quórum `2 ≤ M < N ≤ 5` (inaugurando nova `epoch`, executando recuperação atômica ou emitindo *tombstone*) **DEVE** furar imediatamente tanto a pausa de 10 minutos do disjuntor quanto o bloqueio operacional de 24 horas, encerrando o bloqueio e zerando a janela deslizante de 6 horas na nova época — até o limite de **2 rotações de época dentro de uma janela deslizante de 7 dias**.
- **Contenção de loop de abuso (3ª rotação em diante na mesma semana):** a partir da **3ª rotação de época em menos de 7 dias** para o mesmo `genesis_id`, a transição criptográfica de autoridade continua válida para fins de revogação de segurança, mas o evento **perde o privilégio de limpar bloqueios ativos** e aciona restrição de governança nos nós comunitários e na redistribuição P2P, neutralizando o dreno de banda e disco.

### 7.2 Proteção contra *Ghost CIDs* (Amplificação de *Timeouts*)

Uma `op_key` comprometida (ou autor malicioso) pode emitir ponteiros criptograficamente válidos referenciando CIDs cujos blocos não foram publicados em lugar algum (*Ghost CIDs*), induzindo clientes e nós comunitários a percorrer repetidamente toda a cascata de transporte (WebRTC → Nós Comunitários → Blossom → HTTP → `infra_hints`) até o esgotamento de *timeouts* sem jamais avançar `seq_counter`.

Para neutralizar esse vetor:

- **Cache negativo temporário com *backoff* exponencial:** todo `PageRootCID` que falhar na resolução ao final da cascata de dados **DEVE** ser inserido em cache negativo temporário, sujeitando novas tentativas de busca ao mesmo CID a *backoff* exponencial crescente.
- **Cota de falhas de resolução por `genesis_id`:** falhas repetidas envolvendo CIDs distintos associados ao mesmo `genesis_id` **DEVEM** contabilizar contra um limite local de taxa de resolução, suspendendo buscas automáticas por novos ponteiros daquela página durante um período de arrefecimento sem jamais comprometer a disponibilidade da última versão válida já comitada em cache.

## 8. Tabela Consolidada de Constantes Normativas (Camada 3)

| Constante Normativa | Valor Consolidado (v1.2.2) | Escopo de Aplicação |
| :--- | :--- | :--- |
| `QUORUM_INVARIANT` | `2 ≤ M < N ≤ 5` (piso `2-de-3`, teto `N = 5`) | Invariante rígida de `root_keys` e `threshold` em `notfeed-auth/3` (fundações e migrações). |
| `ALLOWED_MULTIHASHES` | `sha2-256` (padrão), `sha3-512` (opcional) | Allowlist fechada de CIDv1 homogêneo por árvore de versão. |
| `TICK_SECONDS` | `600 segundos` (10 minutos) | Trava de publicação (app e M5), cadência de redistribuição/orquestração e passo dos tetos de salto (~81.660 anos). |
| `FAST_LANE_CIRCUIT_THRESHOLD` | `2 versões distintas em menos de 600 s` | Gatilho do Disjuntor da Rede Rápida → pausa *push* de 10 min + reconciliação por topologia (IPNS ou *pull* disjunto). |
| `COALESCING_WINDOW` | `2 a 3 segundos` | Microjanela de agrupamento multi-canal na entrada do Motor Zero-Trust. |
| `BASE_FLOOR` | `10 versões` | Folga mínima nos tetos relativo e absoluto (absorve jitter e carga inicial). |
| `CLOCK_SKEW_TOLERANCE` | `7 dias` (`1.008 ticks` de 10 min) | Margem de desvio de relógio acima do teto absoluto estrito antes de `REJECT` duro (desvio para quarentena visual). |
| `SPAM_WINDOW_SECONDS` | `21.600 segundos` (6 horas) | Janela deslizante medida no relógio monotônico local dos observadores. |
| `SPAM_MAX_UPDATES` | `10 versões válidas inéditas` | Limiar máximo na janela de 6 horas antes do bloqueio operacional. |
| `COOLDOWN_SECONDS` | `86.400 segundos` (24 horas) | Duração do congelamento operacional disparado pela 11ª atualização em 6 horas. |
| `EPOCH_BYPASS_BUDGET` | `2 rotações por janela de 7 dias` | Máximo de eventos `notfeed-auth/3` por `genesis_id` com privilégio de limpar bloqueios ativos. |

## 9. Checklist de Conformidade da Parte 5 (NOTFEED-RFC-002 — Parte B)

1. O Motor Zero-Trust aceita exclusivamente `sha2-256` (padrão) e `sha3-512` (opcional), impõe homogeneidade de algoritmo em toda a árvore sob `PageRootCID` e preserva o `genesis_id` inalterado em trocas de algoritmo entre versões.
2. O inteiro simples `seq_counter` (`1` a `4.294.967.295`) é idêntico no `manifest.json`, no Nostr, no IPNS e no `.car`; a eleição da versão vencedora utiliza estritamente a tupla lexicográfica `(epoch, seq_counter, PageRootCID)` sem depender de `created_at` ou de datas de validade.
3. O aplicativo publicador (e o Módulo M5) oferece rascunho local ilimitado e impõe trava explícita de 10 minutos entre publicações; clientes emissores e nós comunitários obedecem igualmente ao limite de 1 redistribuição/espelhamento a cada 10 minutos por `genesis_id`.
4. O Disjuntor da Rede Rápida adapta-se à topologia de `channels`: em IPNS + Nostr, pausa *push* por 10 min e consulta IPNS; em Somente Nostr, pausa *push* por 10 min e reconcilia por *pull* + *coalescing* em conjuntos disjuntos de relays e URL `.car` Perfil B; em Somente IPNS, permanece inativo cruzando raízes IPNS contra *Eclipse* — sempre sem causar *rollback*.
5. A consolidação em lote (*coalescing*) de 2 a 3 segundos e a isenção na carga inicial impedem que relays hostis forjem bloqueios anti-spam via *Batch Replay*.
6. Os tetos baseados em ticks de 10 minutos aplicam rejeição dura acima da folga de 7 dias de *clock skew* no teto absoluto (`epoch_started_at`) e quarentena visual com confirmação manual no teto relativo (`last_received_local`), protegendo contra recuos de relógio local.
7. A macro-proteção anti-spam conta apenas versões válidas inéditas no relógio monotônico local (`10 em 6 horas → bloqueio operacional de 24 horas`), enquanto o `AUTHORITY_BYPASS` de `notfeed-auth/3` fura pausas e bloqueios até o orçamento de 2 rotações em 7 dias.
8. Ponteiros para *Ghost CIDs* sofrem cache negativo temporário com *backoff* exponencial e cota de falhas de resolução por `genesis_id`, sem afetar o cache válido já comitado.
