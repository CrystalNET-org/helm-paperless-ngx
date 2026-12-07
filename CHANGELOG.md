# Changelog

## [0.2.24](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.24) - 2026-12-07

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- feat: external PostgreSQL support (e.g. Crunchy PGO) and mediaVolume without Bitnami common ([7cb1c1b](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/7cb1c1b85577b5d9de7f12d524baf417a37e3e26))

## [0.2.23](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.23) - 2026-07-08

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g, @psych0d0g, @Cronix

### Misc

- ci: add valkey helm repo to chart-testing/chart-releaser steps ([b2e1f42](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/b2e1f4202548f8c80b08d4b597e97d1359ba0758))
- chore: retrigger release-helper after clearing stale next-release/main branch ([c324886](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/c3248861573d8a1d7a1489edf7e478d30d0e8ebf))
- feat: add persistence.media option for non-mediaVolume setups ([97279f7](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/97279f7e678ada47d58a34b6b30f9a7382347277))
- chore(deps): update helm release postgresql to ~16.7.0 [[#64](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/64)]
- chore(deps): update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate docker tag to v38.142.7 [[#59](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/59)]
- chore(deps): update harbor.crystalnet.org/library/paperless-ftpd docker tag to v0.2.5 [[#62](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/62)]
- chore(deps): update harbor.crystalnet.org/dockerhub-proxy/alpine/helm docker tag to v3.21.2 [[#66](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/66)]
- chore(deps): update quay.io/helmpack/chart-releaser docker tag to v1.8.1 [[#75](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/75)]
- chore(deps): update harbor.crystalnet.org/dockerhub-proxy/woodpeckerci/plugin-git docker tag to v2.9.2 [[#74](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/74)]
- Update renovate.yaml ([b4f2615](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/b4f2615e82eccbbc8778a12566e08bc335570031))
- Update quay.io/helmpack/chart-releaser Docker tag to v1.7.0 [[#71](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/71)]
- Update quay.io/helmpack/chart-testing Docker tag to v3.12.0 [[#72](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/72)]
- ci: fix deprecated secrets syntax flagged by woodpecker's linter ([8cfe9c7](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/8cfe9c7d4e7c357b2fc3ae3ae7c7f284bd971151))
- Swap redis dependency for valkey (valkey-io's own chart, not Bitnami) ([a6db5de](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/a6db5dea719364c746996fdad95e136a64647202))
- env: use raw EnvVar list instead of a plain string map ([379d953](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/379d9532520c09979f116d3b6204b46f86d1034b))
- fix: PAPERLESS_CONSUMPTION_DIR is wrong when mediaVolume is disabled; add env passthrough ([43c95a2](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/43c95a20924fa0bbfa98b1caa7cd2dbde95e5a60))
- fix: switch webserver command from gunicorn to granian, add migrate initContainer ([032f01d](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/032f01d9ce70b980d6e41ab0c51ed7097f220e4b))
- Update README.md ([387a8ba](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/387a8ba10e3f1f8bf68f2493ea976096aaf13e49))
- Update README.md ([027d304](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/027d304dadfd58ae99121984ce269c8862e730bc))
- Update Helm release postgresql to ~16.1.0 [[#58](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/58)]
- Update paperlessngx/paperless-ngx Docker tag to v2.13.4 [[#56](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/56)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v38.142.6 [[#57](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/57)]

## [0.2.17](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.17) - 2024-02-05

### ❤️ Thanks to all contributors! ❤️

@psych0d0g, @Lukas Wingerberg

### Misc

- Update Helm release postgresql to v14 [[#34](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/34)]
- Update Helm release redis to ~18.12.0 [[#30](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/30)]
- Update Helm release postgresql to ~13.4.0 [[#27](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/27)]
- Update harbor.crystalnet.org/dockerhub-proxy/woodpeckerci/plugin-git Docker tag to v2.5.0 [[#33](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/33)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v37.173.0 [[#32](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/32)]
- Update harbor.crystalnet.org/dockerhub-proxy/alpine/helm Docker tag to v3.14.0 [[#31](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/31)]
- Update paperlessngx/paperless-ngx Docker tag to v2.4.3 [[#29](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/29)]
- Update Helm release mariadb to ~15.2.0 [[#26](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/26)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v37.140.10 [[#23](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/23)]
- Update Helm release redis to ~18.7.0 [[#25](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/25)]
- Update paperlessngx/paperless-ngx Docker tag to v2.4.0 [[#24](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/24)]
- Update .gitattributes ([488ae73](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/488ae73be8aeff3313fd211faf2fb3d05ab15fb3))
- Update .gitattributes ([78dc2fe](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/78dc2feb5d39cd08ab4bbf6fa51de59728f50fbf))
- Create .gitattributes ([0d42eaf](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/0d42eaf0488b648155a5ccfc38c237d9170c1ea2))
- Update paperlessngx/paperless-ngx Docker tag to v2.3.2 [[#21](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/21)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v37.126.3 [[#20](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/20)]

## [0.2.16](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.16) - 2024-01-07

### ❤️ Thanks to all contributors! ❤️

@psych0d0g

### Misc

- Update paperlessngx/paperless-ngx Docker tag to v2.3.1 [[#19](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/19)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v37.126.1 [[#18](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/18)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v37.122.0 [[#17](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/17)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v37.121.0 [[#15](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/15)]

## [0.2.15](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.15) - 2024-01-02

### ❤️ Thanks to all contributors! ❤️

@psych0d0g

### Misc

- Update paperlessngx/paperless-ngx Docker tag to v2.2.1 [[#13](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/13)]
- Update harbor.crystalnet.org/dockerhub-proxy/renovate/renovate Docker tag to v37.115.0 [[#12](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/12)]

## [0.2.14](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.14) - 2023-12-23

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- fix oci releases ([019bca1](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/019bca18d112a11b47a0219957208f91ff1a2194))

## [0.2.13](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.13) - 2023-12-23

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- escape params ([5f791f4](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/5f791f4665f758d3308e2ad353080469f43cc27b))

## [0.2.12](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.12) - 2023-12-22

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- fix harbor login ([96319e8](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/96319e8c7079c89dc085a6ae7dae65b292c92d4f))

## [0.2.11](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.11) - 2023-12-22

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- add harbor login ([75b578b](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/75b578b5e2f4f8c6054bf2a01a772668f5c78dd9))

## [0.2.10](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.10) - 2023-12-22

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- switch to new docker image for ftpd ([4e9f905](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/4e9f905b704656d60d66ac7acfbd2db337694703))
- switch to new docker image for ftpd ([ccf6a3a](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/ccf6a3a78d7a7885aaaab498d3bcacd0161a6eef))
- release to harbor only on tag ([e356798](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/e356798853685affef86ec37d1ee0de06ffd8312))
- fix repo path ([f0c5359](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/f0c5359ef8c5f8ce61332f74675318581ef05375))
- update repos for pipeline to point to cache ([e82583d](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/e82583dc3f23ee9f266b7178743a013ca75d7b72))
- update repos for pipeline to point to cache ([d75fac8](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/d75fac8e4e9c78246eb6af8e9ce8af23854d10ae))
- update readme template ([d4c8e22](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/d4c8e22e2eb46988e2dd7374294bdaba8a10faf9))
- update both readme's on release ([0b5d147](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/0b5d147bd7c73ca9bc28dadd48f7e0c3433e640d))
- push to harbor aswell ([e1544b5](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/e1544b587c01ac195c02fc89f35a2e95c1dd0ccc))

## [0.2.9](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.9) - 2023-12-22

### ❤️ Thanks to all contributors! ❤️

@johndoe, @Psych0D0g

### Misc

- put templated out readme into charts dir ([ac1ba49](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/ac1ba4930425ed1d876b83a03b40cc73e0d90c40))
- patch release helper to generate readme ([6d17060](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/6d17060fc88a0472cba225ddd29a3a3c39ec7991))
- switch release helper image ([c388b90](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/c388b9091ec690f09c04c6d0459ba10ca0b3d347))
- fix readme ([d92f458](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/d92f45897b696d58530287625081df276c7edda0))
- fix readme ([4ee8a68](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/4ee8a68fd58fe8dacb9bc416848045dac2c80536))
- fix readme ([0d485b4](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/0d485b42a26d28435b7e85300e4630209a3375fc))
- remove hook ([1496728](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/14967280629cf4aafc204767d6dbad8e4db90393))

## [0.2.8](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.8) - 2023-12-22

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- fix linting errors ([421f722](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/421f7227335ab11be230bc1064c1757044ed5109))
- fix pipelines ([a382c69](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/a382c6943012ac8a6d71093b0c4520dc3d280529))
- fix pipelines ([6357a58](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/6357a588d786afc197501dee620add01197f2e4c))

## [0.2.7](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.2.7) - 2023-12-22

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g

### Misc

- fix pipelines ([e08b0be](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/e08b0bec1dbd6dbe786afc390ad8c8d56ec67593))

## [0.0.1](https://github.com/CrystalNET-org/helm-paperless-ngx/releases/tag/0.0.1) - 2023-12-22

### ❤️ Thanks to all contributors! ❤️

@Psych0D0g, @psych0d0g

### Misc

- fix pipelines ([81f298f](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/81f298fea6e1481d11b75d706e11cbfb3f100821))
- fix pipelines ([395b31e](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/395b31e52e49bfa548e167535cee0876cb2e51b5))
- move to chart folder ([49d64cd](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/49d64cd5b0497ecdc4591c319fdcfdd46c53d11b))
- move to chart folder ([7efd334](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/7efd334aedf9dd21e764db2b404e7d8d154cec03))
- Update Helm release mariadb to v15 [[#2](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/2)]
- Update Helm release mariadb to v15 [[#2](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/2)]
- fix dependencies ([df6ab7e](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/df6ab7e576ee06166bf7c8a9ec58913ed678ae36))
- fix dependencies ([495f50c](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/495f50cd3011409367c768ad0e2c746e5c41bd0b))
- fix dependencies ([fb32f24](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/fb32f24f6b1ba915df90257168ffb3dce37d8a0a))
- fix dependencies ([7e6de7e](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/7e6de7eb1de86fcd7b616921559d0c3d1ee7c6df))
- Update Helm release redis to ~18.6.0 [[#1](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/1)]
- pack chart ([6d1c5ff](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/6d1c5ffdbbec2159a0e634a48193321c8d811aa6))
- Update Helm release redis to ~18.6.0 [[#1](https://github.com/CrystalNET-org/helm-paperless-ngx/pull/1)]
- pack chart ([a674585](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/a674585c3003ae5f8f31d3fe3782babc62c5c448))
- add release job ([9fe7a32](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/9fe7a32339d68cfa4ad63a7a7fc6ab57e4eb43d1))
- add release job ([b65f324](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/b65f32483c2903d48356f0ebed7df419ac97b62c))
- add release job ([ae475cc](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/ae475cc192cb1de6f1185abedb14130e226a251f))
- add testing ([a0750da](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/a0750dae81002f5ca234c86d5ce377748982fe3c))
- add release-helper config ([3157241](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/3157241216e4a54f9d0904cd04eca12a76397a5c))
- add release-helper ([00d491f](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/00d491fd2cbd6901df6da26b68b4671cafe45978))
- move to single chart repository ([1adc9d2](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/1adc9d2bbb56828f3fb7da91d3cd315a4bbf192b))
- move to single chart repository ([061f221](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/061f221c04134d9b71a8e8de16c40f6d389a2dbd))
- move to single chart repository ([6a5e20f](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/6a5e20f1159ef0eca8d2fc36e280a8f40d5a9757))
- move to single chart repository ([348c9cb](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/348c9cb1c00baf1c9df9ed2609862bbf4ba250b1))
- move to single chart repository ([eaf7623](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/eaf7623dc831085313554b83c453f51c1b303734))
- move to single chart repository ([e8bdf16](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/e8bdf164518addce569289627ebe97555dcbae3f))
- move to single chart repository ([a3e2e0b](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/a3e2e0b4dc5921d9d75cd1c059c7d7fbc0be2dc8))
- move to single chart repository ([ffc6cc0](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/ffc6cc0e80de4b7502fcda275c2df60a63cec9cd))
- move to single chart repository ([a86fed2](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/a86fed2c417084a96acccebb04d0705b991b3421))
- move to single chart repository ([84108fb](https://github.com/CrystalNET-org/helm-paperless-ngx/commit/84108fb53d492382e34889ed29cb1419178a956c))
