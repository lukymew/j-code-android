# CLAUDE.md

Fork do JCode (IDE Android nativa: Kotlin + Jetpack Compose + C++/NDK, MIT, minSdk/targetSdk 33,
somente arm64-v8a). Objetivo do fork: app leve de notas por voz, IA e terminal, compatível com
Obsidian (notas = arquivos `.md` numa pasta comum).

Responda ao usuário sempre em português do Brasil, de forma direta e em passos curtos.

## Fluxo de trabalho

- O usuário trabalha pelo celular. **Não compile localmente**: a compilação é no GitHub Actions
  (`.github/workflows/build-debug.yml`). Para validar, abra/atualize o PR e leia o resultado do CI.
- Não abra PR nem faça push em outra branch sem pedido explícito.
- Commits pequenos, uma ideia por commit.

## Decisões de produto já tomadas

- Manter o layout do JCode: gaveta esquerda, editor com abas, gaveta direita, barra superior,
  paleta de comandos. Barra inferior só no futuro, como opção nas configurações.
- Funcionalidades novas entram em módulos próprios (`:feature:notes`, `:feature:voice`,
  `:feature:ai`), tocando o mínimo no código existente.
- Ordem planejada:
  1. captura rápida em texto para uma pasta Inbox escolhida (Activity mínima, separada do shell);
  2. voz nessa captura (reconhecimento nativo do Android);
  3. ferramenta "Notas" na gaveta esquerda;
  4. aba "IA" na gaveta direita — leitura primeiro, escrita depois, sempre com diff para aprovação;
  5. distros Alpine e Debian;
  6. tela inicial com as 3 áreas no estado vazio do editor.
- Responsivo para tablet desde o início, via `:core:adaptive`.
- **Não reescrever o C++ existente.** Código novo de desempenho (índice de busca, parser de
  Markdown) pode ser Rust, em módulo separado, mais adiante.
- Licença MIT: manter os avisos de copyright (`LICENSE`) e `THIRD-PARTY-NOTICES.md` do projeto
  original. Ao adicionar dependência, registrar sua licença em `THIRD-PARTY-NOTICES.md`.

## Regras invioláveis do workbench

Fonte: `docs/specifications/06-workbench/01-shell-layout-and-navigation.md`.

1. **Não acrescentar parâmetros ao `JCodeShell`.** Usar `CompositionLocal` (o composable raiz está
   perto do limite de registradores por método do verificador do ART; mais parâmetros podem
   causar falha de verificação em runtime).
2. Usar `WindowInsets.imeAnimationTarget`, **nunca** `imePadding`.
3. **Não depender de `rememberSaveable`** dentro da árvore do workbench (a rotação troca
   modal/docked e descarta o registro). Guardar estado fora dessa composição.
4. Seleções persistidas de painéis/ferramentas devem ser **limitadas ao conjunto disponível**
   (`RightPanelSelection.clampedTo(allowed)`; `WorkbenchTool.available` + reset para `Explorer`).
5. Modal versus docked decide-se pela **altura** da janela (`JCodeWindowHeightClass`), nunca pela
   largura.
6. WebViews são re-parentadas, nunca descartadas, na troca de layout.
7. Botões destrutivos em diálogos não ficam na extremidade direita.

## Arquitetura (resumo)

- `:app` — integração + shell (`JCodeShell.kt`, `MainViewModel.kt`; ambos enormes, evite crescer).
- `:core:*` — editor, buffer, term, distro, lsp, debug, search, config, diag, design, adaptive, fs…
- `:feature:*` — explorer, editor-pane, debug, settings, sdk-manager, lsp-manager, marketplace,
  onboarding.
- `:native:*` — proot, vt, pty, buffer, editor-render, ripgrep-ffi, wasmtime-ffi (folhas, geram `.so`).
- **Regra de módulos:** `:core:*` nunca depende de `:feature:*`; `:feature:*` depende só de
  `:core:*` (e não de outro `:feature:*`); `:app` depende de tudo.
- Novo módulo Gradle: registrar em `settings.gradle.kts` e seguir o `build.gradle.kts` de um
  módulo `:feature:*` existente. Repositórios só em `settings.gradle.kts`
  (`FAIL_ON_PROJECT_REPOS`).
- Toda escrita em buffer passa por `EditorState.applyEdit` (dispatcher single-thread). Handles
  nativos/JNI são `AutoCloseable` + `Cleaner`.
- Pontos de encaixe: ferramenta da gaveta esquerda = `WorkbenchTool` (`workbench/WorkbenchModel.kt`);
  aba da gaveta direita = `RightPanelTab`; comandos = `CommandRegistry`/`PaletteCommandCatalog`.

## Build

Toolchain (fixada no repositório): JDK 21, Android SDK `compileSdk` 37.1, **NDK 30.0.16248370**,
CMake ≥ 3.24, Gradle wrapper 9.9.2, AGP 9.5.1, Kotlin 2.4.21. (O `CONTRIBUTING.md` menciona
NDK r27c; está desatualizado — vale o que está em `build.gradle.kts`.)

Comando: `./gradlew :app:assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`
(id `dev.blamspot.jcode.debug`).

- Só `arm64-v8a`. O primeiro build nativo precisa de rede (CMake baixa dependências fixadas).
- Sem `cargo` no PATH, os módulos `ripgrep-ffi`/`wasmtime-ffi` usam o stub CMake (a busca cai no
  fallback Kotlin). Build de release com Rust: ver `.github/workflows/release.yml`.
- Release/assinatura: `release.yml` (somente admin, ambiente `release`). Não mexer sem pedido.
- Hook de pré-commit (`scripts/check-no-host-root.sh`): proíbe `su`/Shizuku/permissões
  privilegiadas. Ativar com `sh scripts/install-git-hooks.sh`.

## Convenções

- Kotlin com `kotlin.code.style=official`; imitar o estilo do arquivo vizinho.
- Pacote/namespace: `dev.blamspot.jcode`.
- Specs em `docs/specifications/` descrevem o código como construído; atualizar a spec do
  subsistema quando mudar o comportamento. Cada spec termina com "Known gaps".
- Permissões só no momento do primeiro uso (nada de pedir tudo na abertura).
- Alguns arquivos (`JCodeShell.kt`, `ExplorerView.kt`, `SettingsFeature.kt`) têm bytes de controle
  literais: use `grep -a` ou a ferramenta Read.
- Não alterar editor, terminal, extensões ou shell sem que a tarefa peça.
