# Adendo Normativo v1.3 — Dois Anéis `2-de-3` (`root_keys` + `version_keys`), Envelope Nível 0 (`version.json` + `page/`) e Rebaixamento de `op_key` a Transporte (L2)

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.3 (Refinamento Normativo sobre a especificação consolidada `v1.2.2` em `docs/plans/network-plan/`)
> - **Status:** Proposta de Adendo Fechada para Revisão antes da Consolidação
> - **Documentos Impactados em `docs/plans/network-plan/`:**
>   - **Alto impacto estrutural:** `02-rfc-001-a-plano-de-dados-e-topologia.md`, `04-rfc-002-a-identidade-e-quorum-m-de-n.md`, `06-rfc-002-c-motor-zero-trust-gc-e-soberania.md`, `07-rfc-003-a-paginas-2-niveis-e-nivel-1.md`, `09-avaliacao-de-seguranca-e-modelo-de-ameacas.md`, `10-diagramas-arquiteturais-mermaid.md`, `11-checklist-mestre-de-conformidade.md`, `12-roteiro-testes-conformidade-e-red-team.md`, `13-plano-aceitacao-servidores-comunitarios.md` e `14-guia-dimensionamento-operadores-no-unificado.md`
>   - **Impacto médio:** `README.md`, `01-visao-geral-e-modelo-em-camadas.md`, `03-rfc-001-b-plano-de-controle-e-descoberta.md`, `05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md` e `08-rfc-003-b-apresentacao-segura-nivel-2.md`
> - **Invariantes Preservadas:** 100% intactos o objeto soberano IPFS (`PageRootCID`), a estrutura interna de `page/` em 2 níveis (Nível 1 `manifest.json` + `content.json` e Nível 2 `theme/`), o atestado cruzado agnóstico em `manifest.json` (`genesis_id`, `epoch`, `seq_counter`), o compartilhamento estrutural de `theme/`, agilidade de CID (`sha2-256` / `sha3-512`), `seq_counter`, `genesis_id`, `migration_chain`, cadência e disjuntor de 10 minutos por topologia, anti-spam (`10 em 6h → 24h`), `AUTHORITY_BYPASS` (`2/7d`), limites anti-DAG-Bomb (8 níveis / 256 blocos / 512 visitas), GC *Add-Before-Drop*, soberania local (`purge` + *denylist*), entropia independente obrigatória, ausência de trava/*fingerprinting* de hardware e Nó Comunitário Unificado `Node.js + (Helia + Nostr)`.

---

## 1. Propósito e Separação Limpa entre Autoridade (L3) e Transporte de Canal (L2)

Na `v1.2.2`, o piso obrigatório `2-de-3` protegia integralmente a governança da identidade (`epoch`, rotação/substituição atômica de raízes e *tombstone*), mas a chave operacional de cada canal (`op_key` em `op_bindings`) acumulava dois papéis ao mesmo tempo: publicar o anúncio na tecnologia de rede externa (Nostr `kind: 30078`, registro IPNS `/ipns/<peerID>`) **e** aprovar sozinha a nova versão da página. Como páginas-portal notfeed mudam com baixa frequência (semanas ou meses), o comprometimento de um único dispositivo cotidiano permitiria adulterar links ou redirecionamentos até a emissão de uma nova `epoch`.

A **v1.3** elimina essa sobrecarga de papéis e mantém 100% de desacoplamento em relação a Nostr, IPNS ou qualquer rede externa por meio de três pilares:

1. **Dois Anéis Independentes `2-de-3` de Autoridade na Camada 3 (padrão TUF *Root* vs. *Targets*):**
   - **Anel 1 — Governança Fria (`root_keys`):** ratifica a `epoch` em **`notfeed-auth/4`**.
   - **Anel 2 — Aprovação de Versão Agnóstica a Rede (`version_keys`):** ratifica a versão dos arquivos IPFS emitindo **`version.json` (`notfeed-version/1`)** uma única vez.
2. **Envelope Nível 0 dentro do próprio pacote IPFS (`PageRootCID/{ version.json, page/ }`):**
   - Em vez de acoplar assinaturas de versão a campos de Nostr ou IPNS, o próprio pacote IPFS carrega no seu topo um diretório envelope de 2 entradas contendo `version.json` (Nível 0, L3) ao lado da subárvore intacta `page/` (`CID_page`, L4/L5).
   - Todos os canais de descoberta e transporte anunciam **apenas `PageRootCID`** — qualquer consumidor obtém a prova `2-de-3` dentro do próprio pacote IPFS, independentemente da rede que o entregou.
3. **Chaves de Transporte de Canal (`op_key`) exclusivamente na Camada 2 (zero autoridade de conteúdo):**
   - Cada tecnologia externa (Nostr, IPNS etc.) mantém sua própria chave nativa para publicar e endereçar anúncios naquela rede (declarada em `channels` / `op_bindings`).
   - Quem possuir uma `op_key` de canal consegue publicar na rede externa, **mas não possui qualquer autoridade para validar conteúdo no notfeed**: se o `PageRootCID` anunciado não contiver em seu Nível 0 um `version.json` válido aprovado por `version_keys`, o Motor Zero-Trust (L3) aplica **`REJECT`** imediato nos primeiros kilobytes, sem consumir `page/` e sem punir o autor na janela anti-spam.
   - Não existe 3º anel de autoridade: na Camada 3 existem estritamente os **2 anéis `2-de-3`** (`root_keys` + `version_keys`).

---

## 2. Dois Anéis Independentes `2-de-3` (`notfeed-auth/4`) e Papel das `op_key` de Canal

O documento de autoridade **`notfeed-auth/4`** organiza as chaves em dois anéis criptográficos de autoridade em L3 (agnósticos a transporte) e mantém os vínculos de transporte dos canais em L2:

| Plano / Camada | Quórum Obrigatório | Chaves e Natureza | Competência Exclusiva | Impacto do Vazamento de 1 Chave |
| :--- | :--- | :--- | :--- | :--- |
| **L3 — Anel 1: Governança (`root_keys`)** | **`2 ≤ M < N ≤ 5`** *(mínimo `2-de-3`)* | **Frias** (Chaves em Uso + Chaves Reserva, guardadas offline em locais físicos distintos) | Emitir `notfeed-auth/4` (`epoch + 1`), substituir chaves de `root_keys` ou `version_keys`, atualizar `channels`/`op_bindings` e emitir *tombstone*. | **Zero impacto na identidade.** Invasor tem 1 voto (`< M`); o quórum restante expulsa e substitui a chave atomicamente. |
| **L3 — Anel 2: Aprovação de Versão (`version_keys`)** | **`2 ≤ M_ver < N_ver ≤ 5`** *(mínimo `2-de-3`)* | **Quentes / Semi-quentes** (agnósticas a rede, em meios/aparelhos separados; máx. 1 por host) | Co-assinar **`version.json` (`notfeed-version/1`)** no Nível 0 certificando `page_cid` (`CID_page`) + `seq_counter` na `epoch` vigente. | **Zero adulteração.** Um aparelho comprometido detém apenas 1 voto (`< M_ver`) e não aprova nenhuma versão aceita pelo aplicativo. |
| **L2 — Transporte de Canal (`op_key` em `channels` / `op_bindings`)** | Chave nativa de cada protocolo de rede *(não constitui anel de autoridade)* | **Quentes** (uma por rede ativa: ex. `secp256k1` para Nostr, libp2p para IPNS) | Publicar/endereçar ponteiros na rede externa (evento Nostr `kind: 30078`, registro IPNS com `Sequence = seq_counter`) apontando para `PageRootCID`. | **Zero adulteração de conteúdo e zero bloqueio forjado.** Qualquer `PageRootCID` sem `version.json` válido sofre **`REJECT`** no Nível 0 sem contar como spam do autor. |

### 2.1 Campos Adicionados / Atualizados em `notfeed-auth/4`

Além de preservar os campos de governança (`v = notfeed-auth/4`, `d`, `root_keys`, `threshold`, `epoch`, `epoch_started_at`, `status`, `migration`, `migration_chain` e assinaturas do Anel 1) e o bloco de descoberta L2 (`channels` / `op_bindings`), o documento **`notfeed-auth/4`** sela obrigatoriamente (quando `status = active`):

- **`version_keys`:** lista ordenada de `3 ≤ N_ver ≤ 5` chaves públicas criptograficamente distintas pertencentes à allowlist de algoritmos (`Ed25519`, `secp256k1` e futuras chaves pós-quânticas), autorizadas a assinar `version.json` na `epoch` vigente;
- **`version_threshold` (`M_ver`):** inteiro positivo obedecendo estritamente **`2 ≤ M_ver < version_keys.length ≤ 5`**.

*(Nota: quando o operador opta pelo modo M5 estritamente Zero-Chave ou distribuição exclusivamente por URL estática `.car` Perfil B, `op_bindings` só vincula chaves de canal onde aplicável, sem jamais substituir `version_keys`.)*

### 2.2 Invariantes de Separação, Disjunção e Verificação no Motor Zero-Trust

O Motor Zero-Trust **DEVE** aplicar **`REJECT` duro** a qualquer `notfeed-auth/4` que viole qualquer uma das regras abaixo:

1. **Disjunção mútua tripla obrigatória (`root_keys ∩ version_keys = ∅`, `root_keys ∩ op_keys = ∅` e `version_keys ∩ op_keys = ∅`):** nenhuma chave pública pode ser compartilhada entre `root_keys` (Anel 1), `version_keys` (Anel 2) e o conjunto `op_keys` das chaves quentes de transporte da época declaradas em `op_bindings` (distintas das Chaves em Uso de `root_keys` que ancoram o endereço raiz estável da identidade para publicar `notfeed-auth/4` e para `page_ref`; quando `op_bindings` estiver vazio, `op_keys = ∅` satisfaz a regra trivialmente). A comparação **DEVE** ocorrer sobre os **bytes canônicos normalizados da chave pública** (extraindo a chave bruta subjacente de `PeerID` libp2p, `npub` ou `multikey`, e normalizando `secp256k1` pela coordenada `X` de 32 bytes), aplicando **`REJECT` duro** caso o mesmo par criptográfico reapareça sob codificações distintas. Adicionalmente, nenhuma `op_key` possui validade para assinar `version.json`.
2. **Unicidade interna e limites simultâneos nos dois anéis:** todas as chaves dentro de cada anel devem ser criptograficamente distintas (sem duplicatas), respeitando simultaneamente **`2 ≤ M < N ≤ 5`** em `root_keys` e **`2 ≤ M_ver < N_ver ≤ 5`** em `version_keys`. Configurações de chave única (`1-de-N`) ou sem reserva (`M = N`, como `2-de-2`, `3-de-3`, `4-de-4` e `5-de-5`) sofrem **`REJECT` duro** em qualquer um dos anéis.
3. **Contagem por `Set` de chaves únicas em ambos os anéis:** tanto na verificação de `notfeed-auth/4` (Anel 1) quanto na verificação de `version.json` (Anel 2), o Motor Zero-Trust contabiliza em um conjunto (`Set`) exclusivamente as chaves públicas únicas com assinatura válida; assinaturas repetidas da mesma chave contam como 1 único voto.
4. **Entropia independente e delegação local (CSR/TUF):** cada chave de `root_keys` e de `version_keys` nasce de entropia independente (proibida derivação compartilhada via BIP-39/HKDF); toda nova chave adicionada em qualquer anel exige prova criptográfica de posse (*proof of possession* — `PoP`), sem tráfego de chaves privadas pela rede e sem leitura ou *fingerprinting* físico de hardware.
5. **Substituição de chaves e alertas de governança:** a rotação ou substituição atômica de chaves em `version_keys` (ou alteração válida de `version_threshold` mantendo `2 ≤ M_ver < N_ver ≤ 5`) ocorre mediante emissão de `notfeed-auth/4` (`epoch + 1`) pelo Anel 1 (`≥ M` assinaturas de `root_keys`) com `PoP` da nova chave, preservando `genesis_id = SHA-512(root_keys_0, threshold_0, d)` imutável e reiniciando `seq_counter = 1`. Reduções válidas de limiar em qualquer dos dois anéis (ex.: `3-de-4 → 2-de-4`) são aceitas com **alerta transparente de alteração de governança** na interface.

---

## 3. Envelope Nível 0 (`PageRootCID/{ version.json, page/ }`) e Atestado `notfeed-version/1`

Para que a certificação `2-de-3` viaje dentro do próprio conjunto de arquivos IPFS — sem circularidade de hash, sem acoplar nada a Nostr/IPNS e sem misturar artefatos criptográficos da Camada 3 dentro da pasta semântica da Camada 4 — todo pacote publicado adota o **Envelope Raiz de 2 Entradas**:

```text
PageRootCID/                 ← Raiz única anunciada em qualquer rede (Nostr, IPNS, HTTP, .car, P2P)
  ├── version.json           ← Nível 0 (L3 · notfeed-version/1 · ~500 B, teto 16 KiB · assinado 2-de-3 por version_keys)
  └── page/                  ← CID_page (subárvore íntegra da página — L4 e L5 inalteradas)
        ├── manifest.json    ← Nível 1 (L4 · CID_manifest)
        ├── content.json     ← Nível 1 (L4 · CID_content)
        └── theme/           ← Nível 2 (L5 · CID_theme · opcional)
```

### 3.1 Campos Normativos de `version.json` (`notfeed-version/1`)

| Campo | Obrigatoriedade | Papel Arquitetural e Regra de Validação |
| :--- | :--- | :--- |
| **`payload.v`** | **OBRIGATÓRIO** | Fixado em `notfeed-version/1`, identificando o esquema canônico do atestado de versão no Nível 0. |
| **`payload.genesis_id`** | **OBRIGATÓRIO** | Identificador perpétuo e agnóstico da página (`SHA-512(root_keys_0, threshold_0, d)`). |
| **`payload.epoch`** | **OBRIGATÓRIO** | Inteiro positivo correspondente à `epoch` vigente no `notfeed-auth/4` que delega `version_keys`. |
| **`payload.seq_counter`** | **OBRIGATÓRIO** | Inteiro positivo de 32 bits (`1` a `4.294.967.295`), idêntico ao `page/manifest.json` e ao ponteiro de canal. |
| **`payload.page_cid`** | **OBRIGATÓRIO** | `CID_page` (CIDv1 sob o mesmo algoritmo `sha2-256` ou `sha3-512` do `PageRootCID`) que sela integralmente a subárvore `page/` (`manifest.json`, `content.json` e eventual `theme/`). |
| **`signatures`** | **OBRIGATÓRIO** | Lista de assinaturas (`pub`, `alg`, `sig`) sobre `digest = SHA-512(bytes_canônicos(payload))`, contendo ao menos `version_threshold` (`M_ver ≥ 2`) chaves públicas únicas pertencentes a `version_keys` da `epoch` ativa. |

### 3.2 Exemplo JSON Ilustrativo de `version.json`

```json
{
  "payload": {
    "v": "notfeed-version/1",
    "genesis_id": "sha512:9f86d081884c7d65...",
    "epoch": 2,
    "seq_counter": 14,
    "page_cid": "bafy..."
  },
  "signatures": [
    { "pub": "ver_1_pub...", "alg": "ed25519", "sig": "7c12a9..." },
    { "pub": "ver_2_pub...", "alg": "ed25519", "sig": "4f80de..." }
  ]
}
```

### 3.3 Regras de Blindagem Estrutural, Ordem de Transferência e Pipeline Zero-Trust

1. **Raiz canônica estrita de 2 entradas (anti-enxertia):** o diretório raiz `PageRootCID` **DEVE** ser um nó UnixFS canônico contendo **exclusivamente duas entradas** — `version.json` e `page` — onde o CID do link `page` é **idêntico** a `version.payload.page_cid`, mantendo homogeneidade estrita de algoritmo (`sha2-256` ou `sha3-512`) em toda a árvore desde `PageRootCID` até as folhas de `page/`. Qualquer 3ª entrada na raiz, ausência de entrada ou divergência entre `link("page")` e `payload.page_cid` dispara **`REJECT` imediato**.
2. **Ordenação determinística em `.car` e entrega HTTP `?tier=1` (Camada 1):**
   - Como `version.json` integra o próprio `PageRootCID`, todo pacote **Perfil A (`page.car`)** já carrega nativamente a certificação `2-de-3`; no **Perfil B (`bundle.notfeed.car`)**, o Bloco 0 externo carrega apenas o documento de governança `notfeed-auth/4` (com `migration_chain`) para validação 100% offline.
   - A sequência obrigatória de blocos passa a ser: **Bloco 0 (`notfeed-auth/4`, apenas Perfil B) → Nível 0 (`PageRootCID` raiz + `version.json`, teto rígido de `16 KiB`) → Nível 1 (`page/`, `page/manifest.json`, `page/content.json`) → Nível 2 (`page/theme/`)**.
   - A modalidade HTTP prioritária (`?tier=1`) entrega **Nível 0 + Nível 1** combinados, mantendo o orçamento obrigatório total (Nível 0 + Nível 1) nos mesmos **até 32 KiB recomendados / 256 KiB rígidos**.
3. **Validação prioritária do Nível 0 e imunidade contra auto-censura (*Anti-Framing DoS* — Camada 3):**
   - Após a pré-triagem leve do candidato em L2 (*coalescing* 2–3s, `notfeed-auth/4`, *denylist*/cooldown 24h, disjuntor de 10 min, allowlist de CID, tupla `(epoch, seq_counter, PageRootCID)` superior ao estado local e teto absoluto de `seq_counter`), o Motor Zero-Trust obtém e valida em quarentena **primeiro o Nível 0 (`PageRootCID` + `version.json`, < 2 KiB)**:
     - Confere as 2 entradas canônicas da raiz, `link("page") == payload.page_cid`, igualdade de `(genesis_id, epoch, seq_counter)` e `Set(version_keys) >= M_ver` sobre `digest = SHA-512(bytes_canônicos(payload))`;
     - Se o Nível 0 falhar ou estiver ausente (*fail-closed*), aplica **`REJECT` imediato** abortando a transferência **sem baixar `page/`** e **sem incrementar o contador anti-spam de 6 horas do `genesis_id`** (impedindo que uma `op_key` de canal L2 vazada provoque bloqueio de 24h contra o autor legítimo), aplicando cache negativo e penalidade de *peer scoring* apenas à fonte/canal infrator;
   - Somente após o Nível 0 ser aprovado o candidato é contabilizado na janela anti-spam (`10 em 6h → 24h`), passa pelo teto relativo dinâmico e avança para a auditoria de `page/` (Nível 1: `page/manifest.json` + `page/content.json` com atestado cruzado `genesis_id + epoch + seq_counter + d`; e Nível 2 sob demanda: `page/theme/`).
