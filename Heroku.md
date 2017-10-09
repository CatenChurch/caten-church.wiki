# Heroku

Deploy Rails application to Heroku see <https://devcenter.heroku.com/articles/getting-started-with-rails5>

## Setup
首先進入專案的資料夾下
```bash
cd CatenChurch
```

Login heroku first

```bash
$ heroku login
```

以前 Rails application 部署到 Heroku 需要安裝一個 gem [rails_12factor](https://github.com/heroku/rails_12factor) 處理 assets 與 logs。<br>
現在我們只需要在 `config/environments/production.rb` 加上

```ruby
# config/environments/production.rb
config.public_file_server.enabled = ENV['RAILS_SERVE_STATIC_FILES'].present?
if ENV["RAILS_LOG_TO_STDOUT"].present?
  logger           = ActiveSupport::Logger.new(STDOUT)
  logger.formatter = config.log_formatter
  config.logger = ActiveSupport::TaggedLogging.new(logger)
end
```

指定 Ruby 版本 在 `Gemfile` 最後一行加上

```ruby
# Gemfile
# for heroku
group :production do
  ruby '~> 2.3.0'
end
```

### Setup Git
Heroku 使用 git 部署，當你把程式 push 到 Heroku 的 remote 時，Heroku 會開始一連串的自動化部署

所以還沒有 git 的專案，需初始化 git
```
$ git init
```
這邊就不詳談 git 的使用

建立一個 Heroku app 並且設定好 Heroku 的 remote git url，已經有 Heroku app 者請跳過這個步驟

```bash
$ heroku create
```

查看 Heroku remote git url
```bash
$ git config --list | grep heroku
```

## Deploy

```bash
$ git push heroku master
```