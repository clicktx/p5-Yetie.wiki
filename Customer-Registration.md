# Step1 - Email validation
- POST request email address.
- Return validation link from server.
- Customer clicks the validation link.

### email validationを使っている
- [【日本語で徹底解説！】Asana(アサナ)の使い方のすべて。サインアップ〜タスク管理まで詳しく解説 | webliker](http://webliker.info/how-to-use-asana/)

### Registration process
1. EmailとPasswordで登録
1. verification tokenを含むメールを送信
1. ログイン状態にする

- Emailは未認証(is_verified=0)
- activationは購入時にも行える
