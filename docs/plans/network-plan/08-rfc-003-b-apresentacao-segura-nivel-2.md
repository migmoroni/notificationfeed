# Parte 8 de 11 — NOTFEED-RFC-003 (Parte B): Apresentação Segura — Nível 2, Mídia, Isolamento e Orçamento (L5)

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `08-rfc-003-b-apresentacao-segura-nivel-2.md`
> - **Identificador Normativo:** NOTFEED-RFC-003 (Parte B)
> - **Camada Coberta:** Camada 5 (L5) — Apresentação e Consumo (Nível 2 Opcional)
> - **Status:** Normativo
> - **Escopo:** Subárvore opcional `theme/`, mecanismo de *slots* anti-spoofing (`data-nf-block`), allowlists fechadas de HTML5 e CSS, proibição absoluta de JavaScript e SVG, allowlist exclusiva de mídia AVIF/WebP estática, isolamento de renderização sem IPC, tratamento de degradação visual (`DEGRADE_TO_TIER1`), adaptadores de consumo sob consentimento e orçamento normativo completo da página.

## 1. Escopo e Contrato de Fronteira da Camada 5

A **Camada 5 (L5)** governa como uma página validada nas Camadas 3 e 4 é apresentada visualmente ao usuário e como recursos externos declarados no conteúdo são acionados. Ela concilia expressividade estética (páginas com identidade visual própria) com superfície de ataque estritamente fechada.

- **Subordinação integral à Camada 4:** o conteúdo semântico validado em `content.json` ([Parte 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md)) é a única fonte de verdade para textos oficiais, hiperlinks, feeds, identidades e referências `page_ref`. O Nível 2 **NÃO DEVE** criar destinos externos paralelos, mascarar protocolos ou suprimir blocos semânticos do usuário.
- **Caráter estritamente opcional:** a ausência do diretório `theme/` é uma condição normal e válida. Páginas publicadas apenas com Nível 1, ou exibidas sob degradação graciosa, **DEVEM** receber apresentação limpa e legível por meio da biblioteca visual nativa do aplicativo.
- **Alta substituibilidade e isolamento:** novos estilos padrão do aplicativo ou novos adaptadores de consumo externo (incluindo, no futuro, o adaptador da Rede de Distribuição de Notificações e Posts) **PODEM** ser incorporados na Camada 5 sem exigir qualquer alteração nas Camadas 1 a 4.

## 2. Estrutura da Subárvore Opcional `theme/` (Nível 2)

Quando presente, o Nível 2 reside integralmente no subdiretório `theme/` diretamente sob o `PageRootCID`, formando uma subárvore UnixFS com sub-CID próprio:

| Caminho sob `PageRootCID` | Obrigatoriedade no Nível 2 | Papel Arquitetural |
| :--- | :--- | :--- |
| **`theme/index.html`** | **OBRIGATÓRIO** quando `theme/` existir | Moldura estrutural declarativa contendo marcação segura e pontos de encaixe (`data-nf-block`) para o conteúdo da Camada 4. |
| **`theme/style.css`** | **OPCIONAL** *(0 bytes quando usa estilo padrão)* | Folha de estilo customizada submetida a allowlist fechada; omitida quando a página adota os estilos nativos do aplicativo. |
| **`theme/media/`** | **OPCIONAL** | Diretório plano contendo exclusivamente imagens estáticas em formato **AVIF** ou **WebP** validadas contra os limites de mídia. |

### Regras Estruturais de `theme/`

1. **Unicidade de manifesto e herança criptográfica:** o diretório `theme/` **NÃO DEVE** conter cópias de `manifest.json`, arquivos de assinatura ou certificados de autoridade. Toda a subárvore herda sua autenticidade do `PageRootCID` único da raiz e **DEVE** respeitar a homogeneidade de algoritmo de hash daquela versão (`sha2-256` ou `sha3-512`).
2. **Proibição de arquivos arbitrários:** qualquer arquivo fora da estrutura prevista (`index.html`, `style.css` opcional e imagens permitidas em `theme/media/`), incluindo scripts, fontes binárias executáveis, arquivos compactados ou documentos embutidos, **DEVE** disparar descarte do Nível 2 (`DEGRADE_TO_TIER1`).
3. **Compartilhamento estrutural preservado:** como `theme/` possui sub-CID independente, atualizações que modifiquem apenas o Nível 1 reutilizam integralmente a subárvore visual já validada em cache sem novo download ou revalidação de mídia.

