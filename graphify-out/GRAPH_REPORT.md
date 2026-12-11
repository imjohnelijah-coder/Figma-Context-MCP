# Graph Report - Figma-Context-MCP  (2026-12-11)

## Corpus Check
- 99 files · ~59,794 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 5 file(s) not represented in the graph (top: (none) 4, .example 1)

## Summary
- 903 nodes · 1869 edges · 67 communities (49 shown, 18 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 54 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `c083d65c`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- mcp/index.ts
- server.ts
- get-figma-data.ts
- text.ts
- layout.ts
- utils/common.ts
- steps
- extractors/types.ts
- error-meta.ts
- Framelink MCP for Figma
- style.ts
- compilerOptions
- built-in.ts
- Contributing to Framelink MCP for Figma
- devDependencies
- package.json
- Figma MCP Server Roadmap
- dependencies
- identity.ts
- benchmark-simplify.ts
- compare-formats.ts
- commands
- finalize.ts
- @figma/rest-api-spec
- figma-developer-mcp
- steps
- scripts
- design-extractor.ts
- gradient.ts
- ci.yml
- eslint.config.js
- serializable-design.ts
- serialize.ts
- server.json
- README.md
- scan-hidden-chars.mjs
- render-fixture.ts
- Security Policy
- js-yaml
- [0.8.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.7.1...v0.8.0) (2026-03-24)
- [0.7.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.6.6...v0.7.0) (2026-03-19)
- [0.11.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.10.1...v0.11.0) (2026-04-20)
- [0.12.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.11.0...v0.12.0) (2026-05-27)
- [0.13.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.12.0...v0.13.0) (2026-06-18)
- 0.3.0
- 0.4.0
- 0.5.0
- [0.9.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.8.1...v0.9.0) (2026-04-09)
- Release
- repository
- [0.10.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.9.0...v0.10.0) (2026-04-10)
- [0.10.1](https://github.com/GLips/Figma-Context-MCP/compare/v0.10.0...v0.10.1) (2026-04-10)
- [0.13.2](https://github.com/GLips/Figma-Context-MCP/compare/v0.13.1...v0.13.2) (2026-06-18)
- 0.2.2
- 0.2.2-beta.0
- 0.4.1
- 0.4.2
- 0.5.1
- 0.6.0
- 0.6.1
- 0.6.2
- 0.6.4
- [0.6.5](https://github.com/GLips/Figma-Context-MCP/compare/v0.6.4...v0.6.5) (2026-03-04)
- [0.6.6](https://github.com/GLips/Figma-Context-MCP/compare/v0.6.5...v0.6.6) (2026-03-04)
- [0.7.1](https://github.com/GLips/Figma-Context-MCP/compare/v0.7.0...v0.7.1) (2026-03-20)
- [0.8.1](https://github.com/GLips/Figma-Context-MCP/compare/v0.8.0...v0.8.1) (2026-04-07)

## God Nodes (most connected - your core abstractions)
1. `figma-developer-mcp` - 32 edges
2. `@figma/rest-api-spec` - 30 edges
3. `getFigmaData()` - 22 edges
4. `compilerOptions` - 22 edges
5. `FigmaService` - 21 edges
6. `hasValue()` - 17 edges
7. `vitest` - 16 edges
8. `main()` - 16 edges
9. `SimplifiedNode` - 16 edges
10. `parsePaint()` - 16 edges

## Surprising Connections (you probably didn't know these)
- `Core Data Flow` --references--> `layoutExtractor()`  [INFERRED]
  CLAUDE.md → src/extractors/built-in.ts
- `Core Data Flow` --references--> `textExtractor()`  [INFERRED]
  CLAUDE.md → src/extractors/built-in.ts
- `Core Data Flow` --references--> `visualsExtractor()`  [INFERRED]
  CLAUDE.md → src/extractors/built-in.ts
- `Core Data Flow` --references--> `componentExtractor()`  [INFERRED]
  CLAUDE.md → src/extractors/built-in.ts
- `Entry Points` --references--> `createServer()`  [INFERRED]
  CLAUDE.md → src/mcp/index.ts

## Import Cycles
- None detected.

## Communities (67 total, 18 thin omitted)

### Community 0 - "mcp/index.ts"
Cohesion: 0.07
Nodes (57): zod@^3.25.76, zod, createServer(), CreateServerOptions, registerTools(), RegisterToolsOptions, serverInfo, ServerTransport (+49 more)

### Community 1 - "server.ts"
Cohesion: 0.06
Nodes (49): cleye@^2.2.1, @modelcontextprotocol/sdk@1.29.0, cleye, @modelcontextprotocol/sdk, argv, main(), fetchCommand, run() (+41 more)

### Community 2 - "get-figma-data.ts"
Cohesion: 0.07
Nodes (25): Core Data Flow, downloadFigmaImages(), DownloadFigmaImagesHooks, DownloadFigmaImagesInput, DownloadFigmaImagesResult, DownloadImageNode, DownloadImagesOutcome, FigmaService (+17 more)

### Community 3 - "text.ts"
Cohesion: 0.08
Nodes (37): textExtractor(), Architecture, Basic Usage, Benefits, Built-in Extractors, Convenience Combinations, Creating Custom Extractors, Filtering and Options (+29 more)

### Community 4 - "layout.ts"
Cohesion: 0.13
Nodes (32): makeFrame(), makeGridParent(), buildSimplifiedFrameValues(), buildSimplifiedLayout(), buildSimplifiedLayoutValues(), ChildAxis, convertSelfAlign(), convertSizing() (+24 more)

### Community 5 - "utils/common.ts"
Cohesion: 0.11
Nodes (22): @jimp/core, @jimp/js-jpeg, @jimp/js-png, @jimp/plugin-crop, createTemp(), Jimp, stubExtra, stubFigmaService (+14 more)

### Community 6 - "steps"
Cohesion: 0.07
Nodes (26): FORCE_JAVASCRIPT_ACTIONS_TO_NODE24, NODE_ENV, jobs, release-please, name, on, push, permissions (+18 more)

### Community 7 - "extractors/types.ts"
Cohesion: 0.15
Nodes (22): allExtractors, collapseSvgContainers(), contentOnly, layoutAndText, layoutOnly, visualsOnly, BoundingBox, ExtractorFn (+14 more)

### Community 8 - "error-meta.ts"
Cohesion: 0.11
Nodes (18): buildForbiddenMessage(), FORBIDDEN_CAUSES, PROXY_HINTS, buildRateLimitMessage(), ErrorCategory, ErrorMeta, ErrorPhase, META (+10 more)

### Community 9 - "Framelink MCP for Figma"
Cohesion: 0.08
Nodes (24): Architecture, Build & Development Commands, Comment Policy, Communication Style, Configuration, Entry Points, Error Handling, External Libraries (+16 more)

### Community 10 - "style.ts"
Cohesion: 0.16
Nodes (18): gradientCss(), renderGradient(), verticalBlackToTransparent(), ColorValue, compositeOver(), convertColor(), CSSHexColor, CSSRGBAColor (+10 more)

### Community 11 - "compilerOptions"
Cohesion: 0.08
Nodes (23): compilerOptions, allowJs, baseUrl, checkJs, declaration, declarationMap, esModuleInterop, forceConsistentCasingInFileNames (+15 more)

### Community 12 - "built-in.ts"
Cohesion: 0.16
Nodes (20): COLLAPSIBLE_CONTAINER_TYPES, componentExtractor(), findOrCreateVar(), getInlineTextStyleCache(), getStyleCache(), getStyleMatch(), inlineTextStyleCaches, registerInlineTextStyle() (+12 more)

### Community 13 - "Contributing to Framelink MCP for Figma"
Cohesion: 0.10
Nodes (20): Before You Start, Code Formatting, Code Style and Standards, Commit Messages, Contributing Guidelines, Contributing to Framelink MCP for Figma, Development Commands, Development Setup (+12 more)

### Community 14 - "devDependencies"
Cohesion: 0.10
Nodes (20): devDependencies, eslint@^9.39.3, lefthook@^2.0.15, prettier@^3.5.0, tsup@^8.5.1, tsx@^4.21.0, @types/express@^5.0.0, @types/js-yaml@^4.0.9 (+12 more)

### Community 15 - "package.json"
Cohesion: 0.11
Nodes (18): author, bin, figma-developer-mcp, description, engines, node, files, homepage (+10 more)

### Community 16 - "Figma MCP Server Roadmap"
Cohesion: 0.11
Nodes (18): Advanced Styling, Component & Prototype Support (High Priority), Contributing, Core Feature Enhancements 🚀, Developer Experience 🛠️, Documentation & Testing, Enterprise & Advanced Features 🏢, Enterprise Support (+10 more)

### Community 17 - "dependencies"
Cohesion: 0.11
Nodes (18): dependencies, cross-env@^7.0.3, express@^5.2.1, @figma/rest-api-spec@^0.37.0, @jimp/core@^1.6.0, @jimp/js-gif@^1.6.0, @jimp/js-jpeg@^1.6.0, @jimp/js-png@^1.6.0 (+10 more)

### Community 18 - "identity.ts"
Cohesion: 0.20
Nodes (13): hasImageFillOnSelfOrDirectChildren(), visualsExtractor(), buildSimplifiedEffects(), simplifyBlur(), simplifyDropShadow(), simplifyInnerShadow(), buildSimplifiedStrokes(), formatRGBAColor() (+5 more)

### Community 19 - "benchmark-simplify.ts"
Cohesion: 0.16
Nodes (11): argv, countOutputNodes(), countRawNodes(), ExtractorTiming, formatBytes(), formatMs(), INPUT_PATH, main() (+3 more)

### Community 20 - "compare-formats.ts"
Cohesion: 0.12
Nodes (14): countNodes(), design, inputPath, jsonBytes, jsonOut, nodeCount, outDir, stem (+6 more)

### Community 21 - "commands"
Cohesion: 0.12
Nodes (15): format, lint, scan-hidden-chars, type-check, glob, run, glob, run (+7 more)

### Community 22 - "finalize.ts"
Cohesion: 0.19
Nodes (14): applyTemplateRefs(), bodyOf(), collectElements(), countStyleRefs(), walk(), deduplicateElements(), ELEMENT_OMIT_KEYS, elementId() (+6 more)

### Community 23 - "@figma/rest-api-spec"
Cohesion: 0.26
Nodes (11): @figma/rest-api-spec, extractFromDesign(), maybeYield(), processNodeWithExtractors(), shouldProcessNode(), shouldTraverseChildren(), extractWithSeed(), extraStyles (+3 more)

### Community 24 - "figma-developer-mcp"
Cohesion: 0.14
Nodes (13): [0.13.1](https://github.com/GLips/Figma-Context-MCP/compare/v0.13.0...v0.13.1) (2026-06-18), 0.2.2-beta.1, 0.3.1, 0.4.3, 0.5.2, 0.6.3, Bug Fixes, figma-developer-mcp (+5 more)

### Community 25 - "steps"
Cohesion: 0.14
Nodes (13): description, name, runs, steps, using, name, run, shell (+5 more)

### Community 26 - "scripts"
Cohesion: 0.14
Nodes (14): scripts, benchmark:simplify, build, dev, dev:cli, format, inspect, lint (+6 more)

### Community 27 - "design-extractor.ts"
Cohesion: 0.21
Nodes (8): vitest, parseAPIResponse(), simplifyRawFigmaObject(), Extracted, fixtureNodes, simplifyComponents(), simplifyComponentSets(), tagError()

### Community 28 - "gradient.ts"
Cohesion: 0.21
Nodes (13): convertGradientToCss(), findExtendedLineIntersections(), formatStops(), GRADIENT_RENDERERS, GradientGeometry, GradientMapper, GradientPaint, GradientStop (+5 more)

### Community 29 - "ci.yml"
Cohesion: 0.15
Nodes (12): name, runs-on, steps, jobs, ci, name, on, pull_request (+4 more)

### Community 30 - "eslint.config.js"
Cohesion: 0.18
Nodes (10): eslint-config-prettier@^10.0.1, @eslint/js@^9.33.0, globals@^17.3.0, @typescript-eslint/eslint-plugin@^8.56.1, @typescript-eslint/parser@^8.56.1, eslint-config-prettier, @eslint/js, globals (+2 more)

### Community 31 - "serializable-design.ts"
Cohesion: 0.29
Nodes (6): SimplifiedDesign, isAutoGeneratedName(), isNoiseName(), SerializableDesign, stripNoiseName(), wrapForSerialization()

### Community 32 - "serialize.ts"
Cohesion: 0.49
Nodes (7): serializeResult(), maybeQuote(), quote(), renderNode(), renderStyleValue(), serializeAsTree(), dumpYaml()

### Community 33 - "server.json"
Cohesion: 0.22
Nodes (8): description, name, packages, repository, source, url, $schema, version

### Community 34 - "README.md"
Cohesion: 0.25
Nodes (7): Demo, Getting Started, How it works, Learn More, MacOS / Linux, Star History, Windows

### Community 35 - "scan-hidden-chars.mjs"
Cohesion: 0.29
Nodes (5): files, isMarkdown(), MD_EXTENSIONS, PATTERNS, scanFile()

### Community 36 - "render-fixture.ts"
Cohesion: 0.29
Nodes (5): design, output, { values }, isOutputFormat(), VALID_OUTPUT_FORMATS

### Community 37 - "Security Policy"
Cohesion: 0.29
Nodes (6): How to Report, MCP Security Best Practices, Reporting a Vulnerability, Response Timeline, Security Policy, Supported Versions

### Community 38 - "js-yaml"
Cohesion: 0.33
Nodes (4): dotenv@^16.4.7, js-yaml@^4.1.1, dotenv, js-yaml

### Community 39 - "[0.8.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.7.1...v0.8.0) (2026-03-24)"
Cohesion: 0.40
Nodes (5): [0.8.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.7.1...v0.8.0) (2026-03-24), ⚠ BREAKING CHANGES, Code Refactoring, Features, Performance Improvements

### Community 40 - "[0.7.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.6.6...v0.7.0) (2026-03-19)"
Cohesion: 0.50
Nodes (4): [0.7.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.6.6...v0.7.0) (2026-03-19), ⚠ BREAKING CHANGES, Bug Fixes, Features

### Community 41 - "[0.11.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.10.1...v0.11.0) (2026-04-20)"
Cohesion: 0.67
Nodes (3): [0.11.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.10.1...v0.11.0) (2026-04-20), Bug Fixes, Features

### Community 42 - "[0.12.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.11.0...v0.12.0) (2026-05-27)"
Cohesion: 0.67
Nodes (3): [0.12.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.11.0...v0.12.0) (2026-05-27), Bug Fixes, Features

### Community 43 - "[0.13.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.12.0...v0.13.0) (2026-06-18)"
Cohesion: 0.67
Nodes (3): [0.13.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.12.0...v0.13.0) (2026-06-18), Bug Fixes, Features

### Community 44 - "0.3.0"
Cohesion: 0.67
Nodes (3): 0.3.0, Minor Changes, Patch Changes

### Community 45 - "0.4.0"
Cohesion: 0.67
Nodes (3): 0.4.0, Minor Changes, Patch Changes

### Community 46 - "0.5.0"
Cohesion: 0.67
Nodes (3): 0.5.0, Minor Changes, Patch Changes

### Community 47 - "[0.9.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.8.1...v0.9.0) (2026-04-09)"
Cohesion: 0.67
Nodes (3): [0.9.0](https://github.com/GLips/Figma-Context-MCP/compare/v0.8.1...v0.9.0) (2026-04-09), Bug Fixes, Features

### Community 49 - "repository"
Cohesion: 0.67
Nodes (3): repository, type, url

## Knowledge Gaps
- **18 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `@figma/rest-api-spec` connect `@figma/rest-api-spec` to `server.ts`, `get-figma-data.ts`, `text.ts`, `layout.ts`, `utils/common.ts`, `extractors/types.ts`, `style.ts`, `built-in.ts`, `package.json`, `dependencies`, `identity.ts`, `design-extractor.ts`, `gradient.ts`?**
  _High betweenness centrality (0.131) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `getFigmaData()` (e.g. with `collapseSvgContainers()` and `.getRawFile()`) actually correct?**
  _`getFigmaData()` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `mcp/index.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.06651017214397496 - nodes in this community are weakly interconnected._
- **Why does `Architecture` connect `Framelink MCP for Figma` to `get-figma-data.ts`?**
  _High betweenness centrality (0.038) - this node is a cross-community bridge._
- **Should `server.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.06459627329192547 - nodes in this community are weakly interconnected._
- **Should `get-figma-data.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.0730804810360777 - nodes in this community are weakly interconnected._
- **Should `text.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.08205128205128205 - nodes in this community are weakly interconnected._