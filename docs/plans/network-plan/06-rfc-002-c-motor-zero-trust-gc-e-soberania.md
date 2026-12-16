# Parte 6 de 11 — NOTFEED-RFC-002 (Parte C): Motor Zero-Trust, Pipeline em Quarentena, GC por *Refcount* e Soberania Local

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `06-rfc-002-c-motor-zero-trust-gc-e-soberania.md`
> - **Identificador Normativo:** NOTFEED-RFC-002 (Parte C)
> - **Camada Coberta:** Camada 3 (L3) — Núcleo Protocolar (*Cintura Estreita*)
> - **Status:** Normativo
> - **Escopo:** Arquitetura da área de quarentena, pipeline normativo completo de 10 passos do Motor Zero-Trust, separação de falhas entre Nível 1 e Nível 2, limites estruturais anti-DAG-Bomb, sistema local de *peer scoring*, coleta de lixo por *refcount* indexada em `genesis_id` (imune a envenenamento via `prev_cid`) e mecanismos de soberania local (consentimento granular, comando `purge` e *denylist*).

## 1. Escopo e Papel do Motor Zero-Trust na Cintura Estreita

Esta terceira e última parte da **NOTFEED-RFC-002** encerra a especificação da **Camada 3 (L3)**. Ela integra os blocos de identidade agnóstica ([Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md)) e de cadência, ordenação e anti-spam ([Parte 5](05-rfc-002-b-cid-ordenacao-cadencia-e-antispam.md)) em um componente de verificação unificado — o **Motor Zero-Trust** — responsável por governar todas as transições de estado entre as camadas inferiores não confiáveis (L1 e L2) e as camadas superiores de semântica e apresentação (L4 e L5).

- **Ponto único de passagem obrigatória:** nenhum ponteiro de controle, certificado `notfeed-auth/3`, bloco de dados ou pacote `.car` **DEVE** alcançar o armazenamento definitivo, o índice de *seeding*, o Orquestrador Interno (M3) de um Nó Unificado ou o renderizador de páginas sem antes ser aprovado pelo Motor Zero-Trust. No Nó Comunitário Unificado `Node.js + (Helia + Nostr)`, o Motor Zero-Trust atua igualmente como o único funil de mediação entre o Módulo Helia (M1) e o Módulo Nostr (M2).
- **Isolamento de falhas e limpeza determinística:** toda avaliação ocorre em memória ou armazenamento efêmero isolado (**área de quarentena**). Rejeições, interrupções de rede ou *timeouts* **DEVEM** descartar integralmente os artefatos temporários sem contaminar versões válidas já persistidas.

## 2. Área de Quarentena e Desfechos Normativos

A área de quarentena atua como antecâmara estritamente segregada do armazenamento definitivo de blocos e do estado de banco de dados das páginas comitadas. Blocos mantidos em quarentena **NÃO DEVEM** ser anunciados, servidos via BitSwap/WebRTC, retransmitidos por HTTP ou expostos às Camadas 4 e 5.

Toda execução do pipeline do Motor Zero-Trust encerra-se em exatamente um de quatro desfechos normativos:

