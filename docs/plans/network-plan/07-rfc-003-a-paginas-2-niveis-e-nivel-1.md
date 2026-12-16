# Parte 7 de 11 — NOTFEED-RFC-003 (Parte A): Páginas em 2 Níveis e Contrato Semântico — Nível 1 (L4)

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `07-rfc-003-a-paginas-2-niveis-e-nivel-1.md`
> - **Identificador Normativo:** NOTFEED-RFC-003 (Parte A)
> - **Camada Coberta:** Camada 4 (L4) — Contrato Semântico (Nível 1 Obrigatório)
> - **Status:** Normativo
> - **Escopo:** Estrutura UnixFS em dois níveis sob um único `PageRootCID`, compartilhamento estrutural de blocos entre versões, especificação normativa de `manifest.json` (atestado cruzado `genesis_id + epoch + seq_counter`) e `content.json` (`notfeed-content/1`), longevidade de `page_ref` ancorada no `genesis_id` e dicas estáveis de canais raiz, extensibilidade controlada via `extensions`, degradação graciosa nativa e política de privacidade passiva (*No Auto-Fetch*).

## 1. Escopo e Contrato de Fronteira da Camada 4

A **Camada 4 (L4)** define o **contrato semântico mínimo, obrigatório e autossuficiente** de uma página notfeed. Tudo o que uma página *é* e *declara* — sua identidade vinculada, sua versão, seus textos, seus links, seus feeds externos e suas referências para outras páginas — reside integralmente nesta camada.

- **Independência da origem de transporte:** a Camada 4 **NÃO DEVE** depender de qual rede ou meio físico entregou os blocos (Nostr, IPNS na Amino DHT, WebRTC, HTTP estático ou `.car` via Bluetooth). Ela recebe exclusivamente artefatos do Nível 1 já validados em quarentena e comitados pela Camada 3 (Motor Zero-Trust).
- **Fonte única de verdade para a Camada 5:** o contrato semântico de L4 governa integralmente todos os dados e destinos acionáveis exibidos ao usuário. A Camada 5 (apresentação visual do Nível 2) **NÃO DEVE** alterar, substituir, omitir nem injetar destinos fora do que foi declarado e autenticado na Camada 4.
- **Evolução compatível:** o contrato evolui exclusivamente por versionamento explícito do esquema (`notfeed-content/1`) e pelo campo reservado `extensions`, garantindo que clientes mais antigos continuem lendo páginas futuras com segurança.

## 2. Arquitetura da Página em 2 Níveis e Compartilhamento Estrutural

Toda versão de uma página notfeed é representada como uma árvore de diretório UnixFS ancorada em um **único `PageRootCID`** (CIDv1 sob allowlist da Camada 3: `sha2-256` padrão ou `sha3-512` opcional, homogêneo em toda a árvore daquela versão). Essa árvore divide-se estritamente em dois níveis hierárquicos:

| Nível | Entradas sob `PageRootCID` | Obrigatoriedade | Papel Arquitetural |
| :--- | :--- | :--- | :--- |
| **Nível 1 — Núcleo Semântico (L4)** | `manifest.json` e `content.json` (diretamente na raiz) | **OBRIGATÓRIO** | Garante autenticidade cruzada, metadados de versão e 100% da semântica e dos links da página. |
| **Nível 2 — Apresentação Visual (L5)** | Diretório opcional `theme/` (sub-CID próprio) | **OPCIONAL** | Fornece layout declarativo (`index.html`), folha de estilo opcional (`style.css`) e mídia estática (`media/`). |

### 2.1 Unicidade do Manifesto na Raiz

- O arquivo **`manifest.json` DEVE existir uma única vez por versão**, diretamente sob o `PageRootCID`.
- **É PROIBIDO** duplicar manifestos ou assinaturas operacionais dentro do subdiretório `theme/`. Como o sub-CID de `theme/` fica criptograficamente selado dentro do bloco raiz `PageRootCID`, toda a subárvore visual herda integralmente a autenticidade do manifesto único da raiz sem redundância de metadados.

### 2.2 Compartilhamento Estrutural entre Versões

A separação da apresentação em uma subárvore própria (`theme/`) explora diretamente o endereçamento por conteúdo e o Garbage Collector *Add-Before-Drop* da Camada 3 ([Parte 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md)):

