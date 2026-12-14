# Estado da etapa 2 — concluída

Encerrada em 22/11/2026. Fases 2.1–2.7 aprovadas. Revisão de código auditada e publicada pelo usuário: **8bf5b95c0eb2d1d5e9fa77a97755dacd85d81242**. `executionStarted: true` permanece no manifesto; o recibo final registra `status: passed`. Etapa 3 não iniciada.

## Aceite final

`mise exec -- node tooling/maintenance/gate.mjs 2.7` retornou zero, com os 30 checks contratados, entre 20:43 e 20:59 UTC. Fontes, contratos e locks permaneceram estáveis. Nenhum check obrigatório omitido, falha, skip ou flaky.

- Gate: .artifacts/maintenance/2.7/final/2026-11-22T20-43-35.989Z-561e8488-9265-48f6-81a8-00393655ef27/evidence.json.
- CI real: [run 45056828696/1](https://github.com/migmoroni/notificationfeed/actions/runs/45056828696), push à main, Ubuntu 24.04 x64, job web e dez checks aprovados. Serviço, ZIP, manifesto, revisão, bootstrap/setup, locks e hashes conferidos. Recibo do gate: .artifacts/ci/receipts/current-wl2DRn/evidence.json.
- Resumo: .artifacts/maintenance/consolidation/closure/summary.json. Logs e recibos anteriores permanecem imutáveis; as provas negativas de contrato/CI antiga não representam aprovação.

| Prova                | Resultado                                                                                     |
| -------------------- | --------------------------------------------------------------------------------------------- |
| Verificadores Node   | 112 aprovados: 41 árbitro e 71 permanentes                                                    |
| Unitários do produto | 207 aprovados, identidades preservadas                                                        |
| Rust                 | Um teste de regressão de segurança de origens URL, além de Cargo check/test, rustfmt e Clippy |
| Chromium             | Dev 1, produção 3 e atualização/offline 3 aprovados, com dados preservados                    |
| Desktop              | AppImage construído, ELF/identidade/assets inspecionados antes dos testes finais web          |
| Ambiente             | Bootstrap/setup limpos, versões exatas e doctor web/desktop aprovados                         |
| Qualidade            | Contratos, fronteiras, restrições, tipos, lint e formatação aprovados                         |

A cobertura Rust/AppImage não constitui E2E nativo de WebView ou notificações.

## Identidade das fontes

- Snapshot do árbitro: 22ab6f0dcde91a77022f3e8d6e1bf266a35253768810f7c706418c78ec089b12.
- Contratos do árbitro: e395cce5d7b0790fd2c7caaa0a998a2cc229dfaa7991eb72bc019e021b4fe8f7.
- Fingerprint CI: 7909b845790d8e260b3874b983602d4c0b77725c216202ffa897b19fdfc94f4a.
- Contratos CI: 2fba93f7142b7943bf9399d9de6cf94f4e0f64709f253c15cd47c4a7b4d500e6.

As duas famílias usam normalizações próprias. Este estado vivo é excluído dos fingerprints; seu registro de encerramento não altera as fontes aprovadas. Nenhum código, contrato ou lock foi alterado após a CI.

## Checkpoint e recuperação

Checkpoint final: .artifacts/maintenance/checkpoints/2.7/current-OoRWam/evidence.json. Contém head.bundle, sources.tar.gz, snapshot.json e state.md com hashes. Dez comandos de recuperação e cinco de bootstrap/setup limpo passaram. A restauração ocorreu em diretório temporário externo; a instalação recebeu as fontes recuperadas. Revisão, fontes, cinco locks e índice original conferidos. Ferramentas/cache temporários foram descartados; provas e arquivos de recuperação permanecem.

Para recuperar, conferir os hashes de evidence.json, escolher destino novo fora do checkout e seguir a receita em [2.7](fases/2.7-consolidacao.md): clonar head.bundle sem checkout, executar read-tree HEAD no destino, extrair sources.tar.gz e restaurar state.md na pasta deste plano. Comparar snapshot do destino com snapshot.json antes de preparar o ambiente por [development.md](../../development.md). Não restaurar sobre trabalho existente.

Checkpoints anteriores de 2.3/2.4 e tentativas de 2.7 foram preservados. O checkpoint final acima corresponde à revisão publicada e substitui os checkpoints locais provisórios como referência de encerramento.

## Segurança e limites

Auditoria online final aprovada: 67 achados classificados como não aplicáveis sob 15 condições demonstradas, zero risco aplicável pendente. Essas decisões exigem nova revisão até **27/11/2026**; não renovar datas automaticamente. Advisory/caminho desconhecido, revisão vencida ou condição invalidada devem continuar reprovando o check permanente.

RUSTSEC-2026-0592 foi corrigido por url 2.5.8 → 2.5.9 e form_urlencoded 1.2.2 → 1.2.3, sem outra resolução, Cargo.toml ou feature alterada. Provas vermelha/verde, delta e decisões estão em url-security-fix e na ADR 008. A requalificação usou o perfil atual completo 2.5/provision, preservando a tentativa histórica de 2.4 que precedia a confiança isolada do mise. Sem relaxar testes, criar wrapper ou confiar globalmente.

Mantidos três workspaces e pacote único, banco notfeed-v2 v18, formatos, contas, URLs, app.notfeed.desktop e permissões. Sem reorganização de negócio, plataformas novas, SQLite ativo, reescritas Rust/C++ ou bindings adicionais.

## Ambiente entregue

Debian 13 x64 local e Ubuntu 24.04 x64 na CI. Mise pessoal 2026.11.11; Node 24.22.3; pnpm JS 11.28.12; Rust 1.100.0 com rustfmt/Clippy; cargo-audit 0.23.0. Ferramentas por usuário, seleção por projeto/processo e locks próprios de mise/pnpm/Cargo. Setup web, desktop e CI separados. Sem Docker ou runner próprio.

Bootstrap local valida o mise existente; download isolado exige --install-dir absoluto explícito. Setup não edita shell/defaults nem substitui ferramentas pessoais. Rustup usa --no-self-update. Inclusão de ~/.local/bin no PATH foi solicitação separada do usuário. Rotina, atualização deliberada dos pins, requisitos Debian e comandos permanentes estão em [development.md](../../development.md) e [build-targets.md](../../build-targets.md).

## Histórico e retenção

Predecessores aprovados seguem encadeados nos recibos e ponteiros .artifacts/maintenance/2.1–2.6. historical-gates.json preserva a aceitação dos checklists históricos sem reescrevê-los. 2.6/final: 2026-11-22T18-05-17.792Z-6bba1213-5980-4f8a-b161-5785763eed00/evidence.json. Requalificação URL: 2.5/provision/2026-11-22T15-43-18.574Z-fb10d5eb-9d42-4280-ac31-c60dd773cc30/evidence.json. Decisões vigentes nas ADRs 008 e 015–019.

Limpeza final por artifacts:clean --caches em .artifacts/maintenance/consolidation/closure/cleanup.json. Cache Cargo removido. **268 arquivos** de prova, relatórios, logs e recuperação tiveram hashes conferidos antes/depois; gate permaneceu íntegro. Conferência em closure/retention-verified.json e inventário em closure/report-hashes.json. .artifacts ficou em aproximadamente **2,03 GiB** (2.124.556 KiB). Não apagar a pasta inteira; novos builds recriam caches temporários. Leases protegem execuções ativas.

## Handoff

Etapa 2 sem pendências de implementação ou aceite. Próximo escopo: definir com o usuário os módulos e regras da etapa 3 e elaborar seu plano com contratos, fases e gates. Não iniciar extração de módulos automaticamente. Reavaliar CI de navegador/PWA, Rust/desktop e seleção por módulos no fechamento da etapa 3; distribuição e publicação têm escopo posterior próprio. Push e disparos remotos continuam pertencendo ao usuário.