| Desfecho | Condição de Disparo | Efeito no Armazenamento e na Interface |
| :--- | :--- | :--- |
| **`COMMIT`** | Candidato aprovado integralmente em criptografia, governança (`notfeed-auth/3`), cadência, anti-DAG-Bomb e integridade do Nível 1 (e Nível 2 quando baixado). | Promove blocos da quarentena ao armazenamento definitivo sob `genesis_id`, atualiza *refcounts* no GC e disponibiliza às Camadas 4 e 5 (exibindo alerta transparente adicional se houve redução válida de `threshold` dentro de `2 ≤ M < N ≤ 5`). |
| **`QUARANTINE_VISUAL`** | Candidato criptograficamente válido, mas retido por anomalia que exige discernimento humano: salto acima do teto relativo dinâmico ou desvio dentro da folga de 7 dias de *clock skew* no teto absoluto. | Mantém a última versão válida intacta e exibe alerta transparente ao usuário com opção de confirmação manual. |
| **`DEGRADE_TO_TIER1`** | Nível 1 e `PageRootCID` 100% válidos criptograficamente, porém a subárvore opcional de Nível 2 (`theme/`) viola sanitização, mídia (ex.: presença de SVG) ou orçamento visual. | Promove e exibe integralmente o Nível 1 com o estilo padrão seguro do aplicativo, descarta todos os blocos de `theme/` da quarentena e exibe aviso discreto de proteção visual. |
| **`REJECT`** | Qualquer falha de assinatura, violação de quórum (`M < 2`, `N < 3`, `N > 5`, `M ≥ N`, `< M` assinaturas válidas, ausência de `PoP` em substituição de raiz), chave expulsa, allowlist de CID, homogeneidade de hash, teto absoluto além da folga de 7 dias, anti-DAG-Bomb, atestado cruzado ou integridade do Nível 1. | Descarta imediatamente a quarentena, preserva o último estado válido em cache e aplica penalidade de *peer scoring* à fonte infratora. *(Em tentativa com `< M` assinaturas válidas de raízes conhecidas, aciona ainda congelamento preventivo de atualizações automáticas com alerta crítico de divergência de raízes — fail-closed.)* |

## 3. Pipeline Normativo de 10 Passos do Motor Zero-Trust

Todo candidato oriundo da Rede Rápida (Nostr ou WebRTC *ctrl-sync*), da Rede Lenta Determinística (IPNS sobre Amino DHT ou LAN/mDNS), de nós comunitários ou do Bloco 0 de um pacote `.car` Perfil B **DEVE** percorrer rigorosamente a seguinte sequência de avaliação:

1. **Coleta e Consolidação em Lote (*Coalescing*):** agrupa candidatos recebidos simultaneamente dos canais da Camada 2 durante a microjanela de coleta (**2 a 3 segundos**) e seleciona exclusivamente a maior tupla pela ordem lexicográfica `(epoch, seq_counter, PageRootCID)`. Versões intermediárias do lote são descartadas antes de qualquer download e a carga inicial de uma página (`seq_counter` local igual a zero) comita apenas a ponta consolidada.
2. **Validação de Governança (`notfeed-auth/3`):** se o lote contiver documento `notfeed-auth/3`, o Motor valida integralmente a governança e a `migration_chain` desde o último conjunto `root_keys` confiável conhecido (ou desde o gênese no primeiro contato):
   - **Invariante de quórum (`2 ≤ M < N ≤ 5`):** verifica `threshold >= 2`, `root_keys.length >= 3`, `threshold < root_keys.length`, `root_keys.length <= 5`, ausência de chaves duplicadas e pertinência à allowlist de algoritmos (`Ed25519`, `secp256k1`, futuras PQC). Qualquer configuração `1-de-N` ou sem reserva (`M = N`, como `2-de-2`, `3-de-3`, `4-de-4` e `5-de-5`) — na fundação ou em qualquer elo da `migration_chain` — sofre **`REJECT` duro**.
   - **Verificação de assinaturas e `PoP`:** exige pelo menos `M` assinaturas válidas de chaves distintas em `root_keys` (da época anterior em transições) e prova criptográfica de posse (`PoP`) para cada nova raiz adicionada em substituições atômicas ou migrações. Tentativa com menos de `M` assinaturas válidas sofre rejeição *fail-closed* com congelamento de atualizações automáticas e alerta crítico de divergência de raízes.
   - **Redução válida de limiar:** se uma transição válida reduzir `threshold` mantendo `2 ≤ M < N ≤ 5` (por exemplo, `3-de-4 → 2-de-4`), é aceita com exibição obrigatória de **alerta transparente de alteração de governança**.
   - ***Tombstone*:** se `status = revoked`, encerra definitivamente a página de forma irreversível.
   - **Aplicação da nova época e `AUTHORITY_BYPASS`:** em rotação ou recuperação atômica válida para `epoch` superior, atualiza `root_keys`, `channels` e `op_bindings` mantendo o mesmo `genesis_id`, encerra imediatamente a escuta e o *reprovide* de eventuais canais expulsos (aplicando `REJECT` a artefatos posteriores da chave expulsa) e — somente dentro do orçamento de **2 rotações por janela deslizante de 7 dias** por `genesis_id` — fura imediatamente eventual pausa de 10 minutos do disjuntor, encerra bloqueio operacional ativo de 24 horas e zera a janela anti-spam na nova época.