1. **Edição exclusiva de conteúdo:** quando o autor atualiza textos, links ou feeds no `content.json` e gera uma nova versão (`seq_counter + 1`), apenas `manifest.json`, `content.json` e o bloco raiz `PageRootCID` mudam. O sub-CID de `theme/` permanece **byte a byte idêntico**, resultando em **zero re-download** de layout e mídia para todos os leitores e nós comunitários que já possuíam a versão anterior.
2. **Edição pontual de apresentação ou mídia:** quando o autor substitui uma única imagem em `theme/media/` ou ajusta `style.css`, todos os demais arquivos irmãos em `theme/` mantêm seus CIDs inalterados e são reaproveitados diretamente do cache local ou da malha P2P via busca de blocos *raw* ([Parte 2](02-rfc-001-a-plano-de-dados-e-topologia.md)).
3. **Ordem de transferência garantida:** conforme a [Parte 2](02-rfc-001-a-plano-de-dados-e-topologia.md), tanto na serialização `.car` quanto na entrega HTTP prioritária (`?tier=1`), os blocos do Nível 1 precedem obrigatoriamente a subárvore `theme/`, permitindo validação e exibição imediata antes da chegada do Nível 2.

## 3. Especificação Normativa de `manifest.json`

O arquivo `manifest.json` constitui o elo estrutural entre a **Camada 3** (governança, versão e descoberta) e a **Camada 4** (conteúdo). Qualquer violação sintática, semântica ou de coerência criptográfica em `manifest.json` dispara rejeição integral (`REJECT`) no Motor Zero-Trust.

### 3.1 Campos Normativos do Manifesto

| Campo | Obrigatoriedade | Papel Arquitetural e Regra de Validação |
| :--- | :--- | :--- |
| **Versão do manifesto (`v`)** | **OBRIGATÓRIO** | Identifica a versão do esquema do manifesto (ex.: `notfeed-manifest/1`). Versões desconhecidas incompatíveis **DEVEM** ser rejeitadas. |
| **Identificador da página (`d`)** | **OBRIGATÓRIO** | Identificador estável da página no escopo do autor; participa da verificação de vínculo com o `genesis_id`. |
| **Identidade perpétua (`genesis_id`)** | **OBRIGATÓRIO** | Declara o `genesis_id` imutável e agnóstico a transporte (`SHA-512(root_keys_0, threshold_0, d)`), vinculando os blocos de dados à identidade governada em L3 (cujos `root_keys`, `channels` e `op_bindings` vigentes vêm autenticados no `notfeed-auth/3` daquela `epoch`). |
| **Época de emissão (`epoch`)** | **OBRIGATÓRIO** | Inteiro positivo que **DEVE** coincidir exatamente com a `epoch` do ponteiro de controle e do documento `notfeed-auth/3` ativo. |
| **Contador de versão (`seq_counter`)** | **OBRIGATÓRIO** | Inteiro positivo simples (`1` a `4.294.967.295`) que **DEVE** ser rigorosamente idêntico ao `seq_counter` anunciado nos canais de controle ativos (Nostr, IPNS) e no envelope `.car`. |
| **Referência à versão anterior (`prev_cid`)** | **OPCIONAL** *(ausente ou nulo em `seq_counter = 1`)* | Aponta para o `PageRootCID` da geração anterior conhecida pelo dispositivo publicador. |
| **Dicas de infraestrutura (`infra_hints`)** | **OPCIONAL** | Lista consultiva de relays Nostr e nós comunitários sugeridos pelo criador para fallback de conectividade. |

### 3.2 Regras Críticas de Integridade do Manifesto

1. **Atestado cruzado agnóstico contra enxertia de blocos:** o Motor Zero-Trust **DEVE** confirmar no Passo 9 do pipeline ([Parte 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md)) que **`genesis_id`**, **`epoch`**, **`seq_counter`** e **`d`** declarados no `manifest.json` correspondem exatamente ao ponteiro assinado recebido na Camada 2 e ao documento `notfeed-auth/3` vigente (que autentica `root_keys`, `channels` e `op_bindings` daquela época). Essa checagem impede que um bloco autêntico produzido para outra página ou época seja reaproveitado fora de contexto, mantendo a Camada 4 livre de acoplamento a protocolos específicos de transporte.
2. **Caráter puramente informativo de `prev_cid`:** o campo `prev_cid` serve exclusivamente para que aplicativos publicadores do próprio autor detectem *forks* decorrentes de edições concorrentes offline e ofereçam reconciliação na geração `seq_counter + 1`. Em conformidade com a [Parte 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md), leitores e nós comunitários **NÃO DEVEM** baixar blocos históricos nem manter *refcount* no Garbage Collector com base em `prev_cid`.
3. **Restrições normativas de `infra_hints`:** quando presente, o bloco `infra_hints` **DEVE** obedecer simultaneamente às quatro travas de segurança da Camada 2 ([Parte 3](03-rfc-001-b-plano-de-controle-e-descoberta.md)):
   - Teto rígido de no máximo **3 relays Nostr** e **3 nós comunitários**;
   - Rejeição obrigatória de endereços locais, *loopback*, privados ou faixas reservadas (anti-SSRF);
   - Escopo estritamente isolado à sincronização daquela página (proibida promoção automática ao pool global do usuário);
   - Uso **exclusivamente como fallback secundário**, acionado somente se a malha comunitária e os diretórios padrão falharem em entregar os dados (prevenindo rastreamento de IP na abertura normal).

