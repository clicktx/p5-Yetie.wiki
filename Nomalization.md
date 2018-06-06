### ブレスト
- 加工はdomain層の役目？
  - address domainに実装するとフォーム入力時と登録されるデータに相違が出る
- そもそも海外の住所（欧米）には不要？
- がっつりするなら[表記ゆれを吸収するAPI](https://github.com/clicktx/p5-Yetie/wiki/Nomalization/_edit#住所正規化api)もある（日本）
- 住所の国別に処理を分ける必要性？
- address objectを生成前にフォームの住所データをnormalizeする？
- Yetie::Form::Validationを使えば良い？
  - ネーミングが...Yetie::Validationにする？
- 住所登録するにはフォームを必ず使う。
  - formのfilterで行うべき？
  - filterで行う場合は国別処理が難しい


### 実装場所（案）

- Domain::Entity::Address
  - new時
    - 良くない。かなりの頻度で呼ばれる。無駄に実行回数が多くなる。
  - object生成後にnormalize methodで自身を更新？
- Service::Address 
- Yetie::Form::Validation


### 実装
- スペース
  - 全角スペースを半角に
  - 連続したスペースを1つに
- ハイフンを統一
- 全角英数、記号を半角に
- Ja
  - 半角カナを全角に
  - ㈱㈲（株）（有）等を株式会社、有限会社に？または㈱㈲(株)(有)に？
  - 全角記号のカッコも半角化？


# POSIX
- autolocale
[perl の locale 設定と autolocale - Perl Advent Calendar Japan 2011 Hacker Track](http://perl-users.jp/articles/advent-calendar/2011/hacker/6)

# 電話番号
### libphonenumber 
- [googlei18n/libphonenumber: Google's common Java, C++ and JavaScript library for parsing, formatting, and validating international phone numbers.](https://github.com/googlei18n/libphonenumber)
- Google製電話番号ライブラリ。
- 元記事 [電話番号の正規化をGoogle製電話番号ライブラリlibphonenumberに置き換えたはなし - Qiita](https://qiita.com/Daniel_Nakano/items/75b653fc398d78570e41)

Perl module
[Number::Phone::Lib - Instantiate Number::Phone::* objects from libphonenumber - metacpan.org](https://metacpan.org/pod/Number::Phone::Lib)

### 参考
- 通貨、電話番号等を正規化できるライブラリ(Ruby)
[hexorx/countries: All sorts of useful information about every country packaged as convenient little country objects. It includes data from ISO 3166 (countries and states/subdivisions ), ISO 4217 (currency), and E.164 (phone numbers).](https://github.com/hexorx/countries)

# 住所正規化

### ハイフンの処理
- [Unicodeにあるハイフン/マイナス/長音符/波線/チルダのコレクション | hydroculのメモ](https://hydrocul.github.io/wiki/blog/2014/1101-hyphen-minus-wave-tilde.html)
  - UTF8のハイフン、マイナス、チルダ系の文字のまとめ
- [ハイフンに似てる文字の文字コード - Qiita](https://qiita.com/ryounagaoka/items/4cf5191d1a2763667add)
- [404 Blog Not Found:Unicode - 似た文字同士にご用心](http://blog.livedoor.jp/dankogai/archives/51043693.html)

## 住所正規化API
- [Genavis 住所正規化（住所正規化コンバータ） | 国際航業株式会社](http://biz.kkc.co.jp/software/geo/addressmatch/)
- [住所変換サービス（無料）](http://www.ncm-git.co.jp/service/addressconvert.html)
- [ロケタッチの住所正規化APIを使ってコマンドラインから住所を正規化する - Days of Speed(2015-01-07)](http://www.nofuture.tv/diary/20150107.html)

## その他
- [【Ruby】住所を検出・分割するAPIが欲しいので作ってみた - Qiita](https://qiita.com/YSRKEN/items/5371e67950425ace6a73)