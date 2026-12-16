# Parte 1 de 11 — Visão Geral, Fronteiras de Escopo, Modelo em 5 Camadas e Glossário Normativo

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `01-visao-geral-e-modelo-em-camadas.md`
> - **Status:** Normativo — Referência Mestre da Série
> - **Escopo:** Princípios fundadores, fronteiras do sistema, arquitetura em cinco camadas (Modelo em Ampulheta), convenções normativas e glossário unificado.

## 1. Visão Geral e Princípios Arquiteturais

A **Arquitetura de Distribuição de Páginas** do notfeed especifica uma rede descentralizada, autossuficiente e orientada a verificação criptográfica local (*Zero-Trust*) para publicar, descobrir, autenticar e entregar identidades públicas e páginas-portal estáticas.

Uma página notfeed atua como o ponto de ancoragem soberano de uma pessoa, projeto ou organização: um artefato estático, leve, versionado e criptograficamente verificável (documento IPFS identificado por `PageRootCID`) que reúne apresentação, hiperlinks, referências a outras páginas e ponteiros para feeds ou protocolos externos. Todo o desenho subordina-se a cinco princípios arquiteturais inegociáveis:

1. **Autonomia sem ponto único de falha:** o autor origina e distribui a página a partir do próprio dispositivo (*Seeder #0*) ou de um nó pessoal auto-hospedado sem depender de registros de domínio (DNS), autoridades certificadoras (TLS) ou servidores centrais proprietários.
2. **Desconfiança absoluta do transporte (*Zero-Trust*):** nenhum relay, nó DHT, servidor comunitário, CDN ou par P2P possui autoridade sobre o conteúdo. Toda decisão de autenticidade, frescor e integridade ocorre localmente na CPU do cliente antes de qualquer persistência ou exibição.
3. **Resiliência offline e degradação graciosa:** páginas podem circular fisicamente sem acesso à internet em pacotes autoautenticáveis e degradam de forma nativa para o núcleo semântico mínimo sob redes congestionadas ou móveis restritas.
4. **Parcimônia e caráter estático:** páginas-portal mudam com baixa frequência. O protocolo impõe disciplina de publicação, limites rígidos de tamanho e proteções contra abuso para preservar banda, armazenamento e bateria da malha comunitária.
5. **Longevidade por separação de camadas:** transporte, canais de descoberta, algoritmos de hash, curvas de assinatura e camada visual evoluem de forma independente sem quebrar identidades históricas (`genesis_id`), links existentes ou garantias de segurança.

## 2. Fronteiras de Escopo e Separação entre Redes

Esta especificação define um sistema completo e autônomo. Delimitar o que permanece fora de escopo protege a previsibilidade, o baixo custo operacional e a resistência a falhas da rede de páginas.

| Dimensão | Dentro do Escopo (Rede de Páginas v1.2.2) | Fora do Escopo (Sistemas Separados) |
| :--- | :--- | :--- |
| **Natureza do Conteúdo** | Identidades públicas persistentes e páginas-portal estáticas com baixa cadência de alteração. | Fluxos contínuos de alta frequência (microblogging, timelines, comentários, reações ou mensageria instantânea). |
| **Notificações e Posts** | Apenas referenciados como ponteiros ou destinos declarados no contrato semântico da página. | A **Rede de Distribuição de Notificações e Posts** constitui uma segunda arquitetura independente, com transporte, topologia e retenção próprios. |
| **Protocolos Externos** | Declaração estruturada de referências (`rss`, `atom`, `https`, `gemini`, `nostr`) no conteúdo validado, consumidas sob consentimento explícito. | Hospedagem, indexação global ou moderação de redes externas e feeds de terceiros. |
| **Execução Dinâmica** | Marcação declarativa estática e estilos fechados sem código executável. | Aplicações web dinâmicas, scripts de cliente (JavaScript), gráficos vetoriais executáveis (SVG) ou conteúdo ativo embarcado. |
| **Descoberta Humana** | Verificação criptográfica contínua após o primeiro contato e encadeamento verificável de migrações. | Resolução global de nomes legíveis por humanos (equivalente a DNS) ou certificação centralizada de identidade civil. |

## 3. Mapa Estrutural da Série Normativa

A especificação completa da Arquitetura de Distribuição de Páginas v1.2.2 organiza-se em **onze documentos normativos** acompanhados de **três anexos operacionais e de aceitação**, todos autossuficientes e sincronizados entre si:

| Parte / Doc | Arquivo | Documento / Escopo |
| :--- | :--- | :--- |
| **Parte 1** | [01-visao-geral-e-modelo-em-camadas.md](01-visao-geral-e-modelo-em-camadas.md) | Visão geral, fronteiras, modelo em 5 camadas (Ampulheta) e glossário normativo. |
| **Parte 2** | [02-rfc-001-a-plano-de-dados-e-topologia.md](02-rfc-001-a-plano-de-dados-e-topologia.md) | **NOTFEED-RFC-001 (Parte A):** Camada 1 — papéis operacionais, Nó Comunitário Unificado `Node.js + (Helia + Nostr)` (módulos M1–M5), espelhamento externo, perfis `.car` e cascata de entrega. |
| **Parte 3** | [03-rfc-001-b-plano-de-controle-e-descoberta.md](03-rfc-001-b-plano-de-controle-e-descoberta.md) | **NOTFEED-RFC-001 (Parte B):** Camada 2 — plano de controle plugável em duas pistas (Nostr e IPNS), Módulo Nostr (M2), Orquestrador Interno (M3) e descoberta dinâmica em 3 camadas. |
| **Parte 4** | [04-rfc-002-a-identidade-e-quorum-m-de-n.md](04-rfc-002-a-identidade-e-quorum-m-de-n.md) | **NOTFEED-RFC-002 (Parte A):** Camada 3 — identidade agnóstica a transporte (`notfeed-auth/3`), quórum offline obrigatório `2 ≤ M < N ≤ 5` (piso `2-de-3`), Chaves em Uso vs. Reserva, entropia independente, delegação local CSR/TUF, recuperação atômica, `genesis_id` e `migration_chain`. |
| **Parte 5** | [05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md) | **NOTFEED-RFC-002 (Parte B):** Camada 3 — agilidade de CID (`sha2-256` / `sha3-512`), `seq_counter`, disjuntor de 10 minutos por topologia, cadência e anti-spam. |
| **Parte 6** | [06-rfc-002-c-motor-zero-trust-gc-e-soberania.md](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md) | **NOTFEED-RFC-002 (Parte C):** Camada 3 — pipeline de 10 passos em quarentena, *peer scoring*, coleta de lixo por *refcount* e soberania local. |
| **Parte 7** | [07-rfc-003-a-paginas-2-niveis-e-nivel-1.md](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md) | **NOTFEED-RFC-003 (Parte A):** Camada 4 — árvore em 2 níveis, `manifest.json`, contrato `content.json`, `page_ref` agnóstico de raiz, degradação graciosa e privacidade passiva. |
| **Parte 8** | [08-rfc-003-b-apresentacao-segura-nivel-2.md](08-rfc-003-b-apresentacao-segura-nivel-2.md) | **NOTFEED-RFC-003 (Parte B):** Camada 5 — `theme/`, *slots* anti-spoofing, allowlists HTML/CSS, mídia AVIF/WebP (zero SVG/JS), isolamento e orçamento consolidado. |
| **Parte 9** | [09-avaliacao-de-seguranca-e-modelo-de-ameacas.md](09-avaliacao-de-seguranca-e-modelo-de-ameacas.md) | Avaliação de segurança, perfil de adversários, matriz de rastreabilidade *red team* e fronteiras conscientes de risco residual. |
| **Parte 10** | [10-diagramas-arquiteturais-mermaid.md](10-diagramas-arquiteturais-mermaid.md) | Cinco diagramas Mermaid definitivos da pilha, do pipeline Zero-Trust, da governança `2 ≤ M < N ≤ 5` + CSR/TUF, do Nó Unificado e da recuperação atômica `2-de-3`. |
| **Parte 11** | [11-checklist-mestre-de-conformidade.md](11-checklist-mestre-de-conformidade.md) | Checklist Mestre de Conformidade Arquitetural, matriz de aplicabilidade por perfil e tabela de conferência rápida. |
| **Doc 12** | [12-roteiro-testes-conformidade-e-red-team.md](12-roteiro-testes-conformidade-e-red-team.md) | Anexo Operacional — Roteiro conceitual de testes de conformidade (C0–C5) e cenários compostos de *Red Team* (RT-01 a RT-06). |
| **Doc 13** | [13-plano-aceitacao-servidores-comunitarios.md](13-plano-aceitacao-servidores-comunitarios.md) | Anexo Operacional — Plano de aceitação do Nó Comunitário Unificado `Node.js + (Helia + Nostr)` (Módulos A–J e cenários `SRV-RT-01` a `SRV-RT-05`). |
| **Doc 14** | [14-guia-dimensionamento-operadores-no-unificado.md](14-guia-dimensionamento-operadores-no-unificado.md) | Anexo Operacional — Guia de dimensionamento e boas práticas operacionais para operadores do Nó Comunitário Unificado. |

## 4. Modelo Arquitetural em 5 Camadas (Ampulheta / *Hourglass Model*)

O modelo OSI clássico de sete camadas não se ajusta adequadamente a protocolos distribuídos modernos, pois comprime identidade, endereçamento por conteúdo, descoberta e apresentação dentro de uma única camada de aplicação. Para organizar a arquitetura segundo práticas consolidadas de sistemas distribuídos resilientes, o notfeed adota o **Modelo em Ampulheta (*Hourglass Model*)**:

- **Base larga e substituível (Camadas 1 e 2):** múltiplos meios de transporte, armazenamentos e redes de descoberta plugáveis operam em paralelo e podem ser combinados, trocados ou expandidos ao longo do tempo.
- **Cintura estreita e invariante (Camada 3):** um único núcleo protocolar fino, rigoroso e agnóstico a transporte centraliza identidade, quórum offline `2 ≤ M < N ≤ 5`, verificação criptográfica, ordenação e proteção contra abuso sobre o documento IPFS (`PageRootCID`).
- **Topo largo e extensível (Camadas 4 e 5):** contratos semânticos versionados e apresentações visuais seguras evoluem independentemente da infraestrutura subjacente.

### 4.1 Tabela Mestre das Cinco Camadas

| Camada | Nome | Responsabilidade Estrita | Artefatos e Mecanismos Principais | Substituibilidade |
| :--- | :--- | :--- | :--- | :--- |
| **L5** | **Apresentação e Consumo** | Renderização visual segura e acionamento consentido de recursos externos. | Nível 2 opcional (`theme/`), *slots* declarativos anti-spoofing, HTML/CSS sob allowlist fechada, mídia AVIF/WebP estática (zero JS/SVG), isolamento sem IPC e adaptadores externos. | **Alta** — novos estilos, temas padrão ou adaptadores entram sem alterar L1–L4. |
| **L4** | **Contrato Semântico (Nível 1)** | Definição estrutural mínima e completa da página independente de aparência. | `manifest.json` único na raiz (atestado cruzado `genesis_id + epoch + seq_counter`), `content.json` versionado (com `extensions` e `page_ref` agnóstico de raiz), degradação graciosa e proibição de pré-busca automática (*No Auto-Fetch*). | **Baixa** — evolui apenas por versionamento explícito compatível. |
| **L3** | **Núcleo Protocolar (*Cintura Estreita*)** | Autenticação agnóstica a transporte, ordenação, agilidade criptográfica, blindagem e persistência segura. | Identidade agnóstica (`notfeed-auth/3`), quórum offline obrigatório `2 ≤ M < N ≤ 5` (piso `2-de-3`, Chaves em Uso + Reserva com entropia independente), delegação local de `op_key` (CSR/TUF sem trava de hardware), recuperação atômica, `genesis_id` imutável, `migration_chain`, allowlist de CID (`sha2-256` / `sha3-512`), `seq_counter`, disjuntor de 10 minutos por topologia, cadência, anti-spam (`10/6h → 24h`), Motor Zero-Trust e GC por *refcount*. | **Invariante** — define o que é uma página válida no ecossistema. |
| **L2** | **Descoberta e Plano de Controle** | Localização e propagação assíncrona (`1-de-K`) de ponteiros assinados e listas de infraestrutura. | Canais de descoberta plugáveis declarados em `channels`: **Rede Rápida** (Nostr + WebRTC *ctrl-sync*) e **Rede Lenta Determinística** (IPNS sobre Amino DHT global + LAN DHT/mDNS), suportando IPNS + Nostr, Somente IPNS, Somente Nostr ou multi-canal; Módulo Nostr (M2) e Orquestrador Interno (M3) no Nó Unificado; Delegated Routing HTTP v1; *reprovide* colaborativo; descoberta em 3 camadas. | **Totalmente intercambiável** — novos canais ou DHTs paralelas acoplam-se sem alterar L3–L5. |
| **L1** | **Transporte e Armazenamento de Blocos** | Movimentação de bytes brutos e snapshots empacotados sem atribuição de confiança. | *Seeder #0*, malha P2P/WebRTC, Nó Comunitário Unificado `Node.js + (Helia + Nostr)` (M1 Helia, M4 Espelhamento Blossom/HTTP, M5 Publicador *opt-in*), Blossom, HTTP estático, pacotes `.car` (Perfis A e B) e entrega física offline (Bluetooth/USB). | **Totalmente intercambiável** — tratada integralmente como não confiável por L3. |

### 4.2 Contratos de Fronteira entre Camadas

- **Fronteira L1 ↔ L2:** a Camada 2 entrega ponteiros e dicas de localização (`PageRootCID`, endereços de nós e pistas de fallback); a Camada 1 entrega exclusivamente fluxos de blocos endereçados por conteúdo ou pacotes `.car`, sem interpretar regras de governança. Em nós que coabitam Helia e Nostr no mesmo runtime, os dois módulos **NÃO DEVEM** trocar confiança diretamente entre si; toda mediação passa por L3.
- **Fronteira L2 ↔ L3:** a Camada 2 atua como produtora não confiável de candidatos (documentos de autoridade `notfeed-auth/3` e ponteiros operacionais) e recebe de volta da Camada 3 comandos disciplinados de reconciliação (acionamento do IPNS ou *pull* em conjuntos disjuntos de relays pelo disjuntor de 10 minutos) ou de redistribuição consentida.
- **Fronteira L3 ↔ L4:** a Camada 3 só expõe à Camada 4 artefatos do Nível 1 já autenticados, íntegros e comitados sob o `genesis_id`. Falhas na Camada 3 nunca alcançam a Camada 4.
- **Fronteira L4 ↔ L5:** a Camada 4 fornece o conteúdo semântico validado como fonte única de verdade; a Camada 5 aplica apresentação opcional sobre esse conteúdo sem jamais alterá-lo, ocultá-lo ou contornar suas regras de destino seguro.

### 4.3 Regra de Ouro das Dependências e Invariantes de Evolução

1. **Isolamento superior:** as Camadas 4 e 5 **NÃO DEVEM** depender da origem de transporte de um bloco ou ponteiro. Uma página recebida via Nostr e WebRTC, via Amino DHT e HTTP estático ou via Bluetooth offline apresenta comportamento idêntico após cruzar a Camada 3.
2. **Desconfiança inferior:** qualquer dado oriundo das Camadas 1 e 2 **DEVE** ser tratado pela Camada 3 como potencialmente adulterado, atrasado, duplicado ou hostil até a conclusão da validação em quarentena.
3. **Evolução sem ruptura:**
   - **Expansão de transporte, canais e DHT (L1–L2):** a Rede Lenta Determinística opera sobre a Amino DHT global somada a LAN/mDNS para garantir resistência imediata contra *Eclipse* e ausência de *Cold Start*. Novas DHTs comunitárias paralelas, canais de descoberta adicionais ou protocolos de transporte acoplam-se diretamente em L1–L2 por meio de `channels` em `notfeed-auth/3`, sem alterar o `genesis_id` nem o formato de página.
   - **Transição criptográfica de hash e assinaturas (L3):** a allowlist fechada de CIDs prevê `sha2-256` como padrão global e `sha3-512` (família Keccak/esponja) como opção nativa, permitindo alternar famílias matemáticas entre versões sem alterar `genesis_id` nem quebrar hospedagem em Blossom. Na governança, a allowlist de curvas de `root_keys` (`Ed25519`, `secp256k1` e futuras chaves pós-quânticas) permite migrações atômicas via `migration_chain` preservando integralmente o `genesis_id`.

## 5. Convenções Normativas (RFC 2119)

Em todos os documentos desta especificação, as palavras-chave abaixo, quando grafadas em maiúsculas e negrito, devem ser interpretadas exatamente conforme a RFC 2119:

- **DEVE** / **OBRIGATÓRIO:** requisito absoluto da especificação.
- **NÃO DEVE** / **PROIBIDO:** proibição absoluta da especificação.
- **DEVERIA** / **RECOMENDADO:** comportamento fortemente aconselhado, do qual uma implementação só deve divergir diante de justificativa técnica clara e impacto plenamente compreendido.
- **NÃO DEVERIA** / **NÃO RECOMENDADO:** comportamento desaconselhado, exigindo justificativa rigorosa caso adotado.
- **PODE** / **OPCIONAL:** recurso verdadeiramente facultativo que preserva interoperabilidade plena com implementações que não o adotem.

## 6. Glossário Normativo Unificado

### 6.1 Identidade e Governança (Camada 3)

- **Chaves Mestras Frias (`root_keys`):** conjunto de `3 ≤ N ≤ 5` chaves públicas criptograficamente distintas mantidas offline com **entropia independente obrigatória** e backups físicos separados (allowlist: `Ed25519`, `secp256k1` e futuras chaves pós-quânticas). Dividem-se em duas categorias operacionais:
  - **Chaves em Uso (Raízes de Canal):** chaves mestras frias associadas a endereços estáveis de descoberta na Camada 2 (por exemplo, raiz ancorada em IPNS ou conta raiz ancorada em Nostr).
  - **Chaves Reserva (Raízes de Contingência):** chaves mestras frias puras, sem canal de rede associado, registradas desde a fundação em `root_keys` e participantes do cálculo imutável do `genesis_id`, utilizadas para recuperação atômica em caso de perda ou roubo de outra chave.
- **Chaves Operacionais Quentes (`op_key`):** chaves aleatórias geradas **localmente** em cada dispositivo cotidiano ou no Módulo Publicador Autorizado (M5) de um nó pessoal auto-hospedado para uma `epoch` específica (modelo CSR/TUF). Sua chave privada nunca sai do host de origem, nunca é derivada das chaves mestras e não utiliza *fingerprinting* físico de hardware.
- **Época (`epoch`):** número inteiro positivo estritamente sequencial (`1, 2, 3...`) que identifica o mandato de governança e de chaves operacionais. Avança apenas em rotações operacionais, substituições atômicas de raízes, alterações de canais/quórum ou *tombstone*.
- **`epoch_started_at`:** marca temporal Unix de início de uma época, selada no documento de autoridade pelo quórum frio e utilizada como âncora do teto absoluto de cadência.
- **Documento de Autoridade (`notfeed-auth/3`):** procuração criptográfica canônica dividida em **Bloco de Governança** agnóstico a transporte (`root_keys`, `threshold`, `epoch`, `epoch_started_at`, `status`, `migration`, `migration_chain` e `≥ M` assinaturas) e **Bloco de Vínculos de Descoberta** plugável (`channels` e `op_bindings`).
- **Quórum Criptográfico Offline (`2 ≤ M < N ≤ 5`):** invariante obrigatória pela qual todo documento `notfeed-auth/3` exige pelo menos `M ≥ 2` assinaturas válidas de chaves distintas em `root_keys` e mantém permanentemente pelo menos uma chave de contingência (`N - M ≥ 1`, piso mínimo `2-de-3`, teto `N ≤ 5`). O quórum é estritamente criptográfico e offline; o transporte na rede permanece assíncrono `1-de-K`.
- **Substituição Atômica de Raízes:** regra pela qual a expulsão de uma chave perdida ou comprometida e a inclusão de sua substituta (com *proof of possession*) ocorrem em uma única `epoch`, preservando `M < N` em todos os estados de `migration_chain`.
- **`genesis_id`:** identificador eterno, imutável e agnóstico a transporte de uma página, calculado como o hash `SHA-512` da tupla fundadora canônica `(root_keys_0, threshold_0, d)`. Serve de chave primária perpétua para o armazenamento local, coleta de lixo, anti-rollback, bloqueios e *denylist*.
- **`migration_chain`:** lista ordenada e compacta embutida no `notfeed-auth/3` contendo todos os certificados históricos de substituição de chaves raiz ou alteração de governança desde o gênese, garantindo continuidade verificável offline.
- ***Tombstone*:** estado terminal `status = revoked` emitido em `notfeed-auth/3` sob quórum `2 ≤ M < N ≤ 5` para encerrar definitivamente e de forma irreversível uma página.

### 6.2 Controle, Ordenação e Cadência (Camadas 2 e 3)

- **Rede Rápida (*Fast Lane*):** pista de controle composta por relays Nostr (`kind: 30078`) e troca lateral WebRTC *ctrl-sync*, orientada à entrega de baixa latência de ponteiros `PageRootCID`.
- **Rede Lenta Determinística (*Canonical Lane*):** pista de controle composta por IPNS sobre a Amino DHT global (`/ipfs/kad/1.0.0`) e LAN DHT (`/ipfs/lan/kad/1.0.0`) / mDNS, orientada à previsibilidade e convergência determinística pela ordenação nativa `Sequence`.
- **Piso Monotônico de `created_at`:** regra no publicador Nostr que assegura carimbo de tempo estritamente superior ao maior valor observado nos relays para aquela página (`maior observado + 1s`), evitando rejeição por relógio local atrasado.
- **Delegated Routing HTTP v1:** mecanismo pelo qual clientes leves (Web/PWA, Mobile e nós enxutos) consultam a Rede Lenta Determinística através de servidores comunitários sem operar servidores Kademlia completos.
- ***Reprovide* Colaborativo:** republicação periódica na Amino DHT dos bytes já assinados de registros IPNS (em especial raízes IPNS frias com validade de 10 anos e ponteiros operacionais IPNS) por clientes Desktop consentidos e servidores comunitários, sem acesso a chaves privadas.
- **`seq_counter`:** contador lógico inteiro positivo de 32 bits (`1` a `4.294.967.295`), reiniciado em `1` a cada nova `epoch` e transportado de forma idêntica no `manifest.json`, no Nostr, no IPNS e em pacotes `.car`.
- **Tupla de Ordenação `(epoch, seq_counter, PageRootCID)`:** critério lexicográfico exclusivo adotado pelo Motor Zero-Trust para eleger a versão mais recente de uma página sem depender de relógios de terceiros.
- **Disjuntor da Rede Rápida (10 minutos):** mecanismo no cliente que, ao receber uma segunda versão válida distinta do mesmo `genesis_id` em menos de 10 minutos via *push* na Rede Rápida, pausa por 10 minutos novas entregas *push* dessa pista e reconcilia a ponta conforme a topologia de canais (consulta determinística ao IPNS em páginas IPNS + Nostr; *pull* + *coalescing* em conjuntos disjuntos de relays e URL `.car` Perfil B em páginas Somente Nostr; inativo em páginas Somente IPNS), sempre com proteção estrita anti-rollback.
- **Consolidação em Lote (*Coalescing*):** agrupamento breve (2 a 3 segundos) de candidatos recebidos simultaneamente de múltiplos canais para selecionar apenas a maior tupla válida, descartando intermediários e prevenindo falsos bloqueios anti-spam.
- **Orçamento de `AUTHORITY_BYPASS`:** regra que permite a eventos `notfeed-auth/3` válidos furar imediatamente pausas de 10 minutos e bloqueios operacionais de 24 horas até o limite de **2 rotações de `epoch` por janela deslizante de 7 dias** por `genesis_id`.
- ***Ghost CID*:** ponteiro criptograficamente assinado que referencia um `PageRootCID` cujos blocos não existem ou não são entregues pela rede, mitigado por cache negativo temporário com *backoff* exponencial e cota local de falhas.

### 6.3 Transporte, Descoberta e Armazenamento (Camadas 1, 2 e 3)

- ***Seeder #0*:** o próprio dispositivo do autor (ou o Módulo Publicador Autorizado M5 de um nó pessoal auto-hospedado) atuando como fonte inicial de blocos da página publicada na malha P2P/HTTP.
- **Nó Comunitário Unificado `Node.js + (Helia + Nostr)`:** runtime modular composto por cinco módulos desacoplados — Helia (M1), Nostr (M2), Orquestrador Interno de Manutenção (M3), Espelhamento Externo (M4) e Publicador Autorizado *opt-in* (M5) — mantendo Helia e Nostr estritamente separados em L1/L2 e mediados exclusivamente pelo Motor Zero-Trust (L3).
- **Diretórios Comunitários:** contas Nostr e endereços IPNS independentes que publicam listas assinadas e consultivas de servidores comunitários (incluindo perfil de *pinning* e serviços modulares), relays e nós de fallback, sujeitas a multi-curadoria e sondagem local pelo usuário.
- **`infra_hints`:** bloco opcional no `manifest.json` no qual o autor sugere até **3 relays Nostr** e **3 nós comunitários**; utilizado estritamente como fallback secundário, isolado ao escopo daquela página e protegido contra SSRF.
- **Perfil A (`page.car`):** arquivo `.car` ordenado contendo os blocos de dados da página (Nível 1 precedendo Nível 2) para transporte HTTP ou Blossom.
- **Perfil B (`bundle.notfeed.car`):** pacote `.car` autoautenticável contendo um Bloco 0 de envelope com `notfeed-auth/3` e ponteiros assinados, utilizável tanto offline (Bluetooth/USB) quanto via URL HTTP estática fixa.
- **Motor Zero-Trust:** componente central da Camada 3 que valida todos os artefatos recebidos em área de quarentena antes de qualquer persistência ou entrega às camadas superiores.
- **Coleta de Lixo por *Refcount*:** gerenciamento de blocos locais por contagem de referências vinculada ao `genesis_id`, executando commits atômicos *Add-Before-Drop* para preservar compartilhamento estrutural e ignorando `prev_cid`.
- **Comando `purge` e *Denylist* Local:** mecanismo de soberania do usuário e do operador para remover imediatamente todos os blocos exclusivos de um `genesis_id`, encerrar atividades de rede associadas (Helia, Nostr e Espelhamento) e bloquear sua reentrada futura.

### 6.4 Formato de Página e Apresentação (Camadas 4 e 5)

- **`PageRootCID`:** identificador raiz endereçado por conteúdo (CIDv1 usando `sha2-256` padrão ou `sha3-512` opcional, homogêneo em toda a árvore da versão) que ancora uma versão completa da página.
- **Nível 1 (Núcleo Semântico Obrigatório):** conjunto mínimo formado por `manifest.json` e `content.json` diretamente sob o `PageRootCID`, suficiente para validar e exibir integralmente a página sob degradação graciosa.
- **Nível 2 (Apresentação Opcional):** subdiretório `theme/` sob sub-CID próprio contendo marcação HTML declarativa, folha de estilo opcional e imagens AVIF/WebP estáticas.
- **Slots Anti-Spoofing (`data-nf-block`):** pontos de inserção declarativos no HTML do Nível 2 onde o aplicativo injeta os blocos reais provenientes do `content.json` validado, impedindo falsificação visual de links ou destinos.
- **`page_ref`:** tipo de bloco no `content.json` que referencia outra página notfeed, ancorado obrigatoriamente no `genesis_id` acompanhado das dicas estáveis dos canais raiz declarados pela página de destino (jamais `op_key` efêmera).
- **Privacidade Passiva (*No Auto-Fetch*):** proibição normativa de disparar conexões automáticas para feeds, links, identidades ou `page_ref` declarados no `content.json` durante a simples abertura ou sincronização de uma página.
