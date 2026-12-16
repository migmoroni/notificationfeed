# Parte 10 de 11 — Diagramas Arquiteturais Definitivos em Mermaid (v1.2.2)

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `10-diagramas-arquiteturais-mermaid.md`
> - **Camadas Cobertas:** Visão Integrada de L1 a L5, Governança, Nó Comunitário Unificado e Recuperação Atômica
> - **Status:** Normativo — Referência Visual Oficial

## 1. Mapa dos Diagramas desta Parte

1. **Diagrama 1 — Arquitetura Mestre em 5 Camadas (Modelo Ampulheta v1.2.2):** visão integral das Camadas L1 a L5, destacando a **Cintura Estreita (L3)** agnóstica a transporte, os canais plugáveis em L2, o **Nó Comunitário Unificado `Node.js + (Helia + Nostr)`** em L1/L2 e a separação entre Nível 1 e Nível 2.
2. **Diagrama 2 — Pipeline do Motor Zero-Trust (10 Passos) e Disjuntor de 10 Minutos por Topologia:** fluxo completo de decisão em quarentena, cobrindo *coalescing*, governança `notfeed-auth/3` (`2 ≤ M < N ≤ 5`, `PoP` e orçamento 2/7d), o **Disjuntor da Rede Rápida** adaptado à topologia de `channels` (sem *rollback*), tetos físicos de 10 minutos com folga de *clock skew*, macro-proteção `10/6h → 24h` e os quatro desfechos normativos (`COMMIT`, `QUARANTINE_VISUAL`, `DEGRADE_TO_TIER1` e `REJECT`).
3. **Diagrama 3 — Governança Offline (`2 ≤ M < N ≤ 5`), Delegação Local CSR/TUF, Transporte `1-de-K` e Continuidade de Identidade:** separação entre custódia fria com entropia independente (Chaves em Uso + Chaves Reserva) e `op_key` gerada localmente sem *fingerprinting* de hardware, transporte assíncrono `1-de-K`, rejeição de configurações inválidas (`1-de-N` e `M = N`) e continuidade perpétua via `genesis_id` + `migration_chain` + `page_ref`.
4. **Diagrama 4 — Anatomia Modular do Nó Comunitário Unificado `Node.js + (Helia + Nostr)`:** coabitação de runtime sem fusão de redes (M1 Helia e M2 Nostr mediados exclusivamente pelo Motor Zero-Trust L3), Orquestrador Interno de Manutenção (M3), Espelhamento Externo (M4) e Publicador Autorizado *opt-in* (M5) sob delegação local CSR/TUF.
5. **Diagrama 5 — Fluxo de Recuperação Atômica `2-de-3` e Expulsão de Chave Comprometida ou Perdida:** participação da Chave Reserva puramente offline (`R3`) sem canal de rede, substituição atômica em uma única `epoch` preservando `2 ≤ M < N ≤ 5`, transporte `1-de-K` e efeito imediato no Motor Zero-Trust.

## 2. Diagrama 1 — Arquitetura Mestre em 5 Camadas (Modelo Ampulheta v1.2.2)

