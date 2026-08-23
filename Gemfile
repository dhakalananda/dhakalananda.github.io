source "http://rubygems.org"

# Ruby 3.2+ removed taint tracking, but liquid 4.0.3 (pinned exactly by
# github-pages 222, the last version installable on Ruby >= 4.0) still calls
# tainted?. This file is evaluated inside the jekyll process by Bundler, so
# restoring no-op stubs here fixes local builds; GitHub Pages never reads it.
unless Object.method_defined?(:tainted?)
  Object.class_eval do
    def tainted?
      false
    end

    def taint
      self
    end

    def untaint
      self
    end
  end
end

gem "github-pages", group: :jekyll_plugins
gem "minimal-mistakes-jekyll"
gem "rake"

gem "tzinfo-data"
gem "csv"
gem "webrick"
gem "bigdecimal"
gem "ostruct"

# If you have any plugins, put them here!
group :jekyll_plugins do
  gem "jekyll-paginate"
  gem "jekyll-sitemap"
  gem "jekyll-gist"
  gem "jekyll-feed"
  gem "jemoji"
  gem "jekyll-include-cache"
  gem "jekyll-algolia"
end
