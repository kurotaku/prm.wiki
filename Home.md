## デプロイ関係

### bundle install

```
bundle install
```

### DBリセット

```
RAILS_ENV=production DISABLE_DATABASE_ENVIRONMENT_CHECK=1 bundle exec rails db:migrate:reset
```

### Seeder

```
RAILS_ENV=production bundle exec rails db:seed
```

### 古いアセット削除

```
rails assets:clobber RAILS_ENV=production
```

### プリコンパイル

```
rails assets:precompile RAILS_ENV=production
```

## 本番停止

### プロセス確認

```
ps aux | grep puma
```

### プロセス停止

```
kill -9 プロセスID
```

### 本番起動

```
bundle exec rails s -e production&
```