```mermaid
flowchart TB
    %% =========================================================================
    %% CAMADA 5: APRESENTAÇÃO E CONSUMO (TOPO LARGO — SUBSTITUÍVEL)
    %% =========================================================================
    subgraph L5["Camada 5 (L5) — Apresentação Segura e Consumo (Nível 2 Opcional)"]
        direction LR
        L5_T2["Subárvore theme/<br/>HTML5 + CSS Fechados<br/>Slots data-nf-block<br/>Zero JS · Zero SVG · Zero URL Externa"]
        L5_MEDIA["Mídia Estrita<br/>AVIF / WebP Estáticos<br/>Magic Bytes · até 2048px / 4MP<br/>Máx 24 imgs · Sem EXIF/XMP"]
        L5_SANDBOX["Renderizador Isolado<br/>Sem IPC / Arquivos / Rede<br/>Cromo de Segurança Externo<br/>Rodapé Seguro Anti-Ocultação"]
        L5_ADAPT["Adaptadores sob Consentimento<br/>RSS · Atom · HTTPS · Gemini · Nostr<br/>Encaixe Futuro: Rede de Posts"]
        L5_T2 --> L5_SANDBOX
        L5_MEDIA --> L5_SANDBOX
    end

    %% =========================================================================
    %% CAMADA 4: CONTRATO SEMÂNTICO — NÍVEL 1 (VERSIONADO)
    %% =========================================================================
    subgraph L4["Camada 4 (L4) — Contrato Semântico Obrigatório (Nível 1 — até 256 KiB)"]
        direction LR
        L4_MAN["manifest.json Único na Raiz<br/>Atestado Cruzado: genesis_id · epoch · seq_counter<br/>prev_cid Informativo · infra_hints Passivo"]
        L4_CONT["content.json (notfeed-content/1)<br/>Até 256 Blocos: text · feed · link · identity · page_ref<br/>page_ref Agnóstico (genesis_id + Raízes) · extensions"]
        L4_PRIV["Degradação Graciosa e Privacidade<br/>Regra No Auto-Fetch · Anti-SSRF<br/>Exibição Integral sem Nível 2"]
        L4_MAN --- L4_CONT --- L4_PRIV
    end

    %% =========================================================================
    %% CAMADA 3: NÚCLEO PROTOCOLAR — CINTURA ESTREITA (INVARIANTE E AGNÓSTICA)
    %% =========================================================================
    subgraph L3["Camada 3 (L3) — Núcleo Protocolar e Motor Zero-Trust (Cintura Estreita Invariante)"]
        direction TB
        subgraph L3_CORE["Regras Invariantes de Identidade, Ordem e Cadência"]
            direction LR
            L3_ID["Identidade Agnóstica (notfeed-auth/3)<br/>Quórum Offline 2 <= M < N <= 5 (Piso 2-de-3)<br/>Entropia Independente · CSR/TUF Local (Sem HW Lock)<br/>genesis_id Imutável · migration_chain · Bypass 2/7d"]
            L3_ORD["CID e Ordenação<br/>Allowlist: sha2-256 (Padrão) / sha3-512 (Opcional)<br/>Árvore Homogênea por Versão<br/>Tupla: (epoch, seq_counter, PageRootCID)"]
            L3_CAD["Cadência e Anti-Spam<br/>Disjuntor 10 min por Topologia (channels)<br/>Coalescing 2-3s · Teto 10m + Folga 7d<br/>Janela 10/6h -> Cooldown 24h"]
        end
        subgraph L3_ZT["Execução em Quarentena e Armazenamento Local"]
            direction LR
            L3_ENG["Motor Zero-Trust (Pipeline 10 Passos)<br/>Anti-DAG-Bomb: 8 nívs / 256 blcs / 512 visitas<br/>Cache Negativo Ghost CIDs · Peer Scoring Local"]
            L3_GC["GC Add-Before-Drop e Soberania<br/>Refcount por genesis_id (Ignora prev_cid)<br/>Redistribuição: 1 versão / 10 min<br/>Consentimento Granular · purge + Denylist"]
            L3_ENG --> L3_GC
        end
        L3_ID --> L3_ENG
        L3_ORD --> L3_ENG
        L3_CAD --> L3_ENG
    end

    %% =========================================================================
    %% CAMADA 2: DESCOBERTA E PLANO DE CONTROLE (PLUGÁVEL — TRANSPORTE 1-DE-K)
    %% =========================================================================
    subgraph L2["Camada 2 (L2) — Descoberta e Plano de Controle Plugável (Transporte 1-de-K)"]
        direction LR
        L2_FAST["Rede Rápida (Fast Lane)<br/>Relays Nostr (kind: 30078) · Módulo M2<br/>Piso Monotônico created_at<br/>WebRTC ctrl-sync Lateral"]
        L2_SLOW["Rede Lenta Determinística (Canonical Lane)<br/>IPNS: Amino DHT Global (/ipfs/kad/1.0.0)<br/>LAN DHT / mDNS · Delegated Routing HTTP v1<br/>Raízes IPNS: Validity 10 anos + Reprovide (M3)"]
        L2_DISC["Descoberta Dinâmica em 3 Camadas<br/>1. Diretórios IPNS + Nostr (Multi-Curadoria + Capacidades)<br/>2. infra_hints (Fallback Secundário · 3+3)<br/>3. Bootstrap Mínimo + Perfis de Admissão"]
        L2_FAST -. "Cura Cruzada via L3 (10 min)" .- L2_SLOW
    end

    %% =========================================================================
    %% CAMADA 1: TRANSPORTE E ARMAZENAMENTO DE BLOCOS (BASE LARGA — NÃO CONFIÁVEL)
    %% =========================================================================
    subgraph L1["Camada 1 (L1) — Transporte e Armazenamento de Blocos (Produtores Não Confiáveis)"]
        direction LR
        L1_P2P["Malha Comunitária P2P<br/>Autor (Seeder #0) · Desktop (Opt-in)<br/>Web/PWA (Efêmero)<br/>Mobile (Opt-in + Wi-Fi + Energia)"]
        L1_SRV["Nó Comunitário Unificado — Node.js + (Helia + Nostr)<br/>M1 Helia (Pinning · Relay v2 · HTTP ?tier=1/.car/raw)<br/>M4 Espelhos Blossom/HTTP · M5 Publicador Opt-in (op_key)"]
        L1_FALL["Fallbacks e Rede Informal<br/>Blossom (SHA-256 Externo no .car)<br/>HTTP Estático · Bluetooth / USB<br/>Perfis .car A e B (Máx 5 MiB · N1 -> N2)"]
    end

    %% =========================================================================
    %% FLUXOS ENTRE CAMADAS (REGRA DE OURO DAS DEPENDÊNCIAS)
    %% =========================================================================
    L1_P2P -->|"Blocos Brutos (Não Confiáveis)"| L3_ENG
    L1_SRV -->|"Blocos / .car / ?tier=1"| L3_ENG
    L1_FALL -->|"Perfil A / Perfil B Offline"| L3_ENG

    L2_FAST -->|"Candidatos Rápidos (Push)"| L3_ENG
    L2_SLOW -->|"Candidatos Canônicos (Sequence)"| L3_ENG
    L2_DISC -->|"Dicas Consultivas de Nós"| L1_SRV
    L2_DISC -->|"Endereços de Relays / Delegated"| L2_FAST

    L3_CAD -. "Disjuntor 10 min: Pausa Push + Reconcilia (IPNS ou Pull Disjunto)" .-> L2_SLOW
    L3_GC -. "Seeding / Rebroadcast / Reprovide / Espelhos (10 min)" .-> L1_P2P

    L3_GC -->|"Nível 1 Validado e Comitado"| L4_MAN
    L3_GC -->|"Nível 2 em Quarentena (Sob Demanda)"| L5_T2
    L4_CONT -->|"Fonte Única de Verdade (Slots)"| L5_T2
    L4_PRIV -->|"Degradação Graciosa (DEGRADE_TO_TIER1)"| L5_SANDBOX
    L4_CONT -->|"Acionamento Explícito do Usuário"| L5_ADAPT

    classDef layerTop fill:#eef6ff,stroke:#2b6cb0,stroke-width:1.5px,color:#1a202c
    classDef layerSem fill:#f0fff4,stroke:#2f855a,stroke-width:1.5px,color:#1a202c
    classDef layerCore fill:#fff5f5,stroke:#c53030,stroke-width:2px,color:#1a202c
    classDef layerCtrl fill:#fffff0,stroke:#b7791f,stroke-width:1.5px,color:#1a202c
    classDef layerData fill:#f7fafc,stroke:#4a5568,stroke-width:1.5px,color:#1a202c

    class L5_T2,L5_MEDIA,L5_SANDBOX,L5_ADAPT layerTop
    class L4_MAN,L4_CONT,L4_PRIV layerSem
    class L3_ID,L3_ORD,L3_CAD,L3_ENG,L3_GC layerCore
    class L2_FAST,L2_SLOW,L2_DISC layerCtrl
    class L1_P2P,L1_SRV,L1_FALL layerData
```

