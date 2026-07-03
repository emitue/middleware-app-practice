# middleware-app-practice

## 概要

COACHTECH 教材 Tutorial 10-2 「ミドルウェア　ハンズオン演習」で作成した成果物です。

- CheckAdminミドルウェアを作成
  sail artisan make:middleware CheckAdmin
- handleメソッドに管理者チェックロジックを実装 '管理者権限が必要です'
- Kernel.phpにミドルウェアを登録
  app/Http/Kernel.phpに
  'admin' => \App\Http\Middleware\CheckAdmin::class,を追加
- /adminルートにミドルウェアを適用
  routes/web.phpにRoute::middleware...を追加

## 使用技術

- PHP 8.X
- Laravel 10.x
- カスタムミドルウェア
- Laravel Fortify（認証）

## 学んだこと

php artisan make:middlewareでのミドルウェア作成とKernel.phpでの登録
ルートへのミドルウェア適用方法

## 動作確認

ログイン後、http://localhost/admin にアクセス
・管理者：admin@example.com / password
・一般：user@example.com / password
