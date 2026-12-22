# api-setup-practice

## 概要
COACHTECH 教材 Tutorial 11-1「API開発環境の構築と疎通確認」で作成した成果物です。
- API開発専用のプロジェクトをセットアップし、疎通確認のテストを実行

## 使用技術
- PHP 8.x
- Laravel 10.x
- REST API（JSONレスポンス）
- Postman（動作確認）
（**他に使ったものがあれば追記してください**）

## 学んだこと
- api(アプリケーション同士が通信するための仕組み)について⇒データや機能を HTTP 経由で提供する役割
- JSON形式でのデータやり取りが、APIでは必須だということ
- CORSを設定して、ブラウザが別ドメインのリソースを安全に取得できるかどうかを判断する仕組み⇒フロントエンドが異なるオリジンにある場合に必要


## 動作確認
- ① routes/api.phpファイルに Route::get('/hello', function () {
    return response()->json(['message' => 'Hello, API!']);
}); を書く。
- ② Postmanで動作確認。　＋タブで新しいリクエスト作成→メソッドはGET→URL：http://localhost/api/hello →送信をクリックし、レスポンスを確認