## 4. Contrato Semântico Canônico — `content.json` (`notfeed-content/1`)

O arquivo `content.json` é a única representação oficial do conteúdo e das ações de uma página notfeed. Ele adota formato estruturado, declarativo, sem marcação executável e plenamente legível tanto em interfaces nativas mínimas quanto sob temas customizados do Nível 2.

### 4.1 Metadados Semânticos da Página

Na raiz de `content.json`, a página declara sua versão de contrato (`notfeed-content/1`) e seus metadados descritivos básicos:

- **Título e resumo/biografia:** cadeias de texto puro (sem HTML, sem scripts e sem controle visual arbitrário) que identificam a página em listas, cartões de visualização e cabeçalhos nativos.
- **Idioma principal:** código padronizado de idioma (ex.: BCP 47) para acessibilidade, leitura em voz alta e apresentação correta de texto.
- **Identificador de mídia representativa (opcional):** referência relativa a uma imagem estática AVIF ou WebP dentro de `theme/media/` quando o Nível 2 estiver disponível, degradando silenciosamente caso apenas o Nível 1 seja exibido.

### 4.2 Blocos Estruturados e Identificadores de Vínculo

O corpo semântico da página consiste em uma lista ordenada de no máximo **256 blocos estruturados**.

- **Identificador estável por bloco (`id`):** cada bloco **DEVE** possuir um identificador único dentro do `content.json`. Esse identificador serve como chave de ancoragem para os *slots* declarativos `data-nf-block` da Camada 5 ([Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md)), garantindo que o aplicativo injete o conteúdo e o destino autênticos sem risco de falsificação visual (*spoofing*).
- **Rótulo e descrição em texto puro:** todos os campos textuais de um bloco são interpretados estritamente como texto literal, jamais como marcação HTML ou código executável.

### 4.3 Os Cinco Tipos Normativos de Bloco

A versão `notfeed-content/1` admite exclusivamente uma allowlist fechada de cinco tipos semânticos de bloco:

| Tipo de Bloco | Finalidade Semântica | Esquemas / Formatos Permitidos | Comportamento Esperado no Cliente |
| :--- | :--- | :--- | :--- |
| **`text`** | Texto declarativo estruturado (títulos, parágrafos, avisos, notas informativas). | Texto puro UTF-8 (sem HTML embutido). | Exibido diretamente pelo aplicativo ou injetado no *slot* correspondente em L5. |
| **`feed`** | Ponteiro para fonte externa de syndication ou publicações. | Exclusivamente **`rss`** e **`atom`** sobre URLs externas seguras (`https`). | Exibido como opção de inscrição; só realiza requisição externa após opt-in explícito do usuário. |
| **`link`** | Hiperlink para recurso externo na web aberta ou protocolos leves. | Exclusivamente **`https`** e **`gemini`**. | Exibe claramente o protocolo e o destino real ao usuário; só abre mediante clique explícito. |
| **`identity`** | Referência verificável a perfil público em rede descentralizada externa. | Exclusivamente **`nostr`** (identificadores públicos padronizados). | Apresenta a identidade para consulta ou seguimento voluntário pelo usuário. |
| **`page_ref`** | Hiperlink nativo para outra página dentro da rede notfeed. | Referência estruturada ancorada obrigatoriamente no **`genesis_id`** acompanhada das dicas estáveis dos canais raiz declarados pela página de destino (ex.: raízes IPNS em uso, contas raiz Nostr em uso ou URL fixa de `.car` Perfil B). | Navega internamente na arquitetura notfeed sem sair do ecossistema. |