## 3. Diagrama 2 — Pipeline do Motor Zero-Trust (10 Passos) e Disjuntor de 10 Minutos por Topologia

```mermaid
flowchart TD
    IN["Entrada de Candidatos (L2 / L1)<br/>Nostr · WebRTC ctrl-sync · IPNS · HTTP · .car Perfil B"]

    P1["Passo 1 — Coalescing (2 a 3s)<br/>Agrupa lote multi-canal e elege maior<br/>(epoch, seq_counter, PageRootCID)<br/>Descarta intermediários sem baixar"]

    P2{"Passo 2 — Contém<br/>notfeed-auth/3?"}
    P2_INV{"Invariante 2 <= M < N <= 5,<br/>chaves distintas e PoP<br/>(em migração) válidos?"}
    P2_SIG{"Pelo menos M assinaturas<br/>válidas + migration_chain<br/>íntegra?"}
    P2_FAIL["Rejeição Fail-Closed<br/>Congela Atualizações +<br/>Alerta Crítico de Raízes"]
    P2_TOMB{"status = revoked<br/>(Tombstone)?"}
    P2_DEAD["Encerramento Irreversível<br/>Cessa Seeding e Aceitação"]
    P2_BYP["Aplica Nova epoch / Substituição Atômica<br/>Expulsa Raiz Antiga · Alerta se Redução de M<br/>Dentro de 2/7d: Fura Disjuntor 10m e Cooldown 24h"]

    P3{"Passo 3 — genesis_id na Denylist<br/>ou em Cooldown 24h?"}
    DROP_SILENT["Descarte Operacional<br/>Mantém Último Cache Válido"]

    P4{"Passo 4 — Push pela Rede Rápida?<br/>(Inativo em Somente IPNS)"}
    P4_OPEN{"Disjuntor 10m já fechado<br/>para genesis_id?"}
    P4_CNT{"2ª versão distinta em<br/>menos de 10 minutos?"}
    P4_TRIP["Dispara Disjuntor de 10 min<br/>Fecha Push da Rede Rápida (10 min)<br/>IPNS+Nostr: Consulta IPNS | Somente Nostr: Pull Relays Disjuntos/.car"]
    P4_MONO{"Reconciliação retornou tupla<br/>maior que local?"}
    P4_LAG["Atraso de Propagação (Lag)<br/>Recusa Rollback · Mantém Versão Local<br/>Agenda Rechecagem após 10 min"]

    P5{"Passo 5 — Assinatura op_key (op_bindings),<br/>Allowlist CID (sha2-256 / sha3-512)<br/>e Tupla Inédita Superior?"}

    P6{"Passo 6 — Teto Absoluto<br/>(epoch_started_at em ticks 10m)"}
    P6_SKEW["QUARANTINE_VISUAL<br/>Alerta de Relógio Desregulado<br/>(Dentro da Folga de 7 Dias)"]

    P7{"Passo 7 — Janela Anti-Spam<br/>(Relógio Monotônico Local)<br/>11ª versão inédita em 6h?"}
    P7_LOCK["Ativa Bloqueio Operacional 24h<br/>Congela Pin · Seeding · Rebroadcast · Nostr · M4 · N2"]

    P8{"Passo 8 — Teto Relativo Dinâmico<br/>Salto excede 10 + ticks desde<br/>last_received_local?"}
    P8_QUAR["QUARANTINE_VISUAL<br/>Exige Confirmação Manual<br/>(Mantém Cache Anterior Intacto)"]

    P9["Passo 9 — Quarentena de Nível 1 (L1 -> L3)<br/>Cascata: Cache -> P2P -> Nó Unificado -> Blossom -> HTTP -> infra_hints<br/>Cache Negativo + Backoff p/ Ghost CIDs<br/>Audita: Hash Homogêneo · Anti-DAG-Bomb · 256 KiB<br/>Atestado Cruzado (genesis_id, epoch, seq_counter) · content.json"]
    P9_OK{"Nível 1 100% Válido?"}

    REJECT["REJECT Integral<br/>Limpa Quarentena +<br/>Penalidade de Peer Scoring"]

    P10["Passo 10 — Commit Atômico (L3 -> L4)<br/>GC Add-Before-Drop sob genesis_id (Ignora prev_cid)<br/>Atualiza last_received_local<br/>Redistribuição / Orquestração: 1 versão / 10 min"]

    N2_DEC{"Baixar Nível 2 (theme/)<br/>sob Demanda?"}
    N2_SAN{"Sanitização Nível 2:<br/>HTML/CSS Fechado · Zero JS/SVG<br/>AVIF/WebP até 2048px/4MP · Orçamento OK?"}
    DEG["DEGRADE_TO_TIER1<br/>Descarta theme/ sem Penalizar Peer<br/>Exibe Nível 1 com Estilo Nativo + Aviso"]
    COMMIT["COMMIT Completo<br/>Exibe Nível 1 + Nível 2 em Sandbox sem IPC"]

    %% FLUXO PRINCIPAL
    IN --> P1 --> P2
    P2 -->|"Sim"| P2_INV
    P2 -->|"Não"| P3

    P2_INV -->|"Não (1-de-N, M >= N ou sem PoP)"| REJECT
    P2_INV -->|"Sim"| P2_SIG
    P2_SIG -->|"Não (< M assinaturas ou cadeia quebrada)"| P2_FAIL
    P2_SIG -->|"Sim"| P2_TOMB
    P2_TOMB -->|"Sim"| P2_DEAD
    P2_TOMB -->|"Não (active)"| P2_BYP --> P3

    P3 -->|"Sim"| DROP_SILENT
    P3 -->|"Não"| P4

    P4 -->|"Não (IPNS / .car / Somente IPNS)"| P5
    P4 -->|"Sim"| P4_OPEN
    P4_OPEN -->|"Sim"| DROP_SILENT
    P4_OPEN -->|"Não"| P4_CNT
    P4_CNT -->|"Não (1ª versão)"| P5
    P4_CNT -->|"Sim (Rajada / Replay)"| P4_TRIP --> P4_MONO
    P4_MONO -->|"Sim (Salto Canônico)"| P5
    P4_MONO -->|"Não (Menor/Igual)"| P4_LAG

    P5 -->|"Não (Inválido, Expulso ou Duplicado)"| REJECT
    P5 -->|"Sim"| P6

    P6 -->|"Acima da Folga de 7 Dias"| REJECT
    P6 -->|"Entre Estrito e Folga 7d"| P6_SKEW
    P6 -->|"Dentro do Limite"| P7

    P7 -->|"Sim (11ª em 6h)"| P7_LOCK
    P7 -->|"Não (1 a 10 em 6h)"| P8

    P8 -->|"Sim"| P8_QUAR
    P8 -->|"Não"| P9

    P9 --> P9_OK
    P9_OK -->|"Não"| REJECT
    P9_OK -->|"Sim"| P10

    P10 --> N2_DEC
    N2_DEC -->|"Não (Apenas N1 / Econômico)"| COMMIT
    N2_DEC -->|"Sim"| N2_SAN
    N2_SAN -->|"Violação Visual L5"| DEG
    N2_SAN -->|"Falha de Hash / DAG-Bomb"| REJECT
    N2_SAN -->|"Válido"| COMMIT

    classDef ok fill:#e6fffa,stroke:#2c7a7b,stroke-width:2px,color:#1a202c
    classDef warn fill:#fefcbf,stroke:#b7791f,stroke-width:2px,color:#1a202c
    classDef err fill:#fed7d7,stroke:#c53030,stroke-width:2px,color:#1a202c
    classDef neutral fill:#edf2f7,stroke:#4a5568,stroke-width:1.5px,color:#1a202c

    class COMMIT,P10,P2_BYP ok
    class P6_SKEW,P8_QUAR,DEG,P4_TRIP,P4_LAG,P7_LOCK warn
    class REJECT,P2_FAIL,P2_DEAD err
    class DROP_SILENT neutral
```

