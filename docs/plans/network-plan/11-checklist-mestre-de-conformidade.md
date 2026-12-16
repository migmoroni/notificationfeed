# Parte 11 de 11 — Checklist Mestre de Conformidade Arquitetural (v1.2.2)

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada — Encerramento da Série Normativa)
> - **Documento:** `11-checklist-mestre-de-conformidade.md`
> - **Camadas Cobertas:** Verificação Integral de L1 a L5, Segurança (*Red Team*) e Perfis Operacionais
> - **Status:** Normativo — Critério Oficial de Auditoria e Aceitação
> - **Escopo:** Lista unificada de verificação de conformidade das Partes 1 a 10, matriz de aplicabilidade por perfil de implementação e tabela de conferência rápida de todas as constantes, governança e orçamentos normativos da v1.2.2.

## 1. Critérios de Conformidade e Uso em Auditoria

Uma implementação (aplicativo publicador, cliente leitor Desktop/Web/Mobile ou Nó Comunitário Unificado `Node.js + (Helia + Nostr)`) só **DEVE** declarar conformidade com a **Arquitetura de Distribuição de Páginas notfeed v1.2.2** quando satisfizer integralmente todos os itens aplicáveis ao seu perfil marcados como obrigatórios (**DEVE** / **PROIBIDO**).

- **Regra de rejeição em auditoria:** o descumprimento de qualquer item de segurança da Camada 3, de custódia fria/local (`2 ≤ M < N ≤ 5`, entropia independente, CSR/TUF sem *fingerprinting* de hardware), de isolamento da Camada 5 ou de privacidade passiva (*No Auto-Fetch* e fallback de `infra_hints`) caracteriza **não conformidade crítica**.
- **Rastreabilidade:** cada bloco abaixo referencia explicitamente as Partes 1 a 10 que fundamentam cada exigência.

## 2. Fronteiras Estruturais e Modelo em 5 Camadas (Ref. [Parte 1](01-visao-geral-e-modelo-em-camadas.md) e [Parte 10](10-diagramas-arquiteturais-mermaid.md))

- [ ] **C0.1 — Separação entre redes do ecossistema:** a implementação mantém a rede de páginas estáticas completamente isolada de tráfego de alta frequência (notificações e posts ficam fora do núcleo L1–L3, acoplando-se no futuro apenas via `extensions` em L4 e adaptadores em L5).
- [ ] **C0.2 — Isolamento superior (L4–L5):** o processamento semântico (L4) e a renderização (L5) não dependem da origem de transporte (Nostr, IPNS, WebRTC, HTTP estático ou `.car` offline).
- [ ] **C0.3 — Desconfiança inferior (L1–L2):** nenhum bloco ou ponteiro vindo de L1 ou L2 é aceito sem atravessar integralmente o Motor Zero-Trust da Camada 3 em quarentena.
- [ ] **C0.4 — Substituibilidade de transporte e canais:** o acoplamento entre L2 e L3 permite operar páginas em IPNS + Nostr, Somente IPNS, Somente Nostr ou acoplar novos canais e DHTs comunitárias paralelas via `channels` sem modificar `genesis_id`, quórum `2 ≤ M < N ≤ 5`, `seq_counter` ou formato das páginas.

## 3. Camada 1 (L1) — Plano de Dados, Topologia, Nó Unificado e `.car` (Ref. [Parte 2](02-rfc-001-a-plano-de-dados-e-topologia.md))