### 4.4 Regra de Longevidade Agnóstica em `page_ref`

Para impedir que hiperlinks entre páginas notfeed quebrem após rotações operacionais, expulsões atômicas de chave ou mudanças de canais de descoberta:

- Todo bloco **`page_ref`** no `content.json` **DEVE** ancorar-se obrigatoriamente no **`genesis_id`** acompanhado das dicas estáveis dos canais raiz declarados em `channels` pela página de destino (raízes IPNS em uso, contas raiz Nostr em uso ou URL fixa de `.car` Perfil B).
- **É PROIBIDO** referenciar chaves operacionais efêmeras (`op_key`) dentro de `page_ref`, garantindo que links entre páginas sobrevivam integralmente a rotações de `epoch` e migrações de canais.
- Ao seguir um `page_ref`, o cliente resolve o documento `notfeed-auth/3` vigente por qualquer canal vivo listado nas dicas (transporte `1-de-K`), percorre eventual `migration_chain` caso alguma raiz listada no link antigo tenha sido substituída atomicamente desde a criação do link, confirma correspondência exata com o `genesis_id` e obtém automaticamente as chaves operacionais e a versão atuais da página de destino.

### 4.5 Extensibilidade Controlada (`extensions`)

Para permitir a evolução natural do ecossistema — em especial a integração futura com a **Rede de Distribuição de Notificações e Posts** (que constitui uma segunda arquitetura separada, conforme a [Parte 1](01-visao-geral-e-modelo-em-camadas.md)) —, o esquema `notfeed-content/1` reserva um objeto opcional **`extensions`** com chaves qualificadas por espaço de nomes:

- **Compatibilidade futura (*Forward Compatibility*):** clientes conformes à v1.2.2 **DEVEM** ignorar silenciosamente chaves não reconhecidas dentro de `extensions` sem falhar na validação do `content.json`, desde que o arquivo respeite integralmente os limites de tamanho e estrutura do Nível 1.
- **Isolamento de segurança:** extensões futuras **NÃO DEVEM** sobrepor nem enfraquecer as proibições de execução dinâmica, o modelo *No Auto-Fetch* ou os limites de orçamento desta especificação.

## 5. Política de Destinos Seguros e Privacidade Passiva (*No Auto-Fetch*)

A Camada 5 bloqueia integralmente URLs externas em HTML e CSS para eliminar pixels de rastreamento e exfiltração de dados. Sem proteção equivalente na Camada 4, o próprio `content.json` poderia ser explorado para vazar o endereço IP do leitor ou induzir execuções perigosas.

### 5.1 Allowlist Estrita de Destinos

Todo destino presente em blocos `feed` ou `link` **DEVE** ser validado sintaticamente na Camada 4 contra uma política fechada:

- **Esquemas proibidos:** qualquer esquema executável, de dados embutidos, local ou privilegiado (incluindo `javascript:`, `data:`, `vbscript:`, `file:`, `blob:`, `about:` e esquemas proprietários de sistema) **DEVE** ser rejeitado.
- **Bloqueio de redes privadas (anti-SSRF e anti-varredura local):** URLs apontando para `localhost`, endereços de *loopback*, faixas privadas (RFC 1918 / IPv6 ULA), endereços *link-local* ou serviços de metadados de nuvem **DEVEM** ser proibidas em blocos externos.
- **Transparência de protocolo:** a interface do aplicativo **DEVE** exibir de forma inequívoca o protocolo e o domínio/identificador real do destino antes ou durante o acionamento pelo usuário, neutralizando ataques de *phishing* visual.

### 5.2 Regra Normativa de Privacidade Passiva (*No Auto-Fetch*)

- **Proibição absoluta de pré-busca automática:** o simples ato de abrir, sincronizar ou manter em cache uma página notfeed **NÃO DEVE** disparar requisições de rede automáticas para qualquer feed (`rss`, `atom`), hiperlink (`https`, `gemini`), perfil (`nostr`) ou página referenciada (`page_ref`) listado no `content.json`.
- **Consentimento explícito na fronteira L4 → L5:** conexões para recursos declarados no `content.json` **DEVEM** ocorrer exclusivamente após ação deliberada do usuário (clique explícito em um link, navegação para um `page_ref` ou inscrição consciente em um feed ou identidade).
- **Ausência de vazamento colateral:** essa regra garante que um autor malicioso não consiga descobrir o endereço IP real do leitor nem utilizar leitores como vetor de requisições direcionadas a servidores terceiros simplesmente fazendo alguém abrir sua página.

