## [0.4.29](https://github.com/brillout/react-streaming/compare/v0.4.28...v0.4.29) (2026-12-09)


### Bug Fixes

* count useAsync()'s infinite-loop check per render, not per process ([#73](https://github.com/brillout/react-streaming/issues/73)) ([5099f0e](https://github.com/brillout/react-streaming/commit/5099f0e4f2108e4fb5eae30fe0057cd35f9b17ca))



## [0.4.28](https://github.com/brillout/react-streaming/compare/v0.4.27...v0.4.28) (2026-11-26)


### Bug Fixes

* don't call `onBoundaryError()` when react-streaming aborts the render ([#71](https://github.com/brillout/react-streaming/issues/71)) ([caa4a58](https://github.com/brillout/react-streaming/commit/caa4a58d225fb2ea689771f1e78f2e51d1cf397c))



## [0.4.27](https://github.com/brillout/react-streaming/compare/v0.4.26...v0.4.27) (2026-11-25)


### Bug Fixes

* stop calling `onBoundaryError()` with the error `renderToStream()` rejects with ([#69](https://github.com/brillout/react-streaming/issues/69)) ([6f4aca9](https://github.com/brillout/react-streaming/commit/6f4aca95f4a93259bde815ade41a6b9e8c709a83))



## [0.4.26](https://github.com/brillout/react-streaming/compare/v0.4.25...v0.4.26) (2026-11-11)


### Bug Fixes

* render Web Streams with the same React renderer as Node.js Streams ([#66](https://github.com/brillout/react-streaming/issues/66)) ([0705ce9](https://github.com/brillout/react-streaming/commit/0705ce9bfad02e0544ec11b05380474f4e88afd8))



## [0.4.25](https://github.com/brillout/react-streaming/compare/v0.4.24...v0.4.25) (2026-11-02)


### Bug Fixes

* don't crash on errors whose message has a blank line ([#65](https://github.com/brillout/react-streaming/issues/65)) ([299d98f](https://github.com/brillout/react-streaming/commit/299d98f304a02247ddc5edab04358ee43fe5b8dc))



## [0.4.24](https://github.com/brillout/react-streaming/compare/v0.4.23...v0.4.24) (2026-11-01)


### Bug Fixes

* end streams ~2ms sooner by using `setImmediate()` instead of `setTimeout(fn, 0)` ([#64](https://github.com/brillout/react-streaming/issues/64)) ([15dc65d](https://github.com/brillout/react-streaming/commit/15dc65deec7513a6cef8dba159ce1a7d3f25b071))



## [0.4.23](https://github.com/brillout/react-streaming/compare/v0.4.22...v0.4.23) (2026-10-23)


### Bug Fixes

* make the returned abort() work with Web Streams ([#63](https://github.com/brillout/react-streaming/issues/63)) ([792858a](https://github.com/brillout/react-streaming/commit/792858ab38128ce5c5c05f83f973a917baad0710))



## [0.4.22](https://github.com/brillout/react-streaming/compare/v0.4.21...v0.4.22) (2026-10-23)


### Features

* `signal` option ([#62](https://github.com/brillout/react-streaming/issues/62)) ([099182d](https://github.com/brillout/react-streaming/commit/099182dc204fc4d06423670a72320908d1572e5e))



## [0.4.21](https://github.com/brillout/react-streaming/compare/v0.4.20...v0.4.21) (2026-10-01)


### Bug Fixes

* abort rendering when the client disconnects ([#61](https://github.com/brillout/react-streaming/issues/61)) ([16bba97](https://github.com/brillout/react-streaming/commit/16bba97c6a06d92567955a43101ba337212ef915))
* write chunks injected while the stream is ending ([#60](https://github.com/brillout/react-streaming/issues/60)) ([8e51edc](https://github.com/brillout/react-streaming/commit/8e51edcf3fb3f6e6d7ee2f5ec16f65c5fcc2d0da))



## [0.4.20](https://github.com/brillout/react-streaming/compare/v0.4.19...v0.4.20) (2026-06-12)


### Bug Fixes

* inline large Suspense boundaries when streaming is disabled (fix [#58](https://github.com/brillout/react-streaming/issues/58)) ([#59](https://github.com/brillout/react-streaming/issues/59)) ([aff799a](https://github.com/brillout/react-streaming/commit/aff799a9629b148a6bef6a6541fabedac733a09f))



## [0.4.19](https://github.com/brillout/react-streaming/compare/v0.4.16...v0.4.19) (2026-06-08)


### Bug Fixes

* fix race conditions when closing and destroying streams ([#56](https://github.com/brillout/react-streaming/issues/56)) ([c88f508](https://github.com/brillout/react-streaming/commit/c88f508ceb7a8b3acd1e5f8cf28e93cf931c2993))
* update @brillout/json-serializer@0.5.23 ([#57](https://github.com/brillout/react-streaming/issues/57)) ([c77ddc5](https://github.com/brillout/react-streaming/commit/c77ddc50ee9a1b56a8f5aee55868522d2ba30dd7))



## [0.4.16](https://github.com/brillout/react-streaming/compare/v0.4.15...v0.4.16) (2026-03-04)


### Bug Fixes

* export RenderToStreamOptions ([ed955b8](https://github.com/brillout/react-streaming/commit/ed955b89542baa639daa76d7308a0f44f5971ad4))



## [0.4.15](https://github.com/brillout/react-streaming/compare/v0.4.14...v0.4.15) (2025-12-15)


### Bug Fixes

* avoid breaking ssrFixStacktrace (vitejs/vite[#21269](https://github.com/brillout/react-streaming/issues/21269)) (vikejs/vike[#2942](https://github.com/brillout/react-streaming/issues/2942)) ([59d1e34](https://github.com/brillout/react-streaming/commit/59d1e3475c98f4bfa8f17f30a5bd202c1d6cfe48))



## [0.4.14](https://github.com/brillout/react-streaming/compare/v0.4.13...v0.4.14) (2025-12-11)


### Bug Fixes

* update getBetterError() impl ([b8565c1](https://github.com/brillout/react-streaming/commit/b8565c1257c63a665bda31b9be42112e458859d1))



## [0.4.13](https://github.com/brillout/react-streaming/compare/v0.4.12...v0.4.13) (2025-12-04)


### Bug Fixes

* further swallow errors in `<Suspense>` boundaries ([#52](https://github.com/brillout/react-streaming/issues/52)) ([842acd8](https://github.com/brillout/react-streaming/commit/842acd801407ead7aa4e8e600c32e11696cf4397))



## [0.4.12](https://github.com/brillout/react-streaming/compare/v0.4.11...v0.4.12) (2025-11-09)


### Bug Fixes

* add `"type": "module" ([637ced0](https://github.com/brillout/react-streaming/commit/637ced01fb08fbe66f4141e0708844101109c95f))



## [0.4.11](https://github.com/brillout/react-streaming/compare/v0.4.10...v0.4.11) (2025-10-21)


### Bug Fixes

* remove CJS build ([#51](https://github.com/brillout/react-streaming/issues/51)) ([4dae8e8](https://github.com/brillout/react-streaming/commit/4dae8e8b2f8abca12a4762eee05ac87186634f35))
* support @cloudflare/vite-plugin ([be9f6c2](https://github.com/brillout/react-streaming/commit/be9f6c219274d92d08c66442fd1feb60b0ee61e6))


### MINOR BREAKING CHANGES

> [!NOTE]
> We recommend ignoring `MINOR BREAKING CHANGES` unless this version breaks your app, see [Vike Versioning](https://vike.dev/versioning).

* If your app is CJS then update Node.js to v23 or above (or v22 with the `--experimental-require-module` flag) in order to [be able to `require(esm)`](https://nodejs.org/en/blog/announcements/v22-release-announce#support-requireing-synchronous-esm-graphs). If your app is ESM then you can keep using older Node.js versions.



## [0.4.10](https://github.com/brillout/react-streaming/compare/v0.4.9...v0.4.10) (2025-10-10)


### Bug Fixes

* further improve key generation ([b6a4f38](https://github.com/brillout/react-streaming/commit/b6a4f3840727b19ecdc79b17143a4bb6dde3b9e4))



## [0.4.9](https://github.com/brillout/react-streaming/compare/v0.4.8...v0.4.9) (2025-10-10)


### Bug Fixes

* improve compnent stack injection ([a6ef2f4](https://github.com/brillout/react-streaming/commit/a6ef2f40f09f10822aea4d43377c7528f47136ee))
* improve component stack injection ([818c24a](https://github.com/brillout/react-streaming/commit/818c24a34de0227a98a5cf0a8e7c6c682f5954de))
* try new key generation to support react@19.2.0 ([d29518f](https://github.com/brillout/react-streaming/commit/d29518fb2ea4c4193c31eb00ae18a76faf912718))



## [0.4.8](https://github.com/brillout/react-streaming/compare/v0.4.7...v0.4.8) (2025-10-07)


### Bug Fixes

* revert "minor promise chaining improvement" ([48b981f](https://github.com/brillout/react-streaming/commit/48b981f2aa32cded884590ee6ad48237cd3637db))



## [0.4.7](https://github.com/brillout/react-streaming/compare/v0.4.6...v0.4.7) (2025-10-06)


### Bug Fixes

* minor promise chaining improvement ([0a92721](https://github.com/brillout/react-streaming/commit/0a92721071d792bab0d63e66df63dce4233266d8))



## [0.4.6](https://github.com/brillout/react-streaming/compare/v0.4.5...v0.4.6) (2025-10-06)


### Features

* expose `streamEnd` to `useStream()` ([49aa208](https://github.com/brillout/react-streaming/commit/49aa2085b92e84e0553a230ce1a8639c09bf4c67))



## [0.4.5](https://github.com/brillout/react-streaming/compare/v0.4.4...v0.4.5) (2025-10-01)


### Bug Fixes

* inject component stack to stack traces ([02f31a2](https://github.com/brillout/react-streaming/commit/02f31a24f58f181fd94354530d5395302dd72bc3))



## [0.4.4](https://github.com/brillout/react-streaming/compare/v0.4.3...v0.4.4) (2025-09-16)


### Bug Fixes

* add component trace over prettifyThisError ([51b3838](https://github.com/brillout/react-streaming/commit/51b383899da43da07f7a15350454273d769fc58e))



## [0.4.3](https://github.com/brillout/react-streaming/compare/v0.4.2...v0.4.3) (2025-07-18)


### Bug Fixes

* add workerd to package.json#exports ([c80ca2f](https://github.com/brillout/react-streaming/commit/c80ca2fbc76c47cb55807c5ac79d084eb3df1468))



## [0.4.2](https://github.com/brillout/react-streaming/compare/v0.4.1...v0.4.2) (2025-03-11)


### Bug Fixes

* fix multiple versions warning (second fix) ([ca9d1e0](https://github.com/brillout/react-streaming/commit/ca9d1e0867268a5774abc351cc87473cd93f2b8c))



## [0.4.1](https://github.com/brillout/react-streaming/compare/v0.4.0...v0.4.1) (2025-03-11)


### Bug Fixes

* fix multiple versions warning ([2bbf595](https://github.com/brillout/react-streaming/commit/2bbf59526a583c77a2b62bc848b48cb2037fb360))



# [0.4.0](https://github.com/brillout/react-streaming/compare/v0.3.49...v0.4.0) (2025-03-11)


### Bug Fixes

* use `react-dom/server.edge` instead of `react-dom/server.browser` ([#48](https://github.com/brillout/react-streaming/issues/48)) ([44802d2](https://github.com/brillout/react-streaming/commit/44802d28507f3e2bb0f6a24daa54e4aca3e02514))


### BREAKING CHANGES

* update React to `19.0.0` or above.



## [0.3.49](https://github.com/brillout/react-streaming/compare/v0.3.48...v0.3.49) (2025-03-11)


### Bug Fixes

* make multiple version mismatch a warning ([b889ad8](https://github.com/brillout/react-streaming/commit/b889ad8d23cc13d0aed468a7e9fec2fa9cb17c4e))



## [0.3.48](https://github.com/brillout/react-streaming/compare/v0.3.47...v0.3.48) (2025-02-16)


### Bug Fixes

* typo ([2275efe](https://github.com/brillout/react-streaming/commit/2275efedb3457e3e161b667c2198e59540bcbdcd))


### Features

* useStreamOptional() ([b32cbe7](https://github.com/brillout/react-streaming/commit/b32cbe7debb91819ab389928553ae00ce6ebd160))



## [0.3.47](https://github.com/brillout/react-streaming/compare/v0.3.46...v0.3.47) (2025-01-22)


### Bug Fixes

* prevent Node.js exiting only if required ([ddd3c25](https://github.com/brillout/react-streaming/commit/ddd3c25ef6ba5d8b0a2e130205847b398851a1a8))



## [0.3.46](https://github.com/brillout/react-streaming/compare/v0.3.45...v0.3.46) (2024-12-26)


### Bug Fixes

* fix regression introduce in last version ([68a1f5c](https://github.com/brillout/react-streaming/commit/68a1f5ca4a7c38abde8dd23b7579f957939d7d4d))



## [0.3.45](https://github.com/brillout/react-streaming/compare/v0.3.44...v0.3.45) (2024-12-26)


### Bug Fixes

* further support multiple react-streaming instances ([2bef3bd](https://github.com/brillout/react-streaming/commit/2bef3bd67fdeaf83beffa6e299c092582ec54e78))



## [0.3.44](https://github.com/brillout/react-streaming/compare/v0.3.43...v0.3.44) (2024-12-03)


### Bug Fixes

* [revert] make default condition last again ([a2ab5f7](https://github.com/brillout/react-streaming/commit/a2ab5f7cead95c87cde1b6f2344abc92a34e2d02))
* always add worker condition and as first condition ([98e3731](https://github.com/brillout/react-streaming/commit/98e373131a13d1e70441601f5d6733984c2556aa))
* improve different versions error message ([528b11a](https://github.com/brillout/react-streaming/commit/528b11a1cab638600d6684f1d8e7e60f86e5ba8f))
* improve exports (fix [#46](https://github.com/brillout/react-streaming/issues/46)) ([af1be3b](https://github.com/brillout/react-streaming/commit/af1be3ba1f4732f555a3d710863831b1b15eaedb))
* make condition `types` last ([c6665d4](https://github.com/brillout/react-streaming/commit/c6665d4d289298a7dcf9754d46c207688ccdb513))



## [0.3.43](https://github.com/brillout/react-streaming/compare/v0.3.42...v0.3.43) (2024-08-02)


### Bug Fixes

* improve name of return type ([08e7452](https://github.com/brillout/react-streaming/commit/08e7452ace859ce9d0f4cba9f1420ba24445ee7c))



## [0.3.42](https://github.com/brillout/react-streaming/compare/v0.3.41...v0.3.42) (2024-07-08)


### Bug Fixes

* delay user writes until after first react writes ([1559c69](https://github.com/brillout/react-streaming/commit/1559c6917fb37cfe81ad82f43665d88826b17ed5))



## [0.3.41](https://github.com/brillout/react-streaming/compare/v0.3.40...v0.3.41) (2024-07-06)


### Bug Fixes

* refactor chunk orchestration ([#44](https://github.com/brillout/react-streaming/issues/44)) ([c052e72](https://github.com/brillout/react-streaming/commit/c052e72f33254fd6deb474cd784fa4cee07b6e92))



## [0.3.40](https://github.com/brillout/react-streaming/compare/v0.3.39...v0.3.40) (2024-07-04)


### Bug Fixes

* fix flushBuffer() ([45646a2](https://github.com/brillout/react-streaming/commit/45646a26b72b08931fe912a3f1c979bdfc17a5d8))



## [0.3.39](https://github.com/brillout/react-streaming/compare/v0.3.38...v0.3.39) (2024-07-04)


### Bug Fixes

* avoid double flushing ([6780640](https://github.com/brillout/react-streaming/commit/6780640bd60aa0ee6727318763427401dd8cba5e))



## [0.3.38](https://github.com/brillout/react-streaming/compare/v0.3.37...v0.3.38) (2024-07-04)


### Bug Fixes

* further make sure to respect injection rule 1 ([099dd8a](https://github.com/brillout/react-streaming/commit/099dd8a5d1814fe64cbf39be457ebeb9818302f4))
* remove superflous write delay ([167ee59](https://github.com/brillout/react-streaming/commit/167ee598f1109c90fc276a255addfd8651b2ecc7))



## [0.3.37](https://github.com/brillout/react-streaming/compare/v0.3.36...v0.3.37) (2024-07-03)


### Bug Fixes

* further avoid inject between two React synchronous writes ([c14483f](https://github.com/brillout/react-streaming/commit/c14483f8ab8b06290465cc13c1009796cf33ef80))



## [0.3.36](https://github.com/brillout/react-streaming/compare/v0.3.35...v0.3.36) (2024-07-03)


### Features

* stream.doNotClose() ([#40](https://github.com/brillout/react-streaming/issues/40)) ([#43](https://github.com/brillout/react-streaming/issues/43)) ([375b9d3](https://github.com/brillout/react-streaming/commit/375b9d3dcf3815d3e72d0f30b10e3f1153b6aa59))



## [0.3.35](https://github.com/brillout/react-streaming/compare/v0.3.34...v0.3.35) (2024-07-03)


### Features

* support chunk promises for injectToStream() (closes [#40](https://github.com/brillout/react-streaming/issues/40)) ([#42](https://github.com/brillout/react-streaming/issues/42)) ([300308e](https://github.com/brillout/react-streaming/commit/300308e94077e661771c43af91e931ae0ed74ec6))



## [0.3.34](https://github.com/brillout/react-streaming/compare/v0.3.33...v0.3.34) (2024-07-03)


### Bug Fixes

* also expose hasStreamEnded() to useStream() hook ([9add5f6](https://github.com/brillout/react-streaming/commit/9add5f6c4b6ba685910652554843a74a90fed125))
* assume chunk to be a string for now ([1853660](https://github.com/brillout/react-streaming/commit/1853660fea079916bf468a784483493c9d4fbd9e))
* fix injectToStream before stream start ([d7ba375](https://github.com/brillout/react-streaming/commit/d7ba37562b3e7c7b2b5e75e808f8c37dea0d0b94))
* fix wrong usage error upon inject after stream ended ([460581c](https://github.com/brillout/react-streaming/commit/460581c1a2af2e4493108c0b3daa213dafb5f62c))
* prevent debug flags to crash cloudflare workers ([7a28e94](https://github.com/brillout/react-streaming/commit/7a28e948e26a632a7250d9c14beec329ebf38dd0))
* re-apply workaround for injectToStream() at stream end race condition ([#40](https://github.com/brillout/react-streaming/issues/40)) ([f43bd9b](https://github.com/brillout/react-streaming/commit/f43bd9b79a4081b6b1085d9ff7727a4cf8099105))
* refactor writePermission logic ([485ed46](https://github.com/brillout/react-streaming/commit/485ed46c87f7a0fcbb1c6e3e2d1b43767b851beb))
* remove unused tolerateStreamEnded option ([2f5bf27](https://github.com/brillout/react-streaming/commit/2f5bf270832a8a45f04af6821d709f590cc9cb7f))



## [0.3.33](https://github.com/brillout/react-streaming/compare/v0.3.32...v0.3.33) (2024-06-28)


### Bug Fixes

* improve error message ([91eaf97](https://github.com/brillout/react-streaming/commit/91eaf9778aca8302f934985a05ee1488c9a231d8))
* remove hack ([19aec51](https://github.com/brillout/react-streaming/commit/19aec51072506eabe5e7cdd3ee57b5af96cab270))



## [0.3.32](https://github.com/brillout/react-streaming/compare/v0.3.31...v0.3.32) (2024-06-28)


### Bug Fixes

* rename expectStreamEnd => tolerateStreamEnded ([74e93df](https://github.com/brillout/react-streaming/commit/74e93df45fcd6417381e4b7370e7bc4a47dcadb6))


### Features

* hasStreamEnded() ([218917a](https://github.com/brillout/react-streaming/commit/218917ac5d0d232aba62a02392b1cfb58006a4f7))



## [0.3.31](https://github.com/brillout/react-streaming/compare/v0.3.30...v0.3.31) (2024-06-27)


### Bug Fixes

* fix result type ([f33ed72](https://github.com/brillout/react-streaming/commit/f33ed72a043f38df90093288ceea687e5ecc9657))
* improve error message ([71fee05](https://github.com/brillout/react-streaming/commit/71fee05592163c7648c09779551b0dd59629512a))



## [0.3.30](https://github.com/brillout/react-streaming/compare/v0.3.29...v0.3.30) (2024-06-27)


### Bug Fixes

* improve debug logs ([d6a973c](https://github.com/brillout/react-streaming/commit/d6a973c07ec99b0bd3253c160718ac1280465293))


### Features

* expectStreamEnd option ([7612e65](https://github.com/brillout/react-streaming/commit/7612e653a6c6d9921bee7049f17cff5894c2bfef))



## [0.3.29](https://github.com/brillout/react-streaming/compare/v0.3.28...v0.3.29) (2024-06-27)


### Bug Fixes

* update vike-react error message ([12b4001](https://github.com/brillout/react-streaming/commit/12b4001cd8db2651a521244089477192aeda4e09))



## [0.3.28](https://github.com/brillout/react-streaming/compare/v0.3.27...v0.3.28) (2024-04-19)


### Bug Fixes

* remove pnpm check ([#38](https://github.com/brillout/react-streaming/issues/38), fix [#37](https://github.com/brillout/react-streaming/issues/37)) ([489b599](https://github.com/brillout/react-streaming/commit/489b599c4437d7005650c2eb0f3f8166a5677fc8))



## [0.3.27](https://github.com/brillout/react-streaming/compare/v0.3.26...v0.3.27) (2024-04-18)


### Bug Fixes

* further improve error messages ([5234427](https://github.com/brillout/react-streaming/commit/52344279b6cf48672e8b2046713244f7f59b5104))



## [0.3.26](https://github.com/brillout/react-streaming/compare/v0.3.25...v0.3.26) (2024-04-17)


### Bug Fixes

* err msg typo ([ebfa737](https://github.com/brillout/react-streaming/commit/ebfa737faf2efa30e9a66c7b2743a33e87de071a))
* let user decide stack trace size ([aa1cd2b](https://github.com/brillout/react-streaming/commit/aa1cd2b736acf82e84846b37ab696db58d97dd65))



## [0.3.25](https://github.com/brillout/react-streaming/compare/v0.3.24...v0.3.25) (2024-04-16)


### Bug Fixes

* improve error messages for vike-react users ([70c168d](https://github.com/brillout/react-streaming/commit/70c168de1e97b9c4385a4c3002b5013f1e406341))



## [0.3.24](https://github.com/brillout/react-streaming/compare/v0.3.23...v0.3.24) (2024-03-08)


### Bug Fixes

* add timeout handling ([#35](https://github.com/brillout/react-streaming/issues/35)) ([6cdfaee](https://github.com/brillout/react-streaming/commit/6cdfaeee8080f14615c1d4ea6c5b48800a6a1fad))



## [0.3.23](https://github.com/brillout/react-streaming/compare/v0.3.22...v0.3.23) (2024-02-24)


### Bug Fixes

* improve error message ([63bd311](https://github.com/brillout/react-streaming/commit/63bd3118f57182a6e03358c9081ece22394494dd))


### Features

* streamOptions ([7464875](https://github.com/brillout/react-streaming/commit/7464875330644cad2214f27480f3ff16aa7c2ada))



## [0.3.22](https://github.com/brillout/react-streaming/compare/v0.3.21...v0.3.22) (2024-02-10)


### Bug Fixes

* deprecated outdated options ([9b15c37](https://github.com/brillout/react-streaming/commit/9b15c371a07b3c6d2089ef895d40ba341ef605ca))
* improve export strategy ([#32](https://github.com/brillout/react-streaming/issues/32)) ([fbcaf92](https://github.com/brillout/react-streaming/commit/fbcaf92aba5ecffca77df327309f2d97f37b8d3e))



## [0.3.21](https://github.com/brillout/react-streaming/compare/v0.3.20...v0.3.21) (2024-02-10)


### Bug Fixes

* assertion ([58cf5b7](https://github.com/brillout/react-streaming/commit/58cf5b7e87fccad3e5a5f3d058643707bc708466))
* remove last dynamic import (fix [#32](https://github.com/brillout/react-streaming/issues/32)) ([605566a](https://github.com/brillout/react-streaming/commit/605566a6a3409737b2704d84e73af4d80bf08cdc))



## [0.3.20](https://github.com/brillout/react-streaming/compare/v0.3.19...v0.3.20) (2024-02-01)


### Bug Fixes

* use package.json exports instead of dynamic import() ([f4da7fc](https://github.com/brillout/react-streaming/commit/f4da7fc6a002afcf4adae7bdd924bfb4d523de32))



## [0.3.19](https://github.com/brillout/react-streaming/compare/v0.3.18...v0.3.19) (2024-01-06)


### Bug Fixes

* ensure single version ([d4293c7](https://github.com/brillout/react-streaming/commit/d4293c7f295673f55da0d25f921775b17e165c5f))
* improve error message (fix [#31](https://github.com/brillout/react-streaming/issues/31)) ([27cd8fb](https://github.com/brillout/react-streaming/commit/27cd8fb5e30fe98ec2ab0b487ad7632288825555))



## [0.3.18](https://github.com/brillout/react-streaming/compare/v0.3.17...v0.3.18) (2023-12-11)


### Bug Fixes

* add types exports ([ecb6810](https://github.com/brillout/react-streaming/commit/ecb68105c08cad04b15bb6b652d0fbfaa275b20e))



## [0.3.17](https://github.com/brillout/react-streaming/compare/v0.3.16...v0.3.17) (2023-12-07)


### Bug Fixes

* ensure StreamContext is a singltone ([b2172d7](https://github.com/brillout/react-streaming/commit/b2172d7ded196d6494ba54b34270f05b999cd89c))



## [0.3.16](https://github.com/brillout/react-streaming/compare/v0.3.15...v0.3.16) (2023-11-15)


### Bug Fixes

* remove Discord links ([117df16](https://github.com/brillout/react-streaming/commit/117df16d33c773aa56782db980453bda80440ea9))



## [0.3.15](https://github.com/brillout/react-streaming/compare/v0.3.14...v0.3.15) (2023-10-16)


### Bug Fixes

* make react-streaming/server browser entry a poison pill ([854011b](https://github.com/brillout/react-streaming/commit/854011bacc80e1d5aefca3e62b22a1ca435b8b75))



## [0.3.14](https://github.com/brillout/react-streaming/compare/v0.3.13...v0.3.14) (2023-06-04)


### Bug Fixes

* avoid 'react-dom/server.node' to be bundled ([02449a7](https://github.com/brillout/react-streaming/commit/02449a76343ce3318622a5578b4a7a97e8039b68))
* improve error message ([4eed291](https://github.com/brillout/react-streaming/commit/4eed291caf45a781a5a095906aecec67dcbcdb75))



## [0.3.13](https://github.com/brillout/react-streaming/compare/v0.3.12...v0.3.13) (2023-06-03)


### Bug Fixes

* improve assertUsage message ([5e94949](https://github.com/brillout/react-streaming/commit/5e94949351857c3141fa4d69d40d03aa5e7055de))
* improve import renderToReadableStream() in Node.js ([22494a1](https://github.com/brillout/react-streaming/commit/22494a17177c6f3a35eb7bbd25d791bba18f74c0))



## [0.3.12](https://github.com/brillout/react-streaming/compare/v0.3.11...v0.3.12) (2023-06-02)


### Bug Fixes

* improve assertion that server files aren't loaded in browser (fix [#22](https://github.com/brillout/react-streaming/issues/22)) ([794dd95](https://github.com/brillout/react-streaming/commit/794dd95fa7332d30deba03e1bc66b1c7a40d8a38))



## [0.3.11](https://github.com/brillout/react-streaming/compare/v0.3.10...v0.3.11) (2023-05-19)


### Bug Fixes

* disable write after stream destoryed ([660d252](https://github.com/brillout/react-streaming/commit/660d2524400830ec0512a23d7ca360909075f7a7))
* writableForReact destory if writableFromUser not available ([68a4d65](https://github.com/brillout/react-streaming/commit/68a4d656df4d9202a28070848708fd8cdddeb74d))



## [0.3.10](https://github.com/brillout/react-streaming/compare/v0.3.9...v0.3.10) (2023-05-05)


### Bug Fixes

* re-export useStream() for the client-side as well ([c754a78](https://github.com/brillout/react-streaming/commit/c754a780c4b5e6d3e8724eda352ed377f3f1b28c))



## [0.3.9](https://github.com/brillout/react-streaming/compare/v0.3.8...v0.3.9) (2023-04-20)


### Bug Fixes

* ensure wrangler doesn't resolve browser entry ([a175d56](https://github.com/brillout/react-streaming/commit/a175d566eb233e0d90c1a891c913fb7fec70d4a6))



## [0.3.8](https://github.com/brillout/react-streaming/compare/v0.3.7...v0.3.8) (2023-04-20)


### Bug Fixes

* fix export for worker and deno ([8534637](https://github.com/brillout/react-streaming/commit/85346375cceb07d26de3a9cfcb424e2f52e4de6c))



## [0.3.7](https://github.com/brillout/react-streaming/compare/v0.3.6...v0.3.7) (2023-03-21)


### Bug Fixes

* fix exports ([#17](https://github.com/brillout/react-streaming/issues/17)) ([b2cce88](https://github.com/brillout/react-streaming/commit/b2cce88e6a35c928fc2595cf07a806caf67f07f3))



## [0.3.6](https://github.com/brillout/react-streaming/compare/v0.3.5...v0.3.6) (2023-03-21)


### Bug Fixes

* add `default` in exports field ([50f2edb](https://github.com/brillout/react-streaming/commit/50f2edb32283193d8829c073835c62db237dc3ca))
* simplify exports ([8fbde9c](https://github.com/brillout/react-streaming/commit/8fbde9c3f417535673e2931e50506feb46d1dfad))



## [0.3.5](https://github.com/brillout/react-streaming/compare/v0.3.4...v0.3.5) (2022-10-07)


### Bug Fixes

* align chunk TypeScript type ([0ef0c37](https://github.com/brillout/react-streaming/commit/0ef0c37219e06f0d38cf4b54454fd1d93642c0e7))
* improve DX upon wrong `useAsync()` usage ([0afba57](https://github.com/brillout/react-streaming/commit/0afba5768090783271ee725f94c801f78992450a))



## [0.3.4](https://github.com/brillout/react-streaming/compare/v0.3.3...v0.3.4) (2022-10-06)


### Features

* add flush option to `injectToStream()` ([e677039](https://github.com/brillout/react-streaming/commit/e677039b6831fa742b1915e791e4d22680684e6a))



## [0.3.3](https://github.com/brillout/react-streaming/compare/v0.3.2...v0.3.3) (2022-09-14)


### Bug Fixes

* also handle promise rejections ([228013e](https://github.com/brillout/react-streaming/commit/228013e41d3a4431c7d79ae88b296fba8bcfb152))



## [0.3.2](https://github.com/brillout/react-streaming/compare/v0.3.1...v0.3.2) (2022-09-07)


### Bug Fixes

* ensure suspense state is updated before promise resolves ([9d7c554](https://github.com/brillout/react-streaming/commit/9d7c55402a2d56b3c5f780f835b5f272ab805f7d))
* gracefully handle infinite loops ([52f997e](https://github.com/brillout/react-streaming/commit/52f997e532ac8504249d4c4bbc84e35dae490072))



## [0.3.1](https://github.com/brillout/react-streaming/compare/v0.3.0...v0.3.1) (2022-09-07)


### Bug Fixes

* `useAsync()`: tolerate functions that don't return a promise ([70b2e86](https://github.com/brillout/react-streaming/commit/70b2e869d634b9bd2bf417db746e2a7f13dd495a))
* add version to assertion messages ([7e020c1](https://github.com/brillout/react-streaming/commit/7e020c11e080d89c17008d6baf73e4d333f8dcb3))



# [0.3.0](https://github.com/brillout/react-streaming/compare/v0.2.22...v0.3.0) (2022-09-06)


### Bug Fixes

* improve error handling upon wrong installation ([8802e67](https://github.com/brillout/react-streaming/commit/8802e67df73f2f33618fe82e82e9554f6aa0f8fd))
* tolerate earlier injectStream call ([47b35b0](https://github.com/brillout/react-streaming/commit/47b35b0e759885c3216e1719f2c04c3cf4b60fab))
* workaround React swallowing errors ([ba4245f](https://github.com/brillout/react-streaming/commit/ba4245f4421714758046712f4256e094a31a76f4))


### Features

* improve hooks DX ([21a9814](https://github.com/brillout/react-streaming/commit/21a9814b97d93548884475f0a50222954024c3b9))


### BREAKING CHANGES

* hooks `useAsync()` and `useSsrData()` consolidated into
a single new hook `useAsync()` with a new interface. See `README.md`.