3. **Verificação de *Denylist* Local e Bloqueio Operacional (24h):** consulta o estado persistido sob o `genesis_id`.
   - Se o `genesis_id` constar na *denylist* local (criada pelo comando `purge`), o candidato **DEVE** ser descartado silenciosamente sem tráfego adicional.
   - Se o `genesis_id` estiver sob bloqueio operacional ativo de 24 horas na época vigente, atualizações operacionais **DEVEM** ser descartadas, preservando legível a última versão válida em cache.
4. **Disjuntor da Rede Rápida (10 minutos) e Reconciliação por Topologia:**
   - Em páginas **Somente IPNS**, o disjuntor da Rede Rápida permanece inativo (a reconciliação opera via ordenação nativa `Sequence` cruzando as raízes IPNS em uso contra *Eclipse*).
   - Se o candidato operacional chegar via *push* pela **Rede Rápida (Nostr ou WebRTC *ctrl-sync*)** enquanto o disjuntor de 10 minutos estiver fechado para aquele `genesis_id`, o candidato **DEVE** ser descartado sem consumo de banda.
   - Se o candidato representar a **2ª versão válida distinta em menos de 10 minutos** recebida pela Rede Rápida para o mesmo `genesis_id`, o Motor **DEVE** fechar a recepção *push* da Rede Rápida por 10 minutos e acionar a reconciliação conforme `channels`: **consulta direta ao IPNS** (em páginas IPNS + Nostr) ou **consulta *pull* + *coalescing* cruzando conjuntos disjuntos de relays e eventual URL `.car` Perfil B** (em páginas Somente Nostr).
   - O resultado retornado pela reconciliação submete-se estritamente à monotonicidade `(epoch, seq_counter, PageRootCID)`: versões superiores promovem salto direto à ponta canônica; versões inferiores ou iguais **NÃO DEVEM** causar *rollback*, mantendo a versão local já validada e agendando nova conferência ao fim dos 10 minutos.
5. **Assinatura Operacional, Allowlist de CID e Deduplicação:** valida a assinatura da `op_key` autorizada em `op_bindings` da `epoch` ativa (rejeitando chaves de épocas anteriores ou de chaves raiz expulsas), confirma que `PageRootCID` é um CIDv1 pertencente à allowlist fechada (`sha2-256` padrão ou `sha3-512` opcional) e descarta imediatamente candidatos cuja tupla `(epoch, seq_counter, PageRootCID)` seja menor ou igual ao estado já comitado (sem contabilizar na janela anti-spam de 6 horas).
6. **Teto Absoluto da Época (com Folga de *Clock Skew*):** compara `seq_counter` com o envelope físico ancorado em `epoch_started_at` em ticks de 10 minutos (`BASE_FLOOR = 10` mais ticks decorridos desde `epoch_started_at`).
   - Valores acima da margem de tolerância de **7 dias (`1.008 ticks`)** sofrem **`REJECT`** imediato.
   - Valores acima do orçamento estrito, porém dentro da folga de 7 dias, transitam para **`QUARANTINE_VISUAL`** com alerta explícito de possível relógio local desregulado.
