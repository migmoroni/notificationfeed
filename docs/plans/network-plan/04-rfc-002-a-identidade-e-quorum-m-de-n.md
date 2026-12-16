# Parte 4 de 11 — NOTFEED-RFC-002 (Parte A): Identidade Agnóstica a Transporte, Quórum Offline `2 ≤ M < N ≤ 5`, Delegação Local CSR/TUF, `genesis_id` e `migration_chain`

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `04-rfc-002-a-identidade-e-quorum-m-de-n.md`
> - **Identificador Normativo:** NOTFEED-RFC-002 (Parte A)
> - **Camada Coberta:** Camada 3 (L3) — Núcleo Protocolar (*Cintura Estreita*)
> - **Status:** Normativo
> - **Escopo:** Desacoplamento estrutural entre governança (L3) e canais de descoberta (L2), hierarquia de chaves em dois níveis, taxonomia formal de Chaves em Uso vs. Chaves Reserva com entropia independente obrigatória, delegação local de `op_key` (modelo CSR/TUF sem vinculação a hardware), regras de custódia do Módulo Publicador Autorizado (M5), quórum criptográfico offline obrigatório `2 ≤ M < N ≤ 5` (piso `2-de-3`) versus transporte assíncrono `1-de-K`, os três eixos de diversidade, documento de autoridade `notfeed-auth/3`, recuperação atômica e expulsão de chave, *tombstone*, `genesis_id` agnóstico e `migration_chain`.

## 1. Escopo e Posição na Cintura Estreita (Camada 3)

A **Camada 3 (L3)** constitui a cintura estreita invariante da arquitetura. O objeto soberano do notfeed é o **documento IPFS autenticado (`PageRootCID`)**; canais como IPNS, Nostr, `.car`, Blossom, HTTP estático e redes futuras pertencem estritamente à descoberta e ao transporte (Camadas 1 e 2). Esta primeira parte da **NOTFEED-RFC-002** estabelece a raiz criptográfica que define *quem tem autoridade sobre uma página* e *como essa autoridade sobrevive ao tempo, à perda ou roubo de chaves e à evolução de protocolos*.

- **Independência de autoridades centrais:** a identidade de uma página notfeed **NÃO DEVE** depender de registros de domínio (DNS), autoridades certificadoras (CA/TLS), servidores de contas ou diretórios oficiais.
- **Agnosticismo a transporte (desacoplamento L3 ↔ L2):** a existência e a governança de uma identidade **NÃO DEVEM** depender obrigatoriamente de nenhum protocolo de descoberta específico (como Nostr ou IPNS). A validade de uma identidade e de suas transições de governança **DEVE** ser verificável localmente na CPU do leitor com base apenas nos artefatos criptográficos recebidos, independentemente do canal de entrega.
- **Separação entre governança e operação diária:** o modelo criptográfico **DEVE** isolar integralmente o conjunto de chaves mestras frias (`root_keys`, mantidas offline) das credenciais operacionais quentes (`op_key`, geradas localmente nos dispositivos diários ou no Módulo M5 de um nó pessoal auto-hospedado).

## 2. Hierarquia de Chaves em Dois Níveis e Taxonomia das Raízes

Cada página notfeed opera sob dois planos criptográficos estritamente segregados — um conjunto de **chaves mestras frias (`root_keys`)** para governança e um conjunto de **chaves operacionais quentes (`op_key`)** para publicação diária na `epoch` vigente.

| Nível | Chaves | Algoritmos / Curvas | Custódia | Operações Permitidas | Impacto em Caso de Comprometimento ou Perda |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Nível Raiz (Frio)** | Conjunto **`root_keys`** (`3 ≤ N ≤ 5` chaves públicas distintas): **Chaves em Uso** + **Chaves Reserva** | Allowlist fechada: `Ed25519`, `secp256k1` e futuras chaves pós-quânticas | Offline, com **entropia independente** e backups físicos separados; nunca armazenadas nos dispositivos diários nem em servidores. | Exclusivamente assinar documentos de governança **`notfeed-auth/3`** (inauguração, rotação de `op_key`, recuperação atômica / migração e *tombstone*). | Sob `2 ≤ M < N ≤ 5` (piso `2-de-3`): roubo isolado de 1 chave não autoriza transição (`< M` falha); perda isolada de 1 backup permite recuperação atômica pelas chaves restantes (`N - M ≥ 1`). |
| **Nível Operacional (Quente)** | **`op_key`** delegadas em `op_bindings` (uma por canal/dispositivo ativo na `epoch`) | Conforme o canal declarado em `channels` (ex.: `secp256k1` para Nostr, `Ed25519` para IPNS) | Gerada **localmente** no dispositivo diário ou no Módulo M5 de nó pessoal auto-hospedado; chave privada nunca sai do host. | Assinar ponteiros de versão (`seq_counter + PageRootCID`) nos canais declarados em `channels` e em envelopes `.car`. | **Contido à época ativa:** revogado imediatamente pela emissão offline de `epoch + 1` via quórum `2 ≤ M < N ≤ 5` (`AUTHORITY_BYPASS`), sem perda de seguidores nem de `genesis_id`. |

