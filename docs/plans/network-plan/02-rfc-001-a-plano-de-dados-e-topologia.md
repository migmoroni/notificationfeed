# Parte 2 de 11 — NOTFEED-RFC-001 (Parte A): Plano de Dados (L1), Topologia, Nó Unificado e Empacotamento `.car`

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `02-rfc-001-a-plano-de-dados-e-topologia.md`
> - **Identificador Normativo:** NOTFEED-RFC-001 (Parte A)
> - **Camada Coberta:** Camada 1 (L1) — Transporte e Armazenamento de Blocos
> - **Status:** Normativo
> - **Escopo:** Papéis operacionais na malha comunitária, Nó Comunitário Unificado `Node.js + (Helia + Nostr)` (anatomia modular, perfis, espelhamento externo e modo publicador), perfis de empacotamento `.car` (Perfis A e B), ordenação determinística de blocos, desacoplamento de hash no transporte Blossom, cascata de entrega e controles operacionais de fluxo.

## 1. Escopo e Contrato de Fronteira da Camada 1

A **Camada 1 (L1)** é responsável exclusivamente por armazenar, empacotar e movimentar blocos endereçados por conteúdo e arquivos `.car` entre participantes da rede e meios físicos offline.

- **Princípio de desconfiança integral:** a Camada 1 **NÃO DEVE** atribuir confiança ou autoridade a nenhum servidor, par P2P, espelho HTTP ou mídia física. Todos os bytes obtidos em L1 **DEVEM** ser encaminhados à área de quarentena da Camada 3 (Motor Zero-Trust) antes de qualquer persistência definitiva ou exibição.
- **Agnosticismo semântico:** componentes de L1 transportam blocos brutos identificados por CIDv1 (restritos à allowlist de L3: `sha2-256` como padrão global ou `sha3-512` opcional), sem interpretar regras de governança, esquemas de conteúdo (L4) ou políticas de renderização (L5).
- **Substituibilidade total:** novos protocolos de transporte, redes em malha local ou serviços de armazenamento imutável **PODEM** ser acoplados à Camada 1 sem exigir alteração nas Camadas 3, 4 ou 5.

## 2. Papéis Operacionais na Topologia da Malha

A Arquitetura de Distribuição de Páginas distribui a carga de armazenamento e entrega entre seis perfis complementares, eliminando a necessidade de infraestrutura central obrigatória sem sobrecarregar dispositivos restritos.