## 4. Diagrama 3 — Governança Offline (`2 ≤ M < N ≤ 5`), Delegação Local CSR/TUF, Transporte `1-de-K` e Continuidade de Identidade

```mermaid
flowchart LR
    subgraph HOT["Dispositivo Diário ou Servidor Auto-Hospedado (M5)"]
        direction TB
        GEN_OP["Gera op_key Aleatória Localmente<br/>Cofre Local · Zero Fingerprinting de Hardware<br/>Chave Privada NUNCA sai do Host"]
        CSR["Exporta Apenas Chave Pública<br/>+ Prova de Posse (PoP)"]
        PUB["Assina Ponteiros Operacionais<br/>(seq_counter + PageRootCID)<br/>na epoch Delegada"]
        GEN_OP --> CSR
    end

    subgraph COLD["Custódia Fria — Entropia Independente (Piso Obrigatório 2-de-3: 2 <= M < N <= 5)"]
        direction TB
        R1["R1 — Chave em Uso (Backup A)<br/>Ancorada no Canal 1 (ex.: IPNS)"]
        R2["R2 — Chave em Uso (Backup B)<br/>Ancorada no Canal 2 (ex.: Nostr)"]
        R3["R3 — Chave Reserva Pura Offline (Backup C)<br/>Sem Canal de Rede Associado<br/>Garante Folga N - M >= 1"]
        AUTH3["notfeed-auth/3 Canônico<br/>root_keys (3 a 5) · 2 <= M < N <= 5<br/>epoch · epoch_started_at · status<br/>channels / op_bindings · migration_chain"]
        R1 -->|"Assinatura 1"| AUTH3
        R2 -->|"Assinatura 2"| AUTH3
        R3 -. "Co-assina Offline em Recuperação Atômica" .-> AUTH3
    end

    subgraph NET["Transporte Assíncrono 1-de-K (Canais Plugáveis em L2)"]
        direction TB
        CH_N["Rede Rápida: Nostr<br/>kind: 30078 sob Chave em Uso"]
        CH_I["Rede Lenta: IPNS (Amino DHT)<br/>Sequence = epoch · Validity 10 anos + Reprovide"]
        CH_O["Canais Ortogonais<br/>WebRTC ctrl-sync · .car Perfil B (Bloco 0)"]
    end

    subgraph VER["Leitor / Nó Comunitário Unificado (Motor Zero-Trust — L3)"]
        direction TB
        CHK{"2 <= M < N <= 5,<br/>Pelo menos M Assinaturas Válidas<br/>e migration_chain Íntegra?"}
        V_OK["Aceita Delegação da op_key<br/>(Alerta Transparente se Redução Válida de M)"]
        V_FAIL["M < 2 ou M >= N: REJECT Duro<br/>< M Assinaturas: Fail-Closed + Alerta Crítico"]
        GEN["genesis_id Imutável e Agnóstico<br/>SHA-512(root_keys_0, threshold_0, d)<br/>Sobrevive a Migrações, Canais e Troca de Hash"]
        STATE["Estado Local Indexado por genesis_id<br/>GC Refcount · Anti-Rollback<br/>Janela 6h/24h · Orçamento 2/7d · Denylist"]
        LINKS["Links Externos (page_ref em L4)<br/>genesis_id + Dicas Estáveis de Canais Raiz<br/>(Jamais op_key Efêmera)"]

        CHK -->|"Sim"| V_OK --> GEN --> STATE
        CHK -->|"Não"| V_FAIL
        GEN --- LINKS
    end

    CSR -->|"Apenas Chave Pública + PoP"| AUTH3
    AUTH3 -. "Ativa Mandato em op_bindings" .-> PUB
    AUTH3 -->|"Espelhamento Assíncrono"| CH_N
    AUTH3 -->|"Espelhamento Assíncrono"| CH_I
    AUTH3 -->|"Espelhamento Assíncrono"| CH_O

    CH_N -->|"Basta 1 Canal Vivo (1-de-K)"| CHK
    CH_I -->|"Basta 1 Canal Vivo (1-de-K)"| CHK
    CH_O -->|"Basta 1 Canal Vivo (1-de-K)"| CHK
    PUB -->|"Versões Diárias"| STATE

    classDef cold fill:#edf2f7,stroke:#2d3748,stroke-width:2px,color:#1a202c
    classDef net fill:#fffff0,stroke:#b7791f,stroke-width:1.5px,color:#1a202c
    classDef hot fill:#fff5f5,stroke:#c53030,stroke-width:1.5px,color:#1a202c
    classDef ok fill:#e6fffa,stroke:#2c7a7b,stroke-width:2px,color:#1a202c
    classDef err fill:#fed7d7,stroke:#c53030,stroke-width:2px,color:#1a202c

    class R1,R2,R3,AUTH3 cold
    class CH_N,CH_I,CH_O net
    class GEN_OP,CSR,PUB hot
    class V_OK,GEN,STATE,LINKS ok
    class V_FAIL err
```