## 3. Mecanismo Anti-Spoofing: *Slots* Declarativos (`data-nf-block`)

Em páginas estáticas convencionais, um autor malicioso pode desenhar botões que parecem apontar para um destino confiável enquanto direcionam o clique para outro endereço, ou ocultar avisos importantes alterando a camada visual. A Camada 5 elimina esse vetor separando **moldura visual** de **dados acionáveis**:

1. **Injeção controlada pelo aplicativo:** o arquivo `theme/index.html` declara contêineres vazios ou estruturais marcados com o atributo `data-nf-block` referenciando o identificador (`id`) exato de um bloco presente no `content.json` validado. Durante a montagem segura, o aplicativo injeta dentro de cada *slot* a representação autêntica do bloco correspondente (`text`, `feed`, `link`, `identity` ou `page_ref`).
2. **Restrição absoluta a links no HTML:** elementos de âncora (`<a>`) escritos diretamente no `theme/index.html` **DEVEM** aceitar exclusivamente âncoras internas da própria página (navegação por fragmento dentro do documento atual). Qualquer atributo de destino externo, URL absoluta, endereço de rede ou esquema ativo escrito no HTML **DEVE** ser removido ou invalidado na sanitização.
3. **Proibição de ocultação silenciosa (regra de rodapé seguro):** todos os blocos declarados no `content.json` que não tiverem um *slot* `data-nf-block` correspondente no `theme/index.html` — ou cujo *slot* seja duplicado de forma conflitante — **DEVEM** ser renderizados automaticamente pelo aplicativo em uma seção padrão de rodapé segura. Dessa forma, um tema visual não consegue esconder links, declarações ou metadados presentes no contrato semântico.
4. **Transparência de protocolo e destino:** todo bloco acionável injetado a partir da Camada 4 **DEVE** expor de maneira clara e não falsificável pelo CSS da página o protocolo (`https`, `gemini`, `rss`, `atom`, `nostr` ou `notfeed`) e o destino real antes ou no momento do acionamento.

## 4. Allowlist Fechada de HTML5 e Proibição de Execução Dinâmica

Todo arquivo `theme/index.html` **DEVE** ser processado em quarentena por um analisador HTML5 estrito operando exclusivamente em modo de **allowlist fechada** (tudo o que não está explicitamente autorizado é proibido):

- **Proibição absoluta de JavaScript e conteúdo ativo:** **é PROIBIDO** incluir elementos de script (`<script>`), manipuladores de eventos em atributos (como atributos iniciados por `on`), URLs com esquemas executáveis (`javascript:`, `vbscript:`, `data:`), contextos embarcados (`<iframe>`, `<object>`, `<embed>`, `<applet>`, `<portal>`), redirecionamentos ou controle de documento (`<meta>`, `<base>`, `<link>` externo) e elementos de coleta ou envio de dados (`<form>`, `<input>`, `<textarea>`, `<select>`, `<button>` fora de controles gerados pelo próprio aplicativo).
- **Proibição absoluta de SVG no HTML:** **é PROIBIDO** incluir marcação `<svg>` inline, elementos filhos de SVG ou referências a arquivos `.svg` em tags de imagem ou mídia.
- **Proibição de estilos inline:** atributos `style` em elementos HTML e blocos `<style>` embutidos no `index.html` **DEVEM** ser proibidos, centralizando toda estilização customizada no arquivo `theme/style.css` validado separadamente (ou nos estilos nativos do aplicativo).
- **Marcação permitida:** apenas elementos estruturais, semânticos e tipográficos estáticos (seções, cabeçalhos, parágrafos, listas, divisores, figuras, tabelas simples e citações), âncoras internas estritas, atributo `data-nf-block` e imagens (`<img>`) apontando exclusivamente para caminhos relativos válidos dentro de `theme/media/` da mesma página.

## 5. Allowlist Fechada de CSS e Proteção Contra Abuso Visual

