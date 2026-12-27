<img src="images/shin-mint.svg" width="100%" alt="Shin — Software Engineer｜毎日の仕事を、コードでラクに">

<img src="images/shin-gallery/icons/languages.svg" width="22" height="22" align="absmiddle" alt=""> **日本語** &nbsp;·&nbsp; [English](./README_EN.md)

# はじめまして、大内（Shin）です

業務システムの運用・保守と、Java での開発・テストに携わってきました。仕事で何度も繰り返した作業や、勉強中に感じた不便をきっかけに、ツールやアプリを作っています。

## <img src="images/shin-gallery/icons/panels-top-left.svg" width="30" height="30" align="absmiddle" alt=""> 作品ギャラリー

<table>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/oouchi1234567890/it-asset-ledger#画面サンプル"><img src="images/shin-gallery/screens/ledger-ja.png" width="100%" alt="ライセンスの契約状態と確認状況を、PCでは表、スマホではカードで表示した開発画面"></a></p>
      <p><img src="images/shin-gallery/icons/app-window.svg" width="28" height="28" align="absmiddle" alt=""> <strong><a href="https://github.com/oouchi1234567890/it-asset-ledger">IT資産管理台帳</a></strong></p>
      <p>契約の更新時期やライセンスの過不足を確認できる試作アプリです。契約が有効でも、保有数が未確認なら「要確認」と表示します。</p>
      <p><code>React</code> <code>TypeScript</code> <code>Cloudflare D1</code></p>
      <p><img src="images/shin-gallery/icons/external-link.svg" width="17" height="17" align="absmiddle" alt=""> <a href="https://github.com/oouchi1234567890/it-asset-ledger#画面サンプル">画面を見る</a></p>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://oouchi1234567890.github.io/manabi_000/"><img src="images/shin-gallery/screens/manabi-ja.png" width="100%" alt="学習のホーム画面、用語を思い出す画面、説明を開いて自己評価する画面"></a></p>
      <p><img src="images/shin-gallery/icons/graduation-cap.svg" width="28" height="28" align="absmiddle" alt=""> <strong><a href="https://github.com/oouchi1234567890/manabi_000">まなび</a></strong></p>
      <p>用語を見て、自分の言葉で説明してから答えを開きます。「もう1回」なら10分後、初めての「ばっちり」なら3日後に復習します。</p>
      <p><code>JavaScript</code> <code>localStorage</code></p>
      <p><img src="images/shin-gallery/icons/external-link.svg" width="17" height="17" align="absmiddle" alt=""> <a href="https://oouchi1234567890.github.io/manabi_000/">試してみる</a> &nbsp;·&nbsp; <a href="https://github.com/oouchi1234567890/manabi_000/blob/main/tests/scheduler.test.js">テスト</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><a href="https://github.com/oouchi1234567890/kakeibo-tracker/blob/master/docs/README.md"><img src="images/shin-gallery/screens/kakeibo.png" width="100%" alt="月別の収支とカテゴリごとの予算超過を表示した家計簿"></a></p>
      <p><img src="images/shin-gallery/icons/chart-column.svg" width="28" height="28" align="absmiddle" alt=""> <strong><a href="https://github.com/oouchi1234567890/kakeibo-tracker">Kakeibo Tracker</a></strong></p>
      <p>今月の支出を予算と比べ、使いすぎた項目をグラフで確認できます。記録のバックアップと復元にも対応しました。</p>
      <p><code>Python</code> <code>Streamlit</code> <code>SQLite</code></p>
      <p><img src="images/shin-gallery/icons/external-link.svg" width="17" height="17" align="absmiddle" alt=""> <a href="https://github.com/oouchi1234567890/kakeibo-tracker/blob/master/docs/README.md">操作ガイド</a></p>
    </td>
    <td width="50%" valign="top">
      <p><a href="https://oouchi1234567890.github.io/record_of_the_stars/"><img src="images/shin-gallery/screens/stars.png" width="100%" alt="コックピットのイラストと、軌道ステーションを守るゲームのプレイ画面"></a></p>
      <p><img src="images/shin-gallery/icons/gamepad-2.svg" width="28" height="28" align="absmiddle" alt=""> <strong><a href="https://github.com/oouchi1234567890/record_of_the_stars">星のきろく</a></strong></p>
      <p>約20年前の専門学校の課題を作り直したシューティングゲーム。弾の軌道や当たり判定を自動テストで確かめています。</p>
      <p><code>JavaScript</code> <code>HTML</code> <code>CSS</code></p>
      <p><img src="images/shin-gallery/icons/external-link.svg" width="17" height="17" align="absmiddle" alt=""> <a href="https://oouchi1234567890.github.io/record_of_the_stars/">遊んでみる</a> &nbsp;·&nbsp; <a href="https://github.com/oouchi1234567890/record_of_the_stars/blob/main/tests/logic-test.js">テスト</a></p>
    </td>
  </tr>