## 5. Diagrama 4 — Anatomia Modular do Nó Comunitário Unificado `Node.js + (Helia + Nostr)`

```mermaid
flowchart TB
    %% =========================================================================
    %% CUSTÓDIA OFFLINE DO AUTOR (FORA DO SERVIDOR)
    %% =========================================================================
    subgraph OFFLINE["Fora do Servidor — Máquina Offline do Autor (Custódia Fria)"]
        direction LR
        MASTER["Chaves Mestras Frias (root_keys: 3 a 5)<br/>Entropia Independente · Em Uso + Reserva<br/>PROIBIDAS no Servidor"]
        AUTH3["notfeed-auth/3 (2 <= M < N <= 5)<br/>Aprova Chave Pública + PoP de M5 (CSR/TUF)<br/>Revoga Servidor Invadido via Bypass 2/7d"]
        MASTER --> AUTH3
    end

    %% =========================================================================
    %% NÓ COMUNITÁRIO UNIFICADO: NODE.JS + (HELIA + NOSTR)
    %% =========================================================================
    subgraph NODE["Nó Comunitário Unificado — Node.js + (Helia + Nostr)"]
        direction TB

        subgraph NET_MODS["Módulos de Rede Independentes (Sem Acoplamento Direto Entre Si)"]
            direction LR
            M1["M1. Módulo Helia (L1 + L2 Determinística)<br/>Pinning Homogêneo (sha2-256 / sha3-512)<br/>HTTP Path-Based: ?tier=1 · .car · theme/ · raw<br/>Circuit Relay v2 Limitado · Delegated Routing HTTP v1<br/>Amino DHT (Modo Cliente Padrão ou Servidor)"]
            M2["M2. Módulo Nostr (L2 Rápida)<br/>Relay Nostr Próprio (kind: 30078 / notfeed-auth/3)<br/>Sincronizador de Contas p/ Relays Externos<br/>Piso Monotônico created_at"]
        end

        subgraph CORE_MOD["Núcleo de Mediação e Manutenção (Camada 3 — Cintura Estreita)"]
            direction LR
            L3["Motor Zero-Trust (L3 — Quarentena)<br/>Pipeline 10 Passos · 2 <= M < N <= 5 · Anti-DAG-Bomb<br/>Anti-Spam 10/6h -> 24h · Bypass 2/7d<br/>GC Add-Before-Drop (genesis_id · Ignora prev_cid)<br/>Comando purge + Denylist Unificada"]
            M3["M3. Orquestrador Interno de Manutenção<br/>Reprovide IPNS (Raízes 10a / op_key) antes de 24-48h<br/>Manutenção de Contas Nostr nos Relays<br/>Cura Cruzada Interna (Cadência 10 min · Conforme channels)<br/>Auditoria de Pins e Congelamento 24h"]
            L3 <--> M3
        end

        subgraph ACT_MODS["Módulos de Ação e Publicação (Habilitação Modular)"]
            direction LR
            M4["M4. Espelhamento Externo (Zero-Chave)<br/>Empacota .car Ordenado (N1 -> N2 · até 5 MiB)<br/>Perfil A (page.car) e Perfil B (bundle.notfeed.car)<br/>Fila Assíncrona p/ Blossom e HTTP Estático"]
            M5["M5. Publicador Autorizado (Opt-in · Somente op_key Local)<br/>Gera op_key Localmente (CSR/TUF · Sem HW Fingerprinting)<br/>Diretório Restrito por genesis_id · Cadência 10 min · Sem EXIF/XMP<br/>Assina e Distribui p/ Canais Ativos e Espelhos"]
        end

        M1 -->|"Candidatos IPNS e Blocos Brutos"| L3
        M2 -->|"Eventos Nostr Recebidos"| L3
        M3 -. "Reprovide / Cura (10 min)" .-> M1
        M3 -. "Manutenção de Contas / Cura (10 min)" .-> M2
        M3 -->|"Versão Comitada p/ Espelhamento"| M4
        M5 -->|"Nova Versão Assinada (Submetida a L3)"| L3
    end

    %% =========================================================================
    %% ECOSSISTEMA EXTERNO
    %% =========================================================================
    subgraph EXT["Ecossistema Externo (Clientes, Redes e Espelhos)"]
        direction LR
        EXT_DHT["Amino DHT Global + LAN<br/>Clientes Desktop / Web / Mobile<br/>(Delegated Routing + ?tier=1)"]
        EXT_NOS["Relays Nostr Externos<br/>e Leitores na Rede Rápida"]
        EXT_MIR["Servidores Blossom<br/>(SHA-256 Externo no .car)<br/>e Servidores HTTP Estáticos"]
    end

    M5 -. "Exporta Apenas Chave Pública + PoP" .-> AUTH3
    AUTH3 -. "Delega Mandato da epoch (Se M5 Ativo)" .-> M5
    AUTH3 -->|"Transporte 1-de-K (Zero-Chave)"| M1
    AUTH3 -->|"Transporte 1-de-K (Zero-Chave)"| M2

    M1 <-->|"IPNS · P2P · HTTP · Relay v2"| EXT_DHT
    M2 <-->|"kind: 30078 · Sincronização"| EXT_NOS
    M4 -->|"Republicação .car (Perfis A e B)"| EXT_MIR

    classDef cold fill:#edf2f7,stroke:#2d3748,stroke-width:2px,color:#1a202c
    classDef core fill:#fff5f5,stroke:#c53030,stroke-width:2px,color:#1a202c
    classDef net fill:#fffff0,stroke:#b7791f,stroke-width:1.5px,color:#1a202c
    classDef act fill:#e6fffa,stroke:#2c7a7b,stroke-width:1.5px,color:#1a202c
    classDef ext fill:#f7fafc,stroke:#4a5568,stroke-width:1.5px,color:#1a202c

    class MASTER,AUTH3 cold
    class L3,M3 core
    class M1,M2 net
    class M4,M5 act
    class EXT_DHT,EXT_NOS,EXT_MIR ext
```

