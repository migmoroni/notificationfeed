# Guia de Dimensionamento e Boas Práticas Operacionais — Nó Comunitário Unificado `Node.js + (Helia + Nostr)` (v1.2.2)

> - **Projeto:** notfeed — Arquitetura de Distribuição de Páginas
> - **Versão:** v1.2.2 (Especificação Consolidada)
> - **Documento:** `14-guia-dimensionamento-operadores-no-unificado.md` *(Anexo Operacional às [Partes 2](02-rfc-001-a-plano-de-dados-e-topologia.md), [3](03-rfc-001-b-plano-de-controle-e-descoberta.md), [4](04-rfc-002-a-identidade-e-quorum-m-de-n.md) e [Documento 13](13-plano-aceitacao-servidores-comunitarios.md))*
> - **Público-Alvo:** Operadores voluntários, mantenedores de comunidades e autores em auto-hospedagem
> - **Natureza:** Guia puramente arquitetural e operacional (sem código)
> - **Status:** Recomendado — Boas Práticas de Implantação e Operação

## 1. Escolha do Perfil Operacional

A arquitetura modular do **Nó Comunitário Unificado `Node.js + (Helia + Nostr)`** ([Parte 2](02-rfc-001-a-plano-de-dados-e-topologia.md)) permite que qualquer voluntário contribua na exata medida do hardware, da largura de banda e do grau de responsabilidade que deseja assumir. A decisão inicial do operador consiste em escolher um dos **quatro perfis combináveis**:

| Critério de Escolha | Ponte Leve (*Edge*) | Hub Comunitário Padrão | Arquivista / Espelho | Nó Pessoal Auto-Hospedado |
| :--- | :--- | :--- | :--- | :--- |
| **Objetivo Principal** | Ajudar leitores Mobile e Web sob CGNAT sem guardar mídia em disco. | Sustentar páginas, IPNS e contas Nostr de uma comunidade 24/7. | Maximizar resistência à censura republicando snapshots em espelhos externos. | Garantir disponibilidade 24/7 e publicação automatizada das próprias páginas. |
| **Módulos Ativos** | M1 (somente Relay v2 + Delegated Routing) + M2 (relay enxuto) + L3. | M1 (*Pinning* + HTTP `?tier=1` + Relay v2 + Delegated) + M2 + M3 + L3. | Todos do Hub Comunitário + M4 (Blossom e HTTP estático). | M1 (*Allowlist* privada) + M2 + M3 + M4 + **M5 (Publicador `op_key` local)**. |
| **Perfil de *Pinning*** | Somente Relay / Bootstrap / Delegated. | Público com cota (prioridade N1) ou Comunitário (*Web of Trust*). | Público com cota ou Comunitário (*Web of Trust*). | Privado / *Allowlist* por `genesis_id`. |
| **Custódia de Chaves** | **Zero-Chave** | **Zero-Chave** | **Zero-Chave** | **Somente `op_key` local da `epoch` ativa (CSR/TUF)** |
| **Hardware Típico** | VPS de entrada ou mini-PC doméstico com IP público. | VPS intermediária com SSD confiável e banda previsível. | VPS intermediária + contas/destinos Blossom ou HTTP estático. | Mini-PC local, placa ARM dedicada ou VPS pessoal enxuta. |

## 2. Referências de Dimensionamento por Perfil

O cálculo de capacidade do notfeed beneficia-se diretamente do caráter estático e enxuto das páginas: o orçamento recomendado é de até **32 KiB** no Nível 1 e **608 KiB** no total lógico (com teto rígido de **4,5 MiB** lógicos e **5 MiB** em snapshot `.car`).

### 2.1 Faixas Recomendadas de Hardware (Modo Cliente na Amino DHT)

Os valores abaixo assumem operação recomendada da Amino DHT em **modo cliente** (detalhada na Seção 3), cobrindo o runtime `Node.js + (Helia + Nostr)` (Módulo Helia M1 e Relay Nostr embarcado M2), o banco de metadados e a área temporária de quarentena do Motor Zero-Trust:

| Recurso | Ponte Leve (*Edge*) | Hub Comunitário (até 2.000 páginas) | Arquivista / Espelho (até 5.000 páginas) | Nó Pessoal Auto-Hospedado (até 50 páginas) |
| :--- | :--- | :--- | :--- | :--- |
| **CPU** | 1 vCPU | 2 vCPUs | 2 a 4 vCPUs | 1 a 2 vCPUs (ou ARM modesto) |
| **Memória RAM** | 512 MiB a 1 GiB | 2 GiB | 2 a 4 GiB | 1 GiB |
| **Armazenamento (SSD)** | 10 GiB (sistema + logs efêmeros + relay enxuto) | 20 a 40 GiB (blocos, índices GC e quarentena) | 40 a 80 GiB (inclui fila temporária `.car`) | 10 a 20 GiB |
| **Largura de Banda Mensal** | 200 GiB a 1 TiB *(dominada por Relay v2 e Delegated)* | 500 GiB a 2 TiB | 1 a 3 TiB *(inclui exportação Blossom/HTTP)* | 50 a 200 GiB |
| **Conectividade de Rede** | IP público estável + TLS/WSS obrigatório | IP público estável + TLS/WSS obrigatório | IP público estável + TLS/WSS obrigatório | IP público desejável (ou túnel reverso p/ WSS/HTTP) |

### 2.2 Margem de Segurança no Planejamento de Disco

Ao calcular espaço em disco para perfis com *pinning*, o operador **DEVERIA** aplicar três parcelas explícitas em vez de multiplicar apenas o tamanho médio da página:

1. **Armazenamento de blocos válidos (N1 + N2):** no perfil médio recomendado (~**608 KiB** por página), 1.000 páginas ocupam ~608 MiB; em um cenário pessimista com mídia pesada (**2,5 MiB** médios), 1.000 páginas consomem ~2,5 GiB; sob degradação para apenas Nível 1 (~**32 KiB**), 1.000 páginas exigem apenas ~32 MiB.
2. **Overhead de índices, Relay Nostr e GC:** reservar **25% a 35%** adicionais para índices de *refcount* por `genesis_id`, eventos `kind: 30078` e `notfeed-auth/3` no relay embarcado e compactação de banco local.
3. **Folga de quarentena e *burst*:** manter sempre ao menos **20% do volume livre** para absorver áreas de quarentena paralelas, geração temporária de pacotes `.car` (até 5 MiB cada) no Módulo M4 e commits atômicos *Add-Before-Drop* sem risco de travamento por disco cheio.

## 3. Amino DHT: Modo Cliente versus Modo Servidor Kademlia

Uma das decisões operacionais mais impactantes sobre CPU e banda em servidores voluntários é o modo de participação do Módulo Helia (M1) na **Amino DHT global (`/ipfs/kad/1.0.0`)**.

| Dimensão Operacional | Amino DHT em Modo Cliente *(Recomendado Padrão)* | Amino DHT em Modo Servidor Completo |
| :--- | :--- | :--- |
| **Tráfego de terceiros da rede IPFS** | **Zero.** O nó só consulta e executa *reprovide* para os registros notfeed que sustenta. | **Alto.** O nó armazena e roteia consultas Kademlia de toda a rede IPFS pública global. |
| **Delegated Routing HTTP v1** | **100% funcional** para clientes Web/PWA e Mobile. | **100% funcional** (com latência marginalmente menor em consultas frias). |
| ***Reprovide* de raízes IPNS e `op_key` IPNS** | **100% funcional** antes da janela de expurgo de 24–48h. | **100% funcional.** |
| **Consumo de banda e sockets UDP/QUIC** | Baixo e proporcional apenas à comunidade notfeed. | Elevado e constante (centenas de conexões simultâneas e centenas de GiB/mês extras). |
| **Quando escolher** | **Padrão recomendado** para Ponte Leve, Auto-Hospedado e maioria dos Hubs/Arquivistas em VPS com franquia. | Apenas em Hubs/Arquivistas dedicados com **banda ilimitada**, 4+ GiB de RAM, CPU sobrando e porta UDP/QUIC pública estável. |

Regra prática: **inicie sempre em Modo Cliente** na Amino DHT. O servidor já cumpre integralmente todos os requisitos normativos da v1.2.2 sem drenar a franquia de rede do voluntário.

## 4. Calibração de Cotas, Contenção de Recursos e Orquestração

### 4.1 Calibração do Circuit Relay v2

