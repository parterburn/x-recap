source "https://rubygems.org"

ruby "4.0.3"

# ActiveRecord stack (no Rails proper).
gem "activerecord", "~> 7.1"
gem "activesupport", "~> 7.1"
gem "pg"
gem "standalone_migrations"

# HTTP + JSON.
gem "faraday"
gem "faraday-retry"

# LLM client for the AI digest. Multi-provider
gem "ruby_llm", "~> 2.1.0"
# ActiveSupport < 8.1.4 still passes quirks_mode to JSON.generate; keep JSON 2.
gem "json", "< 3"

# Loads .env in development.
gem "dotenv", require: false

group :development do
  gem "rake"
end
