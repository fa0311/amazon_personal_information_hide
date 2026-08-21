# amazon_personal_information_hide

![](https://img.shields.io/chrome-web-store/users/kpffakljoffeckbckheiheogajnofdpc)
![](https://img.shields.io/chrome-web-store/stars/kpffakljoffeckbckheiheogajnofdpc)

Amazon に表示される一部の個人情報を非表示にします<br>
このツールを入れると Amazon に表示される名前・住所・電話番号・メールアドレス・注文番号・カード下 4 桁などが隠されます<br>
Amazon のスクリーンショットなどを SNS に共有する際にわざわざモザイクを掛けずに共有できます<br><br>
ヘッダーのお届け先やアカウント名など読み返す必要のない情報は非表示になります<br>
それ以外の個人情報はぼかされ、マウスを乗せて 0.5 秒待つと一時的に表示されます<br>

## 対応している場所

- ヘッダーのお届け先(名前・郵便番号)・アカウント名・Amazon ポイント残高
- メニュー(ドロワー)の「こんにちは、○○さん」
- 注文履歴・注文の詳細のお届け先と注文番号(注文確定画面・キャンセル画面を含む)
- 配送状況の確認
- 商品ページの「○○にお届け」(在庫切れページを含む)
- 購入ページのお届け先・お支払い方法
- アカウントサービスの住所帳・プライム会員情報
- お届け先住所の選択モーダル・ほしい物リストの設定の受取住所
- ログイン・アカウント切り替え画面の名前とメールアドレス
- メッセージセンターの件名・お問い合わせページのあいさつ
- 公開プロフィール・レビュー投稿画面の公開名
- プライムビデオのプロフィール名
- Amazon Music のアバター写真・Amazon Photos のアカウント名と場所フィルター
- Amazon Pay(payments.amazon.co.jp)のアカウント名

隠れていない個人情報を見つけたら [Issues](https://github.com/fa0311/amazon_personal_information_hide/issues) で教えてください

## インストール

[release](https://github.com/fa0311/amazon_personal_information_hide/releases) の manifest_v3.zip を選択してファイルをダウンロード<br>
Chrome の 拡張機能の管理 を選択して デベロッパーモード を有効にした後、ダウンロードした zip ファイルをページにドラッグしてください

または
[Chrome Web Store](https://chrome.google.com/webstore/detail/amazon%E3%81%AE%E5%80%8B%E4%BA%BA%E6%83%85%E5%A0%B1%E3%82%92%E9%9A%A0%E3%81%97%E3%81%BE%E3%81%99/kpffakljoffeckbckheiheogajnofdpc) から

## 仕組み

JavaScript を一切使わず、CSS のみで動作します<br>
ヘッダーなどの本人情報は `display: none`、それ以外は `filter: blur()` でぼかすため、背景色やダークモードの影響を受けません<br>
セレクタは Amazon の安定した ID・data 属性のみを使用しています