4. **Compartilhamento estrutural, `prev_cid` e limites do DAG preservados:**
   - `page/theme/` mantém seu `CID_theme` independente (zero re-download de layout/mídia quando apenas `content.json` muda);
   - `prev_cid` em `page/manifest.json` aponta para o `PageRootCID` da geração anterior já conhecida (zero circularidade);
   - O salto adicional `PageRootCID → page/` mantém toda a árvore dentro dos limites anti-DAG-Bomb existentes (**8 níveis**, **256 blocos únicos** e **512 visitas**).

---

## 4. Custódia Operacional e Impacto no Módulo M5 (Escolha do Operador)

- **Proibição de co-localização de quórum em `version_keys`:** aplicativos publicadores **NÃO DEVEM** armazenar `M_ver` ou mais chaves privadas de `version_keys` no mesmo dispositivo ou sistema operacional, mantendo no máximo **1 chave privada de `version_keys` por aparelho/host** — sem qualquer leitura, vinculação ou *fingerprinting* físico de hardware.
- **Suporte a criador com dispositivo único:** quando o criador dispõe de apenas um dispositivo cotidiano, o aplicativo **DEVERIA** suportar a guarda da 2ª chave de `version_keys` em meio físico portátil externo (cartão/QR físico, pen-drive ou token offline) lido apenas na confirmação da edição, mantendo a 3ª chave de `version_keys` como reserva em outro local e todas as chaves de `root_keys` isoladas em custódia fria separada.
- **Nó Pessoal Auto-Hospedado (Módulo M5 — dois modos opcionais a critério do usuário):**
  - Em qualquer configuração, o Módulo M5 **NÃO DEVE** armazenar nenhuma chave de `root_keys` nem reter quórum de `version_keys` — portanto, **nunca consegue aprovar versões do conteúdo IPFS sozinho**, atuando exclusivamente sobre pacotes cujo Nível 0 (`version.json`) já esteja selado por `Set(version_keys) >= M_ver` e validado pelo Motor Zero-Trust local do servidor.
  - Conforme suas necessidades de segurança e automação, o operador escolhe entre dois modos para M5:
    1. **Modo M5 com `op_key` de transporte de canal (L2):** o servidor mantém localmente (gerada via CSR/TUF em diretório restrito por `genesis_id`, sem *fingerprinting* de hardware) apenas a(s) **`op_key` de transporte** dos canais declarados em `channels` para automatizar a publicação dos ponteiros Nostr (`kind: 30078` com piso monotônico de `created_at`) e IPNS (`Sequence = seq_counter`) apontando para o `PageRootCID` já selado, além de hospedagem 24/7 (*Seeder #0*), *reprovide* e espelhamento M4. Mesmo sob invasão total da VPS, o atacante não consegue adulterar a página, não aprova versões e não consegue forjar bloqueio de 24h contra o autor.
    2. **Modo M5 estritamente Zero-Chave (sem `op_key`):** o servidor não retém nenhuma chave privada — nem mesmo as `op_key` de transporte de canal. O autor envia os pacotes `.car` (já contendo `version.json` no Nível 0) e publica/envia os ponteiros de canal já assinados, atuando o servidor puramente na hospedagem 24/7, *pinning*, *reprovide* colaborativo, relay e espelhamento M4.

---

## 5. Impacto no Modelo de Ameaças e Fronteiras Conscientes (Parte 9)

1. **Roubo de 1 dispositivo operacional (`1` chave de `version_keys`) ou comprometimento de `op_key` de canal L2 (incluindo invasão de M5):** **impacto zero** na autenticidade do conteúdo e **zero auto-censura por spam**. O atacante não atinge `M_ver ≥ 2`; qualquer `PageRootCID` falso anunciado na rede externa falha na checagem de Nível 0 (< 2 KiB) com **`REJECT`** imediato sem incrementar a janela anti-spam de 6h da página. O autor substitui a chave exposta emitindo `notfeed-auth/4` (`epoch + 1`) pelo Anel 1.
2. **Comprometimento simultâneo de `≥ M_ver` chaves de `version_keys` (sem `root_keys`):** as defesas em profundidade da Camada 3 — tetos de ticks de 10 minutos ancorados em `epoch_started_at`, macro-proteção anti-spam (`10 em 6h → bloqueio de 24h`), cache negativo para *Ghost CIDs* e revogação rápida pelo Anel 1 via `AUTHORITY_BYPASS` (`2 rotações em 7 dias`) — permanecem integralmente ativas contendo o impacto até a revogação da `epoch`.
3. **Fronteiras Conscientes atualizadas:**
   - **Fronteira de governança (Anel 1):** comprometimento simultâneo de `M` chaves de `root_keys` (mínimo 2) ou perda simultânea de `N - M + 1` backups frios independentes (mínimo 2).
   - **Fronteira de publicação (Anel 2):** comprometimento simultâneo de `M_ver` chaves de `version_keys` em meios separados (mínimo 2) — revogável pelo Anel 1 sem perda de `genesis_id`. A perda de até `N_ver - M_ver` chaves de versão é absorvida pela reserva de `version_keys` (e mesmo a perda total do Anel 2 é recuperável pelo Anel 1 via `notfeed-auth/4`).
   - **Fricção operacional deliberada:** além dos 3 backups frios de `root_keys`, cada publicação de conteúdo exige co-assinatura de `M_ver ≥ 2` meios de `version_keys` distintos (ex.: 2 aparelhos ou 1 aparelho + cartão/QR/token físico) — custo assumido deliberadamente por se tratar de páginas-portal estáticas de baixa cadência de alteração.

---

## 6. Fluxo dos Dois Anéis `2-de-3` e Envelope Nível 0 (v1.3)

```mermaid
flowchart LR
    subgraph RING1["L3 · Anel 1 — Governança Fria (root_keys: 2 <= M < N <= 5)"]
        direction TB
        R1["R1 · Backup Frio A"]
        R2["R2 · Backup Frio B"]
        R3["R3 · Backup Frio C (Reserva)"]
        AUTH4["notfeed-auth/4 (epoch E)<br/>root_keys (2 <= M < N <= 5)<br/>version_keys (2 <= M_ver < N_ver <= 5)<br/>op_bindings (op_keys L2)<br/>Disjunção Tripla Par-a-Par = ∅"]
        R1 & R2 -->|"Co-assinam (Set >= M)"| AUTH4
        R3 -. "Substitui R1 ou R2" .-> AUTH4
    end

    subgraph RING2["L3 · Anel 2 — Aprovação de Versão Agnóstica (version_keys: 2 <= M_ver < N_ver <= 5)"]
        direction TB
        PAGE["Subárvore page/ (CID_page)<br/>N1: manifest.json + content.json<br/>N2: theme/ (opcional)"]
        V1["ver_1 · Aparelho A"]
        V2["ver_2 · Aparelho B ou<br/>QR / Token Físico"]
        V3["ver_3 · Reserva de Versão"]
        ENV["Envelope Raiz PageRootCID/<br/>├── version.json (Nível 0 · assina CID_page)<br/>└── page/ (CID_page)"]
        PAGE -->|"Gera CID_page"| ENV
        V1 & V2 -->|"Co-assinam version.json (Set >= M_ver)"| ENV
        V3 -. "Substitui ver_1 ou ver_2" .-> ENV
    end

    subgraph NET["L1 / L2 · Transporte Agnóstico (Anuncia Apenas PageRootCID)"]
        direction TB
        DEL["Nostr · IPNS · HTTP ?tier=1 · Blossom<br/>.car Perfil A e Perfil B · P2P<br/>M5 (com op_key L2 ou Zero-Chave)"]
    end

    subgraph ZT["L3 · Motor Zero-Trust (Leitor / Nó Comunitário)"]
        direction TB
        C1{"1. notfeed-auth/4 válido?<br/>Set(root_keys) >= M<br/>2 <= M < N <= 5 · 2 <= M_ver < N_ver <= 5<br/>Disjunção Tripla (root, version, op) = ∅?"}
        C2{"2. Nível 0 (< 2 KiB) válido?<br/>Raiz estrita {version.json, page/}<br/>link(page) == page_cid<br/>Set(version_keys) >= M_ver?"}
        C3{"3. Auditoria de page/ (N1 + N2):<br/>Hashes homogêneos · Anti-DAG-Bomb<br/>manifest.json == (genesis_id, epoch, seq)?"}
        OK["COMMIT — Consome e Exibe page/"]
        REJ["REJECT IMEDIATO (Fail-Closed)<br/>Não Baixa page/ · Não Conta Spam do Autor"]
        C1 -->|"Sim"| C2 -->|"Sim"| C3 -->|"Sim"| OK
        C1 & C2 & C3 -->|"Não"| REJ
    end

    AUTH4 -. "Delega version_keys da epoch E" .-> RING2
    AUTH4 --> DEL
    ENV -->|"Único PageRootCID"| DEL
    DEL --> C1

    classDef cold fill:#edf2f7,stroke:#2d3748,stroke-width:2px,color:#1a202c
    classDef ver fill:#ebf8ff,stroke:#2b6cb0,stroke-width:2px,color:#1a202c
    classDef net fill:#fffff0,stroke:#b7791f,stroke-width:1.5px,color:#1a202c
    classDef ok fill:#e6fffa,stroke:#2c7a7b,stroke-width:2px,color:#1a202c
    classDef err fill:#fed7d7,stroke:#c53030,stroke-width:2px,color:#1a202c

    class R1,R2,R3,AUTH4 cold
    class PAGE,V1,V2,V3,ENV ver
    class DEL net
    class OK ok
    class REJ err
```

---

## 7. Checklist Delta de Conformidade (v1.3)

- [ ] **Dois Anéis `2-de-3` em `notfeed-auth/4`:** o Motor Zero-Trust impõe simultaneamente `2 ≤ M < N ≤ 5` em `root_keys` e `2 ≤ M_ver < N_ver ≤ 5` em `version_keys`, aplicando **`REJECT` duro** a configurações de chave única (`1-de-N`) ou sem reserva (`M = N`, como `2-de-2`, `3-de-3`) em qualquer anel, e exibindo alerta transparente em reduções válidas de limiar.
- [ ] **Disjunção mútua tripla (`root_keys ∩ version_keys = ∅`, `root_keys ∩ op_keys = ∅` e `version_keys ∩ op_keys = ∅`):** **`REJECT` duro** (comparado sobre os bytes canônicos normalizados da chave pública, incluindo coordenada `X` de 32 bytes para `secp256k1` e extração de `PeerID`/`npub`/`multikey`) caso uma mesma chave apareça em mais de um conjunto entre `root_keys`, `version_keys` e `op_keys` (`op_bindings`), ou duplicada no mesmo anel; `op_key` de canal em L2 não possui autoridade para assinar `version.json`.
- [ ] **Envelope Raiz de 2 Entradas (`PageRootCID/{ version.json, page/ }`):** `PageRootCID` é um diretório UnixFS canônico contendo exclusivamente `version.json` (Nível 0, teto rígido de 16 KiB) e `page/` (`CID_page`), com `link("page") == version.payload.page_cid` e homogeneidade de hash (`sha2-256` ou `sha3-512`) em toda a árvore; todos os canais L2 anunciam apenas `PageRootCID`.
- [ ] **Validação prioritária do Nível 0 e imunidade a bloqueio forjado:** em `.car` e `?tier=1`, o Nível 0 precede Nível 1 e Nível 2; o Motor Zero-Trust valida `Set(version_keys) >= M_ver` sobre `version.json` nos primeiros kilobytes **antes** de baixar/processar `page/` e **antes** de contabilizar na janela anti-spam de 6 horas (falhas no Nível 0 sofrem `REJECT` sem incrementar o contador anti-spam da página).
- [ ] **Proibição de co-localização em `version_keys`:** aplicativos publicadores armazenam no máximo 1 chave privada de `version_keys` por dispositivo/host, com suporte a QR/cartão/pen-drive/token físico para criadores com aparelho único, sem *fingerprinting* físico de hardware.
- [ ] **Escopo flexível do Módulo M5:** o Nó Pessoal Auto-Hospedado nunca armazena chaves de `root_keys` nem quórum de `version_keys` (jamais aprova versões de conteúdo IPFS sozinho), podendo operar por escolha do operador com `op_key` local de transporte de canal (L2) para anunciar `PageRootCID` já selados por `version.json` ou em modo estritamente Zero-Chave.
