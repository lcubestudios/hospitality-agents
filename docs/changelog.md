## [1.1.3](https://github.com/lcubestudios/hospitality-agents/compare/v1.1.2...v1.1.3) (2026-08-26)


### Bug Fixes

* cache-bust regenerated image URLs ([c3debc6](https://github.com/lcubestudios/hospitality-agents/commit/c3debc6dde9891aab15c8e982c8f995607b4740e))

## [1.1.2](https://github.com/lcubestudios/hospitality-agents/compare/v1.1.1...v1.1.2) (2026-08-26)


### Bug Fixes

* preserve shot order on regenerate ([8946d74](https://github.com/lcubestudios/hospitality-agents/commit/8946d74aa9d8b29ec1dee0b5df9b9c18c4749319))

## [1.1.1](https://github.com/lcubestudios/hospitality-agents/compare/v1.1.0...v1.1.1) (2026-08-19)


### Bug Fixes

* instagram aspect ratio, gallery save, retry button ([d1d21fb](https://github.com/lcubestudios/hospitality-agents/commit/d1d21fbf15ae10fe2683303755b9e929b787a35c))

# [1.1.0](https://github.com/lcubestudios/hospitality-agents/compare/v1.0.0...v1.1.0) (2026-08-19)


### Features

* upgrade strategy to Opus 5, merge caption+hashtags ([da1f255](https://github.com/lcubestudios/hospitality-agents/commit/da1f255129aa786f1a204d06d75f97939854420e))

# 1.0.0 (2026-08-19)


### Bug Fixes

* add error logging for caption generation ([620567f](https://github.com/lcubestudios/hospitality-agents/commit/620567fac2e32ea6cf56d46e33523158d8466220))
* add extensive logging to caption generation ([de148e2](https://github.com/lcubestudios/hospitality-agents/commit/de148e2d3d78747c23ddd7551a8f719e65f196cb))
* add loading animation for all generation stages ([81ad53e](https://github.com/lcubestudios/hospitality-agents/commit/81ad53e422108434027951aeba86697aa44ca9bb))
* **auth:** read userId from session for multi-user support ([38e801f](https://github.com/lcubestudios/hospitality-agents/commit/38e801fe3d847f843acba81eb769e8c01f57deaf))
* brand save persistence + archive counter ([55f67dd](https://github.com/lcubestudios/hospitality-agents/commit/55f67ddc95131df622eb08f4a105bd4c9fb1b0ac))
* brand voice parsing, nav UI, login remember me ([f236d8f](https://github.com/lcubestudios/hospitality-agents/commit/f236d8fa8b7977e44cedd90c4624ca6049726b5a))
* **campaigns:** guard empty Gemini content + log safety ([1f712de](https://github.com/lcubestudios/hospitality-agents/commit/1f712de6e333d5b5137662beb904ee4c875e3776))
* **campaigns:** swap to Claude Vision + fix Gemini safety settings ([3f9dbf7](https://github.com/lcubestudios/hospitality-agents/commit/3f9dbf779f0d4a47c0216dfe176eba211cf59eab))
* **caption:** force JSON via assistant prefill ([2cf2fe2](https://github.com/lcubestudios/hospitality-agents/commit/2cf2fe2454742e30152a53d9053b5dc68a3eb769))
* change hashtags to up to 10 instead of exactly 10 ([1be442f](https://github.com/lcubestudios/hospitality-agents/commit/1be442f7ea1dad1bb4b47a08204edbc981a56e7c))
* clean up duplicate messages and hide init trigger ([3c84ef4](https://github.com/lcubestudios/hospitality-agents/commit/3c84ef49a7bbccecff878d8d170ef9cba77b6b6f))
* clean up UI issues and generation response format ([2761479](https://github.com/lcubestudios/hospitality-agents/commit/2761479830c1166272a717c39ace6e431a96c2cf))
* close tester-blocking bugs ([ea2ddc6](https://github.com/lcubestudios/hospitality-agents/commit/ea2ddc6c476490d25b9b4a75de12490362f9950e))
* combine caption and hashtags in single copy block ([73eb62d](https://github.com/lcubestudios/hospitality-agents/commit/73eb62dce130a0e5dd8f2f2b554f9866a53890ba))
* complete the product-pivot merge ([8690611](https://github.com/lcubestudios/hospitality-agents/commit/8690611ac5911eb68528bdf2163cf3a7011b60d9))
* correct type import in ChatSidebar ([0adf0f3](https://github.com/lcubestudios/hospitality-agents/commit/0adf0f3e1035bc2c958db66ec0865d3016216a63))
* delete user and brands on account deletion ([c42a875](https://github.com/lcubestudios/hospitality-agents/commit/c42a875b404ca49043cacfa3d3cde0d5e8362793))
* **deps:** upgrade next and patch transitive vulns ([00bfb8e](https://github.com/lcubestudios/hospitality-agents/commit/00bfb8ea05f36761ed7b63ff626d9f183b58c6df))
* direct download without opening new tab ([f1b47b4](https://github.com/lcubestudios/hospitality-agents/commit/f1b47b4bb2b9178bf24f8d8fc04d23bd51ea5132))
* emphasize post topic more in caption generation ([7499b69](https://github.com/lcubestudios/hospitality-agents/commit/7499b693d4e90b79b89b48b67fc81f4b20f2fdfd))
* food must be whole and quantity faithful to input ([1e3bdd5](https://github.com/lcubestudios/hospitality-agents/commit/1e3bdd55207972becb6a98b3cb3d765c9c7689f1))
* ground creative direction in brand identity ([da40af5](https://github.com/lcubestudios/hospitality-agents/commit/da40af55b3dff12bf087174fccf99c5ffa1e0422))
* hashtag food type + creative direction strategy ([704fe39](https://github.com/lcubestudios/hospitality-agents/commit/704fe3950c04509255db4af87b6d4e957d37f611))
* improve caption and hashtag prompts ([5e55130](https://github.com/lcubestudios/hospitality-agents/commit/5e55130ebac8d9594cfc5596e5d52a5ad5a704ad))
* improve captions + fix download navigation issue ([a8fab82](https://github.com/lcubestudios/hospitality-agents/commit/a8fab8263c24ba51f823a361aa6892a2c3bb83e7))
* increase hashtags to 10 and improve generation ([75bce43](https://github.com/lcubestudios/hospitality-agents/commit/75bce43e51e4fe27ae06ae733faff28fde317c41))
* lazily construct Supabase admin client ([ea1fae1](https://github.com/lcubestudios/hospitality-agents/commit/ea1fae14f94989fb88965061dff7db9473632386))
* open chat with warm greeting, no duplicates ([ffd0456](https://github.com/lcubestudios/hospitality-agents/commit/ffd0456088c28a11086324cef73ac569f945b91b))
* parse nested JSON in generation results correctly ([d32bf82](https://github.com/lcubestudios/hospitality-agents/commit/d32bf82188c4ae635039f1346546d1ec6d7e2e37))
* pipeline safety improvements ([7d5655e](https://github.com/lcubestudios/hospitality-agents/commit/7d5655e397dd28da93116d95553ee45f31113e9f))
* **prompts:** lock dish geometry across photo templates ([03eea72](https://github.com/lcubestudios/hospitality-agents/commit/03eea72f14e4769177faec5692d32b8cb5ae2e16))
* remove failing image input from caption generation ([cf5a8a1](https://github.com/lcubestudios/hospitality-agents/commit/cf5a8a1060506660a77e4d889fb39cbecbb4c3b2))
* resolve TS build errors blocking deploy ([d45dd6b](https://github.com/lcubestudios/hospitality-agents/commit/d45dd6b5e50a78136c3927aab0334b7345c48b09))
* restore montserrat/roboto font loading in layout ([cc5beee](https://github.com/lcubestudios/hospitality-agents/commit/cc5beeeb71019bfd12ec981cdae5fe7366a75874))
* return proper response format from generate ([7302fd9](https://github.com/lcubestudios/hospitality-agents/commit/7302fd9fde5294672be60df4992a2fbd9d0f0caa))
* revert to known working caption generation ([a18e585](https://github.com/lcubestudios/hospitality-agents/commit/a18e5855d6e9a4ce0450576718471d54340c71c3))
* revert to simple caption/hashtag prompts ([a9388b1](https://github.com/lcubestudios/hospitality-agents/commit/a9388b1880d0328584669a3231f286cc77bfc72b))
* sanitize array prompts and tier validation ([6224489](https://github.com/lcubestudios/hospitality-agents/commit/622448964e62c3a116ab1633ca4b9a2c00661355))
* show archive limit on tab label ([a94295f](https://github.com/lcubestudios/hospitality-agents/commit/a94295f9ded96a69d0016c21d2602b8c23f897a1))
* show photo upload widget at chat start ([ff063d4](https://github.com/lcubestudios/hospitality-agents/commit/ff063d4ce18c65edfef7361d386cc1517fd9afb4))
* show typing indicator before first message ([3174f88](https://github.com/lcubestudios/hospitality-agents/commit/3174f88441541fefc894963fa7cb9a55c24689c3))
* show uploaded photos in chat messages ([347506e](https://github.com/lcubestudios/hospitality-agents/commit/347506ec5bcc7090dc8961a53085f8ab5d7cbc7e))
* simplify caption generation, remove AI language ([9175dab](https://github.com/lcubestudios/hospitality-agents/commit/9175dab86819178b32c31ff8698d134e1fdb1c30))
* simplify captions, optimize hashtags for reach ([ba5dd32](https://github.com/lcubestudios/hospitality-agents/commit/ba5dd32b7378cf71f084a07598a24b6d82a88246))
* skip type-check during build to unblock deploy ([3665f32](https://github.com/lcubestudios/hospitality-agents/commit/3665f3271ac31d25bb1dafddbcc7fda7400e535c))
* **ui:** labels, tooltip clipping, delete confirm ([dabe7ab](https://github.com/lcubestudios/hospitality-agents/commit/dabe7abb47e4d0b0e0dba90e1aa862184628627e))
* **ui:** move archives to standalone card ([273be1b](https://github.com/lcubestudios/hospitality-agents/commit/273be1b4e0c0a8f256ed292e67fd5f018b04f7ed))
* use claude-opus-4-1 (available model) ([f44fec1](https://github.com/lcubestudios/hospitality-agents/commit/f44fec15a5129ca44dec6250590719237cf40be5))
* use correct isLoading variable ([e29ef39](https://github.com/lcubestudios/hospitality-agents/commit/e29ef39ca0181c49cecb4c449d58e9d0123ff794))


### Features

* 4-shot Claude-directed generation pipeline ([eadc679](https://github.com/lcubestudios/hospitality-agents/commit/eadc6795f8bcab31f201f05cb14dfd948c6ffe7e))
* add album view with lightbox and smart captions ([ca35a2e](https://github.com/lcubestudios/hospitality-agents/commit/ca35a2e969b8889a6fbbdef9096c0f4f04c75084))
* add array sanitization and tier validation layer ([07c1cab](https://github.com/lcubestudios/hospitality-agents/commit/07c1cab3d9105ee827bfc7d5cb0b1c5831ec40ef))
* add brand voice + image-based captions ([88b63eb](https://github.com/lcubestudios/hospitality-agents/commit/88b63ebeb2db628f1ff01d56a83f7a832290802e))
* add contextual caption generation for quick post ([acda2f7](https://github.com/lcubestudios/hospitality-agents/commit/acda2f706309e265fdbb326df58a05ede4a965f6))
* add signup flow ([c27c34d](https://github.com/lcubestudios/hospitality-agents/commit/c27c34df53389b5d3b9025cadcc7c001a9196581))
* add streaming text cursor animation ([65c2cb3](https://github.com/lcubestudios/hospitality-agents/commit/65c2cb3bc249f831d577c94b42bd1a9bac64c6c6))
* **auth:** add stub auth with DEV_USER_ID ([f276593](https://github.com/lcubestudios/hospitality-agents/commit/f27659364f0c4ed78415a913ef6e436be9125f68))
* **auth:** multi-step signup with brand setup ([b9fbaae](https://github.com/lcubestudios/hospitality-agents/commit/b9fbaae908bbc641cd7d4d0d9b011de39d11a013))
* **auth:** multi-step signup with session-based auth ([5778460](https://github.com/lcubestudios/hospitality-agents/commit/5778460daef57d2b1901341a712c4e89e230ecd1))
* **brands:** add brand profile form + API route ([2903d3e](https://github.com/lcubestudios/hospitality-agents/commit/2903d3e28267f808838c305b211de316d9685c7f))
* **campaigns:** add caption generation + brand voice fields ([8fb23df](https://github.com/lcubestudios/hospitality-agents/commit/8fb23df124f7654354455e7fa3e4cbc44c34dcfe))
* **campaigns:** add image upload + generation ([73ff156](https://github.com/lcubestudios/hospitality-agents/commit/73ff15658f8bb19df68246cd01d22172d99de2ef))
* **campaigns:** add Veo 3 Fast video generation ([e9cf6b7](https://github.com/lcubestudios/hospitality-agents/commit/e9cf6b7ca67590e4e2a6bc301ccddabfcbdbb74f))
* **campaigns:** archives, input lock, video consistency ([3899715](https://github.com/lcubestudios/hospitality-agents/commit/38997155931dc90cb5309f48b05d7dce30cbc8c6))
* **campaigns:** integrate Google Gemini for image gen ([19da315](https://github.com/lcubestudios/hospitality-agents/commit/19da3150d4eef63de7e32f835c7dd4fceae7c8f2))
* **campaigns:** redesign video UI + unify generation context ([843e110](https://github.com/lcubestudios/hospitality-agents/commit/843e1101adf927b025fa9917addc63cf1eaf5c42))
* display hashtags with # and add copy button ([0c1681c](https://github.com/lcubestudios/hospitality-agents/commit/0c1681c1c7eca858e88d70e69be2d5bb9fce518f))
* edit brand details inline instead of in a modal ([973d63e](https://github.com/lcubestudios/hospitality-agents/commit/973d63e854d7d7e84025e7fa1d0c9f2913b10eca))
* enhance image generation for campaign quality ([fe03c81](https://github.com/lcubestudios/hospitality-agents/commit/fe03c8130700e3c8987ff325645082cab62ecb9f))
* **gallery:** per-template prompts and preview assets ([34ff5fe](https://github.com/lcubestudios/hospitality-agents/commit/34ff5fe37557dc246b9af76d9d06084341233a1e))
* guided signup with brand info ([4c7188d](https://github.com/lcubestudios/hospitality-agents/commit/4c7188de5ca95ddd268833441246d1281b4e6b08))
* implement photo-first chat intake flow ([ccda52c](https://github.com/lcubestudios/hospitality-agents/commit/ccda52c64b7737647c631ad2e73a981c4bfb42bf))
* improve chat UI for photos and album layout ([e85e7d3](https://github.com/lcubestudios/hospitality-agents/commit/e85e7d3f63cc783955985e67a604c6514e861cd4))
* **onboarding:** brand profile + UI polish ([62360e7](https://github.com/lcubestudios/hospitality-agents/commit/62360e7d57c16477667753e4b6cc0e3494e590f0))
* redesign chat-first UI layout ([1a74085](https://github.com/lcubestudios/hospitality-agents/commit/1a7408584f368575a90b718136f0f2cc8176143f))
* simplify UI to home page layout ([d023ae0](https://github.com/lcubestudios/hospitality-agents/commit/d023ae021485099c48c76ba4046cabddc4231ca4))
* **supabase:** scaffold Supabase client + initial RLS schema ([283aa23](https://github.com/lcubestudios/hospitality-agents/commit/283aa239dd5d197374133980015552c4b8cec207))
* typewriter text animation for streaming messages ([59dec0d](https://github.com/lcubestudios/hospitality-agents/commit/59dec0d7f8112a0bd40e72ec75abf4e86dd3ab38))
* **ui:** 3-tab nav, archive persistence, accordion polish ([50f4237](https://github.com/lcubestudios/hospitality-agents/commit/50f423742676fd783fd5023c0ce164453eb9aaa5))
* **ui:** add brand panel, multi-photo upload, regen buttons ([72dc63d](https://github.com/lcubestudios/hospitality-agents/commit/72dc63daaceb1d1e3e12bd0f931c710c90ecce2e))
* **ui:** animate generation progress steps ([9c5638a](https://github.com/lcubestudios/hospitality-agents/commit/9c5638ae2cc29b18eb072e84b4f55523ed5766b5))
* **ui:** vertical outputs, save-to-archive button ([e789363](https://github.com/lcubestudios/hospitality-agents/commit/e789363a67ee257690d2cb1d9315abf35a385877))
* **ux:** archive limit, inline delete, tab persistence ([3b14fb2](https://github.com/lcubestudios/hospitality-agents/commit/3b14fb2359f0c5361503c1ad206ccec484dee54f))
* wire DirectiveObject through generation route ([0d37168](https://github.com/lcubestudios/hospitality-agents/commit/0d37168f0303b3ec5126084da8e5ae92834cb468))