7. **Janela Anti-Spam (Macro-Proteção: 10 em 6h → 24h):** registra o candidato consolidado inédito na janela deslizante de **6 horas** medida pelo relógio monotônico local do observador. Caso o lote eleve a contagem para a **11ª versão distinta** dentro de 6 horas, ativa o **bloqueio operacional de 24 horas** sobre o `genesis_id`, congela *pinning*, *seeding*, *rebroadcast*, sincronização Nostr e espelhamento externo (M4) e interrompe o processamento.
8. **Teto Relativo Dinâmico:** em leituras recorrentes na mesma época (`seq_counter` local maior que zero), calcula o salto delta em relação ao último estado comitado e compara-o com `BASE_FLOOR (10)` acrescido dos ticks de 10 minutos decorridos desde `last_received_local`. Saltos excedentes transitam para **`QUARANTINE_VISUAL`** aguardando confirmação manual do usuário.
9. **Quarentena de Nível 1 e Auditoria de Árvore:** solicita os blocos do Nível 1 na Camada 1 seguindo a cascata de leitura (mantendo cache negativo com *backoff* exponencial para *Ghost CIDs* e reservando `infra_hints` estritamente ao último fallback). Com os bytes em quarentena, o Motor **DEVE** verificar integralmente:
   - Recálculo de hash de cada bloco e correspondência exata com `PageRootCID`;
   - Homogeneidade estrita de algoritmo em toda a árvore (proibida mistura de `sha2-256` e `sha3-512` na mesma versão);
   - Conformidade com todos os limites estruturais anti-DAG-Bomb e orçamento rígido de Nível 1 (**256 KiB**);
   - Igualdade exata entre `manifest.seq_counter` e o `seq_counter` do ponteiro de controle;
   - Validade do atestado cruzado (`genesis_id`, `epoch`, `seq_counter` e `d`) no `manifest.json` contra o ponteiro assinado e o documento `notfeed-auth/3` ativo;
   - Validação sintática e estrutural de `manifest.json` e `content.json` conforme a [Parte 7](07-rfc-003-a-paginas-2-niveis-e-nivel-1.md).
10. **Commit Atômico, Redistribuição Disciplinada e Liberação do Nível 2:** registra primeiro os novos vínculos de *refcount* no GC e somente depois decrementa os da versão anterior (*Add-Before-Drop*), atualiza atomicamente o ponteiro comitado sob o `genesis_id` (gravando `last_received_local`), impõe a cadência máxima de **1 redistribuição/espelhamento a cada 10 minutos por `genesis_id`** aos canais emissores consentidos e ao Orquestrador Interno (M3) e libera a busca sob demanda da subárvore opcional Nível 2 (`theme/`), que também passa por quarentena, auditoria de hash homogêneo, anti-DAG-Bomb e sanitização da [Parte 8](08-rfc-003-b-apresentacao-segura-nivel-2.md) (disparando `DEGRADE_TO_TIER1` em caso de violação exclusivamente visual).

## 4. Separação Estrita de Falhas: Criptografia vs. Apresentação

Tratar erros de apresentação visual com a mesma severidade de adulteração criptográfica criaria um vetor de negação de serviço autoinfligida e prejudicaria a resiliência de leitura. O Motor Zero-Trust separa rigorosamente as duas classes de falha:

| Classe de Falha | Exemplos Normativos | Desfecho Obrigatório | Penalidade de *Peer Scoring* |
| :--- | :--- | :--- | :--- |
| **Falha Criptográfica, de Governança, de Transporte ou de Nível 1** | Assinatura inválida, violação de `2 ≤ M < N ≤ 5`, chave expulsa, hash divergente do CID, mistura `sha2-256`/`sha3-512`, estouro anti-DAG-Bomb, pacote `.car` acima de 5 MiB, blocos órfãos, divergência de `manifest.seq_counter`, falha de atestado cruzado ou `content.json` malformado. | **`REJECT`** integral (descarta toda a quarentena e mantém versão anterior). | **Sim — penalidade severa** contra o par ou servidor remetente. |
| **Falha Exclusiva de Sanitização do Nível 2** | Pacote autenticado com Nível 1 íntegro cujo `theme/` contém marcação proibida, JavaScript, SVG, URL externa em CSS, imagem acima de `2048 px / 4 MP`, excede 24 imagens ou ultrapassa o teto de `4,25 MiB` do Nível 2. | **`DEGRADE_TO_TIER1`** (comita e exibe Nível 1 com tema padrão seguro; descarta `theme/`). | **Não penaliza o transporte** (o bloco entregue era autêntico; a violação é de autoria da página). |

