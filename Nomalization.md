どこで実行するか
- domain address のnew時
  - 良くない。かなりの頻度で呼ばれる。無駄に実行回数が多くなる。
- 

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