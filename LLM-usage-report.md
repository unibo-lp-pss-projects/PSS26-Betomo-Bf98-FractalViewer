# Traces of LLM use: PSS26-FractalViewer

*Analysis date: 2026-12-11. Scope: every tracked file (Java sources, tests, Gradle build, LaTeX report, Mermaid diagrams) and the full git history (131 commits by `bf98` / Biagio Fino and `Betomo` / Tommaso Bedetti). The CI commit `7359053` (teacher's machinery) is excluded.*

## TL;DR

- **The students declare LLM use.** `relazione_latex/sezioni/3_sviluppo.tex:305-314` (§ "Risorse e strumenti di supporto allo sviluppo") says LLM tools were used for:
  - evaluating implementation choices and fixing errors;
  - **asynchronous rendering** (`Task`, `ExecutorService`, `Supplier`);
  - **JUnit test cases**;
  - **Javadoc**;
  - Gradle configuration problems.
- **The traces found match the declaration.** The clearest ones are the async-rendering commit (`2d9ae30`), the bulk "Fix checkstyle" rewrite by Bedetti (`41ca409`), and the uniform Javadoc and test style.
- **Nothing suggests undeclared, wholesale generation.** The history grows step by step: small paired impl/test commits, human typos, messy early code that gets cleaned up later, and design choices the authors can explain in the report.
- **No explicit markers.** There are no `Co-Authored-By` trailers, no AI tool config files (`.cursor`, `CLAUDE.md`, copilot files) in any revision, no leftover chatbot phrasing, and no emoji or English boilerplate in an otherwise Italian codebase.

Overall verdict: **LLM assistance is moderate, declared, and concentrated in the areas the students listed.** Some passages go a little beyond "support": in a few places whole blocks look adopted more or less verbatim (see §1 and §2).

---

## Findings, by strength of evidence

### 1. Async rendering pasted as one block (commit `2d9ae30`, Fino): **strong, declared**

`Implementata esecuzione asincrona del rendering nella GUI.` (2026-11-27 13:30) adds 104 lines in a single commit, 18 minutes after `prepareRender()` was added to the controller (`478cdf9`, 13:10). The block contains:

- an `ExecutorService` with a custom `ThreadFactory` (named, daemon thread);
- a `Task<int[]>` wrapper, `setOnSucceeded` / `setOnFailed`;
- a stale-result guard based on a monotonically increasing `renderVersion`;
- `cancel(true)` on the previous task;
- an overridden `Application.stop()` that calls `shutdownNow()`.

Why it looks LLM-assisted:
- The design is complete and idiomatic on the first try. There are no intermediate commits, while every other feature in the repo shows trial and error.
- Every step carries a short imperative comment in the same register (`// Assegna un ID alla nuova richiesta.`, `// Richiede l'annullamento del task precedente.`, `// Ottiene i parametri correnti sul thread JavaFX.`, `// Inserisce il task nell'executor.`). This is the typical "commented walkthrough" style of generated code.
- The indentation of the inserted block (tabs) differs from the surrounding code (spaces) at that point in history, which is consistent with a pasted chunk.
- In `src/main/java/.../view/JFXFractalAppGUI.java:99-121`, `414-481` the new fields are declared *after* `start()` in the original commit, appended where the snippet was pasted.

Counterpoint: Fino's self-assessment (`4_conclusioni.tex:22-27`) correctly states that obsolete renders are not really interrupted. `cancel(true)` is issued, but `FractalRenderer.render` never checks the interrupt flag. This shows real understanding of the code's limits.

### 2. Bulk "Fix checkstyle" rewrite (commit `41ca409`, Bedetti): **strong**

On 2026-12-05 one commit touches 7 files (+340/−129): `ColorPalette`, `GrayscalePalette`, `RainbowPalette`, `JuliaCalculator` and their three tests. Before and after:

| Before (Bedetti's own earlier code) | After `41ca409` |
|---|---|
| Allman braces, mixed tabs/spaces, `implements FractalCalculator{` | Uniform 4-space K&R style |
| Conversational comments: `/** Inserisco poi i costruttori per inizializzare le due variabili. */` | Formal Javadoc on **every** field and constant: `/** Componente reale della costante complessa c. */` |
| `assertEquals(0xFF000000, palette.colorFor(100, 100));` | Magic numbers lifted into named constants, each with its own Javadoc (`/** Numero di iterazioni oltre il limite massimo. */ ABOVE_MAX_ITERATIONS = 150`) and assertions split one argument per line |
| `import static ...Assertions.*;` | Explicit imports |

An IDE formatter or Checkstyle autofix does not write Italian Javadoc sentences for 20+ constants. The consistency and phrasing point to an LLM asked to "fix these checkstyle warnings". This matches the declared "documentazione Javadoc" use, though here it is applied to the whole file set in one go.

### 3. Test suites: **medium, declared**

Files: `FractalRendererTest`, `FractalControllerTest`, `FractalModelTest`, `JuliaCalculatorTest`, palette tests.

- Each test has a one-line `Verifica che …` Javadoc, with very uniform templating across both authors.
- Invalid-input coverage is systematic: `0`, negatives, `Double.NaN`, `Double.POSITIVE_INFINITY`, and `null` for each parameter. This is the checklist an LLM usually produces.
- The same explanatory comment appears in two test files: `// Utilizziamo un calculator fittizio … (vedi: "test double", "test stub").`
- **Copy/paste defect** in `FractalControllerTest.java:203-223`: `testZoomOut` is a duplicate of `testZoomIn`. It still uses `zoomFactor = 2.0`, while its comment says `0.005 / 0.5 == 0.010`, so zoom-out is never tested. Template-driven test generation (human or LLM) often leaves this kind of mistake.

Counterpoint: tests arrive in small commits right after each feature (e.g. `629d42d` → `dade2ee`, 3 minutes apart), and the comments carry hand-worked arithmetic (`// 255 * 50 / 100 == 127 (7F)`). That points to real authorship with LLM help, not wholesale generation.

### 4. Palette refactor (commit `6a5c1e0`, Bedetti): **weak to medium**

The palettes move from `javafx.scene.paint.Color` with `hue ∈ [0,360]` to `java.awt.Color.HSBtoRGB` with `hue ∈ [0,1]` returning ARGB `int`. The commit carries the comment `// Necessario per conversione HSB to RGB.` and test comments such as `// 50 / 100 è 0.5, confrontare valore ARGB con HSBtoRGB(0.5f, 0.8f, 1.0f)`, which read like explanations given to the author. The hard-coded expected values `0xFF33FFFF` / `0xFFFF3333` were most likely computed by running `HSBtoRGB`, or obtained from an assistant. Bedetti names palettes as the hardest part (`4_conclusioni.tex:38-41`), which fits seeking help there.

### 5. Javadoc register across the codebase: **weak, declared**

Javadoc is very regular in both authors' code: `Restituisce …` / `@return …` mirrors, `Aggiorna …`, `<p>Spiegazione del funzionamento:` blocks. It is consistent with LLM-drafted documentation, which is declared. Human slips remain, which shows editing by hand:
- `FractalController.java:112`: `@throws … Se il frattale di ingrandimento non è valido` (should be *fattore*);
- `FractalRenderer.java:11`: `assegna un color` (should be *colore*);
- `MandelbrotCalculator.java:30`: `@throws IllegalArgumentsException` (non-existent class).

### 6. Report (LaTeX): **weak**

- The Analysis, Design and Development chapters are fluent and well structured, but they follow the course's mandated template (Problema / Soluzione, required sections), so structure alone proves nothing. The prose is consistent with the code and points to real permalinks.
- **User guide (`5_guida-utente.tex`)** reads differently from the other chapters: 2-space LaTeX indentation instead of tabs, a terse impersonal voice ("si usa", "si preme"), short sub-sections. It also has a **factual error**: it says the side panel holds, from the top, iterations → buttons → width/height fields → log. In the code (`JFXFractalAppGUI.java:314-323`) the order is iterations → width/height fields → apply/export/reset buttons → log. A description written without looking at the running app (from code or from a prompt) would make this kind of error.
- **Bedetti's self-assessment** (`4_conclusioni.tex:42-51`) lists the weaknesses an automated code review typically reports: strings instead of an `enum` in the combo box, an overgrown View class, a non-configurable Julia `c`. This is plausibly the result of asking an LLM to critique the code, but it is equally plausible as genuine reflection.

---

## Evidence *against* heavy or undeclared generation

- **Organic history.** The features build up over ~8 weeks through branches (`model`, `controller`, `gui`, `palette`, `julia`, `styleFix`) and merges, with impl and test commits paired minutes apart.
- **Early code is messy and then cleaned up.** Examples: Julia's first version (`ba8aabc`) is an obvious hand copy of `MandelbrotCalculator`, with mixed indentation and a Javadoc block placed *inside* the class body. The first palettes use an abstract class with a pointless `copy()` method.
- **Human typos** and Italian/English mixing in identifiers and comments (see §5).
- **The style quality step comes from tooling.** The 2026-12-05 sweep of `Fix checkStyle …` / `Fix pmd …` commits (one file per commit for Fino) shows the late quality jump came from responding to static analysis warnings.
- **Correct self-knowledge** of the code's limits in the report (see §1 counterpoint).

## Absent markers (checked, none found)

- `Co-Authored-By`, "generated by", or tool names in any commit message (all branches).
- AI tool config files in any revision (`.cursor*`, `CLAUDE.md`, `.github/copilot*`, `.aider*`, prompt files).
- Chatbot leftovers ("Certo!", "Ecco il codice", "Here is", "As an AI"), English boilerplate in the Italian code, emoji, typographic em-dashes or other non-Italian Unicode in sources or report.
