source "https://rubygems.org"

# Jekyll 4.4.1
gem "jekyll", "~> 4.4.1"

# The default theme, unmodified — this is the exact look of the blog
gem "minima", "~> 2.5"

# Plugins
group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-seo-tag", "~> 2.8"
end

# Windows and JRuby do not include zoneinfo files, so bundle the tzinfo-data gem
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds (newer versions have a Java dependency)
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
