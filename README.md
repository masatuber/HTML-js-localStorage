# ローカルストレージへの保存と読み込み

LocalStorageの基本的な使い方

```javaScript
// データを保存する
localStorage.setItem('キー', '値');

// データを取得する
var value = localStorage.getItem('キー');

// データを削除する 個別のキーを削除可能
localStorage.removeItem('キー');

// すべてのデータを削除する
localStorage.clear();
```

[LocalStorageの使い方](https://zenn.dev/conkon/articles/3ad71658374fe7)

[Window: localStorage プロパティ](https://developer.mozilla.org/ja/docs/Web/API/Window/localStorage)