# Parte 9 de 11 — Avaliação de Segurança, Modelo de Ameaças e Matriz de Rastreabilidade *Red Team*

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `09-avaliacao-de-seguranca-e-modelo-de-ameacas.md`
> - **Camadas Cobertas:** Transversal (L1 a L5 — Auditoria Integral da Pilha)
> - **Status:** Normativo — Avaliação de Segurança e Rastreabilidade Arquitetural
> - **Escopo:** Perfil de adversários, invariantes de segurança verificáveis, matriz completa de rastreabilidade Ameaça × Camada × Mecanismo de Defesa, análise de falhas compostas, fronteiras conscientes de risco residual e caminhos limpos de evolução sem ruptura.

## 1. Escopo e Metodologia de Avaliação Adversarial

Esta avaliação consolida o modelo de ameaças da **Arquitetura de Distribuição de Páginas (v1.2.2)** sob premissa estrita de ambiente hostil (*Zero-Trust*): presume-se que qualquer relay Nostr, nó DHT, servidor comunitário, espelho HTTP/Blossom, par WebRTC ou autor remoto pode agir de forma maliciosa, conluiada ou defeituosa.

A análise adversarial (*red team*) organiza-se em quatro eixos críticos:

1. **Integridade de identidade e governança:** sequestro de página, comprometimento parcial de raízes, perda acidental de backups, abuso de privilégios de recuperação (`AUTHORITY_BYPASS`) e quebra de linhagem após substituições atômicas de raízes ou migrações de canais.
2. **Disponibilidade e resistência à censura:** *Batch Replay DoS*, ataques *Eclipse*/Sybil na DHT, amplificação por *Ghost CIDs*, exaustão de contador e apagões parciais de rede.
3. **Contenção de recursos na malha comunitária:** dreno de disco, banda, CPU e bateria em Nós Comunitários Unificados `Node.js + (Helia + Nostr)` e dispositivos móveis.
4. **Privacidade passiva e isolamento do cliente:** vazamento de endereço IP na leitura, falsificação visual (*spoofing*), execução de código, bombas de descompressão e fuga de *sandbox*.

## 2. Modelo de Adversários (Perfil de Ameaças)

A arquitetura é dimensionada para resistir às seguintes classes de adversários, atuando isoladamente ou em combinação:

| Código | Classe de Adversário | Capacidades Assumidas | Objetivo Principal |
| :--- | :--- | :--- | :--- |
| **A1** | **Observador de Rede Passivo** | Monitora tráfego de rede local, provedor de internet ou *crawlers* públicos na Amino DHT. | Correlacionar endereços IP de leitores a páginas visitadas ou identificar padrões de leitura. |
| **A2** | **Relay Nostr ou Servidor HTTP/Blossom Hostil** | Retém, reordena, omite, atrasa, acumula e dispara eventos antigos em rajada; pode tentar servir bytes corrompidos ou blocos órfãos. | Censurar páginas, forjar *rollback*, disparar falsos bloqueios anti-spam contra autores honestos ou corromper caches. |
| **A3** | **Censor de DHT / Atacante Sybil** | Opera dezenas ou centenas de nós Kademlia posicionados próximos a identificadores-alvo na distância XOR ou bloqueia protocolos específicos na fronteira da rede. | Executar *Eclipse Attack* sobre raízes IPNS em uso ou `op_key` IPNS, devolver 404 persistente ou congelar leitores em versões obsoletas. |
| **A4** | **Par P2P Malicioso (BitSwap / WebRTC)** | Envia blocos adulterados, árvores Merkle-DAG degeneradas (*DAG-Bombs*), arquivos `.car` inflados ou inunda circuitos de relay. | Esgotar CPU, memória RAM, disco ou largura de banda de clientes e nós comunitários. |
| **A5** | **Invasor com `op_key` Roubada (Dispositivo Diário ou Servidor M5)** | Controla um dispositivo cotidiano do autor ou um Nó Pessoal Auto-Hospedado com M5 ativo durante a `epoch` vigente; assina ponteiros válidos em `op_bindings`, mas **não possui** chaves de `root_keys`. | Desfigurar a página, esgotar o espaço do `seq_counter`, provocar bloqueio de 24h via spam, envenenar o GC ou lançar *Ghost CIDs*. |
| **A6** | **Invasor com Menos de `M` Chaves Raiz Comprometidas** | Obteve acesso indevido a até `M - 1` chaves de `root_keys` isoladamente (por exemplo, 1 chave em um arranjo `2-de-3`), sem atingir o limiar `M ≥ 2`. | Tentar sequestrar silenciosamente a identidade raiz, expulsar outras chaves, rebaixar `threshold` ou rotacionar a página sem quórum. |
| **A7** | **Autor Malicioso (Controla Quórum Válido `≥ M` de `root_keys`)** | Assina qualquer documento `notfeed-auth/3` e página válida sob identidade legítima com intenção abusiva. | Drenar nós comunitários rotacionando épocas em *loop*, rastrear IP de leitores, executar XSS/SVG no cliente ou enganar usuários via *spoofing* de links. |
| **A8** | **Intermediário Físico / Offline Hostil** | Entrega pacotes `.car` Perfil B alterados, desatualizados ou construídos maliciosamente via Bluetooth, USB ou mensageiros. | Induzir *rollback*, injetar dados órfãos ou contornar verificações na ausência de internet. |

