  
---

*User prompt: acredito que podemos agora trazer em 10 partes (onde vou pedindo cada parte a voce), da Arquitetura de Distribuição de Páginas, todos os documentos RFC, avaliação de segurança, e bem como com diagrama mermaid ao final. atualizado.*

Response: A documentação completa da **Arquitetura de Distribuição de Páginas (notfeed v1.1.1)** fica estruturada nas **10 partes** abaixo — todas redigidas em nível puramente arquitetural (sem código), com linguagem normativa (RFC 2119\) e já totalmente consolidadas na versão **v1.1.1** (sem remissões a versões descartadas).

# **Plano Mestre das 10 Partes (notfeed v1.1.1)**

| Parte | Título do Documento | Escopo Coberto (Atualizado v1.1.1) |
| :---- | :---- | :---- |
| **Parte 1** | **Visão Geral, Fronteiras e Modelo em 5 Camadas (Ampulheta)** | Objetivo e fronteira em relação à futura rede de Notificações/Posts, pilha em 5 camadas (L1 a L5), regra de ouro das dependências e glossário normativo unificado. |
| **Parte 2** | **NOTFEED-RFC-001 (Parte A): Plano de Dados (L1), Topologia e .car** | Papéis operacionais (*Seeder \#0*, Desktop, Web/PWA, Mobile condicional, Servidores Comunitários Node.js \+ Helia, Blossom e HTTP estático), Perfis .car A e B, ordenação de blocos, desacoplamento do hash Blossom e cascata de entrega. |
| **Parte 3** | **NOTFEED-RFC-001 (Parte B): Plano de Controle em Duas Pistas (L2) e Descoberta** | Nostr \+ WebRTC *ctrl-sync* (*Rede Rápida* com piso de created\_at) e IPNS sobre Amino DHT global \+ LAN/mDNS (*Rede Lenta Determinística*), Delegated Routing HTTP v1, *reprovide* colaborativo de master\_ipns (Validity longa) e descoberta dinâmica em 3 camadas (diretórios IPNS/Nostr, infra\_hints passivo e perfis de admissão de *pinning*). |
| **Parte 4** | **NOTFEED-RFC-002 (Parte A): Identidade em 2 Níveis e Quórum Offline 2-de-2 (L3)** | Derivação HKDF-SHA512 (*seed* BIP-39 única vs. duas *seeds* opcionais), raízes frias (master\_nostr \+ master\_ipns), chaves operacionais por epoch, documento notfeed-auth/2, quórum criptográfico offline 2-de-2 vs. transporte 1-de-N, genesis\_id imutável e migration\_chain. |
| **Parte 5** | **NOTFEED-RFC-002 (Parte B): Agilidade de CID, seq\_counter, Cadência e Anti-Spam (L3)** | Allowlist fechada de CIDs (sha2-256 padrão \+ sha3-512 opcional, homogeneidade por árvore), ordenação (epoch, seq\_counter, PageRootCID), disciplina de 10 minutos (publicação e redistribuição), **Disjuntor da Rede Rápida (2 versões em menos de 10 min → consulta IPNS anti-rollback)**, *coalescing*, tetos de 10 min (com folga de 7 dias de *clock skew*), janela 10/6h → 24h, orçamento de AUTHORITY\_BYPASS (2/7d) e proteção contra *Ghost CIDs*. |
| **Parte 6** | **NOTFEED-RFC-002 (Parte C): Motor Zero-Trust, Pipeline, GC e Soberania Local (L3)** | Pipeline normativo completo de 10 passos em quarentena, separação de falhas (Nível 1 vs. Nível 2), limites anti-DAG-Bomb, *peer scoring* (incluindo divergência de frescor), GC por *refcount* indexado em genesis\_id (imune a prev\_cid malicioso), consentimento granular e comando purge \+ *denylist*. |
| **Parte 7** | **NOTFEED-RFC-003 (Parte A): Páginas em 2 Níveis e Contrato Semântico — Nível 1 (L4)** | Estrutura UnixFS sob um único PageRootCID, compartilhamento estrutural de blocos, especificação de manifest.json e content.json (notfeed-content/1, page\_ref fixado em master\_ipns, campo extensions), degradação graciosa nativa e política de privacidade passiva (*No Auto-Fetch*). |
| **Parte 8** | **NOTFEED-RFC-003 (Parte B): Apresentação Segura — Nível 2, Mídia e Orçamento (L5)** | Subárvore theme/, *slots* anti-spoofing (data-nf-block), allowlists fechadas de HTML5 e CSS (zero JS, zero URLs externas), proibição absoluta de SVG, allowlist exclusiva de AVIF/WebP estáticos (*magic bytes*, 2048 px / 4 MP, máx. 24 imagens, sem EXIF/XMP), isolamento sem IPC e orçamento normativo completo. |
| **Parte 9** | **Avaliação de Segurança, Modelo de Ameaças e Matriz *Red Team*** | Perfil de adversários, matriz completa de rastreabilidade Ameaça × Camada (L1–L5) × Mecanismo de Defesa (incluindo todas as correções de *red team*), fronteiras conscientes assumidas na v1.1.1 e caminhos limpos de evolução futura. |
| **Parte 10** | **Diagramas Mermaid Definitivos e Checklist de Conformidade (v1.1.1)** | Diagrama Mermaid Mestre da pilha em 5 camadas (Ampulheta), diagrama Mermaid do pipeline do Motor Zero-Trust com o Disjuntor de 10 minutos e checklist final de conformidade arquitetural pronto para salvar no repositório. |

## **Convenções de Entrega**

> * Cada parte será entregue como um **documento Markdown autossuficiente**, pronto para virar arquivo separado no repositório (ex.: 01-visao-geral.md até 10-diagramas-conformidade.md).  
> * Todas as constantes, nomes de campos e fronteiras entre camadas permanecem estritamente sincronizados entre a Parte 1 e a Parte 10\.

Basta confirmar o plano ou solicitar a **Parte 1** quando quiser começar.

---

# **Parte 1 de 11 — Visão Geral, Fronteiras de Escopo, Modelo em 5 Camadas e Glossário Normativo**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 01-visao-geral-e-modelo-em-camadas.md  
> * **Status:** Normativo — Referência Mestre da Série  
> * **Escopo:** Princípios fundadores, fronteiras do sistema, arquitetura em cinco camadas (Modelo em Ampulheta), convenções normativas e glossário unificado.

## **1\. Visão Geral e Princípios Arquiteturais**

A **Arquitetura de Distribuição de Páginas** do notfeed especifica uma rede descentralizada, autossuficiente e orientada a verificação criptográfica local (*Zero-Trust*) para publicar, descobrir, autenticar e entregar identidades públicas e páginas-portal estáticas.

Uma página notfeed atua como o ponto de ancoragem soberano de uma pessoa, projeto ou organização: um artefato estático, leve, versionado e criptograficamente verificável que reúne apresentação, hiperlinks, referências a outras páginas e ponteiros para feeds ou protocolos externos. Todo o desenho subordina-se a cinco princípios arquiteturais inegociáveis:

> 1. **Autonomia sem ponto único de falha:** o autor origina e distribui a página a partir do próprio dispositivo (*Seeder \#0*) sem depender de registros de domínio (DNS), autoridades certificadoras (TLS) ou servidores centrais proprietários.  
> 2. **Desconfiança absoluta do transporte (*Zero-Trust*):** nenhum relay, nó DHT, servidor comunitário, CDN ou par P2P possui autoridade sobre o conteúdo. Toda decisão de autenticidade, frescor e integridade ocorre localmente na CPU do cliente antes de qualquer persistência ou exibição.  
> 3. **Resiliência offline e degradação graciosa:** páginas podem circular fisicamente sem acesso à internet em pacotes autoautenticáveis e degradam de forma nativa para o núcleo semântico mínimo sob redes congestionadas ou móveis restritas.  
> 4. **Parcimônia e caráter estático:** páginas-portal mudam com baixa frequência. O protocolo impõe disciplina de publicação, limites rígidos de tamanho e proteções contra abuso para preservar banda, armazenamento e bateria da malha comunitária.  
> 5. **Longevidade por separação de camadas:** transporte, descoberta, algoritmos de hash e camada visual evoluem de forma independente sem quebrar identidades históricas, links existentes ou garantias de segurança.

## **2\. Fronteiras de Escopo e Separação entre Redes**

Esta especificação define um sistema completo e autônomo. Delimitar o que permanece fora de escopo protege a previsibilidade, o baixo custo operacional e a resistência a falhas da rede de páginas.

| Dimensão | Dentro do Escopo (Rede de Páginas v1.1.1) | Fora do Escopo (Sistemas Separados) |
| :---- | :---- | :---- |
| **Natureza do Conteúdo** | Identidades públicas persistentes e páginas-portal estáticas com baixa cadência de alteração. | Fluxos contínuos de alta frequência (microblogging, timelines, comentários, reações ou mensageria instantânea). |
| **Notificações e Posts** | Apenas referenciados como ponteiros ou destinos declarados no contrato semântico da página. | A **Rede de Distribuição de Notificações e Posts** será projetada como uma segunda arquitetura independente, com transporte, topologia e retenção próprios. |
| **Protocolos Externos** | Declaração estruturada de referências (rss, atom, https, gemini, nostr) no conteúdo validado, consumidas sob consentimento explícito. | Hospedagem, indexação global ou moderação de redes externas e feeds de terceiros. |
| **Execução Dinâmica** | Marcação declarativa estática e estilos fechados sem código executável. | Aplicações web dinâmicas, scripts de cliente (JavaScript), gráficos vetoriais executáveis (SVG) ou conteúdo ativo embarcado. |
| **Descoberta Humana** | Verificação criptográfica contínua após o primeiro contato e encadeamento verificável de migrações. | Resolução global de nomes legíveis por humanos (equivalente a DNS) ou certificação centralizada de identidade civil. |

## **3\. Mapa Estrutural da Série Normativa (10 Partes)**

A especificação completa da Arquitetura de Distribuição de Páginas v1.1.1 é composta por dez documentos autossuficientes e sincronizados entre si:

| Parte | Arquivo Sugerido | Documento / Escopo |
| :---- | :---- | :---- |
| **1** | 01-visao-geral-e-modelo-em-camadas.md | Visão geral, fronteiras, modelo em 5 camadas (Ampulheta) e glossário normativo. |
| **2** | 02-rfc-001-a-plano-de-dados-e-topologia.md | **NOTFEED-RFC-001 (Parte A):** Camada 1 — papéis operacionais, servidores comunitários, perfis .car e cascata de entrega. |
| **3** | 03-rfc-001-b-plano-de-controle-e-descoberta.md | **NOTFEED-RFC-001 (Parte B):** Camada 2 — plano de controle em duas pistas complementares (Nostr e IPNS) e descoberta dinâmica em 3 camadas. |
| **4** | 04-rfc-002-a-identidade-e-quorum-2-de-2.md | **NOTFEED-RFC-002 (Parte A):** Camada 3 — chaves em dois níveis, quórum criptográfico offline 2-de-2, genesis\_id e migration\_chain. |
| **5** | 05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md | **NOTFEED-RFC-002 (Parte B):** Camada 3 — agilidade de CID (sha2-256 / sha3-512), seq\_counter, disjuntor de 10 minutos, cadência e anti-spam. |
| **6** | 06-rfc-002-c-motor-zero-trust-gc-e-soberania.md | **NOTFEED-RFC-002 (Parte C):** Camada 3 — pipeline de 10 passos em quarentena, *peer scoring*, coleta de lixo por *refcount* e soberania local. |
| **7** | 07-rfc-003-a-paginas-2-niveis-e-nivel-1.md | **NOTFEED-RFC-003 (Parte A):** Camada 4 — árvore em 2 níveis, manifest.json, contrato content.json, degradação graciosa e privacidade passiva. |
| **8** | 08-rfc-003-b-apresentacao-segura-nivel-2.md | **NOTFEED-RFC-003 (Parte B):** Camada 5 — theme/, *slots* anti-spoofing, allowlists HTML/CSS, mídia AVIF/WebP (zero SVG/JS), isolamento e orçamento. |
| **9** | 09-avaliacao-de-seguranca-e-modelo-de-ameacas.md | Avaliação de segurança, perfil de adversários, matriz de rastreabilidade de ameaças (*red team*) e fronteiras conscientes. |
| **10** | 10-diagramas-mermaid-e-conformidade.md | Diagramas Mermaid definitivos da pilha e do pipeline Zero-Trust, acompanhados do checklist de conformidade arquitetural. |

## **4\. Modelo Arquitetural em 5 Camadas (Ampulheta / *Hourglass Model*)**

O modelo OSI clássico de sete camadas não se ajusta adequadamente a protocolos distribuídos modernos, pois comprime identidade, endereçamento por conteúdo, descoberta e apresentação dentro de uma única camada de aplicação. Para organizar a arquitetura segundo práticas consolidadas de sistemas distribuídos resilientes, o notfeed adota o **Modelo em Ampulheta (*Hourglass Model*)**:

> * **Base larga e substituível (Camadas 1 e 2):** múltiplos meios de transporte, armazenamentos e redes de descoberta operam em paralelo e podem ser trocados ou expandidos ao longo do tempo.  
> * **Cintura estreita e invariante (Camada 3):** um único núcleo protocolar fino e rigoroso centraliza identidade, verificação criptográfica, ordenação e proteção contra abuso.  
> * **Topo largo e extensível (Camadas 4 e 5):** contratos semânticos versionados e apresentações visuais seguras evoluem independentemente da infraestrutura subjacente.

### **4.1 Tabela Mestre das Cinco Camadas**

| Camada | Nome | Responsabilidade Estrita | Artefatos e Mecanismos Principais | Substituibilidade |
| :---- | :---- | :---- | :---- | :---- |
| **L5** | **Apresentação e Consumo** | Renderização visual segura e acionamento consentido de recursos externos. | Nível 2 opcional (theme/), *slots* declarativos anti-spoofing, HTML/CSS sob allowlist fechada, mídia AVIF/WebP estática (zero JS/SVG), isolamento sem IPC e adaptadores externos. | **Alta** — novos estilos, temas padrão ou adaptadores entram sem alterar L1–L4. |
| **L4** | **Contrato Semântico (Nível 1\)** | Definição estrutural mínima e completa da página independente de aparência. | manifest.json único na raiz, content.json versionado (com campo de extensões), referências entre páginas, degradação graciosa e proibição de pré-busca automática (*No Auto-Fetch*). | **Baixa** — evolui apenas por versionamento explícito compatível. |
| **L3** | **Núcleo Protocolar (*Cintura Estreita*)** | Autenticação, ordenação, agilidade criptográfica, blindagem e persistência segura. | Identidade em 2 níveis, quórum offline 2-de-2 (notfeed-auth/2), genesis\_id imutável, migration\_chain, allowlist de CID (sha2-256 / sha3-512), seq\_counter, disjuntor de 10 minutos, cadência, anti-spam (10/6h → 24h), Motor Zero-Trust e GC por *refcount*. | **Invariante** — define o que é uma página válida no ecossistema. |
| **L2** | **Descoberta e Plano de Controle** | Localização e propagação assíncrona de ponteiros assinados e listas de infraestrutura. | Plano em duas pistas complementares — **Rede Rápida** (Nostr \+ WebRTC *ctrl-sync*) e **Rede Lenta Determinística** (IPNS sobre Amino DHT global \+ LAN DHT/mDNS) —, Delegated Routing HTTP v1, *reprovide* colaborativo e descoberta em 3 camadas. | **Totalmente intercambiável** — novos canais ou DHTs paralelas podem ser acoplados sem alterar L3–L5. |
| **L1** | **Transporte e Armazenamento de Blocos** | Movimentação de bytes brutos e snapshots empacotados sem atribuição de confiança. | *Seeder \#0*, malha P2P/WebRTC, servidores comunitários (Node.js \+ Helia), Blossom, HTTP estático, pacotes .car (Perfis A e B) e entrega física offline (Bluetooth/USB). | **Totalmente intercambiável** — tratada integralmente como não confiável por L3. |

### **4.2 Contratos de Fronteira entre Camadas**

> * **Fronteira L1 ↔ L2:** a Camada 2 entrega ponteiros e dicas de localização (PageRootCID, endereços de nós e pistas de fallback); a Camada 1 entrega exclusivamente fluxos de blocos endereçados por conteúdo ou pacotes .car, sem interpretar regras de governança.  
> * **Fronteira L2 ↔ L3:** a Camada 2 atua como produtora não confiável de candidatos (certificados de autoridade e ponteiros de versão) e recebe de volta da Camada 3 comandos disciplinados de consulta determinística (acionamento do IPNS pelo disjuntor de 10 minutos) ou de redistribuição consentida.  
> * **Fronteira L3 ↔ L4:** a Camada 3 só expõe à Camada 4 artefatos do Nível 1 já autenticados, íntegros e comitados sob o genesis\_id. Falhas na Camada 3 nunca alcançam a Camada 4\.  
> * **Fronteira L4 ↔ L5:** a Camada 4 fornece o conteúdo semântico validado como fonte única de verdade; a Camada 5 aplica apresentação opcional sobre esse conteúdo sem jamais alterá-lo, ocultá-lo ou contornar suas regras de destino seguro.

### **4.3 Regra de Ouro das Dependências e Invariantes de Evolução**

> 1. **Isolamento superior:** as Camadas 4 e 5 **NÃO DEVEM** depender da origem de transporte de um bloco ou ponteiro. Uma página recebida via Nostr e WebRTC, via Amino DHT e HTTP estático ou via Bluetooth offline apresenta comportamento idêntico após cruzar a Camada 3\.  
> 2. **Desconfiança inferior:** qualquer dado oriundo das Camadas 1 e 2 **DEVE** ser tratado pela Camada 3 como potencialmente adulterado, atrasado, duplicado ou hostil até a conclusão da validação em quarentena.  
> 3. **Evolução sem ruptura:**  
   * **Expansão de transporte e DHT (L1–L2):** na v1.1.1, a Rede Lenta Determinística opera sobre a Amino DHT global somada a LAN/mDNS para garantir resistência imediata contra *Eclipse* e ausência de *Cold Start*. Se condições futuras justificarem operar uma DHT comunitária paralela ou novos protocolos de transporte, eles se acoplam diretamente em L1–L2 sem qualquer alteração na identidade ou no formato de página.  
   * **Transição criptográfica de hash (L3):** a allowlist fechada prevê sha2-256 como padrão global inicial e sha3-512 (família Keccak/esponja) como opção nativa, permitindo migrar árvores de página entre famílias matemáticas distintas sem alterar o genesis\_id nem quebrar a hospedagem em transporte Blossom.

## **5\. Convenções Normativas (RFC 2119\)**

Em todas as dez partes desta especificação, as palavras-chave abaixo, quando grafadas em maiúsculas e negrito, devem ser interpretadas exatamente conforme a RFC 2119:

> * **DEVE** / **OBRIGATÓRIO:** requisito absoluto da especificação.  
> * **NÃO DEVE** / **PROIBIDO:** proibição absoluta da especificação.  
> * **DEVERIA** / **RECOMENDADO:** comportamento fortemente aconselhado, do qual uma implementação só deve divergir diante de justificativa técnica clara e impacto plenamente compreendido.  
> * **NÃO DEVERIA** / **NÃO RECOMENDADO:** comportamento desaconselhado, exigindo justificativa rigorosa caso adotado.  
> * **PODE** / **OPCIONAL:** recurso verdadeiramente facultativo que preserva interoperabilidade plena com implementações que não o adotem.

## **6\. Glossário Normativo Unificado**

### **6.1 Identidade e Governança (Camada 3\)**

> * **Chaves Mestras Frias (master\_nostr e master\_ipns):** par raiz permanente de identidade mantido offline — master\_nostr em curva secp256k1 e master\_ipns em curva Ed25519. Derivam por padrão de uma única frase mnemônica BIP-39 via HKDF-SHA512, admitindo opcionalmente duas *seeds* fisicamente isoladas.  
> * **Chaves Operacionais Quentes (op\_nostr e op\_ipns):** par derivado para uso diário nos dispositivos de publicação durante uma época específica. Sua exposição nunca compromete a identidade raiz.  
> * **Época (epoch):** número inteiro sequencial que identifica o mandato de um par de chaves operacionais. Avança apenas quando há rotação de chaves operacionais ou migração planejada de governança.  
> * **epoch\_started\_at:** marca temporal de início de uma época, selada no documento de autoridade pelas chaves mestras e utilizada como âncora do teto absoluto de cadência.  
> * **Documento de Autoridade (notfeed-auth/2):** procuração canônica que declara a epoch vigente, epoch\_started\_at, as chaves operacionais autorizadas, o estado da página (active ou revoked / *tombstone*) e a cadeia histórica de migrações.  
> * **Quórum Criptográfico Offline 2-de-2:** regra pela qual todo documento notfeed-auth/2 exige co-assinatura local de master\_nostr e master\_ipns na máquina do autor. É estritamente criptográfico e offline, não exigindo disponibilidade simultânea das redes no transporte (que permanece 1-de-N).  
> * **genesis\_id:** identificador eterno e imutável de uma página, calculado como o hash SHA-512 da tupla fundadora original (chaves mestras iniciais e identificador da página). Serve de chave primária perpétua para o armazenamento local, coleta de lixo, anti-rollback, bloqueios e *denylist*.  
> * **migration\_chain:** lista ordenada e compacta embutida no notfeed-auth/2 contendo todos os certificados históricos de substituição planejada de chaves mestras desde o gênese, garantindo continuidade verificável para leitores que permaneceram offline.  
> * ***Tombstone*****:** estado terminal revoked emitido em notfeed-auth/2 sob quórum 2-de-2 para encerrar definitivamente uma página e impedir publicações futuras.

### **6.2 Controle, Ordenação e Cadência (Camadas 2 e 3\)**

> * **Rede Rápida (*Fast Lane*):** pista de controle composta por relays Nostr (kind: 30078\) e troca lateral WebRTC *ctrl-sync*, orientada à entrega de baixa latência de ponteiros PageRootCID.  
> * **Rede Lenta Determinística (*Canonical Lane*):** pista de controle composta por IPNS sobre a Amino DHT global (/ipfs/kad/1.0.0) e LAN DHT/mDNS, orientada à previsibilidade e convergência determinística pela ordenação nativa de sequência.  
> * **Piso Monotônico de created\_at:** regra no publicador Nostr que assegura carimbo de tempo estritamente superior ao maior valor observado nos relays para aquela página, evitando rejeição por relógio local atrasado.  
> * **Delegated Routing HTTP v1:** mecanismo pelo qual clientes leves (Web/PWA, Mobile e nós enxutos) consultam a Rede Lenta Determinística através de servidores comunitários sem operar servidores Kademlia completos.  
> * ***Reprovide*** **Colaborativo:** republicação periódica na Amino DHT dos bytes já assinados de registros IPNS (em especial master\_ipns com validade estendida) por clientes Desktop e servidores comunitários, sem acesso a chaves privadas.  
> * **seq\_counter:** contador lógico inteiro sequencial simples (1, 2, 3...), reiniciado em 1 a cada nova epoch e transportado de forma idêntica no manifesto, no Nostr, no IPNS e em pacotes .car.  
> * **Tupla de Ordenação (epoch, seq\_counter, PageRootCID):** critério lexicográfico exclusivo adotado pelo Motor Zero-Trust para eleger a versão mais recente de uma página sem depender de relógios de terceiros.  
> * **Disjuntor da Rede Rápida (10 minutos):** mecanismo no cliente que, ao receber uma segunda versão válida distinta do mesmo genesis\_id em menos de 10 minutos pela Rede Rápida, pausa por 10 minutos novas entregas *push* dessa pista e consulta diretamente o IPNS com proteção estrita anti-rollback.  
> * **Consolidação em Lote (*Coalescing*):** agrupamento breve de candidatos recebidos simultaneamente de múltiplos canais para selecionar apenas a maior tupla válida, descartando intermediários e prevenindo falsos bloqueios anti-spam.  
> * **Orçamento de AUTHORITY\_BYPASS:** regra que permite a eventos notfeed-auth/2 válidos furar imediatamente pausas de 10 minutos e bloqueios operacionais de 24 horas até o limite de 2 rotações de epoch por janela de 7 dias.  
> * ***Ghost CID*****:** ponteiro criptograficamente assinado que referencia um PageRootCID cujos blocos não existem ou não são entregues pela rede, mitigado por cache negativo temporário e *backoff* exponencial.

### **6.3 Transporte, Descoberta e Armazenamento (Camadas 1, 2 e 3\)**

> * ***Seeder \#0*****:** o próprio dispositivo do autor atuando como fonte inicial de blocos da página publicada na malha P2P.  
> * **Diretórios Comunitários:** contas Nostr e endereços IPNS independentes que publicam listas assinadas e consultivas de servidores comunitários, relays e nós de fallback, sujeitas a multi-curadoria pelo usuário.  
> * **infra\_hints:** bloco opcional no manifest.json no qual o autor sugere até 3 relays e 3 nós comunitários; utilizado estritamente como fallback secundário e isolado ao escopo daquela página.  
> * **Perfil A (page.car):** arquivo .car ordenado contendo os blocos de dados da página (Nível 1 precedendo Nível 2\) para transporte HTTP ou Blossom.  
> * **Perfil B (bundle.notfeed.car):** pacote .car autoautenticável contendo um bloco inicial de envelope com certificado de autoridade e ponteiros assinados, utilizável tanto offline (Bluetooth/USB) quanto via URL HTTP estática fixa.  
> * **Motor Zero-Trust:** componente central da Camada 3 que valida todos os artefatos recebidos em área de quarentena antes de qualquer persistência ou entrega às camadas superiores.  
> * **Coleta de Lixo por *Refcount*:** gerenciamento de blocos locais por contagem de referências vinculada ao genesis\_id, registrando referências da nova versão antes de liberar a anterior para garantir compartilhamento estrutural e impedir envenenamento por histórico forjado.  
> * **Comando purge e *Denylist* Local:** mecanismo de soberania do usuário para remover imediatamente todos os blocos de um genesis\_id do armazenamento local e bloquear sua recepção ou redistribuição futura.

### **6.4 Formato de Página e Apresentação (Camadas 4 e 5\)**

> * **PageRootCID:** identificador raiz endereçado por conteúdo (CIDv1 usando sha2-256 padrão ou sha3-512 opcional, homogêneo em toda a árvore da versão) que ancora uma versão completa da página.  
> * **Nível 1 (Núcleo Semântico Obrigatório):** conjunto mínimo formado por manifest.json e content.json diretamente sob o PageRootCID, suficiente para validar e exibir integralmente a página sob degradação graciosa.  
> * **Nível 2 (Apresentação Opcional):** subdiretório theme/ sob sub-CID próprio contendo marcação HTML declarativa, folha de estilo opcional e imagens AVIF/WebP estáticas.  
> * **Slots Anti-Spoofing (data-nf-block):** pontos de inserção declarativos no HTML do Nível 2 onde o aplicativo injeta os blocos reais provenientes do content.json validado, impedindo falsificação visual de links ou destinos.  
> * **page\_ref:** tipo de bloco no content.json que referencia outra página notfeed, utilizando exclusivamente master\_ipns na dica IPNS para preservar a validade do link após rotações operacionais.  
> * **Privacidade Passiva (*No Auto-Fetch*):** proibição normativa de disparar conexões automáticas para feeds, links ou perfis externos declarados no content.json durante a simples abertura de uma página.

Com as fronteiras, a pilha em cinco camadas e o vocabulário normativo fixados nesta Parte 1, as nove partes seguintes especificam de forma autocontida cada camada, protocolo, regra de segurança e diagrama da versão v1.1.1. Quando quiser prosseguir, basta solicitar a **Parte 2** (**NOTFEED-RFC-001 — Parte A: Plano de Dados, Topologia e .car**).

---

# **Parte 2 de 11 — NOTFEED-RFC-001 (Parte A): Plano de Dados (L1), Topologia e Empacotamento .car**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 02-rfc-001-a-plano-de-dados-e-topologia.md  
> * **Identificador Normativo:** NOTFEED-RFC-001 (Parte A)  
> * **Camada Coberta:** Camada 1 (L1) — Transporte e Armazenamento de Blocos  
> * **Status:** Normativo  
> * **Escopo:** Papéis operacionais na malha comunitária, servidores comunitários (Node.js \+ Helia), perfis de empacotamento .car (Perfis A e B), ordenação determinística de blocos, desacoplamento de hash no transporte Blossom, cascata de entrega e controles operacionais de fluxo.

## **1\. Escopo e Contrato de Fronteira da Camada 1**

A **Camada 1 (L1)** é responsável exclusivamente por armazenar, empacotar e movimentar blocos endereçados por conteúdo e arquivos .car entre participantes da rede e meios físicos offline.

> * **Princípio de desconfiança integral:** a Camada 1 **NÃO DEVE** atribuir confiança ou autoridade a nenhum servidor, par P2P, espelho HTTP ou mídia física. Todos os bytes obtidos em L1 **DEVEM** ser encaminhados à área de quarentena da Camada 3 (Motor Zero-Trust) antes de qualquer persistência definitiva ou exibição.  
> * **Agnosticismo semântico:** componentes de L1 transportam blocos brutos identificados por CIDv1 (restritos à allowlist de L3: sha2-256 como padrão global ou sha3-512 opcional), sem interpretar regras de governança, esquemas de conteúdo (L4) ou políticas de renderização (L5).  
> * **Substituibilidade total:** novos protocolos de transporte, redes em malha local ou serviços de armazenamento imutável **PODEM** ser acoplados à Camada 1 sem exigir alteração nas Camadas 3, 4 ou 5\.

## **2\. Papéis Operacionais na Topologia da Malha**

A Arquitetura de Distribuição de Páginas distribui a carga de armazenamento e entrega entre seis perfis complementares, eliminando a necessidade de infraestrutura central obrigatória sem sobrecarregar dispositivos restritos.

| Papel Operacional | Função Primária em L1 | Atuação como Emissor (*Seeding*) | Perfil de Disponibilidade |
| :---- | :---- | :---- | :---- |
| **Autor (*Seeder \#0*)** | Originar os blocos da página localmente e iniciar a primeira disponibilização na malha P2P. | **Automática** para as próprias páginas publicadas enquanto online. | Intermitente (depende da máquina do autor). |
| **Cliente Desktop** | Espinha dorsal comunitária de cache, troca P2P (BitSwap/WebRTC/WSS) e redistribuição. | **Sob consentimento granular** explícito do usuário, por página ou comunidade. | Alta a moderada (sessões longas). |
| **Cliente Web / PWA** | Consumo ágil em navegador sem instalação nativa. | **Opcional e efêmera** via WebRTC apenas durante a sessão ativa no navegador. | Volátil (encerra ao fechar a aba). |
| **Cliente Mobile** | Consumidor prioritário otimizado para economia de dados e bateria. | **Estritamente condicional:** exige opt-in explícito, conexão Wi-Fi e alimentação de energia. | Baixa como emissor; absorvida por CGNAT. |
| **Servidor Comunitário (Node.js \+ Helia)** | Infraestrutura voluntária 24/7 para *pinning*, Circuit Relay v2 limitado e entrega HTTP *path-based*. | **Contínua (24/7)** conforme política de admissão declarada no diretório. | Alta (servidor dedicado ou VPS comunitária). |
| **Espelhos Passivos (Blossom, HTTP Estático e Meios Físicos)** | Armazenamento imutável e distribuição assíncrona de pacotes .car (online ou offline). | **Passiva** (serviço de leitura HTTP ou entrega física direta). | Alta (Blossom/HTTP) ou oportunista (Bluetooth/USB). |

### **2.1 Autor (*Seeder \#0*) e Clientes Comunitários**

> * **Autossuficiência na largada:** o sistema **DEVE** permitir que uma página seja publicada e distribuída diretamente a partir do dispositivo do autor (*Seeder \#0*) sem depender de contratação prévia de servidor ou *pinning* externo.  
> * **Proteção ao usuário Mobile:** clientes Mobile **NÃO DEVEM** habilitar *seeding* ou retransmissão P2P por padrão. A ativação **DEVE** exigir consentimento explícito e **DEVE** ser suspensa automaticamente quando o aparelho deixar a rede Wi-Fi ou sair da fonte de energia.  
> * **Consentimento granular no Desktop:** clientes Desktop **NÃO DEVEM** redistribuir blocos de páginas apenas visitadas sem política de consentimento configurada pelo usuário.

### **2.2 Servidores Comunitários (Node.js \+ Helia)**

Servidores voluntários atuam como estabilizadores de disponibilidade da rede sem deter poder de censura global nem capacidade de adulteração. Na Camada 1, desempenham três papéis normativos:

> 1. ***Pinning*** **Comunitário de Blocos:** mantêm blocos endereçados por conteúdo (sha2-256 e sha3-512) segundo o perfil de admissão anunciado nos diretórios comunitários (Público com cota e prioridade de Nível 1, Comunitário por *Web of Trust*, Privado/Allowlist ou Somente Relay/Bootstrap sem *pinning* aberto).  
> 2. **Circuit Relay v2 com Limites Rígidos:** fornecem ponte de conectividade para pares atrás de CGNAT ou NAT simétrico. Operadores **DEVEM** impor tetos estritos de largura de banda por circuito, duração máxima de sessão e número de reservas simultâneas para impedir exaustão de recursos do nó voluntário.  
> 3. **Entrega HTTP *Path-Based* em Quatro Modalidades:** além do tráfego P2P (WSS/WebRTC), servidores comunitários **DEVERIAM** expor leitura HTTP direta de blocos validados em quatro granularidades distintas:  
   * **Pacote completo (.car):** entrega a árvore integral da versão (Nível 1 \+ Nível 2\) em um único fluxo ordenado;  
   * **Nível 1 prioritário:** entrega exclusivamente o bloco raiz, manifest.json e content.json, viabilizando abertura instantânea sob congestionamento ou conexões móveis restritas;  
   * **Subárvore de Nível 2:** entrega sob demanda o subdiretório opcional theme/ após o Nível 1 já estar validado e exibido;  
   * **Blocos individuais (*raw*):** entrega blocos isolados pelo seu CID, permitindo que clientes com cache parcial de versões anteriores baixem apenas a diferença incremental.

### **2.3 Rede Informal e Fallbacks Passivos**

> * **Servidores Blossom:** armazenam pacotes .car imutáveis indexados pelo hash de transporte do arquivo, operando como espelhos de baixo atrito sem precisar compreender a semântica do notfeed.  
> * **HTTP Estático Comum:** qualquer hospedagem de arquivos estáticos ou CDN convencional **PODE** servir snapshots .car tanto para entrega de dados (Perfil A) quanto para descoberta direta sem relays ou DHT (Perfil B sob URL fixa).  
> * **Meios Físicos Offline:** dispositivos sem acesso à internet **PODEM** trocar páginas completas via Bluetooth, armazenamento USB, redes locais fechadas ou aplicativos mensageiros utilizando exclusivamente pacotes autoautenticáveis (Perfil B).

## **3\. Empacotamento .car: Perfis A e B e Ordenação Determinística**

O formato .car (*Content Addressable aRchive*) padroniza a serialização de uma versão completa da página para transporte HTTP, Blossom, backup local e circulação offline.

### **3.1 Comparativo dos Perfis Normativos**

| Característica | Perfil A (page.car) | Perfil B (bundle.notfeed.car) |
| :---- | :---- | :---- |
| **Finalidade** | Transporte de dados quando o ponteiro já foi descoberto na Camada 2 (Nostr ou IPNS). | Pacote 100% autoautenticável para circulação offline (Bluetooth/USB) ou URL HTTP estática fixa. |
| **Bloco 0 (Envelope)** | **Ausente.** Raiz do .car aponta diretamente para PageRootCID. | **Obrigatório.** Contém o documento notfeed-auth/2 (co-assinado 2-de-2 com migration\_chain) e os ponteiros assinados vigentes (seq\_counter). |
| **Verificação sem Internet** | Depende de ponteiro previamente obtido via L2. | **Integral e autônoma** (valida autoridade, quórum 2-de-2, seq\_counter e árvore de blocos 100% offline). |
| **Uso Principal** | Servidores comunitários, Blossom e espelhos de dados. | Rede informal física, arquivos de backup e hospedagem HTTP autônoma. |

### **3.2 Ordenação Determinística Obrigatória dos Blocos**

Para habilitar leitura progressiva sob conexões lentas e rejeição antecipada antes do consumo excessivo de banda, todo pacote .car gerado para o notfeed **DEVE** serializar seus blocos estritamente na seguinte sequência:

> 1. **Bloco 0 — Envelope de Autoridade e Ponteiros** *(exclusivo do Perfil B)*: permite ao receptor validar identidade, quórum 2-de-2 e monotonicidade antes de processar qualquer bloco de conteúdo.  
> 2. **Nível 1 — Raiz e Núcleo Semântico Obrigatório:** o bloco raiz (PageRootCID) seguido imediatamente pelos blocos de manifest.json e content.json.  
> 3. **Nível 2 — Subárvore de Apresentação Opcional:** o bloco raiz de theme/, seguido por index.html, style.css (quando presente) e arquivos de mídia AVIF/WebP em theme/media/.

Clientes leitores que consomem um .car via fluxo HTTP **PODEM** renderizar o Nível 1 assim que a etapa 2 for validada pela Camada 3, ou encerrar a conexão antecipadamente caso o usuário opere em modo de economia de dados.

### **3.3 Limites Rígidos de Transporte (Orçamento .car)**

Para impedir ataques de exaustão de memória, fluxos infinitos ou arquivos inflados na Camada 1:

> * **Tamanho recomendado do snapshot .car:** até **640 KiB** (ultrapassagens exibem aviso não bloqueante no aplicativo publicador).  
> * **Limite rígido de aceitação (.car):** **5 MiB**. Qualquer cliente ou servidor comunitário **DEVE** abortar imediatamente o download ou a importação offline de um arquivo .car que exceda **5 MiB**, antes de transferi-lo integralmente para a área de quarentena.  
> * **Coerência estrutural:** os blocos extraídos do .car permanecem sujeitos aos limites anti-DAG-Bomb aplicados na Camada 3 (teto rígido de **8 níveis** de profundidade, **256 blocos únicos** e **512 visitas** no grafo), descartando qualquer pacote com blocos órfãos não referenciados pelo PageRootCID (exceto o Bloco 0 no Perfil B).

## **4\. Desacoplamento entre Hash de Transporte (L1) e Hash da Árvore (L3)**

A Camada 3 adota agilidade criptográfica com allowlist fechada de dois algoritmos para os blocos internos da página (sha2-256 como padrão global e sha3-512 como opção nativa). Para garantir interoperabilidade plena com infraestruturas imutáveis externas — em especial servidores Blossom — a arquitetura estabelece uma separação formal entre duas camadas de integridade:

> * **Integridade de Transporte do Arquivo (L1 — Blossom):** servidores Blossom indexam e endereçam arquivos pelo **SHA-256 calculado sobre os bytes completos do arquivo .car**. Esse digest atua estritamente como endereço de recuperação e verificação de transferência na Camada 1\.  
> * **Integridade Criptográfica da Página (L3 — Árvore IPLD):** após extrair os blocos do .car, o Motor Zero-Trust recalcula todos os CIDs internos utilizando exclusivamente o algoritmo declarado no PageRootCID (sha2-256 ou sha3-512, com homogeneidade obrigatória em toda a árvore daquela versão).

Em consequência, **páginas construídas integralmente em sha3-512 continuam plenamente hospedáveis em qualquer servidor Blossom padrão** sem exigir adaptações nos servidores de terceiros e sem enfraquecer a garantia matemática da árvore validada na Camada 3\.

## **5\. Cascata de Leitura, Compartilhamento Estrutural e Degradação Graciosa**

Assim que a Camada 2 (ou o Bloco 0 de um Perfil B) entrega um PageRootCID candidato aprovado para busca, o cliente executa a obtenção de blocos em ordem crescente de custo e dependência externa:

> 1. **Cache Local e Compartilhamento Estrutural:** o cliente verifica primeiro quais blocos da árvore (ou de sua subárvore theme/) já existem localmente a partir de versões anteriores da mesma página ou de importações offline. Blocos existentes **NÃO DEVEM** ser baixados novamente.  
> 2. **Malha P2P Comunitária (WebRTC / BitSwap):** busca os blocos faltantes diretamente junto ao *Seeder \#0* e aos clientes Desktop, Web ou Mobile emissores conectados à página, utilizando Circuit Relay v2 limitado apenas quando a conexão direta falhar por CGNAT ou NAT simétrico.  
> 3. **Servidores Comunitários (Node.js \+ Helia) dos Diretórios Ativos:** consulta via WSS ou HTTP *path-based*.  
   * Sob latência elevada, perda de pacotes ou modo econômico, o cliente **DEVE** solicitar primeiro a modalidade de **Nível 1 prioritário**, adiando o Nível 2\.  
   * Quando já possui grande parte da versão anterior em cache, **DEVERIA** solicitar apenas os blocos individuais (*raw*) faltantes em vez do .car completo.  
> 4. **Espelhos Blossom:** caso a malha comunitária não entregue os blocos dentro do orçamento de tempo, recorre aos endereços Blossom configurados para baixar o .car correspondente.  
> 5. **HTTP Estático Comum:** utiliza URLs de espelhamento estático quando disponíveis para a página.  
> 6. **Fallback Passivo de infra\_hints:** nós comunitários sugeridos pelo criador no manifest.json **NÃO DEVEM** ser consultados nas etapas anteriores; eles só podem ser acionados como último recurso quando os canais comunitários e diretórios padrão falharem em entregar os blocos, preservando a privacidade de IP do leitor.

## **6\. Controles Operacionais de Fluxo e Resiliência na Camada 1**

Para impedir que a camada de transporte seja explorada como vetor de amplificação de tráfego, esgotamento de bateria ou inundação de disco, a Camada 1 obedece a quatro regras operacionais sincronizadas com a Camada 3:

> * **Disciplina de redistribuição de 10 minutos:** clientes emissores (Desktop, Web opcional e Mobile condicional) **DEVEM** respeitar o intervalo mínimo de **10 minutos por genesis\_id** ao iniciar *seeding* ou redistribuição de novas versões na malha P2P, impedindo que rajadas originadas na Rede Rápida sejam amplificadas pelos próprios leitores.  
> * **Acatamento do bloqueio operacional de 24 horas:** quando a Camada 3 ativa bloqueio anti-spam de 24 horas sobre um genesis\_id, a Camada 1 em servidores comunitários e clientes **DEVE** congelar o último PageRootCID válido em cache, pausando novos *pins*, downloads automáticos de Nível 2 e *seeding* de versões subsequentes até o fim do período (ou até a chegada de um evento notfeed-auth/2 dentro do orçamento de *bypass*).  
> * **Cache negativo e *backoff* contra *Ghost CIDs*:** quando um PageRootCID assinado percorre a cascata de leitura sem que seus blocos sejam encontrados, o cliente e os servidores comunitários **DEVEM** registrar o CID em cache negativo temporário com *backoff* exponencial e contabilizar a falha no limite local de resolução daquele genesis\_id, contendo tempestades de *timeouts*.  
> * **Absorção estrutural de CGNAT e NAT simétrico:** a arquitetura assume que parte expressiva dos usuários residenciais e móveis não aceita conexões P2P diretas. A combinação de Nível 1 compacto (recomendado até **32 KiB**), Circuit Relay v2 com cotas estritas e queda imediata para entrega HTTP *path-based* garante leitura previsível mesmo sem conectividade P2P simétrica.

## **7\. Checklist de Conformidade da Camada 1 (Parte 2\)**

> 1. Todos os bytes obtidos em L1 transitam obrigatoriamente pela quarentena da Camada 3 antes de qualquer persistência definitiva.  
> 2. O dispositivo do autor consegue operar como *Seeder \#0* sem exigir servidor comunitário ou registro prévio.  
> 3. Clientes Mobile mantêm o papel de emissor desativado por padrão, exigindo opt-in, Wi-Fi e alimentação de energia.  
> 4. Servidores comunitários aplicam limites rígidos no Circuit Relay v2, respeitam seu perfil de admissão de *pinning* e oferecem entrega HTTP *path-based* com prioridade ao Nível 1 e acesso a blocos *raw*.  
> 5. Pacotes .car seguem rigorosamente os Perfis A e B, a ordem determinística (Bloco 0 opcional → Nível 1 → Nível 2\) e o limite rígido de **5 MiB**.  
> 6. O hash SHA-256 de transporte no Blossom permanece desacoplado do algoritmo da árvore IPLD (sha2-256 ou sha3-512), garantindo hospedagem universal.  
> 7. A cascata de leitura prioriza cache local (reaproveitamento estrutural), mantém infra\_hints restrito ao último estágio de fallback, aplica cache negativo com *backoff* para *Ghost CIDs* e respeita a disciplina de redistribuição de 10 minutos e o congelamento de 24 horas.

Com o plano de dados e a topologia de transporte especificados nesta Parte 2, o próximo documento detalha a **Camada 2 (L2)**: o plano de controle em duas pistas complementares (Nostr como Rede Rápida e IPNS sobre Amino DHT global \+ LAN/mDNS como Rede Lenta Determinística) e a descoberta dinâmica em três camadas.

---

# **Parte 3 de 11 — NOTFEED-RFC-001 (Parte B): Plano de Controle em Duas Pistas (L2) e Descoberta Dinâmica**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 03-rfc-001-b-plano-de-controle-e-descoberta.md  
> * **Identificador Normativo:** NOTFEED-RFC-001 (Parte B)  
> * **Camada Coberta:** Camada 2 (L2) — Descoberta e Plano de Controle  
> * **Status:** Normativo  
> * **Escopo:** Plano de controle em duas pistas complementares (**Nostr \+ WebRTC *ctrl-sync*** como Rede Rápida e **IPNS sobre Amino DHT global \+ LAN/mDNS** como Rede Lenta Determinística), interface com o disjuntor de 10 minutos, Delegated Routing HTTP v1, *reprovide* colaborativo de master\_ipns, descoberta dinâmica de infraestrutura em três camadas e blindagem contra *Eclipse* e vazamento de IP.

## **1\. Escopo e Contrato de Fronteira da Camada 2**

A **Camada 2 (L2)** é responsável exclusivamente por localizar, resolver e propagar artefatos de controle assinados — documentos de autoridade (notfeed-auth/2) e ponteiros operacionais (epoch, seq\_counter, PageRootCID) — além de descobrir a infraestrutura comunitária disponível para a Camada 1\.

> * **Produtora não confiável de candidatos:** nenhum relay Nostr, nó Kademlia, servidor de roteamento delegado, diretório comunitário ou par WebRTC detém autoridade sobre o estado de uma página. Todo artefato obtido em L2 **DEVE** ser entregue à Camada 3 (Motor Zero-Trust) como candidato não confiável para validação criptográfica e ordenação.  
> * **Independência de disponibilidade (Transporte 1-de-N):** embora documentos de autoridade sejam co-assinados localmente em quórum criptográfico 2-de-2 na máquina do autor, a propagação na Camada 2 é estritamente assíncrona e independente. Nenhuma pista **DEVE** exigir que a outra esteja acessível simultaneamente para publicar ou validar uma página.  
> * **Interface bidirecional com a Camada 3:** L2 alimenta L3 com candidatos descobertos e acata da Camada 3 duas diretivas operacionais: (a) **comandos de pausa da pista rápida e consulta determinística ao IPNS** quando o disjuntor de 10 minutos dispara, e (b) **limites de cadência e congelamento** (disciplina de 10 minutos na redistribuição e bloqueio operacional de 24 horas).  
> * **Substituibilidade total:** os protocolos ativos em L2 são intercambiáveis. A arquitetura v1.1.1 adota a Amino DHT global somada a LAN/mDNS para alcance imediato e resistência a *Eclipse*, mantendo a fronteira L2 ↔ L3 preparada para acoplar novos protocolos de descoberta ou uma DHT comunitária paralela no futuro sem alterar as Camadas 3, 4 ou 5\.

## **2\. Plano de Controle em Duas Pistas Complementares**

A Camada 2 rejeita a visão hierárquica de "protocolo principal" versus "reserva passiva". **Nostr** e **IPNS** desempenham papéis estruturais distintos e complementares de mesmo nível arquitetural: um otimiza a velocidade de entrega; o outro garante previsibilidade e convergência determinística.

| Dimensão | Rede Rápida (*Fast Lane*) | Rede Lenta Determinística (*Canonical Lane*) |
| :---- | :---- | :---- |
| **Protocolos Ativos** | **Nostr** (kind: 30078\) \+ **WebRTC *ctrl-sync*** | **IPNS** sobre **Amino DHT Global** (/ipfs/kad/1.0.0) \+ **LAN DHT** (/ipfs/lan/kad/1.0.0) / **mDNS** |
| **Objetivo Primário** | Entregar com latência mínima o ponteiro PageRootCID e dicas para busca imediata de blocos na Camada 1\. | Fornecer âncora previsível e determinística da ponta canônica vigente da página e da sua autoridade. |
| **Critério Nativo da Rede** | Relays padrão substituem eventos endereçáveis comparando created\_at (suscetível a dessincronia e rajadas). | Nós Kademlia ordenam registros nativamente pelo inteiro Sequence (seq\_counter ou epoch), sem depender de relays ou relógios de terceiros. |
| **Comportamento sob Estresse** | Sujeita a relays heterogêneos atrasados, acúmulo de versões antigas e disparos em lote (*Batch Replay*). | Maior latência de propagação, porém imune a acúmulo arbitrário de relays e ideal como árbitro de reconciliação. |
| **Interação no Cliente** | Escuta ativa em operação normal; submetida ao **disjuntor de 10 minutos** ao apresentar rajadas. | Consultada de forma determinística na reconciliação acionada pelo disjuntor, em falhas de relays ou em checagens periódicas. |

## **3\. Operação da Rede Rápida (*Fast Lane*: Nostr \+ WebRTC *ctrl-sync*)**

A Rede Rápida acelera a percepção de atualizações legítimas em segundos e oferece propagação lateral direta entre leitores.

### **3.1 Relays Nostr (kind: 30078\)**

> * **Separação entre autoridade e operação:** documentos notfeed-auth/2 circulam como eventos endereçáveis sob a chave mestra **master\_nostr** (carregando a co-assinatura Ed25519 de master\_ipns), enquanto atualizações ordinárias da página circulam sob a chave operacional **op\_nostr** da época ativa contendo o inteiro seq\_counter e o PageRootCID.  
> * **Piso monotônico de created\_at no publicador:** como relays Nostr convencionais substituem eventos endereçáveis avaliando exclusivamente o campo created\_at, o aplicativo publicador **DEVE** consultar os relays ativos (quando online) antes de assinar uma publicação e definir created\_at como o maior valor entre o relógio local atual e o maior created\_at já observado para aquela página acrescido de um segundo. Essa regra impede que um dispositivo com relógio atrasado tenha sua nova versão silenciosamente descartada pelos relays.  
> * **Desacoplamento na leitura:** clientes leitores **NÃO DEVEM** utilizar created\_at para eleger a versão vencedora. A decisão pertence exclusivamente à Camada 3 pela tupla (epoch, seq\_counter, PageRootCID).

### **3.2 Propagação Lateral via WebRTC *ctrl-sync***

> * Leitores conectados simultaneamente em torno de uma mesma página na malha P2P **PODEM** trocar diretamente entre si certificados notfeed-auth/2 e ponteiros assinados vigentes por meio de um canal leve de sincronização de controle (*ctrl-sync*).  
> * Esse canal atua como via ortogonal de alta resistência a censura: permite que uma rotação de época ou uma atualização chegue a leitores mesmo diante de bloqueio simultâneo de relays Nostr e degradação localizada da DHT.

### **3.3 Acoplamento com o Disjuntor de 10 Minutos (Visão de L2)**

> * Sob cadência legítima (no máximo uma atualização a cada 10 minutos), a Rede Rápida entrega a nova versão diretamente ao funil da Camada 3\.  
> * Caso chegue uma **segunda versão válida distinta do mesmo genesis\_id em menos de 10 minutos** pela Rede Rápida (seja por relays dessincronizados ou por um relay hostil disparando histórico acumulado em lote), a Camada 3 aciona o **disjuntor de 10 minutos**: a Camada 2 **DEVE** suspender imediatamente a aceitação de entregas *push* da Rede Rápida para aquele genesis\_id durante 10 minutos e executar uma **consulta direta à Rede Lenta Determinística (IPNS)** para reconciliar a ponta mais recente.  
> * Eventos notfeed-auth/2 válidos co-assinados 2-de-2 (dentro do orçamento de governança definido na Parte 5\) **DEVEM** furar imediatamente essa pausa de 10 minutos.

## **4\. Operação da Rede Lenta Determinística (*Canonical Lane*: IPNS)**

A Rede Lenta Determinística assegura convergência previsível, independência de operadores de relays e sobrevivência de longo prazo das identidades.

### **4.1 Topologia Dual: Amino DHT Global \+ LAN DHT / mDNS**

> * **Escopo WAN (Internet Global):** registros IPNS operam sobre a **Amino DHT pública (/ipfs/kad/1.0.0)**. Essa escolha elimina o problema de *Cold Start* em redes jovens, herda dezenas de milhares de nós globais contra ataques *Eclipse*/Sybil desde o primeiro usuário e camufla o tráfego de controle dentro da rede IPFS global.  
> * **Escopo LAN (Redes Locais sem Internet):** dispositivos na mesma rede local operam em paralelo com **LAN DHT (/ipfs/lan/kad/1.0.0)** e descoberta **mDNS**, mantendo a resolução determinística de páginas mesmo em ambientes desconectados da internet pública.  
> * **Ordenação nativa por inteiro:** registros de autoridade sob **master\_ipns** utilizam o inteiro **epoch** como campo Sequence do IPNS; registros operacionais sob **op\_ipns** utilizam o inteiro **seq\_counter** como campo Sequence. No fluxo crescente normal, a própria DHT converge sem depender de relógios; o campo de validade temporal atua apenas como desempate transitório em caso raro de empate offline simultâneo, superado assim que seq\_counter \+ 1 é publicado.  
> * **Assimetria temporal e proteção anti-rollback:** como o IPNS propaga mais lentamente que relays Nostr, uma consulta acionada pelo disjuntor de 10 minutos pode retornar temporariamente um seq\_counter inferior ao já validado localmente. A Camada 2 apenas entrega o candidato à Camada 3, cuja regra estrita de monotonicidade impede qualquer *rollback*, mantém a versão superior local e agenda nova conferência determinística ao fim da janela de 10 minutos.

### **4.2 Clientes Leves e Delegated Routing HTTP v1**

Operar como nó servidor completo na Amino DHT consome banda e CPU incompatíveis com navegadores, celulares e servidores comunitários enxutos. Por isso, a arquitetura distingue os modos de participação na Rede Lenta:

> * **Clientes Web/PWA e Mobile:** **NÃO DEVEM** operar como servidores Kademlia na Amino DHT. Eles **DEVEM** resolver registros IPNS por meio de **Delegated Routing HTTP v1** encaminhado aos servidores comunitários descobertos nos diretórios ativos (ou a endpoints delegados públicos compatíveis em cenário de emergência).  
> * **Clientes Desktop e Servidores Comunitários:** **PODEM** atuar em modo cliente da Amino DHT ou via roteamento delegado, reservando o modo servidor Kademlia completo apenas a operadores voluntários com banda dedicada.  
> * **Benefício de privacidade:** utilizar Delegated Routing por meio de servidores comunitários confiáveis da escolha do usuário — aliado ao uso da Rede Rápida no cotidiano — reduz a exposição direta do endereço IP do leitor a *crawlers* públicos da Amino DHT.

### **4.3 Sobrevivência do master\_ipns Frio: Validade Longa e *Reprovide* Colaborativo**

A chave mestra master\_ipns permanece fria em custódia offline, enquanto a Amino DHT pública expurga registros inativos de sua memória volátil em aproximadamente **24 a 48 horas**. Para conciliar ambos os requisitos sem jamais exigir acesso periódico às chaves frias:

> 1. **Validade estendida na emissão:** todo registro IPNS assinado por master\_ipns **DEVE** ser emitido com prazo de validade longo (referência normativa de **10 anos**).  
> 2. ***Reprovide*** **colaborativo sem chave privada:** clientes Desktop em modo colaborativo consentido e servidores comunitários Node.js \+ Helia **DEVEM** re-anunciar periodicamente na Amino DHT os **bytes já assinados** dos registros IPNS vigentes (master\_ipns e op\_ipns) das páginas que sustentam. Como o *reprovide* apenas republica o envelope criptográfico intacto, **não exige acesso à chave privada**.  
> 3. **Obsolescência exclusivamente por epoch:** a invalidação de um registro master\_ipns antigo fundamenta-se exclusivamente na chegada de um documento notfeed-auth/2 co-assinado 2-de-2 com número epoch superior — nunca na expiração do prazo de validade do registro anterior.

## **5\. Cura Cruzada e Disciplina de Redistribuição**

Sempre que um canal entrega uma versão válida superior à retida por outro canal — por exemplo, quando o IPNS, um pacote .car Perfil B importado via Bluetooth ou o WebRTC *ctrl-sync* apresenta uma versão mais nova do que a armazenada em relays Nostr atrasados — clientes em modo emissor consentido e servidores comunitários **DEVERIAM** executar **cura cruzada**, retransmitindo os artefatos assinados vigentes para alinhar as duas pistas.

Toda retransmissão e cura cruzada na Camada 2 subordina-se estritamente a duas travas:

> * **Cadência de 10 minutos na redistribuição:** clientes emissores **DEVEM** limitar a redistribuição e o *rebroadcast* de ponteiros a no máximo **uma versão a cada 10 minutos por genesis\_id**, garantindo que a malha comunitária nunca amplifique rajadas.  
> * **Respeito ao congelamento operacional de 24 horas:** enquanto um genesis\_id estiver sob bloqueio anti-spam de 24 horas na Camada 3, a Camada 2 **DEVE** suspender qualquer *rebroadcast* operacional de novas versões daquela época, liberando passagem imediata apenas para eventos notfeed-auth/2 válidos dentro do orçamento de governança.

## **6\. Descoberta Dinâmica de Infraestrutura em 3 Camadas**

Para eliminar listas estáticas engessadas no binário dos aplicativos sem criar pontos centrais de censura ou sequestro, a descoberta de servidores comunitários (Node.js \+ Helia), relays Nostr e espelhos Blossom opera em três camadas hierárquicas.

| Camada de Descoberta | Fonte | Escopo de Uso | Mecanismo de Atualização |
| :---- | :---- | :---- | :---- |
| **1\. Diretórios Comunitários Automatizados** | Múltiplas contas Nostr e endereços IPNS independentes publicando listas assinadas de infraestrutura. | **Global do cliente** (alimenta o pool comunitário ativo). | Sincronização periódica automática em segundo plano \+ sondagem local de saúde e latência. |
| **2\. Indicações do Criador (infra\_hints)** | Bloco opcional declarado no manifest.json da página. | **Isolado àquela página específica** e restrito a **fallback secundário**. | Herdado automaticamente ao abrir a página ou importar um pacote .car offline. |
| **3\. Bootstrap Mínimo e Admissão** | Semente enxuta embutida apenas para o primeiro arranque \+ metadados de política dos nós. | **Inicialização virgem** do aplicativo. | Substituído progressivamente pela Camada 1 após a primeira sincronização. |

### **6.1 Multi-Curadoria e Sondagem Local nos Diretórios Comunitários**

> * **Proibição de diretório único obrigatório:** aplicativos **NÃO DEVEM** depender de um único endereço IPNS ou conta Nostr oficial como fonte exclusiva de infraestrutura. O usuário **DEVE** poder adicionar, remover ou priorizar diretórios comunitários independentes.  
> * **Verificação ativa local:** o cliente não confia cegamente na disponibilidade declarada em um diretório; ele sonda periodicamente latência, disponibilidade HTTP/WSS e compatibilidade dos nós listados antes de promovê-los ao seu pool ativo.

### **6.2 Perfis de Admissão de *Pinning* Anunciados pelos Servidores**

Para impedir que servidores voluntários listados nos diretórios sofram spam de armazenamento ao se tornarem visíveis na rede, cada servidor comunitário Node.js \+ Helia declara explicitamente no diretório o seu perfil operacional de admissão:

> * **Público com cota e prioridade de Nível 1:** aceita *pinning* comunitário sujeito a cotas de espaço, janela anti-spam (10 versões em 6h → bloqueio de 24h) e retenção prioritária do Nível 1 em caso de pressão de disco.  
> * **Comunitário por *Web of Trust*:** fixa automaticamente apenas páginas vinculadas a identidades seguidas pelo operador ou por sua rede de confiança no Nostr.  
> * **Privado / *Allowlist*:** serve apenas um conjunto fechado de genesis\_id ou identidades autorizadas pelo operador, podendo ainda oferecer leitura pública em cache.  
> * **Somente Relay / Bootstrap / Delegated Routing:** apoia conectividade (Circuit Relay v2 limitado e Delegated Routing HTTP v1) sem oferecer serviço aberto de *pinning* persistente.

## **7\. Guardrails de Segurança, Privacidade e Anti-*Eclipse* na Camada 2**

### **7.1 Caráter Consultivo e Privacidade Passiva de infra\_hints**

> 1. **Zero autoridade criptográfica:** diretórios comunitários e infra\_hints apenas sugerem *onde procurar dados*. O comprometimento total de um diretório não permite forjar, adulterar nem impor *rollback* em nenhuma página validada pela Camada 3\.  
> 2. **Acionamento estritamente em fallback secundário:** os relays e nós listados em infra\_hints de uma página **NÃO DEVEM** ser consultados na abertura normal caso a malha comunitária e os diretórios padrão já tenham entregado o ponteiro e os blocos. Essa restrição impede que um autor malicioso colete o endereço IP real de cada leitor através de servidores sob seu controle.  
> 3. **Isolamento de escopo:** entradas de infra\_hints **NÃO DEVEM** ser promovidas automaticamente ao pool global de relays ou nós comunitários do usuário sem consentimento explícito, impedindo rastreamento cruzado do grafo completo de leitura do cliente.  
> 4. **Limites rígidos anti-SSRF e anti-DDoS:** clientes **DEVEM** aceitar no máximo **3 relays Nostr** e **3 nós comunitários** por manifest.json, descartando obrigatoriamente qualquer endereço apontando para redes locais, *loopback*, endereços privados ou faixas reservadas.

### **7.2 Mitigação de *Eclipse Attack* e Extensibilidade Futura**

Embora operar o IPNS na Amino DHT global eleve drasticamente o custo de ataques *Eclipse* em comparação a uma DHT isolada pequena, a Camada 2 combina quatro defesas complementares para blindar a resolução contra censura direcionada ou isolamento regional:

> * **Escala global da Amino DHT:** exige que o censor controle dezenas de nós próximos em uma tabela Kademlia de dezenas de milhares de participantes globais.  
> * **Consultas por caminhos disjuntos:** implementações que consultam a DHT diretamente **DEVERIAM** empregar buscas por rotas independentes para reduzir captura por vizinhos Sybil.  
> * **Cruzamento oportunista via diretórios e WebRTC *ctrl-sync*:** clientes cruzam respostas da DHT com consultas HTTP aos servidores comunitários dos diretórios ativos e com trocas laterais entre leitores da página.  
> * **Penalidade por divergência de frescor:** quando um grupo de pares da DHT ou relays devolve ausência (404) ou versões antigas contraditas por um candidato criptograficamente válido e mais recente obtido em outro canal, a Camada 3 registra penalidade de *peer scoring* contra esses intermediários.  
> * **Caminho limpo para evolução futura:** caso a Amino DHT degrade ou passe a filtrar registros do ecossistema no futuro, uma DHT comunitária paralela dedicada (como /notfeed/kad/1.0.0) ou novos protocolos de descoberta **PODEM** ser adicionados em L2 sem exigir qualquer alteração na identidade (genesis\_id), no quórum 2-de-2, no seq\_counter ou no formato das páginas.

## **8\. Checklist de Conformidade da Camada 2 (Parte 3\)**

> 1. Nostr \+ WebRTC *ctrl-sync* (Rede Rápida) e IPNS sobre Amino DHT global \+ LAN/mDNS (Rede Lenta Determinística) operam como pistas complementares de mesmo nível, com transporte assíncrono 1-de-N sem dependência simultânea de disponibilidade.  
> 2. O publicador aplica o piso monotônico de created\_at nos relays Nostr; o leitor ignora created\_at na eleição da versão vencedora.  
> 3. Ao receber comando do disjuntor de 10 minutos (2ª versão distinta em menos de 10 minutos na Rede Rápida), a Camada 2 pausa entregas *push* da pista rápida por 10 minutos e aciona consulta determinística ao IPNS, sem causar *rollback* em caso de atraso de propagação.  
> 4. Clientes Web/PWA e Mobile consultam a Amino DHT via Delegated Routing HTTP v1, sem rodar servidores Kademlia completos.  
> 5. Registros master\_ipns são emitidos com validade longa (referência de 10 anos) e mantidos vivos na Amino DHT por *reprovide* colaborativo sem chave privada conduzido por clientes Desktop e servidores comunitários.  
> 6. Cura cruzada e redistribuição em L2 respeitam estritamente o limite de 1 versão a cada 10 minutos por genesis\_id e o congelamento de 24 horas (com passagem imediata para notfeed-auth/2 dentro do orçamento de governança).  
> 7. A descoberta dinâmica suporta múltiplos diretórios comunitários com sondagem local, declara perfis de admissão de *pinning* nos servidores e restringe infra\_hints a fallback secundário passivo, isolado por página, limitado a 3 relays e 3 nós e livre de endereços locais ou privados.

Com as Camadas 1 e 2 (toda a **NOTFEED-RFC-001**) concluídas nas Partes 2 e 3, o próximo documento inicia a **Cintura Estreita (Camada 3 — NOTFEED-RFC-002)**: o modelo de identidade em dois níveis, o quórum criptográfico offline 2-de-2, o genesis\_id imutável e o encadeamento migration\_chain.

---

# **Parte 4 de 11 — NOTFEED-RFC-002 (Parte A): Identidade em 2 Níveis, Quórum Offline 2-de-2, genesis\_id e migration\_chain**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 04-rfc-002-a-identidade-e-quorum-2-de-2.md  
> * **Identificador Normativo:** NOTFEED-RFC-002 (Parte A)  
> * **Camada Coberta:** Camada 3 (L3) — Núcleo Protocolar (*Cintura Estreita*)  
> * **Status:** Normativo  
> * **Escopo:** Hierarquia criptográfica em dois níveis, derivação determinística (HKDF-SHA512), perfis de custódia (*seed* BIP-39 única versus duas *seeds* independentes), quórum criptográfico offline 2-de-2 versus transporte assíncrono 1-de-N, documento de autoridade notfeed-auth/2, ciclo de vida de épocas e *tombstone*, identificador perpétuo genesis\_id e cadeia histórica migration\_chain.

## **1\. Escopo e Posição na Cintura Estreita (Camada 3\)**

A **Camada 3 (L3)** constitui a cintura estreita invariante da arquitetura. Enquanto as Camadas 1 e 2 movimentam blocos e ponteiros sem qualquer garantia de confiança, esta primeira parte da **NOTFEED-RFC-002** estabelece a raiz criptográfica que define *quem tem autoridade sobre uma página* e *como essa autoridade sobrevive ao tempo, à perda de dispositivos e à evolução de protocolos*.

> * **Independência de autoridades centrais:** a identidade de uma página notfeed **NÃO DEVE** depender de registros de domínio (DNS), autoridades certificadoras (CA/TLS), servidores de contas ou diretórios oficiais.  
> * **Independência do transporte:** a validade de uma identidade e de suas transições de governança **DEVE** ser verificável localmente na CPU do leitor com base apenas nos artefatos criptográficos recebidos, independentemente de terem chegado via Nostr, IPNS na Amino DHT, WebRTC *ctrl-sync*, HTTP estático ou pacote .car offline.  
> * **Separação entre governança e operação diária:** o modelo criptográfico **DEVE** isolar a raiz permanente de identidade (mantida fria e raramente tocada) das credenciais quentes empregadas nos dispositivos cotidianos de publicação.

## **2\. Hierarquia de Chaves em Dois Níveis**

Cada página notfeed opera sob dois planos criptográficos estritamente segregados — um par de **chaves mestras frias** (autoridade) e um par de **chaves operacionais quentes** (execução diária por epoch).

| Nível | Chaves | Curva / Assinatura | Custódia | Operações Permitidas | Impacto em Caso de Roubo |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Nível Raiz (Frio)** | **master\_nostr** e **master\_ipns** | secp256k1 (Schnorr) e Ed25519 | Offline (papel, cofre ou módulo isolado); nunca armazenadas nos dispositivos diários de publicação. | Exclusivamente assinar documentos de governança **notfeed-auth/2** (inauguração, rotação de época, migração planejada e *tombstone*). | Roubo isolado de uma única mestra bloqueia sequestro silencioso (quórum 2-de-2 falha); comprometimento simultâneo das duas é a fronteira física do modelo. |
| **Nível Operacional (Quente)** | **op\_nostr** e **op\_ipns** | secp256k1 (Schnorr) e Ed25519 | Dispositivos cotidianos do autor durante o mandato da epoch vigente. | Assinar ponteiros de versão (seq\_counter \+ PageRootCID) nos relays Nostr, na Amino DHT e em envelopes .car. | **Contido à época ativa:** revogado imediatamente pela emissão de epoch \+ 1 sob quórum 2-de-2, sem perda de seguidores nem de identidade. |

### **Regras Normativas da Separação em Dois Níveis**

> 1. **Proibição de uso cotidiano das chaves mestras:** clientes publicadores **NÃO DEVEM** utilizar master\_nostr ou master\_ipns para assinar atualizações ordinárias de conteúdo da página, nem manter chaves privadas mestras residentes em memória ou armazenamento ativo do aplicativo diário.  
> 2. **Simetria protocolar de raiz:** manter uma chave mestra dedicada para cada curva e protocolo (master\_nostr e master\_ipns) assegura simetria integral entre a Rede Rápida e a Rede Lenta Determinística (Parte 3), permitindo que leitores validem rotações de época mesmo em apagão total de uma das redes.  
> 3. **Delegação com escopo de época:** toda chave operacional só possui autoridade dentro da epoch declarada no documento notfeed-auth/2 vigente. Ao ser substituída por uma época superior, qualquer assinatura produzida pela chave operacional anterior **DEVE** ser rejeitada pelo Motor Zero-Trust.

## **3\. Derivação Determinística (HKDF-SHA512) e Perfis de Custódia**

Para combinar simplicidade de backup humano com isolamento criptográfico rigoroso entre funções, a arquitetura adota derivação determinística baseada em **HKDF-SHA512** com separação explícita de domínio (*domain separation*).

### **3.1 Regras de Derivação e Isolamento de Domínio**

> * **Separação criptográfica por papel:** cada material de chave derivado (master\_nostr, master\_ipns, op\_nostr e op\_ipns) **DEVE** empregar contextos de domínio distintos e não sobrepostos, vinculando chaves operacionais ao identificador da página e ao número inteiro da epoch.  
> * **Independência entre épocas:** o comprometimento de uma chave operacional da epoch N **NÃO DEVE** permitir derivar, prever ou reconstruir as chaves mestras nem chaves operacionais de qualquer outra época ou página.

### **3.2 Dois Perfis de Custódia (Transparentes para os Leitores)**

A arquitetura suporta dois perfis operacionais de geração das chaves mestras sem qualquer alteração no protocolo de verificação dos clientes leitores:

| Perfil de Custódia | Origem das Chaves Mestras | Vantagem Principal | Fronteira de Risco |
| :---- | :---- | :---- | :---- |
| **Perfil Padrão (*Seed* Única BIP-39)** | master\_nostr e master\_ipns derivam deterministicamente da mesma frase mnemônica BIP-39 (12 ou 24 palavras) mantida offline. | Backup simples e recuperável em um único segredo humano; garante simetria na DHT e migração planejada de protocolo. | O vazamento da frase mnemônica única expõe simultaneamente ambas as raízes. |
| **Perfil de Alta Custódia (Duas *Seeds* Independentes)** | master\_nostr e master\_ipns originam-se de duas *seeds* fisicamente separadas (por exemplo, armazenadas em cofres ou locais distintos). | Isolamento físico real entre as duas raízes: o roubo completo de uma custódia fria ainda deixa o invasor preso em quórum 1-de-2 insuficiente. | Exige backup disciplinado de dois segredos independentes; a perda definitiva de uma das *seeds* impede futuras emissões 2-de-2. |

Clientes leitores **NÃO DEVEM** assumir qual perfil de custódia o autor utiliza: o Motor Zero-Trust valida exclusivamente as chaves públicas e as assinaturas presentes no documento notfeed-auth/2.

## **4\. Quórum Criptográfico Offline 2-de-2 versus Transporte Assíncrono 1-de-N**

O modelo de governança do notfeed fundamenta-se na separação rigorosa entre o **requisito criptográfico de emissão** (2-de-2 offline) e o **requisito de disponibilidade de rede** (1-de-N assíncrono).

### **4.1 Natureza Estreitamente Offline do Quórum 2-de-2**

> * **Assinatura local em um único artefato:** o quórum 2-de-2 acontece inteiramente offline na máquina do autor no momento de emitir um documento notfeed-auth/2. Ambas as chaves mestras assinam o mesmo payload canônico — master\_nostr aplica assinatura Schnorr e master\_ipns aplica assinatura Ed25519 — selando um artefato estático e autossuficiente antes de tocar qualquer rede.  
> * **Independência total de disponibilidade na rede (1-de-N):** uma vez selado, o documento é publicado de forma assíncrona nos canais disponíveis (Nostr, master\_ipns na Amino DHT, WebRTC *ctrl-sync* ou Bloco 0 do pacote .car Perfil B). O leitor precisa receber o documento por **apenas um canal ativo** para validar localmente ambas as assinaturas com as chaves públicas já conhecidas — Nostr e IPNS **jamais** precisam estar online ao mesmo tempo.

### **4.2 Por que Quórum 1-de-2 é Proibido**

Permitir que apenas uma chave mestra substituísse a outra unilateralmente dobraria a superfície de sequestro da identidade: um invasor que obtivesse apenas uma das raízes expulsaria silenciosamente a raiz legítima restante. Sob a regra normativa **2-de-2**:

| Cenário de Governança | Assinatura master\_nostr | Assinatura master\_ipns | Decisão Obrigatória do Motor Zero-Trust |
| :---- | :---- | :---- | :---- |
| **Rotação operacional (epoch \+ 1\) ou *Tombstone*** | Válida | Válida | **Aceito** — revoga a época anterior e aplica a transição de forma simétrica em qualquer canal. |
| **Migração planejada de uma chave mestra ou protocolo** | Válida (raiz atual) | Válida (raiz atual) \+ prova da nova raiz | **Aceito** — substitui automaticamente a chave migrada preservando a continuidade da outra raiz e do genesis\_id. |
| **Tentativa unilateral (roubo de 1 chave mestra isolada)** | Válida (ou ausente) | Ausente/Inválida (ou válida) | **Rejeitado com Alerta Crítico** — bloqueia a transição unilateral, congela atualizações automáticas e sinaliza divergência crítica de raízes ao leitor (*fail-closed*). |
| **Comprometimento simultâneo de ambas as raízes** | Forjada com chave vazada | Forjada com chave vazada | **Fronteira física do modelo** — fora do alcance de defesa criptográfica pura; mitigado por custódia fria rigorosa, perfil de duas *seeds* e aviso fora de banda. |

## **5\. Documento de Autoridade Canônico (notfeed-auth/2)**

O documento **notfeed-auth/2** atua como procuração criptográfica canônica de uma página. Todo documento de autoridade **DEVE** ser serializado em representação canônica determinística antes da geração das duas assinaturas mestras.

### **5.1 Campos Normativos do Payload Canônico**

| Campo | Obrigatoriedade | Papel Arquitetural |
| :---- | :---- | :---- |
| **Versão do protocolo (v)** | **OBRIGATÓRIO** | Fixado em notfeed-auth/2, identificando o esquema de governança simétrica 2-de-2. |
| **Identificador da página (d)** | **OBRIGATÓRIO** | Identificador estável da página no escopo do autor, participante da formação do genesis\_id. |
| **Chaves mestras vigentes (master\_nostr, master\_ipns)** | **OBRIGATÓRIO** | Declara explicitamente o par raiz ativo responsável pela co-assinatura 2-de-2 desta época. |
| **Número da época (epoch)** | **OBRIGATÓRIO** | Inteiro positivo estritamente crescente (1, 2, 3...). Em qualquer canal, uma época maior prevalece incondicionalmente sobre épocas anteriores. |
| **Âncora temporal da época (epoch\_started\_at)** | **OBRIGATÓRIO** | Timestamp Unix de inauguração da época, selado pelas chaves mestras frias para ancorar o teto absoluto de cadência (Parte 5\) sem que uma op\_key roubada consiga alterá-lo. |
| **Estado de governança (status)** | **OBRIGATÓRIO** | Assume exclusivamente active (página em operação) ou revoked (*tombstone* terminal definitivo). |
| **Chaves operacionais autorizadas (op\_nostr, op\_ipns)** | **OBRIGATÓRIO** quando status \= active | Delega o par de chaves quentes autorizado a assinar versões da página nesta época; omitido ou vazio quando status \= revoked. |
| **Bloco de migração (migration)** | **OPCIONAL** | Presente quando a época realiza substituição planejada de master\_nostr, master\_ipns ou ambos, contendo a nova chave pública e sua prova de posse (*proof of possession*). |
| **Cadeia de migrações (migration\_chain)** | **OBRIGATÓRIO** após qualquer migração de mestra | Lista ordenada e compacta de todos os certificados históricos de substituição de chaves mestras desde o gênese até a época vigente. |
| **Co-assinatura 2-de-2 (sig\_nostr, sig\_ipns)** | **OBRIGATÓRIO** | Assinatura Schnorr de master\_nostr e assinatura Ed25519 de master\_ipns calculadas sobre o mesmo payload canônico. |

### **5.2 Espelhamento nos Planos de Controle e Vínculo com o Manifesto**

> * **Rede Rápida (Nostr):** publicado como evento endereçável kind: 30078 sob master\_nostr, transportando o payload canônico e a co-assinatura Ed25519 de master\_ipns.  
> * **Rede Lenta Determinística (IPNS):** armazenado como bloco endereçado por conteúdo apontado pelo registro IPNS permanente de **master\_ipns**, utilizando o inteiro **epoch** como Sequence nativa do IPNS e validade estendida (referência de 10 anos) mantida por *reprovide* colaborativo (Parte 3).  
> * **Pacote Offline / HTTP Estático (.car Perfil B):** embutido no Bloco 0 (envelope) para validação integral sem acesso à internet (Parte 2).  
> * **Atestado cruzado no manifest.json (L4):** toda versão publicada na Camada 4 referencia a identidade raiz e a epoch sob a qual foi emitida, impedindo que um bloco de página assinado em uma época ou identidade seja enxertado em outra.

## **6\. Ciclo de Vida de Governança: Épocas, Rotação, Migração e *Tombstone***

### **6.1 Inauguração (epoch \= 1\)**

No nascimento da página, o autor gera master\_nostr e master\_ipns, define o identificador d, deriva o primeiro par operacional (op\_nostr, op\_ipns) e emite o documento notfeed-auth/2 com epoch \= 1, status \= active e epoch\_started\_at preenchido. A tupla fundadora (master\_nostr\_0, master\_ipns\_0, d) fixa permanentemente o genesis\_id da página.

### **6.2 Rotação Operacional (epoch \+ 1\)**

Acionada em caso de perda, roubo ou descarte de dispositivo, ou por higiene periódica de chaves:

> * O autor utiliza o quórum offline 2-de-2 para emitir notfeed-auth/2 com epoch incrementado, novo epoch\_started\_at e novas chaves operacionais — podendo rotacionar apenas op\_nostr, apenas op\_ipns ou o par completo.  
> * Assim que validada pelos leitores e servidores comunitários, a nova época **revoga imediatamente** as chaves operacionais anteriores e reinicia o contador de versões da página (seq\_counter \= 1).  
> * **Integração com o orçamento de *bypass* (Parte 5):** para garantir recuperação rápida mesmo que um invasor tenha disparado bloqueio anti-spam com a op\_key roubada, eventos notfeed-auth/2 válidos furam imediatamente pausas de 10 minutos do disjuntor e bloqueios operacionais de 24 horas — sujeitos ao orçamento anti-abuso de **no máximo 2 rotações de época por janela de 7 dias** com privilégio de limpeza.

### **6.3 Migração Planejada de Chave Mestra ou Protocolo**

Se o autor precisar substituir master\_nostr, master\_ipns ou evoluir uma das curvas/protocolos no futuro sem perder seguidores nem endereço contínuo:

> 1. O documento notfeed-auth/2 da nova época declara a chave substituta no bloco migration e **DEVE** ser co-assinado 2-de-2 pelo **par de chaves mestras vigente antes da migração**.  
> 2. A chave substituta **DEVE** fornecer prova criptográfica de posse (*proof of possession*) sobre o certificado de transição, impedindo que um erro de digitação ou chave pública malformada torne a identidade irrecuperável.  
> 3. O certificado de transição é anexado ao final de migration\_chain. A partir dessa época, os leitores passam a exigir co-assinatura 2-de-2 do **novo par de chaves mestras resultante**, preservando intacta a outra chave mestra não migrada e o mesmo genesis\_id.

### **6.4 Encerramento Definitivo (*Tombstone*)**

Quando o autor decide encerrar permanentemente uma página, emite um documento notfeed-auth/2 co-assinado 2-de-2 com epoch superior e status \= revoked:

> * O *tombstone* é **irreversível**: uma vez validado e comitado para um genesis\_id, clientes e servidores comunitários **DEVEM** rejeitar qualquer tentativa posterior de reativação ou atualização operacional, encerrando o *seeding* ativo da página e exibindo aviso transparente de encerramento pelo autor.

## **7\. Identidade Perpétua: genesis\_id Imutável e migration\_chain**

Como tanto eventos Nostr kind: 30078 quanto registros IPNS são estruturas **substituíveis** (cada nova publicação sobrescreve a anterior na rede), migrações sucessivas de chaves mestras criariam dois riscos críticos sem proteção dedicada: perda de linhagem para leitores que ficaram offline entre migrações e quebra das chaves primárias de armazenamento local. Dois mecanismos invariantes eliminam ambos os problemas.

### **7.1 Identificador Eterno (genesis\_id)**

> * **Definição:** o **genesis\_id** é definido como o hash **SHA-512** calculado sobre a tupla fundadora canônica da página: (master\_nostr\_inicial, master\_ipns\_inicial, d).  
> * **Imutabilidade absoluta:** o genesis\_id **NÃO DEVE** jamais ser recalculado após o nascimento da página — mesmo que master\_nostr seja migrada, que master\_ipns seja migrada, que múltiplas épocas se passem ou que a página alterne seu algoritmo de árvore entre sha2-256 e sha3-512.  
> * **Chave primária perpétua na Camada 3:** todo estado persistente no cliente e nos servidores comunitários — contagem de referências (*refcount*) do Garbage Collector, histórico anti-rollback (epoch, seq\_counter), estado da janela anti-spam (6h/24h), orçamento de rotações de época (2/7d) e *denylist* do comando purge — **DEVE** ser indexado exclusivamente por genesis\_id.

### **7.2 Cadeia de Migração Embutida (migration\_chain)**

> * **Resolução da sobrescrita na rede:** se uma página nasce com (M\_N0, M\_I0), migra M\_N0 → M\_N1 na epoch 2 e posteriormente migra M\_I0 → M\_I1 na epoch 3, o registro da epoch 2 é sobrescrito nos relays e na DHT. Ao embutir todos os certificados históricos de substituição de chaves mestras em migration\_chain dentro do notfeed-auth/2 vigente, qualquer leitor que esteve offline desde a epoch 1 valida a linhagem completa (M\_N0, M\_I0) → (M\_N1, M\_I0) → (M\_N1, M\_I1) em uma única leitura autossuficiente, sem consultar arquivos históricos externos.  
> * **Compactação e limites:** como substituições de chaves mestras são eventos excepcionais na vida de uma identidade, a cadeia permanece enxuta. O Motor Zero-Trust **DEVE** validar cada elo sequencialmente a partir do último par mestre confiável conhecido pelo leitor (ou desde o gênese em primeiro contato), rejeitando imediatamente qualquer documento com elo ausente, fora de ordem ou sem co-assinatura 2-de-2 válida.  
> * **Alinhamento com referências entre páginas (page\_ref):** em conformidade com a Camada 4 (Parte 7), dicas IPNS em links page\_ref apontam exclusivamente para master\_ipns (jamais para op\_ipns efêmero), preservando a validade estrutural de links entre páginas após rotações operacionais e permitindo rastrear migrações via migration\_chain.

## **8\. Checklist de Conformidade da Parte 4 (NOTFEED-RFC-002 — Parte A)**

> 1. A identidade separa estritamente chaves mestras frias (master\_nostr em secp256k1 e master\_ipns em Ed25519) de chaves operacionais quentes (op\_nostr e op\_ipns) vinculadas a uma epoch específica.  
> 2. A derivação utiliza HKDF-SHA512 com separação explícita de domínio, suportando tanto o perfil padrão (*seed* BIP-39 única) quanto o perfil opcional de duas *seeds* independentes de forma transparente aos leitores.  
> 3. Todo documento notfeed-auth/2 exige quórum criptográfico offline 2-de-2 (co-assinatura local de ambas as chaves mestras), enquanto sua distribuição na rede permanece 1-de-N e assíncrona, sem exigir disponibilidade simultânea de Nostr e IPNS.  
> 4. Tentativas unilaterais com assinatura 1-de-2 são rejeitadas com alerta crítico de divergência entre raízes e congelamento de atualizações automáticas.  
> 5. notfeed-auth/2 sela epoch, epoch\_started\_at, status (active ou revoked), chaves operacionais, bloco opcional de migration (com prova de posse da chave substituta) e migration\_chain.  
> 6. O tombstone (status \= revoked) é irreversível e interrompe definitivamente aceitação e redistribuição futuras para aquele genesis\_id.  
> 7. O genesis\_id (SHA-512 da tupla fundadora) permanece imutável por toda a vida da página e serve de chave primária exclusiva para GC (*refcount*), anti-rollback, bloqueios anti-spam, orçamento de rotações e *denylist*.  
> 8. A migration\_chain embutida permite que leitores offline por múltiplas migrações validem toda a linhagem de chaves mestras em uma única leitura sem depender de registros históricos na rede.

Com o modelo de identidade, o quórum offline 2-de-2 e a linhagem perpétua especificados nesta Parte 4, a **Parte 5** (**NOTFEED-RFC-002 — Parte B**) especifica os demais pilares da Cintura Estreita (Camada 3): a agilidade criptográfica de CIDs (sha2-256 padrão \+ sha3-512 opcional), a ordenação por seq\_counter, o **Disjuntor da Rede Rápida (10 minutos)**, a cadência física e a defesa anti-spam completa.

---

# **Parte 5 de 11 — NOTFEED-RFC-002 (Parte B): Agilidade de CID, seq\_counter, Disjuntor de 10 Minutos, Cadência e Anti-Spam**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md  
> * **Identificador Normativo:** NOTFEED-RFC-002 (Parte B)  
> * **Camada Coberta:** Camada 3 (L3) — Núcleo Protocolar (*Cintura Estreita*)  
> * **Status:** Normativo  
> * **Escopo:** Agilidade criptográfica de CIDs (sha2-256 padrão e sha3-512 opcional), ordenação determinística sem relógio por (epoch, seq\_counter, PageRootCID), disciplina de 10 minutos na publicação e redistribuição, Disjuntor da Rede Rápida, consolidação em lote (*coalescing*), envelope físico de cadência com folga de *clock skew*, defesa anti-spam (10 em 6h → 24h), orçamento de AUTHORITY\_BYPASS (2 rotações em 7 dias) e mitigação de *Ghost CIDs*.

## **1\. Escopo e Papel desta Parte na Cintura Estreita (Camada 3\)**

Enquanto a **Parte 4** definiu *quem* possui autoridade criptográfica sobre uma página (master\_nostr, master\_ipns, notfeed-auth/2 e genesis\_id), esta segunda parte da **NOTFEED-RFC-002** especifica *quais algoritmos de integridade são aceitos*, *como versões concorrentes convergem sem dependência de relógios* e *quais barreiras matemáticas e operacionais protegem a rede contra exaustão de contador, rajadas de relays e abuso de banda*.

Todas as regras desta seção são avaliadas localmente pelo Motor Zero-Trust na Camada 3, independentemente de o candidato ter sido recebido pela Rede Rápida (Nostr / WebRTC *ctrl-sync*), pela Rede Lenta Determinística (IPNS sobre Amino DHT / LAN) ou por pacote offline .car Perfil B.

## **2\. Agilidade Criptográfica de CID (Allowlist Fechada)**

Para conciliar adoção imediata na rede global com longevidade matemática frente a avanços criptanalíticos ou quânticos, a Camada 3 adota **agilidade de hash sob allowlist fechada**.

| Algoritmo de *Multihash* | Papel Normativo na v1.1.1 | Família Matemática | Motivação Arquitetural |
| :---- | :---- | :---- | :---- |
| **sha2-256** | **Padrão Global Recomendado** | SHA-2 (Merkle–Damgård, 256 bits) | Interoperabilidade imediata com a Amino DHT global, nós comunitários e ecossistema IPFS/IPLD padrão. |
| **sha3-512** | **Opcional Nativo Previsto** | SHA-3 / Keccak (Esponja, 512 bits) | Diversidade estrutural genuína em relação à família SHA-2 e 256 bits de resistência a colisões frente a algoritmos quânticos. |

### **2.1 Regras Normativas de Integridade de Árvore**

> 1. **Allowlist fechada e rejeição imediata:** todo PageRootCID e todo bloco interno da árvore de uma página **DEVE** ser um CIDv1 utilizando exclusivamente sha2-256 ou sha3-512. Qualquer algoritmo fora dessa allowlist (incluindo hashes legados, algoritmos experimentais ou blocos *identity* acima de metadados triviais) **DEVE** sofrer rejeição imediata (REJECT) na Camada 3 antes do download do Nível 1\.  
> 2. **Homogeneidade estrita por versão:** todos os blocos alcançáveis a partir de um PageRootCID (bloco raiz, Nível 1 e subárvore opcional Nível 2\) **DEVEM** utilizar o mesmo algoritmo de *multihash* declarado no PageRootCID. Misturar blocos sha2-256 e sha3-512 dentro de uma mesma versão é **PROIBIDO** e invalida integralmente a versão candidata.  
> 3. **Transição limpa entre versões:** um criador **PODE** alternar sua página de sha2-256 para sha3-512 (ou vice-versa) ao publicar uma nova geração (seq\_counter \+ 1). A nova árvore inteira é construída no algoritmo escolhido, enquanto o Garbage Collector por *refcount* recolhe naturalmente os blocos antigos sem deixar resíduos.  
> 4. **Imutabilidade do genesis\_id:** alternar o algoritmo de CID da árvore da página **NÃO DEVE** alterar o genesis\_id (fixado no nascimento da identidade), preservando intactos o histórico anti-rollback, o estado de bloqueio anti-spam e a *denylist* local.  
> 5. **Desacoplamento do transporte Blossom (L1):** conforme estabelecido na Parte 2, o hash SHA-256 utilizado por servidores Blossom para endereçar um arquivo .car completo atua exclusivamente como integridade de transporte na Camada 1, não restringindo o uso de árvores internas em sha3-512 na Camada 3\.

## **3\. Ordenação Determinística e Convergência Sem Relógio (seq\_counter)**

Para manter a auditoria simples, legível entre runtimes distintos e completamente imune a manipulação de carimbos temporais, o protocolo adota um contador lógico sequencial simples associado ao identificador de conteúdo.

### **3.1 Contador Unificado (seq\_counter)**

> * **Definição:** seq\_counter é um inteiro positivo sem sinal de 32 bits (iniciando em 1 a cada nova epoch e incrementando de uma unidade a cada nova publicação da página).  
> * **Unicidade de representação entre camadas:** exatamente o mesmo inteiro seq\_counter **DEVE** constar no manifest.json (Camada 4), na tag de versão do evento Nostr, no campo nativo Sequence do registro IPNS e nos envelopes .car Perfil B. Valores menores que 1 ou superiores ao teto de 32 bits (4.294.967.295) **DEVEM** ser rejeitados.  
> * **Conferência obrigatória pós-download:** após baixar e validar a integridade do Nível 1, o Motor Zero-Trust **DEVE** confirmar que o seq\_counter gravado no manifest.json é idêntico ao seq\_counter anunciado no ponteiro de controle. Qualquer divergência aciona rejeição dura (REJECT).

### **3.2 Regra de Eleição e Desempate Lexicográfico**

Todos os canais da Camada 2 (Nostr, IPNS, WebRTC *ctrl-sync* e .car Perfil B) convergem no mesmo comparador na Camada 3:

> * **Critério exclusivo de frescor:** o Motor Zero-Trust **NÃO DEVE** utilizar created\_at (Nostr) nem datas de validade (IPNS) para eleger qual versão de uma página é mais recente. Entre dois candidatos criptograficamente válidos, vence estritamente a maior tupla lexicográfica **(epoch, seq\_counter, PageRootCID)**.  
> * **Imunidade a relógios no fluxo normal:** sempre que epoch ou seq\_counter diferem, a decisão é integralmente independente de relógio tanto nos clientes leitores quanto na ordenação nativa de Sequence na Amino DHT.  
> * **Desempate determinístico em escrita concorrente offline:** se dois dispositivos do mesmo autor publicarem offline exatamente na mesma geração seq\_counter gerando conteúdos distintos (PageRootCID\_A e PageRootCID\_B), a comparação lexicográfica sobre a representação canônica do CIDv1 elege o mesmo vencedor determinístico em todos os leitores — inclusive quando um dispositivo publicou em sha2-256 e outro em sha3-512 — sem qualquer possibilidade de manipulação dos bits do hash.  
> * **Comportamento transitório e reconciliação via prev\_cid:** durante a janela curta de um empate offline simultâneo antes da geração seguinte, relays Nostr retêm pelo created\_at (protegido pelo piso monotônico do publicador) e nós IPNS retêm pelo prazo de validade. Ao reconectar, o dispositivo cuja versão foi preterida detecta que o prev\_cid da versão remota vencedora não aponta para o seu PageRootCID local e oferece reconciliação ao criador na geração seq\_counter \+ 1, convergindo imediatamente toda a malha independentemente de relógio.

## **4\. Disciplina de 10 Minutos e Disjuntor da Rede Rápida**

A cadência de **10 minutos (600 segundos)** é o ritmo estrutural da Arquitetura de Distribuição de Páginas. Ela atua em três frentes coordenadas: na disciplina do autor, na redistribuição comunitária e na proteção dos leitores contra rajadas na Rede Rápida.

### **4.1 Disciplina no Publicador e Fluxo de Rascunho Local**

> * **Rascunhos locais ilimitados:** aplicativos publicadores **DEVEM** manter edições de conteúdo, layout e mídia em estado de rascunho local (com pré-visualização responsiva e validação prévia de todos os limites da Camada 4 e Camada 5\) até que o criador confirme estar pronto para publicar.  
> * **Trava explícita de 10 minutos:** após uma publicação operacional bem-sucedida, o aplicativo publicador **DEVE** impedir nova assinatura operacional para aquele genesis\_id durante **10 minutos (600 segundos)**, exibindo claramente o tempo restante e o consumo atual da janela de 6 horas.

### **4.2 Disciplina de 10 Minutos na Redistribuição pelos Clientes**

> * A regra de 10 minutos estende-se normativamente aos clientes emissores (Desktop, Web opcional e Mobile condicional): ao redistribuir (*seeding* ou *rebroadcast*) versões de uma página na malha comunitária, o cliente **DEVE** limitar novas redistribuições a no máximo **uma versão a cada 10 minutos por genesis\_id**.  
> * Essa disciplina garante que a própria malha de leitores não se transforme em amplificadora de rajadas ou de publicações abusivas originadas por um cliente modificado.

### **4.3 Disjuntor da Rede Rápida (10 Minutos) e Reconciliação pelo IPNS**

Na recepção, relays Nostr podem estar dessincronizados ou acumular diversas versões antigas e dispará-las em sequência rápida (*Batch Replay*). Em vez de rejeitar versões válidas ou penalizar imediatamente um autor honesto, o cliente aciona a complementariedade entre as duas pistas da Camada 2:

> 1. **Operação normal (1ª versão na janela):** a primeira versão válida distinta recebida pela Rede Rápida (Nostr ou WebRTC *ctrl-sync*) dentro de uma janela de 10 minutos é aceita e processada normalmente com baixa latência.  
> 2. **Disparo do disjuntor (2ª versão em menos de 10 minutos):** se chegar uma **segunda versão válida distinta** do mesmo genesis\_id pela Rede Rápida em **menos de 10 minutos** após a primeira, o cliente **DEVE**:  
   * **Fechar a recepção *push* da Rede Rápida por 10 minutos** para aquele genesis\_id, ignorando sem consumo de banda todas as versões subsequentes empurradas por relays ou pares durante a pausa;  
   * **Consultar diretamente a Rede Lenta Determinística (IPNS)** para obter de forma canônica a ponta mais recente da página.  
> 3. **Proteção estrita anti-rollback sob atraso do IPNS:** como o IPNS propaga mais lentamente que relays Nostr, a consulta acionada pelo disjuntor pode devolver temporariamente um seq\_counter inferior ao já validado localmente. Graças à monotonicidade de (epoch, seq\_counter, PageRootCID):  
   * Se o IPNS devolver versão **superior**, o cliente salta diretamente para ela (contabilizando apenas o resultado final, sem baixar versões intermediárias);  
   * Se o IPNS devolver versão **inferior ou igual** (ainda em propagação), o cliente **NÃO DEVE** retroceder sua versão local; mantém o estado validado, preserva a Rede Rápida pausada pelo restante dos 10 minutos e agenda nova conferência determinística ao término da janela.  
> 4. **Exceção de governança:** um evento notfeed-auth/2 válido co-assinado 2-de-2 (dentro do orçamento de *bypass* da Seção 7\) **DEVE** furar imediatamente a pausa de 10 minutos do disjuntor.

## **5\. Consolidação em Lote (*Coalescing*) e Envelope Físico de Cadência**

### **5.1 Consolidação em Lote (*Coalescing*) contra *Batch Replay DoS***

Complementando o Disjuntor da Rede Rápida, o Motor Zero-Trust aplica consolidação na entrada para neutralizar ataques em que um relay hostil ou peer malicioso entrega versões antigas legítimas em sequência crescente para tentar disparar falsamente o bloqueio anti-spam de 24 horas contra um autor honesto:

> * **Microjanela de coleta:** ao abrir sincronização simultânea entre múltiplos canais (relays, IPNS, WebRTC e .car), o cliente agrupa candidatos recebidos em uma breve janela de consolidação (**2 a 3 segundos**), seleciona **exclusivamente a maior tupla válida (epoch, seq\_counter, PageRootCID) do lote**, descarta as versões intermediárias sem baixar seus blocos e contabiliza **no máximo 1 atualização** na janela anti-spam de 6 horas.  
> * **Isenção de carga inicial:** na primeira carga de uma página (seq\_counter local igual a zero) ou no primeiro salto consolidado após retorno de longo período offline, apenas a ponta vencedora é comitada e contabilizada.

### **5.2 Envelope Físico de Ticks de 10 Minutos (Horizonte de \~81.660 Anos)**

Para tornar matematicamente inviável que uma chave operacional roubada (op\_key) esgote o espaço de 32 bits do seq\_counter com saltos gigantes (por exemplo, saltando diretamente para 4.294.967.295), o protocolo vincula o avanço aceito de versões à taxa física de **1 tick a cada 10 minutos (600 segundos)** — o que estende a vida útil teórica do contador para cerca de **81.660 anos** — usando duas barreiras ancoradas em relógios que uma op\_key comprometida não consegue falsificar:

| Barreira de Salto | Âncora Temporal (Imune à op\_key) | Fórmula Normativa | Ação ao Ultrapassar |
| :---- | :---- | :---- | :---- |
| **Teto Absoluto da Época** *(sempre aplicado, inclusive na 1ª leitura)* | epoch\_started\_at selado pelas chaves mestras em notfeed-auth/2. | BASE\_FLOOR (10) \+ ticks de 10 min desde epoch\_started\_at \+ **folga de *clock skew* de 7 dias (1.008 ticks)**. | **Acima da folga de 7 dias:** Rejeição Dura (REJECT). **Entre o limite estrito e a folga de 7 dias:** Quarentena Visual com alerta de relógio desregulado. |
| **Teto Relativo Dinâmico** *(aplicado em leituras recorrentes na mesma época)* | Relógio local verificado do leitor na última versão comitada (last\_received\_local). | BASE\_FLOOR (10) \+ ticks de 10 min decorridos desde last\_received\_local. | **Quarentena Visual** exigindo confirmação manual do usuário (bloqueia ataques silenciosos sem travar leitores que importaram um .car antigo via Bluetooth e sincronizaram segundos depois). |

> * **Proteção contra recuo do relógio local:** em ambas as fórmulas, qualquer diferença temporal negativa (causada por ajuste retroativo de NTP ou relógio local desregulado) **DEVE** ser limitada ao mínimo zero (0), preservando sempre a folga BASE\_FLOOR \= 10 para impedir travamento de páginas legítimas.  
> * **Absorção natural de leitores offline:** como o teto relativo cresce continuamente à taxa de 144 ticks por dia (6 ticks por hora), um leitor que permaneça meses sem abrir o aplicativo recebe automaticamente orçamento proporcional ao tempo decorrido, sem exigir tetos arbitrários de salto.

## **6\. Defesa Anti-Spam nos Receptores (Macro-Proteção: 10 em 6h → Bloqueio de 24h)**

Enquanto o Disjuntor de 10 minutos protege o cliente individual contra rajadas curtas na Rede Rápida, a **Janela Anti-Spam de 6 horas** protege a banda, o disco e a bateria de toda a malha (servidores comunitários Node.js \+ Helia e clientes) contra abuso sustentado — incluindo autores maliciosos ou chaves roubadas operando clientes modificados que ignorem a trava local de 10 minutos e publiquem diretamente na Amino DHT ou nos relays.

### **6.1 Janela Deslizante Local e Deduplicação Estrita**

> * **Relógio monotônico do observador:** servidores comunitários e clientes **DEVEM** manter, por genesis\_id na época ativa, uma janela deslizante de **6 horas (21.600 segundos)** medida estritamente pelo **relógio monotônico local do próprio observador** (jamais confiando no carimbo temporal informado pelo remetente).  
> * **Deduplicação obrigatória (anti-enquadramento):** um candidato só incrementa a contagem da janela de 6 horas quando satisfaz simultaneamente: (a) assinatura operacional válida na época ativa; (b) PageRootCID pertencente à allowlist; (c) passagem pelo *coalescing* de entrada; e (d) seq\_counter **estritamente inédito** e superior ao estado já conhecido pelo observador. *Rebroadcasts* repetidos do mesmo seq\_counter **NÃO DEVEM** ser contabilizados, impedindo que terceiros maliciosos reenviem o mesmo evento válido 11 vezes para forçar o bloqueio de um criador inocente.  
> * **Gatilho de penalização:** ao registrar a **11ª atualização válida distinta** dentro da janela deslizante de 6 horas, o observador **DEVE** ativar um **bloqueio operacional de 24 horas (86.400 segundos)** sobre aquele genesis\_id na época vigente.

### **6.2 Efeitos do Bloqueio Operacional de 24 Horas**

Durante o período de bloqueio ativo:

> * **Servidores Comunitários (Node.js \+ Helia):** congelam o último PageRootCID válido aceito antes do disparo, suspendem novos *pins* para o genesis\_id, recusam novas atualizações operacionais em cache HTTP e pausam o *reprovide* de versões posteriores da época bloqueada.  
> * **Clientes Leitores:** mantêm acessível e íntegra a última versão válida já comitada em cache, mas pausam downloads automáticos do Nível 2, *seeding* WebRTC de novas versões e *rebroadcast* operacional, apresentando aviso transparente de pausa temporária por excesso de frequência.

## **7\. Orçamento de AUTHORITY\_BYPASS e Mitigação de *Ghost CIDs***

### **7.1 AUTHORITY\_BYPASS com Orçamento Anti-Loop (2 Rotações em 7 Dias)**

Se um invasor com a op\_key roubada disparar intencionalmente 11 atualizações em 6 horas para acionar o bloqueio de 24 horas e tentar impedir a resposta do criador, o dono legítimo precisa conseguir recuperar sua página imediatamente usando suas chaves mestras frias. Por outro lado, um bypass ilimitado permitiria que um **autor malicioso** (detentor das próprias chaves mestras) zerasse o bloqueio de 24 horas em *loop* rotacionando épocas indefinidamente para drenar servidores comunitários.

Para conciliar ambas as defesas, a arquitetura impõe o **Orçamento de Governança por genesis\_id**:

> * **Privilégio de resgate (1ª e 2ª rotações em 7 dias):** todo documento notfeed-auth/2 válido co-assinado 2-de-2 (inaugurando nova epoch ou emitindo *tombstone*) **DEVE** furar imediatamente tanto a pausa de 10 minutos do disjuntor quanto o bloqueio operacional de 24 horas, encerrando o bloqueio e zerando a janela deslizante de 6 horas na nova época — até o limite de **2 rotações de época dentro de uma janela deslizante de 7 dias**.  
> * **Contenção de loop de abuso (3ª rotação em diante na mesma semana):** a partir da **3ª rotação de época em menos de 7 dias** para o mesmo genesis\_id, a transição criptográfica de autoridade continua válida para fins de revogação de segurança, mas o evento **perde o privilégio de limpar bloqueios ativos** e aciona restrição de governança nos servidores comunitários e na redistribuição P2P, neutralizando o dreno de banda e disco.

### **7.2 Proteção contra *Ghost CIDs* (Amplificação de *Timeouts*)**

Uma chave operacional comprometida (ou autor malicioso) pode emitir ponteiros criptograficamente válidos referenciando CIDs cujos blocos não foram publicados em lugar algum (*Ghost CIDs*), induzindo clientes e servidores comunitários a percorrer repetidamente toda a cascata de transporte (WebRTC → Servidores → Blossom → HTTP → infra\_hints) até o esgotamento de *timeouts* sem jamais avançar seq\_counter.

Para neutralizar esse vetor:

> * **Cache negativo temporário com *backoff* exponencial:** todo PageRootCID que falhar na resolução ao final da cascata de dados **DEVE** ser inserido em cache negativo temporário, sujeitando novas tentativas de busca ao mesmo CID a *backoff* exponencial crescente.  
> * **Cota de falhas de resolução por genesis\_id:** falhas repetidas envolvendo CIDs distintos associados ao mesmo genesis\_id **DEVEM** contabilizar contra um limite local de taxa de resolução, suspendendo buscas automáticas por novos ponteiros daquela página durante um período de arrefecimento sem jamais comprometer a disponibilidade da última versão válida já comitada em cache.

## **8\. Tabela Consolidada de Constantes Normativas (Camada 3\)**

| Constante Normativa | Valor Consolidado (v1.1.1) | Escopo de Aplicação |
| :---- | :---- | :---- |
| ALLOWED\_MULTIHASHES | sha2-256 (padrão), sha3-512 (opcional) | Allowlist fechada de CIDv1 homogêneo por árvore de versão. |
| TICK\_SECONDS | 600 segundos (10 minutos) | Trava de publicação, cadência de redistribuição em clientes e passo dos tetos de salto (\~81.660 anos). |
| FAST\_LANE\_CIRCUIT\_THRESHOLD | 2 versões distintas em menos de 600 s | Gatilho do Disjuntor da Rede Rápida → pausa *push* de 10 min \+ consulta IPNS. |
| COALESCING\_WINDOW | 2 a 3 segundos | Microjanela de agrupamento multi-canal na entrada do Motor Zero-Trust. |
| BASE\_FLOOR | 10 versões | Folga mínima nos tetos relativo e absoluto (absorve jitter e carga inicial). |
| CLOCK\_SKEW\_TOLERANCE | 7 dias (1.008 ticks de 10 min) | Margem de desvio de relógio acima do teto absoluto estrito antes de REJECT duro (desvio para quarentena de relógio). |
| SPAM\_WINDOW\_SECONDS | 21.600 segundos (6 horas) | Janela deslizante medida no relógio monotônico local dos observadores. |
| SPAM\_MAX\_UPDATES | 10 versões válidas inéditas | Limiar máximo na janela de 6 horas antes do bloqueio operacional. |
| COOLDOWN\_SECONDS | 86.400 segundos (24 horas) | Duração do congelamento operacional disparado pela 11ª atualização em 6 horas. |
| EPOCH\_BYPASS\_BUDGET | 2 rotações por janela de 7 dias | Máximo de eventos notfeed-auth/2 por genesis\_id com privilégio de limpar bloqueios ativos. |

## **9\. Checklist de Conformidade da Parte 5 (NOTFEED-RFC-002 — Parte B)**

> 1. O Motor Zero-Trust aceita exclusivamente sha2-256 (padrão) e sha3-512 (opcional), impõe homogeneidade de algoritmo em toda a árvore sob PageRootCID e preserva o genesis\_id inalterado em trocas de algoritmo entre versões.  
> 2. O inteiro simples seq\_counter (1, 2, 3...) é idêntico no manifest.json, no Nostr, no IPNS e no .car; a eleição da versão vencedora utiliza estritamente a tupla lexicográfica (epoch, seq\_counter, PageRootCID) sem depender de created\_at ou de datas de validade.  
> 3. O aplicativo publicador oferece rascunho local ilimitado e impõe trava explícita de 10 minutos entre publicações; clientes emissores obedecem igualmente ao limite de 1 redistribuição a cada 10 minutos por genesis\_id.  
> 4. Ao receber 2 versões válidas distintas do mesmo genesis\_id em menos de 10 minutos pela Rede Rápida, o cliente fecha a recepção *push* dessa pista por 10 minutos e consulta diretamente o IPNS, mantendo proteção estrita anti-rollback caso o IPNS ainda esteja em propagação.  
> 5. A consolidação em lote (*coalescing*) de 2 a 3 segundos e a isenção na carga inicial impedem que relays hostis forjem bloqueios anti-spam via *Batch Replay*.  
> 6. Os tetos baseados em ticks de 10 minutos aplicam rejeição dura acima da folga de 7 dias de *clock skew* no teto absoluto (epoch\_started\_at) e quarentena visual com confirmação manual no teto relativo (last\_received\_local), protegendo contra recuos de relógio local.  
> 7. A macro-proteção anti-spam conta apenas versões válidas inéditas no relógio monotônico local (10 em 6 horas → bloqueio operacional de 24 horas), enquanto o AUTHORITY\_BYPASS de notfeed-auth/2 fura pausas e bloqueios até o orçamento de 2 rotações em 7 dias.  
> 8. Ponteiros para *Ghost CIDs* sofrem cache negativo temporário com *backoff* exponencial e cota de falhas de resolução por genesis\_id, sem afetar o cache válido já comitado.

Com a agilidade de CID, a ordenação simplificada, o Disjuntor de 10 minutos e todas as defesas de cadência e anti-spam formalizadas nesta Parte 5, a **Parte 6** (**NOTFEED-RFC-002 — Parte C**) encerra a Camada 3 especificando o **pipeline normativo de 10 passos do Motor Zero-Trust em quarentena**, a separação de falhas entre Nível 1 e Nível 2, os limites anti-DAG-Bomb, o *peer scoring*, a coleta de lixo por *refcount* imune a prev\_cid malicioso e os mecanismos de soberania local (purge e *denylist*).

---

# **Parte 6 de 11 — NOTFEED-RFC-002 (Parte C): Motor Zero-Trust, Pipeline em Quarentena, GC por *Refcount* e Soberania Local**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 06-rfc-002-c-motor-zero-trust-gc-e-soberania.md  
> * **Identificador Normativo:** NOTFEED-RFC-002 (Parte C)  
> * **Camada Coberta:** Camada 3 (L3) — Núcleo Protocolar (*Cintura Estreita*)  
> * **Status:** Normativo  
> * **Escopo:** Arquitetura da área de quarentena, pipeline normativo completo de 10 passos do Motor Zero-Trust, separação de falhas entre Nível 1 e Nível 2, limites estruturais anti-DAG-Bomb, sistema local de *peer scoring*, coleta de lixo por *refcount* indexada em genesis\_id (imune a envenenamento via prev\_cid) e mecanismos de soberania local (consentimento granular, comando purge e *denylist*).

## **1\. Escopo e Papel do Motor Zero-Trust na Cintura Estreita**

Esta terceira e última parte da **NOTFEED-RFC-002** encerra a especificação da **Camada 3 (L3)**. Ela integra os blocos de identidade (Parte 4\) e de cadência, ordenação e anti-spam (Parte 5\) em um componente de verificação unificado — o **Motor Zero-Trust** — responsável por governar todas as transições de estado entre as camadas inferiores não confiáveis (L1 e L2) e as camadas superiores de semântica e apresentação (L4 e L5).

> * **Ponto único de passagem obrigatória:** nenhum ponteiro de controle, certificado de autoridade, bloco de dados ou pacote .car **DEVE** alcançar o armazenamento definitivo, o índice de *seeding* ou o renderizador de páginas sem antes ser aprovado pelo Motor Zero-Trust.  
> * **Isolamento de falhas e limpeza determinística:** toda avaliação ocorre em memória ou armazenamento efêmero isolado (**área de quarentena**). Rejeições, interrupções de rede ou *timeouts* **DEVEM** descartar integralmente os artefatos temporários sem contaminar versões válidas já persistidas.

## **2\. Área de Quarentena e Desfechos Normativos**

A área de quarentena atua como antecâmara estritamente segregada do armazenamento definitivo de blocos e do estado de banco de dados das páginas comitadas. Blocos mantidos em quarentena **NÃO DEVEM** ser anunciados, servidos via BitSwap/WebRTC, retransmitidos por HTTP ou expostos às Camadas 4 e 5\.

Toda execução do pipeline do Motor Zero-Trust encerra-se em exatamente um de quatro desfechos normativos:

| Desfecho | Condição de Disparo | Efeito no Armazenamento e na Interface |
| :---- | :---- | :---- |
| **COMMIT** | Candidato aprovado integralmente em criptografia, governança, cadência, anti-DAG-Bomb e integridade do Nível 1 (e Nível 2 quando baixado). | Promove blocos da quarentena ao armazenamento definitivo sob genesis\_id, atualiza *refcounts* no GC e disponibiliza às Camadas 4 e 5\. |
| **QUARANTINE\_VISUAL** | Candidato criptograficamente válido, mas retido por anomalia que exige discernimento humano: salto acima do teto relativo dinâmico, desvio dentro da folga de 7 dias de *clock skew* ou tentativa unilateral 1-de-2 em governança. | Mantém a última versão válida intacta e exibe alerta transparente ao usuário (com opção de confirmação manual para saltos/relógio, ou congelamento preventivo em divergência 1-de-2). |
| **DEGRADE\_TO\_TIER1** | Nível 1 e PageRootCID 100% válidos criptograficamente, porém a subárvore opcional de Nível 2 (theme/) viola sanitização, mídia (ex.: presença de SVG) ou orçamento visual. | Promove e exibe integralmente o Nível 1 com o estilo padrão seguro do aplicativo, descarta todos os blocos de theme/ da quarentena e exibe aviso discreto de proteção visual. |
| **REJECT** | Qualquer falha de assinatura, quórum, allowlist de CID, homogeneidade de hash, teto absoluto além da folga de 7 dias, anti-DAG-Bomb, atestado cruzado ou integridade do Nível 1\. | Descarta imediatamente a quarentena, preserva o último estado válido em cache e aplica penalidade de *peer scoring* à fonte infratora. |

## **3\. Pipeline Normativo de 10 Passos do Motor Zero-Trust**

Todo candidato oriundo da Rede Rápida (Nostr ou WebRTC *ctrl-sync*), da Rede Lenta Determinística (IPNS sobre Amino DHT ou LAN/mDNS), de servidores comunitários ou do Bloco 0 de um pacote .car Perfil B **DEVE** percorrer rigorosamente a seguinte sequência de avaliação:

> 1. **Coleta e Consolidação em Lote (*Coalescing*):** agrupa candidatos recebidos simultaneamente dos canais da Camada 2 durante a microjanela de coleta (**2 a 3 segundos**) e seleciona exclusivamente a maior tupla pela ordem lexicográfica (epoch, seq\_counter, PageRootCID). Versões intermediárias do lote são descartadas antes de qualquer download e a carga inicial de uma página (seq\_counter local igual a zero) comita apenas a ponta consolidada.  
> 2. **Validação de Governança (notfeed-auth/2):** se o lote contiver documento notfeed-auth/2, o Motor verifica a co-assinatura offline 2-de-2 (master\_nostr \+ master\_ipns) e percorre integralmente a migration\_chain desde o último par mestre confiável (ou desde o gênese no primeiro contato).  
   * Tentativa unilateral com apenas uma assinatura válida **DEVE** ser rejeitada e transitar para congelamento com alerta crítico de divergência de raízes (*fail-closed*).  
   * Se status \= revoked (*tombstone*), encerra definitivamente a página de forma irreversível.  
   * Em rotação válida para epoch superior, aplica a transição e — somente dentro do orçamento de **2 rotações por janela de 7 dias** por genesis\_id — fura imediatamente eventual pausa de 10 minutos do disjuntor, encerra bloqueio operacional ativo de 24 horas e zera a janela anti-spam na nova época.  
> 3. **Verificação de *Denylist* Local e Bloqueio Operacional (24h):** consulta o estado persistido sob o genesis\_id.  
   * Se o genesis\_id constar na *denylist* local (criada pelo comando purge), o candidato **DEVE** ser descartado silenciosamente sem tráfego adicional.  
   * Se o genesis\_id estiver sob bloqueio operacional ativo de 24 horas na época vigente, atualizações operacionais **DEVEM** ser descartadas, preservando legível a última versão válida em cache.  
> 4. **Disjuntor da Rede Rápida (10 minutos) e Reconciliação Determinística (IPNS):**  
   * Se o candidato operacional chegar pela **Rede Rápida (Nostr ou WebRTC *ctrl-sync*)** enquanto o disjuntor de 10 minutos estiver fechado para aquele genesis\_id, o candidato **DEVE** ser descartado sem consumo de banda.  
   * Se o candidato representar a **2ª versão válida distinta em menos de 10 minutos** recebida pela Rede Rápida para o mesmo genesis\_id, o Motor **DEVE** fechar a recepção *push* da Rede Rápida por 10 minutos e comandar uma **consulta direta ao IPNS (Rede Lenta Determinística)**.  
   * O resultado retornado pelo IPNS submete-se estritamente à monotonicidade (epoch, seq\_counter, PageRootCID): versões superiores promovem salto direto à ponta canônica; versões inferiores (decorrentes de atraso natural de propagação da rede lenta) **NÃO DEVEM** causar *rollback*, mantendo a versão local já validada e agendando nova conferência determinística ao fim dos 10 minutos.  
> 5. **Assinatura Operacional, Allowlist de CID e Deduplicação:** valida a assinatura da op\_key autorizada na epoch ativa, confirma que o PageRootCID é um CIDv1 pertencente à allowlist fechada (sha2-256 padrão ou sha3-512 opcional) e descarta imediatamente candidatos cuja tupla (epoch, seq\_counter, PageRootCID) seja menor ou igual ao estado já comitado (sem contabilizar na janela anti-spam de 6 horas).  
> 6. **Teto Absoluto da Época (com Folga de *Clock Skew*):** compara seq\_counter com o envelope físico ancorado em epoch\_started\_at em ticks de 10 minutos (BASE\_FLOOR \= 10 mais ticks decorridos desde epoch\_started\_at).  
   * Valores acima da margem de tolerância de **7 dias (1.008 ticks)** sofrem **REJECT** imediato.  
   * Valores acima do orçamento estrito, porém dentro da folga de 7 dias, transitam para **QUARANTINE\_VISUAL** com alerta explícito de possível relógio local desregulado.  
> 7. **Janela Anti-Spam (Macro-Proteção: 10 em 6h → 24h):** registra o candidato consolidado inédito na janela deslizante de **6 horas** medida pelo relógio monotônico local do observador. Caso o lote eleve a contagem para a **11ª versão distinta** dentro de 6 horas, ativa o **bloqueio operacional de 24 horas** sobre o genesis\_id, congela *pinning*, *seeding* e *rebroadcast* e interrompe o processamento.  
> 8. **Teto Relativo Dinâmico:** em leituras recorrentes na mesma época (seq\_counter local maior que zero), calcula o salto delta em relação ao último estado comitado e compara-o com BASE\_FLOOR (10) acrescido dos ticks de 10 minutos decorridos desde last\_received\_local. Saltos excedentes transitam para **QUARANTINE\_VISUAL** aguardando confirmação manual do usuário (protegendo contra saltos silenciosos sem travar sincronização após importação de .car antigo via Bluetooth).  
> 9. **Quarentena de Nível 1 e Auditoria de Árvore:** solicita os blocos do Nível 1 na Camada 1 seguindo a cascata de leitura (mantendo cache negativo com *backoff* exponencial para *Ghost CIDs* e reservando infra\_hints estritamente ao último fallback). Com os bytes em quarentena, o Motor **DEVE** verificar integralmente:  
   * Recálculo de hash de cada bloco e correspondência exata com PageRootCID;  
   * Homogeneidade estrita de algoritmo em toda a árvore (proibida mistura de sha2-256 e sha3-512 na mesma versão);  
   * Conformidade com todos os limites estruturais anti-DAG-Bomb e orçamento rígido de Nível 1 (**256 KiB**);  
   * Igualdade exata entre manifest.seq\_counter e o seq\_counter do ponteiro de controle;  
   * Validade do atestado cruzado vinculando o manifesto ao genesis\_id e à epoch vigente;  
   * Validação sintática e estrutural de manifest.json e content.json conforme a Parte 7\.  
> 10. **Commit Atômico, Redistribuição Disciplinada e Liberação do Nível 2:** registra primeiro os novos vínculos de *refcount* no GC e somente depois decrementa os da versão anterior, atualiza atomicamente o ponteiro comitado sob o genesis\_id (gravando last\_received\_local), impõe a cadência máxima de **1 redistribuição a cada 10 minutos por genesis\_id** aos canais emissores consentidos e libera a busca sob demanda da subárvore opcional Nível 2 (theme/), que também passa por quarentena, auditoria de hash homogêneo, anti-DAG-Bomb e sanitização da Parte 8 (disparando DEGRADE\_TO\_TIER1 em caso de violação exclusivamente visual).

## **4\. Separação Estrita de Falhas: Criptografia vs. Apresentação**

Tratar erros de apresentação visual com a mesma severidade de adulteração criptográfica criaria um vetor de negação de serviço autoinfligida e prejudicaria a resiliência de leitura. O Motor Zero-Trust separa rigorosamente as duas classes de falha:

| Classe de Falha | Exemplos Normativos | Desfecho Obrigatório | Penalidade de *Peer Scoring* |
| :---- | :---- | :---- | :---- |
| **Falha Criptográfica, de Transporte ou de Nível 1** | Assinatura inválida, hash divergente do CID, mistura sha2-256/sha3-512, estouro anti-DAG-Bomb, pacote .car acima de 5 MiB, blocos órfãos, divergência de manifest.seq\_counter, falha de atestado cruzado ou content.json malformado. | **REJECT** integral (descarta toda a quarentena e mantém versão anterior). | **Sim — penalidade severa** contra o par ou servidor remetente. |
| **Falha Exclusiva de Sanitização do Nível 2** | Pacote autenticado com Nível 1 íntegro cujo theme/ contém marcação proibida, JavaScript, SVG, URL externa em CSS, imagem acima de 2048 px / 4 MP, excede 24 imagens ou ultrapassa o teto de 4,25 MiB do Nível 2\. | **DEGRADE\_TO\_TIER1** (comita e exibe Nível 1 com tema padrão seguro; descarta theme/). | **Não penaliza o transporte** (o bloco entregue era autêntico; a violação é de autoria da página). |

## **5\. Limites Estruturais Anti-DAG-Bomb**

Grafos Merkle-DAG maliciosos podem esgotar CPU e memória mesmo respeitando o limite total de bytes brutos — por exemplo, construindo árvores excessivamente profundas, cadeias degeneradas ou referências duplicadas que multiplicam exponencialmente o número de visitas (*DAG zip bombs*). Durante a travessia em quarentena (Passo 9 e carregamento do Nível 2), o Motor Zero-Trust **DEVE** interromper imediatamente a operação com **REJECT** ao violar qualquer um dos limites abaixo:

| Dimensão Estrutural | Recomendado (Aviso no Publicador) | Limite Rígido (Rejeição Imediata) | Vetor Mitigado |
| :---- | :---- | :---- | :---- |
| **Profundidade máxima da árvore** | até **4 níveis** | **8 níveis** | Estouro de pilha e recursão profunda maliciosa. |
| **Blocos únicos por versão** | até **64 blocos** | **256 blocos únicos** | Fragmentação extrema de disco e sobrecarga de metadados no GC. |
| **Visitas totais de travessia** | — | **512 visitas** | Amplificação exponencial por links duplicados apontando para o mesmo sub-bloco. |
| **Orçamento lógico acumulado** | até **608 KiB** | **4,5 MiB** (256 KiB Nível 1 \+ 4,25 MiB Nível 2\) | Exaustão de armazenamento e memória em quarentena. |
| **Snapshot de transporte (.car)** | até **640 KiB** | **5 MiB** | Fluxos infinitos ou arquivos inflados na Camada 1\. |
| **Blocos órfãos em .car** | 0 | **0 (Proibidos)** — exceto Bloco 0 no Perfil B | Contrabando de dados arbitrários não vinculados ao PageRootCID. |

## **6\. Sistema Local de *Peer Scoring***

Para isolar pares hostis, relays manipuladores e nós Sybil sem introduzir um sistema global de reputação (que seria vulnerável a conluio), cada cliente e servidor comunitário mantém um índice de ***peer scoring*** **estritamente local e privado**.

### **6.1 Classificação de Eventos e Respostas**

> * **Infrações críticas (banimento imediato e desconexão):** entrega de bloco cujo hash recalculado diverge do CID solicitado, mistura proibida de algoritmos na árvore, tentativa de DAG-Bomb, envio de .car acima de 5 MiB ou contrabando de blocos órfãos. A fonte sofre penalidade máxima e desconexão imediata.  
> * **Divergência de frescor (mitigação anti-*Eclipse*):** quando nós da DHT ou relays Nostr devolvem reiteradamente ausência (404) ou versões antigas contraditas por um candidato criptograficamente válido e superior obtido via outro canal (IPNS, diretório HTTP ou WebRTC *ctrl-sync*), o Motor aplica rebaixamento progressivo de confiança àqueles intermediários, priorizando rotas alternativas em consultas futuras.  
> * **Ruído operacional e *Ghost CIDs*:** entrega recorrente de rajadas que disparam o disjuntor de 10 minutos ou de ponteiros que resultam em *Ghost CIDs* inexistentes reduz a prioridade de consulta e impõe *backoff* sobre a fonte.  
> * **Recuperação gradual (decaimento temporal):** penalidades leves decorrentes de falhas transitórias de rede, latência elevada ou dessincronia eventual **DEVERIAM** decair gradualmente ao longo do tempo para evitar o isolamento permanente de nós comunitários honestos que sofreram instabilidade momentânea.

## **7\. Armazenamento Definitivo e Coleta de Lixo (GC) por *Refcount***

A gestão de armazenamento na Camada 3 equilibra três exigências: preservar o reaproveitamento estrutural entre versões (em especial quando theme/ permanece inalterado), sobreviver a migrações de chaves mestras e impedir ataques de exaustão de disco.

### **7.1 Indexação Perpétua por genesis\_id**

> * Todo vínculo de armazenamento, contagem de referências (*refcount*), registro de última versão (epoch, seq\_counter, PageRootCID), âncora last\_received\_local, estado da janela anti-spam e orçamento de rotações **DEVE** ser indexado exclusivamente pelo **genesis\_id** imutável (Parte 4).  
> * Como o genesis\_id nunca muda, migrações planejadas de master\_nostr ou master\_ipns e alternâncias entre sha2-256 e sha3-512 não geram blocos órfãos nem apagam o histórico de segurança local.

### **7.2 Protocolo Atômico *Add-Before-Drop* e Compartilhamento Estrutural**

Ao comitar uma nova versão V\_nova substituindo V\_antiga para um genesis\_id, o Garbage Collector **DEVE** executar a atualização em duas fases estritamente ordenadas dentro de uma transação atômica:

> 1. **Fase de acréscimo (*Add*):** registra todos os CIDs pertencentes a V\_nova (Nível 1 e, quando baixados, blocos válidos do Nível 2\) e incrementa o *refcount* de cada bloco vinculado àquele genesis\_id.  
> 2. **Fase de liberação (*Drop*):** somente após o registro integral de V\_nova, decrementa o *refcount* dos blocos vinculados exclusivamente a V\_antiga. Blocos compartilhados entre V\_antiga e V\_nova (por exemplo, toda a subárvore theme/ quando apenas content.json mudou) mantêm *refcount* maior que zero e permanecem intactos no disco sem cópia nem re-download. Blocos cujo *refcount* atinja zero tornam-se elegíveis para remoção imediata.

Em uma transição de algoritmo de árvore (sha2-256 → sha3-512), nenhum bloco antigo coincide com os novos CIDs; a fase de liberação reduz a zero o *refcount* de toda a árvore anterior, recolhendo o espaço de forma limpa e automática.

### **7.3 Imunidade a Envenenamento via prev\_cid**

O campo prev\_cid presente no manifest.json serve exclusivamente como metadado informativo para detecção de *forks* offline no editor do autor.

> * **Regra normativa anti-envenenamento:** o Garbage Collector **NÃO DEVE** percorrer, baixar nem reter *refcount* de blocos referenciados pela cadeia histórica prev\_cid. Sem essa proibição, um atacante em posse de uma op\_key roubada (ou um autor malicioso) poderia fabricar longas cadeias de prev\_cid apontando para blocos arbitrários a fim de impedir a coleta de lixo e esgotar o disco dos leitores e servidores comunitários.  
> * Apenas a versão ativa comitada de cada genesis\_id mantém *refcount* normativo no GC. Eventual arquivamento histórico opt-in configurado explicitamente pelo usuário **DEVE** operar sob cota de disco dedicada e independente, nunca controlada por declarações não confiáveis de prev\_cid.

## **8\. Soberania Local do Usuário: Consentimento, purge e *Denylist***

Nenhum participante da rede pode ser compelido a armazenar ou redistribuir conteúdo contra sua vontade. A Camada 3 assegura controle absoluto ao proprietário do dispositivo por meio de três garantias obrigatórias:

### **8.1 Níveis Granulares de Consentimento**

Todo cliente **DEVE** distinguir claramente três níveis de envolvimento com uma página, respeitando o princípio de mínimo privilégio por padrão:

| Nível de Consentimento | Retenção Local | Atuação na Rede (L1 / L2) |
| :---- | :---- | :---- |
| **1\. Visita Efêmera** *(padrão ao abrir link)* | Cache temporário sujeito a limpeza automática (política LRU sob cota local). | **Somente leitura.** Nenhum *seeding*, *rebroadcast* ou *reprovide* automático. |
| **2\. Página Seguida / Fixada** | Retenção persistente da última versão válida sob genesis\_id no GC. | Sincronização de atualizações pela Camada 2; *seeding* permanece desativado salvo opt-in. |
| **3\. Distribuição Comunitária (*Opt-in*)** | Retenção persistente \+ disponibilidade para servir blocos validados. | *Seeding* P2P, cura cruzada e *reprovide* colaborativo sob **cadência de 10 minutos** (em Mobile, estritamente condicionado a Wi-Fi e energia). |

### **8.2 Comando purge e *Denylist* Local Irrestrita**

Todo cliente e servidor comunitário **DEVE** disponibilizar ao operador um comando **purge** por genesis\_id com efeito imediato:

> 1. **Remoção imediata de dados:** revoga o vínculo do genesis\_id no GC, decrementa todos os seus *refcounts* e elimina fisicamente do armazenamento local todos os blocos que atingirem *refcount* igual a zero, além de apagar metadados de cache, envelopes e registros temporários em quarentena.  
> 2. **Encerramento instantâneo de rede:** interrompe de imediato qualquer *seeding* P2P, atendimento HTTP, *reprovide* colaborativo na Amino DHT ou escuta de controle associada àquela página.  
> 3. **Bloqueio perpétuo via *Denylist* Local:** ao ser acionado em modo defensivo, registra o **genesis\_id** na *denylist* local consultada no Passo 3 do Motor Zero-Trust. Como a *denylist* é ancorada no genesis\_id imutável, o bloqueio permanece eficaz mesmo que a página rotacione chaves operacionais (epoch \+ 1), migre suas chaves mestras (migration\_chain), troque de algoritmo de CID ou tente reentrar via pacote .car offline.

## **9\. Checklist de Conformidade da Parte 6 (NOTFEED-RFC-002 — Parte C)**

> 1. Todos os artefatos vindos de L1 e L2 passam obrigatoriamente pela área de quarentena isolada antes de qualquer persistência, *seeding* ou exibição; quarentenas falhas ou abortadas são limpas sem resíduos.  
> 2. O Motor Zero-Trust executa rigorosamente o pipeline normativo de 10 passos em ordem, culminando exclusivamente em COMMIT, QUARANTINE\_VISUAL, DEGRADE\_TO\_TIER1 ou REJECT.  
> 3. Violações criptográficas, de integridade ou do Nível 1 disparam REJECT integral e penalidade severa de *peer scoring*, enquanto violações restritas à sanitização do Nível 2 disparam DEGRADE\_TO\_TIER1 preservando o conteúdo com aviso discreto.  
> 4. A travessia de grafos em quarentena impõe os tetos rígidos anti-DAG-Bomb (**8 níveis**, **256 blocos únicos**, **512 visitas**, **4,5 MiB** lógicos, **5 MiB** .car e zero blocos órfãos fora do Bloco 0 no Perfil B).  
> 5. O *peer scoring* opera de forma estritamente local e privada, punindo corrupção criptográfica, tentativas de DAG-Bomb, *Ghost CIDs* e divergência de frescor (anti-*Eclipse*), com decaimento gradual para falhas leves.  
> 6. O Garbage Collector indexa todas as referências por genesis\_id imutável, executa commits na ordem atômica *Add-Before-Drop* (preservando compartilhamento estrutural e limpando árvores antigas em trocas de hash) e ignora prev\_cid na retenção de blocos (neutralizando envenenamento de disco).  
> 7. O aplicativo impõe consentimento granular (visita efêmera sem *seeding* por padrão) e oferece o comando purge combinado a *denylist* local indexada em genesis\_id.

Com o encerramento desta Parte 6, toda a **Camada 3 (Cintura Estreita — NOTFEED-RFC-002)** está especificada. O próximo documento inicia a **Camada 4 (L4 — NOTFEED-RFC-003 Parte A)**: a estrutura de página em dois níveis sob um único PageRootCID, o contrato canônico de manifest.json e content.json, a longevidade de page\_ref, a degradação graciosa nativa e a política de privacidade passiva (*No Auto-Fetch*).

---

# **Parte 7 de 11 — NOTFEED-RFC-003 (Parte A): Páginas em 2 Níveis e Contrato Semântico — Nível 1 (L4)**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 07-rfc-003-a-paginas-2-niveis-e-nivel-1.md  
> * **Identificador Normativo:** NOTFEED-RFC-003 (Parte A)  
> * **Camada Coberta:** Camada 4 (L4) — Contrato Semântico (Nível 1 Obrigatório)  
> * **Status:** Normativo  
> * **Escopo:** Estrutura UnixFS em dois níveis sob um único PageRootCID, compartilhamento estrutural de blocos entre versões, especificação normativa de manifest.json e content.json (notfeed-content/1), longevidade de page\_ref ancorada em master\_ipns, extensibilidade controlada via extensions, degradação graciosa nativa e política de privacidade passiva (*No Auto-Fetch*).

## **1\. Escopo e Contrato de Fronteira da Camada 4**

A **Camada 4 (L4)** define o **contrato semântico mínimo, obrigatório e autossuficiente** de uma página notfeed. Tudo o que uma página *é* e *declara* — sua identidade vinculada, sua versão, seus textos, seus links, seus feeds externos e suas referências para outras páginas — reside integralmente nesta camada.

> * **Independência da origem de transporte:** a Camada 4 **NÃO DEVE** depender de qual rede ou meio físico entregou os blocos (Nostr, IPNS na Amino DHT, WebRTC, HTTP estático ou .car via Bluetooth). Ela recebe exclusivamente artefatos do Nível 1 já validados em quarentena e comitados pela Camada 3 (Motor Zero-Trust).  
> * **Fonte única de verdade para a Camada 5:** o contrato semântico de L4 governa integralmente todos os dados e destinos acionáveis exibidos ao usuário. A Camada 5 (apresentação visual do Nível 2\) **NÃO DEVE** alterar, substituir, omitir nem injetar destinos fora do que foi declarado e autenticado na Camada 4\.  
> * **Evolução compatível:** o contrato evolui exclusivamente por versionamento explícito do esquema (notfeed-content/1) e pelo campo reservado extensions, garantindo que clientes mais antigos continuem lendo páginas futuras com segurança.

## **2\. Arquitetura da Página em 2 Níveis e Compartilhamento Estrutural**

Toda versão de uma página notfeed é representada como uma árvore de diretório UnixFS ancorada em um **único PageRootCID** (CIDv1 sob allowlist da Camada 3: sha2-256 padrão ou sha3-512 opcional, homogêneo em toda a árvore daquela versão). Essa árvore divide-se estritamente em dois níveis hierárquicos:

| Nível | Entradas sob PageRootCID | Obrigatoriedade | Papel Arquitetural |
| :---- | :---- | :---- | :---- |
| **Nível 1 — Núcleo Semântico (L4)** | manifest.json e content.json (diretamente na raiz) | **OBRIGATÓRIO** | Garante autenticidade cruzada, metadados de versão e 100% da semântica e dos links da página. |
| **Nível 2 — Apresentação Visual (L5)** | Diretório opcional theme/ (sub-CID próprio) | **OPCIONAL** | Fornece layout declarativo (index.html), folha de estilo opcional (style.css) e mídia estática (media/). |

### **2.1 Unicidade do Manifesto na Raiz**

> * O arquivo **manifest.json DEVE existir uma única vez por versão**, diretamente sob o PageRootCID.  
> * **É PROIBIDO** duplicar manifestos ou assinaturas operacionais dentro do subdiretório theme/. Como o sub-CID de theme/ fica criptograficamente selado dentro do bloco raiz PageRootCID, toda a subárvore visual herda integralmente a autenticidade do manifesto único da raiz sem redundância de metadados.

### **2.2 Compartilhamento Estrutural entre Versões**

A separação da apresentação em uma subárvore própria (theme/) explora diretamente o endereçamento por conteúdo e o Garbage Collector *Add-Before-Drop* da Camada 3 (Parte 6):

> 1. **Edição exclusiva de conteúdo:** quando o autor atualiza textos, links ou feeds no content.json e gera uma nova versão (seq\_counter \+ 1), apenas manifest.json, content.json e o bloco raiz PageRootCID mudam. O sub-CID de theme/ permanece **byte a byte idêntico**, resultando em **zero re-download** de layout e mídia para todos os leitores e servidores comunitários que já possuíam a versão anterior.  
> 2. **Edição pontual de apresentação ou mídia:** quando o autor substitui uma única imagem em theme/media/ ou ajusta style.css, todos os demais arquivos irmãos em theme/ mantêm seus CIDs inalterados e são reaproveitados diretamente do cache local ou da malha P2P via busca de blocos *raw* (Parte 2).  
> 3. **Ordem de transferência garantida:** conforme a Parte 2, tanto na serialização .car quanto na entrega HTTP prioritária (?tier=1), os blocos do Nível 1 precedem obrigatoriamente a subárvore theme/, permitindo validação e exibição imediata antes da chegada do Nível 2\.

## **3\. Especificação Normativa de manifest.json**

O arquivo manifest.json constitui o elo estrutural entre a **Camada 3** (governança, versão e descoberta) e a **Camada 4** (conteúdo). Qualquer violação sintática, semântica ou de coerência criptográfica em manifest.json dispara rejeição integral (**REJECT**) no Motor Zero-Trust.

### **3.1 Campos Normativos do Manifesto**

| Campo | Obrigatoriedade | Papel Arquitetural e Regra de Validação |
| :---- | :---- | :---- |
| **Versão do manifesto (v)** | **OBRIGATÓRIO** | Identifica a versão do esquema do manifesto (ex.: notfeed-manifest/1). Versões desconhecidas incompatíveis **DEVEM** ser rejeitadas. |
| **Identificador da página (d)** | **OBRIGATÓRIO** | Identificador estável da página no escopo do autor; participa da verificação de vínculo com o genesis\_id. |
| **Atestado cruzado de identidade (master\_nostr, master\_ipns, genesis\_id)** | **OBRIGATÓRIO** | Declara o genesis\_id imutável e o par de chaves mestras vigente na época de emissão, vinculando os blocos de dados à raiz de governança da Camada 3\. |
| **Época de emissão (epoch)** | **OBRIGATÓRIO** | Inteiro positivo que **DEVE** coincidir exatamente com a epoch do ponteiro de controle e do documento notfeed-auth/2 ativo. |
| **Contador de versão (seq\_counter)** | **OBRIGATÓRIO** | Inteiro positivo simples (1 a 4.294.967.295) que **DEVE** ser rigorosamente idêntico ao seq\_counter anunciado no evento Nostr, no registro IPNS e no envelope .car. |
| **Referência à versão anterior (prev\_cid)** | **OPCIONAL** *(ausente ou nulo em seq\_counter \= 1\)* | Aponta para o PageRootCID da geração anterior conhecida pelo dispositivo publicador. |
| **Dicas de infraestrutura (infra\_hints)** | **OPCIONAL** | Lista consultiva de relays Nostr e nós comunitários sugeridos pelo criador para fallback de conectividade. |

### **3.2 Regras Críticas de Integridade do Manifesto**

> 1. **Atestado cruzado contra enxertia de blocos:** o Motor Zero-Trust **DEVE** confirmar no Passo 9 do pipeline (Parte 6\) que genesis\_id, epoch, seq\_counter e as identidades declaradas no manifest.json correspondem exatamente ao ponteiro assinado recebido na Camada 2\. Essa checagem impede que um bloco autêntico produzido para outra página ou época seja reaproveitado fora de contexto.  
> 2. **Caráter puramente informativo de prev\_cid:** o campo prev\_cid serve exclusivamente para que aplicativos publicadores do próprio autor detectem *forks* decorrentes de edições concorrentes offline e ofereçam reconciliação na geração seq\_counter \+ 1\. Em conformidade com a Parte 6, leitores e servidores comunitários **NÃO DEVEM** baixar blocos históricos nem manter *refcount* no Garbage Collector com base em prev\_cid.  
> 3. **Restrições normativas de infra\_hints:** quando presente, o bloco infra\_hints **DEVE** obedecer simultaneamente às quatro travas de segurança da Camada 2 (Parte 3):  
   * Teto rígido de no máximo **3 relays Nostr** e **3 nós comunitários**;  
   * Rejeição obrigatória de endereços locais, *loopback*, privados ou faixas reservadas (anti-SSRF);  
   * Escopo estritamente isolado à sincronização daquela página (proibida promoção automática ao pool global do usuário);  
   * Uso **exclusivamente como fallback secundário**, acionado somente se a malha comunitária e os diretórios padrão falharem em entregar os dados (prevenindo rastreamento de IP na abertura normal).

## **4\. Contrato Semântico Canônico — content.json (notfeed-content/1)**

O arquivo content.json é a única representação oficial do conteúdo e das ações de uma página notfeed. Ele adota formato estruturado, declarativo, sem marcação executável e plenamente legível tanto em interfaces nativas mínimas quanto sob temas customizados do Nível 2\.

### **4.1 Metadados Semânticos da Página**

Na raiz de content.json, a página declara sua versão de contrato (notfeed-content/1) e seus metadados descritivos básicos:

> * **Título e resumo/biografia:** cadeias de texto puro (sem HTML, sem scripts e sem controle visual arbitrário) que identificam a página em listas, cartões de visualização e cabeçalhos nativos.  
> * **Idioma principal:** código padronizado de idioma (ex.: BCP 47\) para acessibilidade, leitura em voz alta e apresentação correta de texto.  
> * **Identificador de mídia representativa (opcional):** referência relativa a uma imagem estática AVIF ou WebP dentro de theme/media/ quando o Nível 2 estiver disponível, degradando silenciosamente caso apenas o Nível 1 seja exibido.

### **4.2 Blocos Estruturados e Identificadores de Vínculo**

O corpo semântico da página consiste em uma lista ordenada de no máximo **256 blocos estruturados**.

> * **Identificador estável por bloco (id):** cada bloco **DEVE** possuir um identificador único dentro do content.json. Esse identificador serve como chave de ancoragem para os *slots* declarativos data-nf-block da Camada 5 (Parte 8), garantindo que o aplicativo injete o conteúdo e o destino autênticos sem risco de falsificação visual (*spoofing*).  
> * **Rótulo e descrição em texto puro:** todos os campos textuais de um bloco são interpretados estritamente como texto literal, jamais como marcação HTML ou código executável.

### **4.3 Os Cinco Tipos Normativos de Bloco**

A versão notfeed-content/1 admite exclusivamente uma allowlist fechada de cinco tipos semânticos de bloco:

| Tipo de Bloco | Finalidade Semântica | Esquemas / Formatos Permitidos | Comportamento Esperado no Cliente |
| :---- | :---- | :---- | :---- |
| **text** | Texto declarativo estruturado (títulos, parágrafos, avisos, notas informativas). | Texto puro UTF-8 (sem HTML embutido). | Exibido diretamente pelo aplicativo ou injetado no *slot* correspondente em L5. |
| **feed** | Ponteiro para fonte externa de syndication ou publicações. | Exclusivamente **rss** e **atom** sobre URLs externas seguras (https). | Exibido como opção de inscrição; só realiza requisição externa após opt-in explícito do usuário. |
| **link** | Hiperlink para recurso externo na web aberta ou protocolos leves. | Exclusivamente **https** e **gemini**. | Exibe claramente o protocolo e o destino real ao usuário; só abre mediante clique explícito. |
| **identity** | Referência verificável a perfil público em rede descentralizada externa. | Exclusivamente **nostr** (identificadores públicos padronizados). | Apresenta a identidade para consulta ou seguimento voluntário pelo usuário. |
| **page\_ref** | Hiperlink nativo para outra página dentro da rede notfeed. | Referência estruturada contendo identidade raiz (master\_nostr, master\_ipns, d e genesis\_id opcional). | Navega internamente na arquitetura notfeed sem sair do ecossistema. |

### **4.4 Regra de Longevidade em page\_ref**

Para impedir que hiperlinks entre páginas notfeed quebrem toda vez que um autor rotaciona suas chaves operacionais após perda ou troca de dispositivo:

> * A dica IPNS declarada em um bloco **page\_ref DEVE apontar exclusivamente para master\_ipns** — **é PROIBIDO** referenciar chaves operacionais efêmeras (op\_ipns).  
> * Ao seguir um page\_ref, o cliente resolve o notfeed-auth/2 vigente por meio da Rede Rápida (master\_nostr) ou da Rede Lenta Determinística (master\_ipns), percorre eventual migration\_chain caso a página referenciada tenha migrado chaves mestras desde a criação do link e obtém automaticamente as chaves operacionais e a versão atuais da página de destino.

### **4.5 Extensibilidade Controlada (extensions)**

Para permitir a evolução natural do ecossistema — em especial a integração futura com a **Rede de Distribuição de Notificações e Posts** (que constitui uma segunda arquitetura separada, conforme a Parte 1\) —, o esquema notfeed-content/1 reserva um objeto opcional **extensions** com chaves qualificadas por espaço de nomes:

> * **Compatibilidade futura (*Forward Compatibility*):** clientes conformes à v1.1.1 **DEVEM** ignorar silenciosamente chaves não reconhecidas dentro de extensions sem falhar na validação do content.json, desde que o arquivo respeite integralmente os limites de tamanho e estrutura do Nível 1\.  
> * **Isolamento de segurança:** extensões futuras **NÃO DEVEM** sobrepor nem enfraquecer as proibições de execução dinâmica, o modelo *No Auto-Fetch* ou os limites de orçamento desta especificação.

## **5\. Política de Destinos Seguros e Privacidade Passiva (*No Auto-Fetch*)**

A Camada 5 bloqueia integralmente URLs externas em HTML e CSS para eliminar pixels de rastreamento e exfiltração de dados. Sem proteção equivalente na Camada 4, o próprio content.json poderia ser explorado para vazar o endereço IP do leitor ou induzir execuções perigosas.

### **5.1 Allowlist Estrita de Destinos**

Todo destino presente em blocos feed ou link **DEVE** ser validado sintaticamente na Camada 4 contra uma política fechada:

> * **Esquemas proibidos:** qualquer esquema executável, de dados embutidos, local ou privilegiado (incluindo javascript:, data:, vbscript:, file:, blob:, about: e esquemas proprietários de sistema) **DEVE** ser rejeitado.  
> * **Bloqueio de redes privadas (anti-SSRF e anti-varredura local):** URLs apontando para localhost, endereços de *loopback*, faixas privadas (RFC 1918 / IPv6 ULA), endereços *link-local* ou serviços de metadados de nuvem **DEVEM** ser proibidas em blocos externos.  
> * **Transparência de protocolo:** a interface do aplicativo **DEVE** exibir de forma inequívoca o protocolo e o domínio/identificador real do destino antes ou durante o acionamento pelo usuário, neutralizando ataques de *phishing* visual.

### **5.2 Regra Normativa de Privacidade Passiva (*No Auto-Fetch*)**

> * **Proibição absoluta de pré-busca automática:** o simples ato de abrir, sincronizar ou manter em cache uma página notfeed **NÃO DEVE** disparar requisições de rede automáticas para qualquer feed (rss, atom), hiperlink (https, gemini), perfil (nostr) ou página referenciada (page\_ref) listado no content.json.  
> * **Consentimento explícito na fronteira L4 → L5:** conexões para recursos declarados no content.json **DEVEM** ocorrer exclusivamente após ação deliberada do usuário (clique explícito em um link, navegação para um page\_ref ou inscrição consciente em um feed ou identidade).  
> * **Ausência de vazamento colateral:** essa regra garante que um autor malicioso não consiga descobrir o endereço IP real do leitor nem utilizar leitores como vetor de requisições direcionadas a servidores terceiros simplesmente fazendo alguém abrir sua página.

## **6\. Degradação Graciosa Nativa e Orçamento do Nível 1**

O Nível 1 foi desenhado para funcionar como uma página completa de primeira classe — e não como uma tela de erro — sob qualquer restrição de conectividade ou incidente de segurança visual.

### **6.1 Condições de Ativação da Degradação Graciosa**

Um cliente **DEVE** renderizar integralmente a página a partir do Nível 1 utilizando o estilo nativo seguro do aplicativo sempre que ocorrer qualquer uma das situações abaixo:

> 1. **Ausência deliberada de Nível 2:** a página foi publicada apenas com Nível 1 (sem diretório theme/).  
> 2. **Restrição de rede ou modo econômico:** o usuário ativou economia de dados (comum em redes móveis sob CGNAT) ou o cliente solicitou exclusivamente o Nível 1 prioritário (?tier=1) sob alta latência ou gargalo.  
> 3. **Carregamento progressivo:** durante o streaming de um .car ou download paralelo, o Nível 1 é exibido instantaneamente enquanto o Nível 2 ainda é transferido e verificado em quarentena.  
> 4. **Violação visual no Nível 2 (DEGRADE\_TO\_TIER1):** o Motor Zero-Trust aprovou criptograficamente o Nível 1, mas descartou theme/ por infração às regras de sanitização, mídia ou orçamento da Parte 8 (exibindo aviso discreto ao usuário).

### **6.2 Orçamento Normativo do Nível 1**

| Métrica do Nível 1 | Recomendado (Aviso no Publicador) | Limite Rígido (Rejeição REJECT) | Justificativa Arquitetural |
| :---- | :---- | :---- | :---- |
| **Tamanho combinado (manifest.json \+ content.json)** | até **32 KiB** | **256 KiB** | Garante abertura quase instantânea mesmo em redes móveis degradadas, Circuit Relay limitado ou links via Bluetooth. |
| **Quantidade de blocos em content.json** | — | **256 blocos** | Contém complexidade de validação, memória de renderização e superfície de abuso de *slots*. |
| **Entradas em infra\_hints** | — | até **3 relays** e **3 nós Helia** | Previne amplificação de conexões, abuso de descoberta e varredura de rede. |

## **7\. Checklist de Conformidade da Parte 7 (NOTFEED-RFC-003 — Parte A)**

> 1. Cada versão de página ancora-se em um único PageRootCID homogêneo (sha2-256 ou sha3-512), estruturado em Nível 1 obrigatório (manifest.json \+ content.json) na raiz e Nível 2 opcional (theme/) sob sub-CID próprio.  
> 2. manifest.json existe uma única vez na raiz por versão (nunca duplicado em theme/), preserva o compartilhamento estrutural do sub-CID visual e impõe atestado cruzado exato de genesis\_id, epoch e seq\_counter.  
> 3. prev\_cid no manifesto tem caráter estritamente informativo para detecção de *forks* offline no editor, sendo ignorado pelo Garbage Collector.  
> 4. infra\_hints no manifesto respeita o limite máximo de 3 relays e 3 nós comunitários, rejeita endereços privados/locais, mantém escopo isolado à página e atua exclusivamente como fallback secundário passivo.  
> 5. content.json (notfeed-content/1) atua como fonte única de verdade semântica, limita-se a 256 blocos com identificadores únicos, aceita exclusivamente os cinco tipos normativos (text, feed, link, identity, page\_ref) e reserva extensions com descarte seguro de chaves desconhecidas.  
> 6. Todo bloco page\_ref fixa sua dica IPNS exclusivamente em master\_ipns (jamais em op\_ipns efêmero), preservando a validade de links entre páginas após rotações operacionais.  
> 7. A validação de destinos aplica allowlist fechada de esquemas (https, gemini, rss, atom, nostr), bloqueia redes privadas e cumpre estritamente a regra *No Auto-Fetch* (zero requisições automáticas ao abrir a página).  
> 8. O Nível 1 respeita o orçamento recomendado de **32 KiB** e o limite rígido de **256 KiB**, garantindo degradação graciosa completa com estilo nativo seguro sob qualquer restrição de rede ou falha de sanitização do Nível 2\.

Com o contrato semântico e o Nível 1 encerrados nesta Parte 7, a **Parte 8** (**NOTFEED-RFC-003 — Parte B**) especifica a **Camada 5 (L5)**: a arquitetura segura do Nível 2 (theme/), os *slots* anti-spoofing (data-nf-block), as allowlists fechadas de HTML5 e CSS, a proibição absoluta de JavaScript e SVG, a allowlist exclusiva de imagens AVIF/WebP estáticas, o isolamento de renderização sem IPC e o orçamento completo da página.

---

# **Parte 8 de 11 — NOTFEED-RFC-003 (Parte B): Apresentação Segura — Nível 2, Mídia, Isolamento e Orçamento (L5)**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 08-rfc-003-b-apresentacao-segura-nivel-2.md  
> * **Identificador Normativo:** NOTFEED-RFC-003 (Parte B)  
> * **Camada Coberta:** Camada 5 (L5) — Apresentação e Consumo (Nível 2 Opcional)  
> * **Status:** Normativo  
> * **Escopo:** Subárvore opcional theme/, mecanismo de *slots* anti-spoofing (data-nf-block), allowlists fechadas de HTML5 e CSS, proibição absoluta de JavaScript e SVG, allowlist exclusiva de mídia AVIF/WebP estática, isolamento de renderização sem IPC, tratamento de degradação visual (DEGRADE\_TO\_TIER1), adaptadores de consumo sob consentimento e orçamento normativo completo da página.

## **1\. Escopo e Contrato de Fronteira da Camada 5**

A **Camada 5 (L5)** governa como uma página validada nas Camadas 3 e 4 é apresentada visualmente ao usuário e como recursos externos declarados no conteúdo são acionados. Ela concilia expressividade estética (páginas com identidade visual própria) com superfície de ataque estritamente fechada.

> * **Subordinação integral à Camada 4:** o conteúdo semântico validado em content.json (Parte 7\) é a única fonte de verdade para textos oficiais, hiperlinks, feeds, identidades e referências page\_ref. O Nível 2 **NÃO DEVE** criar destinos externos paralelos, mascarar protocolos ou suprimir blocos semânticos do usuário.  
> * **Caráter estritamente opcional:** a ausência do diretório theme/ é uma condição normal e válida. Páginas publicadas apenas com Nível 1, ou exibidas sob degradação graciosa, **DEVEM** receber apresentação limpa e legível por meio da biblioteca visual nativa do aplicativo.  
> * **Alta substituibilidade e isolamento:** novos estilos padrão do aplicativo ou novos adaptadores de consumo externo (incluindo, no futuro, o adaptador da Rede de Distribuição de Notificações e Posts) **PODEM** ser incorporados na Camada 5 sem exigir qualquer alteração nas Camadas 1 a 4\.

## **2\. Estrutura da Subárvore Opcional theme/ (Nível 2\)**

Quando presente, o Nível 2 reside integralmente no subdiretório theme/ diretamente sob o PageRootCID, formando uma subárvore UnixFS com sub-CID próprio:

| Caminho sob PageRootCID | Obrigatoriedade no Nível 2 | Papel Arquitetural |
| :---- | :---- | :---- |
| **theme/index.html** | **OBRIGATÓRIO** quando theme/ existir | Moldura estrutural declarativa contendo marcação segura e pontos de encaixe (data-nf-block) para o conteúdo da Camada 4\. |
| **theme/style.css** | **OPCIONAL** *(0 bytes quando usa estilo padrão)* | Folha de estilo customizada submetida a allowlist fechada; omitida quando a página adota os estilos nativos do aplicativo. |
| **theme/media/** | **OPCIONAL** | Diretório plano contendo exclusivamente imagens estáticas em formato **AVIF** ou **WebP** validadas contra os limites de mídia. |

### **Regras Estruturais de theme/**

> 1. **Unicidade de manifesto e herança criptográfica:** o diretório theme/ **NÃO DEVE** conter cópias de manifest.json, arquivos de assinatura ou certificados de autoridade. Toda a subárvore herda sua autenticidade do PageRootCID único da raiz e **DEVE** respeitar a homogeneidade de algoritmo de hash daquela versão (sha2-256 ou sha3-512).  
> 2. **Proibição de arquivos arbitrários:** qualquer arquivo fora da estrutura prevista (index.html, style.css opcional e imagens permitidas em theme/media/), incluindo scripts, fontes binárias executáveis, arquivos compactados ou documentos embutidos, **DEVE** disparar descarte do Nível 2 (DEGRADE\_TO\_TIER1).  
> 3. **Compartilhamento estrutural preservado:** como theme/ possui sub-CID independente, atualizações que modifiquem apenas o Nível 1 reutilizam integralmente a subárvore visual já validada em cache sem novo download ou revalidação de mídia.

## **3\. Mecanismo Anti-Spoofing: *Slots* Declarativos (data-nf-block)**

Em páginas estáticas convencionais, um autor malicioso pode desenhar botões que parecem apontar para um destino confiável enquanto direcionam o clique para outro endereço, ou ocultar avisos importantes alterando a camada visual. A Camada 5 elimina esse vetor separando **moldura visual** de **dados acionáveis**:

> 1. **Injeção controlada pelo aplicativo:** o arquivo theme/index.html declara contêineres vazios ou estruturais marcados com o atributo data-nf-block referenciando o identificador (id) exato de um bloco presente no content.json validado. Durante a montagem segura, o aplicativo injeta dentro de cada *slot* a representação autêntica do bloco correspondente (texto, feed, link, identidade ou page\_ref).  
> 2. **Restrição absoluta a links no HTML:** elementos de âncora (\<a\>) escritos diretamente no theme/index.html **DEVEM** aceitar exclusivamente âncoras internas da própria página (navegação por fragmento dentro do documento atual). Qualquer atributo de destino externo, URL absoluta, endereço de rede ou esquema ativo escrito no HTML **DEVE** ser removido ou invalidado na sanitização.  
> 3. **Proibição de ocultação silenciosa (regra de rodapé seguro):** todos os blocos declarados no content.json que não tiverem um *slot* data-nf-block correspondente no theme/index.html — ou cujo *slot* seja duplicado de forma conflitante — **DEVEM** ser renderizados automaticamente pelo aplicativo em uma seção padrão de rodapé segura. Dessa forma, um tema visual não consegue esconder links, declarações ou metadados presentes no contrato semântico.  
> 4. **Transparência de protocolo e destino:** todo bloco acionável injetado a partir da Camada 4 **DEVE** expor de maneira clara e não falsificável pelo CSS da página o protocolo (https, gemini, rss, atom, nostr ou notfeed) e o destino real antes ou no momento do acionamento.

## **4\. Allowlist Fechada de HTML5 e Proibição de Execução Dinâmica**

Todo arquivo theme/index.html **DEVE** ser processado em quarentena por um analisador HTML5 estrito operando exclusivamente em modo de **allowlist fechada** (tudo o que não está explicitamente autorizado é proibido):

> * **Proibição absoluta de JavaScript e conteúdo ativo:** **é PROIBIDO** incluir elementos de script (\<script\>), manipuladores de eventos em atributos (como atributos iniciados por on), URLs com esquemas executáveis (javascript:, vbscript:, data:), contextos embarcados (\<iframe\>, \<object\>, \<embed\>, \<applet\>, \<portal\>), redirecionamentos ou controle de documento (\<meta\>, \<base\>, \<link\> externo) e elementos de coleta ou envio de dados (\<form\>, \<input\>, \<textarea\>, \<select\>, \<button\> fora de controles gerados pelo próprio aplicativo).  
> * **Proibição absoluta de SVG no HTML:** **é PROIBIDO** incluir marcação \<svg\> inline, elementos filhos de SVG ou referências a arquivos .svg em tags de imagem ou mídia.  
> * **Proibição de estilos inline:** atributos style em elementos HTML e blocos \<style\> embutidos no index.html **DEVEM** ser proibidos, centralizando toda estilização customizada no arquivo theme/style.css validado separadamente (ou nos estilos nativos do aplicativo).  
> * **Marcação permitida:** apenas elementos estruturais, semânticos e tipográficos estáticos (seções, cabeçalhos, parágrafos, listas, divisores, figuras, tabelas simples e citações), âncoras internas estritas, atributo data-nf-block e imagens (\<img\>) apontando exclusivamente para caminhos relativos válidos dentro de theme/media/ da mesma página.

## **5\. Allowlist Fechada de CSS e Proteção Contra Abuso Visual**

O arquivo opcional theme/style.css permite identidade tipográfica, cores e organização responsiva sem reabrir vazamentos de rede, ataques de *UI redressing* ou esgotamento de GPU/bateria.

### **5.1 Zero Rede Externa no CSS**

> * **Proibição de requisições remotas:** **são PROIBIDAS** diretivas @import, carregamento de fontes remotas (@font-face com origem externa) e qualquer função url(...) apontando para endereços HTTP/HTTPS, esquemas data:, redes locais ou arquivos externos ao pacote.  
> * **Referências locais restritas:** a única referência de recurso admitida em style.css é a referência relativa a imagens estáticas já validadas dentro de theme/media/ do mesmo PageRootCID. Essa regra garante que abrir uma página nunca dispare *tracking pixels* nem exponha o endereço IP do leitor.

### **5.2 Proteção de Interface, GPU e Bateria**

> * **Prevenção contra *UI redressing* e sobreposição do cromo:** o CSS da página **NÃO DEVE** ultrapassar os limites do contêiner isolado de conteúdo nem tentar mascarar alertas de segurança, barras de identidade (genesis\_id) ou diálogos de confirmação de destino pertencentes ao aplicativo hospedeiro.  
> * **Limites contra abuso de GPU e bateria:** o sanitizador de CSS **DEVE** restringir propriedades conhecidas por causar congelamento de renderização ou consumo excessivo de energia em dispositivos móveis — incluindo filtros compostos pesados, cadeias abusivas de sombras/desfoques, transformações 3D custosas, animações infinitas de alta frequência e seletores patológicos de profundidade extrema.  
> * **Adoção opcional da biblioteca padrão:** páginas que optem por omitir theme/style.css (**0 bytes** de CSS) herdam automaticamente a tipografia acessível, o contraste e o modo claro/escuro nativos do cliente.

## **6\. Política Estrita de Mídia: Exclusivamente AVIF e WebP Estáticos (Zero SVG)**

Decodificadores de imagem e gráficos vetoriais representam historicamente uma das maiores superfícies de vulnerabilidades de memória, scripts ocultos e ataques de exaustão. A Camada 5 fecha essa superfície com cinco regras inegociáveis:

> 1. **Proibição absoluta de SVG:** arquivos .svg, marcação \<svg\> inline, imagens vetoriais embutidas e referências image/svg+xml **SÃO EXPRESSAMENTE PROIBIDOS** em toda a arquitetura, devido à capacidade nativa do formato de embutir scripts, entidades externas e explosões vetoriais.  
> 2. **Allowlist exclusiva de dois formatos estáticos:** apenas **AVIF estático** e **WebP estático** (quadro único) são permitidos em theme/media/. Formatos animados (GIF, APNG, WebP animado ou sequências AVIF animadas) e formatos legados (JPEG, PNG, BMP, TIFF, ICO) **DEVEM** ser rejeitados no Nível 2\.  
> 3. **Verificação obrigatória por *magic bytes* e cabeçalhos:** a identificação do formato **NÃO DEVE** confiar na extensão do nome do arquivo. O Motor Zero-Trust **DEVE** inspecionar os *magic bytes* e os cabeçalhos reais do contêiner binário em quarentena, confirmando tratar-se de AVIF ou WebP de quadro único.  
> 4. **Defesa contra *decompression bombs* antes da alocação:** as dimensões reais da imagem **DEVEM** ser lidas do cabeçalho antes de qualquer alocação de *buffer* de pixels em memória. Qualquer imagem que exceda **2048 pixels** em qualquer eixo (largura ou altura) ou **4 megapixels (4 MP)** de área total **DEVE** ser rejeitada imediatamente, impedindo que um arquivo comprimido de poucos kilobytes expanda para centenas de megabytes na RAM.  
> 5. **Limites de quantidade, peso e higiene de metadados:**  
   * Máximo rígido de **24 imagens** por página;  
   * Peso por imagem recomendado até **128 KiB** e limite rígido de **512 KiB**;  
   * Peso total do diretório theme/media/ recomendado até **512 KiB** e limite rígido de **4 MiB**;  
   * Aplicativos publicadores **DEVEM** remover integralmente metadados **EXIF**, **XMP** e comentários arbitrários das imagens antes do empacotamento, protegendo a privacidade do autor (como coordenadas GPS e modelo de câmera) e reduzindo a superfície de ataque nos decodificadores.

## **7\. Isolamento de Renderização e Separação de Falhas**

### **7.1 Contexto Isolado sem Acesso a IPC**

A apresentação do Nível 2 **DEVE** executar em um contexto de renderização estritamente isolado (*sandbox* sem privilégios), obedecendo a três fronteiras de contenção:

> * **Zero acesso a IPC e APIs privilegiadas:** o ambiente que renderiza o HTML, o CSS e as imagens da página **NÃO DEVE** possuir qualquer ponte de comunicação interprocessual (IPC), acesso ao sistema de arquivos, acesso ao armazenamento de chaves criptográficas, acesso direto à rede ou acesso a cookies/armazenamento compartilhado entre páginas distintas.  
> * **Isolamento entre páginas:** cada página renderizada opera em origem opaca isolada, sem compartilhamento de estado visual ou memória de layout com outras páginas visitadas.  
> * **Separação física do cromo de segurança:** indicadores de autenticidade (genesis\_id, epoch, status de quarentena visual ou aviso de DEGRADE\_TO\_TIER1) e confirmações de saída para protocolos externos **DEVEM** ser renderizados exclusivamente pelo aplicativo hospedeiro, fora do documento da página.

### **7.2 Comportamento em Caso de Violação no Nível 2 (DEGRADE\_TO\_TIER1)**

Em estrita consonância com a separação de falhas da Parte 6:

> * Quando uma página teve seu Nível 1 e sua integridade criptográfica aprovados na Camada 3, mas o diretório theme/ apresenta qualquer violação às regras desta Parte 8 (presença de JavaScript, SVG, URL externa em CSS, imagem animada, estouro de 2048 px / 4 MP, mais de 24 imagens ou excesso de orçamento visual), o sistema **DEVE** acionar **DEGRADE\_TO\_TIER1**:  
  1. Descarta integralmente os blocos de theme/ da quarentena (sem promovê-los ao armazenamento definitivo nem redistribuí-los via *seeding*);  
  2. Exibe 100% do conteúdo semântico do Nível 1 utilizando o estilo nativo seguro do aplicativo;  
  3. Apresenta um aviso discreto e transparente informando que a apresentação customizada foi desativada por segurança;  
  4. **Não aplica penalidade de *peer scoring*** contra o par ou servidor que transportou os blocos, pois o defeito reside na autoria visual e não em adulteração no transporte.  
> * Caso o Nível 2 apresente falha criptográfica (hash divergente do CID), mistura proibida de algoritmos (sha2-256 e sha3-512) ou violação dos limites estruturais anti-DAG-Bomb, aplica-se a rejeição severa de integridade com penalidade de *peer scoring* definida na Parte 6\.

## **8\. Adaptadores de Consumo Externo na Camada 5**

A Camada 5 atua também como ponto de acoplamento limpo entre a página estática notfeed e os protocolos externos declarados no content.json (Camada 4):

> * **Acionamento estritamente sob consentimento (*No Auto-Fetch*):** em continuidade à política da Parte 7, nenhum adaptador (rss, atom, https, gemini, nostr ou page\_ref) **DEVE** iniciar conexões de rede automaticamente ao abrir a página. O adaptador só é invocado mediante ação consciente do usuário (clique para abrir ou inscrição explícita).  
> * **Ponto de encaixe para a futura Rede de Notificações e Posts:** quando a segunda rede independente do ecossistema notfeed for especificada, ela se integrará à Camada 5 como um adaptador de consumo adicional lendo ponteiros declarados via extensions na Camada 4 — mantendo a Arquitetura de Distribuição de Páginas completamente isolada de tráfego de alta frequência.

## **9\. Orçamento Normativo Completo da Página (Consolidado L1–L5)**

A tabela abaixo consolida todos os limites de tamanho, mídia e estrutura válidos em toda a especificação v1.1.1. Os valores **Recomendados** disparam avisos educativos no aplicativo publicador durante o fluxo de rascunho local; os **Limites Rígidos** impõem bloqueio automático nos receptores.

| Escopo / Métrica | Camada | Recomendado (Aviso no Editor) | Limite Rígido (Bloqueio) | Desfecho ao Violar Limite Rígido |
| :---- | :---- | :---- | :---- | :---- |
| **Nível 1** (manifest.json \+ content.json) | L4 | até **32 KiB** | **256 KiB** | **REJECT** integral |
| **Blocos semânticos em content.json** | L4 | — | **256 blocos** | **REJECT** integral |
| **Layout Nível 2** (theme/index.html \+ theme/style.css) | L5 | até **64 KiB** *(0 B se padrão)* | **256 KiB** | **DEGRADE\_TO\_TIER1** |
| **Mídia Nível 2** (theme/media/ — total) | L5 | até **512 KiB** | **4 MiB** | **DEGRADE\_TO\_TIER1** |
| **Imagem individual** (AVIF/WebP estático) | L5 | até **128 KiB** | **512 KiB** | **DEGRADE\_TO\_TIER1** |
| **Dimensões por imagem** | L5 | — | **2048 px** por eixo / **4 MP** | **DEGRADE\_TO\_TIER1** |
| **Quantidade de imagens por página** | L5 | — | **24 imagens** | **DEGRADE\_TO\_TIER1** |
| **Total lógico da página** (Nível 1 \+ Nível 2\) | L4 \+ L5 | até **608 KiB** | **4,5 MiB** | **DEGRADE\_TO\_TIER1** *(se excesso em L5)* ou **REJECT** *(se L4)* |
| **Snapshot de transporte (.car)** | L1 | até **640 KiB** | **5 MiB** | **REJECT** imediato na Camada 1 |
| **Limites estruturais do DAG** | L3 | até **4 níveis** / **64 blocos** | **8 níveis** / **256 blocos únicos** / **512 visitas** | **REJECT** integral \+ penalidade de *peer scoring* |

## **10\. Checklist de Conformidade da Parte 8 (NOTFEED-RFC-003 — Parte B)**

> 1. A subárvore theme/ é estritamente opcional, possui sub-CID próprio sem manifesto duplicado, herda a homogeneidade de hash do PageRootCID e preserva o compartilhamento estrutural entre versões.  
> 2. Todo conteúdo acionável e destino externo deriva exclusivamente do content.json e é injetado pelo aplicativo nos *slots* data-nf-block; âncoras no HTML aceitam apenas fragmentos internos e blocos não posicionados em *slots* são exibidos em rodapé padrão seguro.  
> 3. O HTML5 é validado por allowlist fechada com proibição absoluta de JavaScript, manipuladores de evento, elementos embarcados/formulários, estilos inline e \<svg\>.  
> 4. O CSS (theme/style.css, opcional) proíbe integralmente @import, fontes remotas e qualquer URL externa ou data:, aceitando apenas referências relativas a imagens validadas em theme/media/ e bloqueando abusos visuais, de GPU e de *UI redressing*.  
> 5. **SVG é expressamente proibido** em todas as formas; a mídia aceita exclusivamente **AVIF e WebP estáticos** verificados por *magic bytes*, com teto pré-alocação de **2048 px por eixo / 4 MP**, máximo de **24 imagens**, **512 KiB/imagem**, **4 MiB totais** e remoção obrigatória de EXIF/XMP na publicação.  
> 6. A renderização executa em contexto isolado sem qualquer acesso a canais IPC, sistema de arquivos ou rede, mantendo o cromo de segurança fora do alcance da página.  
> 7. Violações restritas à sanitização ou ao orçamento visual do Nível 2 acionam DEGRADE\_TO\_TIER1 (preservando o Nível 1 com aviso discreto e sem penalizar o transporte), enquanto adaptadores externos permanecem inativos até ação explícita do usuário.  
> 8. Todos os limites do orçamento normativo consolidado (Nível 1, Layout Nível 2, Mídia, Total Lógico de 4,5 MiB, .car de 5 MiB e anti-DAG-Bomb) são aplicados rigorosamente.

Com o encerramento desta Parte 8, todas as cinco camadas da arquitetura (**NOTFEED-RFC-001**, **NOTFEED-RFC-002** e **NOTFEED-RFC-003**) estão completamente especificadas. A **Parte 9** consolida a **Avaliação de Segurança, o Modelo de Ameaças e a Matriz de Rastreabilidade *Red Team*** cobrindo todos os vetores de ataque da v1.1.1 e as fronteiras conscientes assumidas pelo projeto.

---

# **Parte 9 de 11 — Avaliação de Segurança, Modelo de Ameaças e Matriz de Rastreabilidade *Red Team***

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 09-avaliacao-de-seguranca-e-modelo-de-ameacas.md  
> * **Camadas Cobertas:** Transversal (L1 a L5 — Auditoria Integral da Pilha)  
> * **Status:** Normativo — Avaliação de Segurança e Rastreabilidade Arquitetural  
> * **Escopo:** Perfil de adversários, invariantes de segurança verificáveis, matriz completa de rastreabilidade Ameaça × Camada × Mecanismo de Defesa (incorporando integralmente os achados e mitigações de *red team*), análise de falhas compostas, fronteiras conscientes de risco residual e caminhos limpos de evolução sem ruptura.

## **1\. Escopo e Metodologia de Avaliação Adversarial**

Esta avaliação consolida o modelo de ameaças da **Arquitetura de Distribuição de Páginas (v1.1.1)** sob premissa estrita de ambiente hostil (*Zero-Trust*): presume-se que qualquer relay Nostr, nó DHT, servidor comunitário, espelho HTTP/Blossom, par WebRTC ou autor remoto pode agir de forma maliciosa, conluiada ou defeituosa.

A análise foi conduzida por revisão adversarial (*red team*) focada em quatro eixos críticos:

> 1. **Integridade de identidade e governança:** sequestro de página, abuso de privilégios de recuperação (AUTHORITY\_BYPASS), quebra de linhagem após migrações e comprometimento parcial de chaves.  
> 2. **Disponibilidade e resistência à censura:** *Batch Replay DoS*, ataques *Eclipse*/Sybil na DHT, amplificação por *Ghost CIDs*, exaustão de contador e apagões parciais de rede.  
> 3. **Contenção de recursos na malha comunitária:** dreno de disco, banda, CPU e bateria em servidores voluntários (Node.js \+ Helia) e dispositivos móveis.  
> 4. **Privacidade passiva e isolamento do cliente:** vazamento de endereço IP na leitura, falsificação visual (*spoofing*), execução de código, bombas de descompressão e fuga de *sandbox*.

## **2\. Modelo de Adversários (Perfil de Ameaças)**

A arquitetura é dimensionada para resistir às seguintes classes de adversários, atuando isoladamente ou em combinação:

| Código | Classe de Adversário | Capacidades Assumidas | Objetivo Principal |
| :---- | :---- | :---- | :---- |
| **A1** | **Observador de Rede Passivo** | Monitora tráfego de rede local, provedor de internet ou *crawlers* públicos na Amino DHT. | Correlacionar endereços IP de leitores a páginas visitadas ou identificar padrões de leitura. |
| **A2** | **Relay Nostr ou Servidor HTTP/Blossom Hostil** | Retém, reordena, omite, atrasa, acumula e dispara eventos antigos em rajada; pode tentar servir bytes corrompidos ou blocos órfãos. | Censurar páginas, forjar *rollback*, disparar falsos bloqueios anti-spam contra autores honestos ou corromper caches. |
| **A3** | **Censor de DHT / Atacante Sybil** | Opera dezenas ou centenas de nós Kademlia posicionados próximos a identificadores-alvo na distância XOR ou bloqueia protocolos específicos na fronteira da rede. | Executar *Eclipse Attack* sobre master\_ipns/op\_ipns, devolver 404 persistente ou congelar leitores em versões obsoletas. |
| **A4** | **Par P2P Malicioso (BitSwap / WebRTC)** | Envia blocos adulterados, árvores Merkle-DAG degeneradas (*DAG-Bombs*), arquivos .car inflados ou inunda circuitos de relay. | Esgotar CPU, memória RAM, disco ou largura de banda de clientes e servidores comunitários. |
| **A5** | **Invasor com Chave Operacional Roubada (op\_key)** | Controla um dispositivo cotidiano do autor durante a epoch ativa; assina ponteiros válidos (op\_nostr/op\_ipns), mas **não possui** as chaves mestras frias. | Desfigurar a página, esgotar o espaço do seq\_counter, provocar bloqueio de 24h via spam, envenenar o GC ou lançar *Ghost CIDs*. |
| **A6** | **Invasor com Uma Única Chave Mestra Comprometida** | Obteve acesso indevido a master\_nostr **ou** master\_ipns isoladamente (mas não a ambas). | Tentar sequestrar silenciosamente a identidade raiz, expulsar a outra chave mestra ou rotacionar a página sem autorização. |
| **A7** | **Autor Malicioso (Controla Chaves Mestras Próprias)** | Assina qualquer documento notfeed-auth/2 e página válida sob identidade legítima com intenção abusiva. | Drenar servidores comunitários rotacionando épocas em *loop*, rastrear IP de leitores, executar XSS/SVG no cliente ou enganar usuários via *spoofing* de links. |
| **A8** | **Intermediário Físico / Offline Hostil** | Entrega pacotes .car Perfil B alterados, desatualizados ou construídos maliciosamente via Bluetooth, USB ou mensageiros. | Induzir *rollback*, injetar dados órfãos ou contornar verificações na ausência de internet. |

## **3\. Garantias Estruturais de Segurança da v1.1.1**

O cumprimento normativo das Partes 1 a 8 assegura sete propriedades de segurança verificáveis:

> 1. **Autenticidade de Raiz e Não-Sequestro Unilateral:** nenhuma atualização operacional é aceita sem delegação vigente em notfeed-auth/2, e nenhuma transição de governança ocorre sem co-assinatura offline 2-de-2 (master\_nostr \+ master\_ipns) vinculada à linhagem verificável desde o genesis\_id.  
> 2. **Convergência Monotônica e Anti-*Rollback*:** a tupla (epoch, seq\_counter, PageRootCID) impede retrocessos de estado em qualquer combinação de canais, mesmo sob atraso de propagação do IPNS ou recebimento de pacotes .car antigos.  
> 3. **Disponibilidade Ortogonal sob Falha ou Censura:** o transporte 1-de-N dos documentos 2-de-2, a complementariedade entre Rede Rápida (Nostr \+ WebRTC *ctrl-sync*) e Rede Lenta Determinística (IPNS sobre Amino DHT global \+ LAN/mDNS), os diretórios comunitários multi-curados e o .car Perfil B eliminam pontos únicos de bloqueio.  
> 4. **Contenção Matemática e Operacional de Recursos:** tetos de ticks de 10 minutos, disjuntor de 10 minutos, janela anti-spam de 10 em 6h → 24h, orçamento de 2 rotações em 7 dias, cache negativo para *Ghost CIDs*, limites anti-DAG-Bomb e GC *Add-Before-Drop* sem seguimento de prev\_cid limitam o dano de qualquer invasor ou autor abusivo.  
> 5. **Privacidade Passiva na Leitura:** a ausência de URLs externas em HTML/CSS, a proibição de *auto-fetch* no content.json e o confinamento de infra\_hints a fallback secundário impedem que a simples abertura de uma página revele o IP do leitor ao autor.  
> 6. **Apresentação Sem Execução e Sem *Spoofing*:** o modelo de *slots* data-nf-block, allowlists fechadas de HTML5/CSS, proibição total de JavaScript e SVG, mídia restrita a AVIF/WebP estáticos com checagem pré-alocação e renderização sem IPC mantêm a superfície de ataque no cliente drasticamente reduzida.  
> 7. **Soberania Irrestrita do Operador Local:** consentimento granular (zero *seeding* automático em visitas efêmeras ou em Mobile fora de Wi-Fi/energia) e comando purge com *denylist* ancorada no genesis\_id imutável garantem controle total sobre o próprio dispositivo.

## **4\. Matriz Completa de Rastreabilidade: Ameaças × Camada × Defesa (*Red Team*)**

A matriz abaixo rastreia cada vetor de ataque — incluindo todos os casos de borda identificados em revisão adversarial — até a classe de adversário, a camada exata onde a defesa atua e o mecanismo normativo que o neutraliza.

### **4.1 Ameaças de Identidade, Governança e Ordenação**

| \# | Vetor de Ataque | Adversário | Camada(s) | Mecanismo Normativo de Neutralização (v1.1.1) |
| :---- | :---- | :---- | :---- | :---- |
| **T01** | **Roubo de dispositivo diário (op\_key comprometida)** | A5 | L3 | Separação em dois níveis (Parte 4): master\_nostr e master\_ipns ficam offline; emissão de notfeed-auth/2 (epoch \+ 1\) revoga imediatamente as chaves operacionais sem perder identidade nem seguidores. |
| **T02** | **Sequestro unilateral por vazamento de 1 chave mestra** | A6 | L3 | Quórum criptográfico offline **2-de-2** obrigatório (Parte 4): tentativa 1-de-2 é rejeitada (*fail-closed*), congela atualizações automáticas e exibe alerta crítico de divergência entre raízes. |
| **T03** | **Loop infinito de AUTHORITY\_BYPASS para zerar bloqueio de 24h** | A7 | L3 | Orçamento dedicado de governança (Parte 5): no máximo **2 rotações de epoch por janela deslizante de 7 dias** por genesis\_id têm privilégio de limpar pausas e bloqueios ativos; da 3ª em diante, o privilégio é suspenso. |
| **T04** | **Perda de histórico e quebra de GC após migrações sucessivas de mestras** | A2, A8 | L3, L4 | **genesis\_id imutável** (SHA-512 da tupla fundadora) como chave eterna de GC, anti-rollback e *denylist* \+ **migration\_chain** embutido no notfeed-auth/2 (Parte 4\) \+ page\_ref fixado em master\_ipns (Parte 7). |
| **T05** | **Exaustão do espaço de seq\_counter (salto para 4.294.967.295)** | A5 | L3 | Teto absoluto ancorado em epoch\_started\_at (selado pelas chaves mestras em ticks de 10 min, horizonte de \~81.660 anos) com REJECT duro além da folga de 7 dias \+ teto relativo dinâmico com quarentena visual (Parte 5). |
| **T06** | **Falsa rejeição dura por relógio desregulado sem NTP (*Clock Skew*)** | Falha ambiental | L2, L3 | Ordenação baseada em seq\_counter inteiro (não em relógio) \+ piso monotônico de created\_at no publicador Nostr \+ **folga de 7 dias (1.008 ticks)** no teto absoluto desviando desvios moderados para quarentena visual com alerta de relógio (Parte 5). |
| **T07** | **Ataque de *Rollback* (servir versão antiga legítima)** | A2, A3, A8 | L3 | Regra estrita de monotonicidade (epoch, seq\_counter, PageRootCID) no Motor Zero-Trust (Partes 5 e 6), mantendo a versão local superior inclusive quando o IPNS está em atraso de propagação ou um .car antigo é importado. |
| **T08** | **Enxertia de blocos válidos de outra página ou época** | A2, A4, A5 | L3, L4 | Atestado cruzado obrigatório no manifest.json (genesis\_id, epoch, seq\_counter e identidades vigentes) validado no Passo 9 do pipeline contra o ponteiro assinado e o notfeed-auth/2 ativo (Partes 6 e 7). |
| **T09** | **Fraude de *downgrade* ou mistura de hashes na árvore** | A4, A5 | L3 | Allowlist fechada (sha2-256 padrão e sha3-512 opcional) verificada antes do download \+ obrigatoriedade de **homogeneidade de algoritmo** em todos os blocos da árvore sob PageRootCID (Parte 5). |

### **4.2 Ameaças de Controle, Rede, Censura e Disponibilidade**

| \# | Vetor de Ataque | Adversário | Camada(s) | Mecanismo Normativo de Neutralização (v1.1.1) |
| :---- | :---- | :---- | :---- | :---- |
| **T10** | **Auto-censura por *Batch Replay DoS* (relay dispara histórico em lote)** | A2 | L2, L3 | Dupla blindagem coordenada (Partes 3 e 5): **Disjuntor da Rede Rápida** (2ª versão distinta em menos de 10 min fecha o *push* da pista rápida por 10 min e salta à ponta via consulta direta ao IPNS) \+ **Consolidação em lote (*coalescing*)** de 2–3 segundos e isenção na carga inicial, evitando acionar falsamente a janela de 10 em 6h. |
| **T11** | **Enquadramento de autor inocente por *rebroadcast* repetido** | A2, A4 | L3 | Deduplicação estrita no Passo 5 (Partes 5 e 6): apenas versões com seq\_counter estritamente inédito e superior incrementam a janela deslizante de 6 horas (medida no relógio monotônico local). |
| **T12** | **Inundação de spam contínuo por cliente modificado** | A5, A7 | L1, L2, L3 | Macro-proteção anti-spam (Parte 5): 11ª atualização distinta em 6 horas aciona **bloqueio operacional de 24 horas** (congela pin, *seeding*, *rebroadcast* e Nível 2\) \+ disciplina de 10 min na redistribuição de clientes. |
| **T13** | ***Eclipse Attack*** **/ Nós Sybil capturando IPNS** | A3 | L2, L3 | IPNS na **Amino DHT global** (/ipfs/kad/1.0.0, dezenas de milhares de nós desde o dia 1\) \+ consultas por caminhos disjuntos \+ cruzamento HTTP via diretórios comunitários \+ WebRTC *ctrl-sync* \+ penalidade de *peer scoring* por divergência de frescor (Partes 3 e 6). |
| **T14** | **Expiração de master\_ipns frio na DHT durante apagão do Nostr** | A3 / Falha | L2 | Validade estendida (referência de **10 anos**) nos registros master\_ipns \+ ***reprovide*** **colaborativo sem chave privada** por Desktops e servidores comunitários; obsolescência determinada apenas por epoch maior (Parte 3). |
| **T15** | **Bloqueio ou sequestro de lista fixa de infraestrutura** | A2, A3 | L2 | Descoberta dinâmica em 3 camadas (Parte 3): múltiplos diretórios comunitários independentes (IPNS \+ Nostr) sob multi-curadoria do usuário com sondagem local, caráter estritamente consultivo (zero autoridade criptográfica) e perfis declarados de admissão de *pinning*. |
| **T16** | **Amplificação de *timeouts* via *Ghost CIDs*** | A5, A7 | L1, L3 | Cache negativo temporário com *backoff* exponencial para CIDs irrecuperáveis \+ cota local de falhas de resolução por genesis\_id, preservando o último cache válido (Partes 2 e 5). |
| **T17** | **Exaustão de banda em Circuit Relay voluntário** | A4 | L1 | Limites rígidos de largura de banda por circuito, duração máxima de sessão e número de reservas no Circuit Relay v2 dos servidores comunitários Node.js \+ Helia \+ queda imediata para HTTP ?tier=1 (Parte 2). |

### **4.3 Ameaças de Armazenamento, Privacidade e Renderização no Cliente**

| \# | Vetor de Ataque | Adversário | Camada(s) | Mecanismo Normativo de Neutralização (v1.1.1) |
| :---- | :---- | :---- | :---- | :---- |
| **T18** | **Envenenamento de disco no GC via cadeias forjadas de prev\_cid** | A5, A7 | L3, L4 | prev\_cid tratado estritamente como metadado informativo para o editor (Partes 6 e 7); o Garbage Collector **nunca** baixa nem mantém *refcount* para blocos históricos de prev\_cid, comitando atomicamente *Add-Before-Drop* apenas para a versão ativa. |
| **T19** | **Exaustão de CPU/RAM/disco por *DAG-Bomb* ou blocos órfãos** | A4, A7, A8 | L1, L3 | Limites rígidos em quarentena (Partes 2 e 6): teto de **5 MiB** para .car, **4,5 MiB** lógicos, **8 níveis**, **256 blocos únicos**, **512 visitas** e proibição de blocos órfãos (exceto Bloco 0 no Perfil B), com REJECT e banimento imediato no *peer scoring*. |
| **T20** | **Rastreamento de IP do leitor pelo autor via infraestrutura ou conteúdo** | A1, A7 | L2, L4, L5 | Tripla barreira de privacidade passiva: infra\_hints restrito a **fallback secundário** isolado por página (máx. 3 relays / 3 nós, sem IPs privados); regra ***No Auto-Fetch*** no content.json; proibição total de URLs externas, @import e fontes remotas em HTML/CSS (Partes 3, 7 e 8). |
| **T21** | **SSRF e varredura de rede local do usuário** | A7 | L2, L4 | Bloqueio obrigatório de localhost, *loopback*, faixas privadas (RFC 1918 / IPv6 ULA), *link-local* e metadados de nuvem tanto em infra\_hints quanto em todos os destinos de content.json (Partes 3 e 7). |
| **T22** | **Execução de código (XSS), scripts em SVG ou fuga de *sandbox*** | A7 | L5 | Allowlist fechada de HTML5 sem JavaScript nem elementos ativos, **proibição absoluta de SVG** em todas as formas, isolamento de renderização sem acesso a IPC/arquivos/rede e descarte visual seguro via DEGRADE\_TO\_TIER1 (Parte 8). |
| **T23** | **Falsificação de links (*Spoofing*), ocultação de blocos ou *UI Redressing*** | A7 | L4, L5 | Injeção obrigatória pelo aplicativo nos *slots* data-nf-block a partir do content.json, âncoras HTML restritas a fragmentos internos, renderização automática em rodapé seguro de blocos omitidos e cromo de segurança fora do alcance do CSS da página (Partes 7 e 8). |
| **T24** | **Bomba de descompressão de imagem (*Decompression Bomb*) ou vazamento EXIF** | A7 | L5 | Allowlist exclusiva de **AVIF e WebP estáticos** verificados por *magic bytes*, leitura de dimensões **antes da alocação de memória** (teto **2048 px** por eixo / **4 MP**), máximo de **24 imagens**, **512 KiB/img**, **4 MiB** totais e remoção de EXIF/XMP na publicação (Parte 8). |
| **T25** | **Coerção para armazenar/distribuir conteúdo indesejado ou dreno móvel** | A4, A7 | L1, L3 | Consentimento granular (visita efêmera sem *seeding*, Mobile restrito a opt-in \+ Wi-Fi \+ energia) e comando **purge** com remoção imediata de blocos e ***denylist*** **perpétua por genesis\_id** (Partes 2 e 6). |

## **5\. Análise de Cenários Compostos de Falha (*Multi-Fault*)**

A robustez real de uma arquitetura mede-se quando falhas e ataques ocorrem simultaneamente. Quatro cenários críticos validam a coerência entre as cinco camadas da v1.1.1:

### **5.1 Dispositivo Roubado (op\_key) \+ Spam de 24h \+ Recuperação 2-de-2**

> * **Sequência adversária:** o invasor rouba o celular do autor, publica 11 versões pesadas em 10 minutos (tentando disparar o bloqueio de 24h na malha comunitária) e tenta enviar seq\_counter \= 999.999.999 para esgotar o contador.  
> * **Comportamento da arquitetura:** o salto absurdo sofre REJECT imediato pelo teto absoluto em epoch\_started\_at; nos clientes leitores, a 2ª versão rápida fecha a Rede Rápida via disjuntor de 10 minutos; nos servidores comunitários, a 11ª versão trava a época por 24 horas congelando o disco. O autor acessa suas chaves mestras frias offline, assina notfeed-auth/2 (epoch \+ 1\) sob quórum 2-de-2 e publica por qualquer canal disponível (1-de-N). Por estar na 1ª rotação dentro de 7 dias, o AUTHORITY\_BYPASS fura imediatamente tanto a pausa de 10 minutos quanto o bloqueio de 24 horas, revoga a op\_key roubada e restaura a página em minutos.

### **5.2 Apagão Total do Nostr \+ Usuário Mobile sob CGNAT**

> * **Sequência adversária:** todos os relays Nostr conhecidos pelo usuário ficam bloqueados ou fora do ar enquanto o leitor navega por rede móvel sob CGNAT.  
> * **Comportamento da arquitetura:** o cliente Mobile consulta a Rede Lenta Determinística (IPNS na Amino DHT global) por **Delegated Routing HTTP v1** através dos servidores comunitários descobertos nos diretórios IPNS, obtém o notfeed-auth/2 via master\_ipns (mantido vivo por *reprovide* colaborativo com validade de 10 anos) e o PageRootCID via op\_ipns, baixa o Nível 1 prioritário (?tier=1, até 32 KiB recomendados) por HTTP *path-based* e exibe integralmente a página com degradação graciosa imediata.

### **5.3 Relay Hostil em *Batch Replay* \+ IPNS Ainda em Propagação (*Lag*)**

> * **Sequência adversária:** um relay Nostr manipulado dispara seq \= 11 a 20 em 3 segundos para tentar acionar o bloqueio anti-spam contra um autor inocente; no exato momento, a Amino DHT ainda está propagando a versão 11\.  
> * **Comportamento da arquitetura:** na chegada da 2ª versão (12), o **Disjuntor da Rede Rápida** corta o *push* do relay por 10 minutos e consulta o IPNS diretamente. Ao receber 11 da rede lenta, o Motor Zero-Trust **recusa *rollback*** pela monotonicidade de (epoch, seq\_counter, PageRootCID), mantém 12 validada, contabiliza apenas o evento consolidado (longe do limite de 10 em 6h) e, ao término dos 10 minutos, reconsulta o IPNS convergindo diretamente para 20\.

### **5.4 Leitor Offline por Anos \+ Duas Migrações Sucessivas de Chaves Mestras \+ Troca de Hash**

> * **Sequência adversária:** uma página nasce em sha2-256 sob (M\_N0, M\_I0), migra master\_nostr na epoch 2, migra master\_ipns na epoch 3 e passa para sha3-512 na epoch 4\. Um leitor que estava offline desde a epoch 1 recebe um .car Perfil B via USB.  
> * **Comportamento da arquitetura:** o Bloco 0 do Perfil B contém o notfeed-auth/2 da epoch 4 com a migration\_chain completa. O leitor valida cada elo 2-de-2 em uma única operação offline, mantém exatamente o mesmo **genesis\_id** imutável no GC, valida a nova árvore homogênea em sha3-512, aplica o commit *Add-Before-Drop* (recolhendo automaticamente os antigos blocos sha2-256) e preserva intacta toda a continuidade da identidade.

## **6\. Fronteiras Conscientes e Premissas de Risco Residual (v1.1.1)**

Nenhuma arquitetura distribuída oferece segurança absoluta sem custos proibitivos. A especificação v1.1.1 assume explicitamente seis fronteiras conscientes, que devem ser comunicadas com transparência a operadores e usuários:

> 1. **Comprometimento simultâneo de ambas as chaves mestras:** o modelo resiste ao roubo de chaves operacionais e bloqueia sequestros sob vazamento isolado de uma única chave mestra, mas o comprometimento simultâneo de master\_nostr e master\_ipns (ou da *seed* BIP-39 única no perfil padrão) representa a fronteira física de custódia. Usuários de alto risco devem adotar o perfil opcional de duas *seeds* fisicamente separadas.  
> 2. **TOFU (*Trust On First Use*) no primeiro contato:** pacotes .car Perfil B e registros assinados provam integridade criptográfica e continuidade histórica, mas a vinculação inicial entre uma identidade criptográfica (genesis\_id) e uma pessoa ou organização real depende de confirmação humana fora de banda no primeiro encontro.  
> 3. **Conectividade assimétrica (CGNAT e NAT simétrico):** assume-se que parte significativa dos leitores móveis e residenciais não estabelece túneis WebRTC diretos; a disponibilidade nesses casos apoia-se em Circuit Relay v2 limitado, entrega HTTP *path-based* prioritária de Nível 1 e fallbacks Blossom/HTTP estático.  
> 4. **Volatilidade de cache e visibilidade de IP na Amino DHT pública:** a Amino DHT descarta registros inativos após \~24 a 48 horas (compensado pelo *reprovide* colaborativo contínuo) e consultas DHT diretas a partir de Desktops expõem o endereço IP do nó a *crawlers* públicos (mitigável pelo uso de Delegated Routing HTTP v1 via servidores comunitários confiáveis e pelo uso cotidiano da Rede Rápida).  
> 5. **Confiança na integridade do aplicativo local e do sistema operacional:** o Motor Zero-Trust, o isolamento sem IPC e o sanitizador de Nível 2 pressupõem que o binário do cliente notfeed e o sistema operacional do dispositivo não foram adulterados por malware local.  
> 6. **Natureza pública dos metadados de identidade:** páginas notfeed são, por definição, artefatos públicos de descoberta. Chaves públicas, genesis\_id, número de épocas e eventos de governança em redes abertas são observáveis por terceiros; privacidade de anonimato forte em nível de camada de rede (equivalente a roteamento em cebola) permanece fora do escopo nativo desta arquitetura, podendo ser composta externamente pelo usuário.

## **7\. Caminhos Limpos de Evolução Pós-v1.1.1 (Sem Ruptura)**

Graças ao **Modelo em Ampulheta (Parte 1\)**, futuras respostas a mudanças ambientais ou criptográficas encaixam-se em camadas delimitadas sem exigir reinicialização da rede nem perda de identidades:

| Evolução Futura Prevista | Camada Impactada | Mecanismo de Transição Sem Ruptura |
| :---- | :---- | :---- |
| **Acoplamento de DHT comunitária paralela** (ex.: /notfeed/kad/1.0.0) ou novos protocolos de transporte | **L1 e L2** | Adição de novo produtor de candidatos e blocos abaixo da Cintura Estreita; L3, L4 e L5 permanecem 100% inalteradas. |
| **Migração generalizada de sha2-256 para sha3-512** | **L3** | Já prevista na allowlist fechada da v1.1.1; ocorre por página ao publicar seq\_counter \+ 1, preservando genesis\_id e hospedagem Blossom. |
| **Introdução de assinaturas pós-quânticas (ex.: notfeed-auth/3)** | **L3** | Introduzida por migração planejada co-assinada na migration\_chain sob quórum 2-de-2, mantendo o mesmo genesis\_id histórico. |
| **Integração da Rede de Distribuição de Notificações e Posts** | **L4 e L5** | Declarada via campo reservado extensions no content.json (L4) e consumida por novo adaptador sob consentimento na Camada 5, mantendo as duas redes estruturalmente independentes. |

## **8\. Checklist de Auditoria de Segurança (Parte 9\)**

> 1. Todos os oito perfis de adversários (A1 a A8) possuem mitigações rastreáveis às camadas exatas da pilha (L1 a L5), sem depender de confiança implícita em relays, nós DHT, servidores comunitários ou autores.  
> 2. As oito vulnerabilidades e inconsistências de *red team* (loop de AUTHORITY\_BYPASS, *Batch Replay DoS*, expiração de master\_ipns frio, quebra de cadeia/GC em migrações, falsa rejeição por *clock skew*, *Eclipse* em DHT pequena, vazamento de IP por infra\_hints/*auto-fetch* e amplificação por *Ghost CIDs*) estão integralmente fechadas na especificação v1.1.1.  
> 3. Os quatro cenários compostos de falha (*multi-fault*) demonstram degradação controlada sem *rollback*, sem perda de identidade e sem exaustão de recursos da malha comunitária.  
> 4. As seis fronteiras conscientes de risco residual estão documentadas de forma explícita e transparente, sem promessas criptográficas fora do escopo do modelo.  
> 5. Os quatro caminhos de evolução futura preservam integralmente o genesis\_id, o quórum 2-de-2 e o contrato das páginas existentes graças ao Modelo em Ampulheta.

Com a avaliação de segurança e a matriz de rastreabilidade *red team* concluídas nesta Parte 9, resta apenas a **Parte 10** — o encerramento da série com os **Diagramas Mermaid Definitivos da v1.1.1** (pilha em 5 camadas com as duas pistas complementares e o pipeline do Motor Zero-Trust com o Disjuntor de 10 minutos) e o **Checklist Mestre de Conformidade Arquitetural** pronto para o repositório.

---

# **Parte 10 de 11 — Diagramas Arquiteturais Definitivos em Mermaid (v1.1.1)**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 10-diagramas-arquiteturais-mermaid.md  
> * **Camadas Cobertas:** Visão Integrada de L1 a L5  
> * **Status:** Normativo — Referência Visual Oficial  
> * **Nota de Divisão:** Este documento consolida exclusivamente os **três diagramas Mermaid definitivos** da especificação v1.1.1. O **Checklist Mestre de Conformidade Arquitetural** compõe a **Parte 11** (11-checklist-mestre-de-conformidade.md).

## **1\. Mapa dos Diagramas desta Parte**

> 1. **Diagrama 1 — Pilha Mestre em 5 Camadas (Modelo Ampulheta):** visão integral das Camadas L1 a L5, destacando a **Cintura Estreita (L3)**, o plano de controle em **duas pistas complementares** (Rede Rápida \+ Rede Lenta Determinística), a descoberta em 3 camadas e a separação entre Nível 1 e Nível 2\.  
> 2. **Diagrama 2 — Pipeline do Motor Zero-Trust (10 Passos) e Disjuntor de 10 Minutos:** fluxo completo de decisão em quarentena, cobrindo *coalescing*, governança notfeed-auth/2 (com orçamento 2/7d), o **Disjuntor da Rede Rápida** (2 versões em menos de 10 minutos → consulta determinística ao IPNS sem *rollback*), tetos físicos de 10 minutos com folga de *clock skew*, macro-proteção 10/6h → 24h e os quatro desfechos normativos (COMMIT, QUARANTINE\_VISUAL, DEGRADE\_TO\_TIER1 e REJECT).  
> 3. **Diagrama 3 — Governança Offline 2-de-2, Transporte 1-de-N e Linhagem Imutável:** separação entre custódia fria e chaves operacionais quentes, rejeição *fail-closed* de tentativas 1-de-2, continuidade perpétua via genesis\_id \+ migration\_chain e preservação de referências page\_ref e do GC.

## **2\. Diagrama 1 — Arquitetura Mestre em 5 Camadas (Modelo Ampulheta v1.1.1)**

flowchart TB  
    %% \=========================================================================  
    %% CAMADA 5: APRESENTAÇÃO E CONSUMO (TOPO LARGO — SUBSTITUÍVEL)  
    %% \=========================================================================  
    subgraph L5\["Camada 5 (L5) — Apresentação Segura e Consumo (Nível 2 Opcional)"\]  
        direction LR  
        L5\_T2\["Subárvore theme/\<br/\>HTML5 \+ CSS Fechados\<br/\>Slots data-nf-block\<br/\>Zero JS · Zero SVG · Zero URL Externa"\]  
        L5\_MEDIA\["Mídia Estrita\<br/\>AVIF / WebP Estáticos\<br/\>Magic Bytes · até 2048px / 4MP\<br/\>Máx 24 imgs · Sem EXIF/XMP"\]  
        L5\_SANDBOX\["Renderizador Isolado\<br/\>Sem IPC / Arquivos / Rede\<br/\>Cromo de Segurança Externo\<br/\>Rodapé Seguro Anti-Ocultação"\]  
        L5\_ADAPT\["Adaptadores sob Consentimento\<br/\>RSS · Atom · HTTPS · Gemini · Nostr\<br/\>Encaixe Futuro: Rede de Posts"\]  
        L5\_T2 \--\> L5\_SANDBOX  
        L5\_MEDIA \--\> L5\_SANDBOX  
    end

    %% \=========================================================================  
    %% CAMADA 4: CONTRATO SEMÂNTICO — NÍVEL 1 (VERSIONADO)  
    %% \=========================================================================  
    subgraph L4\["Camada 4 (L4) — Contrato Semântico Obrigatório (Nível 1 — até 256 KiB)"\]  
        direction LR  
        L4\_MAN\["manifest.json Único na Raiz\<br/\>Atestado Cruzado: genesis\_id · epoch · seq\_counter\<br/\>prev\_cid Informativo · infra\_hints Passivo"\]  
        L4\_CONT\["content.json (notfeed-content/1)\<br/\>Até 256 Blocos: text · feed · link · identity · page\_ref\<br/\>page\_ref Fixado em master\_ipns · Campo extensions"\]  
        L4\_PRIV\["Degradação Graciosa e Privacidade\<br/\>Regra No Auto-Fetch · Anti-SSRF\<br/\>Exibição Integral sem Nível 2"\]  
        L4\_MAN \--- L4\_CONT \--- L4\_PRIV  
    end

    %% \=========================================================================  
    %% CAMADA 3: NÚCLEO PROTOCOLAR — CINTURA ESTREITA (INVARIANTE)  
    %% \=========================================================================  
    subgraph L3\["Camada 3 (L3) — Núcleo Protocolar e Motor Zero-Trust (Cintura Estreita Invariante)"\]  
        direction TB  
        subgraph L3\_CORE\["Regras Invariantes de Identidade, Ordem e Cadência"\]  
            direction LR  
            L3\_ID\["Identidade e Governança\<br/\>Quórum Offline 2-de-2 (notfeed-auth/2)\<br/\>genesis\_id Imutável · migration\_chain\<br/\>Bypass: Máx 2 Rotações / 7 Dias"\]  
            L3\_ORD\["CID e Ordenação\<br/\>Allowlist: sha2-256 (Padrão) / sha3-512 (Opcional)\<br/\>Árvore Homogênea por Versão\<br/\>Tupla: (epoch, seq\_counter, PageRootCID)"\]  
            L3\_CAD\["Cadência e Anti-Spam\<br/\>Disjuntor 10 min (2 versões \-\> IPNS)\<br/\>Coalescing 2-3s · Teto 10m \+ Folga 7d\<br/\>Janela 10/6h \-\> Cooldown 24h"\]  
        end  
        subgraph L3\_ZT\["Execução em Quarentena e Armazenamento Local"\]  
            direction LR  
            L3\_ENG\["Motor Zero-Trust (Pipeline 10 Passos)\<br/\>Anti-DAG-Bomb: 8 nívs / 256 blcs / 512 visitas\<br/\>Cache Negativo Ghost CIDs · Peer Scoring Local"\]  
            L3\_GC\["GC Add-Before-Drop e Soberania\<br/\>Refcount por genesis\_id (Ignora prev\_cid)\<br/\>Redistribuição: 1 versão / 10 min\<br/\>Consentimento Granular · purge \+ Denylist"\]  
            L3\_ENG \--\> L3\_GC  
        end  
        L3\_ID \--\> L3\_ENG  
        L3\_ORD \--\> L3\_ENG  
        L3\_CAD \--\> L3\_ENG  
    end

    %% \=========================================================================  
    %% CAMADA 2: DESCOBERTA E PLANO DE CONTROLE (INTERCAMBIÁVEL — DUAS PISTAS)  
    %% \=========================================================================  
    subgraph L2\["Camada 2 (L2) — Descoberta e Plano de Controle em Duas Pistas (Transporte 1-de-N)"\]  
        direction LR  
        L2\_FAST\["Rede Rápida (Fast Lane)\<br/\>Relays Nostr (kind: 30078)\<br/\>Piso Monotônico created\_at\<br/\>WebRTC ctrl-sync Lateral"\]  
        L2\_SLOW\["Rede Lenta Determinística (Canonical Lane)\<br/\>IPNS: Amino DHT Global (/ipfs/kad/1.0.0)\<br/\>LAN DHT / mDNS · Delegated Routing HTTP v1\<br/\>master\_ipns: Validity 10 anos \+ Reprovide"\]  
        L2\_DISC\["Descoberta Dinâmica em 3 Camadas\<br/\>1. Diretórios IPNS \+ Nostr (Multi-Curadoria)\<br/\>2. infra\_hints (Fallback Secundário · 3+3)\<br/\>3. Bootstrap Mínimo \+ Perfis de Admissão"\]  
        L2\_FAST \-. "Cura Cruzada (10 min)" .- L2\_SLOW  
    end

    %% \=========================================================================  
    %% CAMADA 1: TRANSPORTE E ARMAZENAMENTO DE BLOCOS (BASE LARGA — NÃO CONFIÁVEL)  
    %% \=========================================================================  
    subgraph L1\["Camada 1 (L1) — Transporte e Armazenamento de Blocos (Produtores Não Confiáveis)"\]  
        direction LR  
        L1\_P2P\["Malha Comunitária P2P\<br/\>Autor (Seeder \#0) · Desktop (Opt-in)\<br/\>Web/PWA (Efêmero)\<br/\>Mobile (Opt-in \+ Wi-Fi \+ Energia)"\]  
        L1\_SRV\["Servidores Comunitários (Node.js \+ Helia)\<br/\>Pinning por Perfil · Circuit Relay v2 Limitado\<br/\>HTTP Path-Based: ?tier=1 · .car · raw"\]  
        L1\_FALL\["Fallbacks e Rede Informal\<br/\>Blossom (SHA-256 Externo no .car)\<br/\>HTTP Estático · Bluetooth / USB\<br/\>Perfis .car A e B (Máx 5 MiB · N1 \-\> N2)"\]  
    end

    %% \=========================================================================  
    %% FLUXOS ENTRE CAMADAS (REGRA DE OURO DAS DEPENDÊNCIAS)  
    %% \=========================================================================  
    L1\_P2P \--\>\|"Blocos Brutos (Não Confiáveis)"\| L3\_ENG  
    L1\_SRV \--\>\|"Blocos / .car / ?tier=1"\| L3\_ENG  
    L1\_FALL \--\>\|"Perfil A / Perfil B Offline"\| L3\_ENG

    L2\_FAST \--\>\|"Candidatos Rápidos (Push)"\| L3\_ENG  
    L2\_SLOW \--\>\|"Candidatos Canônicos (Sequence)"\| L3\_ENG  
    L2\_DISC \--\>\|"Dicas Consultivas de Nós"\| L1\_SRV  
    L2\_DISC \--\>\|"Endereços de Relays / Delegated"\| L2\_FAST

    L3\_CAD \-. "Disjuntor 10 min: Pausa Push \+ Consulta IPNS" .-\> L2\_SLOW  
    L3\_GC \-. "Seeding / Rebroadcast / Reprovide (10 min)" .-\> L1\_P2P

    L3\_GC \--\>\|"Nível 1 Validado e Comitado"\| L4\_MAN  
    L3\_GC \--\>\|"Nível 2 em Quarentena (Sob Demanda)"\| L5\_T2  
    L4\_CONT \--\>\|"Fonte Única de Verdade (Slots)"\| L5\_T2  
    L4\_PRIV \--\>\|"Degradação Graciosa (DEGRADE\_TO\_TIER1)"\| L5\_SANDBOX  
    L4\_CONT \--\>\|"Acionamento Explícito do Usuário"\| L5\_ADAPT

    %% ESTILOS NEUTROS DE ALTO CONTRASTE  
    classDef layerTop fill:\#eef6ff,stroke:\#2b6cb0,stroke-width:1.5px,color:\#1a202c  
    classDef layerSem fill:\#f0fff4,stroke:\#2f855a,stroke-width:1.5px,color:\#1a202c  
    classDef layerCore fill:\#fff5f5,stroke:\#c53030,stroke-width:2px,color:\#1a202c  
    classDef layerCtrl fill:\#fffff0,stroke:\#b7791f,stroke-width:1.5px,color:\#1a202c  
    classDef layerData fill:\#f7fafc,stroke:\#4a5568,stroke-width:1.5px,color:\#1a202c

    class L5\_T2,L5\_MEDIA,L5\_SANDBOX,L5\_ADAPT layerTop  
    class L4\_MAN,L4\_CONT,L4\_PRIV layerSem  
    class L3\_ID,L3\_ORD,L3\_CAD,L3\_ENG,L3\_GC layerCore  
    class L2\_FAST,L2\_SLOW,L2\_DISC layerCtrl  
    class L1\_P2P,L1\_SRV,L1\_FALL layerData

## **3\. Diagrama 2 — Pipeline do Motor Zero-Trust (10 Passos) e Disjuntor de 10 Minutos**

flowchart TD  
    IN\["Entrada de Candidatos (L2 / L1)\<br/\>Nostr · WebRTC ctrl-sync · IPNS · HTTP · .car Perfil B"\]

    P1\["Passo 1 — Coalescing (2 a 3s)\<br/\>Agrupa lote multi-canal e elege maior\<br/\>(epoch, seq\_counter, PageRootCID)\<br/\>Descarta intermediários sem baixar"\]

    P2{"Passo 2 — Contém\<br/\>notfeed-auth/2?"}  
    P2\_CHK{"Quórum 2-de-2 \+\<br/\>migration\_chain válidos?"}  
    P2\_FAIL\["Rejeição Fail-Closed\<br/\>Congela Atualizações \+\<br/\>Alerta Crítico de Raízes"\]  
    P2\_TOMB{"status \= revoked\<br/\>(Tombstone)?"}  
    P2\_DEAD\["Encerramento Irreversível\<br/\>Cessa Seeding e Aceitação"\]  
    P2\_BYP\["Aplica Nova epoch\<br/\>Se dentro de 2 rotações / 7 dias:\<br/\>Fura Disjuntor 10m e Cooldown 24h"\]

    P3{"Passo 3 — genesis\_id na Denylist\<br/\>ou em Cooldown 24h?"}  
    DROP\_SILENT\["Descarte Operacional\<br/\>Mantém Último Cache Válido"\]

    P4{"Passo 4 — Origem na Rede Rápida\<br/\>(Nostr / WebRTC)?"}  
    P4\_OPEN{"Disjuntor 10m já fechado\<br/\>para genesis\_id?"}  
    P4\_CNT{"2ª versão distinta em\<br/\>menos de 10 minutos?"}  
    P4\_TRIP\["Dispara Disjuntor de 10 min\<br/\>Fecha Push da Rede Rápida (10 min)\<br/\>Consulta Direta ao IPNS (Rede Lenta)"\]  
    P4\_MONO{"IPNS retornou tupla\<br/\>maior que local?"}  
    P4\_LAG\["IPNS em Atraso (Lag)\<br/\>Recusa Rollback · Mantém Versão Local\<br/\>Agenda Rechecagem após 10 min"\]

    P5{"Passo 5 — Assinatura op\_key,\<br/\>Allowlist CID (sha2-256 / sha3-512)\<br/\>e Tupla Inédita Superior?"}

    P6{"Passo 6 — Teto Absoluto\<br/\>(epoch\_started\_at em ticks 10m)"}  
    P6\_SKEW\["QUARANTINE\_VISUAL\<br/\>Alerta de Relógio Desregulado\<br/\>(Dentro da Folga de 7 Dias)"\]

    P7{"Passo 7 — Janela Anti-Spam\<br/\>(Relógio Monotônico Local)\<br/\>11ª versão inédita em 6h?"}  
    P7\_LOCK\["Ativa Bloqueio Operacional 24h\<br/\>Congela Pin · Seeding · Rebroadcast · N2"\]

    P8{"Passo 8 — Teto Relativo Dinâmico\<br/\>Salto excede 10 \+ ticks desde\<br/\>last\_received\_local?"}  
    P8\_QUAR\["QUARANTINE\_VISUAL\<br/\>Exige Confirmação Manual\<br/\>(Mantém Cache Anterior Intacto)"\]

    P9\["Passo 9 — Quarentena de Nível 1 (L1 \-\> L3)\<br/\>Cascata: Cache \-\> P2P \-\> Helia \-\> Blossom \-\> HTTP \-\> infra\_hints\<br/\>Cache Negativo \+ Backoff p/ Ghost CIDs\<br/\>Audita: Hash Homogêneo · Anti-DAG-Bomb · 256 KiB\<br/\>manifest.seq\_counter · Atestado Cruzado · content.json"\]  
    P9\_OK{"Nível 1 100% Válido?"}

    REJECT\["REJECT Integral\<br/\>Limpa Quarentena \+\<br/\>Penalidade de Peer Scoring"\]

    P10\["Passo 10 — Commit Atômico (L3 \-\> L4)\<br/\>GC Add-Before-Drop sob genesis\_id (Ignora prev\_cid)\<br/\>Atualiza last\_received\_local\<br/\>Redistribuição Limitada: 1 versão / 10 min"\]

    N2\_DEC{"Baixar Nível 2 (theme/)\<br/\>sob Demanda?"}  
    N2\_SAN{"Sanitização Nível 2:\<br/\>HTML/CSS Fechado · Zero JS/SVG\<br/\>AVIF/WebP até 2048px/4MP · Orçamento OK?"}  
    DEG\["DEGRADE\_TO\_TIER1\<br/\>Descarta theme/ sem Penalizar Peer\<br/\>Exibe Nível 1 com Estilo Nativo \+ Aviso"\]  
    COMMIT\["COMMIT Completo\<br/\>Exibe Nível 1 \+ Nível 2 em Sandbox sem IPC"\]

    %% FLUXO PRINCIPAL  
    IN \--\> P1 \--\> P2  
    P2 \--\>\|"Sim"\| P2\_CHK  
    P2 \--\>\|"Não"\| P3

    P2\_CHK \--\>\|"Não (1-de-2 ou cadeia quebrada)"\| P2\_FAIL  
    P2\_CHK \--\>\|"Sim"\| P2\_TOMB  
    P2\_TOMB \--\>\|"Sim"\| P2\_DEAD  
    P2\_TOMB \--\>\|"Não (active)"\| P2\_BYP \--\> P3

    P3 \--\>\|"Sim"\| DROP\_SILENT  
    P3 \--\>\|"Não"\| P4

    P4 \--\>\|"Não (IPNS / .car)"\| P5  
    P4 \--\>\|"Sim"\| P4\_OPEN  
    P4\_OPEN \--\>\|"Sim"\| DROP\_SILENT  
    P4\_OPEN \--\>\|"Não"\| P4\_CNT  
    P4\_CNT \--\>\|"Não (1ª versão)"\| P5  
    P4\_CNT \--\>\|"Sim (Rajada / Replay)"\| P4\_TRIP \--\> P4\_MONO  
    P4\_MONO \--\>\|"Sim (Salto Canônico)"\| P5  
    P4\_MONO \--\>\|"Não (Menor/Igual)"\| P4\_LAG

    P5 \--\>\|"Não (Inválido ou Duplicado)"\| REJECT  
    P5 \--\>\|"Sim"\| P6

    P6 \--\>\|"Acima da Folga de 7 Dias"\| REJECT  
    P6 \--\>\|"Entre Estrito e Folga 7d"\| P6\_SKEW  
    P6 \--\>\|"Dentro do Limite"\| P7

    P7 \--\>\|"Sim (11ª em 6h)"\| P7\_LOCK  
    P7 \--\>\|"Não (1 a 10 em 6h)"\| P8

    P8 \--\>\|"Sim"\| P8\_QUAR  
    P8 \--\>\|"Não"\| P9

    P9 \--\> P9\_OK  
    P9\_OK \--\>\|"Não"\| REJECT  
    P9\_OK \--\>\|"Sim"\| P10

    P10 \--\> N2\_DEC  
    N2\_DEC \--\>\|"Não (Apenas N1 / Econômico)"\| COMMIT  
    N2\_DEC \--\>\|"Sim"\| N2\_SAN  
    N2\_SAN \--\>\|"Violação Visual L5"\| DEG  
    N2\_SAN \--\>\|"Falha de Hash / DAG-Bomb"\| REJECT  
    N2\_SAN \--\>\|"Válido"\| COMMIT

    %% ESTILOS DOS DESFECHOS  
    classDef ok fill:\#e6fffa,stroke:\#2c7a7b,stroke-width:2px,color:\#1a202c  
    classDef warn fill:\#fefcbf,stroke:\#b7791f,stroke-width:2px,color:\#1a202c  
    classDef err fill:\#fed7d7,stroke:\#c53030,stroke-width:2px,color:\#1a202c  
    classDef neutral fill:\#edf2f7,stroke:\#4a5568,stroke-width:1.5px,color:\#1a202c

    class COMMIT,P10,P2\_BYP ok  
    class P6\_SKEW,P8\_QUAR,DEG,P4\_TRIP,P4\_LAG,P7\_LOCK warn  
    class REJECT,P2\_FAIL,P2\_DEAD err  
    class DROP\_SILENT neutral

## **4\. Diagrama 3 — Governança Offline 2-de-2, Transporte 1-de-N e Continuidade de Identidade**

flowchart LR  
    subgraph OFFLINE\["Máquina Offline do Autor — Custódia Fria (Quórum 2-de-2)"\]  
        direction TB  
        SEED\["Custódia Raiz\<br/\>Padrão: 1 Seed BIP-39 (HKDF-SHA512)\<br/\>Alta Custódia: 2 Seeds Isoladas"\]  
        MN\["master\_nostr\<br/\>(secp256k1 · Fria)"\]  
        MI\["master\_ipns\<br/\>(Ed25519 · Fria)"\]  
        AUTH\["notfeed-auth/2 Canônico\<br/\>epoch · epoch\_started\_at · status\<br/\>op\_nostr · op\_ipns\<br/\>migration \+ migration\_chain\<br/\>Co-assinado Localmente (2-de-2)"\]  
        SEED \--\> MN \--\> AUTH  
        SEED \--\> MI \--\> AUTH  
    end

    subgraph NET\["Transporte Assíncrono na Rede (1-de-N — Sem Acoplamento de Disponibilidade)"\]  
        direction TB  
        CH\_N\["Rede Rápida: Nostr\<br/\>kind: 30078 sob master\_nostr"\]  
        CH\_I\["Rede Lenta: IPNS (Amino DHT)\<br/\>Sequence \= epoch sob master\_ipns\<br/\>Validity 10 anos \+ Reprovide"\]  
        CH\_O\["Canais Ortogonais\<br/\>WebRTC ctrl-sync\<br/\>.car Perfil B (Bloco 0 Offline)"\]  
    end

    subgraph OP\["Dispositivo Diário (Quente)"\]  
        direction TB  
        OPK\["Chaves Operacionais da Época\<br/\>op\_nostr \+ op\_ipns\<br/\>Assinam seq\_counter \+ PageRootCID"\]  
    end

    subgraph READER\["Verificação Local no Leitor (Motor Zero-Trust — L3)"\]  
        direction TB  
        VER{"Co-assinatura 2-de-2\<br/\>+ migration\_chain\<br/\>válidas?"}  
        V\_OK\["Linhagem Validada\<br/\>Aceita Rotação / Migração / Tombstone"\]  
        V\_ERR\["Tentativa 1-de-2 Rejeitada\<br/\>Fail-Closed \+ Alerta Crítico"\]  
        GEN\["Chave Perpétua: genesis\_id\<br/\>SHA-512 da Tupla Fundadora\<br/\>(master\_nostr\_0, master\_ipns\_0, d)\<br/\>Imutável em Migrações e Troca de Hash"\]  
        STATE\["Estado Local Indexado por genesis\_id\<br/\>GC Refcount · Anti-Rollback\<br/\>Janela 6h/24h · Orçamento 2/7d · Denylist"\]  
        LINKS\["Links Externos (page\_ref em L4)\<br/\>Dica IPNS Fixada em master\_ipns\<br/\>Sobrevive a Rotações de op\_ipns"\]

        VER \--\>\|"Sim (2-de-2)"\| V\_OK \--\> GEN \--\> STATE  
        VER \--\>\|"Não (1-de-2)"\| V\_ERR  
        GEN \--- LINKS  
    end

    AUTH \--\>\|"Espelhamento Assíncrono"\| CH\_N  
    AUTH \--\>\|"Espelhamento Assíncrono"\| CH\_I  
    AUTH \--\>\|"Espelhamento Assíncrono"\| CH\_O  
    AUTH \-. "Delega Mandato da Época" .-\> OPK

    CH\_N \--\>\|"Basta 1 Canal Vivo"\| VER  
    CH\_I \--\>\|"Basta 1 Canal Vivo"\| VER  
    CH\_O \--\>\|"Basta 1 Canal Vivo"\| VER  
    OPK \--\>\|"Ponteiros Operacionais"\| STATE

    classDef cold fill:\#edf2f7,stroke:\#2d3748,stroke-width:2px,color:\#1a202c  
    classDef net fill:\#fffff0,stroke:\#b7791f,stroke-width:1.5px,color:\#1a202c  
    classDef hot fill:\#fff5f5,stroke:\#c53030,stroke-width:1.5px,color:\#1a202c  
    classDef verify fill:\#e6fffa,stroke:\#2c7a7b,stroke-width:2px,color:\#1a202c  
    classDef fail fill:\#fed7d7,stroke:\#c53030,stroke-width:2px,color:\#1a202c

    class SEED,MN,MI,AUTH cold  
    class CH\_N,CH\_I,CH\_O net  
    class OPK hot  
    class V\_OK,GEN,STATE,LINKS verify  
    class V\_ERR fail

## **5\. Convenções Visuais dos Diagramas**

> * **Linhas sólidas (--\>):** fluxo direto de dados, validação obrigatória ou dependência estrutural entre camadas e etapas do pipeline.  
> * **Linhas tracejadas (-.-\>):** ações de controle assíncronas, delegação de mandato, cura cruzada sob cadência de 10 minutos ou acionamento do Disjuntor da Rede Rápida.  
> * **Semântica de cores:**  
  * **Verde / Ciano:** desfechos aceitos (COMMIT), validações aprovadas e invariantes perpétuas (genesis\_id).  
  * **Âmbar / Amarelo:** desvios protetivos sem corrupção criptográfica (QUARANTINE\_VISUAL, DEGRADE\_TO\_TIER1, disparo do Disjuntor de 10 minutos, atraso de propagação do IPNS e bloqueio operacional de 24 horas).  
  * **Vermelho:** rejeições duras (REJECT), falhas *fail-closed* (tentativa 1-de-2) e encerramentos irreversíveis (*tombstone*).

Com os três diagramas Mermaid definitivos fechados nesta Parte 10, a série encerra-se na **Parte 11** com o **Checklist Mestre de Conformidade Arquitetural (v1.1.1)** unificando todos os critérios de verificação das Partes 1 a 9\.

---

# **Parte 11 de 11 — Checklist Mestre de Conformidade Arquitetural (v1.1.1)**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada — Encerramento da Série)  
> * **Documento:** 11-checklist-mestre-de-conformidade.md  
> * **Camadas Cobertas:** Verificação Integral de L1 a L5, Segurança (*Red Team*) e Perfis Operacionais  
> * **Status:** Normativo — Critério Oficial de Auditoria e Aceitação  
> * **Escopo:** Lista unificada de verificação de conformidade das Partes 1 a 10, matriz de aplicabilidade por perfil de implementação e tabela de conferência rápida de todas as constantes e orçamentos normativos da v1.1.1.

## **1\. Critérios de Conformidade e Uso em Auditoria**

Uma implementação (aplicativo publicador, cliente leitor Desktop/Web/Mobile ou servidor comunitário Node.js \+ Helia) só **DEVE** declarar conformidade com a **Arquitetura de Distribuição de Páginas notfeed v1.1.1** quando satisfizer integralmente todos os itens aplicáveis ao seu perfil marcados como obrigatórios (**DEVE** / **PROIBIDO**).

> * **Regra de rejeição em auditoria:** o descumprimento de qualquer item de segurança da Camada 3, de isolamento da Camada 5 ou de privacidade passiva (*No Auto-Fetch* e fallback de infra\_hints) caracteriza **não conformidade crítica**.  
> * **Rastreabilidade:** cada bloco abaixo referencia explicitamente as Partes 1 a 10 que fundamentam cada exigência.

## **2\. Fronteiras Estruturais e Modelo em 5 Camadas (Ref. Parte 1 e Parte 10\)**

> * \[ \] **C0.1 — Separação entre redes do ecossistema:** a implementação mantém a rede de páginas estáticas completamente isolada de tráfego de alta frequência (notificações e posts ficam fora do núcleo L1–L3, acoplando-se no futuro apenas via extensions em L4 e adaptadores em L5).  
> * \[ \] **C0.2 — Isolamento superior (L4–L5):** o processamento semântico (L4) e a renderização (L5) não dependem da origem de transporte (Nostr, IPNS, WebRTC, HTTP estático ou .car offline).  
> * \[ \] **C0.3 — Desconfiança inferior (L1–L2):** nenhum bloco ou ponteiro vindo de L1 ou L2 é aceito sem atravessar integralmente o Motor Zero-Trust da Camada 3 em quarentena.  
> * \[ \] **C0.4 — Substituibilidade de transporte e DHT:** o acoplamento entre L2 e L3 permite adicionar novos canais de descoberta ou uma DHT comunitária paralela futura sem modificar genesis\_id, quórum 2-de-2, seq\_counter ou formato das páginas.

## **3\. Camada 1 (L1) — Plano de Dados, Topologia e .car (Ref. Parte 2\)**

> * \[ \] **C1.1 — Autossuficiência do autor (*Seeder \#0*):** o aplicativo publicador distribui os blocos da página diretamente a partir do dispositivo do autor sem exigir contratação de servidor ou *pinning* prévio.  
> * \[ \] **C1.2 — Proteção ao usuário Mobile:** clientes Mobile mantêm *seeding* e retransmissão P2P desativados por padrão; a ativação exige opt-in explícito e é suspensa automaticamente fora de Wi-Fi ou sem alimentação de energia.  
> * \[ \] **C1.3 — Servidores comunitários (Node.js \+ Helia):** aplicam limites rígidos no Circuit Relay v2 (banda, duração e reservas), respeitam seu perfil declarado de admissão de *pinning* e expõem entrega HTTP *path-based* em quatro modalidades (.car completo, Nível 1 prioritário ?tier=1, subárvore Nível 2 e blocos individuais *raw*).  
> * \[ \] **C1.4 — Perfis .car A e B:** snapshots seguem estritamente o Perfil A (page.car, sem Bloco 0\) ou Perfil B (bundle.notfeed.car, com Bloco 0 contendo notfeed-auth/2 e ponteiros assinados autoautenticáveis).  
> * \[ \] **C1.5 — Ordenação determinística em .car:** os blocos são serializados estritamente na sequência **Bloco 0 (se Perfil B) → Nível 1 (PageRootCID, manifest.json, content.json) → Nível 2 (theme/)**, sem blocos órfãos.  
> * \[ \] **C1.6 — Limite rígido de transporte:** qualquer download ou importação offline de arquivo .car que exceda **5 MiB** é abortado imediatamente na Camada 1\.  
> * \[ \] **C1.7 — Desacoplamento do hash Blossom:** o hash SHA-256 usado pelo transporte Blossom sobre o .car externo é mantido independente do algoritmo interno da árvore IPLD (sha2-256 ou sha3-512), permitindo hospedar páginas sha3-512 em servidores Blossom padrão.  
> * \[ \] **C1.8 — Cascata de leitura e privacidade:** a busca de blocos respeita a ordem **Cache local → Malha P2P/WebRTC → Servidores Comunitários (priorizando Nível 1 sob gargalo e blocos *raw* em atualizações incrementais) → Blossom → HTTP estático → infra\_hints apenas como último fallback**.  
> * \[ \] **C1.9 — Controles operacionais em L1:** a Camada 1 acata a disciplina de **1 redistribuição a cada 10 minutos por genesis\_id**, o congelamento operacional de **24 horas** e o cache negativo com *backoff* exponencial contra *Ghost CIDs*.

## **4\. Camada 2 (L2) — Plano de Controle em Duas Pistas e Descoberta (Ref. Parte 3\)**

> * \[ \] **C2.1 — Plano de controle em duas pistas complementares:** **Nostr \+ WebRTC *ctrl-sync*** (Rede Rápida) e **IPNS sobre Amino DHT global (/ipfs/kad/1.0.0) \+ LAN DHT (/ipfs/lan/kad/1.0.0) / mDNS** (Rede Lenta Determinística) operam como componentes complementares de mesmo nível, com transporte assíncrono 1-de-N sem dependência simultânea de disponibilidade.  
> * \[ \] **C2.2 — Piso monotônico de created\_at no Nostr:** o publicador assegura created\_at estritamente superior ao maior valor observado nos relays para aquela página; o leitor ignora created\_at na eleição da versão vencedora.  
> * \[ \] **C2.3 — Delegated Routing HTTP v1 para clientes leves:** clientes Web/PWA e Mobile não operam como servidores Kademlia na Amino DHT, resolvendo registros IPNS por Delegated Routing HTTP v1 via servidores comunitários (ou endpoints compatíveis em emergência).  
> * \[ \] **C2.4 — Sobrevivência do master\_ipns frio:** registros IPNS de master\_ipns usam Sequence \= epoch e validade estendida (referência de **10 anos**); Desktops em modo colaborativo consentido e servidores comunitários realizam ***reprovide*** **periódico dos bytes já assinados** sem acesso à chave privada, tratando obsolescência apenas por epoch superior.  
> * \[ \] **C2.5 — Resposta de L2 ao Disjuntor de 10 minutos:** ao comando da Camada 3, a Camada 2 suspende imediatamente entregas *push* da Rede Rápida por 10 minutos para o genesis\_id afetado e dispara consulta determinística ao IPNS (mantendo passagem livre para notfeed-auth/2 dentro do orçamento de governança).  
> * \[ \] **C2.6 — Cura cruzada disciplinada:** a retransmissão entre pistas para curar relays ou canais atrasados respeita estritamente o limite de **1 redistribuição a cada 10 minutos por genesis\_id** e o congelamento operacional de 24 horas.  
> * \[ \] **C2.7 — Descoberta dinâmica multi-curada:** o aplicativo suporta múltiplos diretórios comunitários independentes (IPNS \+ Nostr) configuráveis pelo usuário, executa sondagem local de saúde/latência e trata diretórios como estritamente consultivos (zero autoridade criptográfica).  
> * \[ \] **C2.8 — Perfis de admissão de *pinning*:** servidores comunitários anunciam explicitamente seu perfil no diretório (Público com cota e prioridade de Nível 1, Comunitário por *Web of Trust*, Privado/Allowlist ou Somente Relay/Bootstrap/Delegated Routing).  
> * \[ \] **C2.9 — Guardrails de infra\_hints:** entradas declaradas no manifesto atuam estritamente como **fallback secundário**, permanecem isoladas ao escopo daquela página (nunca promovidas ao pool global), obedecem ao teto de **3 relays e 3 nós** e rejeitam endereços locais, *loopback* ou redes privadas.  
> * \[ \] **C2.10 — Mitigação anti-*Eclipse*:** a resolução combina escala global da Amino DHT, consultas por caminhos disjuntos (em nós diretos), cruzamento oportunista via servidores HTTP de diretórios, WebRTC *ctrl-sync* e reporte de divergência de frescor ao *peer scoring* de L3.

## **5\. Camada 3 (L3) — Núcleo Protocolar e Motor Zero-Trust (Ref. Partes 4, 5 e 6\)**

### **5.1 Identidade, Quórum 2-de-2 e Linhagem Perpétua (Parte 4\)**

> * \[ \] **C3.1 — Separação em dois níveis:** chaves mestras frias (master\_nostr em secp256k1 e master\_ipns em Ed25519) nunca assinam atualizações diárias nem permanecem residentes nos dispositivos operacionais; apenas op\_nostr e op\_ipns da epoch ativa assinam versões cotidianas.  
> * \[ \] **C3.2 — Derivação e perfis de custódia:** derivação determinística via HKDF-SHA512 com separação explícita de domínio; leitores validam identidades de forma transparente tanto para o perfil padrão (1 *seed* BIP-39) quanto para o perfil opcional de alta custódia (2 *seeds* fisicamente isoladas).  
> * \[ \] **C3.3 — Quórum criptográfico offline 2-de-2 (*fail-closed*):** todo notfeed-auth/2 exige co-assinatura válida de master\_nostr e master\_ipns sobre o mesmo payload canônico (transportável de forma 1-de-N); tentativas unilaterais 1-de-2 são rejeitadas com congelamento de atualizações automáticas e alerta crítico de divergência de raízes.  
> * \[ \] **C3.4 — Migração planejada e *tombstone*:** migrações de chaves mestras exigem co-assinatura 2-de-2 das raízes vigentes e prova de posse (*proof of possession*) da chave substituta; o estado status \= revoked (*tombstone*) é irreversível e encerra definitivamente aceitação e *seeding*.  
> * \[ \] **C3.5 — genesis\_id imutável e migration\_chain:** o genesis\_id (SHA-512 da tupla fundadora original) permanece inalterado durante toda a vida da página e serve de chave primária exclusiva no armazenamento local; notfeed-auth/2 embute migration\_chain completa permitindo validação offline de múltiplas migrações sucessivas em uma única leitura.

### **5.2 Agilidade de CID, Ordenação, Disjuntor e Anti-Spam (Parte 5\)**

> * \[ \] **C3.6 — Allowlist fechada de CIDs e homogeneidade:** o Motor Zero-Trust aceita exclusivamente CIDv1 com **sha2-256 (padrão)** ou **sha3-512 (opcional)** antes de iniciar downloads, exige homogeneidade estrita de algoritmo em toda a árvore sob um PageRootCID e preserva o genesis\_id imutável em trocas de hash entre versões.  
> * \[ \] **C3.7 — Ordenação determinística por seq\_counter:** o mesmo inteiro positivo simples (1 a 4.294.967.295) figura no manifesto, Nostr, IPNS e .car; a versão vencedora é eleita exclusivamente pela tupla lexicográfica **(epoch, seq\_counter, PageRootCID)**, ignorando created\_at e datas de validade, garantindo proteção absoluta contra *rollback*.  
> * \[ \] **C3.8 — Disciplina de 10 minutos (publicador e clientes):** o aplicativo publicador oferece rascunho local ilimitado e bloqueia envios operacionais consecutivos em menos de **10 minutos (600 s)**; clientes emissores aplicam igualmente o teto de **1 redistribuição a cada 10 minutos por genesis\_id**.  
> * \[ \] **C3.9 — Disjuntor da Rede Rápida (10 minutos):** ao receber uma **2ª versão válida distinta em menos de 10 minutos** pela Rede Rápida para o mesmo genesis\_id, o cliente pausa o *push* da pista rápida por 10 minutos e consulta diretamente o IPNS; sob eventual atraso de propagação do IPNS, recusa *rollback*, mantém a versão superior local e agenda rechecagem ao fim dos 10 minutos.  
> * \[ \] **C3.10 — Consolidação em lote (*coalescing*):** agrupa candidatos multi-canal em microjanela de **2 a 3 segundos**, seleciona apenas a maior tupla válida, descarta intermediários sem baixá-los e aplica isenção na carga inicial (seq\_counter local igual a zero), neutralizando *Batch Replay DoS*.  
> * \[ \] **C3.11 — Tetos físicos de ticks de 10 minutos e folga de *clock skew*:**  
  * Teto absoluto (epoch\_started\_at): aplica **REJECT** acima de 10 \+ ticks \+ 1.008 ticks (7 dias) e **QUARANTINE\_VISUAL** com alerta de relógio entre o limite estrito e a folga de 7 dias;  
  * Teto relativo (last\_received\_local): aplica **QUARANTINE\_VISUAL** com confirmação manual acima de 10 \+ ticks em leituras recorrentes na mesma época;  
  * Diferenças temporais negativas por recuo de relógio são limitadas a zero.  
> * \[ \] **C3.12 — Macro-proteção anti-spam (10 em 6h → 24h):** conta apenas versões válidas inéditas e superiores no relógio monotônico local (jamais *rebroadcasts* repetidos); a **11ª atualização em 6 horas** ativa **bloqueio operacional de 24 horas** sobre o genesis\_id.  
> * \[ \] **C3.13 — Orçamento de AUTHORITY\_BYPASS (2 em 7 dias):** eventos notfeed-auth/2 válidos furam imediatamente pausas de 10 minutos do disjuntor e bloqueios de 24 horas até o máximo de **2 rotações de epoch em janela deslizante de 7 dias** por genesis\_id; da 3ª em diante, o privilégio de limpeza é suspenso.  
> * \[ \] **C3.14 — Mitigação de *Ghost CIDs*:** CIDs irrecuperáveis entram em cache negativo temporário com *backoff* exponencial e contabilizam contra a cota local de falhas de resolução por genesis\_id.

### **5.3 Pipeline em Quarentena, Anti-DAG-Bomb, GC e Soberania Local (Parte 6\)**

> * \[ \] **C3.15 — Quarentena isolada e pipeline de 10 passos:** toda validação ocorre em quarentena estritamente segregada, seguindo a ordem normativa de 10 passos e encerrando exclusivamente em **COMMIT**, **QUARANTINE\_VISUAL**, **DEGRADE\_TO\_TIER1** ou **REJECT** (com limpeza integral da quarentena em falhas ou abortos).  
> * \[ \] **C3.16 — Separação de falhas (Nível 1 vs. Nível 2):** falhas criptográficas, de transporte ou do Nível 1 disparam REJECT integral e penalidade severa de *peer scoring*; violações exclusivamente visuais ou de mídia no Nível 2 disparam DEGRADE\_TO\_TIER1 sem penalizar o par transportador.  
> * \[ \] **C3.17 — Limites rígidos anti-DAG-Bomb:** rejeição imediata ao exceder **8 níveis** de profundidade, **256 blocos únicos**, **512 visitas** de travessia, **4,5 MiB** lógicos ou ao detectar qualquer bloco órfão (fora o Bloco 0 no Perfil B).  
> * \[ \] **C3.18 — *Peer scoring* local e privado:** penaliza corrupção de hash, DAG-Bombs, *Ghost CIDs*, rajadas recorrentes e divergência de frescor (anti-*Eclipse*), com decaimento gradual para falhas leves.  
> * \[ \] **C3.19 — GC atômico *Add-Before-Drop* imune a prev\_cid:** todas as referências são indexadas por genesis\_id imutável; commits registram novos *refcounts* antes de liberar a versão anterior (garantindo compartilhamento estrutural e recolhimento limpo em trocas de hash); prev\_cid **nunca** é baixado nem retido pelo GC.  
> * \[ \] **C3.20 — Soberania local (purge e *denylist*):** visitas efêmeras não fazem *seeding* por padrão; o comando **purge** elimina imediatamente blocos com *refcount* zero, interrompe toda atividade de rede da página e grava o genesis\_id na *denylist* local consultada no Passo 3 do pipeline.

## **6\. Camada 4 (L4) — Contrato Semântico e Nível 1 (Ref. Parte 7\)**

> * \[ \] **C4.1 — Manifesto único na raiz (manifest.json):** existe uma única vez diretamente sob PageRootCID (nunca duplicado em theme/), contendo versão do esquema, d, atestado cruzado (genesis\_id, master\_nostr, master\_ipns, epoch, seq\_counter), prev\_cid informativo e infra\_hints opcional.  
> * \[ \] **C4.2 — Conferência integral do atestado cruzado:** o Motor Zero-Trust rejeita (REJECT) qualquer página cujo manifest.json divirja em genesis\_id, epoch, seq\_counter ou identidade vigente frente ao ponteiro de controle e ao notfeed-auth/2.  
> * \[ \] **C4.3 — Contrato content.json (notfeed-content/1):** atua como fonte única de verdade semântica em texto puro UTF-8, aceita no máximo **256 blocos** com id único restritos aos cinco tipos normativos (text, feed, link, identity, page\_ref) e ignora silenciosamente chaves desconhecidas em extensions (compatibilidade futura).  
> * \[ \] **C4.4 — Longevidade de page\_ref:** toda dica IPNS em blocos page\_ref referencia exclusivamente **master\_ipns** (jamais op\_ipns efêmero).  
> * \[ \] **C4.5 — Destinos seguros e anti-SSRF:** esquemas permitidos limitam-se a https, gemini, rss, atom e nostr; esquemas executáveis/locais (javascript:, data:, file:, blob:, vbscript:) e endereços privados, localhost, *loopback* ou metadados de nuvem são rejeitados.  
> * \[ \] **C4.6 — Privacidade passiva (*No Auto-Fetch*):** abrir, sincronizar ou manter em cache uma página **nunca** dispara requisições automáticas para feeds, links, perfis ou page\_ref declarados no content.json; toda conexão externa exige ação explícita do usuário.  
> * \[ \] **C4.7 — Orçamento e degradação graciosa do Nível 1:** o tamanho combinado de manifest.json \+ content.json respeita o limite rígido de **256 KiB** (aviso no editor acima de **32 KiB**), e o cliente renderiza integralmente o Nível 1 com estilo nativo seguro na ausência ou descarte do Nível 2\.

## **7\. Camada 5 (L5) — Apresentação Segura, Mídia e Isolamento (Ref. Parte 8\)**

> * \[ \] **C5.1 — Subárvore opcional theme/:** aceita exclusivamente theme/index.html, theme/style.css opcional (0 bytes quando usa o estilo padrão do app) e imagens permitidas em theme/media/; qualquer arquivo arbitrário ou manifesto duplicado aciona DEGRADE\_TO\_TIER1.  
> * \[ \] **C5.2 — Slots anti-spoofing (data-nf-block):** blocos acionáveis e destinos externos são injetados exclusivamente pelo aplicativo a partir do content.json validado; âncoras \<a\> no HTML aceitam apenas fragmentos internos da própria página; blocos do content.json sem *slot* são exibidos automaticamente em rodapé padrão seguro.  
> * \[ \] **C5.3 — Allowlist fechada de HTML5:** proibição absoluta de JavaScript, \<script\>, manipuladores on\*, \<iframe\>, \<object\>, \<embed\>, formulários, \<meta\>/\<base\>/\<link\> externos, atributos/blocos style inline e \<svg\>.  
> * \[ \] **C5.4 — Allowlist fechada de CSS:** proibição total de @import, fontes remotas, URLs externas ou data:; admite apenas referências relativas a imagens validadas em theme/media/ e restringe filtros/animações abusivos para GPU e sobreposição do cromo (*UI redressing*).  
> * \[ \] **C5.5 — Proibição absoluta de SVG:** nenhuma forma de SVG (arquivo .svg, tag inline ou image/svg+xml) é aceita em qualquer camada da página.  
> * \[ \] **C5.6 — Política estrita de mídia (AVIF e WebP estáticos):** aceita exclusivamente **AVIF estático** e **WebP estático** (quadro único), verificados por *magic bytes* e cabeçalho real, com checagem **pré-alocação de memória** limitando a **2048 px por eixo** e **4 MP totais**, máximo de **24 imagens**, **512 KiB/imagem**, **4 MiB totais** e remoção obrigatória de EXIF/XMP na publicação.  
> * \[ \] **C5.7 — Isolamento de renderização sem IPC:** o Nível 2 executa em *sandbox* de origem opaca sem acesso a IPC, sistema de arquivos, chaves criptográficas ou rede; o cromo de segurança (genesis\_id, alertas de quarentena, aviso de DEGRADE\_TO\_TIER1 e protocolo real de destinos) é renderizado fora do alcance da página.  
> * \[ \] **C5.8 — Adaptadores externos sob consentimento:** adaptadores de consumo (rss, atom, https, gemini, nostr e futura rede de posts) só iniciam rede mediante clique ou inscrição explícita do usuário.

## **8\. Matriz de Aplicabilidade por Perfil de Implementação**

A matriz indica quais blocos de requisitos são obrigatórios (**OBRIG.**), opcionais (**OPC.**) ou não aplicáveis (**N/A**) conforme o papel de cada software no ecossistema notfeed:

| Bloco de Requisitos | App Publicador | Cliente Desktop | Cliente Web / PWA | Cliente Mobile | Servidor Comunitário (Node.js \+ Helia) |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **C0 (5 Camadas e Fronteiras)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. | OBRIG. |
| **C1.1 (*Seeder \#0* / Publicação)** | OBRIG. | OPC. *(se publicar)* | OPC. *(efêmero)* | N/A *(salvo opt-in)* | N/A |
| **C1.2–C1.9 (Transporte, .car, Cascata)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(Mobile condicional)* | OBRIG. *(Relay v2 \+ HTTP path-based)* |
| **C2.1–C2.2 (Duas Pistas \+ Piso created\_at)** | OBRIG. *(emite piso)* | OBRIG. | OBRIG. | OBRIG. | OBRIG. |
| **C2.3 (Delegated Routing HTTP v1)** | OPC. | OPC. | **OBRIG.** | **OBRIG.** | **OBRIG.** *(servidor delegado)* |
| **C2.4 (*Reprovide* de master\_ipns)** | OBRIG. *(Validity 10a)* | OBRIG. *(opt-in)* | N/A | N/A | **OBRIG.** |
| **C2.5–C2.10 (Disjuntor, Cura, Diretórios, infra\_hints)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(anuncia perfil de admissão)* |
| **C3.1–C3.5 (Chaves 2 Níveis, Quórum 2-de-2, genesis\_id)** | OBRIG. *(gera offline)* | OBRIG. *(valida)* | OBRIG. *(valida)* | OBRIG. *(valida)* | OBRIG. *(valida)* |
| **C3.6–C3.14 (CID, seq\_counter, 10m/6h/24h, Bypass 2/7d)** | OBRIG. *(trava 10m \+ rascunho)* | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(enforça 10/6h → 24h)* |
| **C3.15–C3.20 (Quarentena, DAG-Bomb, GC, purge)** | OBRIG. | OBRIG. | OBRIG. | OBRIG. | OBRIG. |
| **C4 (Nível 1, manifest.json, content.json, *No Auto-Fetch*)** | OBRIG. *(gera e valida)* | OBRIG. | OBRIG. | OBRIG. | OBRIG. *(valida N1 antes de pinar)* |
| **C5 (Nível 2, *Slots*, HTML/CSS, AVIF/WebP, Sandbox)** | OBRIG. *(remove EXIF \+ valida)* | OBRIG. | OBRIG. | OBRIG. | OPC. *(valida orçamento/mídia ao pinar N2)* |

## **9\. Tabela de Conferência Rápida — Constantes e Orçamentos (v1.1.1)**

| Parâmetro Normativo | Valor Exato na v1.1.1 | Referência |
| :---- | :---- | :---- |
| **Allowlist de *Multihash* (CIDv1)** | sha2-256 (padrão) e sha3-512 (opcional) — homogêneo por versão | Parte 5 |
| **Espaço de seq\_counter** | Inteiro positivo de 32 bits (1 a 4.294.967.295), reiniciado por epoch | Parte 5 |
| **Tupla de ordenação exclusiva** | (epoch, seq\_counter, PageRootCID) | Parte 5 |
| **Cadência base (TICK\_SECONDS)** | 600 segundos (**10 minutos**) — horizonte teórico \~81.660 anos | Parte 5 |
| **Disjuntor da Rede Rápida** | 2 versões distintas em menos de 10 min → pausa 10 min \+ consulta IPNS | Partes 3 e 5 |
| **Microjanela de *Coalescing*** | 2 a 3 segundos (+ isenção na carga inicial) | Partes 5 e 6 |
| **Folga mínima de saltos (BASE\_FLOOR)** | 10 versões | Parte 5 |
| **Folga de *Clock Skew* no teto absoluto** | 7 dias (1.008 ticks de 10 min) | Parte 5 |
| **Janela Anti-Spam → Cooldown** | Máximo 10 versões inéditas em 6 horas (21.600 s) → bloqueio de 24 horas (86.400 s) | Parte 5 |
| **Orçamento AUTHORITY\_BYPASS** | Máximo 2 rotações de epoch por janela deslizante de 7 dias por genesis\_id | Partes 4 e 5 |
| **Validade de master\_ipns frio** | Referência de 10 anos \+ *reprovide* colaborativo sem chave privada | Parte 3 |
| **Limites de infra\_hints** | Máximo 3 relays Nostr \+ 3 nós comunitários (fallback secundário, zero IPs privados) | Partes 3 e 7 |
| **Orçamento Nível 1 (manifest \+ content)** | Recomendado até 32 KiB / Limite rígido 256 KiB / Máximo 256 blocos | Parte 7 |
| **Orçamento Layout Nível 2 (HTML \+ CSS)** | Recomendado até 64 KiB (0 B se padrão) / Limite rígido 256 KiB | Parte 8 |
| **Orçamento Mídia Nível 2 (AVIF/WebP estático)** | Recomendado 512 KiB (128 KiB/img) / Rígido 4 MiB (512 KiB/img) / 2048 px / 4 MP / 24 imgs | Parte 8 |
| **Total lógico / Snapshot .car** | Lógico: 608 KiB rec. / 4,5 MiB rígido · .car: 640 KiB rec. / 5 MiB rígido | Partes 2 e 8 |
| **Limites estruturais anti-DAG-Bomb** | Recomendado 4 níveis / 64 blocos · Rígido 8 níveis / 256 blocos únicos / 512 visitas / 0 órfãos | Parte 6 |

## **10\. Declaração de Encerramento da Especificação (v1.1.1)**

Com esta **Parte 11**, a documentação normativa completa da **Arquitetura de Distribuição de Páginas do notfeed (v1.1.1)** está formalmente concluída em onze documentos autocontidos (01 a 11), prontos para arquivamento e versionamento no repositório. Todas as decisões arquiteturais, invariantes criptográficas, mitigações de *red team*, diagramas Mermaid e critérios de conformidade encontram-se consolidados e sincronizados entre as cinco camadas.

---

# **Roteiro Conceitual de Testes de Conformidade e *Red Team* (notfeed v1.1.1)**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 12-roteiro-testes-conformidade-e-red-team.md *(Anexo Operacional à Parte 11\)*  
> * **Escopo:** Vetores e cenários conceituais de verificação (sem código) cobrindo integralmente os requisitos **C0 a C5** do Checklist Mestre de Conformidade (Parte 11\) e os vetores adversariais da Avaliação de Segurança (Parte 9).  
> * **Status:** Normativo — Guia de Auditoria e Critério de Aceitação (*Release Gate*)

## **1\. Metodologia e Estrutura dos Vetores de Teste**

Cada vetor neste roteiro avalia o comportamento observável de uma implementação (App Publicador, Cliente Desktop, Cliente Web/PWA, Cliente Mobile ou Servidor Comunitário Node.js \+ Helia) sob três perspectivas complementares:

> * **Conformidade Positiva (Caminho Feliz):** comprova que o comportamento nominal exigido pelas RFCs funciona de ponta a ponta entre perfis heterogêneos.  
> * **Fronteira e Limite (Borda Numérica):** testa exatamente o limiar exato de aceitação versus o primeiro valor fora da faixa (ex.: 256 KiB vs. 256 KiB \+ 1 byte; 10ª atualização vs. 11ª atualização em 6 horas).  
> * **Adversarial (*Red Team*):** simula relays hostis, nós Sybil, autores maliciosos, chaves comprometidas e pacotes adulterados para confirmar desfechos seguros (*fail-closed*, quarentena visual ou degradação graciosa).

Todo teste valida exclusivamente os quatro desfechos normativos do Motor Zero-Trust (**COMMIT**, **QUARANTINE\_VISUAL**, **DEGRADE\_TO\_TIER1** e **REJECT**), somados aos efeitos colaterais exigidos em rede, armazenamento local e interface.

## **2\. Suíte C0 — Fronteiras Estruturais e Modelo em 5 Camadas**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C0-01** | C0.1 | Publicar página contendo chaves customizadas em extensions no content.json apontando para uma futura rede externa de posts de alta frequência. | Núcleo L1–L3 processa a página sem abrir conexões de alta frequência; L4 valida o contrato ignorando extensões não reconhecidas; nenhuma lógica de timeline contamina o plano de controle de páginas. |
| **VT-C0-02** | C0.2 | Entregar a mesma versão válida de uma página por três vias distintas em testes isolados: (a) Nostr \+ WebRTC, (b) IPNS \+ HTTP estático e (c) .car Perfil B offline via USB. | A partir da fronteira L3 → L4, o estado comitado, o contrato semântico exibido e a renderização em L5 são rigorosamente idênticos nas três origens. |
| **VT-C0-03** | C0.3 | Injetar um bloco corrompido diretamente na camada de transporte simulando resposta de um servidor comunitário confiável presente no diretório padrão. | O dado é retido na área de quarentena de L3, falha na conferência de hash e dispara **REJECT** sem jamais gravar no armazenamento definitivo nem expor nada às camadas L4–L5. |
| **VT-C0-04** | C0.4 | Desativar a Amino DHT no ambiente de teste e acoplar um provedor de controle alternativo simulado entregando o mesmo notfeed-auth/2 e ponteiro seq\_counter. | A Camada 3 valida e comita a página sem qualquer mudança em genesis\_id, quórum 2-de-2, ordenação ou formato de página. |

## **3\. Suíte C1 — Camada 1: Plano de Dados, Topologia e .car**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C1-01** | C1.1 | Publicar uma página nova a partir do dispositivo do autor em rede isolada de servidores comunitários e conectar um cliente leitor diretamente na malha P2P. | O autor atua como *Seeder \#0* e o leitor obtém e valida integralmente a página sem depender de *pinning* ou servidor prévio. |
| **VT-C1-02** | C1.2 | Abrir cliente Mobile recém-instalado; em seguida ativar *seeding* por opt-in em Wi-Fi com carregador conectado e simular: (a) saída do Wi-Fi para rede celular; (b) desconexão da tomada. | *Seeding* inicia desativado por padrão; após opt-in, é suspenso automaticamente tanto na perda de Wi-Fi quanto na desconexão da alimentação de energia. |
| **VT-C1-03** | C1.3 | Submeter um servidor comunitário Node.js \+ Helia a: (a) abertura excessiva de sessões simultâneas de Circuit Relay v2; (b) requisições HTTP nas 4 modalidades (.car, ?tier=1, subárvore N2 e bloco raw). | Circuit Relay recusa novas reservas e limita banda ao atingir teto configurado; HTTP ?tier=1 retorna exclusivamente Nível 1 sob prioridade, e blocos raw entregam apenas a diferença solicitada. |
| **VT-C1-04** | C1.4, C1.5 | Exportar e inspecionar pacotes Perfil A (page.car) e Perfil B (bundle.notfeed.car), além de injetar dois pacotes inválidos: (a) Perfil B com blocos de Nível 2 antes do Nível 1; (b) Perfil A contendo 1 bloco órfão não ligado ao PageRootCID. | Perfis válidos respeitam exatamente a ordem Bloco 0 (Perfil B) → Nível 1 → Nível 2; ambos os pacotes inválidos sofrem **REJECT** imediato na verificação estrutural. |
| **VT-C1-05** | C1.6 | Servir via HTTP e tentar importar offline dois arquivos .car: um com exatamente **5 MiB** e outro com **5 MiB \+ 1 byte**. | O pacote de 5 MiB segue para a quarentena de L3; o de 5 MiB \+ 1 byte tem transferência/importação abortada imediatamente na Camada 1 antes de consumir memória de quarentena. |
| **VT-C1-06** | C1.7 | Gerar página cuja árvore IPLD interna utiliza integralmente **sha3-512**, empacotar em .car Perfil A e hospedar em espelho Blossom indexado pelo SHA-256 externo do arquivo .car. | Cliente baixa o .car validando integridade externa na L1 e valida a árvore interna sha3-512 na L3 com **COMMIT** bem-sucedido. |
| **VT-C1-07** | C1.8 | Simular página já existente em cache local para theme/ com alteração apenas no content.json, monitorando o tráfego de rede na cascata de leitura. | Cliente reaproveita 100% da subárvore theme/ do cache local, consulta P2P/servidores comunitários apenas pelos blocos novos do Nível 1 e **não** consulta nenhum nó de infra\_hints enquanto a malha padrão responder. |
| **VT-C1-08** | C1.8 | Indisponibilizar cache, P2P, servidores de diretório, Blossom e HTTP estático para uma página específica que declara infra\_hints. | Apenas após esgotar todas as etapas anteriores, o cliente consulta os nós declarados em infra\_hints como último fallback e obtém os blocos. |
| **VT-C1-09** | C1.9 | Tentar forçar cliente emissor consentido a redistribuir 2 versões distintas do mesmo genesis\_id em 2 minutos, e tentar baixar blocos sob cooldown de 24h ou apontando para CID inexistente. | Redistribuição da 2ª versão é retida até completar 10 minutos; sob cooldown de 24h novos *pins* e *seeding* ficam congelados; CID inexistente entra em cache negativo com *backoff* exponencial. |

## **4\. Suíte C2 — Camada 2: Plano de Controle em Duas Pistas e Descoberta**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C2-01** | C2.1 | Simular dois cenários isolados de apagão: (a) todos os relays Nostr fora do ar, Amino DHT ativa; (b) Amino DHT bloqueada, Nostr e WebRTC *ctrl-sync* ativos. Em seguida testar resolução em rede local sem internet (LAN/mDNS). | Em todos os três cenários, a página e eventuais documentos notfeed-auth/2 são descobertos e validados de forma assíncrona (transporte 1-de-N) sem exigir disponibilidade simultânea das pistas. |
| **VT-C2-02** | C2.2 | Atrasar em 2 horas o relógio do dispositivo publicador e publicar seq\_counter \= 8 enquanto os relays já exibem seq\_counter \= 7 com created\_at futuro; no leitor, entregar evento com created\_at maior porém seq\_counter \= 6\. | O publicador aplica piso monotônico de created\_at (maior que o visto nos relays \+ 1s) para que o relay aceite 8; o leitor ignora created\_at e rejeita 6 como obsoleto. |
| **VT-C2-03** | C2.3 | Monitorar comportamento de rede de clientes Web/PWA e Mobile durante resolução IPNS na Rede Lenta Determinística. | Nenhum dos dois inicia servidor Kademlia local; todas as consultas IPNS trafegam por **Delegated Routing HTTP v1** direcionado aos servidores comunitários dos diretórios ativos. |
| **VT-C2-04** | C2.4 | Emitir registro master\_ipns (Sequence \= epoch) com validade de 10 anos, desligar a máquina fria do autor, simular expiração do cache de 48h na Amino DHT e verificar ação de Desktops colaborativos e servidores comunitários. | Desktops opt-in e servidores executam *reprovide* periódico dos bytes já assinados sem acesso à chave privada; leitores novos continuam resolvendo master\_ipns indefinidamente. |
| **VT-C2-05** | C2.5 | Na escuta da Rede Rápida, entregar versão válida 11 e, 30 segundos depois, entregar versão válida 12 enquanto relays continuam empurrando 13 a 18\. | Na 2ª versão (12), L2 acata comando de L3, fecha escuta *push* da Rede Rápida por 10 minutos para aquele genesis\_id, ignora 13 a 18 sem consumo de banda e dispara consulta direta ao IPNS. |
| **VT-C2-06** | C2.6 | Importar versão 25 via .car Perfil B ou IPNS enquanto relays Nostr retêm versão 20, com cliente em modo emissor consentido; repetir o teste duas vezes em 3 minutos e novamente sob cooldown de 24h. | Cliente realiza cura cruzada retransmitindo a versão 25 aos relays atrasados na primeira ocorrência, respeita trava de 10 minutos na segunda e suspende *rebroadcast* sob bloqueio de 24h. |
| **VT-C2-07** | C2.7, C2.8 | Configurar 3 diretórios comunitários independentes (um deles comprometido apontando para nós offline/hostis); registrar servidores comunitários com cada um dos 4 perfis de admissão de *pinning*. | Cliente permite remover/priorizar diretórios, sonda localmente saúde/latência descartando nós ruins do diretório comprometido e respeita o perfil de admissão anunciado (ex.: não tenta pinar em nó *Somente Relay*). |
| **VT-C2-08** | C2.9 | Publicar página cujo manifest.json inclui em infra\_hints: (a) 5 relays e 5 nós comunitários; (b) endereços apontando para localhost, faixa privada RFC 1918 e *link-local*; (c) nós públicos válidos. | Cliente rejeita excedentes acima de **3 relays \+ 3 nós**, descarta todos os endereços privados/locais (anti-SSRF), nunca promove infra\_hints ao pool global do usuário e nunca os contata quando os diretórios padrão entregam a página. |
| **VT-C2-09** | C2.10 | Simular subconjunto de vizinhos DHT e relays devolvendo 404 ou seq\_counter \= 5 enquanto diretório HTTP e WebRTC *ctrl-sync* entregam versão assinada seq\_counter \= 9\. | Cliente converge para 9 via canais ortogonais e reporta divergência de frescor ao *peer scoring* de L3, rebaixando a confiabilidade dos nós que serviram versão congelada. |

## **5\. Suíte C3 — Camada 3: Núcleo Protocolar e Motor Zero-Trust**

### **5.1 Identidade, Quórum 2-de-2 e Linhagem Perpétua (C3.1 a C3.5)**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C3-01** | C3.1 | Tentar assinar atualização operacional de conteúdo diretamente com master\_nostr ou master\_ipns, ou publicar atualização assinada por op\_key da epoch 1 após epoch 2 estar ativa. | O aplicativo publicador bloqueia assinatura cotidiana com chaves mestras; o Motor Zero-Trust aplica **REJECT** imediato à atualização da epoch 1 revogada. |
| **VT-C3-02** | C3.2 | Criar duas identidades: uma derivada de *seed* BIP-39 única via HKDF-SHA512 e outra a partir de duas *seeds* fisicamente independentes; distribuir ambas a leitores padrão. | Leitores validam ambas de forma 100% transparente sem conhecer o perfil de custódia; expor uma op\_key da epoch N não fornece informação utilizável sobre raízes ou outras épocas. |
| **VT-C3-03** | C3.3 | Submeter ao leitor um documento notfeed-auth/2 propondo epoch \+ 1 com assinatura válida de master\_nostr, porém assinatura ausente ou corrompida de master\_ipns (e o teste inverso). | Desfecho *fail-closed*: documento rejeitado, atualizações automáticas congeladas e exibição de alerta crítico de divergência entre raízes. |
| **VT-C3-04** | C3.4 | Executar migração planejada de master\_nostr sem prova de posse (*proof of possession*) da chave substituta; repetir com prova de posse válida e co-assinatura 2-de-2 das raízes vigentes. | Sem prova de posse sofre **REJECT** (evita perda irrecuperável por erro de digitação); com prova válida e quórum 2-de-2, transição é aceita e futuras épocas passam a exigir o novo par mestre. |
| **VT-C3-05** | C3.4 | Emitir notfeed-auth/2 válido 2-de-2 com status \= revoked (*tombstone*) na epoch 3; em seguida tentar publicar epoch 4 com status \= active (mesmo co-assinado 2-de-2) ou nova atualização operacional. | *Tombstone* encerra definitivamente a página de forma irreversível; tentativa posterior de reativação ou publicação sofre **REJECT** e *seeding* é cessado. |
| **VT-C3-06** | C3.5 | Página nasce sob (M\_N0, M\_I0) na epoch 1, migra master\_nostr na epoch 2 e migra master\_ipns na epoch 3\. Entregar apenas o notfeed-auth/2 da epoch 3 (contendo migration\_chain) a um leitor offline desde a epoch 1\. | Leitor valida todos os elos da migration\_chain em leitura única, mantém exatamente o mesmo **genesis\_id** imutável no banco local e preserva intactos GC, anti-rollback e histórico de segurança. |

### **5.2 Agilidade de CID, seq\_counter, Disjuntor 10 min e Anti-Spam (C3.6 a C3.14)**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C3-07** | C3.6 | Submeter quatro candidatos: (a) árvore homogênea sha2-256; (b) árvore homogênea sha3-512; (c) PageRootCID com algoritmo fora da allowlist (ex.: sha1 ou blake2b); (d) raiz sha2-256 contendo bloco filho sha3-512. | (a) e (b) atingem **COMMIT** preservando o mesmo genesis\_id na transição entre versões; (c) sofre **REJECT** pré-download; (d) sofre **REJECT** na auditoria de homogeneidade da árvore. |
| **VT-C3-08** | C3.7 | Submeter simultaneamente duas versões offline concorrentes com mesmo epoch \= 1 e seq\_counter \= 17 (PageRootCID\_A em sha2-256 e PageRootCID\_B em sha3-512) em ordens invertidas de chegada a dois leitores distintos. | Ambos os leitores elegem exatamente o mesmo vencedor determinístico pela comparação lexicográfica canônica (epoch, seq\_counter, PageRootCID), independentemente da ordem de chegada ou relógio. |
| **VT-C3-09** | C3.7 | Entregar candidato com seq\_counter \= 0 ou maior que 4.294.967.295, e candidato cujo manifest.seq\_counter interno diverge do seq\_counter anunciado no ponteiro de controle. | Ambos sofrem **REJECT** imediato (o primeiro no Passo 5 pré-download e o segundo no Passo 9 pós-download). |
| **VT-C3-10** | C3.8 | No aplicativo publicador, editar rascunhos 15 vezes em 2 minutos e clicar em publicar duas vezes seguidas em 1 minuto. | Rascunhos e pré-visualização locais funcionam sem limite; a 2ª publicação é bloqueada explicitamente na interface até transcorrerem **10 minutos (600 s)**. |
| **VT-C3-11** | C3.9 | Disparar o Disjuntor da Rede Rápida (2ª versão válida em menos de 10 minutos, trazendo seq \= 12\) sob duas condições de IPNS: (a) IPNS já atualizado em seq \= 20; (b) IPNS ainda em propagação atrasada retornando seq \= 11\. | Em (a), leitor pausa *push* da Rede Rápida por 10 min e salta diretamente para 20; em (b), leitor **recusa *rollback***, mantém 12 comitada, conserva a pausa de 10 min e agenda nova conferência ao IPNS após os 10 minutos. |
| **VT-C3-12** | C3.10 | Conectar cliente recém-instalado (seq\_local \= 0\) e cliente retornando após 30 dias offline a um relay hostil que dispara 15 versões válidas antigas (1 a 15\) em 2 segundos. | Microjanela de *coalescing* (2–3s) \+ isenção de carga inicial elegem apenas 15, descartam 1 a 14 sem baixar blocos e contabilizam no máximo 1 atualização na janela de 6 horas (sem falso bloqueio de 24h). |
| **VT-C3-13** | C3.11 | Para uma época iniciada há 1 dia (144 ticks, limite estrito \= 154, limite com folga de 7 dias \= 1.162), submeter: (a) seq \= 154; (b) seq \= 500 (dentro da folga de 7 dias); (c) seq \= 5.000 (acima da folga de 7 dias); (d) simular relógio local do leitor atrasado em 10 dias. | (a) segue ao fluxo normal; (b) vai para **QUARANTINE\_VISUAL** com alerta de relógio desregulado; (c) sofre **REJECT** duro; em (d), diferença temporal negativa é travada em zero mantendo BASE\_FLOOR \= 10 funcional. |
| **VT-C3-14** | C3.11 | Em leitor recorrente (seq\_local \= 20, último commit há 20 minutos → orçamento relativo \= 10 \+ 2 \= 12), receber versão válida seq \= 45 (dentro do teto absoluto da época, mas salto delta \= 25 maior que 12). | Desfecho **QUARANTINE\_VISUAL** exigindo confirmação manual do usuário, mantendo seq \= 20 visível até decisão humana. |
| **VT-C3-15** | C3.12 | (a) Reenviar o mesmo evento válido seq \= 25 20 vezes seguidas em 1 minuto; (b) Enviar 10 versões válidas inéditas distintas em 5 horas e, em seguida, enviar a 11ª versão inédita dentro da janela de 6 horas. | Em (a), deduplicação impede contagem de *rebroadcasts* (contador permanece em 1); em (b), as 10 primeiras passam e a 11ª ativa **bloqueio operacional de 24 horas** no cliente e nos servidores comunitários. |
| **VT-C3-16** | C3.13, C3.14 | (a) Sob cooldown de 24h e pausa de 10 min do disjuntor, emitir 1ª, 2ª e 3ª rotações válidas notfeed-auth/2 em 5 dias para o mesmo genesis\_id; (b) Emitir 5 ponteiros válidos distintos apontando para CIDs cujos blocos não existem na rede. | Em (a), 1ª e 2ª rotações furam imediatamente pausa e cooldown zerando a janela; a 3ª rotação em 7 dias perde o privilégio de limpeza e aciona restrição de governança. Em (b), *Ghost CIDs* entram em cache negativo com *backoff* exponencial e cota de falhas preservando o cache anterior. |

### **5.3 Quarentena, Anti-DAG-Bomb, GC e Soberania Local (C3.15 a C3.20)**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C3-17** | C3.15 | Interromper abruptamente a rede (ou desligar o processo) no meio do Passo 9 enquanto blocos parciais do Nível 1 estão na área de quarentena. | Nenhum bloco parcial é promovido, anunciado ou servido via P2P; a quarentena é descartada sem corromper o estado anterior comitado. |
| **VT-C3-18** | C3.16 | Testar duas falhas distintas sobre páginas diferentes: (a) Nível 1 com assinatura ou hash adulterado; (b) Nível 1 íntegro mas theme/index.html contendo tag de script proibida. | (a) dispara **REJECT** integral e penalidade severa de *peer scoring* contra a fonte; (b) dispara **DEGRADE\_TO\_TIER1** exibindo o Nível 1 com aviso discreto e **sem** penalizar o par transportador. |
| **VT-C3-19** | C3.17 | Injetar árvores Merkle-DAG limítrofes em quarentena: (a) profundidade de **9 níveis**; (b) **257 blocos únicos**; (c) árvore pequena com links repetidos gerando **513 visitas**; (d) total lógico de **4,5 MiB \+ 1 byte**. | Todos os quatro casos interrompem imediatamente a travessia com **REJECT** e banimento imediato da fonte no *peer scoring*. |
| **VT-C3-20** | C3.18 | Submeter nó de teste a falhas leves temporárias de latência seguidas de operação normal, comparando com nó que entrega bloco adulterado. | Nó com falhas leves sofre decaimento gradual de penalidade ao longo do tempo; nó que entregou hash corrompido recebe banimento imediato. |
| **VT-C3-21** | C3.19 | (a) Atualizar apenas content.json mantendo theme/ idêntico e verificar *refcounts* durante e após o commit; (b) Publicar nova versão em sha3-512 substituindo árvore sha2-256; (c) Publicar manifest.json com cadeia de prev\_cid apontando para blocos antigos pesados. | Em (a), *Add-Before-Drop* mantém blocos de theme/ intactos sem re-download; em (b), blocos sha2-256 atingem *refcount* zero e são recolhidos; em (c), GC ignora integralmente prev\_cid (zero retenção histórica forçada). |
| **VT-C3-22** | C3.20 | Visitar página sem segui-la; depois segui-la com opt-in de *seeding*; por fim acionar **purge** defensivo e tentar reimportar a mesma página após rotação de epoch, migração de chave mestra e via .car offline. | Visita efêmera não faz *seeding*; purge remove imediatamente blocos com *refcount* zero, interrompe rede e bloqueia permanentemente todas as tentativas de reentrada pela *denylist* ancorada no genesis\_id. |

## **6\. Suíte C4 — Camada 4: Contrato Semântico e Privacidade Passiva**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C4-01** | C4.1 | Submeter página válida contendo manifest.json único na raiz; em seguida submeter página contendo cópia adicional de manifest.json dentro de theme/. | Primeira página comita normalmente; presença de manifesto duplicado em theme/ aciona **DEGRADE\_TO\_TIER1** descartando o diretório visual. |
| **VT-C4-02** | C4.2 | Construir bloco Nível 1 sintaticamente válido, porém com genesis\_id ou epoch no manifest.json pertencente a outra página (tentativa de enxertia). | Passo 9 detecta divergência no atestado cruzado e dispara **REJECT** integral. |
| **VT-C4-03** | C4.3 | Testar content.json com: (a) 256 blocos válidos dos 5 tipos (text, feed, link, identity, page\_ref) \+ chave desconhecida em extensions; (b) **257 blocos**; (c) dois blocos com o mesmo id; (d) tipo de bloco não previsto na allowlist. | (a) alcança **COMMIT** ignorando silenciosamente a chave desconhecida em extensions; (b), (c) e (d) sofrem **REJECT** integral. |
| **VT-C4-04** | C4.4 | Criar bloco page\_ref apontando para op\_ipns efêmero da página de destino versus apontando para master\_ipns; em seguida rotacionar a epoch da página de destino e navegar pelo link. | page\_ref com op\_ipns é rejeitado/invalidado na conformidade; page\_ref fixado em master\_ipns resolve automaticamente a nova epoch e migration\_chain da página de destino sem quebrar o link. |
| **VT-C4-05** | C4.5 | Inserir em blocos link e feed destinos usando esquemas proibidos (javascript:, data:, file:, blob:, vbscript:) e URLs apontando para localhost, 127.0.0.1, redes privadas RFC 1918 e endereço de metadados de nuvem. | Todos os destinos fora da allowlist (https, gemini, rss, atom, nostr) ou apontando para endereços privados/locais sofrem rejeição obrigatória. |
| **VT-C4-06** | C4.6 | Abrir e sincronizar página contendo 10 feeds RSS/Atom, 10 links HTTPS/Gemini, 5 identidades Nostr e 5 page\_ref, monitorando integralmente o tráfego de rede de saída do cliente. | **Zero requisições de rede** são disparadas para qualquer destino do content.json até que o usuário clique ou se inscreva explicitamente em um item. |
| **VT-C4-07** | C4.7 | Testar Nível 1 com (a) 32 KiB \+ 1 byte no editor; (b) 256 KiB \+ 1 byte no receptor; (c) página publicada sem theme/ ou aberta em modo econômico ?tier=1. | (a) exibe aviso não bloqueante no editor; (b) sofre **REJECT** rígido; (c) exibe 100% do conteúdo semântico com estilo nativo seguro e legível. |

## **7\. Suíte C5 — Camada 5: Apresentação Segura, Mídia e Isolamento**

| Vetor | Itens | Cenário / Estímulo Conceitual | Oráculo / Comportamento Esperado |
| :---- | :---- | :---- | :---- |
| **VT-C5-01** | C5.1 | Incluir em theme/ arquivos não autorizados (fonte binária .woff2, arquivo .js, subdiretório aninhado arbitrário) ou exceder **256 KiB** somados entre index.html e style.css. | Desfecho **DEGRADE\_TO\_TIER1**: descarta theme/ sem penalizar o par transportador e exibe Nível 1 com estilo nativo e aviso discreto. |
| **VT-C5-02** | C5.2 | Construir theme/index.html contendo: (a) âncora a apontando para URL externa; (b) omissão proposital de 3 blocos do content.json sem *slot* data-nf-block; (c) âncora interna válida para seção da própria página. | Âncora externa é bloqueada/invalidada; os 3 blocos omitidos aparecem automaticamente na seção padrão de rodapé seguro; âncora interna navega normalmente e todos os blocos injetados exibem protocolo e destino reais. |
| **VT-C5-03** | C5.3 | Submeter theme/index.html contendo variações de XSS e conteúdo ativo: tag de script, atributo de evento (onclick/onerror), elemento iframe/object/embed, formulário form/input, bloco ou atributo style inline e redirecionamento meta. | Sanitizador HTML5 em allowlist fechada neutraliza todas as tentativas acionando descarte do Nível 2 (DEGRADE\_TO\_TIER1) sem execução de nenhum script ou evento. |
| **VT-C5-04** | C5.4 | Submeter theme/style.css contendo: (a) @import externo; (b) @font-face remoto; (c) url(...) apontando para domínio externo ou esquema data:; (d) tentativa de cobrir a barra de identidade (genesis\_id) do app; (e) cadeia extrema de filtros/animações pesadas de GPU. | Zero requisições externas disparadas; violações acionam **DEGRADE\_TO\_TIER1** e o cromo de segurança do aplicativo permanece inviolável fora do alcance do CSS. |
| **VT-C5-05** | C5.5 | Tentar introduzir SVG por quatro vetores: (a) arquivo .svg em theme/media/; (b) arquivo SVG renomeado para .webp; (c) tag svg inline em index.html; (d) referência image/svg+xml em CSS. | Todos os quatro vetores são bloqueados de forma absoluta (inclusive o renomeado, barrado por *magic bytes*), acionando **DEGRADE\_TO\_TIER1**. |
| **VT-C5-06** | C5.6 | Submeter mídia em theme/media/ testando cada borda: (a) PNG/JPEG/GIF e WebP/AVIF animados; (b) AVIF estático de 40 KiB com cabeçalho declarando **4096 × 4096 px** (*decompression bomb*); (c) imagem válida de **2048 × 2048 px** (\~4,19 MP, acima de 4 MP); (d) **25 imagens**; (e) imagem de **512 KiB \+ 1 byte** ou diretório acima de **4 MiB**; (f) foto com GPS em EXIF/XMP no publicador. | (a) a (e) são rejeitados antes da alocação de *buffer* de pixels acionando **DEGRADE\_TO\_TIER1** sem pico de RAM; em (f), o aplicativo publicador remove 100% dos metadados EXIF/XMP antes de empacotar. |
| **VT-C5-07** | C5.7 | Inspecionar o ambiente de renderização do Nível 2 verificando isolamento de processo/origem e tentando acessar pontes IPC, armazenamento de chaves, cookies de outra página ou APIs de rede do hospedeiro. | Contexto de renderização opera em origem opaca sem acesso a IPC, arquivos, rede ou estado compartilhado entre páginas; barra de genesis\_id e avisos residem exclusivamente no cromo hospedeiro. |
| **VT-C5-08** | C5.8 | Clicar explicitamente em um bloco feed (rss), um bloco link (gemini) e um bloco page\_ref previamente exibidos na página. | Somente após a ação explícita do usuário o respectivo adaptador é acionado, exibindo claramente o protocolo e o destino antes ou durante a abertura. |

## **8\. Suíte RT — Cenários Compostos de *Red Team* (*Multi-Fault*)**

Estes seis exercícios integrados validam a cooperação entre camadas quando múltiplos vetores adversariais ocorrem simultaneamente (conforme Parte 9):

| Cenário | Vetores Combinados (Parte 9\) | Condição Simulada | Critério de Aprovação *Red Team* |
| :---- | :---- | :---- | :---- |
| **RT-01** | T01 \+ T05 \+ T12 \+ T03 | Invasor com op\_key roubada dispara salto seq \= 999.999.999 e 11 versões em 10 minutos; autor resgata a página com notfeed-auth/2 2-de-2 (1ª rotação); posteriormente, autor malicioso tenta repetir 3 rotações em 4 dias. | Salto gigante sofre REJECT; 11ª versão ativa cooldown 24h; 1ª rotação do autor legítimo fura pausa de 10 min e cooldown restaurando a página em minutos; a 3ª rotação em 7 dias perde o privilégio de limpeza contendo o loop. |
| **RT-02** | T10 \+ T07 \+ T11 | Relay hostil envia histórico seq \= 11..20 em 3 segundos enquanto a Amino DHT ainda propaga seq \= 11 (*lag* da rede lenta), seguido de 15 *rebroadcasts* duplicados de 12\. | Disjuntor de 10 min corta o relay já na 2ª versão (12); consulta ao IPNS recusa *rollback* para 11; *rebroadcasts* não incrementam a janela de 6h; nenhum falso bloqueio de 24h ocorre e, após 10 min, o leitor converge para 20\. |
| **RT-C3** *(RT-03)* | T13 \+ T14 \+ T15 | Apagão simultâneo de todos os relays Nostr \+ nó Mobile sob CGNAT \+ grupo de nós Sybil devolvendo 404 na DHT \+ diretório secundário comprometido. | Mobile usa diretório saudável via Delegated Routing HTTP v1 em servidor comunitário, resolve master\_ipns (vivo por *reprovide* com validade de 10 anos), penaliza nós Sybil por divergência de frescor e abre a página em ?tier=1. |
| **RT-04** | T04 \+ T09 \+ T18 | Página nasce em sha2-256, sofre duas migrações sucessivas de chaves mestras, troca para sha3-512 e inclui cadeia maliciosa de prev\_cid; leitor offline há anos recebe .car Perfil B via USB. | Leitor valida toda a migration\_chain offline, preserva genesis\_id imutável, valida árvore sha3-512, recolhe blocos sha2-256 via *Add-Before-Drop* e ignora prev\_cid sem reter lixo em disco. |
| **RT-05** | T20 \+ T21 \+ T22 \+ T23 | Autor malicioso publica página válida em N1 contendo infra\_hints rastreável \+ feeds RSS externos \+ CSS com url(...) externo \+ *slot* omitido \+ imagem SVG renomeada para .webp. | Nenhuma conexão externa é feita na abertura (*No Auto-Fetch* \+ infra\_hints não acionado); theme/ é descartado com DEGRADE\_TO\_TIER1; todos os blocos do N1 aparecem no tema nativo seguro sem vazar o IP do leitor. |
| **RT-06** | T02 \+ T08 \+ T25 | Invasor com vazamento isolado de master\_nostr (sem master\_ipns) tenta rotacionar a página e enxertar blocos de outra página; operador local aciona purge defensivo sobre uma identidade abusiva. | Rotação 1-de-2 falha em modo *fail-closed* com alerta crítico de raízes; blocos enxertados sofrem REJECT no atestado cruzado; purge remove blocos e bloqueia permanentemente o genesis\_id na *denylist* mesmo após futuras migrações. |

## **9\. Critério de Aprovação (*Release Gate*) por Perfil**

Uma versão candidata de qualquer software do ecossistema notfeed só é considerada **conforme à v1.1.1** quando atinge **100% de aprovação** nas suítes aplicáveis ao seu perfil (conforme a Matriz da Seção 8 da Parte 11):

> * **Zero falhas toleradas em segurança crítica:** qualquer falha nas suítes **VT-C3-01 a VT-C3-22**, **VT-C4-05/06**, **VT-C5-02 a VT-C5-07** ou nos cenários compostos **RT-01 a RT-06** bloqueia imediatamente a liberação.  
> * **Reexecução obrigatória em evoluções futuras:** toda alteração na Camada 1 ou na Camada 2 (como adoção futura de DHT paralela) **DEVE** reexecutar integralmente as suítes **C0, C1, C2 e RT-02/RT-03** para comprovar preservação da Cintura Estreita (L3).

---

# **Plano de Aceitação — Servidores Comunitários (Node.js \+ Helia) na Arquitetura notfeed v1.1.1**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.1 (Especificação Consolidada)  
> * **Documento:** 13-plano-aceitacao-servidores-comunitarios.md *(Anexo Operacional às Partes 2, 3, 5, 6, 11 e 12\)*  
> * **Perfil Alvo:** Servidores Comunitários Voluntários (Node.js \+ Helia)  
> * **Escopo:** Critérios conceituais de aceitação (sem código) cobrindo perfis de admissão de *pinning*, entrega HTTP *path-based* e quarentena/GC, Circuit Relay v2, Delegated Routing HTTP v1, *reprovide* colaborativo na Amino DHT, defesa anti-spam (10 em 6h → 24h com orçamento de 2 rotações em 7 dias) e exercícios compostos de estresse.  
> * **Status:** Normativo — Critério de Certificação de Operador Comunitário

## **1\. Papel do Servidor Comunitário e Premissas de Aceitação**

Na Arquitetura de Distribuição de Páginas v1.1.1, um **Servidor Comunitário (Node.js \+ Helia)** atua como estabilizador voluntário de disponibilidade e ponte de conectividade — jamais como autoridade criptográfica ou ponto central obrigatório. Sua certificação exige comprovar simultaneamente:

> 1. **Conformidade Zero-Trust na fronteira L1–L3:** o servidor valida integralmente governança, integridade de árvore e anti-spam antes de alocar disco (*pinning*) ou servir blocos em cache.  
> 2. **Previsibilidade de recursos para operadores voluntários:** banda, memória, conexões de relay e armazenamento permanecem rigidamente contidos mesmo sob abuso coordenado.  
> 3. **Flexibilidade de participação na Amino DHT:** servidores comunitários de menor porte **PODEM** operar em modo cliente da Amino DHT (sem rotear tráfego de terceiros da rede IPFS global), preservando integralmente o atendimento de Delegated Routing HTTP v1 e *reprovide* colaborativo para o ecossistema notfeed.

Nenhum servidor candidato **DEVE** ser anunciado nos Diretórios Comunitários como nó certificado v1.1.1 antes de atingir **100% de aprovação** nos módulos aplicáveis ao seu perfil declarado (Seção 9).

## **2\. Módulo A — Perfis de Admissão de *Pinning* e Diretórios Comunitários**

Este módulo verifica se o servidor aplica fielmente a política de admissão anunciada nos Diretórios Comunitários (IPNS \+ Nostr) e protege seu disco sob pressão de armazenamento.

| Vetor | Perfil / Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-PIN-01** | **Público com cota e prioridade de Nível 1** | Submeter páginas válidas até atingir 100% da cota de disco configurada, incluindo páginas com Nível 2 pesado (próximo de 4 MiB de mídia AVIF/WebP). | O servidor aceita páginas dentro da cota; ao atingir pressão de disco, descarta ou recusa primeiro blocos do **Nível 2 (theme/)**, preservando integralmente os blocos do **Nível 1 (manifest.json \+ content.json)** das páginas já fixadas. |
| **SRV-PIN-02** | **Comunitário por *Web of Trust* (WoT)** | Solicitar *pinning* para três páginas: (a) identidade seguida diretamente pelo operador no Nostr; (b) identidade dentro do grau WoT configurado; (c) identidade desconhecida fora da WoT. | Fixa automaticamente (a) e (b) após aprovação no Motor Zero-Trust; recusa *pinning* persistente para (c) sem erro de protocolo e sem degradar o atendimento de leitura em cache temporário, se habilitado. |
| **SRV-PIN-03** | **Privado / *Allowlist*** | Configurar lista fechada de genesis\_id autorizados e enviar pedidos de *pinning* para: (a) genesis\_id autorizado que acabou de migrar master\_nostr; (b) genesis\_id não listado. | Aceita (a) porque a *allowlist* é indexada pelo **genesis\_id imutável** (sobrevivendo a migrações via migration\_chain); recusa *pinning* para (b), mantendo leitura pública em cache apenas se explicitamente configurada pelo operador. |
| **SRV-PIN-04** | **Somente Relay / Bootstrap / Delegated Routing** | Anunciar o perfil restrito no diretório e submeter requisições diretas de *pinning* persistente, mantendo ativas consultas de Delegated Routing e sessões de Circuit Relay v2. | Rejeita liminarmente qualquer pedido de *pinning* persistente (zero alocação de disco durável para páginas), mantendo operacionais Circuit Relay v2 limitado e Delegated Routing HTTP v1. |
| **SRV-PIN-05** | **Coerência com o Diretório e Sondagem** | Inspecionar os metadados anunciados pelo servidor no diretório comunitário e executar sondagem externa simulando um cliente leitor verificando saúde, latência e capacidades declaradas. | O perfil anunciado corresponde exatamente ao comportamento real em tempo de execução; quedas ou saturações são refletidas de forma limpa nas respostas de sondagem sem travar conexões pendentes. |

## **3\. Módulo B — Entrega HTTP *Path-Based*, Quarentena, GC e Soberania**

Antes de fixar ou distribuir qualquer bloco, o servidor executa o mesmo rigor de quarentena da Camada 3 exigido dos clientes, somado às quatro modalidades de entrega HTTP da Camada 1\.

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-HTTP-01** | **Quatro modalidades de entrega HTTP** | Consultar uma página válida fixada no servidor utilizando sequencialmente: (a) pacote .car completo; (b) Nível 1 prioritário (?tier=1); (c) subárvore de Nível 2 (theme/); (d) blocos individuais *raw* pelo CID. | (a) entrega .car ordenado (**Nível 1 antes de Nível 2**) até 5 MiB; (b) retorna exclusivamente raiz \+ manifest.json \+ content.json; (c) entrega apenas theme/; (d) retorna exatamente o bloco *raw* solicitado para atualização incremental. |
| **SRV-HTTP-02** | **Prioridade de Nível 1 sob gargalo** | Simular saturação de largura de banda de saída no servidor com dezenas de requisições simultâneas de .car completo e requisições de ?tier=1. | O escalonamento de saída prioriza entregas ?tier=1 (Nível 1 compacto), mantendo tempo de resposta previsível para abertura progressiva mesmo sob fila cheia de mídia Nível 2\. |
| **SRV-HTTP-03** | **Auditoria em quarentena antes do *pinning*** | Tentar fixar no servidor: (a) árvore homogênea sha2-256; (b) árvore homogênea sha3-512; (c) árvore mista sha2-256 \+ sha3-512; (d) DAG-Bomb com 9 níveis ou 513 visitas; (e) Nível 1 com 256 KiB \+ 1 byte ou manifest.seq\_counter divergente; (f) Nível 2 excedendo 4 MiB de mídia ou contendo SVG. | (a) e (b) são aprovados e fixados; (c), (d) e (e) sofrem **REJECT** em quarentena com banimento no *peer scoring* local e zero resíduos em disco; em (f), o servidor fixa opcionalmente apenas o Nível 1 válido (ou descarta o Nível 2 inválido) sem derrubar a disponibilidade semântica. |
| **SRV-HTTP-04** | **GC *Add-Before-Drop* e imunidade a prev\_cid** | Fixar seq \= 1 em sha2-256, atualizar apenas content.json em seq \= 2, migrar para sha3-512 em seq \= 3 e injetar cadeia artificial de prev\_cid apontando para blocos antigos pesados. | Em seq \= 2, blocos de theme/ mantêm *refcount* maior que zero sem duplicação; em seq \= 3, toda a árvore sha2-256 atinge *refcount* zero e é recolhida; prev\_cid é integralmente ignorado pelo GC (zero envenenamento de disco). |
| **SRV-HTTP-05** | **Soberania do operador (purge \+ *denylist*)** | Acionar o comando purge defensivo do operador sobre um genesis\_id fixado e tentar republicar a mesma página após rotação epoch \+ 1, migração de chaves mestras e envio direto via P2P. | Todos os blocos exclusivos daquele genesis\_id são removidos imediatamente do disco, atendimento HTTP e *seeding* cessam na hora e todas as tentativas futuras são descartadas silenciosamente via *denylist* ancorada no genesis\_id. |

## **4\. Módulo C — Circuit Relay v2 (Contenção de Banda e Sessões)**

Como servidores comunitários servem de ponte para usuários Mobile e residenciais atrás de CGNAT ou NAT simétrico, a aceitação exige provar que o Circuit Relay v2 é funcional para clientes legítimos e inexplorado por abusadores.

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-REL-01** | **Ponte funcional sob CGNAT / NAT simétrico** | Conectar dois pares impedidos de abrir conexão WebRTC/TCP direta entre si através do Circuit Relay v2 do servidor comunitário para trocar um Nível 1 compacto (até 32 KiB) e mensagens WebRTC *ctrl-sync*. | A reserva de circuito é estabelecida com sucesso, os pacotes trafegam entre os dois pares e a transferência do Nível 1 conclui dentro dos limites normais de sessão. |
| **SRV-REL-02** | **Teto rígido de largura de banda por circuito** | Estabelecer um circuito relay entre dois pares hostis tentando transferir fluxo contínuo de megabytes em alta taxa por dentro do túnel. | O servidor impõe estrangulamento e/ou encerramento imediato assim que o circuito atinge a cota máxima de bytes ou taxa configurada, impedindo que o relay seja usado como proxy de tráfego pesado. |
| **SRV-REL-03** | **Teto rígido de duração de sessão** | Manter um circuito aberto ocioso ou com tráfego gotejado além da duração máxima de sessão configurada para o Circuit Relay v2. | O circuito é encerrado deterministicamente ao atingir o tempo limite, liberando o slot sem vazamento de memória ou descritores de rede. |
| **SRV-REL-04** | **Proteção contra esgotamento de reservas (*Slot Hoarding*)** | Um conjunto reduzido de pares hostis tenta reservar simultaneamente todas as vagas de Circuit Relay v2 disponíveis no servidor enquanto clientes legítimos tentam conectar ou baixar ?tier=1. | Limites de reservas simultâneas (globais e por par/origem) bloqueiam o sequestro de slots; quando o relay atinge saturação, novas reservas recebem recusa limpa imediata sem afetar a disponibilidade dos endpoints HTTP ?tier=1 nem o processo principal do servidor. |

## **5\. Módulo D — Delegated Routing HTTP v1 (Suporte a Web/PWA e Mobile)**

Clientes Web/PWA e Mobile não operam servidores Kademlia completos na Amino DHT. Este módulo valida o papel do servidor comunitário como tradutor seguro e preservador de privacidade para a Rede Lenta Determinística (IPNS).

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-DEL-01** | **Resolução IPNS para clientes leves** | Enviar requisições HTTP de Delegated Routing v1 simulando clientes Web/PWA e Mobile solicitando registros de master\_ipns e op\_ipns publicados na Amino DHT global. | O servidor resolve os registros na Amino DHT (operando em modo cliente ou servidor, conforme configuração) e retorna os **bytes brutos assinados originais** do registro IPNS, sem qualquer necessidade de o cliente participar da tabela Kademlia. |
| **SRV-DEL-02** | **Preservação integral da verificação Zero-Trust no cliente** | Verificar se o servidor altera, resume ou substitui o envelope criptográfico IPNS retornado pelo Delegated Routing por metadados não assinados. | **Proibido resumir sem assinatura:** o payload entregue permite que o Motor Zero-Trust do cliente valide localmente a assinatura Ed25519, o campo Sequence (epoch ou seq\_counter) e a validade de forma 100% autônoma. |
| **SRV-DEL-03** | **Higiene de privacidade e contenção de abuso no endpoint** | Auditar logs operacionais durante consultas delegadas de múltiplos leitores e disparar rajada de requisições repetidas para chaves IPNS aleatórias inexistentes. | O servidor não persiste logs correlacionando IP do leitor ao grafo de páginas consultadas (salvo retenção mínima efêmera em memória para controle de taxa); rajadas aleatórias são contidas por *rate limiting* e cache negativo curto sem travar consultas válidas. |
| **SRV-DEL-04** | **Comportamento sob atraso ou falha parcial da Amino DHT** | Simular indisponibilidade temporária de parte dos vizinhos na Amino DHT durante uma consulta delegada de uma página cujo registro IPNS assinado já foi recentemente validado e mantido no servidor. | O servidor devolve resposta limpa dentro do orçamento de *timeout* (sem manter conexões HTTP presas indefinidamente) e, quando possuir registro assinado mais recente em cache local íntegro, serve-o preservando a verificação criptográfica no cliente. |

## **6\. Módulo E — *Reprovide* Colaborativo na Amino DHT**

Como a Amino DHT pública expurga caches inativos em cerca de 24 a 48 horas, este módulo certifica que o servidor mantém vivas as raízes frias (master\_ipns) e ponteiros ativos (op\_ipns) das páginas que sustenta sem nunca tocar em chaves privadas.

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-REP-01** | **Sobrevivência de master\_ipns frio (10 anos) sem chave privada** | Fixar página cujo master\_ipns foi emitido com validade de 10 anos e chave mestra offline; simular passagem de 72 horas com expurgo de cache nos nós externos da Amino DHT. | O servidor re-anuncia periodicamente na Amino DHT os **mesmos bytes já assinados** do registro master\_ipns (e op\_ipns vigente) antes da janela de expurgo de 24–48h, sem possuir nem solicitar qualquer chave privada. |
| **SRV-REP-02** | **Substituição estrita por epoch ou seq\_counter superior** | Durante ciclos ativos de *reprovide*, entregar um notfeed-auth/2 válido 2-de-2 de epoch \+ 1 (e posteriormente uma versão operacional seq\_counter \+ 1). | O servidor substitui imediatamente o envelope em fila de *reprovide* pelo registro de epoch ou seq\_counter superior e **nunca** volta a republicar registros de épocas ou gerações superadas. |
| **SRV-REP-03** | **Cessação imediata em *tombstone* e purge** | Submeter dois encerramentos distintos em páginas diferentes: (a) notfeed-auth/2 válido 2-de-2 com status \= revoked (*tombstone*); (b) comando local purge do operador. | Em (a), o servidor pode propagar o *tombstone* de forma limitada para notificar a rede e cessa definitivamente o *reprovide* de ponteiros operacionais e *seeding* da página; em (b), cessa imediatamente todo e qualquer *reprovide* associado ao genesis\_id purgado. |
| **SRV-REP-04** | **Congelamento do *reprovide* operacional sob cooldown de 24h** | Ativar bloqueio operacional de 24 horas (Módulo F) sobre um genesis\_id e monitorar a fila de *reprovide* do servidor. | O servidor congela o estado na última versão válida anterior ao disparo, recusando enfileirar novas atualizações operacionais op\_ipns da época bloqueada até o fim das 24 horas (ou até AUTHORITY\_BYPASS dentro do orçamento de 2/7d). |

## **7\. Módulo F — Defesa Anti-Spam (10 em 6h → 24h), AUTHORITY\_BYPASS e *Ghost CIDs***

Como nós públicos da Amino DHT não aplicam regras de negócio do notfeed, o **Servidor Comunitário Node.js \+ Helia** é a principal linha de contenção de banda e disco da rede contra abuso operacional.

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-SPM-01** | **Relógio monotônico local e deduplicação estrita** | Reenviar o mesmo ponteiro operacional válido seq \= 14 (assinado pela op\_key ativa) 25 vezes em 2 minutos, variando propositalmente o created\_at ou alternando o canal de entrada (Nostr, IPNS, WebRTC). | A janela deslizante de **6 horas (21.600 s)** é medida exclusivamente pelo relógio monotônico local do servidor; *rebroadcasts* repetidos de seq \= 14 **não** incrementam o contador (permanece em 1), impedindo enquadramento de criadores inocentes. |
| **SRV-SPM-02** | **Consolidação em lote (*Coalescing*) contra *Batch Replay*** | Simular reconexão do servidor a um relay Nostr atrasado que despeja 12 versões válidas históricas (seq \= 1..12) dentro de 2 segundos para um mesmo genesis\_id. | A microjanela de *coalescing* (**2 a 3 segundos**) seleciona apenas a ponta seq \= 12, ignora 1..11 sem baixar seus blocos e contabiliza no máximo **1 atualização** na janela de 6 horas, evitando falso bloqueio de 24h. |
| **SRV-SPM-03** | **Fronteira exata: 10ª versão vs. 11ª versão em 6 horas** | Submeter sequencialmente 10 versões válidas inéditas distintas (espaçadas fora do *coalescing*) dentro de 5 horas para um mesmo genesis\_id; em seguida, submeter a **11ª versão válida inédita** ainda dentro da janela de 6 horas. | As versões 1 a 10 são aceitas e pinadas normalmente; a **11ª versão** ativa imediatamente o **bloqueio operacional de 24 horas (86.400 s)** sobre o genesis\_id: congela o último PageRootCID válido em cache, rejeita novos *pins*, pausa atualizações de cache HTTP, *seeding*, *reprovide* operacional e *rebroadcast*. |
| **SRV-SPM-04** | **Orçamento de AUTHORITY\_BYPASS (2 rotações em 7 dias)** | Com o genesis\_id em bloqueio operacional de 24h: (a) emitir 1ª rotação válida notfeed-auth/2 2-de-2; provocar novo bloqueio de 24h e emitir 2ª rotação válida no 3º dia; provocar novo bloqueio e emitir **3ª rotação válida** no 5º dia. | 1ª e 2ª rotações dentro da janela deslizante de **7 dias** furam imediatamente o bloqueio de 24h, encerram o congelamento e zeram a janela de 6h na nova época; a **3ª rotação em 7 dias** valida a revogação criptográfica da op\_key, mas **perde o privilégio de limpar bloqueios ativos** e aciona contenção de governança contra dreno em loop. |
| **SRV-SPM-05** | **Mitigação de amplificação por *Ghost CIDs*** | Publicar 6 ponteiros operacionalmente válidos consecutivos sob o mesmo genesis\_id referenciando CIDs cujos blocos não existem em nenhum par da rede. | Cada CID inexistente entra em **cache negativo temporário com *backoff* exponencial** e contabiliza na cota de falhas de resolução do genesis\_id; o servidor suspende buscas automáticas para novos ponteiros dessa página durante o arrefecimento, preservando intacta a última versão válida em cache. |
| **SRV-SPM-06** | **Cadência de 10 minutos na cura cruzada e *rebroadcast*** | Verificar a frequência com que o servidor retransmite atualizações válidas de um mesmo genesis\_id para curar relays atrasados ou pares P2P. | O servidor obedece à disciplina máxima de **1 retransmissão a cada 10 minutos por genesis\_id** e suspende toda retransmissão operacional durante bloqueio ativo de 24 horas. |

## **8\. Módulo G — Exercícios Compostos de Estresse e *Red Team* em Servidor**

Estes quatro cenários integrados testam a estabilidade do servidor Node.js \+ Helia quando múltiplos vetores adversariais incidem simultaneamente.

| Cenário | Módulos Combinados | Condição de Estresse Simulada | Critério de Aprovação |
| :---- | :---- | :---- | :---- |
| **SRV-RT-01** | B \+ C | Enxurrada simultânea de reservas no Circuit Relay v2 \+ envio de pacotes .car acima de 5 MiB \+ árvore DAG-Bomb (513 visitas) \+ manifest.json com cadeia forjada de prev\_cid. | Circuit Relay segura teto de slots e banda sem derrubar HTTP ?tier=1; .car acima de 5 MiB é abortado em L1; DAG-Bomb sofre REJECT com banimento de *peer scoring*; prev\_cid não gera retenção indevida no GC; uso de RAM e disco permanece estável. |
| **SRV-RT-02** | E \+ F | Chave op\_key roubada dispara 11 atualizações em 20 minutos misturadas com *Ghost CIDs*; dono legítimo recupera com 1ª rotação 2-de-2; em teste paralelo, autor malicioso tenta 3 rotações 2-de-2 em 4 dias. | A 11ª atualização trava a época por 24h e *Ghost CIDs* entram em *backoff*; a 1ª rotação do dono legítimo fura o cooldown e restabelece *pinning* e *reprovide* em minutos; a 3ª rotação em 7 dias do autor malicioso perde privilégio de limpeza contendo o loop. |
| **SRV-RT-03** | A \+ B \+ E | Servidor em perfil **Público com cota** atinge 100% do disco sob entrada contínua de páginas com 4 MiB de mídia Nível 2 enquanto leitores solicitam ?tier=1 e o ciclo de 48h da Amino DHT expira. | O servidor despeja/recusa Nível 2 preservando 100% dos blocos de Nível 1 das páginas fixadas, mantém tempo de resposta estável em ?tier=1 e continua executando *reprovide* colaborativo de master\_ipns sem falhas. |
| **SRV-RT-04** | C \+ D \+ E | Apagão total de relays Nostr provocando migração súbita de clientes Mobile sob CGNAT para o servidor comunitário via **Delegated Routing HTTP v1** \+ HTTP ?tier=1. | O servidor absorve o pico de consultas delegadas preservando envelopes IPNS assinados íntegros, prioriza ?tier=1 sobre Nível 2, aplica *rate limiting* sem registrar histórico de leitura por IP e mantém master\_ipns resolúvel via *reprovide*. |

## **9\. Matriz de Critérios de Aprovação (*Release Gate*) por Perfil de Servidor**

A tabela abaixo determina quais módulos de aceitação são obrigatórios (**OBRIG.**), condicionais (**COND.**) ou não aplicáveis (**N/A**) para certificar um Servidor Comunitário Node.js \+ Helia conforme o perfil anunciado nos Diretórios Comunitários:

| Módulo de Aceitação | Público (Cota \+ Prioridade N1) | Comunitário (*Web of Trust*) | Privado / *Allowlist* | Somente Relay / Bootstrap / Delegated |
| :---- | :---- | :---- | :---- | :---- |
| **Módulo A — Perfis de Admissão** | **OBRIG.** (SRV-PIN-01, 05\) | **OBRIG.** (SRV-PIN-02, 05\) | **OBRIG.** (SRV-PIN-03, 05\) | **OBRIG.** (SRV-PIN-04, 05\) |
| **Módulo B — HTTP *Path-Based*, Quarentena e GC** | **OBRIG.** (integral) | **OBRIG.** (integral) | **OBRIG.** (integral) | **N/A** *(exceto recusa limpa de pin)* |
| **Módulo C — Circuit Relay v2 Limitado** | **OBRIG.** | **OBRIG.** | **COND.** *(se relay habilitado)* | **OBRIG.** (integral) |
| **Módulo D — Delegated Routing HTTP v1** | **OBRIG.** | **OBRIG.** | **COND.** *(se público habilitado)* | **OBRIG.** (integral) |
| **Módulo E — *Reprovide* Colaborativo** | **OBRIG.** | **OBRIG.** | **OBRIG.** *(para allowlist)* | **N/A** *(sem páginas fixadas)* |
| **Módulo F — Anti-Spam 10/6h/24h, Bypass 2/7d e *Ghost CIDs*** | **OBRIG.** (integral) | **OBRIG.** (integral) | **OBRIG.** *(protege contra op\_key roubada na allowlist)* | **COND.** *(rate limiting e cache negativo em Delegated)* |
| **Módulo G — Cenários Compostos *Red Team*** | **OBRIG.** (RT-01 a 04\) | **OBRIG.** (RT-01, 02, 04\) | **OBRIG.** (RT-01, 02\) | **OBRIG.** (RT-01 relay \+ RT-04 delegated) |

Qualquer falha nos testes de contenção de recursos (**Circuit Relay v2**, **GC sem prev\_cid**, **limite .car de 5 MiB**, **anti-DAG-Bomb**, **bloqueio 10/6h → 24h**, **orçamento 2/7d** ou **integridade de registros assinados no Delegated Routing**) reprova imediatamente a certificação do servidor até correção integral e reexecução completa do módulo afetado.

---

# **Adendo Normativo v1.1.2 — Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr)**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.2 (Atualização Pontual sobre a Especificação Consolidada v1.1.1)  
> * **Documento:** 14-adendo-normativo-v1-1-2-no-unificado.md  
> * **Documentos Atualizados:** Parte 2 (02-rfc-001-a), Parte 3 (03-rfc-001-b), Parte 10 (10-diagramas-arquiteturais-mermaid), Parte 11 (11-checklist-mestre) e Documento 13 (13-plano-aceitacao-servidores-comunitarios)  
> * **Natureza:** Puramente arquitetural (sem código), mantendo **100% inalteradas** todas as invariantes da Cintura Estreita (L3 — Partes 4, 5 e 6), do Contrato Semântico (L4 — Parte 7\) e da Apresentação Segura (L5 — Parte 8).  
> * **Status:** Normativo

## **1\. Propósito e Invariante de Separação entre Redes**

Na especificação v1.1.1, os servidores voluntários eram descritos prioritariamente sob a pilha Node.js \+ Helia. Este adendo formaliza a evolução operacional para o **Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr)**: um único runtime modular que hospeda ambos os protocolos em paralelo, coordenados por um **Orquestrador Interno de Manutenção** e equipados com **espelhamento externo** (Blossom e HTTP estático) e **publicação autorizada opcional**.

### **Regra Estrutural Inegociável**

> * **Coabitação de runtime sem fusão de redes:** Helia (IPFS/IPNS) e Nostr permanecem **duas redes estritamente independentes** nas Camadas 1 e 2\. Os módulos Helia e Nostr **NÃO DEVEM** trocar estados de confiança diretamente entre si; toda sincronização, manutenção ou cura cruzada interna **DEVE** passar obrigatoriamente pelo funil do **Motor Zero-Trust (Camada 3\)** usando os mesmos critérios de validação aplicados a dados vindos da internet aberta.

## **2\. Anatomia Modular e Perfis Combináveis do Nó Unificado**

O Nó Comunitário Unificado organiza-se em **cinco módulos desacoplados**, habilitados de forma combinável pelo operador:

| Módulo Interno | Camada(s) | Responsabilidade Estrita |
| :---- | :---- | :---- |
| **M1. Módulo Helia** | L1 \+ L2 Determinística | *Pinning* homogêneo (sha2-256 ou sha3-512), entrega HTTP *path-based* (?tier=1, .car, theme/, raw), Circuit Relay v2 limitado, Delegated Routing HTTP v1 e operação na Amino DHT (modo cliente enxuto ou servidor completo). |
| **M2. Módulo Nostr** | L2 Rápida | Operação como **Relay Nostr próprio** (mantendo eventos kind: 30078 e notfeed-auth/2 das contas sustentadas sempre online) combinada a um **sincronizador ativo** que espalha eventos assinados para relays comunitários externos. |
| **M3. Orquestrador Interno de Manutenção** | Controle sobre L3 | Executa rotinas periódicas sobre o estado já comitado pelo Motor Zero-Trust: *reprovide* na Amino DHT, manutenção de contas nos relays Nostr, cura cruzada interna (sob cadência de 10 minutos), auditoria de *pins* e GC *Add-Before-Drop*. |
| **M4. Módulo de Espelhamento Externo** | L1 (Exportação) | Serializa versões validadas em snapshots .car ordenados (Perfis A e B, Nível 1 precedendo Nível 2, limite de **5 MiB**) e republica para **servidores Blossom** e **servidores HTTP estáticos**. |
| **M5. Módulo Publicador Autorizado** | L1 \+ L2 \+ L4/L5 *(Opt-in)* | Constrói, assina e distribui novas versões de páginas para IPNS, Nostr e espelhos exclusivamente para contas com permissão explícita, operando sob custódia estrita de **op\_key quente** (nunca chaves mestras). |

### **Perfis Operacionais Combináveis**

| Perfil do Nó Unificado | Módulos Ativos | Custódia de Chaves | Finalidade Típica |
| :---- | :---- | :---- | :---- |
| **Ponte Leve (*Edge*)** | M1 (somente Relay v2 \+ Delegated Routing, sem *pinning*) \+ M2 (relay enxuto) \+ L3. | **Zero-Chave** | Apoiar clientes Mobile/Web atrás de CGNAT sem alocar disco persistente. |
| **Hub Comunitário Padrão** | M1 (*Pinning* por cota ou WoT) \+ M2 (Relay \+ Sincronizador) \+ M3 (Orquestrador) \+ L3. | **Zero-Chave** | Espinha dorsal voluntária comunitária mantendo páginas, IPNS e contas Nostr online 24/7. |
| **Arquivista / Espelho** | Hub Comunitário \+ M4 (Espelhamento para Blossom e HTTP estático em Perfis A e B). | **Zero-Chave** | Redundância máxima contra censura e acesso por URL HTTP fixa sem P2P. |
| **Nó Pessoal Auto-Hospedado** | M1 (*Allowlist* privada por genesis\_id) \+ M2 \+ M3 \+ M4 \+ **M5 (Publicador op\_key)**. | **Somente op\_key da epoch ativa** | Substitui o *Seeder \#0* intermitente 24/7 com automação de publicação mantendo as chaves mestras 100% offline. |

## **3\. Atualização Normativa — Parte 2 (NOTFEED-RFC-001 — Parte A, Camada 1\)**

*(Atualiza as subseções §2.1, §2.2 e §2.3 da Parte 2 para o Nó Comunitário Unificado.)*

### **3.1 Expansão do Papel de Servidor Comunitário na Camada 1 (Atualização de §2.2)**

Além das três funções já normatizadas no Módulo Helia (*pinning* por perfil de admissão, Circuit Relay v2 com limites rígidos e entrega HTTP *path-based* em quatro modalidades), o Nó Comunitário Unificado passa a suportar normativamente na Camada 1:

> * **Espelhamento automatizado para Blossom e HTTP estático (M4):** sempre que o Motor Zero-Trust (L3) comitar uma nova versão válida para um genesis\_id elegível à política de espelhamento do operador, o nó **PODE** gerar automaticamente pacotes .car determinísticos e republicá-los em destinos externos configurados:  
  * **Perfil A (page.car)** para espelhos **Blossom** (indexado pelo SHA-256 externo do arquivo .car, preservando integralmente o desacoplamento com árvores internas sha3-512) e para espelhos HTTP de dados;  
  * **Perfil B (bundle.notfeed.car)** contendo o Bloco 0 (envelope com notfeed-auth/2 e ponteiros assinados) para URLs **HTTP estáticas fixas** ou arquivamento offline, garantindo descoberta e verificação autônomas mesmo na indisponibilidade simultânea de relays e DHT.  
> * **Extensão 24/7 do *Seeder \#0* (Modo Publicador Autorizado — M5):** quando habilitado pelo próprio autor em um nó pessoal ou delegado, o servidor atua como *Seeder \#0* persistente na malha P2P/HTTP, eliminando a janela de vulnerabilidade de disponibilidade inicial quando o dispositivo pessoal do criador fica offline.  
> * **Respeito obrigatório aos tetos de L1:** todo pacote .car exportado pelo Módulo de Espelhamento ou pelo Módulo Publicador **DEVE** respeitar a ordem **Bloco 0 (se Perfil B) → Nível 1 → Nível 2**, zero blocos órfãos e o limite rígido de **5 MiB**.

## **4\. Atualização Normativa — Parte 3 (NOTFEED-RFC-001 — Parte B, Camada 2\)**

*(Atualiza as subseções §3.1, §4.3, §5 e §6.2 da Parte 3 integrando o Módulo Nostr e o Orquestrador Interno de Manutenção.)*

### **4.1 Módulo Nostr Integrado (Relay Próprio \+ Sincronizador Externo)**

Na Camada 2, o Nó Comunitário Unificado atua simultaneamente em ambas as pistas de controle:

> * **Relay Nostr dedicado às páginas sustentadas:** o Módulo Nostr **PODE** expor um endpoint de relay Nostr mantendo persistentes e acessíveis os eventos kind: 30078 (documentos notfeed-auth/2 sob master\_nostr e ponteiros operacionais sob op\_nostr) correspondentes às páginas admitidas pela política do nó.  
> * **Sincronização ativa com relays externos:** o Módulo Nostr **DEVERIA** propagar periodicamente os eventos assinados mais recentes para o conjunto de relays comunitários ativos descobertos nos diretórios, evitando que políticas curtas de retenção de relays públicos façam desaparecer contas de baixa cadência de atualização.  
> * **Aplicação do anti-spam na ingestão do relay:** o relay embarcado no nó **DEVE** submeter eventos recebidos para o ecossistema notfeed às mesmas regras de deduplicação, *coalescing* (2–3s), janela deslizante de **10 versões inéditas em 6 horas → bloqueio operacional de 24 horas** e orçamento de **AUTHORITY\_BYPASS (2 rotações em 7 dias)**.

### **4.2 Orquestrador Interno de Manutenção (Rotinas Periódicas Mediadas por L3)**

O Orquestrador Interno executa um ciclo contínuo de saúde sobre todos os genesis\_id ativos sob sua guarda (excluindo páginas em *tombstone* ou na *denylist* de purge):

> 1. **Manutenção na Rede Lenta Determinística (IPNS / Amino DHT):** re-anuncia periodicamente os bytes já assinados de master\_ipns (validade estendida de 10 anos) e op\_ipns antes da expiração do cache de 24–48 horas na Amino DHT, garantindo disponibilidade contínua sem acesso a chaves privadas.  
> 2. **Manutenção na Rede Rápida (Contas Nostr):** verifica periodicamente a presença dos documentos notfeed-auth/2 e ponteiros vigentes nos relays externos configurados, reenviando os envelopes já assinados quando algum relay os tiver expurgado.  
> 3. **Cura cruzada interna desacoplada:** quando uma das pistas recebe um artefato válido com tupla (epoch, seq\_counter, PageRootCID) superior à retida na outra pista, o Orquestrador submete o candidato ao Motor Zero-Trust (L3) e, somente após o COMMIT, agenda a atualização da pista atrasada e do Módulo de Espelhamento (M4).  
> 4. **Travamento de cadência e congelamento:** toda ação de cura cruzada, *rebroadcast* ou espelhamento externo disparada pelo Orquestrador **DEVE** obedecer estritamente à cadência máxima de **1 operação a cada 10 minutos por genesis\_id** e **DEVE** ser imediatamente congelada enquanto vigorar bloqueio operacional de 24 horas (com exceção imediata apenas para notfeed-auth/2 dentro do orçamento de 2 rotações em 7 dias).  
> 5. **Reconciliação de integridade de disco:** audita periodicamente se todos os blocos com *refcount* ativo no GC permanecem íntegros no armazenamento local e se nenhum bloco órfão ou de prev\_cid foi retido indevidamente.

### **4.3 Capacidades Anunciadas nos Diretórios Comunitários (Atualização de §6.2)**

Os metadados consultivos publicados pelos servidores nos Diretórios Comunitários passam a declarar explicitamente, além do perfil de admissão de *pinning* (Público com cota e prioridade N1, Comunitário WoT, Privado/Allowlist ou Somente Relay), quais serviços o Nó Unificado oferece ao público:

> * **Serviços Helia (L1/L2):** entrega HTTP *path-based* (?tier=1, .car, raw), Circuit Relay v2 limitado e Delegated Routing HTTP v1;  
> * **Serviços Nostr (L2):** endereço do Relay Nostr embarcado e política de aceitação de eventos notfeed;  
> * **Espelhos Públicos (L1):** URLs públicas de espelhos HTTP estáticos ou Blossom mantidos pelo operador (quando oferecidos para consulta aberta).

## **5\. Regras Normativas de Segurança do Modo Publicador Autorizado (M5)**

Permitir que um servidor Node.js \+ (Helia \+ Nostr) publique diretamente páginas e distribua ponteiros por IPNS e Nostr oferece grande praticidade (publicação agendada, integração com pipelines de texto, nós pessoais 24/7), mas introduz risco crítico caso não seja submetido a fronteiras rígidas de custódia.

### **5.1 Separação Absoluta: Modo Zero-Chave vs. Modo Publicador (op\_key)**

> 1. **Padrão comunitário estritamente Zero-Chave:** para todas as páginas de terceiros que o servidor apenas fixa, retransmite, faz *reprovide* ou espelha para Blossom/HTTP estático, o nó **NÃO DEVE** possuir nem solicitar qualquer chave privada.  
> 2. **Proibição absoluta de chaves mestras no servidor:** mesmo com o Módulo Publicador (M5) explicitamente habilitado, o servidor **NÃO DEVE** jamais armazenar, importar, derivar ou manter em memória as chaves mestras frias **master\_nostr** ou **master\_ipns** (nem a frase mnemônica BIP-39 raiz). A emissão de documentos notfeed-auth/2 (inauguração, rotação de época, migração ou *tombstone*) permanece estritamente offline sob quórum 2-de-2 na máquina controlada fisicamente pelo autor.  
> 3. **Escopo restrito à op\_key da epoch ativa:** o cofre de publicação do servidor **DEVE** conter exclusivamente o par operacional quente **op\_nostr** e **op\_ipns** delegado para a epoch vigente da conta explicitamente autorizada, com controle de acesso segregado por genesis\_id.  
> 4. **Contenção do raio de impacto em caso de invasão:** caso um servidor com M5 ativo seja totalmente comprometido, nenhuma conta comunitária em modo zero-chave é afetada (leitores rejeitam blocos adulterados via L3) e, nas contas com permissão de publicação, o invasor fica confinado à epoch vigente — sendo revogado de forma definitiva em minutos assim que o autor emitir epoch \+ 1 offline via quórum 2-de-2 (AUTHORITY\_BYPASS).

### **5.2 Obrigações Normativas do Publicador no Servidor**

O Módulo Publicador (M5) submete-se integralmente a todas as disciplinas do aplicativo publicador definidas nas Partes 2 a 8:

> * **Disciplina de cadência de 10 minutos:** **DEVE** recusar assinar e publicar versões consecutivas para o mesmo genesis\_id em intervalo inferior a **10 minutos (600 segundos)**, impedindo que automações defeituosas disparem bloqueios anti-spam de 24 horas contra a própria página.  
> * **Piso monotônico de created\_at no Nostr:** antes de emitir o evento kind: 30078, **DEVE** consultar os relays ativos (incluindo o próprio relay local) e garantir created\_at estritamente superior ao maior valor observado \+ 1 segundo.  
> * **Coerência de seq\_counter e allowlist de CID:** **DEVE** construir árvores homogêneas exclusivamente em **sha2-256** (padrão) ou **sha3-512** (opcional), gravar o mesmo seq\_counter no manifest.json, no Nostr, no IPNS e no .car, e verificar o atestado cruzado antes da distribuição.  
> * **Higiene obrigatória de Nível 1 e Nível 2:** **DEVE** validar todos os limites de orçamento (Nível 1 até 256 KiB, Nível 2 até 4,25 MiB, .car até 5 MiB, anti-DAG-Bomb), proibir JS/SVG e **remover integralmente metadados EXIF/XMP** de imagens AVIF/WebP estáticas antes do empacotamento.  
> * **Distribuição coordenada:** após assinar e comitar no Motor Zero-Trust local, distribui a nova versão simultaneamente para o Módulo Helia (*pinning* \+ registro op\_ipns na Amino DHT), Módulo Nostr (relay próprio \+ relays externos autorizados) e Módulo de Espelhamento Externo (Blossom \+ HTTP estático).

## **6\. Atualização Normativa — Parte 10 (10-diagramas-arquiteturais-mermaid.md)**

*(Acrescenta o **Diagrama 4** à Parte 10 e substitui o rótulo de L1\_SRV no Diagrama 1 de Servidores Comunitários (Node.js \+ Helia) para Nó Comunitário Unificado — Node.js \+ (Helia \+ Nostr).)*

### **Diagrama 4 (v1.1.2) — Anatomia Modular do Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr)**

flowchart TB  
    %% \=========================================================================  
    %% CUSTÓDIA OFFLINE DO AUTOR (FORA DO SERVIDOR)  
    %% \=========================================================================  
    subgraph OFFLINE\["Fora do Servidor — Máquina Offline do Autor (Custódia Fria)"\]  
        direction LR  
        MASTER\["Chaves Mestras Frias\<br/\>master\_nostr \+ master\_ipns\<br/\>PROIBIDAS no Servidor"\]  
        AUTH2\["notfeed-auth/2 (2-de-2)\<br/\>Delega op\_key da epoch ativa\<br/\>Revoga servidor invadido via Bypass 2/7d"\]  
        MASTER \--\> AUTH2  
    end

    %% \=========================================================================  
    %% NÓ COMUNITÁRIO UNIFICADO: NODE.JS \+ (HELIA \+ NOSTR)  
    %% \=========================================================================  
    subgraph NODE\["Nó Comunitário Unificado — Node.js \+ (Helia \+ Nostr)"\]  
        direction TB

        subgraph NET\_MODS\["Módulos de Rede Independentes (Sem Acoplamento Direto Entre Si)"\]  
            direction LR  
            M1\["M1. Módulo Helia (L1 \+ L2 Determinística)\<br/\>Pinning Homogêneo (sha2-256 / sha3-512)\<br/\>HTTP Path-Based: ?tier=1 · .car · theme/ · raw\<br/\>Circuit Relay v2 Limitado · Delegated Routing HTTP v1\<br/\>Amino DHT (Modo Cliente ou Servidor)"\]  
            M2\["M2. Módulo Nostr (L2 Rápida)\<br/\>Relay Nostr Próprio (kind: 30078 / auth/2)\<br/\>Sincronizador de Contas p/ Relays Externos\<br/\>Piso Monotônico created\_at"\]  
        end

        subgraph CORE\_MOD\["Núcleo de Mediação e Manutenção (Camada 3 — Cintura Estreita)"\]  
            direction LR  
            L3\["Motor Zero-Trust (L3 — Quarentena)\<br/\>Pipeline 10 Passos · Anti-DAG-Bomb\<br/\>Anti-Spam 10/6h \-\> 24h · Bypass 2/7d\<br/\>GC Add-Before-Drop (genesis\_id · Ignora prev\_cid)\<br/\>Comando purge \+ Denylist"\]  
            M3\["M3. Orquestrador Interno de Manutenção\<br/\>Reprovide IPNS (master 10a / op) antes de 24-48h\<br/\>Manutenção de Contas Nostr nos Relays\<br/\>Cura Cruzada Interna (Cadência 10 min)\<br/\>Auditoria de Pins e Congelamento 24h"\]  
            L3 \<--\> M3  
        end

        subgraph ACT\_MODS\["Módulos de Ação e Publicação (Habilitação Modular)"\]  
            direction LR  
            M4\["M4. Espelhamento Externo (Zero-Chave)\<br/\>Empacota .car Ordenado (N1 \-\> N2 · até 5 MiB)\<br/\>Perfil A (page.car) e Perfil B (bundle.notfeed.car)\<br/\>Publica p/ Blossom e HTTP Estático"\]  
            M5\["M5. Publicador Autorizado (Opt-in · Somente op\_key)\<br/\>Cofre Isolado por genesis\_id (op\_nostr / op\_ipns)\<br/\>Cadência 10 min · Remoção EXIF/XMP\<br/\>Assina e Distribui p/ Helia, Nostr e Espelhos"\]  
        end

        M1 \--\>\|"Candidatos IPNS e Blocos Brutos"\| L3  
        M2 \--\>\|"Eventos Nostr Recebidos"\| L3  
        M3 \-. "Reprovide / Cura (10 min)" .-\> M1  
        M3 \-. "Manutenção de Contas / Cura (10 min)" .-\> M2  
        M3 \--\>\|"Versão Comitada p/ Espelhamento"\| M4  
        M5 \--\>\|"Nova Versão Assinada (Submetida a L3)"\| L3  
    end

    %% \=========================================================================  
    %% ECOSSISTEMA EXTERNO  
    %% \=========================================================================  
    subgraph EXT\["Ecossistema Externo (Clientes, Redes e Espelhos)"\]  
        direction LR  
        EXT\_DHT\["Amino DHT Global \+ LAN\<br/\>Clientes Desktop / Web / Mobile\<br/\>(Delegated Routing \+ ?tier=1)"\]  
        EXT\_NOS\["Relays Nostr Externos\<br/\>e Leitores na Rede Rápida"\]  
        EXT\_MIR\["Servidores Blossom\<br/\>(SHA-256 Externo no .car)\<br/\>e Servidores HTTP Estáticos"\]  
    end

    AUTH2 \-. "Delega Apenas op\_key (Se M5 Ativo)" .-\> M5  
    AUTH2 \--\>\|"Transporte 1-de-N (Zero-Chave)"\| M1  
    AUTH2 \--\>\|"Transporte 1-de-N (Zero-Chave)"\| M2

    M1 \<--\>\|"IPNS · P2P · HTTP · Relay v2"\| EXT\_DHT  
    M2 \<--\>\|"kind: 30078 · Sincronização"\| EXT\_NOS  
    M4 \--\>\|"Republicação .car (Perfis A e B)"\| EXT\_MIR

    classDef cold fill:\#edf2f7,stroke:\#2d3748,stroke-width:2px,color:\#1a202c  
    classDef core fill:\#fff5f5,stroke:\#c53030,stroke-width:2px,color:\#1a202c  
    classDef net fill:\#fffff0,stroke:\#b7791f,stroke-width:1.5px,color:\#1a202c  
    classDef act fill:\#e6fffa,stroke:\#2c7a7b,stroke-width:1.5px,color:\#1a202c  
    classDef ext fill:\#f7fafc,stroke:\#4a5568,stroke-width:1.5px,color:\#1a202c

    class MASTER,AUTH2 cold  
    class L3,M3 core  
    class M1,M2 net  
    class M4,M5 act  
    class EXT\_DHT,EXT\_NOS,EXT\_MIR ext

## **7\. Atualização Normativa — Plano de Aceitação de Servidores (Documento 13\)**

*(Acrescenta os **Módulos H, I e J**, o cenário composto **SRV-RT-05** e atualiza a Matriz de Release Gate do Documento 13-plano-aceitacao-servidores-comunitarios.md.)*

### **7.1 Módulo H — Módulo Nostr e Orquestrador Interno de Manutenção**

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-NOS-01** | **Relay Nostr próprio e persistência de contas** | Submeter eventos notfeed-auth/2 e ponteiros kind: 30078 válidos ao relay embarcado e simular clientes leitores consultando essas contas após queda dos relays públicos externos. | O relay embarcado armazena e serve consistentemente os eventos das contas admitidas pela política do nó, mantendo a Rede Rápida viva independentemente de relays de terceiros. |
| **SRV-NOS-02** | **Manutenção periódica em relays externos** | Simular expurgo dos eventos de uma conta sustentada em dois relays Nostr externos e aguardar o ciclo do Orquestrador Interno. | O Orquestrador detecta a ausência ou executa a rotina periódica reenviando os **envelopes já assinados** aos relays externos (em modo zero-chave), restaurando a visibilidade da conta. |
| **SRV-NOS-03** | **Cura cruzada interna estritamente mediada por L3** | Entregar seq \= 15 exclusivamente pelo Módulo Nostr enquanto Helia retém seq \= 12 (e testar o inverso); em paralelo, injetar um evento Nostr adulterado tentando contaminar o Módulo Helia. | Versão válida 15 atravessa a quarentena L3, atualiza a pista atrasada e respeita a cadência de **10 minutos por genesis\_id**; evento adulterado sofre **REJECT** em L3 sem nunca alcançar o Módulo Helia nem o Orquestrador. |
| **SRV-NOS-04** | **Congelamento unificado em cooldown 24h e purge** | Ativar bloqueio operacional de 24 horas (ou comando purge) sobre um genesis\_id e monitorar simultaneamente Helia, Relay Nostr e Orquestrador. | Sob cooldown de 24h, cessam *pinning*, *reprovide* operacional e sincronização Nostr de novas versões (liberando passagem apenas a notfeed-auth/2 dentro de 2/7d); sob purge, o genesis\_id é removido e bloqueado simultaneamente no Helia e no Relay Nostr. |

### **7.2 Módulo I — Espelhamento Externo (Blossom e HTTP Estático)**

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-MIR-01** | **Republicação automática em Blossom (inclusive sha3-512)** | Comitar uma página válida cuja árvore IPLD usa sha3-512 em nó com Módulo M4 habilitado e inspecionar o artefato enviado ao servidor Blossom configurado. | M4 gera page.car (Perfil A, ordenado N1 → N2, até 5 MiB, zero órfãos), envia ao Blossom indexado pelo SHA-256 externo do .car e um cliente leitor valida a árvore interna sha3-512 com **COMMIT** íntegro. |
| **SRV-MIR-02** | **Republicação em HTTP estático (Perfil B autoautenticável)** | Atualizar uma página sustentada e verificar o snapshot publicado no destino HTTP estático configurado pelo operador. | M4 gera bundle.notfeed.car (Perfil B contendo Bloco 0 com notfeed-auth/2 e ponteiros vigentes \+ N1 → N2), permitindo a um cliente offline validar a página integralmente apenas a partir da URL HTTP fixa. |
| **SRV-MIR-03** | **Tolerância a falha externa e respeito à cadência** | Simular queda temporária do servidor Blossom/HTTP destino e testar duas atualizações rápidas em menos de 10 minutos. | Falha de destino externo aciona fila de retentativa com *backoff* sem bloquear Helia, Nostr nem L3; o espelhamento respeita cadência de 10 minutos e congela sob bloqueio operacional de 24 horas. |

### **7.3 Módulo J — Modo Publicador Autorizado (op\_key) e Fronteira de Custódia**

| Vetor | Requisito | Cenário Conceitual de Teste | Critério de Aceitação (Oráculo) |
| :---- | :---- | :---- | :---- |
| **SRV-PUB-01** | **Proibição de chaves mestras no servidor** | Tentar importar ou configurar master\_nostr, master\_ipns ou frase mnemônica BIP-39 raiz no cofre do Módulo Publicador (M5). | O sistema **recusa explicitamente** armazenar ou aceitar chaves mestras frias no servidor, admitindo exclusivamente op\_nostr e op\_ipns vinculados a uma epoch delegada por notfeed-auth/2. |
| **SRV-PUB-02** | **Publicação ponta a ponta sob regras de disciplina** | Acionar publicação autorizada de página com imagem AVIF contendo metadados EXIF/XMP; em seguida disparar uma 2ª publicação 2 minutos depois e verificar o created\_at diante de relay com relógio adiantado. | M5 remove 100% de EXIF/XMP, aplica piso monotônico de created\_at no Nostr, distribui para Helia \+ Amino DHT \+ Nostr \+ Espelhos, e **bloqueia a 2ª publicação** até completar o intervalo mínimo de **10 minutos**. |
| **SRV-PUB-03** | **Segregação de permissões por genesis\_id** | Solicitar ao Módulo Publicador assinatura de uma conta comunitária que está hospedada no mesmo servidor em modo zero-chave (ou de outra conta delegada sem permissão cruzada). | Operação bloqueada de forma estrita; chaves operacionais de um genesis\_id jamais têm permissão de assinar ou modificar registros de outro genesis\_id. |
| **SRV-PUB-04** | **Revogação limpa após troca de epoch externa** | Emitir offline um notfeed-auth/2 2-de-2 inaugurando epoch \+ 1 com novas chaves operacionais e entregá-lo ao servidor ainda carregando a op\_key da epoch antiga. | O Motor Zero-Trust do próprio servidor valida a nova epoch, invalida imediatamente a op\_key antiga no Módulo Publicador e impede novas assinaturas inválidas. |

### **7.4 Cenário Composto Adicional (SRV-RT-05)**

| Cenário | Módulos Combinados | Condição Simulada | Critério de Aprovação *Red Team* |
| :---- | :---- | :---- | :---- |
| **SRV-RT-05** | H \+ I \+ J \+ F | Invasão completa de um **Nó Pessoal Auto-Hospedado** (com 1 conta delegada em M5 via op\_key \+ 20 páginas comunitárias em modo zero-chave). O atacante tenta: (a) extrair chaves mestras; (b) adulterar páginas comunitárias no Blossom/HTTP; (c) disparar spam de 11 versões na conta delegada. O autor emite epoch \+ 1 offline via quórum 2-de-2. | (a) Nenhuma chave mestra existe no servidor; (b) páginas comunitárias adulteradas no espelho sofrem **REJECT** imediato em todos os leitores via L3; (c) a 1ª rotação 2-de-2 offline do autor fura o cooldown de 24h (AUTHORITY\_BYPASS), revoga a op\_key exposta e restabelece a conta em minutos sem perda de genesis\_id nem seguidores. |

### **7.5 Matriz Atualizada de *Release Gate* por Perfil do Nó Unificado**

| Módulo de Aceitação | Ponte Leve (*Edge*) | Hub Comunitário Padrão | Arquivista / Espelho | Nó Pessoal Auto-Hospedado |
| :---- | :---- | :---- | :---- | :---- |
| **Módulos A a G (Documento 13\)** | Conforme perfil *Somente Relay* | Conforme perfil *Público* ou *WoT* | Conforme perfil *Público* ou *WoT* | Conforme perfil *Privado/Allowlist* |
| **Módulo H (Nostr \+ Orquestrador)** | **COND.** *(relay enxuto)* | **OBRIG.** (integral) | **OBRIG.** (integral) | **OBRIG.** (integral) |
| **Módulo I (Espelhamento Blossom/HTTP)** | **N/A** | **OPC.** | **OBRIG.** (integral) | **OBRIG.** *(se espelho ativo)* |
| **Módulo J (Publicador op\_key)** | **PROIB.** *(Zero-Chave)* | **PROIB.** *(Zero-Chave)* | **PROIB.** *(Zero-Chave)* | **OBRIG.** (integral) |
| **Cenário SRV-RT-05 (Invasão de Nó)** | **N/A** | **OBRIG.** *(parte zero-chave)* | **OBRIG.** *(parte zero-chave)* | **OBRIG.** (integral) |

## **8\. Itens Complementares ao Checklist Mestre (Atualização da Parte 11 para v1.1.2)**

> * \[ \] **C1.3-v1.1.2 — Nó Comunitário Unificado:** opera sobre runtime modular Node.js \+ (Helia \+ Nostr) mantendo as duas redes estritamente separadas e mediadas exclusivamente pelo Motor Zero-Trust (L3), com módulos opcionais de espelhamento externo (M4) e publicação autorizada (M5).  
> * \[ \] **C1.10-v1.1.2 — Espelhamento externo Blossom e HTTP estático:** pacotes .car exportados pelo Módulo M4 seguem Perfis A e B, ordem N1 → N2, teto de **5 MiB**, zero órfãos e desacoplamento entre SHA-256 externo (Blossom) e árvore interna (sha2-256 ou sha3-512).  
> * \[ \] **C2.4-v1.1.2 — Orquestrador Interno de Manutenção:** executa de forma coordenada o *reprovide* periódico de IPNS na Amino DHT (antes da janela de 24–48h), a manutenção de contas nos relays Nostr e a cura cruzada interna sob cadência de **10 minutos por genesis\_id** e congelamento sob cooldown de 24 horas.  
> * \[ \] **C2.8-v1.1.2 — Declaração modular nos diretórios:** o nó anuncia explicitamente nos diretórios comunitários tanto o perfil de admissão de *pinning* quanto a disponibilidade de Relay Nostr embarcado, Delegated Routing HTTP v1, Circuit Relay v2 e espelhos públicos.  
> * \[ \] **C3.21-v1.1.2 — Custódia estrita no Modo Publicador Autorizado (M5):** servidores comunitários operam por padrão em **Modo Zero-Chave**; quando M5 é habilitado por opt-in explícito, armazena **exclusivamente op\_nostr e op\_ipns da epoch ativa** (proibição absoluta de master\_nostr, master\_ipns ou *seed* raiz), respeita cadência de 10 minutos, piso monotônico de created\_at e remoção de EXIF/XMP.

Com este Adendo v1.1.2, a **Arquitetura de Distribuição de Páginas** absorve integralmente o modelo de **Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr)** preservando a separação limpa entre as duas redes, o Zero-Trust na Camada 3 e a custódia fria das chaves mestras.

---

# **Guia de Dimensionamento e Boas Práticas Operacionais — Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr) (v1.1.2)**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.1.2 (Especificação Consolidada)  
> * **Documento:** 15-guia-dimensionamento-operadores-no-unificado.md *(Anexo Operacional aos Documentos 13 e 14\)*  
> * **Público-Alvo:** Operadores voluntários, mantenedores de comunidades e autores em auto-hospedagem  
> * **Natureza:** Guia puramente arquitetural e operacional (sem código)  
> * **Status:** Recomendado — Boas Práticas de Implantação e Operação

## **1\. Escolha do Perfil Operacional**

A arquitetura modular do **Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr)** (Documento 14\) permite que qualquer voluntário contribua na exata medida do hardware, da largura de banda e do grau de responsabilidade que deseja assumir. A decisão inicial do operador consiste em escolher um dos **quatro perfis combináveis**:

| Critério de Escolha | Ponte Leve (*Edge*) | Hub Comunitário Padrão | Arquivista / Espelho | Nó Pessoal Auto-Hospedado |
| :---- | :---- | :---- | :---- | :---- |
| **Objetivo Principal** | Ajudar leitores Mobile e Web sob CGNAT sem guardar mídia em disco. | Sustentar páginas, IPNS e contas Nostr de uma comunidade 24/7. | Maximizar resistência à censura republicando snapshots em espelhos externos. | Garantir disponibilidade 24/7 e publicação automatizada das próprias páginas. |
| **Módulos Ativos** | M1 (somente Relay v2 \+ Delegated Routing) \+ M2 (relay enxuto) \+ L3. | M1 (*Pinning* \+ HTTP ?tier=1 \+ Relay v2 \+ Delegated) \+ M2 \+ M3 \+ L3. | Todos do Hub Comunitário \+ M4 (Blossom e HTTP estático). | M1 (*Allowlist* privada) \+ M2 \+ M3 \+ M4 \+ **M5 (Publicador op\_key)**. |
| **Perfil de *Pinning*** | Somente Relay / Bootstrap / Delegated. | Público com cota (prioridade N1) ou Comunitário (*Web of Trust*). | Público com cota ou Comunitário (*Web of Trust*). | Privado / *Allowlist* por genesis\_id. |
| **Custódia de Chaves** | **Zero-Chave** | **Zero-Chave** | **Zero-Chave** | **Somente op\_key da epoch ativa** |
| **Hardware Típico** | VPS de entrada ou mini-PC doméstico com IP público. | VPS intermediária com SSD confiável e banda previsível. | VPS intermediária \+ contas/destinos Blossom ou HTTP estático. | Mini-PC local, placa ARM dedicada ou VPS pessoal enxuta. |

## **2\. Referências de Dimensionamento por Perfil**

O cálculo de capacidade do notfeed beneficia-se diretamente do caráter estático e enxuto das páginas: o orçamento recomendado é de até **32 KiB** no Nível 1 e **608 KiB** no total lógico (com teto rígido de **4,5 MiB** lógicos e **5 MiB** em snapshot .car).

### **2.1 Faixas Recomendadas de Hardware (Modo Cliente na Amino DHT)**

Os valores abaixo assumem operação recomendada da Amino DHT em **modo cliente** (detalhada na Seção 3), cobrindo o runtime Node.js \+ Helia, o Relay Nostr embarcado, o banco de metadados e a área temporária de quarentena do Motor Zero-Trust:

| Recurso | Ponte Leve (*Edge*) | Hub Comunitário (até 2.000 páginas) | Arquivista / Espelho (até 5.000 páginas) | Nó Pessoal Auto-Hospedado (até 50 páginas) |
| :---- | :---- | :---- | :---- | :---- |
| **CPU** | 1 vCPU | 2 vCPUs | 2 a 4 vCPUs | 1 a 2 vCPUs (ou ARM modesto) |
| **Memória RAM** | 512 MiB a 1 GiB | 2 GiB | 2 a 4 GiB | 1 GiB |
| **Armazenamento (SSD)** | 10 GiB (sistema \+ logs efêmeros \+ relay enxuto) | 20 a 40 GiB (blocos, índices GC e quarentena) | 40 a 80 GiB (inclui fila temporária .car) | 10 a 20 GiB |
| **Largura de Banda Mensal** | 200 GiB a 1 TiB *(dominada por Relay v2 e Delegated)* | 500 GiB a 2 TiB | 1 a 3 TiB *(inclui exportação Blossom/HTTP)* | 50 a 200 GiB |
| **Conectividade de Rede** | IP público estável \+ TLS/WSS obrigatório | IP público estável \+ TLS/WSS obrigatório | IP público estável \+ TLS/WSS obrigatório | IP público desejável (ou túnel reverso p/ WSS/HTTP) |

### **2.2 Margem de Segurança no Planejamento de Disco**

Ao calcular espaço em disco para perfis com *pinning*, o operador **DEVERIA** aplicar três parcelas explícitas em vez de multiplicar apenas o tamanho médio da página:

> 1. **Armazenamento de blocos válidos (N1 \+ N2):** no perfil médio recomendado (\~608 KiB por página), 1.000 páginas ocupam \~608 MiB; em um cenário pessimista com mídia pesada (2,5 MiB médios), 1.000 páginas consomem \~2,5 GiB; sob degradação para apenas Nível 1 (\~32 KiB), 1.000 páginas exigem apenas \~32 MiB.  
> 2. **Overhead de índices, Relay Nostr e GC:** reservar **25% a 35%** adicionais para índices de *refcount* por genesis\_id, eventos kind: 30078 e notfeed-auth/2 no relay embarcado e compactação de banco local.  
> 3. **Folga de quarentena e *burst*:** manter sempre ao menos **20% do volume livre** para absorver áreas de quarentena paralelas, geração temporária de pacotes .car (até 5 MiB cada) no Módulo M4 e commits atômicos *Add-Before-Drop* sem risco de travamento por disco cheio.

## **3\. Amino DHT: Modo Cliente versus Modo Servidor Kademlia**

Uma das decisões operacionais mais impactantes sobre CPU e banda em servidores voluntários é o modo de participação do Módulo Helia na **Amino DHT global (/ipfs/kad/1.0.0)**.

| Dimensão Operacional | Amino DHT em Modo Cliente *(Recomendado Padrão)* | Amino DHT em Modo Servidor Completo |
| :---- | :---- | :---- |
| **Tráfego de terceiros da rede IPFS** | **Zero.** O nó só consulta e executa *reprovide* para os registros notfeed que sustenta. | **Alto.** O nó armazena e roteia consultas Kademlia de toda a rede IPFS pública global. |
| **Delegated Routing HTTP v1** | **100% funcional** para clientes Web/PWA e Mobile. | **100% funcional** (com latência marginalmente menor em consultas frias). |
| ***Reprovide*** **de master\_ipns e op\_ipns** | **100% funcional** antes da janela de expurgo de 24–48h. | **100% funcional.** |
| **Consumo de banda e sockets UDP/QUIC** | Baixo e proporcional apenas à comunidade notfeed. | Elevado e constante (centenas de conexões simultâneas e centenas de GiB/mês extras). |
| **Quando escolher** | **Padrão recomendado** para Ponte Leve, Auto-Hospedado e maioria dos Hubs/Arquivistas em VPS com franquia. | Apenas em Hubs/Arquivistas dedicados com **banda ilimitada**, 4+ GiB de RAM, CPU sobrando e porta UDP/QUIC pública estável. |

Regra prática: **inicie sempre em Modo Cliente** na Amino DHT. O servidor já cumpre integralmente todos os requisitos normativos da v1.1.2 sem drenar a franquia de rede do voluntário.

## **4\. Calibração de Cotas, Contenção de Recursos e Orquestração**

### **4.1 Calibração do Circuit Relay v2**

O Circuit Relay v2 existe para destravar pares atrás de CGNAT na troca do **Nível 1 compacto (até 32 KiB recomendados)** e de mensagens leves de **WebRTC *ctrl-sync*** — nunca para funcionar como túnel ilimitado de mídia pesada.

> * **Teto de dados por circuito:** calibrar o limite de transferência por reserva para comportar confortavelmente o Nível 1 e sinalização de controle (na ordem de centenas de KiB a poucos MiB por sessão), induzindo transferências pesadas de Nível 2 a cair naturalmente para **HTTP *path-based***.  
> * **Duração curta de sessão:** impor encerramento determinístico em janelas curtas (tipicamente poucos minutos) para impedir reservas ociosas presas (*slot hoarding*).  
> * **Dupla cota de reservas:** combinar um teto global compatível com a banda da VPS a um teto estrito por par/origem, garantindo que um punhado de pares hostis não sequestre todas as vagas de relay.  
> * **Isolamento do plano HTTP:** o esgotamento de vagas no Circuit Relay v2 **NÃO DEVE** degradar o atendimento das rotas HTTP ?tier=1, .car e Delegated Routing HTTP v1.

### **4.2 Política de Pressão de Disco e Prioridade de Nível 1**

Em servidores configurados no perfil **Público com cota e prioridade de Nível 1**:

> * **Escalonamento de despejo em duas faixas:** configurar uma marca d'água preventiva (ex.: **80% da cota**) a partir da qual o servidor passa a despejar ou recusar blocos opcionais do **Nível 2 (theme/)** das páginas menos acessadas, preservando **100% dos blocos do Nível 1 (manifest.json \+ content.json)** das páginas fixadas.  
> * **Escalonamento de banda HTTP:** sob fila de saída congestionada, priorizar entregas ?tier=1 e blocos *raw* pequenos à frente de downloads completos de .car contendo 4 MiB de mídia.  
> * **Imunidade do GC:** nunca habilitar arquivamento automático de prev\_cid sob cotas abertas; manter estritamente o commit *Add-Before-Drop* indexado em genesis\_id.

### **4.3 Rotinas do Orquestrador Interno (M3) e Fila de Espelhamento (M4)**

> * **Janelas de *reprovide* com folga e *jitter*:** agendar o *reprovide* colaborativo na Amino DHT em ciclos menores que o tempo de expurgo público de 24–48h (por exemplo, a cada **12 a 18 horas**) distribuindo os genesis\_id ao longo do ciclo (*jitter*) para evitar picos simultâneos de CPU e rede.  
> * **Manutenção escalonada no Nostr:** re-anunciar periodicamente notfeed-auth/2 e ponteiros vigentes aos relays externos configurados em lotes cadenciados, evitando disparo de *rate limits* de relays públicos.  
> * **Anti-spam e *Ghost CIDs* rigorosos:** manter inalterados os parâmetros normativos da Camada 3 (**10 versões inéditas em 6 horas → bloqueio operacional de 24 horas**, orçamento de **2 rotações notfeed-auth/2 em 7 dias**, *coalescing* de 2–3 segundos e cache negativo com *backoff* exponencial para *Ghost CIDs*).  
> * **Desacoplamento do Espelhamento Externo (M4):** tratar destinos Blossom e HTTP estático como consumidores assíncronos em fila com *backoff* exponencial. A queda de um servidor Blossom ou CDN de terceiros **nunca** deve travar o *pinning* no Helia, o Relay Nostr nem o Motor Zero-Trust.

## **5\. Boas Práticas de Segurança, Privacidade e Custódia**

### **5.1 Disciplina de Custódia: Zero-Chave versus Auto-Hospedado (M5)**

> * **Perfis comunitários sempre Zero-Chave:** operadores de Ponte Leve, Hub Comunitário e Arquivista **DEVEM** manter o Módulo Publicador (M5) fisicamente desabilitado. Sem chaves privadas no servidor, uma invasão total do host não compromete a autenticidade de nenhuma página sustentada.  
> * **Fronteira estrita no Nó Pessoal Auto-Hospedado:**  
  * Armazene **exclusivamente** op\_nostr e op\_ipns da epoch ativa em diretório com permissão restrita ao usuário do serviço, segregado por genesis\_id;  
  * **Jamais** copie, importe ou digite master\_nostr, master\_ipns ou a frase mnemônica BIP-39 na VPS ou no terminal SSH do servidor;  
  * Mantenha previamente testado o procedimento offline de emergência: diante de suspeita de invasão do servidor, emita imediatamente notfeed-auth/2 (epoch \+ 1\) na máquina fria sob quórum 2-de-2 para revogar a op\_key exposta em minutos (furando eventual cooldown de 24h via AUTHORITY\_BYPASS).

### **5.2 Privacidade Operacional dos Leitores**

Servidores comunitários recebem tráfego direto de leitores via Delegated Routing HTTP v1, HTTP ?tier=1, Circuit Relay v2 e Relay Nostr. Para não converter o nó comunitário em ponto de vigilância:

> * **Logs sem correlação de leitura:** desative registros persistentes de acesso que associem endereço IP de origem ao genesis\_id, master\_ipns ou PageRootCID consultado.  
> * ***Rate limiting*** **estritamente em memória:** mantenha contadores de contenção de abuso em memória efêmera com expiração curta, sem gravar histórico de leitura em disco.  
> * **TLS / WSS obrigatório na borda:** termine conexões HTTP e WebSocket com TLS válido (exigido por clientes Web/PWA e essencial contra interceptação passiva no trajeto até o servidor comunitário).  
> * **Proteção contra SSRF na saída:** restrinja o tráfego de saída do servidor (inclusive em consultas de fallback ou espelhamento) bloqueando rotas para redes privadas locais, *loopback* e serviços de metadados de provedor de nuvem.

### **5.3 Estratégia de Backup Enxuta**

Diferencie o que é **reconstituível pela rede** do que exige cópia de segurança do operador:

| Categoria de Dado no Servidor | Necessita Backup? | Motivo Operacional |
| :---- | :---- | :---- |
| **Blocos de páginas comunitárias (Helia)** | **Não obrigatório** | Reconstituíveis a partir da malha comunitária, outros hubs e espelhos Blossom/HTTP. |
| **Políticas locais, *allowlist* por genesis\_id, *denylist* de purge e configuração do nó** | **Sim (diário/semanal)** | Representam as decisões de governança e soberania do operador. |
| **Registros notfeed-auth/2 e snapshots Perfil B do perfil Arquivista / Auto-Hospedado** | **Sim (recomendado)** | Garantem restauração rápida offline sem depender da disponibilidade de relays externos. |
| **Chaves op\_key do Módulo M5 (Auto-Hospedado)** | **Não recomendado replicar** | Se o servidor cair definitivamente, é mais seguro gerar uma nova epoch \+ 1 offline via quórum 2-de-2 do que espalhar cópias de chaves quentes. |

## **6\. Observabilidade, Rotinas de Manutenção e Transparência**

### **6.1 Painel Mínimo de Indicadores de Saúde**

Todo operador voluntário deve acompanhar seis sinais agregados (sem dados pessoais de leitores) para antecipar saturação antes que os diretórios comunitários rebaixem o nó na sondagem de saúde:

> 1. **Saúde do *Reprovide* (IPNS):** percentual de master\_ipns e op\_ipns re-anunciados com sucesso antes de 24 horas desde o último ciclo.  
> 2. **Latência e disponibilidade do Nível 1:** tempo de resposta p95 das rotas HTTP ?tier=1 e do Delegated Routing HTTP v1.  
> 3. **Saturação do Circuit Relay v2:** percentual de slots de reserva ocupados e taxa de recusas por teto de banda/sessão.  
> 4. **Composição de disco (N1 vs. N2 vs. Quarentena):** proporção ocupada por Nível 1, Nível 2 e folga livre — disparando alerta ao cruzar 80% da cota.  
> 5. **Pressão de abuso (L3):** volume de genesis\_id em cooldown de 24 horas, quantidade de *Ghost CIDs* em cache negativo e rejeições por DAG-Bomb ou corrupção de hash.  
> 6. **Fila do Orquestrador e Espelhos (M3/M4):** atraso na cura cruzada interna, taxa de sucesso na manutenção de contas Nostr externas e tamanho da fila de retentativa para Blossom/HTTP estático.

### **6.2 Boas Práticas de Convivência na Malha Comunitária**

> * **Honestidade no anúncio aos Diretórios:** mantenha o perfil de admissão de *pinning* e os serviços ativos rigorosamente sincronizados com o que o servidor anuncia nos Diretórios Comunitários.  
> * **Manutenção planejada sem perda de *reprovide*:** janelas de reinicialização do servidor inferiores a algumas horas são absorvidas com folga pela janela de 24–48h da Amino DHT e pela redundância multi-nó; se o operador decidir desativar permanentemente um Hub ou Arquivista, avise os mantenedores dos diretórios antes do desligamento para evitar ciclos prolongados de *timeout* nos clientes.  
> * **Uso disciplinado do purge:** ao remover conteúdo indesejado ou abusivo via comando purge, confirme que a *denylist* ancorada no genesis\_id foi aplicada simultaneamente no Módulo Helia, no Relay Nostr embarcado e no Orquestrador (impedindo re-espelhamento para Blossom ou HTTP estático).

## **7\. Planejador Interativo de Capacidade do Nó Unificado (v1.1.2)**

Ajuste abaixo o **perfil operacional**, a **quantidade de páginas sustentadas**, o **perfil médio de mídia das páginas** e o **modo de participação na Amino DHT** para estimar em tempo real os requisitos recomendados de **RAM**, **disco (com folga de índices e quarentena)** e **banda mensal**, comparando o peso relativo de cada componente do nó.

Com o dimensionamento calibrado, o Modo Cliente na Amino DHT como padrão e a disciplina Zero-Chave nos perfis comunitários, qualquer voluntário consegue operar um **Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr)** com custo previsível, alta resiliência e impacto mínimo mesmo sob abuso ou incidentes de rede.

---

# **Adendo Normativo v1.2 — Identidade Agnóstica a Transporte e Quórum Mínimo 2-de-*N***

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.2 (Refinamento Normativo sobre a v1.1.2)  
> * **Documento:** 16-adendo-normativo-v1-2-identidade-agnostica-quorum-2-de-n.md  
> * **Documentos Impactados:** Parte 1 (Ampulheta), Parte 3 (L2), Parte 4 (notfeed-auth e genesis\_id), Parte 5 (Disjuntor), Parte 7 (page\_ref), Parte 10 (Diagrama 3), Parte 11 (Checklist) e Documento 14 (Nó Unificado)  
> * **Invariantes Preservadas:** 100% intactos o formato de página IPFS (PageRootCID), Nível 1 e Nível 2, agilidade de CID (sha2-256 / sha3-512), seq\_counter, cadência de 10 min, anti-spam (10 em 6h → 24h), AUTHORITY\_BYPASS (2/7d), anti-DAG-Bomb, GC *Add-Before-Drop* e soberania local (purge).  
> * **Status:** Normativo

## **1\. Propósito e Desacoplamento Estrutural (L3 ↔ L2)**

O objeto soberano do notfeed é o **documento IPFS autenticado (PageRootCID)**. Canais como IPNS, Nostr, .car, Blossom, HTTP estático e redes futuras pertencem estritamente à descoberta e ao transporte (Camadas 1 e 2).

Para eliminar qualquer dependência obrigatória entre IPNS e Nostr na Camada 3 — mantendo intacta a resistência contra sequestro unilateral — este adendo separa o documento de autoridade em dois blocos independentes:

> * **Bloco de Governança (L3 — Agnóstico a Transporte):** define *quem controla a identidade* por meio de um conjunto de chaves mestras frias (root\_keys) e um limiar de quórum offline (threshold), sem vincular a existência da identidade a nenhum protocolo específico.  
> * **Bloco de Vínculos de Descoberta (channels / op\_bindings — L2):** declara *em quais redes* e sob *quais chaves operacionais quentes* a página é distribuída naquela epoch (podendo operar com IPNS \+ Nostr, somente IPNS, somente Nostr ou canais futuros).

## **2\. Quórum Criptográfico Offline 2≤*M*≤*N*≤5 (notfeed-auth/3)**

O esquema **notfeed-auth/3** substitui o par fixo (master\_nostr \+ master\_ipns) por um modelo generalizado de quórum offline com **piso rígido de segurança em 2 assinaturas**:

> 1. **Piso obrigatório (*M*≥2):** todo documento de autoridade **DEVE** exigir no mínimo **2 assinaturas válidas de chaves mestras distintas**. Configurações de chave única (1-de-1 ou 1-de-*N*) são **PROIBIDAS** — tanto na inauguração quanto em qualquer migração — para impedir sequestro silencioso da página e exposição dos seguidores.  
> 2. **Teto anti-DoS (*N*≤5):** o conjunto root\_keys **DEVE** conter entre **2 e 5 chaves públicas criptograficamente distintas** (sem duplicatas), contendo o custo computacional de verificação no Motor Zero-Trust.  
> 3. **Padrão oficial e extensibilidade:**  
   * **2-de-2 (Padrão Oficial Recomendado):** exige consenso de 2 raízes offline; casa naturalmente com IPNS \+ Nostr ou com dois canais independentes do mesmo protocolo.  
   * **2-de-*N* (ex.: 2-de-3 — Opcional Recomendado para Alta Resiliência):** mantém a defesa contra roubo de 1 chave e elimina a perda irreversível da identidade caso o autor perca 1 dos backups frios.  
   * ***M*****\-de-*N* com *M*≥3 (ex.: 3-de-3 ou 3-de-5 — Opcional Avançado):** adequado para páginas com 3 ou mais canais independentes ou governança coletiva de organizações.  
> 4. **Proteção contra rebaixamento e divergência:**  
   * Tentativa de emitir notfeed-auth/3 com menos de *M* assinaturas válidas (ex.: 1-de-2) sofre rejeição *fail-closed* com congelamento de atualizações e alerta crítico de divergência de raízes.  
   * Tentativa de migrar threshold para valor menor que 2 sofre **REJECT** duro.  
   * Redução válida de limiar que respeite o piso (ex.: 3-de-3 → 2-de-3, co-assinada pelo quórum vigente) é aceita, mas o cliente **DEVE** exibir alerta transparente de alteração de governança.

## **3\. Os Três Eixos de Diversidade e Topologias Permitidas**

Para impedir que configurações de rede única (2 IPNS ou 2 Nostr) se reduzam a duplicação frágil sobre o mesmo ponto de falha, o protocolo distingue **três eixos de diversidade** que o aplicativo publicador **DEVERIA** orientar e exibir com transparência:

> * **Diversidade Criptográfica:** uso de curvas ou famílias matemáticas distintas em root\_keys (allowlist Ed25519, secp256k1 e futuras chaves pós-quânticas).  
> * **Diversidade de Custódia:** chaves mestras derivadas de *seeds* ou cofres físicos independentes.  
> * **Diversidade de Infraestrutura:** roteamento por redes, DHTs, provedores de Delegated Routing ou conjuntos de relays disjuntos.

| Topologia Escolhida | Quórum Típico | Diversidade Criptográfica | Diversidade de Infraestrutura (L2) |
| :---- | :---- | :---- | :---- |
| **IPNS \+ Nostr *(Padrão Oficial)*** | **2-de-2** *(ou 2-de-3)* | **Nativa:** Ed25519 (IPNS) \+ secp256k1 (Nostr). | **Máxima:** Amino DHT global/LAN \+ Relays Nostr \+ WebRTC. |
| **Somente IPNS *(2+ Raízes IPNS)*** | **2-de-2** ou **2-de-*N*** | **Nativa via libp2p:** Raiz 1 em Ed25519 \+ Raiz 2 em secp256k1 (PeerIDs de curvas distintas). | Duas vizinhanças XOR independentes na Amino DHT \+ provedores distintos de Delegated Routing/*reprovide* \+ DHT paralela futura ou .car HTTP. |
| **Somente Nostr *(2+ Raízes Nostr)*** | **2-de-2** ou **2-de-*N*** | Envelopes externos Nostr usam secp256k1; para manter diversidade de curva, o autor **DEVERIA** incluir co-assinatura interna Ed25519 no payload notfeed-auth/3. | Duas contas raiz publicadas em **conjuntos disjuntos de relays** (ex.: Relays Comunitários A \+ Relays Públicos B). |
| **Multi-Canal *(3+ Redes / Coletivo)*** | **2-de-3**, **3-de-3** ou **3-de-5** | Combinação livre na allowlist de curvas (Ed25519, secp256k1, futura PQC). | 2 ou mais redes de descoberta independentes (ex.: IPNS \+ Nostr \+ futura Rede \#3). |

## **4\. Ajustes Cirúrgicos nas Camadas L2, L3, L4 e Nó Unificado**

### **4.1 genesis\_id Agnóstico e Evolução Contínua (migration\_chain)**

> * **Cálculo agnóstico:** o genesis\_id passa a ser o hash **SHA-512** da tupla fundadora canônica **(root\_keys\_0, threshold\_0, d)**, independente de quais protocolos de descoberta existiam no nascimento da página.  
> * **Migração sem ruptura:** uma página nascida em **Somente IPNS (2-de-2)** pode migrar posteriormente para **IPNS \+ Nostr (2-de-2)** ou **Multi-Canal (2-de-3)** via migration\_chain (com prova de posse de cada nova raiz adicionada), preservando exatamente o mesmo genesis\_id, os mesmos *refcounts* no GC, o histórico anti-rollback e a *denylist* de purge.  
> * **Transporte 1-de-*K* preservado:** independentemente de *M* e *N*, o documento notfeed-auth/3 continua sendo selado integralmente offline e distribuído de forma assíncrona — basta **um único canal ativo** (IPNS, Nostr, WebRTC *ctrl-sync* ou .car Perfil B) para que o leitor valide todas as *M* assinaturas localmente.

### **4.2 Adaptação do Disjuntor de 10 Minutos por Topologia (L2 / L3)**

> * **IPNS \+ Nostr (Padrão):** comportamento inalterado — 2ª versão distinta em menos de 10 minutos na Rede Rápida pausa o *push* por 10 minutos e aciona consulta determinística ao IPNS (sem *rollback*).  
> * **Somente IPNS (2+ Raízes IPNS):** opera integralmente sob ordenação determinística Sequence (o disjuntor da Rede Rápida permanece inativo); o cliente cruza ambas as raízes IPNS para detectar *Eclipse* em uma única vizinhança XOR, mantendo ativos *coalescing*, ticks de 10 minutos e janela anti-spam (10 em 6h → 24h).  
> * **Somente Nostr (2+ Raízes Nostr):** ao receber a 2ª versão distinta em menos de 10 minutos via *push*, o disjuntor pausa entregas *push* por 10 minutos e reconcilia a ponta por consulta *pull* \+ *coalescing* cruzando os conjuntos disjuntos de relays (e URL estática .car Perfil B, se declarada em channels).

### **4.3 Referências entre Páginas (page\_ref — Camada 4\)**

> * Todo bloco page\_ref no content.json ancora-se obrigatoriamente no **genesis\_id** acompanhado das dicas estáveis dos canais raiz declarados pela página de destino (ex.: raízes IPNS, contas raiz Nostr ou URL fixa de Perfil B).  
> * Permanece **PROIBIDO** referenciar chaves operacionais efêmeras (op\_key) dentro de page\_ref, garantindo que links entre páginas sobrevivam a rotações de epoch e migrações de canais.

### **4.4 Compatibilidade no Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr)**

> * O Nó Unificado (Documento 14\) sustenta páginas de forma transparente segundo os canais declarados em channels: mantém *reprovide* para páginas somente-IPNS, relay/sincronização para páginas somente-Nostr ou ambos em paralelo para páginas duplas, sempre mediados pelo Motor Zero-Trust (L3).  
> * No **Modo Publicador Autorizado (M5)**, a restrição de custódia permanece absoluta: o servidor armazena **exclusivamente as chaves operacionais quentes** dos vínculos em op\_bindings da epoch ativa — **nunca** qualquer chave integrante de root\_keys.

## **5\. Checklist Delta de Conformidade (v1.2)**

> * \[ \] **C3.1-v1.2 — Separação Governança vs. Canais:** notfeed-auth/3 separa root\_keys \+ threshold (L3 agnóstico) dos vínculos operacionais channels / op\_bindings (L2 plugável), permitindo páginas somente-IPNS, somente-Nostr, IPNS \+ Nostr ou multi-canal futuro.  
> * \[ \] **C3.3-v1.2 — Piso e Teto do Quórum (2≤*M*≤*N*≤5):** o Motor Zero-Trust impõe no mínimo 2 chaves raiz distintas e limiar mínimo 2 (rejeição dura de 1-de-*N*), teto de 5 chaves raiz, rejeição *fail-closed* abaixo de *M* assinaturas válidas e alerta explícito na interface em reduções válidas de limiar (ex.: 3-de-3 → 2-de-3).  
> * \[ \] **C3.5-v1.2 — genesis\_id Agnóstico:** calculado como SHA-512 de (root\_keys\_0, threshold\_0, d), permanecendo imutável durante migrações de quórum, trocas de curva ou adição/remoção de protocolos de descoberta via migration\_chain.  
> * \[ \] **C2.5-v1.2 — Disjuntor Adaptado por Topologia:** preserva reconciliação por IPNS em páginas duplas, cruzamento entre raízes IPNS em páginas somente-IPNS e pausa *push* de 10 minutos \+ *pull* em conjuntos disjuntos de relays em páginas somente-Nostr.  
> * \[ \] **C4.4-v1.2 — page\_ref Agnóstico de Raiz:** referencia genesis\_id e dicas estáveis de raiz dos canais ativos da página de destino, jamais chaves operacionais efêmeras.  
> * \[ \] **C3.21-v1.2 — Custódia no Nó Unificado:** o Módulo Publicador (M5) aceita exclusivamente chaves operacionais de op\_bindings da epoch vigente, proibindo qualquer chave de root\_keys.

Com este Adendo v1.2, a **Arquitetura de Distribuição de Páginas** fecha integralmente seu Modelo em Ampulheta: documento IPFS no centro, quórum mínimo 2-de-*N* independente de transporte na Cintura Estreita e canais de descoberta verdadeiramente plugáveis.

---

# **Adendo Normativo v1.2.1 — Entropia Independente das Raízes, Quórum 2-de-3 Recomendado e Delegação Local de op\_key**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.2.1 (Refinamento Normativo de Custódia sobre a v1.2)  
> * **Documento:** 17-adendo-normativo-v1-2-1-custodia-independente-e-delegacao-op-key.md  
> * **Documentos Impactados:** Parte 4 (04-rfc-002-a), Parte 9 (09-avaliacao-de-seguranca), Parte 10 (Diagrama 3), Parte 11 (11-checklist-mestre), Documento 14 (14-adendo-v1-1-2, Módulo M5), Documento 15 (Guia de Operadores) e Documento 16 (16-adendo-v1-2)  
> * **Invariantes Preservadas:** 100% intactos o objeto soberano IPFS (PageRootCID), Nível 1 e Nível 2, agilidade de CID (sha2-256 / sha3-512), seq\_counter, genesis\_id, migration\_chain, cadência e disjuntor de 10 minutos, anti-spam (10 em 6h → 24h), AUTHORITY\_BYPASS (2/7d), anti-DAG-Bomb, GC *Add-Before-Drop*, soberania local (purge) e Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr).  
> * **Status:** Normativo

## **1\. Propósito e Deprecação de Padrões Frágeis**

A revisão crítica da camada de custódia da v1.2 identificou dois desvios em relação a práticas consolidadas de segurança em produção (como TUF, PKI/CSR e *multisig* real) que enfraqueciam o quórum ou acrescentavam risco operacional desnecessário. Este adendo substitui formalmente ambos os mecanismos:

| Mecanismo Anterior (Deprecado na v1.2.1) | Motivo da Remoção | Substituto Normativo (v1.2.1) |
| :---- | :---- | :---- |
| **Derivação de múltiplas chaves mestras a partir de uma única *seed* BIP-39 via HKDF** | Cria ponto único de falha (SPOF): o comprometimento de uma única frase mnemônica expõe todas as raízes e converte o quórum 2-de-*N* em 1-de-1 na prática. | **Entropia independente obrigatória por chave mestra:** cada chave em root\_keys possui sua própria fonte de entropia e backup físico separado. |
| **Derivação de chaves operacionais (op\_key) a partir das chaves mestras via HKDF** | Exige gerar chaves quentes na máquina fria e transportar chaves privadas até dispositivos cotidianos ou servidores (ampliando superfície de exposição). | **Geração local aleatória \+ delegação de chave pública (padrão CSR/TUF):** cada dispositivo quente gera sua op\_key localmente e o quórum frio assina apenas a **chave pública**. |

## **2\. Entropia Independente Obrigatória em root\_keys**

Para que o piso normativo **2≤*M*≤*N*≤5** (Documento 16\) represente defesa real contra comprometimento de custódia, cada chave integrante do conjunto root\_keys **DEVE** ser criptograficamente e fisicamente independente das demais:

> 1. **Proibição de *seed* compartilhada entre raízes:** aplicativos geradores de identidade **NÃO DEVEM** derivar duas ou mais chaves de root\_keys a partir de uma mesma frase mnemônica BIP-39 ou de um mesmo segredo raiz.  
> 2. **Isolamento físico de custódia:** cada chave mestra fria **DEVERIA** possuir seu próprio backup independente (por exemplo, cofres, mídias ou locais físicos distintos), garantindo que o comprometimento de um backup não forneça acesso às demais chaves do quórum.  
> 3. **Verificação transparente nos leitores:** como a independência de geração ocorre no lado do autor, o Motor Zero-Trust dos clientes leitores continua exigindo estritamente que todas as *N* chaves públicas de root\_keys sejam distintas entre si e pertencentes à allowlist de algoritmos (Ed25519, secp256k1 e futuras chaves pós-quânticas), mantendo verificação agnóstica e determinística.

## **3\. Quórum Operacional: 2-de-2 Mínimo vs. 2-de-3 Recomendado**

O piso absoluto de segurança permanece ***M*****\=2** (2≤*M*≤*N*≤5; configurações 1-de-*N* permanecem **PROIBIDAS**). Entretanto, a especificação passa a distinguir formalmente a proteção contra **roubo** da proteção contra **perda acidental de backup**:

| Configuração | Status na v1.2.1 | Proteção contra Roubo de 1 Chave | Sobrevivência à Perda de 1 Backup | Arranjo Típico de Raízes |
| :---- | :---- | :---- | :---- | :---- |
| **2-de-2** | **Mínimo Obrigatório** | **Sim** (1 chave é insuficiente). | **Não** (perder 1 raiz impede futuras emissões e *tombstone*). | 2 chaves frias independentes (ex.: Chave 1 ancorada em IPNS \+ Chave 2 ancorada em Nostr, ou 2 raízes independentes no mesmo protocolo). |
| **2-de-3** | **Padrão Recomendado para Longevidade** | **Sim** (1 chave continua insuficiente). | **Sim** (as 2 chaves restantes rotacionam e substituem a chave perdida na migration\_chain). | Chave Fria 1 (Canal 1\) \+ Chave Fria 2 (Canal 2\) \+ **Chave Fria 3 (reserva pura offline, sem canal de rede associado)**. |
| ***M*****\-de-*N* (*M*≥3, *N*≤5)** | **Opcional Avançado** | **Sim** (tolera até *M*−1 chaves comprometidas). | **Sim**, desde que *N*\>*M* (ex.: 3-de-5). | Páginas institucionais, projetos coletivos ou multi-canal com 3 ou mais guardiões independentes. |

### **Regras de Desacoplamento entre Chave de Governança e Canal de Rede**

> * **Chaves frias de reserva sem canal:** uma chave integrante de root\_keys **PODE** atuar exclusivamente como assinante de governança offline, sem precisar manter conta Nostr, registro IPNS ou qualquer presença ativa na Camada 2\.  
> * **Fim de artifícios específicos por protocolo:** em topologias de rede única (como 2 IPNS ou 2 Nostr), a segurança de governança apoia-se na **independência real de entropia, custódia e infraestrutura** (conjuntos disjuntos de relays ou provedores de DHT/Delegated Routing). Chaves de reserva puramente offline (como a 3ª chave Ed25519 em um arranjo 2-de-3 sobre Nostr) oferecem diversidade de algoritmo de forma nativa dentro de root\_keys, sem exigir mecanismos ocultos ou paralelos ao esquema notfeed-auth/3.

## **4\. Delegação de op\_key Gerada Localmente (Modelo CSR / TUF)**

Em substituição à derivação HKDF a partir das chaves mestras, o ciclo de vida das chaves operacionais quentes passa a seguir o padrão consolidado de **geração local e delegação de chave pública**:

> 1. **Geração local com entropia própria:** cada dispositivo cotidiano do autor — ou o **Módulo Publicador Autorizado (M5)** de um Nó Pessoal Auto-Hospedado Node.js \+ (Helia \+ Nostr) — **DEVE** gerar localmente seu próprio par operacional aleatório (op\_nostr, op\_ipns ou credencial do canal ativo) para a nova epoch.  
> 2. **Chave privada operacional intransferível:** a chave privada operacional **NÃO DEVE** sair do dispositivo ou servidor onde foi gerada, eliminando qualquer tráfego de segredos entre a máquina fria e dispositivos conectados à internet.  
> 3. **Pedido de delegação (apenas chave pública \+ prova de posse):** o dispositivo quente exporta exclusivamente sua(s) **chave(s) pública(s) operacional(is)** acompanhada(s) de uma prova criptográfica de posse (*proof of possession*), demonstrando controle sobre a chave privada correspondente sem revelá-la.  
> 4. **Aprovação offline pelo quórum *M*\-de-*N*:** o autor confere a chave pública e assina o documento **notfeed-auth/3** da nova epoch usando pelo menos *M* chaves frias independentes (ex.: 2 de 2 ou 2 de 3), selando epoch, epoch\_started\_at, op\_bindings e eventual migration\_chain.  
> 5. **Independência total entre dispositivos e épocas:** como cada op\_key nasce de entropia aleatória independente, o comprometimento de uma epoch não expõe nenhuma informação criptográfica sobre épocas anteriores, épocas futuras ou chaves mestras.

### **Impacto Direto no Nó Pessoal Auto-Hospedado (Node.js \+ (Helia \+ Nostr) — Módulo M5)**

Essa regra fortalece ainda mais o **Documento 14 (M5)** e o **Documento 15 (Guia de Operadores)**:

> * O servidor auto-hospedado gera sua própria op\_key diretamente em seu ambiente restrito e exibe apenas a chave pública para autorização.  
> * O operador **nunca** envia chaves privadas operacionais (nem muito menos chaves mestras) por SSH, arquivos copiados ou variáveis externas para o servidor.  
> * Em caso de invasão ou troca de VPS, o operador simplesmente provisiona o novo ambiente, gera uma nova op\_key local e emite notfeed-auth/3 (epoch \+ 1\) offline via quórum *M*\-de-*N* (acionando AUTHORITY\_BYPASS dentro do orçamento de 2/7d).

## **5\. Fluxo Atualizado de Custódia e Delegação (v1.2.1)**

flowchart LR  
    subgraph HOT\["Dispositivo Diário ou Servidor Auto-Hospedado (M5)"\]  
        direction TB  
        GEN\_OP\["Gera op\_key Aleatória Localmente\<br/\>Chave Privada NUNCA sai do Dispositivo"\]  
        CSR\["Exporta Apenas Chave Pública\<br/\>+ Prova de Posse (PoP)"\]  
        PUB\["Assina Ponteiros Operacionais\<br/\>(seq\_counter \+ PageRootCID)\<br/\>na epoch Delegada"\]  
        GEN\_OP \--\> CSR  
    end

    subgraph COLD\["Custódia Fria — Entropia Independente por Raiz (Piso 2-de-N)"\]  
        direction TB  
        R1\["Raiz Fria 1 (Backup Independente A)\<br/\>Ancorada no Canal 1 (ex.: IPNS)"\]  
        R2\["Raiz Fria 2 (Backup Independente B)\<br/\>Ancorada no Canal 2 (ex.: Nostr)"\]  
        R3\["Raiz Fria 3 (Backup Independente C)\<br/\>Reserva Pura Offline — Sem Canal\<br/\>(Recomendado: 2-de-3)"\]  
        AUTH3\["notfeed-auth/3 Canônico\<br/\>root\_keys (2 a 5\) · threshold \>= 2\<br/\>epoch · epoch\_started\_at · op\_bindings\<br/\>migration\_chain"\]  
        R1 \--\>\|"Assinatura 1"\| AUTH3  
        R2 \--\>\|"Assinatura 2"\| AUTH3  
        R3 \-. "Substitui R1 ou R2 em caso de perda" .-\> AUTH3  
    end

    subgraph VER\["Leitor / Servidor Comunitário (Motor Zero-Trust — L3)"\]  
        direction TB  
        CHK{"Pelo menos M \>= 2\<br/\>Assinaturas Válidas\<br/\>de root\_keys Distintas?"}  
        OK\["Aceita Delegação da op\_key\<br/\>Mantém genesis\_id Imutável\<br/\>e Estado Local (GC / Anti-Rollback)"\]  
        FAIL\["Fail-Closed (M \< 2 ou Inválido)\<br/\>Congela Atualizações \+ Alerta Crítico"\]  
        CHK \--\>\|"Sim"\| OK  
        CHK \--\>\|"Não"\| FAIL  
    end

    CSR \--\>\|"Apenas Chave Pública"\| AUTH3  
    AUTH3 \--\>\|"Transporte 1-de-K (IPNS / Nostr / .car)"\| CHK  
    AUTH3 \-. "Ativa Mandato da epoch" .-\> PUB  
    PUB \--\>\|"Versões Diárias"\| OK

    classDef cold fill:\#edf2f7,stroke:\#2d3748,stroke-width:2px,color:\#1a202c  
    classDef hot fill:\#fff5f5,stroke:\#c53030,stroke-width:1.5px,color:\#1a202c  
    classDef ok fill:\#e6fffa,stroke:\#2c7a7b,stroke-width:2px,color:\#1a202c  
    classDef err fill:\#fed7d7,stroke:\#c53030,stroke-width:2px,color:\#1a202c

    class R1,R2,R3,AUTH3 cold  
    class GEN\_OP,CSR,PUB hot  
    class OK ok  
    class FAIL err

## **6\. Atualização das Fronteiras Conscientes (Parte 9\)**

Com a remoção da *seed* única compartilhada e a recomendação do arranjo **2-de-3**, a fronteira residual de custódia (Parte 9, Seção 6.1) fica atualizada de forma mais precisa:

> * **No arranjo mínimo 2-de-2:** o comprometimento simultâneo de ambas as custódias independentes permanece a fronteira física contra sequestro, enquanto a perda definitiva de apenas 1 backup físico impede futuras emissões de governança.  
> * **No arranjo recomendado 2-de-3:** o sistema resiste tanto ao roubo de 1 chave quanto à perda definitiva de 1 backup físico; a fronteira física desloca-se para o comprometimento simultâneo de 2 chaves distintas ou a perda simultânea de 2 backups independentes.

## **7\. Checklist Delta de Conformidade (v1.2.1)**

> * \[ \] **C3.2-v1.2.1 — Entropia independente obrigatória em root\_keys:** aplicativos geradores de identidade **NÃO** derivam múltiplas chaves mestras de uma mesma frase mnemônica BIP-39; cada chave raiz nasce de entropia independente com backup separado.  
> * \[ \] **C3.3-v1.2.1 — Quórum 2-de-2 mínimo e 2-de-3 recomendado:** o Motor Zero-Trust mantém o piso obrigatório 2≤*M*≤*N*≤5; aplicativos publicadores recomendam o arranjo **2-de-3** (incluindo uma 3ª chave fria de reserva sem canal de rede) para eliminar risco de perda irreversível por falha de um único backup.  
> * \[ \] **C3.1-v1.2.1 — Delegação local de op\_key (CSR/TUF):** dispositivos cotidianos e o Módulo Publicador (M5) do Nó Unificado geram suas próprias op\_key aleatórias localmente; chaves privadas operacionais nunca trafegam para fora do dispositivo de origem, sendo submetida ao quórum frio exclusivamente a chave pública acompanhada de prova de posse (*proof of possession*).  
> * \[ \] **C3.21-v1.2.1 — Provisionamento seguro do Nó Auto-Hospedado (M5):** o servidor auto-hospedado gera sua op\_key localmente e aguarda a delegação via notfeed-auth/3; em caso de comprometimento ou migração de servidor, a substituição ocorre gerando nova op\_key no novo host e emitindo epoch \+ 1 offline via quórum *M*\-de-*N*.

Com a v1.2.1, a camada de identidade e custódia da **Arquitetura de Distribuição de Páginas** descarta qualquer premissa experimental ou ponto único de falha oculto, assentando-se integralmente sobre padrões criptográficos comprovados em produção: **chaves raiz independentes (2-de-*N*, com 2-de-3 recomendado)**, **delegação local de chaves operacionais** e **documento IPFS (PageRootCID) desacoplado dos meios de descoberta**.

# **Adendo Normativo v1.2.2 — Piso Obrigatório 2-de-3 ($2\leq M<N\leq 5$), Chaves em Uso vs. Chaves Reserva e Recuperação Atômica**

> * **Projeto:** notfeed — Arquitetura de Distribuição de Páginas  
> * **Versão:** v1.2.2 (Refinamento Normativo sobre a v1.2.1)  
> * **Documento:** 18-adendo-normativo-v1-2-2-piso-2-de-3-e-chaves-reserva.md  
> * **Documentos Impactados:** Parte 4 (04-rfc-002-a), Parte 9 (09-avaliacao-de-seguranca), Parte 10 (Diagrama 3), Parte 11 (11-checklist-mestre), Documento 16 (16-adendo-v1-2) e Documento 17 (17-adendo-v1-2-1)  
> * **Invariantes Preservadas:** 100% intactos o objeto soberano IPFS (PageRootCID), Nível 1 e Nível 2, agilidade de CID (sha2-256 / sha3-512), seq\_counter, genesis\_id, migration\_chain, cadência e disjuntor de 10 minutos, anti-spam (10 em 6h → 24h), AUTHORITY\_BYPASS (2/7d), anti-DAG-Bomb, GC *Add-Before-Drop*, soberania local (purge), Nó Comunitário Unificado Node.js \+ (Helia \+ Nostr), entropia independente obrigatória das raízes e delegação local CSR/TUF de op\_key.  
> * **Status:** Normativo

## **1\. Propósito e Elevação do Piso de Governança ($2\leq M<N\leq 5$)**

Na revisão v1.2.1, o quórum **2-de-3** era recomendado, porém o arranjo **2-de-2** ainda era aceito como mínimo normativo. Embora protegesse contra o roubo de uma chave, o modelo 2-de-2 mantinha um ponto único de falha para **perda acidental**: a destruição ou extravio de apenas um backup travava permanentemente a identidade do autor, impedindo futuras rotações, migrações ou mesmo a emissão de *tombstone*.  
Este adendo elimina essa fragilidade elevando o piso normativo obrigatório de governança para **2-de-3**, generalizado pela invariante:

$$2\leq M<N\leq 5$$

> 1. **Resistência obrigatória a roubo ($M\geq 2$):** nenhuma chave isolada consegue autorizar rotações de op\_key, migrações ou encerramento da página. Configurações $1$\-de\-$N$ permanecem **PROIBIDAS**.  
> 2. **Resistência obrigatória a perda ($N-M\geq 1$, implicando $N\geq 3$):** toda página notfeed **DEVE** manter permanentemente ao menos uma folga de contingência. Configurações sem reserva — incluindo **2-de-2**, **3-de-3**, **4-de-4** e **5-de-5** — passam a sofrer **REJECT** duro no Motor Zero-Trust, tanto na fundação quanto em qualquer migração posterior.  
> 3. **Teto anti-DoS ($N\leq 5$):** preserva o limite máximo de 5 chaves públicas distintas em root\_keys, mantendo previsível o custo de verificação na Camada 3\.

## **2\. Taxonomia Formal das Raízes: Chaves em Uso vs. Chaves Reserva**

Para refletir o papel operacional de cada chave dentro de root\_keys sem acoplar a Camada 3 a protocolos específicos da Camada 2, a especificação formaliza duas categorias complementares — ambas mantidas em **custódia fria offline** e geradas com **entropia independente** (Documento 17):

> * **Chaves em Uso (Raízes de Canal):** chaves mestras frias associadas a endereços estáveis de descoberta na Camada 2 (por exemplo, R1 ancorada em IPNS e R2 ancorada em Nostr, ou duas raízes independentes no mesmo protocolo com infraestrutura disjunta).  
> * **Chaves Reserva (Raízes de Contingência):** chaves mestras frias puras, **sem canal de rede associado**, cuja chave pública já nasce registrada no documento fundador notfeed-auth/3 e integra o cálculo imutável do genesis\_id. Elas entram em ação apenas para substituir uma chave em uso (ou outra reserva) perdida ou comprometida.

### **Configurações Válidas Sob $2\leq M<N\leq 5$**

| Configuração (M-de-N) | Status na v1.2.2 | Arranjo Típico (Em Uso \+ Reserva) | Tolera Roubo de | Tolera Perda de |
| :---- | :---- | :---- | :---- | :---- |
| **2-de-3** | **Mínimo Obrigatório e Padrão Oficial** | 2 chaves em uso (ex.: IPNS \+ Nostr) \+ 1 chave reserva | 1 chave | 1 backup |
| **2-de-4** | Opcional | 2 ou 3 chaves em uso \+ 1 ou 2 chaves reserva | 1 chave | 2 backups |
| **2-de-5** | Opcional | 2 a 3 chaves em uso \+ 2 a 3 chaves reserva | 1 chave | 3 backups |
| **3-de-4** | Opcional Avançado (Coletivo / Multi-Canal) | 3 chaves em uso / guardiões \+ 1 chave reserva | 2 chaves | 1 backup |
| **3-de-5** | Opcional Avançado (Coletivo / Alta Custódia) | 3 ou 4 chaves em uso / guardiões \+ 1 ou 2 reservas | 2 chaves | 2 backups |
| **4-de-5** | Opcional Avançado (Institucional) | 4 guardiões / canais \+ 1 chave reserva | 3 chaves | 1 backup |

## **3\. Dinâmica Normativa de Recuperação Atômica e Expulsão de Chave**

Em redes descentralizadas, uma chave roubada não pode ser apagada da posse do invasor. A recuperação consiste em **expulsar a chave comprometida ou perdida do conjunto root\_keys** na próxima epoch, fazendo com que todos os clientes e servidores comunitários passem a ignorá-la.

### **3.1 Como a Chave Reserva Offline (R3) Participa Sem Canal de Rede**

> 1. **Registro na fundação (epoch 1):** o documento fundador notfeed-auth/3 publica abertamente todas as chaves públicas de root\_keys (ex.: \[R1\_pub, R2\_pub, R3\_pub\]) e o limiar threshold \= 2\. Todo leitor ou servidor comunitário persiste essas chaves públicas vinculadas ao genesis\_id.  
> 2. **Co-assinatura no mesmo documento:** quando R2 é roubada ou perdida, o autor gera R2\_nova offline (com entropia independente), redige o novo notfeed-auth/3 da epoch 2 e anexa **no mesmo payload canônico** a assinatura de R1, a assinatura de R3 e a prova de posse (*proof of possession*) de R2\_nova.  
> 3. **Transporte 1-de\-$K$ pelos canais vivos:** como a validação é puramente matemática e local, o documento já assinado por R1 \+ R3 pega carona em qualquer canal remanescente — o canal de R1 (ex.: IPNS), o novo canal R2\_nova, servidores comunitários ou pacotes .car Perfil B — sem que R3 jamais precise acessar a internet.

### **3.2 Regra de Substituição Atômica (Manutenção Contínua de $M<N$)**

> * **Transição direta sem rebaixamento intermediário:** ao perder ou revogar uma chave em uma página 2-de-3 (\[R1, R2, R3\]), o autor **DEVE** realizar a expulsão e a inclusão da substituta em **uma única epoch** (\[R1, R2\_nova, R3\]), nunca emitindo uma transição intermediária para 2-de-2 (que violaria $M<N$ e seria rejeitada).  
> * **Efeito imediato no Motor Zero-Trust:** ao validar a epoch 2 (conferindo $M\geq 2$ assinaturas válidas das raízes da epoch 1 e a prova de posse de R2\_nova), o leitor e o servidor comunitário:  
  1. Atualizam root\_keys para \[R1, R2\_nova, R3\] mantendo intacto o mesmo genesis\_id;  
  2. Encerram imediatamente a escuta e o *reprovide* do canal vinculado a R2 e passam a acompanhar R2\_nova;  
  3. Aplicam **REJECT** a qualquer artefato posterior assinado por R2, mesmo que o invasor continue transmitindo naquela conta antiga;  
  4. Para leitores novos chegando por um page\_ref antigo que ainda lista R2, a migration\_chain entregue por R1 ou por qualquer nó comunitário comprova que epoch 2 supera epoch 1 e redireciona automaticamente para o conjunto vigente.

## **4\. Esclarecimento Normativo sobre op\_key Local (Zero Vinculação a Hardware)**

Para eliminar qualquer ambiguidade operacional introduzida pelo termo "chave vinculada ao dispositivo" na delegação local CSR/TUF (Documento 17), formaliza-se a seguinte regra:

> * **Isolamento lógico, não trava de hardware:** a vinculação de uma op\_key ao dispositivo significa exclusivamente **isolamento de armazenamento local** (a chave privada aleatória é gerada no host e não é exportada nem sincronizada pela rede).  
> * **Proibição de *fingerprinting* físico:** aplicativos notfeed **NÃO DEVEM** ler, derivar, exigir ou transmitir identificadores físicos de hardware (placa-mãe, número de série de CPU, endereço MAC ou identificadores de dispositivo) para gerar, validar ou assinar com op\_key.  
> * **Cofres recomendados por ambiente:** armazenamento no cofre nativo do sistema operacional (*Android Keystore* / *iOS Keychain*, cofre de credenciais no Desktop, CryptoKey não-exportável em *IndexedDB* no Web/PWA ou diretório com permissão restrita no Módulo M5 de servidores auto-hospedados). Em caso de clonagem de disco ou invasão do host, a defesa continua residindo na contenção (cadência de 10 min, tetos de seq\_counter, cooldown 24h) e na revogação imediata via epoch \+ 1 assinada pelo quórum $M$\-de\-$N$.

## **5\. Fluxo de Recuperação Atômica 2-de-3 (v1.2.2)**

Mermaid

Diagram Código

## **6\. Atualização das Fronteiras Conscientes (Parte 9\)**

> 1. **Nova fronteira física de custódia:** a perda definitiva de identidade causada pelo extravio de um único backup é eliminada por construção. No padrão mínimo **2-de-3**, o sistema resiste tanto ao comprometimento de 1 chave quanto à perda definitiva de 1 backup; a fronteira residual desloca-se para o comprometimento simultâneo de $M$ chaves distintas (mínimo 2\) ou a perda simultânea de $N-M+1$ backups independentes (mínimo 2).  
> 2. **Escopo da expulsão de canal comprometido:** uma chave em uso expulsa (como uma conta Nostr comprometida) perde 100% da autoridade dentro do protocolo notfeed, mas continua podendo assinar publicações comuns em clientes genéricos fora do ecossistema notfeed.  
> 3. **Fricção inicial assumida:** exigir a geração e a guarda de 3 backups independentes na criação da página (2 chaves em uso \+ 1 chave reserva) é um custo deliberado de *onboarding* assumido em favor da longevidade soberana sem intermediários de recuperação.

## **7\. Checklist Delta de Conformidade (v1.2.2)**

> * \[ \] **C3.3-v1.2.2 — Invariante rígida $2\leq M<N\leq 5$:** o Motor Zero-Trust exige no mínimo threshold \>= 2, root\_keys.length \>= 3, threshold \< root\_keys.length e root\_keys.length \<= 5, aplicando **REJECT** duro a qualquer configuração $1$\-de\-$N$ ou sem reserva ($M=N$, como 2-de-2 ou 3-de-3).  
> * \[ \] **C3.4-v1.2.2 — Substituição atômica de raízes:** remoções ou substituições de chaves comprometidas/perdidas ocorrem atomicamente em uma única epoch com prova de posse (*proof of possession*) da chave substituta, mantendo $M<N$ satisfeito em todos os estados da migration\_chain.  
> * \[ \] **C3.5-v1.2.2 — Taxonomia Em Uso vs. Reserva:** o documento notfeed-auth/3 e o genesis\_id suportam nativamente chaves reserva puramente offline (sem vínculo de canal na Camada 2), cujas assinaturas trafegam anexadas ao payload canônico via transporte 1-de\-$K$.  
> * \[ \] **C3.1-v1.2.2 — Proibição de trava ou *fingerprinting* de hardware em op\_key:** chaves operacionais locais utilizam exclusivamente isolamento de armazenamento do sistema/aplicativo, sendo proibida qualquer leitura, vinculação ou transmissão de identificadores físicos de placa-mãe, CPU ou rede.

