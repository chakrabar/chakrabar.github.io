source "https://rubygems.org"

# GitHub Pages gem pins Jekyll & all plugins to the versions GitHub uses
# to build the site. To upgrade, run `bundle update github-pages`.
gem "github-pages", group: :jekyll_plugins

# Plugins (versions are pinned by the github-pages gem)
group :jekyll_plugins do
  gem "jekyll-feed"
  gem "jekyll-gist"
  gem "jekyll-sitemap"
end

# Needed for `jekyll serve` on Ruby 3+
gem "webrick"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: [:mingw, :mswin, :x64_mingw, :jruby]
