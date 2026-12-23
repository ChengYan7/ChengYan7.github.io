source "https://rubygems.org"

gem "jekyll"

group :jekyll_plugins do
  gem "jekyll-cache-bust" # must come before al_folio_core, which patches it on load
  gem "jekyll-imagemagick"
  gem "jekyll-scholar"
  gem "jekyll-socials"
  gem "al_folio_core", "= 1.0.15" # the al-folio theme
  gem "al_icons", "= 1.0.0"
end

gem "observer" # needed by jekyll-scholar on Ruby 3.4+