- [ ] **C1.1 — Autossuficiência do autor (*Seeder #0*):** o aplicativo publicador distribui os blocos da página diretamente a partir do dispositivo do autor (ou via Módulo M5 de um Nó Pessoal Auto-Hospedado) sem exigir contratação de servidor ou *pinning* prévio.
- [ ] **C1.2 — Proteção ao usuário Mobile:** clientes Mobile mantêm *seeding* e retransmissão P2P desativados por padrão; a ativação exige opt-in explícito e é suspensa automaticamente fora de Wi-Fi ou sem alimentação de energia.
- [ ] **C1.3 — Nó Comunitário Unificado `Node.js + (Helia + Nostr)`:** opera sobre runtime modular mantendo Helia e Nostr estritamente separados e mediados exclusivamente pelo Motor Zero-Trust (L3), aplicando limites rígidos no Circuit Relay v2 (banda, duração e reservas), respeitando seu perfil declarado de admissão de *pinning* e expondo entrega HTTP *path-based* em quatro modalidades (`.car` completo, Nível 1 prioritário `?tier=1`, subárvore Nível 2 `theme/` e blocos individuais *raw*).
- [ ] **C1.4 — Perfis `.car` A e B:** snapshots seguem estritamente o Perfil A (`page.car`, sem Bloco 0) ou Perfil B (`bundle.notfeed.car`, com Bloco 0 contendo `notfeed-auth/3` e ponteiros assinados autoautenticáveis).
- [ ] **C1.5 — Ordenação determinística em `.car`:** os blocos são serializados estritamente na sequência **Bloco 0 (se Perfil B) → Nível 1 (`PageRootCID`, `manifest.json`, `content.json`) → Nível 2 (`theme/`)**, sem blocos órfãos.
- [ ] **C1.6 — Limite rígido de transporte:** qualquer download ou importação offline de arquivo `.car` que exceda **5 MiB** é abortado imediatamente na Camada 1.
- [ ] **C1.7 — Desacoplamento do hash Blossom:** o hash SHA-256 usado pelo transporte Blossom sobre o `.car` externo é mantido independente do algoritmo interno da árvore IPLD (`sha2-256` ou `sha3-512`), permitindo hospedar páginas `sha3-512` em servidores Blossom padrão.
- [ ] **C1.8 — Cascata de leitura e privacidade:** a busca de blocos respeita a ordem **Cache local → Malha P2P/WebRTC → Nós Comunitários (priorizando Nível 1 sob gargalo e blocos *raw* em atualizações incrementais) → Blossom → HTTP estático → `infra_hints` apenas como último fallback**.
- [ ] **C1.9 — Controles operacionais em L1:** a Camada 1 acata a disciplina de **1 redistribuição a cada 10 minutos por `genesis_id`**, o congelamento operacional de **24 horas** e o cache negativo com *backoff* exponencial contra *Ghost CIDs*.
- [ ] **C1.10 — Espelhamento externo Blossom e HTTP estático (M4):** pacotes `.car` exportados pelo Módulo M4 seguem Perfis A e B, ordem N1 → N2, teto de **5 MiB**, zero órfãos, fila assíncrona com *backoff*, cadência de 10 min, congelamento em cooldown 24h e desacoplamento entre SHA-256 externo (Blossom) e árvore interna (`sha2-256` ou `sha3-512`).

## 4. Camada 2 (L2) — Plano de Controle Plugável, Orquestrador e Descoberta (Ref. [Parte 3](03-rfc-001-b-plano-de-controle-e-descoberta.md))

- [ ] **C2.1 — Plano de controle plugável em duas pistas e transporte `1-de-K`:** **Nostr + WebRTC *ctrl-sync*** (Rede Rápida) e **IPNS sobre Amino DHT global (`/ipfs/kad/1.0.0`) + LAN DHT (`/ipfs/lan/kad/1.0.0`) / mDNS** (Rede Lenta Determinística) operam sob transporte assíncrono `1-de-K` conforme `channels` declarados em `notfeed-auth/3` (IPNS + Nostr, Somente IPNS, Somente Nostr ou multi-canal).
- [ ] **C2.2 — Piso monotônico de `created_at` no Nostr:** o publicador (app e M5) assegura `created_at` estritamente superior ao maior valor observado nos relays para aquela página; o leitor ignora `created_at` na eleição da versão vencedora.
- [ ] **C2.3 — Delegated Routing HTTP v1 para clientes leves:** clientes Web/PWA e Mobile não operam como servidores Kademlia na Amino DHT, resolvendo registros IPNS por Delegated Routing HTTP v1 via nós comunitários (ou endpoints compatíveis em emergência).
- [ ] **C2.4 — Sobrevivência de raízes IPNS frias:** registros IPNS de Chaves em Uso ancoradas em IPNS usam `Sequence = epoch` e validade estendida (referência de **10 anos**); Desktops consentidos e Nós Comunitários Unificados realizam ***reprovide* periódico dos bytes já assinados** sem acesso à chave privada, tratando obsolescência apenas por `epoch` superior (e cessando imediatamente canais expulsos em migrações).
- [ ] **C2.5 — Resposta de L2 ao Disjuntor de 10 minutos por topologia:** ao comando da Camada 3, L2 pausa entregas *push* da Rede Rápida por 10 minutos e reconcilia conforme `channels` — consulta determinística ao IPNS em páginas IPNS + Nostr; *pull* + *coalescing* em conjuntos disjuntos de relays e URL `.car` Perfil B em páginas Somente Nostr; cruzamento de vizinhanças XOR em páginas Somente IPNS — mantendo passagem livre para `notfeed-auth/3` dentro de 2/7d e sem causar *rollback*.
- [ ] **C2.6 — Cura cruzada disciplinada:** a retransmissão entre canais para curar relays ou pistas atrasadas respeita estritamente o limite de **1 redistribuição a cada 10 minutos por `genesis_id`** e o congelamento operacional de 24 horas.
- [ ] **C2.7 — Módulo Nostr (M2) e Orquestrador Interno de Manutenção (M3):** no Nó Unificado, M2 (relay próprio + sincronizador externo com anti-spam) e M3 (*reprovide* IPNS antes de 24–48h, manutenção em relays Nostr externos, cura cruzada interna, auditoria de *pins* e congelamento em cooldown 24h/`purge`) operam estritamente mediados pelo Motor Zero-Trust (L3) conforme `channels` ativos da página.
- [ ] **C2.8 — Descoberta dinâmica multi-curada:** o aplicativo suporta múltiplos diretórios comunitários independentes (IPNS + Nostr) configuráveis pelo usuário, executa sondagem local de saúde/latência e trata diretórios como estritamente consultivos (zero autoridade criptográfica).
- [ ] **C2.9 — Perfis de admissão e declaração modular nos diretórios:** nós comunitários anunciam explicitamente nos diretórios seu perfil de admissão de *pinning* (Público com cota e prioridade N1, Comunitário WoT, Privado/*Allowlist* ou Somente Relay/Bootstrap/Delegated) e as capacidades oferecidas (serviços Helia, Relay Nostr embarcado e espelhos públicos).
- [ ] **C2.10 — Guardrails de `infra_hints`:** entradas declaradas no manifesto atuam estritamente como **fallback secundário**, permanecem isoladas ao escopo daquela página (nunca promovidas ao pool global), obedecem ao teto de **3 relays Nostr e 3 nós comunitários** e rejeitam endereços locais, *loopback* ou redes privadas.
- [ ] **C2.11 — Mitigação anti-*Eclipse*:** a resolução combina escala global da Amino DHT, consultas por caminhos disjuntos, cruzamento de raízes IPNS/conjuntos disjuntos de relays, cruzamento HTTP via diretórios, WebRTC *ctrl-sync* e reporte de divergência de frescor ao *peer scoring* de L3.

## 5. Camada 3 (L3) — Núcleo Protocolar e Motor Zero-Trust (Ref. [Partes 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md), [5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) e [6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md))

### 5.1 Identidade Agnóstica, Quórum `2 ≤ M < N ≤ 5`, Custódia e Linhagem Perpétua (Parte 4)

- [ ] **C3.1 — Separação Governança vs. Canais e Dois Níveis:** `notfeed-auth/3` separa estritamente `root_keys` + `threshold` (L3 agnóstico) dos vínculos operacionais `channels` / `op_bindings` (L2 plugável); chaves mestras frias (`root_keys`) nunca assinam atualizações diárias nem permanecem residentes em dispositivos cotidianos ou servidores.
- [ ] **C3.2 — Entropia independente obrigatória e taxonomia Em Uso vs. Reserva:** aplicativos geradores **NÃO** derivam duas ou mais chaves de `root_keys` a partir de uma mesma frase mnemônica BIP-39 ou segredo raiz compartilhado (HKDF); cada raiz nasce com entropia independente e backup separado; `notfeed-auth/3` e `genesis_id` suportam nativamente Chaves em Uso e Chaves Reserva puramente offline (sem canal de rede associado).
- [ ] **C3.3 — Delegação local de `op_key` (CSR/TUF) e proibição de *fingerprinting* de hardware:** dispositivos diários e o Módulo M5 geram suas próprias `op_key` aleatórias localmente (sem derivação das raízes); chaves privadas operacionais nunca saem do host de origem, sendo submetida ao quórum frio apenas a chave pública + *proof of possession*; é **PROIBIDO** ler, derivar, exigir ou transmitir identificadores físicos de hardware (placa-mãe, CPU, MAC etc.).
- [ ] **C3.4 — Invariante rígida de quórum (`2 ≤ M < N ≤ 5`):** o Motor Zero-Trust exige `threshold >= 2`, `root_keys.length >= 3`, `threshold < root_keys.length`, `root_keys.length <= 5` e chaves públicas distintas na allowlist (`Ed25519`, `secp256k1`, futuras PQC); aplica **`REJECT` duro** a qualquer configuração `1-de-N` ou sem reserva (`M = N`, como `2-de-2`, `3-de-3`, `4-de-4` e `5-de-5`), rejeição *fail-closed* com congelamento e alerta crítico abaixo de `M` assinaturas válidas e alerta transparente em reduções válidas de limiar (ex.: `3-de-4 → 2-de-4`).
- [ ] **C3.5 — Substituição atômica de raízes e *tombstone*:** remoções ou substituições de chaves comprometidas/perdidas ocorrem atomicamente em uma única `epoch` com `≥ M` assinaturas da época anterior e *proof of possession* da substituta, preservando `M < N` em todos os elos de `migration_chain`, expulsando imediatamente a chave antiga e encerrando seus canais; o estado `status = revoked` (*tombstone*) é irreversível.
- [ ] **C3.6 — `genesis_id` agnóstico e `migration_chain`:** `genesis_id` é calculado como `SHA-512(root_keys_0, threshold_0, d)`, permanece imutável durante toda a vida da página (sobrevivendo a substituições atômicas de raízes, alterações de quórum, trocas de curva, mudança de protocolos em `channels` e troca de hash CID) e serve de chave primária perpétua; `migration_chain` embutida permite validação offline de múltiplas migrações em leitura única.

### 5.2 Agilidade de CID, Ordenação, Disjuntor e Anti-Spam (Parte 5)

- [ ] **C3.7 — Allowlist fechada de CIDs e homogeneidade:** o Motor Zero-Trust aceita exclusivamente CIDv1 com **`sha2-256` (padrão)** ou **`sha3-512` (opcional)** antes de iniciar downloads, exige homogeneidade estrita de algoritmo em toda a árvore sob um `PageRootCID` e preserva `genesis_id` imutável em trocas de hash entre versões.
- [ ] **C3.8 — Ordenação determinística por `seq_counter`:** o mesmo inteiro positivo simples (`1` a `4.294.967.295`) figura no `manifest.json`, Nostr, IPNS e `.car`; a versão vencedora é eleita exclusivamente pela tupla lexicográfica **`(epoch, seq_counter, PageRootCID)`**, ignorando `created_at` e datas de validade, garantindo proteção absoluta contra *rollback*.
- [ ] **C3.9 — Disciplina de 10 minutos (publicador, clientes e nós):** o aplicativo publicador (e o Módulo M5) oferece rascunho local ilimitado e bloqueia envios operacionais consecutivos em menos de **10 minutos (600 s)**; clientes emissores e nós comunitários aplicam igualmente o teto de **1 redistribuição/espelhamento a cada 10 minutos por `genesis_id`**.
- [ ] **C3.10 — Disjuntor da Rede Rápida (10 minutos) por topologia:** ao receber a **2ª versão válida distinta em menos de 10 minutos** via *push* na Rede Rápida, pausa *push* por 10 minutos e reconcilia conforme `channels` (IPNS em páginas duplas; *pull* + *coalescing* em conjuntos disjuntos de relays e URL `.car` Perfil B em Somente Nostr; inativo em Somente IPNS com cruzamento de raízes), sempre sem *rollback*.
- [ ] **C3.11 — Consolidação em lote (*coalescing*):** agrupa candidatos multi-canal em microjanela de **2 a 3 segundos**, seleciona apenas a maior tupla válida, descarta intermediários sem baixá-los e aplica isenção na carga inicial (`seq_counter` local igual a zero), neutralizando *Batch Replay DoS*.
- [ ] **C3.12 — Tetos físicos de ticks de 10 minutos e folga de *clock skew*:**
  - Teto absoluto (`epoch_started_at`): aplica `REJECT` acima de `10 + ticks + 1.008 ticks (7 dias)` e `QUARANTINE_VISUAL` com alerta de relógio entre o limite estrito e a folga de 7 dias;
  - Teto relativo (`last_received_local`): aplica `QUARANTINE_VISUAL` com confirmação manual acima de `10 + ticks` em leituras recorrentes na mesma época;
  - Diferenças temporais negativas por recuo de relógio são limitadas a zero.
- [ ] **C3.13 — Macro-proteção anti-spam (`10 em 6h → 24h`):** conta apenas versões válidas inéditas e superiores no relógio monotônico local (jamais *rebroadcasts* repetidos); a **11ª atualização em 6 horas** ativa **bloqueio operacional de 24 horas** sobre o `genesis_id`.
- [ ] **C3.14 — Orçamento de `AUTHORITY_BYPASS` (2 em 7 dias):** eventos `notfeed-auth/3` válidos furam imediatamente pausas de 10 minutos do disjuntor e bloqueios de 24 horas até o máximo de **2 rotações de `epoch` em janela deslizante de 7 dias** por `genesis_id`; da 3ª em diante, o privilégio de limpeza é suspenso.
- [ ] **C3.15 — Mitigação de *Ghost CIDs*:** CIDs irrecuperáveis entram em cache negativo temporário com *backoff* exponencial e contabilizam contra a cota local de falhas de resolução por `genesis_id`.

### 5.3 Pipeline em Quarentena, Anti-DAG-Bomb, GC, Soberania e Custódia M5 (Parte 6 e Parte 4)

- [ ] **C3.16 — Quarentena isolada e pipeline de 10 passos:** toda validação ocorre em quarentena estritamente segregada, seguindo a ordem normativa de 10 passos e encerrando exclusivamente em **`COMMIT`**, **`QUARANTINE_VISUAL`**, **`DEGRADE_TO_TIER1`** ou **`REJECT`** (com limpeza integral da quarentena em falhas ou abortos).
- [ ] **C3.17 — Separação de falhas (Nível 1 vs. Nível 2):** falhas criptográficas, de governança, de transporte ou do Nível 1 disparam `REJECT` integral e penalidade severa de *peer scoring*; violações exclusivamente visuais ou de mídia no Nível 2 disparam `DEGRADE_TO_TIER1` sem penalizar o par transportador.
- [ ] **C3.18 — Limites rígidos anti-DAG-Bomb:** rejeição imediata ao exceder **8 níveis** de profundidade, **256 blocos únicos**, **512 visitas** de travessia, **4,5 MiB** lógicos ou ao detectar qualquer bloco órfão (fora o Bloco 0 no Perfil B).
- [ ] **C3.19 — *Peer scoring* local e privado:** penaliza corrupção de hash, DAG-Bombs, *Ghost CIDs*, rajadas recorrentes e divergência de frescor (anti-*Eclipse*), com decaimento gradual para falhas leves.
- [ ] **C3.20 — GC atômico *Add-Before-Drop* e soberania local (`purge` + *denylist*):** referências indexadas por `genesis_id` imutável, commits *Add-Before-Drop* ignorando `prev_cid`, visitas efêmeras sem *seeding* por padrão e comando **`purge`** com remoção imediata e *denylist* unificada (Helia, Relay Nostr embarcado e Orquestrador/Espelhamento) consultada no Passo 3.
- [ ] **C3.21 — Custódia estrita no Modo Publicador Autorizado (M5):** perfis comunitários operam exclusivamente em **Modo Zero-Chave**; quando M5 é habilitado por *opt-in* no Nó Pessoal Auto-Hospedado, gera e armazena **exclusivamente sua própria `op_key` local** (modelo CSR/TUF em diretório restrito por `genesis_id`, sem *fingerprinting* de hardware, proibição absoluta de chaves de `root_keys` ou envio de chave privada ao servidor), respeitando cadência de 10 minutos, piso monotônico de `created_at` e remoção de EXIF/XMP.

## 6. Camada 4 (L4) — Contrato Semântico e Nível 1 (Ref. [Parte 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md))

- [ ] **C4.1 — Manifesto único na raiz (`manifest.json`):** existe uma única vez diretamente sob `PageRootCID` (nunca duplicado em `theme/`), contendo `v`, `d`, atestado cruzado agnóstico (`genesis_id`, `epoch`, `seq_counter`), `prev_cid` informativo e `infra_hints` opcional.
- [ ] **C4.2 — Conferência integral do atestado cruzado:** o Motor Zero-Trust rejeita (`REJECT`) qualquer página cujo `manifest.json` divirja em `genesis_id`, `epoch`, `seq_counter` ou `d` frente ao ponteiro de controle e ao `notfeed-auth/3` vigente.
- [ ] **C4.3 — Contrato `content.json` (`notfeed-content/1`):** atua como fonte única de verdade semântica em texto puro UTF-8, aceita no máximo **256 blocos** com `id` único restritos aos cinco tipos normativos (`text`, `feed`, `link`, `identity`, `page_ref`) e ignora silenciosamente chaves desconhecidas em `extensions`.
- [ ] **C4.4 — Longevidade agnóstica de `page_ref`:** todo bloco `page_ref` ancora-se obrigatoriamente no `genesis_id` acompanhado das dicas estáveis dos canais raiz declarados pela página de destino (jamais `op_key` efêmera).
- [ ] **C4.5 — Destinos seguros e anti-SSRF:** esquemas permitidos limitam-se a `https`, `gemini`, `rss`, `atom` e `nostr`; esquemas executáveis/locais (`javascript:`, `data:`, `file:`, `blob:`, `vbscript:`) e endereços privados, `localhost`, *loopback* ou metadados de nuvem são rejeitados.
- [ ] **C4.6 — Privacidade passiva (*No Auto-Fetch*):** abrir, sincronizar ou manter em cache uma página **nunca** dispara requisições automáticas para feeds, links, perfis ou `page_ref` declarados no `content.json`; toda conexão externa exige ação explícita do usuário.
- [ ] **C4.7 — Orçamento e degradação graciosa do Nível 1:** o tamanho combinado de `manifest.json` + `content.json` respeita o limite rígido de **256 KiB** (aviso no editor acima de **32 KiB**), e o cliente renderiza integralmente o Nível 1 com estilo nativo seguro na ausência ou descarte do Nível 2.

## 7. Camada 5 (L5) — Apresentação Segura, Mídia e Isolamento (Ref. [Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md))

- [ ] **C5.1 — Subárvore opcional `theme/`:** aceita exclusivamente `theme/index.html`, `theme/style.css` opcional (0 bytes quando usa o estilo padrão do app) e imagens permitidas em `theme/media/`; qualquer arquivo arbitrário ou manifesto duplicado aciona `DEGRADE_TO_TIER1`.
- [ ] **C5.2 — Slots anti-spoofing (`data-nf-block`):** blocos acionáveis e destinos externos são injetados exclusivamente pelo aplicativo a partir do `content.json` validado; âncoras `<a>` no HTML aceitam apenas fragmentos internos da própria página; blocos do `content.json` sem *slot* são exibidos automaticamente em rodapé padrão seguro.
- [ ] **C5.3 — Allowlist fechada de HTML5:** proibição absoluta de JavaScript, `<script>`, manipuladores `on*`, `<iframe>`, `<object>`, `<embed>`, formulários, `<meta>`/`<base>`/`<link>` externos, atributos/blocos `style` inline e `<svg>`.
- [ ] **C5.4 — Allowlist fechada de CSS:** proibição total de `@import`, fontes remotas, URLs externas ou `data:`; admite apenas referências relativas a imagens validadas em `theme/media/` e restringe filtros/animações abusivos para GPU e sobreposição do cromo (*UI redressing*).
- [ ] **C5.5 — Proibição absoluta de SVG:** nenhuma forma de SVG (arquivo `.svg`, tag inline ou `image/svg+xml`) é aceita em qualquer camada da página.
- [ ] **C5.6 — Política estrita de mídia (AVIF e WebP estáticos):** aceita exclusivamente **AVIF estático** e **WebP estático** (quadro único), verificados por *magic bytes* e cabeçalho real, com checagem **pré-alocação de memória** limitando a **2048 px por eixo** e **4 MP totais**, máximo de **24 imagens**, **512 KiB/imagem**, **4 MiB totais** e remoção obrigatória de EXIF/XMP na publicação.
- [ ] **C5.7 — Isolamento de renderização sem IPC:** o Nível 2 executa em *sandbox* de origem opaca sem acesso a IPC, sistema de arquivos, chaves criptográficas ou rede; o cromo de segurança (`genesis_id`, alertas de quarentena/governança, aviso de `DEGRADE_TO_TIER1` e protocolo real de destinos) é renderizado fora do alcance da página.
- [ ] **C5.8 — Adaptadores externos sob consentimento:** adaptadores de consumo (`rss`, `atom`, `https`, `gemini`, `nostr` e futura rede de posts) só iniciam rede mediante clique ou inscrição explícita do usuário.

## 8. Matriz de Aplicabilidade por Perfil de Implementação

A matriz indica quais blocos de requisitos são obrigatórios (**OBRIG.**), opcionais (**OPC.**), condicionais (**COND.**) ou não aplicáveis (**N/A**) conforme o papel de cada software no ecossistema notfeed:

| Bloco de Requisitos | App Publicador | Cliente Desktop | Cliente Web / PWA | Cliente Mobile | Nó Comunitário Unificado `Node.js + (Helia + Nostr)` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **C0 (5 Camadas e Fronteiras)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. | OBRIG. |
| **C1.1 (*Seeder #0* / Publicação)** | OBRIG. | OPC. *(se publicar)* | OPC. *(efêmero)* | N/A *(salvo opt-in)* | COND. *(se M5 ativo)* |
| **C1.2–C1.9 (Transporte, `.car`, Cascata)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(Mobile condicional)* | OBRIG. *(M1: Relay v2 + HTTP path-based)* |
| **C1.10 (Espelhamento Blossom/HTTP — M4)** | OPC. | N/A | N/A | N/A | COND. *(OBRIG. em Arquivista)* |
| **C2.1–C2.2 (Canais Plugáveis + Piso `created_at`)** | OBRIG. *(emite piso)* | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(M1 + M2)* |
| **C2.3 (Delegated Routing HTTP v1)** | OPC. | OPC. | **OBRIG.** | **OBRIG.** | **OBRIG.** *(servidor delegado)* |
| **C2.4 (*Reprovide* de raízes IPNS frias)** | OBRIG. *(Validity 10a)* | OBRIG. *(opt-in)* | N/A | N/A | **OBRIG.** *(M3, perfis com pin)* |
| **C2.5–C2.11 (Disjuntor, M2/M3, Diretórios, `infra_hints`)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(anuncia perfil + serviços)* |
| **C3.1–C3.6 (`notfeed-auth/3`, `2 ≤ M < N ≤ 5`, Entropia, CSR/TUF, `genesis_id`)** | OBRIG. *(gera/emite offline)* | OBRIG. *(valida)* | OBRIG. *(valida)* | OBRIG. *(valida)* | OBRIG. *(valida)* |
| **C3.7–C3.15 (CID, `seq_counter`, 10m/6h/24h, Bypass 2/7d)** | OBRIG. *(trava 10m + rascunho)* | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(enforça 10/6h → 24h)* |
| **C3.16–C3.20 (Quarentena, DAG-Bomb, GC, `purge`)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(unificado em M1/M2/M3)* |
| **C3.21 (Custódia M5 / Modo Zero-Chave)** | N/A | N/A | N/A | N/A | **OBRIG.** *(Zero-Chave comunitário; CSR/TUF em M5)* |
| **C4 (Nível 1, `manifest.json`, `content.json`, *No Auto-Fetch*)** | OBRIG. *(gera e valida)* | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(valida N1 antes de pinar)* |
| **C5 (Nível 2, *Slots*, HTML/CSS, AVIF/WebP, Sandbox)** | OBRIG. *(remove EXIF + valida)* | OBRIG. | OBRIG. | OBRIG. | OPC. *(valida orçamento/mídia ao pinar N2)* |

## 9. Tabela de Conferência Rápida — Constantes, Governança e Orçamentos (v1.2.2)

| Parâmetro Normativo | Valor Exato na v1.2.2 | Referência |
| :--- | :--- | :--- |
| **Esquema de Autoridade** | `notfeed-auth/3` (Bloco Governança L3 + `channels` / `op_bindings` L2) | [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) |
| **Invariante de Quórum Offline** | **`2 ≤ M < N ≤ 5`** (piso mínimo `2-de-3`; `1-de-N` e `M = N` sofrem `REJECT` duro) | [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) |
| **Entropia e Custódia das Raízes** | Entropia independente obrigatória por chave em `root_keys` (proibida *seed* BIP-39 compartilhada / HKDF); Chaves em Uso + Chaves Reserva offline | [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) |
| **Delegação de `op_key`** | Geração local aleatória (CSR/TUF + `PoP`); chave privada intransferível; proibido *fingerprinting* físico de hardware | [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) |
| **Cálculo de `genesis_id`** | `SHA-512(root_keys_0, threshold_0, d)` — imutável e agnóstico a transporte | [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) |
| **Allowlist de *Multihash* (CIDv1)** | `sha2-256` (padrão) e `sha3-512` (opcional) — homogêneo por versão | [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Espaço de `seq_counter`** | Inteiro positivo de 32 bits (`1` a `4.294.967.295`), reiniciado por `epoch` | [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Tupla de ordenação exclusiva** | `(epoch, seq_counter, PageRootCID)` | [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Cadência base (`TICK_SECONDS`)** | `600 segundos` (**10 minutos**) — horizonte teórico ~81.660 anos | [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Disjuntor da Rede Rápida** | 2 versões distintas em < 10 min → pausa *push* 10 min + reconciliação por topologia (IPNS ou *pull* disjunto; inativo em Somente IPNS) | [Partes 3](03-rfc-001-b-plano-de-controle-e-descoberta.md) e [5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Microjanela de *Coalescing*** | `2 a 3 segundos` (+ isenção na carga inicial) | [Partes 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) e [6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md) |
| **Folga mínima de saltos (`BASE_FLOOR`)** | `10 versões` | [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Folga de *Clock Skew* no teto absoluto** | `7 dias` (`1.008 ticks` de 10 min) | [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Janela Anti-Spam → Cooldown** | Máximo `10 versões` inéditas em `6 horas` (`21.600 s`) → bloqueio de `24 horas` (`86.400 s`) | [Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Orçamento `AUTHORITY_BYPASS`** | Máximo `2 rotações` de `epoch` por janela deslizante de `7 dias` por `genesis_id` | [Partes 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) e [5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) |
| **Validade de raízes IPNS frias** | Referência de `10 anos` + *reprovide* colaborativo sem chave privada | [Parte 3](03-rfc-001-b-plano-de-controle-e-descoberta.md) |
| **Limites de `infra_hints`** | Máximo `3 relays Nostr` + `3 nós comunitários` (fallback secundário, zero IPs privados) | [Partes 3](03-rfc-001-b-plano-de-controle-e-descoberta.md) e [7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md) |
| **Orçamento Nível 1 (`manifest` + `content`)** | Recomendado até `32 KiB` / Limite rígido `256 KiB` / Máximo `256 blocos` | [Parte 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md) |
| **Orçamento Layout Nível 2 (HTML + CSS)** | Recomendado até `64 KiB` (`0 B` se padrão) / Limite rígido `256 KiB` | [Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md) |
| **Orçamento Mídia Nível 2 (AVIF/WebP estático)** | Recomendado `512 KiB` (`128 KiB/img`) / Rígido `4 MiB` (`512 KiB/img`) / `2048 px` / `4 MP` / `24 imgs` | [Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md) |
| **Total lógico / Snapshot `.car`** | Lógico: `608 KiB` rec. / `4,5 MiB` rígido · `.car`: `640 KiB` rec. / `5 MiB` rígido | [Partes 2](02-rfc-001-a-plano-de-dados-e-topologia.md) e [8](08-rfc-003-b-apresentacao-segura-nivel-2.md) |
| **Limites estruturais anti-DAG-Bomb** | Recomendado `4 níveis` / `64 blocos` · Rígido `8 níveis` / `256 blocos únicos` / `512 visitas` / `0 órfãos` | [Parte 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md) |

## 10. Declaração de Encerramento da Especificação (v1.2.2)

Com esta **Parte 11**, a documentação normativa completa da **Arquitetura de Distribuição de Páginas do notfeed (v1.2.2)** encontra-se consolidada em onze documentos normativos ([01](01-visao-geral-e-modelo-em-camadas.md) a [11](11-checklist-mestre-de-conformidade.md)) acompanhados de três anexos operacionais ([12](12-roteiro-testes-conformidade-e-red-team.md), [13](13-plano-aceitacao-servidores-comunitarios.md) e [14](14-guia-dimensionamento-operadores-no-unificado.md)). Todas as invariantes criptográficas, o Modelo em Ampulheta completo, o Nó Comunitário Unificado, os diagramas Mermaid e os critérios de conformidade estão sincronizados entre as cinco camadas.