## 6. Diagrama 5 — Fluxo de Recuperação Atômica `2-de-3` e Expulsão de Chave Comprometida ou Perdida

```mermaid
flowchart LR
    subgraph E1["Estado Fundador (epoch 1 — Quórum 2-de-3)"]
        direction TB
        R1_OLD["R1 (Chave em Uso)<br/>Canal 1 Ativo (ex.: IPNS)<br/>Íntegra"]
        R2_BAD["R2 (Chave em Uso)<br/>Canal 2 (ex.: Nostr)<br/>ROUBADA ou PERDIDA"]
        R3_RES["R3 (Chave Reserva Offline)<br/>Sem Canal de Rede<br/>Registrada no genesis_id"]
    end

    subgraph REC["Operação Offline de Recuperação Atômica (epoch 2)"]
        direction TB
        R2_NEW["Gera R2_nova Offline<br/>Entropia Independente<br/>Emite Prova de Posse (PoP)"]
        AUTH_E2["Novo notfeed-auth/3 (epoch 2)<br/>Substituição Atômica em 1 Única Época:<br/>root_keys = [R1, R2_nova, R3] · threshold = 2<br/>(Mantém 2 <= M < N <= 5 · Nunca passa por 2-de-2)<br/>Contém Assinaturas R1 + R3 + PoP(R2_nova) + migration_chain"]
        R2_NEW -->|"Chave Pública + PoP"| AUTH_E2
    end

    subgraph TRANS["Transporte Assíncrono 1-de-K (Sem R3 Acessar a Internet)"]
        direction TB
        CANAL["Qualquer Canal Vivo Entrega o Payload:<br/>Canal de R1 (IPNS) · Novo Canal R2_nova<br/>Nós Comunitários · WebRTC ctrl-sync · .car Perfil B"]
    end

    subgraph ZT["Efeito Imediato no Motor Zero-Trust (Leitores e Nós Comunitários)"]
        direction TB
        VAL{"Confere >= 2 Assinaturas<br/>de epoch 1 (R1 + R3),<br/>PoP(R2_nova) e M < N?"}
        UPD["1. Atualiza root_keys -> [R1, R2_nova, R3]<br/>Mantém genesis_id Imutável e GC/Estado Local"]
        SW["2. Encerra Escuta e Reprovide de R2<br/>Passa a Acompanhar R2_nova"]
        BAN["3. Aplica REJECT a Qualquer Artefato<br/>Posterior Assinado por R2 Expulsa"]
        REDIR["4. Redireciona Leitores de page_ref Antigo<br/>via migration_chain (epoch 2 > epoch 1)"]

        VAL -->|"Sim"| UPD --> SW --> BAN --> REDIR
    end

    R1_OLD -->|"Assinatura 1 (Quórum epoch 1)"| AUTH_E2
    R3_RES -->|"Assinatura 2 Offline (Quórum epoch 1)"| AUTH_E2
    R2_BAD -. "Expulsa do Conjunto root_keys" .-> BAN
    AUTH_E2 -->|"Payload Co-assinado"| CANAL --> VAL

    classDef ok fill:#e6fffa,stroke:#2c7a7b,stroke-width:2px,color:#1a202c
    classDef cold fill:#edf2f7,stroke:#2d3748,stroke-width:2px,color:#1a202c
    classDef bad fill:#fed7d7,stroke:#c53030,stroke-width:2px,color:#1a202c
    classDef net fill:#fffff0,stroke:#b7791f,stroke-width:1.5px,color:#1a202c

    class R1_OLD,R3_RES,AUTH_E2 cold
    class R2_BAD,BAN bad
    class CANAL net
    class R2_NEW,VAL,UPD,SW,REDIR ok
```

## 7. Convenções Visuais dos Diagramas

- **Linhas sólidas (`-->`):** fluxo direto de dados, validação obrigatória ou dependência estrutural entre camadas e etapas do pipeline.
- **Linhas tracejadas (`-.->`):** ações de controle assíncronas, delegação de mandato, cura cruzada sob cadência de 10 minutos, co-assinatura de contingência ou acionamento do Disjuntor da Rede Rápida.
- **Semântica de cores:**
  - **Verde / Ciano:** desfechos aceitos (`COMMIT`), validações aprovadas, módulos de ação e invariantes perpétuas (`genesis_id`).
  - **Âmbar / Amarelo:** desvios protetivos sem corrupção criptográfica (`QUARANTINE_VISUAL`, `DEGRADE_TO_TIER1`, disparo do Disjuntor de 10 minutos, atraso de propagação e bloqueio operacional de 24 horas) e canais de transporte L2.
  - **Vermelho:** rejeições duras (`REJECT`), falhas *fail-closed* (`< M` assinaturas), chaves expulsas e encerramentos irreversíveis (*tombstone*).
  - **Cinza / Ardósia:** custódia fria offline (`root_keys` e documentos de governança).
