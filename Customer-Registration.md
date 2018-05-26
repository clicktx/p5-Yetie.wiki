# Step1 - Email validation
- POST request email address.
- Return validation link from server.
- Customer clicks the validation link.

### Registration process
1. EmailとPasswordで登録
1. verification tokenを含むメールを送信
1. ログイン状態にする

- Emailは未認証(is_verified=0)
- activationは購入時にも行える

