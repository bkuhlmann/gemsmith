# frozen_string_literal: true

ruby file: ".ruby-version"

source "https://rubygems.org"

gemspec

group :quality do
  gem "caliber", "~> 0.102"
  gem "git-lint", "~> 12.0"
  gem "reek", "~> 6.7", require: false
  gem "simplecov", "~> 1.4", require: false
end

group :development do
  gem "rake", "~> 13.4"
end

group :test do
  gem "rspec", "~> 3.13"
  gem "warning", "~> 1.5"
end

group :tools do
  gem "amazing_print", "~> 3.0"
  gem "debug", "~> 1.13"
  gem "irb-kit", "~> 3.0"
  gem "repl_type_completor", "~> 0.1"
end
