source 'https://rubygems.org'
ruby '>= 3.2.0'
#ruby-gemset=railstutorial_rails_4_0

gem 'rails', '8.1.4.1'
gem 'bootstrap-sass', '3.4.1'
gem 'sprockets', '4.4.1'
gem 'bcrypt-ruby', '3.1.5'
gem 'faker', '3.8.0'
gem 'will_paginate', '4.0.1'
gem 'bootstrap-will_paginate', '1.0.0'

group :development, :test do
  gem 'sqlite3', '2.10.2'
  gem 'rspec-rails', '8.1.0'
  # The following optional lines are part of the advanced setup.
  gem 'guard-rspec', '4.7.3'
  gem 'guard-spork', '2.1.0'
  gem 'childprocess', '5.1.0'
end

group :test do
  gem 'selenium-webdriver', '4.55.0'
  gem 'capybara', '3.40.0'
  gem 'rspec-its', '2.0.0'
  gem 'factory_girl_rails', '4.2.0'
  gem 'cucumber-rails', '4.2.0', :require => false
  gem 'database_cleaner', github: 'bmabey/database_cleaner'

  # Uncomment this line on OS X.
  gem 'growl', '1.0.3'

  # Uncomment these lines on Linux.
  # gem 'libnotify', '0.8.0'

  # Uncomment these lines on Windows.
  # gem 'rb-notifu', '0.0.4'
  # gem 'win32console', '1.3.2'
  # gem 'wdm', '0.1.0'
end

gem 'sass-rails', '6.0.0'
gem 'uglifier', '4.2.1'
gem 'coffee-rails', '5.0.0'
gem 'jquery-rails', '4.6.1'
gem 'turbolinks', '5.2.1'
gem 'jbuilder', '2.15.1'

group :doc do
  gem 'sdoc', '2.6.5', require: false
end

group :production do
  gem 'pg', '1.7.1'
  gem 'rails_12factor', '0.0.2'
end