O arquivo opcional `theme/style.css` permite identidade tipográfica, cores e organização responsiva sem reabrir vazamentos de rede, ataques de *UI redressing* ou esgotamento de GPU/bateria.

### 5.1 Zero Rede Externa no CSS

- **Proibição de requisições remotas:** **são PROIBIDAS** diretivas `@import`, carregamento de fontes remotas (`@font-face` com origem externa) e qualquer função `url(...)` apontando para endereços HTTP/HTTPS, esquemas `data:`, redes locais ou arquivos externos ao pacote.
- **Referências locais restritas:** a única referência de recurso admitida em `style.css` é a referência relativa a imagens estáticas já validadas dentro de `theme/media/` do mesmo `PageRootCID`. Essa regra garante que abrir uma página nunca dispare *tracking pixels* nem exponha o endereço IP do leitor.

### 5.2 Proteção de Interface, GPU e Bateria

- **Prevenção contra *UI redressing* e sobreposição do cromo:** o CSS da página **NÃO DEVE** ultrapassar os limites do contêiner isolado de conteúdo nem tentar mascarar alertas de segurança, barras de identidade (`genesis_id`) ou diálogos de confirmação de destino pertencentes ao aplicativo hospedeiro.
- **Limites contra abuso de GPU e bateria:** o sanitizador de CSS **DEVE** restringir propriedades conhecidas por causar congelamento de renderização ou consumo excessivo de energia em dispositivos móveis — incluindo filtros compostos pesados, cadeias abusivas de sombras/desfoques, transformações 3D custosas, animações infinitas de alta frequência e seletores patológicos de profundidade extrema.
- **Adoção opcional da biblioteca padrão:** páginas que optem por omitir `theme/style.css` (**0 bytes** de CSS) herdam automaticamente a tipografia acessível, o contraste e o modo claro/escuro nativos do cliente.

## 6. Política Estrita de Mídia: Exclusivamente AVIF e WebP Estáticos (Zero SVG)

Decodificadores de imagem e gráficos vetoriais representam historicamente uma das maiores superfícies de vulnerabilidades de memória, scripts ocultos e ataques de exaustão. A Camada 5 fecha essa superfície com cinco regras inegociáveis:

1. **Proibição absoluta de SVG:** arquivos `.svg`, marcação `<svg>` inline, imagens vetoriais embutidas e referências `image/svg+xml` **SÃO EXPRESSAMENTE PROIBIDOS** em toda a arquitetura, devido à capacidade nativa do formato de embutir scripts, entidades externas e explosões vetoriais.
2. **Allowlist exclusiva de dois formatos estáticos:** apenas **AVIF estático** e **WebP estático** (quadro único) são permitidos em `theme/media/`. Formatos animados (GIF, APNG, WebP animado ou sequências AVIF animadas) e formatos legados (JPEG, PNG, BMP, TIFF, ICO) **DEVEM** ser rejeitados no Nível 2.
3. **Verificação obrigatória por *magic bytes* e cabeçalhos:** a identificação do formato **NÃO DEVE** confiar na extensão do nome do arquivo. O Motor Zero-Trust **DEVE** inspecionar os *magic bytes* e os cabeçalhos reais do contêiner binário em quarentena, confirmando tratar-se de AVIF ou WebP de quadro único.
4. **Defesa contra *decompression bombs* antes da alocação:** as dimensões reais da imagem **DEVEM** ser lidas do cabeçalho antes de qualquer alocação de *buffer* de pixels em memória. Qualquer imagem que exceda **2048 pixels** em qualquer eixo (largura ou altura) ou **4 megapixels (4 MP)** de área total **DEVE** ser rejeitada imediatamente, impedindo que um arquivo comprimido de poucos kilobytes expanda para centenas de megabytes na RAM.
5. **Limites de quantidade, peso e higiene de metadados:**
   - Máximo rígido de **24 imagens** por página;
   - Peso por imagem recomendado até **128 KiB** e limite rígido de **512 KiB**;
   - Peso total do diretório `theme/media/` recomendado até **512 KiB** e limite rígido de **4 MiB**;
   - Aplicativos publicadores (e o Módulo M5 do Nó Unificado) **DEVEM** remover integralmente metadados **EXIF**, **XMP** e comentários arbitrários das imagens antes do empacotamento, protegendo a privacidade do autor (como coordenadas GPS e modelo de câmera) e reduzindo a superfície de ataque nos decodificadores.