## 5. Limites Estruturais Anti-DAG-Bomb

Grafos Merkle-DAG maliciosos podem esgotar CPU e memória mesmo respeitando o limite total de bytes brutos — por exemplo, construindo árvores excessivamente profundas, cadeias degeneradas ou referências duplicadas que multiplicam exponencialmente o número de visitas (*DAG zip bombs*). Durante a travessia em quarentena (Passo 9 e carregamento do Nível 2), o Motor Zero-Trust **DEVE** interromper imediatamente a operação com **`REJECT`** ao violar qualquer um dos limites abaixo:

| Dimensão Estrutural | Recomendado (Aviso no Publicador) | Limite Rígido (Rejeição Imediata) | Vetor Mitigado |
| :--- | :--- | :--- | :--- |
| **Profundidade máxima da árvore** | até **4 níveis** | **8 níveis** | Estouro de pilha e recursão profunda maliciosa. |
| **Blocos únicos por versão** | até **64 blocos** | **256 blocos únicos** | Fragmentação extrema de disco e sobrecarga de metadados no GC. |
| **Visitas totais de travessia** | — | **512 visitas** | Amplificação exponencial por links duplicados apontando para o mesmo sub-bloco. |
| **Orçamento lógico acumulado** | até **608 KiB** | **4,5 MiB** (256 KiB Nível 1 + 4,25 MiB Nível 2) | Exaustão de armazenamento e memória em quarentena. |
| **Snapshot de transporte (`.car`)** | até **640 KiB** | **5 MiB** | Fluxos infinitos ou arquivos inflados na Camada 1. |
| **Blocos órfãos em `.car`** | `0` | **`0` (Proibidos)** — exceto Bloco 0 no Perfil B | Contrabando de dados arbitrários não vinculados ao `PageRootCID`. |

## 6. Sistema Local de *Peer Scoring*

Para isolar pares hostis, relays manipuladores e nós Sybil sem introduzir um sistema global de reputação (que seria vulnerável a conluio), cada cliente e nó comunitário mantém um índice de ***peer scoring* estritamente local e privado**.

### 6.1 Classificação de Eventos e Respostas

- **Infrações críticas (banimento imediato e desconexão):** entrega de bloco cujo hash recalculado diverge do CID solicitado, mistura proibida de algoritmos na árvore, tentativa de DAG-Bomb, envio de `.car` acima de 5 MiB ou contrabando de blocos órfãos. A fonte sofre penalidade máxima e desconexão imediata.
- **Divergência de frescor (mitigação anti-*Eclipse*):** quando nós da DHT ou relays Nostr devolvem reiteradamente ausência (404) ou versões antigas contraditas por um candidato criptograficamente válido e superior obtido via outro canal (IPNS, diretório HTTP, conjuntos disjuntos de relays ou WebRTC *ctrl-sync*), o Motor aplica rebaixamento progressivo de confiança àqueles intermediários, priorizando rotas alternativas em consultas futuras.
- **Ruído operacional e *Ghost CIDs*:** entrega recorrente de rajadas que disparam o disjuntor de 10 minutos ou de ponteiros que resultam em *Ghost CIDs* inexistentes reduz a prioridade de consulta e impõe *backoff* sobre a fonte.
- **Recuperação gradual (decaimento temporal):** penalidades leves decorrentes de falhas transitórias de rede, latência elevada ou dessincronia eventual **DEVERIAM** decair gradualmente ao longo do tempo para evitar o isolamento permanente de nós comunitários honestos que sofreram instabilidade momentânea.

## 7. Armazenamento Definitivo e Coleta de Lixo (GC) por *Refcount*

A gestão de armazenamento na Camada 3 equilibra três exigências: preservar o reaproveitamento estrutural entre versões (em especial quando `theme/` permanece inalterado), sobreviver a migrações de raízes/canais e impedir ataques de exaustão de disco.