## 6. Degradação Graciosa Nativa e Orçamento do Nível 1

O Nível 1 foi desenhado para funcionar como uma página completa de primeira classe — e não como uma tela de erro — sob qualquer restrição de conectividade ou incidente de segurança visual.

### 6.1 Condições de Ativação da Degradação Graciosa

Um cliente **DEVE** renderizar integralmente a página a partir do Nível 1 utilizando o estilo nativo seguro do aplicativo sempre que ocorrer qualquer uma das situações abaixo:

1. **Ausência deliberada de Nível 2:** a página foi publicada apenas com Nível 1 (sem diretório `theme/`).
2. **Restrição de rede ou modo econômico:** o usuário ativou economia de dados (comum em redes móveis sob CGNAT) ou o cliente solicitou exclusivamente o Nível 1 prioritário (`?tier=1`) sob alta latência ou gargalo.
3. **Carregamento progressivo:** durante o streaming de um `.car` ou download paralelo, o Nível 1 é exibido instantaneamente enquanto o Nível 2 ainda é transferido e verificado em quarentena.
4. **Violação visual no Nível 2 (`DEGRADE_TO_TIER1`):** o Motor Zero-Trust aprovou criptograficamente o Nível 1, mas descartou `theme/` por infração às regras de sanitização, mídia ou orçamento da [Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md) (exibindo aviso discreto ao usuário).

### 6.2 Orçamento Normativo do Nível 1

| Métrica do Nível 1 | Recomendado (Aviso no Publicador) | Limite Rígido (Rejeição `REJECT`) | Justificativa Arquitetural |
| :--- | :--- | :--- | :--- |
| **Tamanho combinado (`manifest.json` + `content.json`)** | até **32 KiB** | **256 KiB** | Garante abertura quase instantânea mesmo em redes móveis degradadas, Circuit Relay limitado ou links via Bluetooth. |
| **Quantidade de blocos em `content.json`** | — | **256 blocos** | Contém complexidade de validação, memória de renderização e superfície de abuso de *slots*. |
| **Entradas em `infra_hints`** | — | até **3 relays Nostr** e **3 nós comunitários** | Previne amplificação de conexões, abuso de descoberta e varredura de rede. |

## 7. Checklist de Conformidade da Parte 7 (NOTFEED-RFC-003 — Parte A)

1. Cada versão de página ancora-se em um único `PageRootCID` homogêneo (`sha2-256` ou `sha3-512`), estruturado em Nível 1 obrigatório (`manifest.json` + `content.json`) na raiz e Nível 2 opcional (`theme/`) sob sub-CID próprio.
2. `manifest.json` existe uma única vez na raiz por versão (nunca duplicado em `theme/`), preserva o compartilhamento estrutural do sub-CID visual e impõe atestado cruzado agnóstico exato de `genesis_id`, `epoch`, `seq_counter` e `d` contra o ponteiro e o `notfeed-auth/3` vigente.
3. `prev_cid` no manifesto tem caráter estritamente informativo para detecção de *forks* offline no editor, sendo ignorado pelo Garbage Collector.
4. `infra_hints` no manifesto respeita o limite máximo de **3 relays Nostr** e **3 nós comunitários**, rejeita endereços privados/locais, mantém escopo isolado à página e atua exclusivamente como fallback secundário passivo.
5. `content.json` (`notfeed-content/1`) atua como fonte única de verdade semântica, limita-se a **256 blocos** com identificadores únicos, aceita exclusivamente os cinco tipos normativos (`text`, `feed`, `link`, `identity`, `page_ref`) e reserva `extensions` com descarte seguro de chaves desconhecidas.
6. Todo bloco `page_ref` ancora-se no `genesis_id` acompanhado das dicas estáveis dos canais raiz declarados pela página de destino (jamais `op_key` efêmera), preservando a validade de links entre páginas após rotações operacionais, expulsões atômicas de chave e migrações de canais.
7. A validação de destinos aplica allowlist fechada de esquemas (`https`, `gemini`, `rss`, `atom`, `nostr`), bloqueia redes privadas e cumpre estritamente a regra *No Auto-Fetch* (zero requisições automáticas ao abrir a página).
8. O Nível 1 respeita o orçamento recomendado de **32 KiB** e o limite rígido de **256 KiB**, garantindo degradação graciosa completa com estilo nativo seguro sob qualquer restrição de rede ou falha de sanitização do Nível 2.