## 7. Isolamento de Renderização e Separação de Falhas

### 7.1 Contexto Isolado sem Acesso a IPC

A apresentação do Nível 2 **DEVE** executar em um contexto de renderização estritamente isolado (*sandbox* sem privilégios), obedecendo a três fronteiras de contenção:

- **Zero acesso a IPC e APIs privilegiadas:** o ambiente que renderiza o HTML, o CSS e as imagens da página **NÃO DEVE** possuir qualquer ponte de comunicação interprocessual (IPC), acesso ao sistema de arquivos, acesso ao armazenamento de chaves criptográficas, acesso direto à rede ou acesso a cookies/armazenamento compartilhado entre páginas distintas.
- **Isolamento entre páginas:** cada página renderizada opera em origem opaca isolada, sem compartilhamento de estado visual ou memória de layout com outras páginas visitadas.
- **Separação física do cromo de segurança:** indicadores de autenticidade (`genesis_id`, `epoch`, status de quarentena visual, alerta de alteração de governança ou aviso de `DEGRADE_TO_TIER1`) e confirmações de saída para protocolos externos **DEVEM** ser renderizados exclusivamente pelo aplicativo hospedeiro, fora do documento da página.

### 7.2 Comportamento em Caso de Violação no Nível 2 (`DEGRADE_TO_TIER1`)

Em estrita consonância com a separação de falhas da [Parte 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md):

- Quando uma página teve seu Nível 1 e sua integridade criptográfica aprovados na Camada 3, mas o diretório `theme/` apresenta qualquer violação às regras desta Parte 8 (presença de JavaScript, SVG, URL externa em CSS, imagem animada, estouro de `2048 px / 4 MP`, mais de 24 imagens ou excesso de orçamento visual), o sistema **DEVE** acionar **`DEGRADE_TO_TIER1`**:
  1. Descarta integralmente os blocos de `theme/` da quarentena (sem promovê-los ao armazenamento definitivo nem redistribuí-los via *seeding*);
  2. Exibe 100% do conteúdo semântico do Nível 1 utilizando o estilo nativo seguro do aplicativo;
  3. Apresenta um aviso discreto e transparente informando que a apresentação customizada foi desativada por segurança;
  4. **Não aplica penalidade de *peer scoring*** contra o par ou servidor que transportou os blocos, pois o defeito reside na autoria visual e não em adulteração no transporte.
- Caso o Nível 2 apresente falha criptográfica (hash divergente do CID), mistura proibida de algoritmos (`sha2-256` e `sha3-512`) ou violação dos limites estruturais anti-DAG-Bomb, aplica-se a rejeição severa de integridade (`REJECT`) com penalidade de *peer scoring* definida na [Parte 6](06-rfc-002-c-motor-zero-trust-gc-e-soberania.md).

## 8. Adaptadores de Consumo Externo na Camada 5

A Camada 5 atua também como ponto de acoplamento limpo entre a página estática notfeed e os protocolos externos declarados no `content.json` (Camada 4):

- **Acionamento estritamente sob consentimento (*No Auto-Fetch*):** em continuidade à política da [Parte 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md), nenhum adaptador (`rss`, `atom`, `https`, `gemini`, `nostr` ou `page_ref`) **DEVE** iniciar conexões de rede automaticamente ao abrir a página. O adaptador só é invocado mediante ação consciente do usuário (clique para abrir ou inscrição explícita).
- **Ponto de encaixe para a futura Rede de Notificações e Posts:** quando a segunda rede independente do ecossistema notfeed for especificada, ela se integrará à Camada 5 como um adaptador de consumo adicional lendo ponteiros declarados via `extensions` na Camada 4 — mantendo a Arquitetura de Distribuição de Páginas completamente isolada de tráfego de alta frequência.

## 9. Orçamento Normativo Completo da Página (Consolidado L1–L5)