</table>

## <img src="images/shin-gallery/icons/server-cog.svg" width="30" height="30" align="absmiddle" alt=""> 半年後のディスク容量不足を予測した経験

Zabbix でサーバーを監視していたとき、ディスク使用量のグラフの傾きが急になっていることに気づきました。ログがこのペースで増え続けると、**約半年後に容量が不足する**と見積もり、グラフを添えて原因調査とディスク拡張を提案しました。

この経験をもとに、個人で AWS 上の監視環境を設計しました。次は実機で容量予測を試し、障害の検知から通知メールの受信までを確認する予定です。

<img src="images/shin-gallery/icons/monitor-check.svg" width="22" height="22" align="absmiddle" alt=""> [AWS × Zabbix の構成図・構築手順・試験計画](https://github.com/oouchi1234567890/aws-zabbix-monitoring)

## <img src="images/shin-gallery/icons/folder-git-2.svg" width="30" height="30" align="absmiddle" alt=""> 仕事の手間を減らすツール

- <img src="images/shin-gallery/icons/file-spreadsheet.svg" width="23" height="23" align="absmiddle" alt=""> **[Excel 表示位置リセット](https://github.com/oouchi1234567890/excel-a1-view-reset) · VBA**　配布前の資料で、表示中の全シートを A1・左上表示に戻します。上書き保存の前に、ファイル名と総件数を確認できます。

- <img src="images/shin-gallery/icons/files.svg" width="23" height="23" align="absmiddle" alt=""> **[RenameTool](https://github.com/oouchi1234567890/rename-tool) · Java**　ファイル名をまとめて置換します。同名のファイルがあればスキップし、変更に成功したファイルだけを元に戻す <code>Restore.bat</code> を生成します。

## <img src="images/shin-gallery/icons/book-open.svg" width="30" height="30" align="absmiddle" alt=""> 学習メモと教材

<img src="images/shin-gallery/icons/code-xml.svg" width="22" height="22" align="absmiddle" alt=""> [Git バージョン管理入門](https://github.com/oouchi1234567890/git-version-control-introduction) &nbsp;·&nbsp; [Python チートシート](https://github.com/oouchi1234567890/python_cheat_sheet) &nbsp;·&nbsp; [情報処理・AI学習](https://oouchi1234567890.github.io/matrix-learning/)

<details>
<summary><img src="images/shin-gallery/icons/badge-check.svg" width="22" height="22" align="absmiddle" alt=""> <strong>実務経験と主な資格取得歴</strong></summary>

- **運用・保守**　Zabbix による死活・リソース監視、障害の切り分け、利用者からの問い合わせ対応
- **更改支援**　外部ベンダーとの調整、設計書や運用手順書の更新
- **開発・テスト**　Java による開発、単体テスト仕様書の作成とテストの実施
- **取得歴**　基本情報技術者、ITパスポート、LPIC-1・LPIC-2、CCNA、Sun SJC-A・SJC-P、JASA 情報セキュリティ監査アソシエイト

</details>

---

<img src="images/shin-gallery/icons/arrow-up-right.svg" width="18" height="18" align="absmiddle" alt=""> [公開リポジトリ一覧](https://github.com/oouchi1234567890?tab=repositories) &nbsp;·&nbsp; アイコン提供 [Lucide](https://lucide.dev/icons/) · [ライセンス](./images/shin-gallery/icons/LICENSE)
