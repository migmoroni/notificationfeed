# Arquitetura de Distribuição de Páginas — notfeed v1.2.2

> **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> **Versão:** v1.2.2 (Especificação Consolidada)  
> **Natureza:** Especificação puramente arquitetural (sem código), redigida com linguagem normativa (RFC 2119)  
> **Status:** Normativo — Referência Oficial

---

## Visão Rápida

A **Arquitetura de Distribuição de Páginas** do notfeed define uma rede descentralizada, autossuficiente e orientada a verificação criptográfica local (*Zero-Trust*) para publicar, descobrir, autenticar e entregar identidades públicas e páginas-portal estáticas.

O desenho segue o **Modelo em Ampulheta (*Hourglass Model*)** em cinco camadas:

- **Base larga e substituível (L1 e L2):** blocos endereçados por conteúdo (IPFS / `.car` / Blossom / HTTP estático / P2P) e canais de descoberta plugáveis (IPNS sobre Amino DHT + LAN/mDNS, Nostr + WebRTC *ctrl-sync* e Nó Comunitário Unificado `Node.js + (Helia + Nostr)`), operados sob transporte assíncrono `1-de-K`.
- **Cintura estreita e invariante (L3):** identidade agnóstica a transporte (`notfeed-auth/3`), quórum criptográfico offline obrigatório `2 ≤ M < N ≤ 5` (piso mínimo `2-de-3` com Chaves em Uso e Chaves Reserva de entropia independente), delegação local de `op_key` (CSR/TUF sem vinculação a hardware), `genesis_id` perpétuo, `migration_chain`, agilidade de CID (`sha2-256` / `sha3-512`), `seq_counter`, disjuntor de 10 minutos por topologia, anti-spam (`10 em 6h → 24h`), Motor Zero-Trust (pipeline de 10 passos), GC *Add-Before-Drop* e soberania local (`purge` + *denylist*).
- **Topo largo e extensível (L4 e L5):** páginas em 2 níveis sob um único `PageRootCID` — Nível 1 semântico obrigatório (`manifest.json` + `content.json`) com degradação graciosa e privacidade passiva (*No Auto-Fetch*), e Nível 2 visual opcional (`theme/`) com *slots* anti-spoofing (`data-nf-block`), allowlists fechadas de HTML5/CSS, mídia exclusiva AVIF/WebP estáticos (zero JS, zero SVG) e isolamento sem IPC.

---

## Série Normativa (Partes 1 a 11)