A tabela abaixo consolida todos os limites de tamanho, mídia e estrutura válidos em toda a especificação v1.2.2. Os valores **Recomendados** disparam avisos educativos no aplicativo publicador durante o fluxo de rascunho local; os **Limites Rígidos** impõem bloqueio automático nos receptores.

| Escopo / Métrica | Camada | Recomendado (Aviso no Editor) | Limite Rígido (Bloqueio) | Desfecho ao Violar Limite Rígido |
| :--- | :--- | :--- | :--- | :--- |
| **Nível 1** (`manifest.json` + `content.json`) | L4 | até **32 KiB** | **256 KiB** | **`REJECT`** integral |
| **Blocos semânticos em `content.json`** | L4 | — | **256 blocos** | **`REJECT`** integral |
| **Layout Nível 2** (`theme/index.html` + `theme/style.css`) | L5 | até **64 KiB** *(0 B se padrão)* | **256 KiB** | **`DEGRADE_TO_TIER1`** |
| **Mídia Nível 2** (`theme/media/` — total) | L5 | até **512 KiB** | **4 MiB** | **`DEGRADE_TO_TIER1`** |
| **Imagem individual** (AVIF/WebP estático) | L5 | até **128 KiB** | **512 KiB** | **`DEGRADE_TO_TIER1`** |
| **Dimensões por imagem** | L5 | — | **2048 px** por eixo / **4 MP** | **`DEGRADE_TO_TIER1`** |
| **Quantidade de imagens por página** | L5 | — | **24 imagens** | **`DEGRADE_TO_TIER1`** |
| **Total lógico da página** (Nível 1 + Nível 2) | L4 + L5 | até **608 KiB** | **4,5 MiB** | **`DEGRADE_TO_TIER1`** *(se excesso em L5)* ou **`REJECT`** *(se L4)* |
| **Snapshot de transporte (`.car`)** | L1 | até **640 KiB** | **5 MiB** | **`REJECT`** imediato na Camada 1 |
| **Limites estruturais do DAG** | L3 | até **4 níveis** / **64 blocos** | **8 níveis** / **256 blocos únicos** / **512 visitas** | **`REJECT`** integral + penalidade de *peer scoring* |

## 10. Checklist de Conformidade da Parte 8 (NOTFEED-RFC-003 — Parte B)

1. A subárvore `theme/` é estritamente opcional, possui sub-CID próprio sem manifesto duplicado, herda a homogeneidade de hash do `PageRootCID` e preserva o compartilhamento estrutural entre versões.
2. Todo conteúdo acionável e destino externo deriva exclusivamente do `content.json` e é injetado pelo aplicativo nos *slots* `data-nf-block`; âncoras no HTML aceitam apenas fragmentos internos e blocos não posicionados em *slots* são exibidos em rodapé padrão seguro.
3. O HTML5 é validado por allowlist fechada com proibição absoluta de JavaScript, manipuladores de evento, elementos embarcados/formulários, estilos inline e `<svg>`.
4. O CSS (`theme/style.css`, opcional) proíbe integralmente `@import`, fontes remotas e qualquer URL externa ou `data:`, aceitando apenas referências relativas a imagens validadas em `theme/media/` e bloqueando abusos visuais, de GPU e de *UI redressing*.
5. **SVG é expressamente proibido** em todas as formas; a mídia aceita exclusivamente **AVIF e WebP estáticos** verificados por *magic bytes*, com teto pré-alocação de **2048 px por eixo / 4 MP**, máximo de **24 imagens**, **512 KiB/imagem**, **4 MiB totais** e remoção obrigatória de EXIF/XMP na publicação.
6. A renderização executa em contexto isolado sem qualquer acesso a canais IPC, sistema de arquivos ou rede, mantendo o cromo de segurança fora do alcance da página.
7. Violações restritas à sanitização ou ao orçamento visual do Nível 2 acionam `DEGRADE_TO_TIER1` (preservando o Nível 1 com aviso discreto e sem penalizar o transporte), enquanto adaptadores externos permanecem inativos até ação explícita do usuário.
8. Todos os limites do orçamento normativo consolidado (Nível 1, Layout Nível 2, Mídia, Total Lógico de 4,5 MiB, `.car` de 5 MiB e anti-DAG-Bomb) são aplicados rigorosamente.