## 3. Garantias Estruturais de Segurança da v1.2.2

O cumprimento normativo das Partes 1 a 8 assegura sete propriedades de segurança verificáveis:

1. **Autenticidade de Raiz, Resistência a Roubo e Resistência a Perda:** nenhuma atualização operacional é aceita sem delegação local CSR/TUF vigente em `notfeed-auth/3`; nenhuma transição de governança ocorre sem quórum offline `2 ≤ M < N ≤ 5` (piso mínimo `2-de-3`, com entropia independente obrigatória e substituição atômica mantendo `M < N`), protegendo simultaneamente contra roubo de 1 chave (`M ≥ 2`) e perda definitiva de 1 backup (`N - M ≥ 1`).
2. **Convergência Monotônica e Anti-*Rollback*:** a tupla `(epoch, seq_counter, PageRootCID)` impede retrocessos de estado em qualquer combinação de canais, mesmo sob atraso de propagação do IPNS ou recebimento de pacotes `.car` antigos.
3. **Disponibilidade Ortogonal e Canais Plugáveis:** o transporte `1-de-K` dos documentos `notfeed-auth/3`, a independência entre L3 e L2 (IPNS + Nostr, Somente IPNS, Somente Nostr ou multi-canal), o Nó Comunitário Unificado `Node.js + (Helia + Nostr)` com separação estrita mediada por L3, os diretórios multi-curados e o `.car` Perfil B eliminam pontos únicos de bloqueio.
4. **Contenção Matemática e Operacional de Recursos:** tetos de ticks de 10 minutos, disjuntor de 10 minutos por topologia, janela anti-spam de `10 em 6h → 24h`, orçamento de 2 rotações em 7 dias, cache negativo para *Ghost CIDs*, limites anti-DAG-Bomb e GC *Add-Before-Drop* sem seguimento de `prev_cid` limitam o dano de qualquer invasor ou autor abusivo.
5. **Privacidade Passiva na Leitura:** a ausência de URLs externas em HTML/CSS, a proibição de *auto-fetch* no `content.json` e o confinamento de `infra_hints` a fallback secundário impedem que a simples abertura de uma página revele o IP do leitor ao autor.
6. **Apresentação Sem Execução e Sem *Spoofing*:** o modelo de *slots* `data-nf-block`, allowlists fechadas de HTML5/CSS, proibição total de JavaScript e SVG, mídia restrita a AVIF/WebP estáticos com checagem pré-alocação e renderização sem IPC mantêm a superfície de ataque no cliente drasticamente reduzida.
7. **Soberania Irrestrita do Usuário e do Operador:** consentimento granular (zero *seeding* automático em visitas efêmeras ou em Mobile fora de Wi-Fi/energia), Modo Zero-Chave obrigatório nos perfis comunitários do Nó Unificado e comando `purge` com *denylist* unificada ancorada no `genesis_id` imutável garantem controle total sobre o próprio dispositivo e servidor.