O Circuit Relay v2 existe para destravar pares atrás de CGNAT na troca do **Nível 1 compacto (até 32 KiB recomendados)** e de mensagens leves de **WebRTC *ctrl-sync*** — nunca para funcionar como túnel ilimitado de mídia pesada.

- **Teto de dados por circuito:** calibrar o limite de transferência por reserva para comportar confortavelmente o Nível 1 e sinalização de controle (na ordem de centenas de KiB a poucos MiB por sessão), induzindo transferências pesadas de Nível 2 a cair naturalmente para **HTTP *path-based***.
- **Duração curta de sessão:** impor encerramento determinístico em janelas curtas (tipicamente poucos minutos) para impedir reservas ociosas presas (*slot hoarding*).
- **Dupla cota de reservas:** combinar um teto global compatível com a banda da VPS a um teto estrito por par/origem, garantindo que um punhado de pares hostis não sequestre todas as vagas de relay.
- **Isolamento do plano HTTP:** o esgotamento de vagas no Circuit Relay v2 **NÃO DEVE** degradar o atendimento das rotas HTTP `?tier=1`, `.car` e Delegated Routing HTTP v1.

### 4.2 Política de Pressão de Disco e Prioridade de Nível 1

Em servidores configurados no perfil **Público com cota e prioridade de Nível 1**:

- **Escalonamento de despejo em duas faixas:** configurar uma marca d'água preventiva (ex.: **80% da cota**) a partir da qual o servidor passa a despejar ou recusar blocos opcionais do **Nível 2 (`theme/`)** das páginas menos acessadas, preservando **100% dos blocos do Nível 1 (`manifest.json` + `content.json`)** das páginas fixadas.
- **Escalonamento de banda HTTP:** sob fila de saída congestionada, priorizar entregas `?tier=1` e blocos *raw* pequenos à frente de downloads completos de `.car` contendo 4 MiB de mídia.
- **Imunidade do GC:** nunca habilitar arquivamento automático de `prev_cid` sob cotas abertas; manter estritamente o commit *Add-Before-Drop* indexado em `genesis_id`.

### 4.3 Rotinas do Orquestrador Interno (M3) e Fila de Espelhamento (M4)

- **Janelas de *reprovide* com folga e *jitter*:** para páginas com canais IPNS em `channels`, agendar o *reprovide* colaborativo na Amino DHT em ciclos menores que o tempo de expurgo público de 24–48h (por exemplo, a cada **12 a 18 horas**) distribuindo os `genesis_id` ao longo do ciclo (*jitter*) para evitar picos simultâneos de CPU e rede.
- **Manutenção escalonada no Nostr:** para páginas com canais Nostr em `channels`, re-anunciar periodicamente `notfeed-auth/3` e ponteiros vigentes aos relays externos configurados em lotes cadenciados, evitando disparo de *rate limits* de relays públicos.
- **Anti-spam e *Ghost CIDs* rigorosos:** manter inalterados os parâmetros normativos da Camada 3 (**10 versões inéditas em 6 horas → bloqueio operacional de 24 horas**, orçamento de **2 rotações `notfeed-auth/3` em 7 dias**, *coalescing* de 2–3 segundos e cache negativo com *backoff* exponencial para *Ghost CIDs*).
- **Desacoplamento do Espelhamento Externo (M4):** tratar destinos Blossom e HTTP estático como consumidores assíncronos em fila com *backoff* exponencial. A queda de um servidor Blossom ou CDN de terceiros **nunca** deve travar o *pinning* no Helia, o Relay Nostr nem o Motor Zero-Trust.

## 5. Boas Práticas de Segurança, Privacidade e Custódia

### 5.1 Disciplina de Custódia: Zero-Chave versus Auto-Hospedado (M5)