### 2.1 Taxonomia Formal das Raízes: Chaves em Uso vs. Chaves Reserva

Para refletir o papel operacional de cada chave dentro de `root_keys` sem acoplar a Camada 3 a protocolos específicos da Camada 2, toda chave integrante de `root_keys` enquadra-se em uma de duas categorias complementares — ambas mantidas em **custódia fria offline** e geradas com **entropia independente**:

- **Chaves em Uso (Raízes de Canal):** chaves mestras frias associadas a endereços estáveis de descoberta na Camada 2 (por exemplo, `R1` ancorada em IPNS e `R2` ancorada em Nostr, ou duas raízes independentes no mesmo protocolo sobre infraestrutura disjunta).
- **Chaves Reserva (Raízes de Contingência):** chaves mestras frias puras, **sem canal de rede associado**, cuja chave pública já nasce registrada no documento fundador `notfeed-auth/3` e integra o cálculo imutável do `genesis_id`. Elas entram em ação apenas para co-assinar offline a substituição atômica de uma chave em uso (ou outra reserva) perdida ou comprometida, sem jamais precisar acessar a internet.

### 2.2 Regras Normativas da Separação em Dois Níveis

1. **Proibição de uso cotidiano das raízes:** aplicativos publicadores e servidores **NÃO DEVEM** utilizar qualquer chave de `root_keys` para assinar atualizações ordinárias de conteúdo da página, nem manter chaves privadas de `root_keys` residentes em memória ou armazenamento ativo do aplicativo diário ou de servidores.
2. **Desacoplamento entre chave de governança e canal de rede:** uma chave de `root_keys` **PODE** atuar exclusivamente como assinante de governança offline (Chave Reserva), sem manter conta Nostr, registro IPNS ou qualquer presença ativa na Camada 2.
3. **Delegação com escopo de época:** toda chave operacional `op_key` só possui autoridade dentro da `epoch` declarada no documento `notfeed-auth/3` vigente. Ao ser substituída por uma época superior, qualquer assinatura produzida pela `op_key` anterior **DEVE** ser rejeitada pelo Motor Zero-Trust.

## 3. Entropia Independente das Raízes e Delegação Local de `op_key` (CSR / TUF)

A camada de custódia do notfeed adota padrões criptográficos consolidados em produção (entropia independente por raiz e delegação local no modelo CSR/TUF), eliminando pontos únicos de falha ocultos e qualquer tráfego de chaves privadas entre dispositivos.

### 3.1 Entropia Independente Obrigatória em `root_keys`

Para que o quórum `2 ≤ M < N ≤ 5` represente defesa real contra comprometimento ou perda de custódia, cada chave integrante de `root_keys` **DEVE** ser criptograficamente e fisicamente independente das demais:

1. **Proibição de *seed* compartilhada entre raízes:** aplicativos geradores de identidade **NÃO DEVEM** derivar duas ou mais chaves de `root_keys` a partir de uma mesma frase mnemônica BIP-39 ou de um mesmo segredo raiz (por exemplo, via HKDF a partir de uma única *seed*).
2. **Isolamento físico de custódia:** cada chave mestra fria **DEVERIA** possuir seu próprio backup físico independente (cofres, mídias ou locais físicos distintos), garantindo que o comprometimento ou a destruição de um backup não afete as demais chaves do quórum.
3. **Verificação transparente nos leitores:** como a independência de geração ocorre no lado do autor, o Motor Zero-Trust dos clientes leitores exige estritamente que todas as `N` chaves públicas de `root_keys` sejam criptograficamente distintas entre si (sem duplicatas) e pertencentes à allowlist de algoritmos (`Ed25519`, `secp256k1` e futuras chaves pós-quânticas), mantendo verificação agnóstica e determinística.

### 3.2 Delegação Local de `op_key` (Modelo CSR / TUF) e Zero Vinculação a Hardware

O ciclo de vida das chaves operacionais quentes segue rigorosamente o modelo de **geração local e delegação de chave pública**:

1. **Geração local com entropia própria:** cada dispositivo cotidiano do autor — ou o **Módulo Publicador Autorizado (M5)** de um Nó Pessoal Auto-Hospedado `Node.js + (Helia + Nostr)` — **DEVE** gerar localmente seu próprio par operacional aleatório (`op_key`) para a nova `epoch`. É **PROIBIDO** derivar chaves operacionais a partir de chaves de `root_keys`.
2. **Chave privada operacional intransferível:** a chave privada operacional **NÃO DEVE** sair do dispositivo ou servidor onde foi gerada, eliminando qualquer envio de segredos entre a máquina fria e hosts conectados à internet.
3. **Pedido de delegação (apenas chave pública + prova de posse):** o dispositivo quente exporta exclusivamente sua(s) **chave(s) pública(s) operacional(is)** acompanhada(s) de uma **prova criptográfica de posse (*proof of possession* — PoP)**, demonstrando controle sobre a chave privada correspondente sem revelá-la.
4. **Aprovação offline pelo quórum `2 ≤ M < N ≤ 5`:** o autor confere a chave pública recebida e assina o documento `notfeed-auth/3` da nova `epoch` usando pelo menos `M` chaves frias distintas de `root_keys`, selando `epoch`, `epoch_started_at`, `channels`, `op_bindings` e eventual `migration_chain`.
5. **Independência total entre dispositivos e épocas:** como cada `op_key` nasce de entropia aleatória independente, o comprometimento de uma `epoch` não expõe nenhuma informação criptográfica sobre épocas anteriores, épocas futuras ou chaves de `root_keys`.

