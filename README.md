**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 블록체인 편 3장 「비트코인」

연구실 해설 대시보드 시리즈의 블록체인 편 셋째이자 마지막 장입니다. 박사·하루(조수)·초파리 연구원·주판봇이 진행하는 인터랙티브 해설 페이지 7편과 목차로 이루어져 있습니다. 2장 「블록체인 기술」이 장부를 지키는 기술이었다면, 3장은 그 장부 위의 돈인 비트코인을 다룹니다. 합의 방식, 채굴장, 반감기, 거래의 모양, 익명성, 화폐성, 범죄 악용과 추적의 일곱 편입니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 보는 법
- `index.html`을 브라우저로 열면 목차가 나옵니다. 설치나 서버가 필요 없습니다.
- GitHub Pages로 공개하려면 저장소 설정에서 Pages를 켜고 루트(`/`)를 고르면 됩니다.
- 외부 요청은 글꼴(Google Fonts) 하나뿐이고, 브라우저 저장소는 쓰지 않습니다.
- 3-06은 화폐성에 대한 두 견해를 함께 소개하며, 투자 판단을 다루지 않습니다. 3-07은 추적의 원리를 모형으로 보여 주며, 추적을 피하는 방법을 다루지 않습니다.

## 구성
| 파일 | 내용 | 대결 결과 |
|---|---|---|
| `index.html` | 3장 목차, 사다리 한 장 요약, 대결 결산 | — |
| `3-01_pow-vs-pos.html` | 작업증명과 지분증명 (교안 비교표를 가중치로 다시 읽기) | R 주판봇 승 |
| `3-02_mining-farms.html` | 채굴장과 중앙화 (10년 모형, 과반에 필요한 최소 채굴자 수) | R 주판봇 승 |
| `3-03_halving-and-cap.html` | 반감기와 발행 한도 (사토시 단위 합계, 보상에서 수수료로) | D 무승부 |
| `3-04_tx-is-the-note.html` | 거래가 곧 증서 (UTXO와 거스름돈, 전파와 이중 지불) | R 주판봇 승 |
| `3-05_pseudonymous-wallet.html` | 익명성과 전자지갑 (두 개인정보 모델, 주소 묶기) | F 초파리 승 |
| `3-06_is-it-money.html` | 비트코인은 화폐인가 (변동성과 가격표, 두 견해) | F 초파리 승 |
| `3-07_misuse-and-tracing.html` | 범죄 악용과 추적 (공개 장부 추적 모형, 박사방 사건의 가상화폐 추적 사례, 블록체인 편 마무리) | F 초파리 승 |
| `assets/lab.css` · `assets/lab.js` | 공용 디자인·스크립트 | |
| `assets/sprites.js` | 캐릭터 표정 그림 (공식 저장소 팩에서 이 장에 쓰는 것만, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | 편마다 이미지 제작 명세서 (외부 의뢰 프롬프트 포함) | |
| `docs/IMG_3-00_index.md` | 장 공용 이미지 명세서 | |
| `docs/KG_00_registry.json` | 블록체인 편 지식 그래프 ID 등록부 v0.3 (1·2·3장 완결판) | |
| `_build/` | 페이지를 만든 생성 스크립트 (참고용, 지워도 페이지는 동작) | |

대결 결산: 3장은 초파리 3승, 주판봇 3승, 무승부 1. 블록체인 편 전체(21편)는 초파리 10승(실격승 2번 포함), 주판봇 9승, 무승부 2.

각 편 맨 끝의 "온톨로지·서지 꾸러미"에서 그 편의 지식 그래프(JSON·JSON-LD·Turtle·CSV)와 참고문헌(CSL-JSON·BibTeX·RIS)을 ZIP으로 내려받을 수 있습니다.

## 자료
- 강의 교안 「4차산업시대의 금융 — 블록체인의 원리 · 블록체인 서비스 사례 · 블록체인과 비트코인」 p.31–44 (저자·연도 표기 없음, PDF 생성일 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4·5·6·9·10·11절 (대학 강의 자료실 사본과 HackerNoon 재수록본으로 확인)
- YTN (2020.03.27) 「'박사방 일당 계좌' 30개가량 확인...유료회원 거래기록 선별 중」, 뉴시스 천민아 (2020.04.07) 「'박사방 유료회원' 추적 청신호…가상화폐에 흔적 남겼다」 — 3-07의 실제 사례, 2026-10-29 확인
- Blockstream Help Center. "What is the Bitcoin halving?" (21만 블록 주기, 2024년 4월 반감기, 총량과 정수 나눗셈) — 2026-10-29 확인
- 캐릭터 그림: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 채워 넣을 것
- 라이선스, 공개 주소 (각 편 `page-meta`와 꾸러미의 확인 필요 목록에 빈칸으로 표시됨)
- 대표 배경 그림 8장 (`docs/` 명세서의 외부 의뢰 묶음) — 없어도 페이지는 완성 상태
- 1·2장 저장소 주소를 정하면 각 편의 "이전 장" 표시에 링크를 걸 수 있습니다

저자: 안상선 · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="en"></a>

# Blockchain unit, Chapter 3: "Bitcoin"

This is the third and final chapter of the blockchain unit in the Lab Commentary Dashboard series. It contains seven interactive commentary pages plus a table of contents, in which the Doctor, Haru (the assistant), the Fruit Fly Researcher and AbaBot lead the way. Where Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger, Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are: consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary status, and criminal misuse and tracing.

## Language

This series is available in the original Korean and in six foreign-language editions.

- How to choose: pick a language from the 🌐 language selector at the top of the page, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Automatic switching: on your first visit to a Korean page, if your browser language is one we support, the page switches to that language edition. If you open a translated address directly, it opens as is.
- Add `?lang=en` (or the relevant code) to the end of the address to open that language directly.
- Language files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). The page does not use browser storage.
- 3-06 presents two views on whether Bitcoin counts as money, and does not address investment decisions. 3-07 uses a model to show how tracing works, and does not explain how to evade tracing.

## Contents
| Files | Content | Showdown results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page ladder summary, showdown tally | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (re-reading the handout's comparison table with weights) | R AbaBot wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners needed for a majority) | R AbaBot wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from block rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction as the certificate (UTXOs and change, propagation and double spending) | R AbaBot wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of personal data, clustering addresses) | F Fruit Fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money? (volatility and price tags, two views) | F Fruit Fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public-ledger tracing model, the cryptocurrency tracing case in the Doctor-room scandal, wrap-up of the blockchain unit) | F Fruit Fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the pieces used in this chapter, from the official repository pack; 96px and 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each page (including outside commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared image specs for the chapter | |
| `docs/KG_00_registry.json` | Blockchain unit knowledge-graph ID registry v0.3 (complete edition for Chapters 1–3) | |
| `_build/` | Generation scripts that built the pages (for reference; the pages still work if deleted) | |

Showdown tally: Chapter 3 is 3 Fruit Fly wins, 3 AbaBot wins and 1 draw. Across the whole blockchain unit (21 pages), the Fruit Fly has 10 wins (including 2 wins by disqualification), AbaBot has 9 and there are 2 draws.

At the end of each unit, the "Ontology & bibliography package" lets you download that unit's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin", pp. 31–44 (no author or year given; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10 and 11 (checked against a university course-library copy and a HackerNoon reprint)
- YTN (2020.03.27) "About 30 'Doctor-room gang' accounts confirmed... selecting paying members' transaction records"; Newsis Cheon Min-ah (2020.04.07) "Green light for tracking the Doctor-room paying members... they left traces in crypto" — real-world cases for 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (210,000-block cycle, April 2024 halving, total supply and integer division). Checked 2026-10-29.
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Still to fill in
- License and public address (shown as blank fields in each page's `page-meta` and in the package's needs-checking list)
- Eight representative background images (outside commission batch from the `docs/` specs). The pages are complete without them.
- Once the repositories for Chapters 1 and 2 have addresses, the "previous chapter" links on each page can point to them.

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="zh"></a>

# 区块链篇第3章《比特币》

这是实验室解说仪表盘系列区块链篇的第三章，也是最后一章。由博士、助手夏露（Haru）、果蝇研究员和算盘宝主持的7篇互动解说页面加目录组成。第2章《区块链技术》讲的是守护账本的技术，第3章则讲账本之上的货币——比特币。共七篇：共识方式、矿场、减半、交易的形态、匿名性、货币性、犯罪滥用与追踪。

## 语言

本系列有韩语原版及6种外语版。

- 选择方法：在页面顶部菜单的🌐语言选择框或右下角🌐横幅中选择。所选语言会被浏览器记住。
- 自动切换：首次访问韩语页面时，若浏览器语言为受支持语言，则会切换到对应语言版。通过译文地址访问时直接打开。
- 在地址末尾加上`?lang=en`之类即可直接以该语言打开。
- 语言版文件名格式为`名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## 浏览方法
- 用浏览器打开`index.html`即可看到目录。无需安装或服务器。
- 要通过GitHub Pages公开，在仓库设置中开启Pages并选择根目录（`/`）即可。
- 外部请求只有字体（Google Fonts）一项，且不使用浏览器存储。
- 3-06同时介绍关于货币性的两种观点，不涉及投资判断。3-07用模型展示追踪原理，不涉及如何躲避追踪。

## 构成
| 文件 | 内容 | 对决结果 |
|---|---|---|
| `index.html` | 第3章目录、阶梯一页摘要、对决结算 | — |
| `3-01_pow-vs-pos.html` | 工作量证明与权益证明（将教学讲义对比表按权重重新解读） | R 算盘宝胜 |
| `3-02_mining-farms.html` | 矿场与中心化（10年模型，过半所需的最少矿工人数） | R 算盘宝胜 |
| `3-03_halving-and-cap.html` | 减半与发行上限（以聪为单位的合计，从区块奖励到手续费） | D 平局 |
| `3-04_tx-is-the-note.html` | 交易即凭证（UTXO与找零，传播与双花） | R 算盘宝胜 |
| `3-05_pseudonymous-wallet.html` | 匿名性与电子钱包（两种个人信息模型，地址聚类） | F 果蝇胜 |
| `3-06_is-it-money.html` | 比特币是货币吗（波动性与价目表，两种观点） | F 果蝇胜 |
| `3-07_misuse-and-tracing.html` | 犯罪滥用与追踪（公开账本追踪模型，博士房案件中加密货币追踪案例，区块链篇收尾） | F 果蝇胜 |
| `assets/lab.css` · `assets/lab.js` | 公用设计与脚本 | |
| `assets/sprites.js` | 角色表情图（取自官方仓库素材包中本章所用部分，96px + 192px） | |
| `docs/IMG_3-0n_*.md` | 每篇的图片制作说明书（含外部委托提示词） | |
| `docs/IMG_3-00_index.md` | 章节公用图片说明书 | |
| `docs/KG_00_registry.json` | 区块链篇知识图谱ID登记册 v0.3（第1–3章完整版） | |
| `_build/` | 生成页面的脚本（仅供参考，删除不影响页面运行） | |

对决结算：第3章果蝇3胜、算盘宝3胜、平局1局。区块链篇整体（21篇）果蝇10胜（含2次失格胜），算盘宝9胜，平局2局。

每篇末尾的“本体·文献包”可以ZIP形式下载该篇的知识图谱（JSON·JSON-LD·Turtle·CSV）和参考文献（CSL-JSON·BibTeX·RIS）。

## 资料
- 讲义教案《第四次产业时代的金融 — 区块链的原理 · 区块链服务案例 · 区块链与比特币》p.31–44（未标注作者与年份，PDF 生成日期 2024-10-18）
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 第4、5、6、9、10、11节（经大学课程资料库副本和HackerNoon转载版核对）
- YTN (2020.03.27) 《确认“博士房团伙账户”约 30 个……正在筛选付费会员交易记录》，Newsis 千敏娥 (2020.04.07) 《追踪“博士房付费会员”现曙光…在虚拟货币上留下了痕迹》 — 3-07 的真实案例，2026-10-29 确认
- Blockstream Help Center. "What is the Bitcoin halving?"（21万区块周期，2024年4月减半，总量与整数除法）——2026-10-29核实
- 角色图片：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## 待补充
- 许可证、公开地址（在各篇`page-meta`和素材包的待核实清单中以空白标示）
- 代表性背景图8张（`docs/`说明书中的外部委托包）——即使没有，页面也已完整
- 确定第1、2章仓库地址后，可在各篇的“上一章”标注处添加链接

作者：安相善 · v1.0 · 2026-10-29

---

<a id="ja"></a>

# Blockchain part, Chapter 3 "Bitcoin"

This is the third and final chapter of the blockchain part of the Lab Commentary Dashboard series. It has 7 interactive commentary pages and a table of contents, with Dr., Assistant Haru, the fruit fly researcher, and Ababoat as the hosts. Chapter 2, "Blockchain Technology", covered the technology that keeps the ledger; Chapter 3 covers Bitcoin, the money on top of that ledger. The seven pages are consensus methods, mining farms, halving, the shape of transactions, anonymity, monetary nature, and criminal misuse and tracing.

## Language

This series can be viewed in the Korean original and in 6 foreign-language editions.

- To choose: pick from the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: when you first open a Korean page and your browser language is supported, it switches to that language edition. Opening a translated address keeps that language.
- Add `?lang=en` (or similar) to the end of the address to open that language directly.
- Language edition files are named `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## How to view
- Open `index.html` in a browser to see the table of contents. No installation or server is needed.
- To publish with GitHub Pages, turn on Pages in the repository settings and choose the root (`/`).
- The only external request is for the font (Google Fonts). No browser storage is used.
- 3-06 presents two views on whether Bitcoin is money, and does not cover investment decisions. 3-07 shows the principle of tracing with a model, and does not cover ways to evade tracing.

## Contents
| ファイル | 内容 | Match results |
|---|---|---|
| `index.html` | Chapter 3 table of contents, one-page summary, match results | — |
| `3-01_pow-vs-pos.html` | Proof of work and proof of stake (rereading the handout's comparison table with weights) | R Ababoat wins |
| `3-02_mining-farms.html` | Mining farms and centralization (10-year model, minimum number of miners for a majority) | R Ababoat wins |
| `3-03_halving-and-cap.html` | Halving and the issuance cap (satoshi totals, from rewards to fees) | D Draw |
| `3-04_tx-is-the-note.html` | The transaction is the receipt (UTXO and change, broadcasting and double spending) | R Ababoat wins |
| `3-05_pseudonymous-wallet.html` | Anonymity and e-wallets (two models of privacy, grouping addresses) | F Fruit fly wins |
| `3-06_is-it-money.html` | Is Bitcoin money (volatility and price tags, two views) | F Fruit fly wins |
| `3-07_misuse-and-tracing.html` | Criminal misuse and tracing (public ledger tracing model, a virtual currency tracing case from the Bakesarang incident, wrap-up of the blockchain part) | F Fruit fly wins |
| `assets/lab.css` · `assets/lab.js` | Shared design and scripts | |
| `assets/sprites.js` | Character expression art (only the ones used in this chapter from the official repository pack, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Image production specs for each part (including external commission prompts) | |
| `docs/IMG_3-00_index.md` | Shared chapter image specs | |
| `docs/KG_00_registry.json` | Blockchain part knowledge graph ID registry v0.3 (final version for Chapters 1–3) | |
| `_build/` | Generation scripts used to build the pages (for reference; pages work without them) | |

Match results: Chapter 3 is fruit fly 3 wins, Ababoat 3 wins, 1 draw. The whole blockchain part (21 parts) is fruit fly 10 wins (including 2 forfeit wins), Ababoat 9 wins, 2 draws.

From each part's "Ontology and Bibliography Package" at the end, you can download that part's knowledge graph (JSON, JSON-LD, Turtle, CSV) and references (CSL-JSON, BibTeX, RIS) as a ZIP.

## Sources
- Lecture handout "Finance in the Fourth Industrial Age — Principles of Blockchain · Blockchain Service Cases · Blockchain and Bitcoin" pp.31–44 (no author or year listed; PDF created 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Sections 4, 5, 6, 9, 10, 11 (checked against a university course library copy and the HackerNoon reprint)
- YTN (2020.03.27) "About 30 accounts of the 'Bakesarang gang' identified... selecting paid member transaction records"; Newsis, Cheon Min-ah (2020.04.07) "Tracking of 'Bakesarang paid members' shows signs... they left traces in virtual currency" — the real case behind 3-07, checked 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (cycle of 210,000 blocks, April 2024 halving, total supply and integer division) — checked 2026-10-29
- Character art: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## To be filled in
- License and public address (shown as blanks in each part's `page-meta` and in the package's list of items to confirm)
- Eight representative background images (external commission batch in the `docs/` specs) — the pages are complete without them
- Once the Chapter 1 and 2 repository addresses are set, the "previous chapter" notices in each part can link to them

Author: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="uz"></a>

# Blokcheyn boʻlimi 3-bob «Bitkoin»

Tadqiqot xonasi sharhlar paneli seriyasining blokcheyn boʻlimidagi uchinchi va soʻnggi bob. Doktor, yordamchi Haru, Meva pashshasi tadqiqotchisi va AbaBot tomonidan olib boriladigan 7 ta interaktiv sahifa va mundarija bor. 2-bob «Blokcheyn texnologiyasi» daftarni himoya qiluvchi texnologiya boʻlsa, 3-bob shu daftar ustidagi pul — Bitkoinni koʻrib chiqadi. Konsensus usuli, konchilik fermasi, yarim boʻlinish, tranzaksiya shakli, anonimlik, pul sifati, jinoiy suiiste'mol va kuzatuv — yetti boʻlim.

## Til

Bu seriyani koreys asl nusxasi va 6 ta chet el tilidagi variantda koʻrish mumkin.

- Tanlash: sahifa yuqorisidagi menyudagi 🌐 til tanlagichidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi variantga oʻtadi. Tarjima manzili orqali kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Til fayllari `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Qanday koʻrish
- `index.html`ni brauzerda oching — mundarija chiqadi. Oʻrnatish yoki server kerak emas.
- GitHub Pages orqali ochiq qilish uchun omborxona sozlamalarida Pages ni yoqing va ildiz (`/`) ni tanlang.
- Tashqi soʻrov faqat shrift (Google Fonts) uchun, brauzer xotirasidan foydalanilmaydi.
- 3-06 pulning sifati boʻyicha ikki qarashni birga beradi va investitsiya qarorlarini koʻrib chiqmaydi. 3-07 kuzatuv tamoyilini model orqali koʻrsatadi, lekin kuzatuvdan qochish usullarini oʻrgatmaydi.

## Tuzilishi
| Fayllar | Mazmun | Bellashuv natijasi |
|---|---|---|
| `index.html` | 3-bob mundarijasi, zinapoya boʻyicha qisqa xulosa, bellashuv yakuni | — |
| `3-01_pow-vs-pos.html` | Ish isboti va stavka isboti (ma'ruza jadvalini vaznlar bilan qayta oʻqish) | R AbaBot gʻolib |
| `3-02_mining-farms.html` | Konchilik fermasi va markazlashuv (10 yillik model, koʻpchilik uchun minimal konchilar soni) | R AbaBot gʻolib |
| `3-03_halving-and-cap.html` | Yarim boʻlinish va chiqarish chegarasi (satoshi boʻyicha yigʻindi, mukofotdan komissiyaga) | D durang |
| `3-04_tx-is-the-note.html` | Tranzaksiya — guvohnoma: UTXO va qaytim, tarqalish va ikki marta toʻlov | R AbaBot gʻolib |
| `3-05_pseudonymous-wallet.html` | Anonimlik va elektron hamyon (ikki shaxsiy maʼlumot modeli, manzillarni birlashtirish) | F Meva pashshasi gʻolib |
| `3-06_is-it-money.html` | Bitkoin pulmi (narx tebranishi va narxlar jadvali, ikki qarash) | F Meva pashshasi gʻolib |
| `3-07_misuse-and-tracing.html` | Jinoiy suiiste'mol va kuzatuv (ochiq daftar kuzatuvi modeli, "Baxtli xona" ishidagi kripto kuzatuv misoli, blokcheyn boʻlimining yakuni) | F Meva pashshasi gʻolib |
| `assets/lab.css` · `assets/lab.js` | Umumiy dizayn va skriptlar | |
| `assets/sprites.js` | Qahramon ifoda rasmlari (rasmiy omborxona paketidan faqat shu bob uchun, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Har bir boʻlim uchun rasm ishlab chiqarish texnik topshirigʻi (tashqi buyurtma uchun soʻrovlar bilan) | |
| `docs/IMG_3-00_index.md` | Bob uchun umumiy rasm texnik topshirigʻi | |
| `docs/KG_00_registry.json` | Blokcheyn boʻlimi bilimlar grafigi ID reestri v0.3 (1–3-boblar yakuniy versiyasi) | |
| `_build/` | Sahifalarni yaratgan skript (ma'lumot uchun, oʻchirilsa ham sahifa ishlaydi) | |

Bellashuv yakuni: 3-bob — Meva pashshasi 3 gʻalaba, AbaBot 3 gʻalaba, 1 durang. Blokcheyn boʻlimi butunlay (21 boʻlim) — Meva pashshasi 10 gʻalaba (2 ta diskvalifikatsiya gʻalabasi bilan), AbaBot 9 gʻalaba, 2 durang.

Har bir boʻlim oxiridagi "Ontologiya va bibliografiya toʻplami"dan oʻsha boʻlimning bilimlar grafigi (JSON·JSON-LD·Turtle·CSV) va adabiyotlar roʻyxati (CSL-JSON·BibTeX·RIS) ZIP sifatida yuklab olinadi.

## Manbalar
- «4-sanoat davrida moliya — Blokcheyn tamoyillari · Blokcheyn xizmatlari misollari · Blokcheyn va Bitkoin» ma'ruza materiali, p.31–44 (muallif va yil koʻrsatilmagan, PDF yaratilgan sana 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* 4, 5, 6, 9, 10, 11-boʻlimlar (universitet kutubxonasi nusxasi va HackerNoon qayta nashri bilan tekshirilgan)
- YTN (2020.03.27) «'Baxtli xona' ishtirokchilarining taxminan 30 ta hisobi aniqlandi...», Newsis, Chon Min-a (2020.04.07) «'Baxtli xona' pulli aʼzolari izi topildi — kripto izlari qoldirgan» — 3-07 dagi haqiqiy misol, 2026-10-29 da tekshirilgan
- Blockstream Help Center. "What is the Bitcoin halving?" (210 ming blok davri, 2024-yil aprel halvingi, umumiy miqdor va butun songa boʻlish) — 2026-10-29 da tekshirilgan
- Qahramon rasmlari: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Toʻldirish kerak
- Litsenziya, ochiq manzil (har bir boʻlimning `page-meta` va toʻplamdagi tekshirish roʻyxatida boʻsh joy sifatida koʻrsatilgan)
- Asosiy fon rasmlari 8 ta (`docs/` texnik topshiriqlari toʻplami, tashqi buyurtma) — boʻlmasa ham sahifa tayyor
- 1- va 2-bob omborxona manzillari belgilangach, har bir boʻlimning "Oldingi bob" belgisiga havola qoʻyish mumkin

Muallif: Ahn Sangsun · v1.0 · 2026-10-29

---

<a id="ru"></a>

# Раздел о блокчейне, глава 3 «Биткойн»

Это третья и последняя глава раздела о блокчейне в серии панелей разбора лаборатории. Она состоит из оглавления и семи интерактивных страниц, которые ведут доктор, ассистент Ха-ру, исследователь-дрозофила и АбаБот. Глава 2 «Технология блокчейна» была о технологии, которая хранит реестр; глава 3 — о деньгах, которые лежат поверх этого реестра: биткойн. Семь частей: механизмы консенсуса, майнинг-фермы, халвинг, устройство транзакций, анонимность, денежность и преступное использование с отслеживанием.

## Язык

Этот цикл доступен на корейском оригинале и на 6 переводах.

- Выбор: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом открытии корейской страницы, если язык браузера поддерживается, страница откроется на этом языке. Если вы открыли адрес перевода, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов называются `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Как смотреть
- Откройте `index.html` в браузере — появится оглавление. Установка и сервер не нужны.
- Чтобы опубликовать через GitHub Pages, включите Pages в настройках репозитория и выберите корень (`/`).
- Внешний запрос только один — шрифт (Google Fonts); локальное хранилище браузера не используется.
- В 3-06 представлены два взгляда на денежность, но инвестиционные решения не рассматриваются. В 3-07 модель показывает принцип отслеживания, но не объясняет, как его избежать.

## Состав
| Файлы | Содержание | Итоги поединков |
|---|---|---|
| `index.html` | Оглавление главы 3, краткое резюме лестницы, итоги поединков | — |
| `3-01_pow-vs-pos.html` | Доказательство работы и доказательство доли (сравнительная таблица из учебника, прочитанная через веса) | R Победа АбаБота |
| `3-02_mining-farms.html` | Майнинг-фермы и централизация (модель за 10 лет, минимальное число майнеров для большинства) | R Победа АбаБота |
| `3-03_halving-and-cap.html` | Халвинг и предел эмиссии (сумма в сатоши, от награды к комиссии) | D Ничья |
| `3-04_tx-is-the-note.html` | Транзакция как расписка (UTXO и сдача, распространение и двойная трата) | R Победа АбаБота |
| `3-05_pseudonymous-wallet.html` | Анонимность и электронные кошельки (две модели приватности, объединение адресов) | F Победа дрозофилы |
| `3-06_is-it-money.html` | Является ли биткойн деньгами (волатильность и ценники, два взгляда) | F Победа дрозофилы |
| `3-07_misuse-and-tracing.html` | Преступное использование и отслеживание (модель отслеживания по открытому реестру, пример отслеживания криптовалюты в деле «Комнаты доктора», завершение раздела о блокчейне) | F Победа дрозофилы |
| `assets/lab.css` · `assets/lab.js` | Общий дизайн и скрипты | |
| `assets/sprites.js` | Изображения выражений персонажей (только нужные для этой главы из общего набора, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Спецификация изображений для каждого раздела (с промптами для внешнего заказа) | |
| `docs/IMG_3-00_index.md` | Общая спецификация изображений главы | |
| `docs/KG_00_registry.json` | Реестр ID графа знаний раздела о блокчейне v0.3 (полная версия глав 1–3) | |
| `_build/` | Скрипт генерации страниц (для справки; без него страницы работают) | |

Итоги поединков: в главе 3 дрозофила 3 победы, АбаБот 3 победы, 1 ничья. За весь раздел о блокчейне (21 часть): дрозофила 10 побед (включая 2 победы по дисквалификации), АбаБот 9 побед, 2 ничьи.

В блоке «Пакет онтологии и библиографии» в конце каждого раздела можно скачать ZIP с графом знаний (JSON, JSON-LD, Turtle, CSV) и списком литературы (CSL-JSON, BibTeX, RIS).

## Источники
- Учебный материал «Финансы в эпоху четвёртой промышленной революции — принципы блокчейна · примеры сервисов на блокчейне · блокчейн и биткойн», с. 31–44 (автор и год не указаны, дата создания PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Разделы 4, 5, 6, 9, 10, 11 (сверено по копии из университетского архива и по перепечатке на HackerNoon)
- YTN (2020.03.27) «Выявлено около 30 криптосчетов «комнаты доктора»… отбор записей о платных участниках», Newsis, Чон Мина (2020.04.07) «Появился след в криптовалюте: сигнал по платным участникам «комнаты доктора»» — реальный пример к 3-07, проверено 2026-10-29
- Blockstream Help Center. «What is the Bitcoin halving?» (цикл 210 000 блоков, халвинг апреля 2024 г., общий объём и целочисленное деление) — проверено 2026-10-29
- Изображения персонажей: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Что нужно заполнить
- Лицензия и публичный адрес (отмечены пустыми полями в `page-meta` каждой части и в списке «требует проверки» пакета)
- 8 фоновых изображений для обложек (пакет внешнего заказа по спецификации в `docs/`) — без них страницы готовы
- Когда определите адреса репозиториев глав 1 и 2, в поле «предыдущая глава» каждой части можно будет поставить ссылку

Автор: Ан Сансун · v1.0 · 2026-10-29

---

<a id="vi"></a>

# Phần blockchain, Chương 3 "Bitcoin"

Đây là chương thứ ba và cũng là chương cuối của loạt Phần blockchain trong bảng điều khiển giải thích phòng nghiên cứu. Gồm 7 trang giải thích tương tác do Tiến sĩ, trợ lý Haru, Nhà nghiên cứu Ruồi giấm và AbaBot dẫn dắt, cùng trang mục lục. Nếu Chương 2 "Công nghệ blockchain" nói về kỹ thuật giữ sổ cái, thì Chương 3 bàn về bitcoin — đồng tiền nằm trên sổ cái đó. Bảy phần gồm: cơ chế đồng thuận, trang trại khai thác, halving, hình dạng giao dịch, tính ẩn danh, tính tiền tệ, và lạm dụng tội phạm cùng truy vết.

## Ngôn ngữ

Loạt này xem được bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 ở thanh menu trên cùng hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi vào trang tiếng Hàn lần đầu, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu mở địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở thẳng bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã-ngôn-ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/blockchain_finance_ch03/index.vi.html) |
<!-- /i18n:langtable -->

## Cách xem
- Mở `index.html` bằng trình duyệt để thấy mục lục. Không cần cài đặt hay máy chủ.
- Để công khai qua GitHub Pages, bật Pages trong cài đặt kho và chọn thư mục gốc (`/`).
- Chỉ có một yêu cầu bên ngoài là phông chữ (Google Fonts), và không dùng bộ nhớ lưu trữ của trình duyệt.
- 3-06 trình bày cùng lúc hai quan điểm về tính tiền tệ và không bàn đến quyết định đầu tư. 3-07 minh họa nguyên lý truy vết bằng mô hình và không hướng dẫn cách né tránh truy vết.

## Cấu trúc
| Tệp | Nội dung | Kết quả đối đầu |
|---|---|---|
| `index.html` | Mục lục Chương 3, tóm tắt một trang, tổng kết đối đầu | — |
| `3-01_pow-vs-pos.html` | Bằng chứng công việc và bằng chứng cổ phần (đọc lại bảng so sánh giáo trình theo trọng số) | R AbaBot thắng |
| `3-02_mining-farms.html` | Trang trại khai thác và tập trung hóa (mô hình 10 năm, số thợ đào tối thiểu để đạt đa số) | R AbaBot thắng |
| `3-03_halving-and-cap.html` | Halving và giới hạn phát hành (tổng theo satoshi, từ phần thưởng sang phí) | D Hòa |
| `3-04_tx-is-the-note.html` | Giao dịch chính là chứng từ (UTXO và tiền thối, lan truyền và chi tiêu kép) | R AbaBot thắng |
| `3-05_pseudonymous-wallet.html` | Tính ẩn danh và ví điện tử (hai mô hình quyền riêng tư, gom địa chỉ) | F Ruồi giấm thắng |
| `3-06_is-it-money.html` | Bitcoin có phải tiền tệ không (biến động và bảng giá, hai quan điểm) | F Ruồi giấm thắng |
| `3-07_misuse-and-tracing.html` | Lạm dụng tội phạm và truy vết (mô hình truy vết sổ cái công khai, ví dụ truy vết tiền ảo trong vụ Ph.D room, kết thúc phần blockchain) | F Ruồi giấm thắng |
| `assets/lab.css` · `assets/lab.js` | Thiết kế và script dùng chung | |
| `assets/sprites.js` | Hình biểu cảm nhân vật (chỉ lấy phần dùng cho chương này từ bộ chính thức, 96px + 192px) | |
| `docs/IMG_3-0n_*.md` | Bản đặc tả hình ảnh cho từng phần (kèm câu lệnh gửi bên ngoài) | |
| `docs/IMG_3-00_index.md` | Bản đặc tả hình ảnh chung của chương | |
| `docs/KG_00_registry.json` | Sổ đăng ký ID đồ thị tri thức phần blockchain v0.3 (bản hoàn chỉnh Chương 1·2·3) | |
| `_build/` | Script sinh trang (tham khảo, xóa đi trang vẫn hoạt động) | |

Tổng kết đối đầu: Chương 3 — Ruồi giấm 3 thắng, AbaBot 3 thắng, hòa 1. Toàn bộ phần blockchain (21 phần): Ruồi giấm 10 thắng (gồm 2 thắng do loại đối thủ), AbaBot 9 thắng, 2 hòa.

Ở cuối mỗi phần, mục "Gói bản thể học · thư mục" cho phép tải về ZIP gồm đồ thị tri thức của phần (JSON·JSON-LD·Turtle·CSV) và tài liệu tham khảo (CSL-JSON·BibTeX·RIS).

## Nguồn
- Giáo án bài giảng «Tài chính trong thời đại Cách mạng công nghiệp lần thứ 4 — Nguyên lý blockchain · Các trường hợp dịch vụ blockchain · Blockchain và Bitcoin» tr.31–44 (không ghi tác giả và năm, ngày tạo PDF 2024-10-18)
- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System.* Các mục 4·5·6·9·10·11 (đối chiếu với bản sao trong thư viện đại học và bản đăng lại trên HackerNoon)
- YTN (2020.03.27) « Khoảng 30 tài khoản tiền ảo của nhóm « Thạc sĩ » được xác nhận... đang chọn lọc hồ sơ giao dịch của thành viên trả phí », Newsis Chon Min-ah (2020.04.07) « Truy vết thành viên trả phí của « Thạc sĩ » có tín hiệu... để lại dấu vết trong tiền ảo » — ví dụ thực tế ở 3-07, kiểm tra ngày 2026-10-29
- Blockstream Help Center. "What is the Bitcoin halving?" (chu kỳ 210.000 khối, halving tháng 4/2024, tổng và phép chia số nguyên) — xác nhận ngày 2026-10-29
- Hình nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (ea5da3f)

## Cần bổ sung
- Giấy phép và địa chỉ công khai (được đánh dấu ô trống trong `page-meta` của từng phần và danh sách cần kiểm tra của gói)
- 8 ảnh nền đại diện (gói đặt hàng bên ngoài theo đặc tả trong `docs/`) — không có thì trang vẫn hoàn chỉnh
- Khi đã quyết định địa chỉ kho cho Chương 1·2, có thể gắn liên kết vào mục "Chương trước" của từng phần

Tác giả: Ahn Sangsun · v1.0 · 2026-10-29