### 7.1 Indexação Perpétua por `genesis_id`

- Todo vínculo de armazenamento, contagem de referências (*refcount*), registro de última versão `(epoch, seq_counter, PageRootCID)`, âncora `last_received_local`, estado da janela anti-spam e orçamento de rotações **DEVE** ser indexado exclusivamente pelo **`genesis_id`** imutável ([Parte 4](04-rfc-002-a-identidade-e-quorum-m-de-n.md)).
- Como o `genesis_id` nunca muda, substituições atômicas de chaves em `root_keys`, migrações de topologia em `channels` e alternâncias entre `sha2-256` e `sha3-512` não geram blocos órfãos nem apagam o histórico de segurança local.

### 7.2 Protocolo Atômico *Add-Before-Drop* e Compartilhamento Estrutural

Ao comitar uma nova versão `V_nova` substituindo `V_antiga` para um `genesis_id`, o Garbage Collector **DEVE** executar a atualização em duas fases estritamente ordenadas dentro de uma transação atômica:

1. **Fase de acréscimo (*Add*):** registra todos os CIDs pertencentes a `V_nova` (Nível 1 e, quando baixados, blocos válidos do Nível 2) e incrementa o *refcount* de cada bloco vinculado àquele `genesis_id`.
2. **Fase de liberação (*Drop*):** somente após o registro integral de `V_nova`, decrementa o *refcount* dos blocos vinculados exclusivamente a `V_antiga`. Blocos compartilhados entre `V_antiga` e `V_nova` (por exemplo, toda a subárvore `theme/` quando apenas `content.json` mudou) mantêm *refcount* maior que zero e permanecem intactos no disco sem cópia nem re-download. Blocos cujo *refcount* atinja zero tornam-se elegíveis para remoção imediata.

Em uma transição de algoritmo de árvore (`sha2-256 → sha3-512`), nenhum bloco antigo coincide com os novos CIDs; a fase de liberação reduz a zero o *refcount* de toda a árvore anterior, recolhendo o espaço de forma limpa e automática.

### 7.3 Imunidade a Envenenamento via `prev_cid`

O campo `prev_cid` presente no `manifest.json` serve exclusivamente como metadado informativo para detecção de *forks* offline no editor do autor.

- **Regra normativa anti-envenenamento:** o Garbage Collector **NÃO DEVE** percorrer, baixar nem reter *refcount* de blocos referenciados pela cadeia histórica `prev_cid`. Sem essa proibição, um atacante em posse de uma `op_key` roubada (ou um autor malicioso) poderia fabricar longas cadeias de `prev_cid` apontando para blocos arbitrários a fim de impedir a coleta de lixo e esgotar o disco dos leitores e servidores comunitários.
- Apenas a versão ativa comitada de cada `genesis_id` mantém *refcount* normativo no GC. Eventual arquivamento histórico opt-in configurado explicitamente pelo usuário **DEVE** operar sob cota de disco dedicada e independente, nunca controlada por declarações não confiáveis de `prev_cid`.

## 8. Soberania Local do Usuário e do Operador: Consentimento, `purge` e *Denylist*

Nenhum participante da rede pode ser compelido a armazenar ou redistribuir conteúdo contra sua vontade. A Camada 3 assegura controle absoluto ao proprietário do dispositivo e ao operador de nó comunitário por meio de garantias obrigatórias:

### 8.1 Níveis Granulares de Consentimento

Todo cliente **DEVE** distinguir claramente três níveis de envolvimento com uma página, respeitando o princípio de mínimo privilégio por padrão:

| Nível de Consentimento | Retenção Local | Atuação na Rede (L1 / L2) |
| :--- | :--- | :--- |
| **1. Visita Efêmera** *(padrão ao abrir link)* | Cache temporário sujeito a limpeza automática (política LRU sob cota local). | **Somente leitura.** Nenhum *seeding*, *rebroadcast* ou *reprovide* automático. |
| **2. Página Seguida / Fixada** | Retenção persistente da última versão válida sob `genesis_id` no GC. | Sincronização de atualizações pela Camada 2; *seeding* permanece desativado salvo opt-in. |
| **3. Distribuição Comunitária (*Opt-in*)** | Retenção persistente + disponibilidade para servir blocos validados. | *Seeding* P2P, cura cruzada e *reprovide* colaborativo sob **cadência de 10 minutos** (em Mobile, estritamente condicionado a Wi-Fi e energia). |