| Papel Operacional | Função Primária em L1 | Atuação como Emissor (*Seeding*) | Perfil de Disponibilidade |
| :--- | :--- | :--- | :--- |
| **Autor (*Seeder #0*)** | Originar os blocos da página localmente e iniciar a primeira disponibilização na malha P2P. | **Automática** para as próprias páginas publicadas enquanto online. | Intermitente (ou 24/7 quando estendido via Nó Pessoal Auto-Hospedado com M5). |
| **Cliente Desktop** | Espinha dorsal comunitária de cache, troca P2P (BitSwap/WebRTC/WSS) e redistribuição. | **Sob consentimento granular** explícito do usuário, por página ou comunidade. | Alta a moderada (sessões longas). |
| **Cliente Web / PWA** | Consumo ágil em navegador sem instalação nativa. | **Opcional e efêmera** via WebRTC apenas durante a sessão ativa no navegador. | Volátil (encerra ao fechar a aba). |
| **Cliente Mobile** | Consumidor prioritário otimizado para economia de dados e bateria. | **Estritamente condicional:** exige opt-in explícito, conexão Wi-Fi e alimentação de energia. | Baixa como emissor; absorvida por CGNAT. |
| **Nó Comunitário Unificado `Node.js + (Helia + Nostr)`** | Infraestrutura voluntária 24/7 modular para *pinning*, Circuit Relay v2 limitado, entrega HTTP *path-based*, espelhamento externo (M4) e publicação autorizada *opt-in* (M5). | **Contínua (24/7)** conforme política de admissão e módulos habilitados declarados no diretório. | Alta (servidor dedicado, VPS comunitária ou mini-PC pessoal). |
| **Espelhos Passivos (Blossom, HTTP Estático e Meios Físicos)** | Armazenamento imutável e distribuição assíncrona de pacotes `.car` (online ou offline). | **Passiva** (serviço de leitura HTTP ou entrega física direta). | Alta (Blossom/HTTP) ou oportunista (Bluetooth/USB). |

### 2.1 Autor (*Seeder #0*) e Clientes Comunitários

- **Autossuficiência na largada:** o sistema **DEVE** permitir que uma página seja publicada e distribuída diretamente a partir do dispositivo do autor (*Seeder #0*) sem depender de contratação prévia de servidor ou *pinning* externo.
- **Proteção ao usuário Mobile:** clientes Mobile **NÃO DEVEM** habilitar *seeding* ou retransmissão P2P por padrão. A ativação **DEVE** exigir consentimento explícito e **DEVE** ser suspensa automaticamente quando o aparelho deixar a rede Wi-Fi ou sair da fonte de energia.
- **Consentimento granular no Desktop:** clientes Desktop **NÃO DEVEM** redistribuir blocos de páginas apenas visitadas sem política de consentimento configurada pelo usuário.

### 2.2 Nó Comunitário Unificado `Node.js + (Helia + Nostr)`

Servidores voluntários operam sob a arquitetura de **Nó Comunitário Unificado `Node.js + (Helia + Nostr)`**: um único runtime modular que hospeda ambos os protocolos em paralelo, coordenados por um Orquestrador Interno de Manutenção e equipados com espelhamento externo e publicação autorizada opcional. Eles atuam como estabilizadores de disponibilidade sem deter poder de censura global nem capacidade de adulteração.

#### Regra Estrutural Inegociável

- **Coabitação de runtime sem fusão de redes:** Helia (IPFS/IPNS) e Nostr permanecem **duas redes estritamente independentes** nas Camadas 1 e 2. Os módulos Helia e Nostr **NÃO DEVEM** trocar estados de confiança diretamente entre si; toda sincronização, manutenção ou cura cruzada interna **DEVE** passar obrigatoriamente pelo funil do **Motor Zero-Trust (Camada 3)** usando os mesmos critérios de validação aplicados a dados vindos da internet aberta.

#### Anatomia Modular (M1 a M5)

O Nó Comunitário Unificado organiza-se em **cinco módulos desacoplados**, habilitados de forma combinável pelo operador:

| Módulo Interno | Camada(s) | Responsabilidade Estrita |
| :--- | :--- | :--- |
| **M1. Módulo Helia** | L1 + L2 Determinística | *Pinning* homogêneo (`sha2-256` ou `sha3-512`), entrega HTTP *path-based* (`?tier=1`, `.car`, `theme/`, *raw*), Circuit Relay v2 limitado, Delegated Routing HTTP v1 e operação na Amino DHT (modo cliente enxuto ou servidor completo). |
| **M2. Módulo Nostr** | L2 Rápida | Operação como **Relay Nostr próprio** (mantendo eventos `kind: 30078` e `notfeed-auth/3` das contas sustentadas sempre online) combinada a um **sincronizador ativo** que espalha eventos assinados para relays comunitários externos. |
| **M3. Orquestrador Interno de Manutenção** | Controle sobre L3 | Executa rotinas periódicas sobre o estado já comitado pelo Motor Zero-Trust: *reprovide* na Amino DHT, manutenção de contas nos relays Nostr, cura cruzada interna (sob cadência de 10 minutos), auditoria de *pins* e GC *Add-Before-Drop*. |
| **M4. Módulo de Espelhamento Externo** | L1 (Exportação) | Serializa versões validadas em snapshots `.car` ordenados (Perfis A e B, Nível 1 precedendo Nível 2, limite rígido de **5 MiB**) e republica para **servidores Blossom** e **servidores HTTP estáticos**. |
| **M5. Módulo Publicador Autorizado** | L1 + L2 + L4/L5 *(Opt-in)* | Constrói, assina e distribui novas versões de páginas para os canais configurados em `channels` e espelhos exclusivamente para contas com permissão explícita, operando sob custódia estrita de **`op_key` gerada localmente (CSR/TUF)** — nunca chaves de `root_keys`. |

#### Perfis Operacionais Combináveis

| Perfil do Nó Unificado | Módulos Ativos | Custódia de Chaves | Finalidade Típica |
| :--- | :--- | :--- | :--- |
| **Ponte Leve (*Edge*)** | M1 (somente Relay v2 + Delegated Routing, sem *pinning*) + M2 (relay enxuto) + L3. | **Zero-Chave** | Apoiar clientes Mobile/Web atrás de CGNAT sem alocar disco persistente. |
| **Hub Comunitário Padrão** | M1 (*Pinning* por cota ou WoT) + M2 (Relay + Sincronizador) + M3 (Orquestrador) + L3. | **Zero-Chave** | Espinha dorsal voluntária comunitária mantendo páginas, IPNS e contas Nostr online 24/7. |
| **Arquivista / Espelho** | Hub Comunitário + M4 (Espelhamento para Blossom e HTTP estático em Perfis A e B). | **Zero-Chave** | Redundância máxima contra censura e acesso por URL HTTP fixa sem P2P. |
| **Nó Pessoal Auto-Hospedado** | M1 (*Allowlist* privada por `genesis_id`) + M2 + M3 + M4 + **M5 (Publicador `op_key`)**. | **Somente `op_key` local da `epoch` ativa** | Substitui o *Seeder #0* intermitente 24/7 com automação de publicação mantendo todas as chaves de `root_keys` 100% offline. |

#### Papéis Normativos do Nó Unificado na Camada 1

1. ***Pinning* Comunitário de Blocos (M1):** mantém blocos endereçados por conteúdo (`sha2-256` e `sha3-512`) segundo o perfil de admissão anunciado nos diretórios comunitários (Público com cota e prioridade de Nível 1, Comunitário por *Web of Trust*, Privado/*Allowlist* ou Somente Relay/Bootstrap sem *pinning* aberto).
2. **Circuit Relay v2 com Limites Rígidos (M1):** fornece ponte de conectividade para pares atrás de CGNAT ou NAT simétrico. Operadores **DEVEM** impor tetos estritos de largura de banda por circuito, duração máxima de sessão e número de reservas simultâneas para impedir exaustão de recursos do nó voluntário.
3. **Entrega HTTP *Path-Based* em Quatro Modalidades (M1):** além do tráfego P2P (WSS/WebRTC), servidores comunitários **DEVERIAM** expor leitura HTTP direta de blocos validados em quatro granularidades distintas:
   - **Pacote completo (`.car`):** entrega a árvore integral da versão (Nível 1 + Nível 2) em um único fluxo ordenado;
   - **Nível 1 prioritário (`?tier=1`):** entrega exclusivamente o bloco raiz, `manifest.json` e `content.json`, viabilizando abertura instantânea sob congestionamento ou conexões móveis restritas;
   - **Subárvore de Nível 2 (`theme/`):** entrega sob demanda o subdiretório opcional `theme/` após o Nível 1 já estar validado e exibido;
   - **Blocos individuais (*raw*):** entrega blocos isolados pelo seu CID, permitindo que clientes com cache parcial de versões anteriores baixem apenas a diferença incremental.
4. **Espelhamento Automatizado para Blossom e HTTP Estático (M4):** sempre que o Motor Zero-Trust (L3) comitar uma nova versão válida para um `genesis_id` elegível à política de espelhamento do operador, o nó **PODE** gerar automaticamente pacotes `.car` determinísticos e republicá-los em destinos externos configurados (em fila assíncrona com *backoff* exponencial, sob cadência de 10 minutos e congelamento em cooldown de 24 horas):
   - **Perfil A (`page.car`)** para espelhos **Blossom** (indexado pelo SHA-256 externo do arquivo `.car`, preservando integralmente o desacoplamento com árvores internas `sha3-512`) e para espelhos HTTP de dados;
   - **Perfil B (`bundle.notfeed.car`)** contendo o Bloco 0 (envelope com `notfeed-auth/3` e ponteiros assinados) para URLs **HTTP estáticas fixas** ou arquivamento offline, garantindo descoberta e verificação autônomas mesmo na indisponibilidade simultânea de relays e DHT.
5. **Extensão 24/7 do *Seeder #0* (Modo Publicador Autorizado — M5):** quando habilitado por *opt-in* explícito pelo próprio autor em um Nó Pessoal Auto-Hospedado (conforme regras de custódia e delegação local CSR/TUF da [Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md)), o servidor atua como *Seeder #0* persistente na malha P2P/HTTP, eliminando a janela de vulnerabilidade de disponibilidade inicial quando o dispositivo pessoal do criador fica offline.
6. **Respeito obrigatório aos tetos de L1:** todo pacote `.car` exportado pelo Módulo de Espelhamento (M4) ou pelo Módulo Publicador (M5) **DEVE** respeitar a ordem **Bloco 0 (se Perfil B) → Nível 1 → Nível 2**, zero blocos órfãos e o limite rígido de **5 MiB**.

### 2.3 Rede Informal e Fallbacks Passivos

- **Servidores Blossom:** armazenam pacotes `.car` imutáveis indexados pelo hash de transporte do arquivo, operando como espelhos de baixo atrito sem precisar compreender a semântica do notfeed.
- **HTTP Estático Comum:** qualquer hospedagem de arquivos estáticos ou CDN convencional **PODE** servir snapshots `.car` tanto para entrega de dados (Perfil A) quanto para descoberta direta sem relays ou DHT (Perfil B sob URL fixa).
- **Meios Físicos Offline:** dispositivos sem acesso à internet **PODEM** trocar páginas completas via Bluetooth, armazenamento USB, redes locais fechadas ou aplicativos mensageiros utilizando exclusivamente pacotes autoautenticáveis (Perfil B).

## 3. Empacotamento `.car`: Perfis A e B e Ordenação Determinística

O formato `.car` (*Content Addressable aRchive*) padroniza a serialização de uma versão completa da página para transporte HTTP, Blossom, backup local e circulação offline.

### 3.1 Comparativo dos Perfis Normativos

| Característica | Perfil A (`page.car`) | Perfil B (`bundle.notfeed.car`) |
| :--- | :--- | :--- |
| **Finalidade** | Transporte de dados quando o ponteiro já foi descoberto na Camada 2 (IPNS, Nostr ou outro canal em `channels`). | Pacote 100% autoautenticável para circulação offline (Bluetooth/USB) ou URL HTTP estática fixa. |
| **Bloco 0 (Envelope)** | **Ausente.** Raiz do `.car` aponta diretamente para `PageRootCID`. | **Obrigatório.** Contém o documento `notfeed-auth/3` (co-assinado sob quórum `2 ≤ M < N ≤ 5` com `migration_chain`) e os ponteiros assinados vigentes (`seq_counter`). |
| **Verificação sem Internet** | Depende de ponteiro previamente obtido via L2. | **Integral e autônoma** (valida autoridade, quórum `2 ≤ M < N ≤ 5`, `seq_counter` e árvore de blocos 100% offline). |
| **Uso Principal** | Nós comunitários, Blossom e espelhos de dados. | Rede informal física, arquivos de backup e hospedagem HTTP autônoma. |

### 3.2 Ordenação Determinística Obrigatória dos Blocos

Para habilitar leitura progressiva sob conexões lentas e rejeição antecipada antes do consumo excessivo de banda, todo pacote `.car` gerado para o notfeed **DEVE** serializar seus blocos estritamente na seguinte sequência:

1. **Bloco 0 — Envelope de Autoridade e Ponteiros** *(exclusivo do Perfil B)*: permite ao receptor validar identidade, quórum `2 ≤ M < N ≤ 5` e monotonicidade antes de processar qualquer bloco de conteúdo.
2. **Nível 1 — Raiz e Núcleo Semântico Obrigatório:** o bloco raiz (`PageRootCID`) seguido imediatamente pelos blocos de `manifest.json` e `content.json`.
3. **Nível 2 — Subárvore de Apresentação Opcional:** o bloco raiz de `theme/`, seguido por `index.html`, `style.css` (quando presente) e arquivos de mídia AVIF/WebP em `theme/media/`.

Clientes leitores que consomem um `.car` via fluxo HTTP **PODEM** renderizar o Nível 1 assim que a etapa 2 for validada pela Camada 3, ou encerrar a conexão antecipadamente caso o usuário opere em modo de economia de dados.

### 3.3 Limites Rígidos de Transporte (Orçamento `.car`)

Para impedir ataques de exaustão de memória, fluxos infinitos ou arquivos inflados na Camada 1:

- **Tamanho recomendado do snapshot `.car`:** até **640 KiB** (ultrapassagens exibem aviso não bloqueante no aplicativo publicador).
- **Limite rígido de aceitação (`.car`):** **5 MiB**. Qualquer cliente ou servidor comunitário **DEVE** abortar imediatamente o download ou a importação offline de um arquivo `.car` que exceda **5 MiB**, antes de transferi-lo integralmente para a área de quarentena.
- **Coerência estrutural:** os blocos extraídos do `.car` permanecem sujeitos aos limites anti-DAG-Bomb aplicados na Camada 3 (teto rígido de **8 níveis** de profundidade, **256 blocos únicos** e **512 visitas** no grafo), descartando qualquer pacote com blocos órfãos não referenciados pelo `PageRootCID` (exceto o Bloco 0 no Perfil B).

## 4. Desacoplamento entre Hash de Transporte (L1) e Hash da Árvore (L3)

A Camada 3 adota agilidade criptográfica com allowlist fechada de dois algoritmos para os blocos internos da página (`sha2-256` como padrão global e `sha3-512` como opção nativa). Para garantir interoperabilidade plena com infraestruturas imutáveis externas — em especial servidores Blossom — a arquitetura estabelece uma separação formal entre duas camadas de integridade:

- **Integridade de Transporte do Arquivo (L1 — Blossom):** servidores Blossom indexam e endereçam arquivos pelo **SHA-256 calculado sobre os bytes completos do arquivo `.car`**. Esse digest atua estritamente como endereço de recuperação e verificação de transferência na Camada 1.
- **Integridade Criptográfica da Página (L3 — Árvore IPLD):** após extrair os blocos do `.car`, o Motor Zero-Trust recalcula todos os CIDs internos utilizando exclusivamente o algoritmo declarado no `PageRootCID` (`sha2-256` ou `sha3-512`, com homogeneidade obrigatória em toda a árvore daquela versão).

Em consequência, **páginas construídas integralmente em `sha3-512` continuam plenamente hospedáveis em qualquer servidor Blossom padrão** sem exigir adaptações nos servidores de terceiros e sem enfraquecer a garantia matemática da árvore validada na Camada 3.

## 5. Cascata de Leitura, Compartilhamento Estrutural e Degradação Graciosa

Assim que a Camada 2 (ou o Bloco 0 de um Perfil B) entrega um `PageRootCID` candidato aprovado para busca, o cliente executa a obtenção de blocos em ordem crescente de custo e dependência externa:

1. **Cache Local e Compartilhamento Estrutural:** o cliente verifica primeiro quais blocos da árvore (ou de sua subárvore `theme/`) já existem localmente a partir de versões anteriores da mesma página ou de importações offline. Blocos existentes **NÃO DEVEM** ser baixados novamente.
2. **Malha P2P Comunitária (WebRTC / BitSwap):** busca os blocos faltantes diretamente junto ao *Seeder #0* e aos clientes Desktop, Web ou Mobile emissores conectados à página, utilizando Circuit Relay v2 limitado apenas quando a conexão direta falhar por CGNAT ou NAT simétrico.
3. **Nós Comunitários Unificados `Node.js + (Helia + Nostr)` dos Diretórios Ativos:** consulta via WSS ou HTTP *path-based*.
   - Sob latência elevada, perda de pacotes ou modo econômico, o cliente **DEVE** solicitar primeiro a modalidade de **Nível 1 prioritário (`?tier=1`)**, adiando o Nível 2.
   - Quando já possui grande parte da versão anterior em cache, **DEVERIA** solicitar apenas os blocos individuais (*raw*) faltantes em vez do `.car` completo.
4. **Espelhos Blossom:** caso a malha comunitária não entregue os blocos dentro do orçamento de tempo, recorre aos endereços Blossom configurados para baixar o `.car` correspondente.
5. **HTTP Estático Comum:** utiliza URLs de espelhamento estático quando disponíveis para a página.
6. **Fallback Passivo de `infra_hints`:** nós comunitários sugeridos pelo criador no `manifest.json` **NÃO DEVEM** ser consultados nas etapas anteriores; eles só podem ser acionados como último recurso quando os canais comunitários e diretórios padrão falharem em entregar os blocos, preservando a privacidade de IP do leitor.

## 6. Controles Operacionais de Fluxo e Resiliência na Camada 1

Para impedir que a camada de transporte seja explorada como vetor de amplificação de tráfego, esgotamento de bateria ou inundação de disco, a Camada 1 obedece a quatro regras operacionais sincronizadas com a Camada 3:

- **Disciplina de redistribuição de 10 minutos:** clientes emissores (Desktop, Web opcional e Mobile condicional) e módulos de espelhamento (M4) **DEVEM** respeitar o intervalo mínimo de **10 minutos por `genesis_id`** ao iniciar *seeding*, redistribuição ou republicação de novas versões, impedindo que rajadas originadas na Rede Rápida sejam amplificadas.
- **Acatamento do bloqueio operacional de 24 horas:** quando a Camada 3 ativa bloqueio anti-spam de 24 horas sobre um `genesis_id`, a Camada 1 em servidores comunitários e clientes **DEVE** congelar o último `PageRootCID` válido em cache, pausando novos *pins*, downloads automáticos de Nível 2, *seeding* e espelhamento externo de versões subsequentes até o fim do período (ou até a chegada de um evento `notfeed-auth/3` válido dentro do orçamento de *bypass*).
- **Cache negativo e *backoff* contra *Ghost CIDs*:** quando um `PageRootCID` assinado percorre a cascata de leitura sem que seus blocos sejam encontrados, o cliente e os servidores comunitários **DEVEM** registrar o CID em cache negativo temporário com *backoff* exponencial e contabilizar a falha no limite local de resolução daquele `genesis_id`, contendo tempestades de *timeouts*.
- **Absorção estrutural de CGNAT e NAT simétrico:** a arquitetura assume que parte expressiva dos usuários residenciais e móveis não aceita conexões P2P diretas. A combinação de Nível 1 compacto (recomendado até **32 KiB**), Circuit Relay v2 com cotas estritas e queda imediata para entrega HTTP *path-based* garante leitura previsível mesmo sem conectividade P2P simétrica.

## 7. Checklist de Conformidade da Camada 1 (Parte 2)

1. Todos os bytes obtidos em L1 transitam obrigatoriamente pela quarentena da Camada 3 antes de qualquer persistência definitiva.
2. O dispositivo do autor consegue operar como *Seeder #0* sem exigir servidor comunitário ou registro prévio.
3. Clientes Mobile mantêm o papel de emissor desativado por padrão, exigindo opt-in, Wi-Fi e alimentação de energia.
4. Nós Comunitários Unificados `Node.js + (Helia + Nostr)` mantêm Helia e Nostr estritamente separados (mediados por L3), aplicam limites rígidos no Circuit Relay v2, respeitam seu perfil de admissão de *pinning* e oferecem entrega HTTP *path-based* com prioridade ao Nível 1 e acesso a blocos *raw*.
5. Espelhamento externo (M4) exporta pacotes `.car` nos Perfis A e B respeitando ordem **Bloco 0 (se Perfil B) → Nível 1 → Nível 2**, zero órfãos, limite rígido de **5 MiB**, fila assíncrona com *backoff*, cadência de 10 minutos e congelamento em cooldown de 24 horas.
6. O hash SHA-256 de transporte no Blossom permanece desacoplado do algoritmo da árvore IPLD (`sha2-256` ou `sha3-512`), garantindo hospedagem universal.
7. A cascata de leitura prioriza cache local (reaproveitamento estrutural), mantém `infra_hints` restrito ao último estágio de fallback, aplica cache negativo com *backoff* para *Ghost CIDs* e respeita a disciplina de redistribuição de 10 minutos e o congelamento de 24 horas.