| Parte | Arquivo | Escopo Coberto (notfeed v1.2.2) |
| :--- | :--- | :--- |
| **Parte 1** | [01-visao-geral-e-modelo-em-camadas.md](01-visao-geral-e-modelo-em-camadas.md) | Visão geral, fronteiras de escopo (separação da futura rede de Notificações/Posts), pilha em 5 camadas (Ampulheta), convenções RFC 2119 e glossário normativo unificado. |
| **Parte 2** | [02-rfc-001-a-plano-de-dados-e-topologia.md](02-rfc-001-a-plano-de-dados-e-topologia.md) | **NOTFEED-RFC-001 (Parte A):** Camada 1 — papéis operacionais, Nó Comunitário Unificado `Node.js + (Helia + Nostr)` (módulos M1–M5 e perfis), espelhamento Blossom/HTTP, perfis `.car` A e B, desacoplamento de hash e cascata de entrega. |
| **Parte 3** | [03-rfc-001-b-plano-de-controle-e-descoberta.md](03-rfc-001-b-plano-de-controle-e-descoberta.md) | **NOTFEED-RFC-001 (Parte B):** Camada 2 — plano de controle plugável em duas pistas (Nostr + WebRTC *ctrl-sync* e IPNS sobre Amino DHT + LAN/mDNS), Módulo Nostr (M2), Orquestrador Interno (M3), Delegated Routing HTTP v1, *reprovide* colaborativo e descoberta dinâmica em 3 camadas. |
| **Parte 4** | [04-rfc-002-a-identidade-e-quorum-m-de-n.md](04-rfc-002-a-identidade-e-quorum-m-de-n.md) | **NOTFEED-RFC-002 (Parte A):** Camada 3 — identidade agnóstica a transporte (`notfeed-auth/3`), quórum offline obrigatório `2 ≤ M < N ≤ 5` (piso `2-de-3`), Chaves em Uso vs. Chaves Reserva com entropia independente, delegação local de `op_key` (CSR/TUF sem trava de hardware), recuperação atômica, custódia do Módulo M5, `genesis_id` e `migration_chain`. |
| **Parte 5** | [05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) | **NOTFEED-RFC-002 (Parte B):** Camada 3 — agilidade de CID (`sha2-256` / `sha3-512`), `seq_counter`, tupla `(epoch, seq_counter, PageRootCID)`, disciplina e Disjuntor de 10 minutos por topologia, *coalescing*, ticks com folga de *clock skew* (7 dias), anti-spam (`10/6h → 24h`), `AUTHORITY_BYPASS` (`2/7d`) e proteção contra *Ghost CIDs*. |
| **Parte 6** | [06-rfc-002-c-motor-zero-trust-gc-e-soberania.md](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md) | **NOTFEED-RFC-002 (Parte C):** Camada 3 — área de quarentena, pipeline normativo de 10 passos do Motor Zero-Trust, separação de falhas (N1 vs. N2), limites anti-DAG-Bomb, *peer scoring* local, GC *Add-Before-Drop* imune a `prev_cid` e soberania local (`purge` + *denylist*). |
| **Parte 7** | [07-rfc-003-a-paginas-2-niveis-e-nivel-1.md](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md) | **NOTFEED-RFC-003 (Parte A):** Camada 4 — árvore UnixFS em 2 níveis sob um único `PageRootCID`, compartilhamento estrutural, `manifest.json` (atestado cruzado `genesis_id + epoch + seq_counter`), `content.json` (`notfeed-content/1`), `page_ref` agnóstico de raiz, `extensions`, degradação graciosa e privacidade passiva (*No Auto-Fetch*). |
| **Parte 8** | [08-rfc-003-b-apresentacao-segura-nivel-2.md](08-rfc-003-b-apresentacao-segura-nivel-2.md) | **NOTFEED-RFC-003 (Parte B):** Camada 5 — subárvore opcional `theme/`, *slots* anti-spoofing (`data-nf-block`), allowlists fechadas de HTML5/CSS, proibição de JS e SVG, mídia exclusiva AVIF/WebP estáticos, isolamento sem IPC e orçamento consolidado L1–L5. |
| **Parte 9** | [09-avaliacao-de-seguranca-e-modelo-de-ameacas.md](09-avaliacao-de-seguranca-e-modelo-de-ameacas.md) | Avaliação de segurança, perfil de adversários (A1–A8), matriz de rastreabilidade *Red Team* (T01–T25), cenários compostos de falha, fronteiras conscientes de risco residual e caminhos limpos de evolução. |
| **Parte 10** | [10-diagramas-arquiteturais-mermaid.md](10-diagramas-arquiteturais-mermaid.md) | Cinco diagramas Mermaid oficiais: pilha em 5 camadas (Ampulheta), pipeline do Motor Zero-Trust, governança offline (`2 ≤ M < N ≤ 5`) + CSR/TUF, anatomia modular do Nó Unificado e fluxo de recuperação atômica `2-de-3`. |
| **Parte 11** | [11-checklist-mestre-de-conformidade.md](11-checklist-mestre-de-conformidade.md) | Checklist Mestre de Conformidade Arquitetural (C0 a C5), matriz de aplicabilidade por perfil de implementação e tabela de conferência rápida de constantes, governança e orçamentos. |

---

## Anexos Operacionais e de Aceitação (Documentos 12 a 14)

| Documento | Arquivo | Escopo Coberto |
| :--- | :--- | :--- |
| **Documento 12** | [12-roteiro-testes-conformidade-e-red-team.md](12-roteiro-testes-conformidade-e-red-team.md) | Roteiro conceitual de testes de conformidade (suítes C0–C5) e cenários compostos de *Red Team* (RT-01 a RT-06), com critérios de aprovação (*Release Gate*). |
| **Documento 13** | [13-plano-aceitacao-servidores-comunitarios.md](13-plano-aceitacao-servidores-comunitarios.md) | Plano de aceitação e certificação do Nó Comunitário Unificado `Node.js + (Helia + Nostr)` cobrindo Módulos A a J, cenários `SRV-RT-01` a `SRV-RT-05` e matriz de *Release Gate* por perfil. |
| **Documento 14** | [14-guia-dimensionamento-operadores-no-unificado.md](14-guia-dimensionamento-operadores-no-unificado.md) | Guia de dimensionamento, boas práticas operacionais, Amino DHT (Modo Cliente vs. Servidor), custódia, privacidade, observabilidade e tabela estática de capacidade para operadores voluntários. |

---

## Convenções da Série

- Cada documento é autossuficiente e sincronizado em constantes, nomes de campos, regras criptográficas e fronteiras entre camadas com toda a série v1.2.2.
- A rede de **Notificações e Posts** de alta frequência permanece estritamente fora do escopo desta arquitetura (acoplando-se futuramente apenas via `extensions` em L4 e adaptadores sob consentimento em L5).
