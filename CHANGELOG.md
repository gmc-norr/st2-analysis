# Changelog

## [1.4.1](https://github.com/gmc-norr/st2-analysis/compare/v1.4.0...v1.4.1) (2026-12-21)


### Bug Fixes

* No lane splitting ([#152](https://github.com/gmc-norr/st2-analysis/issues/152)) ([bf55800](https://github.com/gmc-norr/st2-analysis/commit/bf558005bc0b5432a0b0c72aa56163bb8e448970))

## [1.4.0](https://github.com/gmc-norr/st2-analysis/compare/v1.3.4...v1.4.0) (2026-12-01)


### Features

* add twist solid development testprofile to list of supported ([#128](https://github.com/gmc-norr/st2-analysis/issues/128)) ([53a0d2c](https://github.com/gmc-norr/st2-analysis/commit/53a0d2cdac97dba34996e65d4af970f31c532f92))


### Bug Fixes

* **cnv_reanalysis:** filter case view output on display id ([#142](https://github.com/gmc-norr/st2-analysis/issues/142)) ([feec910](https://github.com/gmc-norr/st2-analysis/commit/feec910a04d125a1251cecc8909ff0842c692309))

## [1.3.4](https://github.com/gmc-norr/st2-analysis/compare/v1.3.3...v1.3.4) (2026-11-26)


### Bug Fixes

* exclude snv vcf when cnv rerun ([#139](https://github.com/gmc-norr/st2-analysis/issues/139)) ([4d6514e](https://github.com/gmc-norr/st2-analysis/commit/4d6514ebc88e53a05157452dfc36f9120bdf4945))

## [1.3.3](https://github.com/gmc-norr/st2-analysis/compare/v1.3.2...v1.3.3) (2026-11-25)


### Bug Fixes

* **cnv_reanalysis:** add timeout argument to rsync step ([#137](https://github.com/gmc-norr/st2-analysis/issues/137)) ([c6f0456](https://github.com/gmc-norr/st2-analysis/commit/c6f0456791178ad34bfd3da04be3c45a822a4806))

## [1.3.2](https://github.com/gmc-norr/st2-analysis/compare/v1.3.1...v1.3.2) (2026-11-25)


### Bug Fixes

* **cnv_reanalysis:** skip input files for Cleve if there is no corresponding analysis id ([#135](https://github.com/gmc-norr/st2-analysis/issues/135)) ([8b3f923](https://github.com/gmc-norr/st2-analysis/commit/8b3f9235e836fdb3550c8468394162385595b504))

## [1.3.1](https://github.com/gmc-norr/st2-analysis/compare/v1.3.0...v1.3.1) (2026-11-20)


### Bug Fixes

* **cnv_reanalysis:** actually get last analysis id if more than 1 ([#130](https://github.com/gmc-norr/st2-analysis/issues/130)) ([6ddd88e](https://github.com/gmc-norr/st2-analysis/commit/6ddd88eff6c1852f9d08a49e250aa168241c7771))
* **cnv_reanalysis:** check for fastq files on scale if there is no BCLConvert analysis in Cleve ([#132](https://github.com/gmc-norr/st2-analysis/issues/132)) ([206886d](https://github.com/gmc-norr/st2-analysis/commit/206886da65eebd7e0a14981e3d36ba522c1a7e51))

## [1.3.0](https://github.com/gmc-norr/st2-analysis/compare/v1.2.2...v1.3.0) (2026-11-19)


### Features

* add cnv_reanalysis workflow ([#115](https://github.com/gmc-norr/st2-analysis/issues/115)) ([8b631d2](https://github.com/gmc-norr/st2-analysis/commit/8b631d2e06aae9cc11a0fc252a6081cd372f5dce))


### Bug Fixes

* revert None as string fix ([#126](https://github.com/gmc-norr/st2-analysis/issues/126)) ([f35e150](https://github.com/gmc-norr/st2-analysis/commit/f35e1503ca31c2aa2682046ded1465bfa8d6dfd0))

## [1.2.2](https://github.com/gmc-norr/st2-analysis/compare/v1.2.1...v1.2.2) (2026-10-30)


### Bug Fixes

* rerun None as string instead ([#124](https://github.com/gmc-norr/st2-analysis/issues/124)) ([5813589](https://github.com/gmc-norr/st2-analysis/commit/58135893381c88dac974eb0f1e3de9eae8fab537))

## [1.2.1](https://github.com/gmc-norr/st2-analysis/compare/v1.2.0...v1.2.1) (2026-10-30)


### Bug Fixes

* add work dir as input argument to get pipeline output files in secondary plumber analysis workflow ([#122](https://github.com/gmc-norr/st2-analysis/issues/122)) ([47f4d0d](https://github.com/gmc-norr/st2-analysis/commit/47f4d0db2bf3cc313b0eb6b2a8b46c4e349544e4))

## [1.2.0](https://github.com/gmc-norr/st2-analysis/compare/v1.1.1...v1.2.0) (2026-10-26)


### Features

* add sv vcfs to raredisease output files ([#111](https://github.com/gmc-norr/st2-analysis/issues/111)) ([b6e6e3e](https://github.com/gmc-norr/st2-analysis/commit/b6e6e3e3c164f9ecddbe71e7ead9852fbe8ed722))
* add WGSRareDisease_2 as supported testprofile for plumber_analysis ([#120](https://github.com/gmc-norr/st2-analysis/issues/120)) ([060f63d](https://github.com/gmc-norr/st2-analysis/commit/060f63df97f0bb78d264cd22e1087a27a8882adb))
* get_pipeline_output_files only returns existing files ([#113](https://github.com/gmc-norr/st2-analysis/issues/113)) ([4cc8fab](https://github.com/gmc-norr/st2-analysis/commit/4cc8fab0facdfd0cf32203f261bd32c4ba6bc5d5))
* make update_complete_plumber_analysis handle reruns ([#114](https://github.com/gmc-norr/st2-analysis/issues/114)) ([989cc58](https://github.com/gmc-norr/st2-analysis/commit/989cc5820ad1502043b27de0b8b4e1e1e7d71d1d))


### Bug Fixes

* correct level for bed-files ([#118](https://github.com/gmc-norr/st2-analysis/issues/118)) ([e310d73](https://github.com/gmc-norr/st2-analysis/commit/e310d734441b6b3374ae41878732669cdf7152fc))

## [1.1.1](https://github.com/gmc-norr/st2-analysis/compare/v1.1.0...v1.1.1) (2026-10-10)


### Bug Fixes

* relative path for all output-files ([#109](https://github.com/gmc-norr/st2-analysis/issues/109)) ([69cf0e8](https://github.com/gmc-norr/st2-analysis/commit/69cf0e871cc18cf291aca5e525ca1a13c447d1c7))

## [1.1.0](https://github.com/gmc-norr/st2-analysis/compare/v1.0.0...v1.1.0) (2026-10-02)


### Features

* copy hotspots file to K ([#107](https://github.com/gmc-norr/st2-analysis/issues/107)) ([cc53ece](https://github.com/gmc-norr/st2-analysis/commit/cc53eceef165aff5f942f60871fe4a8251bc56c2))

## [1.0.0](https://github.com/gmc-norr/st2-analysis/compare/v0.5.2...v1.0.0) (2026-09-09)


### Miscellaneous Chores

* release 1.0.0 ([#104](https://github.com/gmc-norr/st2-analysis/issues/104)) ([0183f79](https://github.com/gmc-norr/st2-analysis/commit/0183f7923085a9a3721be52847d9fb7c37d95ad5))
* release 1.0.0 ([#105](https://github.com/gmc-norr/st2-analysis/issues/105)) ([0c5d940](https://github.com/gmc-norr/st2-analysis/commit/0c5d940c3c5e90633f939abaee5d857c0c655912))

## [0.5.2](https://github.com/gmc-norr/st2-analysis/compare/v0.5.1...v0.5.2) (2026-08-26)


### Bug Fixes

* **secondary_plumber_analysis:** wrong variable name in msg ([#101](https://github.com/gmc-norr/st2-analysis/issues/101)) ([151245f](https://github.com/gmc-norr/st2-analysis/commit/151245fade309b6d659c78a7bb97dfd702447adf))

## [0.5.1](https://github.com/gmc-norr/st2-analysis/compare/v0.5.0...v0.5.1) (2026-08-26)


### Bug Fixes

* **plumber_analysis:** give timeout argument to gms solid pause action ([#99](https://github.com/gmc-norr/st2-analysis/issues/99)) ([1497eb8](https://github.com/gmc-norr/st2-analysis/commit/1497eb84c23018c0632b90fc23c9c89367af469e))

## [0.5.0](https://github.com/gmc-norr/st2-analysis/compare/v0.4.2...v0.5.0) (2026-08-21)


### Features

* add `prepare_twist_solid` workflow and support for it in `plumber_analysis` ([#66](https://github.com/gmc-norr/st2-analysis/issues/66)) ([89fe991](https://github.com/gmc-norr/st2-analysis/commit/89fe99157424b814b6518438f3f9562233a43d2f))
* add `second plumber analysis` workflow ([#84](https://github.com/gmc-norr/st2-analysis/issues/84)) ([545a1fa](https://github.com/gmc-norr/st2-analysis/commit/545a1faee635eb2a052a280c23b131d5e21bf7c4))
* add suport for genomic-medicine-sweden/Twist_Solid in get pipeline input files ([#67](https://github.com/gmc-norr/st2-analysis/issues/67)) ([a4abaf6](https://github.com/gmc-norr/st2-analysis/commit/a4abaf6f3622ac448b0d80846f5d8f3189bbc96b))
* complete twist solid plumber webhook triggers second plumber analysis workflow, not update complete analysis ([#68](https://github.com/gmc-norr/st2-analysis/issues/68)) ([68f17fc](https://github.com/gmc-norr/st2-analysis/commit/68f17fc26ec0a8418143f8def03c6bbb9f0ab9c8))
* **get_pipeline_output_files:** implement twist solid and scout-annotation ([#69](https://github.com/gmc-norr/st2-analysis/issues/69)) ([d5f9bf1](https://github.com/gmc-norr/st2-analysis/commit/d5f9bf15d94ae6387ab6add08202a250137f241f))
* handle half-complete GMS solid runs by skipping output files if state is not "suceeded" in .plumber-analysis.json ([#95](https://github.com/gmc-norr/st2-analysis/issues/95)) ([dbbc22d](https://github.com/gmc-norr/st2-analysis/commit/dbbc22df20f5c5414a626cc685833178a16f39f9))
* **update_complete_plumber_analysis:** call `copy bam` workflow for twist solid analyses ([#89](https://github.com/gmc-norr/st2-analysis/issues/89)) ([4939851](https://github.com/gmc-norr/st2-analysis/commit/493985169fa9542d00cd165939ab77d54c556c40))
* **update_complete_plumber_analysis:** Handle a secondary plumber analysis  ([#85](https://github.com/gmc-norr/st2-analysis/issues/85)) ([b4fc899](https://github.com/gmc-norr/st2-analysis/commit/b4fc8994fede145610ce0ca57d124b4eefb6919c))
* Write qc row for gms_samples ([#96](https://github.com/gmc-norr/st2-analysis/issues/96)) ([730a4e2](https://github.com/gmc-norr/st2-analysis/commit/730a4e282d5abc771e6a81510a01f582d1f2d674))


### Bug Fixes

* **get_plumber_aruments:** handle several downstream analyses ([#80](https://github.com/gmc-norr/st2-analysis/issues/80)) ([126ad71](https://github.com/gmc-norr/st2-analysis/commit/126ad71820d1190a0f7f4f7a77942a3fbb8874b5))
* only trigger `start_plumber_workflow` for the first bclconvert run ([#92](https://github.com/gmc-norr/st2-analysis/issues/92)) ([1f32f76](https://github.com/gmc-norr/st2-analysis/commit/1f32f76ec5ef85bd2c040fe5743b601e742f1f7e))
* Set biomarker files as sample level from twist_solid ([#93](https://github.com/gmc-norr/st2-analysis/issues/93)) ([540df8c](https://github.com/gmc-norr/st2-analysis/commit/540df8c021578be8037d6f6435388ab71bb0db05))
* **update_complete_plumber_analysis:** make msg variable only stderr ([#88](https://github.com/gmc-norr/st2-analysis/issues/88)) ([7e4f0f0](https://github.com/gmc-norr/st2-analysis/commit/7e4f0f0dbd23f1200cd1babb1e6b5b720fa25a6a))

## [0.4.2](https://github.com/gmc-norr/st2-analysis/compare/v0.4.1...v0.4.2) (2026-06-01)


### Bug Fixes

* **update_complete_plumber_analysis:** update path to analysis in a seperate step from adding the output files ([#82](https://github.com/gmc-norr/st2-analysis/issues/82)) ([9c917fd](https://github.com/gmc-norr/st2-analysis/commit/9c917fd1ef06cc8163784129db84ee6d9654e6dc))

## [0.4.1](https://github.com/gmc-norr/st2-analysis/compare/v0.4.0...v0.4.1) (2026-05-29)


### Bug Fixes

* **get_plumber_arguments:** only compare major version of application profiles ([#78](https://github.com/gmc-norr/st2-analysis/issues/78)) ([0121c71](https://github.com/gmc-norr/st2-analysis/commit/0121c7181abbb9157f11c7060001aa326de62887))
* **plumber_analysis:** limit concurrency to 1 and increase pause to 30s ([#77](https://github.com/gmc-norr/st2-analysis/issues/77)) ([e280318](https://github.com/gmc-norr/st2-analysis/commit/e2803183805316dbe44adaa59fca8aa91e275cec))
* **plumber_analysis:** only email about failing to get sample info from iGene if the sample id starts with "Seq" ([#75](https://github.com/gmc-norr/st2-analysis/issues/75)) ([b732908](https://github.com/gmc-norr/st2-analysis/commit/b7329086f51a37f9f126d22ca8e69d3640db7d9c))
* **plumber_analysis:** redirect plumber's stderr  ([#76](https://github.com/gmc-norr/st2-analysis/issues/76)) ([471896c](https://github.com/gmc-norr/st2-analysis/commit/471896c9dc654b834eed82c439141f3009a7dd5d))
* rd workflow checks flowcell instead of number of reads per sample ([#73](https://github.com/gmc-norr/st2-analysis/issues/73)) ([cd02a7d](https://github.com/gmc-norr/st2-analysis/commit/cd02a7d8f09ae705d81b047a0217f5e2f7ff0b4c))
* **update_complete_plumber_analysis:** increase rsync timeout and change flags to `-a --remove-source-files` ([#79](https://github.com/gmc-norr/st2-analysis/issues/79)) ([cb30a76](https://github.com/gmc-norr/st2-analysis/commit/cb30a7654831b346a054bd3007947e0cdc3d986f))

## [0.4.0](https://github.com/gmc-norr/st2-analysis/compare/v0.3.2...v0.4.0) (2026-05-20)


### Features

* add `get pipeline input files` (for Cleve) action ([#51](https://github.com/gmc-norr/st2-analysis/issues/51)) ([ac5247c](https://github.com/gmc-norr/st2-analysis/commit/ac5247ce40c77280622f66fc39247b40a53a2328))
* add `get plumber arguments` action ([#48](https://github.com/gmc-norr/st2-analysis/issues/48)) ([c484e8a](https://github.com/gmc-norr/st2-analysis/commit/c484e8ac6aa0e422cd96e2e888e5150b6d0bbf55))
* add `make case id` action ([#47](https://github.com/gmc-norr/st2-analysis/issues/47)) ([fe6758b](https://github.com/gmc-norr/st2-analysis/commit/fe6758b2e22842f5f2a8e4e1ca2d263e7b861728))
* add `make raredisease samplesheet` action ([#49](https://github.com/gmc-norr/st2-analysis/issues/49)) ([996ea12](https://github.com/gmc-norr/st2-analysis/commit/996ea12efca0226a85a2af72a5f78bdd4f7609fc))
* add `update complete plumber analysis` workflow and rule ([#46](https://github.com/gmc-norr/st2-analysis/issues/46)) ([b28293b](https://github.com/gmc-norr/st2-analysis/commit/b28293bfe2d94deb8214b5047a33a8a17cc679dd))
* add `update incomplete plumber analysis` rule ([#44](https://github.com/gmc-norr/st2-analysis/issues/44)) ([9753a4c](https://github.com/gmc-norr/st2-analysis/commit/9753a4c1e220fb6d3cb54e31e5f2b5104b9eaae1))
* add rule to send a notification email when a plumber run ends ([#42](https://github.com/gmc-norr/st2-analysis/issues/42)) ([3d9d5d2](https://github.com/gmc-norr/st2-analysis/commit/3d9d5d227f02533aae3cb686cea867c65249b614))
* add start plumber workflows ([#39](https://github.com/gmc-norr/st2-analysis/issues/39)) ([6d488ed](https://github.com/gmc-norr/st2-analysis/commit/6d488ed1de34e4e0412631a735303e73ee5fc011))
* start scout workflow at the end of `update finished plumber analysis` workflow ([#57](https://github.com/gmc-norr/st2-analysis/issues/57)) ([9e0b856](https://github.com/gmc-norr/st2-analysis/commit/9e0b8567f459d4a19c3aba1a722d8ff875acc1a3))


### Bug Fixes

* `get plumber arguments` no longer checks if application is supported ([#72](https://github.com/gmc-norr/st2-analysis/issues/72)) ([a2b1630](https://github.com/gmc-norr/st2-analysis/commit/a2b1630dc89fcfdbb5dfb43c6d57c37f3ae185ea))
* change `make rd samplesheet` checks ([#59](https://github.com/gmc-norr/st2-analysis/issues/59)) ([9261da4](https://github.com/gmc-norr/st2-analysis/commit/9261da44c445725a811bbbfebff35a542ea25739))
* escape error message on plumber email rule ([#56](https://github.com/gmc-norr/st2-analysis/issues/56)) ([73132d2](https://github.com/gmc-norr/st2-analysis/commit/73132d2d3cdfa38946a52af2bb0bb207239361de))
* escape the message from plumber ([#53](https://github.com/gmc-norr/st2-analysis/issues/53)) ([33ec788](https://github.com/gmc-norr/st2-analysis/commit/33ec788d8a7c84fb92e61b7251f3e88c06a33e53))
* Formating of pipeline output files, with correct level ([#54](https://github.com/gmc-norr/st2-analysis/issues/54)) ([60d8da1](https://github.com/gmc-norr/st2-analysis/commit/60d8da1ae7f78bee3d266d6d801efbacab92d45f))
* match original pipeline names ([#55](https://github.com/gmc-norr/st2-analysis/issues/55)) ([56318ba](https://github.com/gmc-norr/st2-analysis/commit/56318baf8b837a0058dabef7fc78053c1aa28bae))
* rsync removes source files in the `update complete plumber analysis` workflow ([#70](https://github.com/gmc-norr/st2-analysis/issues/70)) ([04856e7](https://github.com/gmc-norr/st2-analysis/commit/04856e7ea7813a52356deb2c0ed2f360b551bfd5))
* scout output_path parameter uses variable ([#71](https://github.com/gmc-norr/st2-analysis/issues/71)) ([51567df](https://github.com/gmc-norr/st2-analysis/commit/51567df8006ed1328000fed6eb1224fba46b608b))
* take notification email from datastore instead of config parameter ([#50](https://github.com/gmc-norr/st2-analysis/issues/50)) ([9609a54](https://github.com/gmc-norr/st2-analysis/commit/9609a54256d0e13c490e4616b5c3b814c568e292))
* tumor evolution tests use correct email setup ([#58](https://github.com/gmc-norr/st2-analysis/issues/58)) ([8425dc0](https://github.com/gmc-norr/st2-analysis/commit/8425dc0a779b0004001ba12d8c8929dc2463e75a))

## [0.3.2](https://github.com/gmc-norr/st2-analysis/compare/v0.3.1...v0.3.2) (2025-03-14)


### Bug Fixes

* properly reset polling intervall on error recovery ([#32](https://github.com/gmc-norr/st2-analysis/issues/32)) ([8552132](https://github.com/gmc-norr/st2-analysis/commit/8552132899e31fd00fe39c0a59b58be18116f610))

## [0.3.1](https://github.com/gmc-norr/st2-analysis/compare/v0.3.0...v0.3.1) (2024-11-11)


### Bug Fixes

* catch encoding errors when reading watch file ([#27](https://github.com/gmc-norr/st2-analysis/issues/27)) ([24c03a4](https://github.com/gmc-norr/st2-analysis/commit/24c03a4d16aae541534edac05bc828296985d80b))
* correct trigger name for notification emails ([#30](https://github.com/gmc-norr/st2-analysis/issues/30)) ([ac916c2](https://github.com/gmc-norr/st2-analysis/commit/ac916c2fd0fbbdc3c9cd16088b173fffdf4a1a19))

## [0.3.0](https://github.com/gmc-norr/st2-analysis/compare/v0.2.4...v0.3.0) (2024-10-30)


### Features

* more general handling of windows mounts ([#24](https://github.com/gmc-norr/st2-analysis/issues/24)) ([5c8f284](https://github.com/gmc-norr/st2-analysis/commit/5c8f28454582d62a3e5ca0c7792fc2aea6183830))

## [0.2.4](https://github.com/gmc-norr/st2-analysis/compare/v0.2.3...v0.2.4) (2024-10-23)


### Bug Fixes

* add support for quoted paths ([0b9a978](https://github.com/gmc-norr/st2-analysis/commit/0b9a9782025e0b11f828fc95a01c8198848e1077))
* bug in excel file paths ([0690231](https://github.com/gmc-norr/st2-analysis/commit/06902316f34503d664f14a6d7886fc529bbb0b4b))

## [0.2.3](https://github.com/gmc-norr/st2-analysis/compare/v0.2.2...v0.2.3) (2024-10-21)


### Bug Fixes

* more general support for windows paths ([#19](https://github.com/gmc-norr/st2-analysis/issues/19)) ([413eefb](https://github.com/gmc-norr/st2-analysis/commit/413eefb97babd68fcce9b2f4292eb14686ad151b))

## [0.2.2](https://github.com/gmc-norr/st2-analysis/compare/v0.2.1...v0.2.2) (2024-04-15)


### Bug Fixes

* sensor crash when mount is missing ([#15](https://github.com/gmc-norr/st2-analysis/issues/15)) ([671c344](https://github.com/gmc-norr/st2-analysis/commit/671c344ad7d955e2dcd404ffa06f127ebfd1f0fa))

## [0.2.1](https://github.com/gmc-norr/st2-gmc-norr/compare/v0.2.0...v0.2.1) (2024-01-08)


### Bug Fixes

* fail if the report cannot be generated ([#7](https://github.com/gmc-norr/st2-gmc-norr/issues/7)) ([b2146aa](https://github.com/gmc-norr/st2-gmc-norr/commit/b2146aae65dac49f4e78039b02ce34d425540976))

## [0.2.0](https://github.com/gmc-norr/st2-gmc-norr/compare/v0.1.2...v0.2.0) (2024-01-05)


### Features

* ability to submit more than one report request at a time ([72a91d8](https://github.com/gmc-norr/st2-gmc-norr/commit/72a91d81c3e34faa98d89158edaceb561ca27970))
* add tumor evolution sensor ([#5](https://github.com/gmc-norr/st2-gmc-norr/issues/5)) ([72a91d8](https://github.com/gmc-norr/st2-gmc-norr/commit/72a91d81c3e34faa98d89158edaceb561ca27970))

## [0.1.2](https://github.com/gmc-norr/st2-gmc-norr/compare/v0.1.1...v0.1.2) (2023-09-19)


### Bug Fixes

* add tumor-evolution version to config schema ([efde1c9](https://github.com/gmc-norr/st2-gmc-norr/commit/efde1c962524508109dd6e0576f385384784aad7))

## [0.1.1](https://github.com/gmc-norr/st2-gmc-norr/compare/v0.1.0...v0.1.1) (2023-07-18)


### Bug Fixes

* pull tags when updating tumor-evolution repo ([d80c2e2](https://github.com/gmc-norr/st2-gmc-norr/commit/d80c2e20f52d92200ca7e57ea9ce6cffa6fc9cb6))

## 0.1.0 (2023-07-18)


### Bug Fixes

* get tumor evolution version from config ([39a339d](https://github.com/gmc-norr/st2-gmc-norr/commit/39a339dc197cf439613c04ff6beff62c40e838ab))


### Continuous Integration

* fix release-please action ([de1be40](https://github.com/gmc-norr/st2-gmc-norr/commit/de1be40cf3fdc04c7e0dc3d44af1358589953884))