#### Esclarecimento Normativo sobre Isolamento Local (Zero Vinculação a Hardware)

- **Isolamento lógico, não trava de hardware:** manter a `op_key` local ao dispositivo significa exclusivamente **isolamento de armazenamento local** (a chave privada aleatória é gerada no host e não é exportada nem sincronizada pela rede).
- **Proibição de *fingerprinting* físico:** aplicativos notfeed **NÃO DEVEM** ler, derivar, exigir ou transmitir identificadores físicos de hardware (placa-mãe, número de série de CPU, endereço MAC ou identificadores físicos de dispositivo) para gerar, validar ou assinar com `op_key`.
- **Cofres recomendados por ambiente:** armazenamento no cofre nativo do sistema operacional (*Android Keystore* / *iOS Keychain*, cofre de credenciais no Desktop, `CryptoKey` não-exportável em *IndexedDB* no Web/PWA ou diretório com permissão restrita no Módulo M5 de servidores auto-hospedados). Em caso de clonagem de disco ou invasão do host, a defesa reside na contenção (cadência de 10 min, tetos de `seq_counter`, cooldown de 24h) e na revogação imediata via `epoch + 1` assinada offline pelo quórum `2 ≤ M < N ≤ 5`.

### 3.3 Regras Normativas de Segurança do Modo Publicador Autorizado (M5 no Nó Unificado)

O Módulo Publicador Autorizado (M5) do Nó Comunitário Unificado `Node.js + (Helia + Nostr)` permite que um Nó Pessoal Auto-Hospedado publique páginas 24/7 sob fronteiras rígidas de custódia:

1. **Padrão comunitário estritamente Zero-Chave:** para todas as páginas de terceiros que o servidor apenas fixa, retransmite, faz *reprovide* ou espelha para Blossom/HTTP estático (perfis Ponte Leve, Hub Comunitário e Arquivista), o nó **NÃO DEVE** possuir nem solicitar qualquer chave privada; M5 permanece desabilitado.
2. **Proibição absoluta de chaves de `root_keys` no servidor:** mesmo com M5 habilitado por *opt-in* explícito, o servidor **NÃO DEVE** jamais armazenar, importar, derivar ou manter em memória qualquer chave integrante de `root_keys` (nem frases mnemônicas ou segredos raiz). Toda emissão de `notfeed-auth/3` permanece estritamente offline sob quórum `2 ≤ M < N ≤ 5`.
3. **Provisionamento local CSR/TUF em M5:** o servidor auto-hospedado gera sua própria `op_key` diretamente em diretório com permissão restrita segregado por `genesis_id` (sem *fingerprinting* de hardware) e exibe exclusivamente a chave pública acompanhada de *proof of possession* para autorização offline via `notfeed-auth/3`. O operador **NÃO DEVE** enviar chaves privadas operacionais por SSH, arquivos copiados ou variáveis de ambiente para o servidor.
4. **Contenção do raio de impacto e recuperação limpa:** em caso de invasão ou troca de VPS, nenhuma conta comunitária em modo zero-chave é afetada (leitores rejeitam blocos adulterados via L3) e, nas contas delegadas em M5, o invasor fica confinado à `epoch` vigente — o operador provisiona o novo ambiente, gera nova `op_key` local e emite `notfeed-auth/3` (`epoch + 1`) offline via quórum `2 ≤ M < N ≤ 5` (furando eventual cooldown de 24h via `AUTHORITY_BYPASS` dentro do orçamento de 2/7d).
5. **Obrigações normativas do publicador no servidor:** M5 submete-se integralmente às disciplinas de publicação das Partes 2 a 8:
   - Recusar assinar e publicar versões consecutivas para o mesmo `genesis_id` em menos de **10 minutos (600 segundos)**;
   - Aplicar **piso monotônico de `created_at`** nos relays Nostr ativos (quando Nostr integra `channels`);
   - Construir árvores homogêneas exclusivamente em **`sha2-256`** ou **`sha3-512`**, gravar o mesmo `seq_counter` no `manifest.json` e nos canais ativos, e validar o atestado cruzado;
   - Validar integralmente os orçamentos de Nível 1 (até 256 KiB), Nível 2 (até 4,25 MiB), `.car` (até 5 MiB) e anti-DAG-Bomb, proibir JS/SVG e **remover integralmente metadados EXIF/XMP** de imagens AVIF/WebP estáticas;
   - Submeter a nova versão assinada ao Motor Zero-Trust local antes de distribuí-la aos canais ativos (`Helia`, `Nostr`, `M4`).

## 4. Quórum Criptográfico Offline `2 ≤ M < N ≤ 5` versus Transporte Assíncrono `1-de-K`