- **Perfis comunitários sempre Zero-Chave:** operadores de Ponte Leve, Hub Comunitário e Arquivista **DEVEM** manter o Módulo Publicador (M5) fisicamente desabilitado. Sem chaves privadas no servidor, uma invasão total do host não compromete a autenticidade de nenhuma página sustentada.
- **Fronteira estrita no Nó Pessoal Auto-Hospedado (M5):**
  - Deixe o Módulo M5 **gerar localmente sua própria `op_key` aleatória** (modelo CSR/TUF) diretamente em diretório com permissão restrita ao usuário do serviço, segregado por `genesis_id` e sem *fingerprinting* físico de hardware; exporte apenas a chave pública + *proof of possession* para aprovação offline no `notfeed-auth/3`;
  - **Jamais** envie chaves privadas operacionais (nem muito menos chaves de `root_keys` ou frases mnemônicas) por SSH, arquivos copiados ou variáveis de ambiente para a VPS ou servidor;
  - Mantenha previamente testado o procedimento offline de emergência: diante de suspeita de invasão ou troca de VPS, provisione o novo host, gere uma nova `op_key` local e emita imediatamente `notfeed-auth/3` (`epoch + 1`) na máquina fria sob quórum `2 ≤ M < N ≤ 5` (piso `2-de-3`) para revogar a `op_key` exposta em minutos (furando eventual cooldown de 24h via `AUTHORITY_BYPASS`).

### 5.2 Privacidade Operacional dos Leitores

Servidores comunitários recebem tráfego direto de leitores via Delegated Routing HTTP v1, HTTP `?tier=1`, Circuit Relay v2 e Relay Nostr. Para não converter o nó comunitário em ponto de vigilância:

- **Logs sem correlação de leitura:** desative registros persistentes de acesso que associem endereço IP de origem ao `genesis_id`, às chaves raiz de canal ou ao `PageRootCID` consultado.
- ***Rate limiting* estritamente em memória:** mantenha contadores de contenção de abuso em memória efêmera com expiração curta, sem gravar histórico de leitura em disco.
- **TLS / WSS obrigatório na borda:** termine conexões HTTP e WebSocket com TLS válido (exigido por clientes Web/PWA e essencial contra interceptação passiva no trajeto até o nó comunitário).
- **Proteção contra SSRF na saída:** restrinja o tráfego de saída do servidor (inclusive em consultas de fallback ou espelhamento) bloqueando rotas para redes privadas locais, *loopback* e serviços de metadados de provedor de nuvem.

### 5.3 Estratégia de Backup Enxuta

Diferencie o que é **reconstituível pela rede** do que exige cópia de segurança do operador:

| Categoria de Dado no Servidor | Necessita Backup? | Motivo Operacional |
| :--- | :--- | :--- |
| **Blocos de páginas comunitárias (Helia)** | **Não obrigatório** | Reconstituíveis a partir da malha comunitária, outros hubs e espelhos Blossom/HTTP. |
| **Políticas locais, *allowlist* por `genesis_id`, *denylist* de `purge` e configuração do nó** | **Sim (diário/semanal)** | Representam as decisões de governança e soberania do operador. |
| **Registros `notfeed-auth/3` e snapshots Perfil B do perfil Arquivista / Auto-Hospedado** | **Sim (recomendado)** | Garantem restauração rápida offline sem depender da disponibilidade de relays externos. |
| **Chaves `op_key` locais do Módulo M5 (Auto-Hospedado)** | **Não recomendado replicar** | Se o servidor cair definitivamente, é mais seguro gerar uma nova `op_key` local no novo host (CSR/TUF) e emitir `epoch + 1` offline via quórum `2 ≤ M < N ≤ 5` do que espalhar cópias de chaves quentes. |

## 6. Observabilidade, Rotinas de Manutenção e Transparência

### 6.1 Painel Mínimo de Indicadores de Saúde

Todo operador voluntário deve acompanhar seis sinais agregados (sem dados pessoais de leitores) para antecipar saturação antes que os diretórios comunitários rebaixem o nó na sondagem de saúde:

1. **Saúde do *Reprovide* (IPNS):** percentual de registros IPNS (raízes em uso e `op_key` ativas das páginas com IPNS em `channels`) re-anunciados com sucesso antes de 24 horas desde o último ciclo.
2. **Latência e disponibilidade do Nível 1:** tempo de resposta p95 das rotas HTTP `?tier=1` e do Delegated Routing HTTP v1.
3. **Saturação do Circuit Relay v2:** percentual de slots de reserva ocupados e taxa de recusas por teto de banda/sessão.
4. **Composição de disco (N1 vs. N2 vs. Quarentena):** proporção ocupada por Nível 1, Nível 2 e folga livre — disparando alerta ao cruzar 80% da cota.
5. **Pressão de abuso (L3):** volume de `genesis_id` em cooldown de 24 horas, quantidade de *Ghost CIDs* em cache negativo e rejeições por DAG-Bomb, violação de quórum ou corrupção de hash.
6. **Fila do Orquestrador e Espelhos (M3/M4):** atraso na cura cruzada interna, taxa de sucesso na manutenção de contas Nostr externas e tamanho da fila de retentativa para Blossom/HTTP estático.