## 4. Matriz Completa de Rastreabilidade: Ameaças × Camada × Defesa (*Red Team*)

A matriz abaixo rastreia cada vetor de ataque até a classe de adversário, a camada exata onde a defesa atua e o mecanismo normativo que o neutraliza.

### 4.1 Ameaças de Identidade, Governança e Ordenação

| # | Vetor de Ataque | Adversário | Camada(s) | Mecanismo Normativo de Neutralização (v1.2.2) |
| :--- | :--- | :--- | :--- | :--- |
| **T01** | **Roubo de dispositivo diário ou invasão de servidor M5 (`op_key` comprometida)** | A5 | L3 | Separação em dois níveis + delegação local CSR/TUF ([Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md)): `root_keys` permanecem 100% offline; `op_key` nasce aleatória no host (sem derivação das raízes e sem envio por rede); emissão offline de `notfeed-auth/3` (`epoch + 1`) sob quórum `2 ≤ M < N ≤ 5` revoga imediatamente a `op_key` exposta sem perder `genesis_id` nem seguidores. |
| **T02** | **Sequestro unilateral por vazamento de `< M` chaves raiz ou rebaixamento de quórum** | A6 | L3 | Invariante rígida **`2 ≤ M < N ≤ 5`** com entropia independente obrigatória ([Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md)): tentativa com `< M` assinaturas sofre rejeição *fail-closed*, congela atualizações automáticas e exibe alerta crítico; tentativa de configurar/migrar para `M < 2` ou `M ≥ N` (`2-de-2`, `3-de-3` etc.) sofre `REJECT` duro; a chave comprometida é expulsa atomicamente em uma única `epoch` usando as chaves restantes (incluindo Chave Reserva offline) + `PoP` da substituta. |
| **T03** | **Loop infinito de `AUTHORITY_BYPASS` para zerar bloqueio de 24h** | A7 | L3 | Orçamento dedicado de governança ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)): no máximo **2 rotações de `epoch` por janela deslizante de 7 dias** por `genesis_id` têm privilégio de limpar pausas e bloqueios ativos; da 3ª em diante, o privilégio é suspenso. |
| **T04** | **Perda de histórico, perda de backup ou quebra de GC após migrações sucessivas** | A2, A8 / Falha | L3, L4 | Folga obrigatória de contingência (`N - M ≥ 1` via Chaves Reserva offline) garante recuperação atômica na perda de 1 backup + **`genesis_id` imutável agnóstico** (`SHA-512(root_keys_0, threshold_0, d)`) como chave eterna de GC/anti-rollback/*denylist* + **`migration_chain`** embutida em `notfeed-auth/3` + `page_ref` ancorado em `genesis_id` e dicas estáveis de canais raiz ([Partes 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) e [7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md)). |
| **T05** | **Exaustão do espaço de `seq_counter` (salto para `4.294.967.295`)** | A5 | L3 | Teto absoluto ancorado em `epoch_started_at` (selado pelo quórum frio em ticks de 10 min, horizonte de ~81.660 anos) com `REJECT` duro além da folga de 7 dias + teto relativo dinâmico com quarentena visual ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)). |
| **T06** | **Falsa rejeição dura por relógio desregulado sem NTP (*Clock Skew*)** | Falha ambiental | L2, L3 | Ordenação baseada em `seq_counter` inteiro (não em relógio) + piso monotônico de `created_at` no publicador Nostr + **folga de 7 dias (`1.008 ticks`)** no teto absoluto desviando desvios moderados para `QUARANTINE_VISUAL` com alerta de relógio ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)). |
| **T07** | **Ataque de *Rollback* (servir versão antiga legítima)** | A2, A3, A8 | L3 | Regra estrita de monotonicidade `(epoch, seq_counter, PageRootCID)` no Motor Zero-Trust ([Partes 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) e [6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md)), mantendo a versão local superior inclusive quando o IPNS está em atraso de propagação ou um `.car` antigo é importado. |
| **T08** | **Enxertia de blocos válidos de outra página ou época** | A2, A4, A5 | L3, L4 | Atestado cruzado obrigatório no `manifest.json` (`genesis_id`, `epoch`, `seq_counter` e `d`) validado no Passo 9 do pipeline contra o ponteiro assinado e o `notfeed-auth/3` ativo ([Partes 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md) e [7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md)). |
| **T09** | **Fraude de *downgrade* ou mistura de hashes na árvore** | A4, A5 | L3 | Allowlist fechada (`sha2-256` padrão e `sha3-512` opcional) verificada antes do download + obrigatoriedade de **homogeneidade de algoritmo** em todos os blocos da árvore sob `PageRootCID` ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)). |

### 4.2 Ameaças de Controle, Rede, Censura e Disponibilidade

| # | Vetor de Ataque | Adversário | Camada(s) | Mecanismo Normativo de Neutralização (v1.2.2) |
| :--- | :--- | :--- | :--- | :--- |
| **T10** | **Auto-censura por *Batch Replay DoS* (relay dispara histórico em lote)** | A2 | L2, L3 | Dupla blindagem coordenada ([Partes 3](03-rfc-001-b-plano-de-controle-e-descoberta.md) e [5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)): **Disjuntor da Rede Rápida por topologia** (2ª versão distinta em < 10 min pausa *push* por 10 min e reconcilia via IPNS em páginas duplas ou *pull* + *coalescing* em conjuntos disjuntos de relays e URL `.car` Perfil B em páginas Somente Nostr) + **Consolidação em lote (*coalescing*)** de 2–3 segundos e isenção na carga inicial. |
| **T11** | **Enquadramento de autor inocente por *rebroadcast* repetido** | A2, A4 | L3 | Deduplicação estrita no Passo 5 ([Partes 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) e [6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md)): apenas versões com `seq_counter` estritamente inédito e superior incrementam a janela deslizante de 6 horas (medida no relógio monotônico local). |
| **T12** | **Inundação de spam contínuo por cliente modificado** | A5, A7 | L1, L2, L3 | Macro-proteção anti-spam ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)): 11ª atualização distinta em 6 horas aciona **bloqueio operacional de 24 horas** (congela pin, *seeding*, *rebroadcast*, relay Nostr embarcado, M4 e Nível 2) + disciplina de 10 min na redistribuição e orquestração. |
| **T13** | ***Eclipse Attack* / Nós Sybil capturando IPNS** | A3 | L2, L3 | IPNS na **Amino DHT global** (`/ipfs/kad/1.0.0`) + consultas por caminhos disjuntos + cruzamento de múltiplas vizinhanças XOR (em Somente IPNS) + cruzamento HTTP via diretórios comunitários + WebRTC *ctrl-sync* + penalidade de *peer scoring* por divergência de frescor ([Partes 3](03-rfc-001-b-plano-de-controle-e-descoberta.md) e [6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md)). |
| **T14** | **Expiração de raízes IPNS frias na DHT durante apagão do Nostr** | A3 / Falha | L2 | Validade estendida (referência de **10 anos**) nos registros de raízes IPNS em uso + ***reprovide* colaborativo sem chave privada** por Desktops e pelo Orquestrador Interno (M3) dos Nós Comunitários Unificados; obsolescência determinada apenas por `epoch` maior ([Parte 3](03-rfc-001-b-plano-de-controle-e-descoberta.md)). |
| **T15** | **Bloqueio ou sequestro de lista fixa de infraestrutura** | A2, A3 | L2 | Descoberta dinâmica em 3 camadas ([Parte 3](03-rfc-001-b-plano-de-controle-e-descoberta.md)): múltiplos diretórios comunitários independentes (IPNS + Nostr) sob multi-curadoria do usuário com sondagem local, caráter estritamente consultivo (zero autoridade criptográfica) e perfis/serviços modulares declarados. |
| **T16** | **Amplificação de *timeouts* via *Ghost CIDs*** | A5, A7 | L1, L3 | Cache negativo temporário com *backoff* exponencial para CIDs irrecuperáveis + cota local de falhas de resolução por `genesis_id`, preservando o último cache válido ([Partes 2](02-rfc-001-a-plano-de-dados-e-topologia.md) e [5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)). |
| **T17** | **Exaustão de banda em Circuit Relay voluntário** | A4 | L1 | Limites rígidos de largura de banda por circuito, duração máxima de sessão e número de reservas no Circuit Relay v2 dos Nós Comunitários Unificados `Node.js + (Helia + Nostr)` + queda imediata para HTTP `?tier=1` ([Parte 2](02-rfc-001-a-plano-de-dados-e-topologia.md)). |

### 4.3 Ameaças de Armazenamento, Privacidade e Renderização no Cliente

| # | Vetor de Ataque | Adversário | Camada(s) | Mecanismo Normativo de Neutralização (v1.2.2) |
| :--- | :--- | :--- | :--- | :--- |
| **T18** | **Envenenamento de disco no GC via cadeias forjadas de `prev_cid`** | A5, A7 | L3, L4 | `prev_cid` tratado estritamente como metadado informativo para o editor ([Partes 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md) e [7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md)); o Garbage Collector **nunca** baixa nem mantém *refcount* para blocos históricos de `prev_cid`, comitando atomicamente *Add-Before-Drop* apenas para a versão ativa. |
| **T19** | **Exaustão de CPU/RAM/disco por *DAG-Bomb* ou blocos órfãos** | A4, A7, A8 | L1, L3 | Limites rígidos em quarentena ([Partes 2](02-rfc-001-a-plano-de-dados-e-topologia.md) e [6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md)): teto de **5 MiB** para `.car`, **4,5 MiB** lógicos, **8 níveis**, **256 blocos únicos**, **512 visitas** e proibição de blocos órfãos (exceto Bloco 0 no Perfil B), com `REJECT` e banimento imediato no *peer scoring*. |
| **T20** | **Rastreamento de IP do leitor pelo autor via infraestrutura ou conteúdo** | A1, A7 | L2, L4, L5 | Tripla barreira de privacidade passiva: `infra_hints` restrito a **fallback secundário** isolado por página (máx. 3 relays / 3 nós comunitários, sem IPs privados); regra ***No Auto-Fetch*** no `content.json`; proibição total de URLs externas, `@import` e fontes remotas em HTML/CSS ([Partes 3](03-rfc-001-b-plano-de-controle-e-descoberta.md), [7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md) e [8](08-rfc-003-b-apresentacao-segura-nivel-2.md)). |
| **T21** | **SSRF e varredura de rede local do usuário** | A7 | L2, L4 | Bloqueio obrigatório de `localhost`, *loopback*, faixas privadas (RFC 1918 / IPv6 ULA), *link-local* e metadados de nuvem tanto em `infra_hints` quanto em todos os destinos de `content.json` ([Partes 3](03-rfc-001-b-plano-de-controle-e-descoberta.md) e [7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md)). |
| **T22** | **Execução de código (XSS), scripts em SVG ou fuga de *sandbox*** | A7 | L5 | Allowlist fechada de HTML5 sem JavaScript nem elementos ativos, **proibição absoluta de SVG** em todas as formas, isolamento de renderização sem acesso a IPC/arquivos/rede e descarte visual seguro via `DEGRADE_TO_TIER1` ([Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md)). |
| **T23** | **Falsificação de links (*Spoofing*), ocultação de blocos ou *UI Redressing*** | A7 | L4, L5 | Injeção obrigatória pelo aplicativo nos *slots* `data-nf-block` a partir do `content.json`, âncoras HTML restritas a fragmentos internos, renderização automática em rodapé seguro de blocos omitidos e cromo de segurança fora do alcance do CSS da página ([Partes 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md) e [8](08-rfc-003-b-apresentacao-segura-nivel-2.md)). |
| **T24** | **Bomba de descompressão de imagem (*Decompression Bomb*) ou vazamento EXIF** | A7 | L5 | Allowlist exclusiva de **AVIF e WebP estáticos** verificados por *magic bytes*, leitura de dimensões **antes da alocação de memória** (teto **2048 px** por eixo / **4 MP**), máximo de **24 imagens**, **512 KiB/img**, **4 MiB** totais e remoção de EXIF/XMP na publicação ([Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md)). |
| **T25** | **Coerção para armazenar/distribuir conteúdo indesejado ou dreno móvel** | A4, A7 | L1, L3 | Consentimento granular (visita efêmera sem *seeding*, Mobile restrito a opt-in + Wi-Fi + energia) e comando **`purge`** com remoção imediata de blocos e ***denylist* perpétua por `genesis_id`** aplicada de forma unificada em Helia, Relay Nostr embarcado e Orquestrador/Espelhamento ([Partes 2](02-rfc-001-a-plano-de-dados-e-topologia.md) e [6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md)). |

## 5. Análise de Cenários Compostos de Falha (*Multi-Fault*)

A robustez real de uma arquitetura mede-se quando falhas e ataques ocorrem simultaneamente. Quatro cenários críticos validam a coerência entre as cinco camadas da v1.2.2:

### 5.1 Dispositivo Roubado ou Nó Auto-Hospedado Invadido (`op_key`) + Spam de 24h + Recuperação via Quórum `2 ≤ M < N ≤ 5`

- **Sequência adversária:** o invasor rouba o celular do autor (ou compromete um Nó Pessoal Auto-Hospedado com M5 ativo), publica 11 versões pesadas em 10 minutos (tentando disparar o bloqueio de 24h na malha comunitária) e envia `seq_counter = 999.999.999` para tentar esgotar o contador.
- **Comportamento da arquitetura:** o salto absurdo sofre `REJECT` imediato pelo teto absoluto em `epoch_started_at`; nos clientes leitores, a 2ª versão rápida fecha o *push* da Rede Rápida via disjuntor de 10 minutos; nos nós comunitários, a 11ª versão trava a época por 24 horas congelando o disco (e nenhuma página comunitária em modo zero-chave no servidor invadido sofre adulteração). O autor gera nova `op_key` local em dispositivo limpo (CSR/TUF + `PoP`), assina offline `notfeed-auth/3` (`epoch + 1`) com `≥ M` chaves frias independentes de `root_keys` e publica por qualquer canal disponível (`1-de-K`). Por estar na 1ª rotação dentro de 7 dias, o `AUTHORITY_BYPASS` fura imediatamente tanto a pausa de 10 minutos quanto o bloqueio de 24 horas, revoga a `op_key` roubada e restaura a página em minutos sem perda de `genesis_id`.

### 5.2 Apagão Total do Nostr + Usuário Mobile sob CGNAT

- **Sequência adversária:** todos os relays Nostr conhecidos pelo usuário ficam bloqueados ou fora do ar enquanto o leitor navega por rede móvel sob CGNAT.
- **Comportamento da arquitetura:** o cliente Mobile consulta a Rede Lenta Determinística (IPNS na Amino DHT global) por **Delegated Routing HTTP v1** através dos Nós Comunitários Unificados descobertos nos diretórios IPNS, obtém o `notfeed-auth/3` via Chave em Uso IPNS (mantida viva por *reprovide* colaborativo com validade de 10 anos) e o `PageRootCID` via `op_key` IPNS em `op_bindings`, baixa o Nível 1 prioritário (`?tier=1`, até 32 KiB recomendados) por HTTP *path-based* e exibe integralmente a página com degradação graciosa imediata.

### 5.3 Relay Hostil em *Batch Replay* + IPNS Ainda em Propagação (*Lag*)

- **Sequência adversária:** um relay Nostr manipulado dispara `seq = 11` a `20` em 3 segundos para tentar acionar o bloqueio anti-spam contra um autor inocente; no exato momento, a Amino DHT ainda está propagando a versão 11.
- **Comportamento da arquitetura:** na chegada da 2ª versão (`12`), o **Disjuntor da Rede Rápida** corta o *push* do relay por 10 minutos e consulta o IPNS diretamente. Ao receber `11` da rede lenta, o Motor Zero-Trust **recusa *rollback*** pela monotonicidade de `(epoch, seq_counter, PageRootCID)`, mantém `12` validada, contabiliza apenas o evento consolidado (longe do limite de 10 em 6h) e, ao término dos 10 minutos, reconsulta o IPNS convergindo diretamente para `20`.

### 5.4 Leitor Offline por Anos + Duas Substituições Atômicas Sucessivas de Raízes (via Chave Reserva) + Troca de Hash

- **Sequência adversária:** uma página `2-de-3` nasce em `sha2-256` sob `[R1, R2, R3]`; na `epoch = 2`, perde ou revoga `R2` e usa `R1 + R3` (Chave Reserva offline) para substituir atomicamente por `[R1, R2_nova, R3]`; na `epoch = 3`, migra `R1 → R1_nova` com `[R1_nova, R2_nova, R3]` e na `epoch = 4` alterna a árvore para `sha3-512`. Um leitor offline desde a `epoch = 1` recebe um `.car` Perfil B via USB.
- **Comportamento da arquitetura:** o Bloco 0 do Perfil B contém o `notfeed-auth/3` da `epoch = 4` com a `migration_chain` completa. O leitor valida cada elo offline (conferindo `2 ≤ M < N ≤ 5`, `≥ M` assinaturas da época anterior e `PoP` de cada substituta), mantém exatamente o mesmo **`genesis_id`** imutável no GC, descarta qualquer artefato assinado pelas raízes expulsas, valida a nova árvore homogênea em `sha3-512`, aplica o commit *Add-Before-Drop* (recolhendo automaticamente os antigos blocos `sha2-256`) e preserva intacta toda a continuidade da identidade.

## 6. Fronteiras Conscientes e Premissas de Risco Residual (v1.2.2)

Nenhuma arquitetura distribuída oferece segurança absoluta sem custos proibitivos. A especificação v1.2.2 assume explicitamente oito fronteiras conscientes, que devem ser comunicadas com transparência a operadores e usuários:

1. **Fronteira física de custódia sob `2 ≤ M < N ≤ 5`:** a perda definitiva de identidade causada pelo extravio de um único backup é eliminada por construção. No padrão mínimo **`2-de-3`**, o sistema resiste tanto ao comprometimento de 1 chave quanto à perda definitiva de 1 backup; a fronteira residual desloca-se para o **comprometimento simultâneo de `M` chaves distintas (mínimo 2)** ou a **perda simultânea de `N - M + 1` backups independentes (mínimo 2)**.
2. **Escopo da expulsão de canal comprometido:** uma Chave em Uso expulsa (como uma conta Nostr comprometida) perde 100% da autoridade dentro do protocolo notfeed, mas continua podendo assinar publicações comuns em clientes genéricos fora do ecossistema notfeed.
3. **Fricção inicial assumida:** exigir a geração e a guarda de ao menos **3 backups independentes** na criação da página (ex.: 2 Chaves em Uso + 1 Chave Reserva) é um custo deliberado de *onboarding* assumido em favor da longevidade soberana sem intermediários de recuperação.
4. **TOFU (*Trust On First Use*) no primeiro contato:** pacotes `.car` Perfil B e registros assinados provam integridade criptográfica e continuidade histórica, mas a vinculação inicial entre uma identidade criptográfica (`genesis_id`) e uma pessoa ou organização real depende de confirmação humana fora de banda no primeiro encontro.
5. **Conectividade assimétrica (CGNAT e NAT simétrico):** assume-se que parte significativa dos leitores móveis e residenciais não estabelece túneis WebRTC diretos; a disponibilidade nesses casos apoia-se em Circuit Relay v2 limitado, entrega HTTP *path-based* prioritária de Nível 1 e fallbacks Blossom/HTTP estático.
6. **Volatilidade de cache e visibilidade de IP na Amino DHT pública:** a Amino DHT descarta registros inativos após ~24 a 48 horas (compensado pelo *reprovide* colaborativo contínuo) e consultas DHT diretas a partir de Desktops expõem o endereço IP do nó a *crawlers* públicos (mitigável pelo uso de Delegated Routing HTTP v1 via nós comunitários confiáveis e pelo uso cotidiano da Rede Rápida).
7. **Confiança na integridade do aplicativo local e do sistema operacional:** o Motor Zero-Trust, o isolamento sem IPC, o sanitizador de Nível 2 e o isolamento lógico de armazenamento da `op_key` (sem trava física de hardware) pressupõem que o binário do cliente notfeed e o SO não foram adulterados por malware local; diante de clonagem de disco ou invasão do host, a contenção reside nos limites de cadência/tetos/cooldown e na revogação imediata via `epoch + 1`.
8. **Natureza pública dos metadados de identidade:** páginas notfeed são, por definição, artefatos públicos de descoberta. Chaves públicas, `genesis_id`, número de épocas e eventos de governança em redes abertas são observáveis por terceiros; privacidade de anonimato forte em nível de camada de rede (equivalente a roteamento em cebola) permanece fora do escopo nativo desta arquitetura, podendo ser composta externamente pelo usuário.

## 7. Caminhos Limpos de Evolução (Sem Ruptura)

Graças ao **Modelo em Ampulheta ([Parte 1](01-visao-geral-e-modelo-em-camadas.md))**, futuras respostas a mudanças ambientais ou criptográficas encaixam-se em camadas delimitadas sem exigir reinicialização da rede nem perda de identidades:

| Evolução Futura Prevista | Camada Impactada | Mecanismo de Transição Sem Ruptura |
| :--- | :--- | :--- |
| **Acoplamento de DHT comunitária paralela** (ex.: `/notfeed/kad/1.0.0`) ou novos canais de descoberta/transporte | **L1 e L2** | Adição de novo produtor de candidatos e blocos abaixo da Cintura Estreita, declarado via `channels` em `notfeed-auth/3`; L3, L4 e L5 permanecem 100% inalteradas. |
| **Migração generalizada de `sha2-256` para `sha3-512`** | **L3** | Já prevista na allowlist fechada; ocorre por página ao publicar `seq_counter + 1`, preservando `genesis_id` e hospedagem Blossom. |
| **Introdução de chaves e assinaturas pós-quânticas** | **L3** | Incorporadas na allowlist de algoritmos de `root_keys` em `notfeed-auth/3` e adotadas por substituição atômica na `migration_chain` sob quórum `2 ≤ M < N ≤ 5`, preservando integralmente o `genesis_id` histórico. |
| **Integração da Rede de Distribuição de Notificações e Posts** | **L4 e L5** | Declarada via campo reservado `extensions` no `content.json` (L4) e consumida por novo adaptador sob consentimento na Camada 5, mantendo as duas redes estruturalmente independentes. |

## 8. Checklist de Auditoria de Segurança (Parte 9)

1. Todos os oito perfis de adversários (A1 a A8) possuem mitigações rastreáveis às camadas exatas da pilha (L1 a L5), sem depender de confiança implícita em relays, nós DHT, servidores comunitários ou autores.
2. Todos os 25 vetores da matriz de rastreabilidade (T01 a T25) — incluindo roubo de `op_key` em dispositivo/M5, comprometimento de `< M` raízes, perda de backup, loop de `AUTHORITY_BYPASS`, *Batch Replay DoS*, expiração de raízes IPNS frias, *clock skew*, *Eclipse*, vazamento de IP por `infra_hints`/*auto-fetch* e amplificação por *Ghost CIDs* — possuem defesas normativas explícitas.
3. Os quatro cenários compostos de falha (*multi-fault*) demonstram degradação controlada sem *rollback*, sem perda de identidade e sem exaustão de recursos da malha comunitária.
4. As oito fronteiras conscientes de risco residual (incluindo a fronteira física `2 ≤ M < N ≤ 5`, escopo da expulsão de canal e fricção de 3 backups) estão documentadas de forma explícita e transparente.
5. Os quatro caminhos de evolução futura preservam integralmente o `genesis_id`, o quórum `2 ≤ M < N ≤ 5` e o contrato das páginas existentes graças ao Modelo em Ampulheta.