O modelo de governança do notfeed separa rigorosamente o **requisito criptográfico offline de emissão** (`2 ≤ M < N ≤ 5`) do **requisito de disponibilidade de rede no transporte** (`1-de-K` assíncrono).

### 4.1 Invariante Obrigatória de Governança (`2 ≤ M < N ≤ 5`)

Todo documento de autoridade `notfeed-auth/3` — tanto na fundação (`epoch = 1`) quanto em qualquer rotação ou migração posterior — **DEVE** satisfazer simultaneamente três condições rígidas:

1. **Resistência obrigatória a roubo (`M ≥ 2`):** o limiar `threshold` **DEVE** exigir no mínimo **2 assinaturas válidas de chaves mestras distintas**. Configurações `1-de-N` (`1-de-1`, `1-de-2`, `1-de-3` etc.) sofrem **`REJECT` duro** no Motor Zero-Trust.
2. **Resistência obrigatória a perda (`N - M ≥ 1`, implicando `N ≥ 3`):** toda página notfeed **DEVE** manter permanentemente ao menos uma folga de contingência (piso mínimo **`2-de-3`**). Configurações sem reserva (`M = N`), incluindo **`2-de-2`**, **`3-de-3`**, **`4-de-4`** e **`5-de-5`**, sofrem **`REJECT` duro** no Motor Zero-Trust tanto na fundação quanto em qualquer migração posterior.
3. **Teto anti-DoS (`N ≤ 5`):** o conjunto `root_keys` **DEVE** conter no máximo **5 chaves públicas criptograficamente distintas** (sem duplicatas), mantendo previsível o custo computacional de verificação na Camada 3.

#### Configurações Válidas Sob `2 ≤ M < N ≤ 5`

| Configuração (`M-de-N`) | Status Normativo | Arranjo Típico (Em Uso + Reserva) | Tolera Roubo de | Tolera Perda de |
| :--- | :--- | :--- | :--- | :--- |
| **`2-de-3`** | **Mínimo Obrigatório e Padrão Oficial** | 2 Chaves em Uso (ex.: IPNS + Nostr) + 1 Chave Reserva | 1 chave | 1 backup |
| **`2-de-4`** | Opcional | 2 ou 3 Chaves em Uso + 1 ou 2 Chaves Reserva | 1 chave | 2 backups |
| **`2-de-5`** | Opcional | 2 a 3 Chaves em Uso + 2 a 3 Chaves Reserva | 1 chave | 3 backups |
| **`3-de-4`** | Opcional Avançado (Coletivo / Multi-Canal) | 3 Chaves em Uso / guardiões + 1 Chave Reserva | 2 chaves | 1 backup |
| **`3-de-5`** | Opcional Avançado (Coletivo / Alta Custódia) | 3 ou 4 Chaves em Uso / guardiões + 1 ou 2 Chaves Reserva | 2 chaves | 2 backups |
| **`4-de-5`** | Opcional Avançado (Institucional) | 4 guardiões / canais + 1 Chave Reserva | 3 chaves | 1 backup |

### 4.2 Natureza Offline do Quórum, Transporte `1-de-K` e Proteção contra Rebaixamento

- **Assinatura local em um único artefato:** as `≥ M` assinaturas exigidas acontecem inteiramente offline sobre o mesmo payload canônico `notfeed-auth/3`, selando um artefato estático e autossuficiente antes de tocar qualquer rede.
- **Transporte assíncrono `1-de-K`:** uma vez selado, o documento é propagado de forma independente pelos canais ativos declarados em `channels` (IPNS, Nostr, WebRTC *ctrl-sync* ou Bloco 0 do pacote `.car` Perfil B). O leitor precisa receber o documento por **apenas um canal ativo** para validar localmente todas as `≥ M` assinaturas contra `root_keys`.

| Cenário de Governança Recebido | Decisão Obrigatória do Motor Zero-Trust |
| :--- | :--- |
| **Rotação operacional (`epoch + 1`) ou *Tombstone* com `≥ M` assinaturas válidas sob `2 ≤ M < N ≤ 5`** | **Aceito** — revoga a `epoch` anterior e aplica a transição de forma simétrica em todos os canais. |
| **Substituição atômica de raiz ou migração planejada com `≥ M` assinaturas da época anterior + `PoP` da nova raiz + manutenção de `2 ≤ M < N ≤ 5`** | **Aceito** — atualiza `root_keys` e `channels`, preserva `genesis_id` imutável e anexa o elo em `migration_chain`. |
| **Redução válida de limiar respeitando `2 ≤ M < N ≤ 5` (ex.: `3-de-4 → 2-de-4` ou `3-de-5 → 2-de-5`, co-assinada pelo quórum vigente)** | **Aceito com Alerta Transparente** — o cliente aceita a transição válida e **DEVE** exibir alerta explícito de alteração de governança ao usuário. |
| **Documento com menos de `M` assinaturas válidas (ex.: tentativa unilateral com apenas 1 assinatura)** | **Rejeição *Fail-Closed* com Alerta Crítico** — bloqueia a transição, congela atualizações automáticas e sinaliza divergência crítica de raízes ao leitor. |
| **Tentativa de configurar ou migrar para `M < 2` (`1-de-N`), `N < 3`, `N > 5`, `M ≥ N` (`2-de-2`, `3-de-3`, `4-de-4`, `5-de-5`), chaves duplicadas ou sem `PoP` da nova raiz** | **`REJECT` duro** — rejeição imediata sem alterar o estado vigente. |