### 8.2 Comando `purge` e *Denylist* Local Irrestrita

Todo cliente e Nó Comunitário Unificado **DEVE** disponibilizar ao operador um comando **`purge`** por `genesis_id` com efeito imediato e unificado:

1. **Remoção imediata de dados:** revoga o vínculo do `genesis_id` no GC, decrementa todos os seus *refcounts* e elimina fisicamente do armazenamento local todos os blocos que atingirem *refcount* igual a zero, além de apagar metadados de cache, envelopes, eventos no relay Nostr embarcado e registros temporários em quarentena.
2. **Encerramento instantâneo de rede:** interrompe de imediato qualquer *seeding* P2P, atendimento HTTP, *reprovide* colaborativo na Amino DHT, manutenção em relays Nostr, escuta de controle ou espelhamento externo (M4) associados àquela página.
3. **Bloqueio perpétuo via *Denylist* Local:** ao ser acionado em modo defensivo, registra o **`genesis_id`** na *denylist* local consultada no Passo 3 do Motor Zero-Trust (aplicada simultaneamente ao Módulo Helia, ao Relay Nostr embarcado e ao Orquestrador Interno). Como a *denylist* é ancorada no `genesis_id` imutável, o bloqueio permanece eficaz mesmo que a página rotacione `op_key` (`epoch + 1`), execute substituições atômicas de raízes (`migration_chain`), mude de canais de descoberta, troque de algoritmo de CID ou tente reentrar via pacote `.car` offline.

## 9. Checklist de Conformidade da Parte 6 (NOTFEED-RFC-002 — Parte C)

1. Todos os artefatos vindos de L1 e L2 (inclusive toda troca interna entre M1 Helia e M2 Nostr no Nó Unificado) passam obrigatoriamente pela área de quarentena isolada antes de qualquer persistência, *seeding* ou exibição; quarentenas falhas ou abortadas são limpas sem resíduos.
2. O Motor Zero-Trust executa rigorosamente o pipeline normativo de 10 passos em ordem — incluindo validação de `notfeed-auth/3` sob `2 ≤ M < N ≤ 5`, `PoP` em migrações e disjuntor por topologia — culminando exclusivamente em `COMMIT`, `QUARANTINE_VISUAL`, `DEGRADE_TO_TIER1` ou `REJECT`.
3. Violações criptográficas, de governança (`2 ≤ M < N ≤ 5`), de integridade ou do Nível 1 disparam `REJECT` integral e penalidade severa de *peer scoring*, enquanto violações restritas à sanitização do Nível 2 disparam `DEGRADE_TO_TIER1` preservando o conteúdo com aviso discreto.
4. A travessia de grafos em quarentena impõe os tetos rígidos anti-DAG-Bomb (**8 níveis**, **256 blocos únicos**, **512 visitas**, **4,5 MiB** lógicos, **5 MiB** `.car` e zero blocos órfãos fora do Bloco 0 no Perfil B).
5. O *peer scoring* opera de forma estritamente local e privada, punindo corrupção criptográfica, tentativas de DAG-Bomb, *Ghost CIDs* e divergência de frescor (anti-*Eclipse*), com decaimento gradual para falhas leves.
6. O Garbage Collector indexa todas as referências por `genesis_id` imutável, executa commits na ordem atômica *Add-Before-Drop* (preservando compartilhamento estrutural e limpando árvores antigas em trocas de hash) e ignora `prev_cid` na retenção de blocos (neutralizando envenenamento de disco).
7. O aplicativo e o Nó Unificado impõem consentimento granular e oferecem o comando `purge` combinado à *denylist* local unificada e indexada em `genesis_id`.
