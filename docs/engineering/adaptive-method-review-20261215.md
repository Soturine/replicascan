# Adaptive engineering and evaluation review — replicascan

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit. No change to existing release/requirements.

## Observed baseline
README + AGENTS.md: Android local-first scanner, v0.4.1 development, sourceUri canonical, Room migrations, ML Kit, offline OCR/export, artistic motion gate.

## Method selection and rationale
Use human-centered design and visual review for editor/mascot, exploratory prototypes for motion, contract/property tests and selective TDD for image/document lifecycle, migrations and export atomicity. Native device tests are essential for camera, OCR, process death, low memory, storage/URI behavior.

## Candidate qualification scenarios
Imported 3-page fixture with one inaccessible URI must not silently become a 2-page success; rotation and OCR can produce several legitimate layouts without a golden screenshot enforcing exact pixels. Compare PDF text and page count, reopen artifact, preserve original, exercise RTL/TalkBack/font scaling and camera permission denial. Use real device evidence for physical scanner.

## Boundaries and next evidence
Keep AGENTS gates and release policy, local data privacy, no backend rewrite. Dependency PRs are separate; no merge or test run. Compare quality, P95 export cost, memory and correction time, not number of tests or animation frames.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://developer.android.com/training/testing/fundamentals
- https://www.w3.org/WAI/test-evaluate/
- https://csrc.nist.gov/Projects/ssdf

## Worked lifecycle and user qualification (NOT_RUN)

Use AGENTS.md and its engineering constitution; inspect core-data, feature editor/export and existing Room schemas/tests before changes. Fixture: import a three-page synthetic document; revoke access to one source before copy completion. Expected: no silent two-page success, original external URI unchanged, no partial import committed as complete; if rollback required inspect DB and private artifact state. Valid rotation/crop or OCR layout alternatives may pass provided page identity/order, content and declared quality are preserved. Test process interruption, migration from a supported old schema, export reopen/page count, and source/cache separation. Do not require exact rendered pixels for equivalent UI. Compare current implementation against minimal fix; prefer existing native instrumentation and unit tests, evaluate actual device camera/OCR, TalkBack/RTL/font scaling separately. Record app/build/device/API, fixture hashes, output read-back, latency/memory, missing coverage and reviewer task success. No new backend, source deletion, CI or release claim. [Android testing](https://developer.android.com/training/testing/fundamentals).

### Auditoria de contrato efetivo de importação/exportação (2026-12-15)

Baseline `0775a2853749d8d24b2dcbb6e531e66b715e8051`, 561 blobs inventariados. Lidos: [ScanDraftCoordinator.kt](https://github.com/Soturine/replicascan/blob/0775a2853749d8d24b2dcbb6e531e66b715e8051/app/src/main/java/com/soturine/replicascan/app/ScanDraftCoordinator.kt), [ScanDraftCoordinatorTest.kt](https://github.com/Soturine/replicascan/blob/0775a2853749d8d24b2dcbb6e531e66b715e8051/app/src/test/java/com/soturine/replicascan/app/ScanDraftCoordinatorTest.kt), [DefaultExportRepository.kt](https://github.com/Soturine/replicascan/blob/0775a2853749d8d24b2dcbb6e531e66b715e8051/core-data/src/main/java/com/soturine/replicascan/core/data/export/DefaultExportRepository.kt).

**Correção de interpretação da proposta anterior.** Importação parcial é comportamento intencional no contrato observado: se alguma fonte foi importada, cria o draft e retorna Success com importedCount e failureCount. O teste partialImportPersistsSuccessfulSourcesInInputOrder espera primeira e terceira páginas e Success com 2,1. Falha total ou entrada vazia tem tratamento próprio; exceção/cancelamento aciona rollback, inclusive contexto NonCancellable. Logo, não exigir importação all-or-nothing nem reprovar um draft de duas páginas por si só. Exigir que o resultado parcial não seja silenciosamente representado como sucesso integral; investigar propagação dos contadores até a UI antes de propor correção. Exportação é outro contrato: ordenação por índice, exceção PAGE_UNREADABLE, limpeza em falha. Não aplicar a política de importação à exportação por analogia.

**Discriminantes e alternativas.** Testar primeiro o caso já coberto e rastrear consumidores de Success/Failure. Controle: três fontes, segunda ilegível, draft com duas na ordem original e aviso correspondente; resultado com duas e failureCount zero é diferente de parcial informado. Outra falha ocorre após criação/cópia e exige verificar limpeza efetiva, não só chamada de mock. Para exportação, interromper stream controlado, observar artefato parcial e status; não fixar ordem interna de funções se ordem das páginas e atomicidade pública forem preservadas. Simulação JVM é evidência de lógica; instrumentação Android e verificação em dispositivo são outras evidências. Não afirmar defeito visual nem perda de arquivo sem execução.

**Decisão metodológica:** manter testes existentes que especificam comportamento; caracterização antes de refatoração, contratos/propriedades para contagem, ordenação, cleanup e persistência, testes de integração para MediaStore/filesystem, testes exploratórios e acessibilidade para mensagens, rotação, recuperação e navegação. Comparar solução nativa, manutenção do coordenador atual e alternativas somente se houver lacuna reproduzida. Avaliar latência e memória por tamanho/páginas/dispositivo sem meta artificial. Investigar documentação Android atual e tradeoffs antes de alterar arquitetura, sem hardcode de estratégia. Fontes iniciais: [Android testing](https://developer.android.com/training/testing), [Android app architecture](https://developer.android.com/topic/architecture). Nenhuma execução, mudança de runtime ou release: NOT_RUN.
