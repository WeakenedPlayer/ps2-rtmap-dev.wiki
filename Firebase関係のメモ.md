## ユーザごとに異なる権限を与える
あるユーザが「食べてよい」という権限を与えられている場合に、`/food` 以下の読み書きを許可する例。
この例では、ユーザのアクセス権は、データベースの「`/users/<uid>/eat`」に保存している。(uidは、Firebaseの認証機能が提供してくれるユーザID。事前にuidを使ってアクセス権をデータベースに保管しておけば、このように任意のアクセス権を設定できるということ)

    {
      "rules": {
        "food": {
          ".read": "root.child('users/'+auth.uid+'/eat').val() == true",
          ".write": "root.child('users/'+auth.uid+'/eat').val() == true"
        }
    }

今回は true, false で許可と禁止を設定しているが、場合によっては権限レベルのような数値で指定することもできる。
参照: [Firebase Database Security Rules API](https://firebase.google.com/docs/reference/security/database/)
