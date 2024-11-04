.
├── components
│   ├── 1-atm
│   │   ├── 各コンポーネントディレクトリ
│   │   │   ├── index.test.tsx
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   ├── 2-mol
│   │   └── checkboxes
│   │       ├── index.test.tsx
│   │       ├── index.tsx
│   │       └── styles.ts
│   ├── 3-org
│   │   ├── formPrefecture
│   │   │   ├── index.test.tsx
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   ├── graphPrefecture
│   │   │   ├── colors.ts
│   │   │   ├── functions.test.ts
│   │   │   ├── functions.ts
│   │   │   ├── index.test.tsx
│   │   │   ├── index.tsx
│   │   │   └── styles.ts
│   │   └── TitleArea
│   │       ├── index.test.tsx
│   │       ├── index.tsx
│   │       └── styles.ts
│   ├── 4-tmpl
│   │   └── topTmpl
│   │       ├── index.test.tsx
│   │       ├── index.tsx
│   │       └── styles.ts
│   └── 5-pg
│       └── topPg
│           ├── functions.test.ts
│           ├── functions.ts
│           ├── index.test.tsx
│           └── index.tsx
├── setupTests
│   └── setupGraphTest.tsx
├── util
│   ├── api
│   │   ├── api.test.ts
│   │   ├── api.ts
│   │   ├── define.ts
│   │   └── types.ts
│   └── defineCss.ts
├── App.css
├── App.tsx
├── main.tsx
└── vite-env.d.ts

### components直下のディレクトリ
Atomic Designでディレクトリを作成している。
- 1-atm … Atomsコンポーネント群。ページに関わるロジックは入れない。全体のレイアウトや直接的な外部ライブラリ利用、エラー・ローディングに関わるコンポーネントも含む。
- 2-mol … Moleculesコンポーネント群。ページに関わるロジックは入れない。
- 3-org … Organismsコンポーネント群。ページに関わるロジックを入れても良い。プロップスのリレーを少なくするために、下層で値を保持することとする。
- 4-tmpl … Templatesコンポーネント群。ページに関わるロジックを入れても良い。ページ全体のコンポーネントの配置を示す。
- 5-pg … Pagesコンポーネント群。ページ全体に関わるロジックを記述する。

### 各コンポーネントのファイル群
各コンポーネントディレクトリには下記のファイルが格納されている。
- index.tsx … コンポーネントのメイン。基本的にview要素とする。簡単なロジックは記載しても良いが、複雑なロジックについては、functions.tsファイルに切り出すこと。
- index.test.tsx … コンポーネントの表示、操作に関するテスト。
- styles.ts … スタイルを記述
- colors.ts … コンポーネントで使用する色に関する規定。　※graphPrefectureコンポーネントのみ
- functions.ts … コンポーネントで使用する関数群
- functions.test.ts … コンポーネントで使用する関数群のテスト

### setupTestsについて
テスト時に共通で用いる設定等がある場合に利用。
- setupGraphTest.tsx … グラフ表示に利用しているrechartsに関わるテストをする際にエラーや警告を回避するための設定を記述

### utilについて
各コンポーネントで共通に利用するものをまとめている。
- apiディレクトリ … apiに関わるファイル群
- api/api.ts … apiに関わるロジック（関数）群
- api/api.test.ts … apiに関わるロジック（関数）群のテスト
- api/define.ts … apiに関わる定数群
- api/types.ts … apiに関わる型定義
- defineCss.ts … cssに関わる定数群