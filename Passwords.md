CustomerとStaffのパスワードテーブルを共通化

最初は1テーブルだったが、customer_passwords及びstaff_passwordsにhashを保存する構成に変更した。

- 同じテーブルで良いか？
  - セキュリティ的に
  - 仕組み的に
- staff_passwords customer_passwords が同じpassword_idを持つ可能性
  - テーブルをまたがって一意制約がつけられない
    - 問題ない？
  - hashを各テーブルに保存するとすると冗長？