### 4.3 Os Três Eixos de Diversidade e Topologias Permitidas

Para impedir que configurações de protocolo único se reduzam a duplicação frágil sobre o mesmo ponto de falha, o protocolo distingue **três eixos de diversidade** que o aplicativo publicador **DEVERIA** orientar e exibir com transparência:

- **Diversidade Criptográfica:** combinação de curvas ou famílias matemáticas distintas em `root_keys` (`Ed25519`, `secp256k1` e futuras chaves pós-quânticas). Chaves Reserva puramente offline oferecem diversidade de algoritmo de forma nativa dentro de `root_keys` (por exemplo, uma 3ª chave `Ed25519` em um arranjo `2-de-3` sobre Nostr), dispensando artifícios paralelos fora do esquema `notfeed-auth/3`.
- **Diversidade de Custódia:** chaves mestras geradas com entropia independente e armazenadas em backups ou cofres físicos separados.
- **Diversidade de Infraestrutura (L2):** roteamento por redes distintas, vizinhanças XOR independentes na Amino DHT, provedores distintos de Delegated Routing ou conjuntos disjuntos de relays.

| Topologia Escolhida | Quórum Sob `2 ≤ M < N ≤ 5` | Diversidade Criptográfica | Diversidade de Infraestrutura (L2) |
| :--- | :--- | :--- | :--- |
| **IPNS + Nostr *(Padrão Oficial)*** | **`2-de-3`** *(ou `2-de-4`, `2-de-5`, `3-de-4`, `3-de-5`)* | **Nativa:** `Ed25519` (Chave em Uso IPNS) + `secp256k1` (Chave em Uso Nostr) + Chave(s) Reserva offline. | **Máxima:** Amino DHT global/LAN + Relays Nostr + WebRTC *ctrl-sync*. |
| **Somente IPNS *(2+ Raízes em Uso IPNS + Reserva)*** | **`2-de-3`** ou superior | **Nativa via libp2p:** Raiz 1 em `Ed25519` + Raiz 2 em `secp256k1` (PeerIDs de curvas distintas) + Chave(s) Reserva offline. | Duas vizinhanças XOR independentes na Amino DHT + provedores distintos de Delegated Routing/*reprovide* + `.car` HTTP ou DHT paralela futura. |
| **Somente Nostr *(2+ Raízes em Uso Nostr + Reserva)*** | **`2-de-3`** ou superior | Contas raiz Nostr usam `secp256k1`; Chave Reserva puramente offline em `Ed25519` fornece diversidade de algoritmo nativamente dentro de `root_keys`. | Duas ou mais contas raiz publicadas em **conjuntos disjuntos de relays** (ex.: Relays Comunitários A + Relays Públicos B) + URL `.car` Perfil B opcional. |
| **Multi-Canal *(3+ Redes / Coletivo / Institucional)*** | **`2-de-4`**, **`3-de-4`**, **`3-de-5`** ou **`4-de-5`** | Combinação livre na allowlist de curvas (`Ed25519`, `secp256k1`, futuras pós-quânticas). | Duas ou mais redes de descoberta independentes (IPNS, Nostr e canais futuros). |

## 5. Documento de Autoridade Canônico (`notfeed-auth/3`)

O documento **`notfeed-auth/3`** atua como procuração criptográfica canônica da página. Ele separa formalmente o **Bloco de Governança (L3 — agnóstico a transporte)** do **Bloco de Vínculos de Descoberta (`channels` / `op_bindings` — L2 plugável)**. Todo documento de autoridade **DEVE** ser serializado em representação canônica determinística antes da geração das assinaturas de quórum.

### 5.1 Campos Normativos do Payload Canônico

| Campo | Bloco / Camada | Obrigatoriedade | Papel Arquitetural |
| :--- | :--- | :--- | :--- |
| **Versão do protocolo (`v`)** | Governança (L3) | **OBRIGATÓRIO** | Fixado em `notfeed-auth/3`, identificando o esquema agnóstico a transporte sob quórum `2 ≤ M < N ≤ 5`. |
| **Identificador da página (`d`)** | Governança (L3) | **OBRIGATÓRIO** | Identificador estável da página no escopo do autor, participante da formação do `genesis_id`. |
| **Conjunto de raízes (`root_keys`)** | Governança (L3) | **OBRIGATÓRIO** | Lista ordenada de `3 ≤ N ≤ 5` chaves públicas criptograficamente distintas (Chaves em Uso + Chaves Reserva) pertencentes à allowlist de algoritmos (`Ed25519`, `secp256k1`, futuras PQC). |
| **Limiar de quórum (`threshold`)** | Governança (L3) | **OBRIGATÓRIO** | Inteiro `M` obedecendo estritamente `2 ≤ M < root_keys.length ≤ 5`. |
| **Número da época (`epoch`)** | Governança (L3) | **OBRIGATÓRIO** | Inteiro positivo estritamente crescente (`1, 2, 3...`). Em qualquer canal, uma época maior prevalece incondicionalmente sobre épocas anteriores. |
| **Âncora temporal da época (`epoch_started_at`)** | Governança (L3) | **OBRIGATÓRIO** | Timestamp Unix de inauguração da época, selado pelas chaves raiz frias para ancorar o teto absoluto de cadência ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)) sem que uma `op_key` roubada consiga alterá-lo. |
| **Estado de governança (`status`)** | Governança (L3) | **OBRIGATÓRIO** | Assume exclusivamente `active` (página em operação) ou `revoked` (*tombstone* terminal definitivo). |
| **Canais e chaves operacionais (`channels` / `op_bindings`)** | Descoberta (L2) | **OBRIGATÓRIO** quando `status = active` | Declara os canais de descoberta ativos nesta época (IPNS, Nostr, URL estática `.car` Perfil B ou canais futuros) e vincula as respectivas chaves públicas operacionais quentes (`op_key`) delegadas localmente via CSR/TUF; omitido ou vazio quando `status = revoked`. |
| **Bloco de migração (`migration`)** | Governança (L3) | **OPCIONAL** | Presente quando a época realiza substituição atômica de chave(s) em `root_keys` ou alteração válida de `threshold`, contendo a(s) nova(s) chave(s) pública(s) e sua(s) prova(s) criptográfica(s) de posse (`PoP`). |
| **Cadeia de migrações (`migration_chain`)** | Governança (L3) | **OBRIGATÓRIO** após qualquer migração de governança | Lista ordenada e compacta de todos os certificados históricos de transição de `root_keys` ou `threshold` desde o gênese até a época vigente. |
| **Assinaturas de quórum** | Governança (L3) | **OBRIGATÓRIO** | Pelo menos `M` assinaturas válidas produzidas por chaves distintas pertencentes a `root_keys` (da época anterior em caso de migração) calculadas sobre o mesmo payload canônico. |

### 5.2 Espelhamento nos Planos de Controle e Vínculo com o Manifesto

- **Rede Rápida (Nostr — quando ativa em `channels`):** publicado como evento endereçável `kind: 30078` sob a(s) Chave(s) em Uso Nostr, transportando integralmente o payload canônico `notfeed-auth/3` e todas as `≥ M` assinaturas do quórum.
- **Rede Lenta Determinística (IPNS — quando ativa em `channels`):** armazenado como bloco endereçado por conteúdo apontado pelo(s) registro(s) IPNS das Chave(s) em Uso IPNS, utilizando o inteiro **`epoch`** como `Sequence` nativa do IPNS e validade estendida (referência de 10 anos) mantida por *reprovide* colaborativo ([Parte 3](03-rfc-001-b-plano-de-controle-e-descoberta.md)).
- **Pacote Offline / HTTP Estático (`.car` Perfil B):** embutido no Bloco 0 (envelope) para validação integral sem acesso à internet ([Parte 2](02-rfc-001-a-plano-de-dados-e-topologia.md)).
- **Atestado cruzado no `manifest.json` (L4):** toda versão publicada na Camada 4 declara `genesis_id`, `epoch` e `seq_counter` ([Parte 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md)), conferidos pelo Motor Zero-Trust contra o ponteiro assinado e o `notfeed-auth/3` vigente daquela época para impedir enxertia de blocos entre páginas ou épocas.

## 6. Ciclo de Vida de Governança: Inauguração, Rotação, Recuperação Atômica e *Tombstone*

### 6.1 Inauguração (`epoch = 1`)

No nascimento da página, o autor:

1. Gera de forma independente ao menos **3 chaves mestras frias** (`root_keys_0`, sendo `3 ≤ N ≤ 5` — no padrão oficial `2-de-3`, duas Chaves em Uso e uma Chave Reserva offline), cada qual com seu backup físico separado;
2. Define o limiar `threshold_0` obedecendo `2 ≤ M < N ≤ 5` e o identificador `d`;
3. Gera localmente no(s) dispositivo(s) de publicação (ou no Módulo M5) a(s) chave(s) operacional(is) `op_key` e exporta apenas chave pública + *proof of possession*;
4. Sela offline o documento fundador `notfeed-auth/3` (`epoch = 1`, `status = active`, `epoch_started_at`, `channels`, `op_bindings`) com pelo menos `M` assinaturas válidas de `root_keys_0`.

A tupla fundadora canônica `(root_keys_0, threshold_0, d)` fixa permanentemente o `genesis_id` da página.

### 6.2 Rotação Operacional (`epoch + 1`)

Acionada em caso de perda, roubo ou descarte de dispositivo, invasão de VPS com M5 ou por higiene periódica de chaves:

- O novo dispositivo (ou ambiente provisionado) gera localmente uma nova `op_key` aleatória e exporta chave pública + *proof of possession* (sem enviar chaves privadas);
- O autor utiliza o quórum offline `≥ M` de `root_keys` para emitir `notfeed-auth/3` com `epoch + 1`, novo `epoch_started_at` e o novo conjunto `op_bindings` (podendo rotacionar um único canal ou todos os canais ativos);
- Assim que validada pelos leitores e nós comunitários, a nova época **revoga imediatamente** as chaves operacionais anteriores e reinicia o contador de versões (`seq_counter = 1`);
- **Integração com o orçamento de *bypass* ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)):** eventos `notfeed-auth/3` válidos furam imediatamente pausas de 10 minutos do disjuntor e bloqueios operacionais de 24 horas — sujeitos ao orçamento anti-abuso de **no máximo 2 rotações de época por janela deslizante de 7 dias** por `genesis_id`.

### 6.3 Recuperação Atômica, Expulsão de Chave e Migração Planejada

Em redes descentralizadas, uma chave roubada não pode ser apagada da posse do invasor. A recuperação consiste em **expulsar a chave comprometida ou perdida do conjunto `root_keys`** na próxima `epoch`, fazendo com que todos os clientes e nós comunitários passem a ignorá-la.

#### Como a Chave Reserva Offline (ex.: `R3`) Participa Sem Canal de Rede

1. **Registro na fundação (`epoch = 1`):** o documento fundador `notfeed-auth/3` publica abertamente todas as chaves públicas de `root_keys` (ex.: `[R1_pub, R2_pub, R3_pub]`) e `threshold = 2`. Todo leitor ou nó comunitário persiste essas chaves públicas vinculadas ao `genesis_id`.
2. **Co-assinatura no mesmo payload:** quando `R2` é roubada ou perdida, o autor gera `R2_nova` offline (com entropia independente), redige o novo `notfeed-auth/3` da `epoch + 1` e anexa **no mesmo payload canônico** a assinatura de `R1`, a assinatura de `R3` e a prova de posse (`PoP`) de `R2_nova`.
3. **Transporte `1-de-K` pelos canais vivos:** como a validação é puramente matemática e local, o documento co-assinado por `R1 + R3` trafega por qualquer canal remanescente — o canal de `R1` (ex.: IPNS), o novo canal `R2_nova`, nós comunitários, WebRTC *ctrl-sync* ou pacotes `.car` Perfil B — sem que `R3` jamais precise acessar a internet.

#### Regra de Substituição Atômica (Manutenção Contínua de `M < N`)

- **Transição direta sem rebaixamento intermediário:** ao perder ou revogar uma chave em uma página `2-de-3` (`[R1, R2, R3]`), o autor **DEVE** realizar a expulsão e a inclusão da substituta em **uma única `epoch`** (`[R1, R2_nova, R3]`), nunca emitindo uma transição intermediária sem reserva (como `2-de-2`, que viola `M < N` e sofre `REJECT` duro).
- **Migração planejada de protocolos ou curvas:** o mesmo mecanismo atômico permite migrar uma página entre topologias (por exemplo, de Somente IPNS para IPNS + Nostr ou Multi-Canal), ajustar o limiar dentro de `2 ≤ M < N ≤ 5` ou adotar novas curvas (incluindo futuras chaves pós-quânticas) — exigindo sempre `≥ M` assinaturas das raízes vigentes da época anterior e `PoP` de cada nova chave adicionada.
- **Efeito imediato no Motor Zero-Trust:** ao validar a nova época (conferindo `≥ M` assinaturas válidas das raízes da época anterior, `PoP` de `R2_nova` e `2 ≤ M < N ≤ 5`), o leitor e o nó comunitário:
  1. Atualizam `root_keys` (ex.: para `[R1, R2_nova, R3]`) e `channels` mantendo intacto o mesmo `genesis_id`;
  2. Encerram imediatamente a escuta e o *reprovide* do canal vinculado a `R2` e passam a acompanhar `R2_nova`;
  3. Aplicam **`REJECT`** a qualquer artefato posterior assinado por `R2`, mesmo que o invasor continue transmitindo naquela conta antiga;
  4. Para leitores chegando por um `page_ref` antigo que ainda lista `R2`, a `migration_chain` entregue por `R1` ou por qualquer nó comunitário comprova que a nova época supera a anterior e redireciona automaticamente para o conjunto vigente.

### 6.4 Encerramento Definitivo (*Tombstone*)

Quando o autor decide encerrar permanentemente uma página, emite um documento `notfeed-auth/3` assinado pelo quórum `≥ M` de `root_keys` com `epoch` superior e `status = revoked`:

- O *tombstone* é **irreversível**: uma vez validado e comitado para um `genesis_id`, clientes e nós comunitários **DEVEM** rejeitar qualquer tentativa posterior de reativação ou atualização operacional, encerrando o *seeding* ativo da página e exibindo aviso transparente de encerramento pelo autor.

## 7. Identidade Perpétua: `genesis_id` Agnóstico e `migration_chain`

Como tanto eventos Nostr `kind: 30078` quanto registros IPNS são estruturas **substituíveis** (cada nova publicação sobrescreve a anterior na rede), migrações sucessivas criariam riscos de perda de linhagem para leitores offline e quebra de chaves primárias locais. Dois mecanismos invariantes eliminam ambos os problemas.

### 7.1 Identificador Eterno e Agnóstico (`genesis_id`)

- **Definição agnóstica:** o **`genesis_id`** é definido como o hash **`SHA-512`** calculado sobre a tupla fundadora canônica da página: **`(root_keys_0, threshold_0, d)`**, independentemente de quais protocolos de descoberta existiam em `channels` no nascimento da página.
- **Imutabilidade absoluta:** o `genesis_id` **NÃO DEVE** jamais ser recalculado após o nascimento da página — mesmo após substituições atômicas de chaves em `root_keys`, alterações válidas de `threshold`, trocas de curva criptográfica, adição ou remoção de protocolos de descoberta em `channels` ou alternância entre `sha2-256` e `sha3-512` na árvore de conteúdo.
- **Chave primária perpétua na Camada 3:** todo estado persistente no cliente e nos nós comunitários — contagem de referências (*refcount*) do Garbage Collector, histórico anti-rollback `(epoch, seq_counter)`, estado da janela anti-spam (`6h/24h`), orçamento de rotações de época (`2/7d`) e *denylist* do comando `purge` — **DEVE** ser indexado exclusivamente por `genesis_id`.

### 7.2 Cadeia de Migração Embutida (`migration_chain`)

- **Resolução da sobrescrita na rede:** se uma página nasce em `epoch = 1` com `[R1, R2, R3]`, substitui `R2 → R2_nova` na `epoch = 2` e migra `R1 → R1_nova` na `epoch = 3`, os registros intermediários são sobrescritos nos relays e na DHT. Ao embutir todos os certificados históricos de transição em `migration_chain` dentro do `notfeed-auth/3` vigente, qualquer leitor offline desde a `epoch = 1` valida a linhagem completa em uma única leitura autossuficiente, sem depender de arquivos históricos externos.
- **Validação sequencial rigorosa:** o Motor Zero-Trust **DEVE** validar cada elo de `migration_chain` sequencialmente a partir do último conjunto `root_keys` confiável conhecido pelo leitor (ou desde o gênese em primeiro contato), exigindo `≥ M` assinaturas válidas da época anterior, `PoP` de cada nova chave adicionada e preservação contínua de `2 ≤ M < N ≤ 5`, rejeitando imediatamente qualquer documento com elo ausente, fora de ordem ou inválido.
- **Alinhamento com referências entre páginas (`page_ref`):** em conformidade com a Camada 4 ([Parte 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md)), blocos `page_ref` ancoram-se no `genesis_id` acompanhado das dicas estáveis dos canais raiz declarados pela página de destino (jamais `op_key` efêmeras), permitindo rastrear migrações automaticamente via `migration_chain`.

## 8. Checklist de Conformidade da Parte 4 (NOTFEED-RFC-002 — Parte A)

1. `notfeed-auth/3` separa estritamente o Bloco de Governança agnóstico (`root_keys` + `threshold` em L3) do Bloco de Vínculos de Descoberta plugável (`channels` / `op_bindings` em L2), permitindo páginas IPNS + Nostr, Somente IPNS, Somente Nostr ou multi-canal.
2. O Motor Zero-Trust impõe a invariante rígida **`2 ≤ M < N ≤ 5`** (`threshold >= 2`, `3 <= root_keys.length <= 5`, `threshold < root_keys.length`, chaves distintas na allowlist), aplicando **`REJECT` duro** a qualquer configuração `1-de-N` ou sem reserva (`M = N`, como `2-de-2`, `3-de-3`, `4-de-4` e `5-de-5`), rejeição *fail-closed* com congelamento e alerta crítico abaixo de `M` assinaturas válidas e alerta transparente em reduções válidas de limiar.
3. Aplicativos geradores criam cada chave de `root_keys` com **entropia independente obrigatória** (proibida derivação compartilhada a partir de uma mesma frase mnemônica BIP-39 ou segredo raiz via HKDF) e suportam Chaves em Uso e Chaves Reserva puramente offline.
4. Chaves operacionais quentes (`op_key`) são geradas **localmente** em cada dispositivo diário e no Módulo Publicador Autorizado (M5) no modelo **CSR/TUF** (apenas chave pública + *proof of possession* submetida ao quórum frio; chave privada nunca sai do host; proibida vinculação ou *fingerprinting* físico de hardware).
5. Substituições de chaves comprometidas ou perdidas ocorrem **atomicamente em uma única `epoch`** com `PoP` da substituta, preservando `M < N` em todos os elos de `migration_chain`, expulsando imediatamente a chave antiga e mantendo transporte assíncrono `1-de-K` sem exigir internet para Chaves Reserva.
6. O *tombstone* (`status = revoked`) é irreversível e interrompe definitivamente aceitação e redistribuição futuras para aquele `genesis_id`.
7. O `genesis_id` (`SHA-512` de `(root_keys_0, threshold_0, d)`) permanece imutável durante toda a vida da página (sobrevivendo a migrações de raízes, quórum, curvas, canais e algoritmo de CID) e serve de chave primária perpétua na Camada 3.
8. No Nó Comunitário Unificado, perfis comunitários operam estritamente em Modo Zero-Chave; quando M5 é habilitado por *opt-in*, armazena exclusivamente `op_key` local da `epoch` ativa (proibição absoluta de chaves de `root_keys`) e cumpre todas as regras de cadência, `created_at` e higiene N1/N2.