### 6.2 Boas Práticas de Convivência na Malha Comunitária

- **Honestidade no anúncio aos Diretórios:** mantenha o perfil de admissão de *pinning* e os serviços modulares ativos (Helia, Relay Nostr, espelhos públicos) rigorosamente sincronizados com o que o servidor anuncia nos Diretórios Comunitários.
- **Manutenção planejada sem perda de *reprovide*:** janelas de reinicialização do servidor inferiores a algumas horas são absorvidas com folga pela janela de 24–48h da Amino DHT e pela redundância multi-nó; se o operador decidir desativar permanentemente um Hub ou Arquivista, avise os mantenedores dos diretórios antes do desligamento para evitar ciclos prolongados de *timeout* nos clientes.
- **Uso disciplinado do `purge`:** ao remover conteúdo indesejado ou abusivo via comando `purge`, confirme que a *denylist* ancorada no `genesis_id` foi aplicada simultaneamente no Módulo Helia (M1), no Relay Nostr embarcado (M2) e no Orquestrador (M3, impedindo re-espelhamento para Blossom ou HTTP estático).

## 7. Referência Estática de Cálculo de Capacidade de Disco

Aplicando diretamente as três parcelas da Seção 2.2 (blocos válidos N1 + N2, acréscimo de **25% a 35%** para índices/Relay Nostr/GC e preservação de **20% de folga livre** no volume), o espaço líquido mínimo dedicado aos dados do notfeed segue a fórmula:

$$\text{Volume de Dados Mínimo} = \frac{N_{\text{páginas}} \times \text{Tamanho Médio} \times (1 + \text{Overhead}_{0{,}25\text{ a }0{,}35})}{0{,}80}$$

A tabela abaixo aplica exclusivamente os três perfis médios de página definidos na Seção 2.2 (**32 KiB** apenas N1, **608 KiB** médio recomendado e **2,5 MiB** mídia pesada) às quantidades típicas dos perfis da Seção 2.1:

| Quantidade de Páginas Sustentadas | Somente Nível 1 (~32 KiB/pág.) | Perfil Médio Recomendado (~608 KiB/pág.) | Cenário Pessimista com Mídia Pesada (~2,5 MiB/pág.) |
| :--- | :--- | :--- | :--- |
| **50 páginas** *(Auto-Hospedado)* | `~2,5 a 2,7 MiB` *(1,6 MiB brutos)* | `~47,5 a 51,3 MiB` *(~30,4 MiB brutos)* | `~195 a 211 MiB` *(125 MiB brutos)* |
| **1.000 páginas** *(Referência base)* | `~50 a 54 MiB` *(32 MiB brutos)* | `~950 MiB a 1,03 GiB` *(~608 MiB brutos)* | `~3,9 a 4,2 GiB` *(2,5 GiB brutos)* |
| **2.000 páginas** *(Hub Comunitário)* | `~100 a 108 MiB` *(64 MiB brutos)* | `~1,9 a 2,1 GiB` *(~1,22 GiB brutos)* | `~7,8 a 8,4 GiB` *(5,0 GiB brutos)* |
| **5.000 páginas** *(Arquivista / Espelho)* | `~250 a 270 MiB` *(160 MiB brutos)* | `~4,8 a 5,1 GiB` *(~3,04 GiB brutos)* | `~19,5 a 21,1 GiB` *(12,5 GiB brutos)* |

Ao dimensionar o disco total da VPS (faixas de 10–20 GiB, 20–40 GiB e 40–80 GiB na Seção 2.1), soma-se ao volume de dados acima o espaço reservado ao sistema operacional, logs efêmeros e fila temporária de empacotamento `.car` (M4).

Com o dimensionamento calibrado, o Modo Cliente na Amino DHT como padrão e a disciplina Zero-Chave nos perfis comunitários (ou geração local CSR/TUF no Módulo M5 em auto-hospedagem), qualquer voluntário opera um **Nó Comunitário Unificado `Node.js + (Helia + Nostr)`** com custo previsível, alta resiliência e impacto mínimo mesmo sob abuso ou incidentes de rede.
