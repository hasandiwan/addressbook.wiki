Just copy-paste the errors below and let me know
____________________________________

> git pull
> rake test:units

C:\addressbook>rake test:units
Could not find gem 'tzinfo-data (>= 0) x64-mingw32' in the gems available on this machine.
Run `bundle install` to install missing gems.

C:\addressbook>bundle install
Fetching source index from https://rubygems.org/
Resolving dependencies..........................................................................
Using rake 12.3.3
Using ZenTest 4.11.2
Using RubyInline 3.12.4
Using concurrent-ruby 1.1.5
Using i18n 0.9.5
Using minitest 5.11.3
Using thread_safe 0.3.6
Using tzinfo 1.2.5
Using activesupport 5.0.1
Using builder 3.2.3
Using erubis 2.7.0
Using mini_portile2 2.4.0
Using nokogiri 1.10.4
Using rails-dom-testing 2.0.3
Using crass 1.0.4
Using loofah 2.2.3
Using rails-html-sanitizer 1.2.0
Using actionview 5.0.1
Using rack 2.0.7
Using rack-test 0.6.3
Using actionpack 5.0.1

Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

    current directory: C:/rubyinstaller-2.4.7-1-x64/lib/ruby/gems/2.4.0/gems/nio4r-1.2.1/ext/nio4r
C:/rubyinstaller-2.4.7-1-x64/bin/ruby.exe -r ./siteconf20190920-23060-m4q0b9.rb extconf.rb
Access is denied.

extconf failed, exit code 1

Gem files will remain installed in C:/rubyinstaller-2.4.7-1-x64/lib/ruby/gems/2.4.0/gems/nio4r-1.2.1 for inspection.
Results logged to C:/rubyinstaller-2.4.7-1-x64/lib/ruby/gems/2.4.0/extensions/x64-mingw32/2.4.0/nio4r-1.2.1/gem_make.out
An error occurred while installing nio4r (1.2.1), and Bundler cannot continue.
Make sure that `gem install nio4r -v '1.2.1'` succeeds before bundling.

C:\addressbook>
C:\addressbook>gem install nio4r -v '1.2.1'
Temporarily enhancing PATH for MSYS/MINGW...
Building native extensions.  This could take a while...
ERROR:  Error installing nio4r:
        ERROR: Failed to build gem native extension.

    current directory: C:/rubyinstaller-2.4.7-1-x64/lib/ruby/gems/2.4.0/gems/nio4r-1.2.1/ext/nio4r
C:/rubyinstaller-2.4.7-1-x64/bin/ruby.exe -r ./siteconf20190920-12488-17wpn9p.rb extconf.rb
checking for unistd.h... *** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.

Provided configuration options:
        --with-opt-dir
        --without-opt-dir
        --with-opt-include
        --without-opt-include=${opt-dir}/include
        --with-opt-lib
        --without-opt-lib=${opt-dir}/lib
        --with-make-prog
        --without-make-prog
        --srcdir=.
        --curdir
        --ruby=C:/rubyinstaller-2.4.7-1-x64/bin/$(RUBY_BASE_NAME)
C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:457:in `try_do': The compiler failed to generate an executable file. (RuntimeError)
You have to install development tools first.
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:588:in `try_cpp'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:1096:in `block in have_header'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:946:in `block in checking_for'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:351:in `block (2 levels) in postpone'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:321:in `open'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:351:in `block in postpone'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:321:in `open'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:347:in `postpone'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:945:in `checking_for'
        from C:/rubyinstaller-2.4.7-1-x64/lib/ruby/2.4.0/mkmf.rb:1095:in `have_header'
        from extconf.rb:3:in `<main>'

To see why this extension failed to compile, please check the mkmf.log which can be found here:

  C:/rubyinstaller-2.4.7-1-x64/lib/ruby/gems/2.4.0/extensions/x64-mingw32/2.4.0/nio4r-1.2.1/mkmf.log

extconf failed, exit code 1

Gem files will remain installed in C:/rubyinstaller-2.4.7-1-x64/lib/ruby/gems/2.4.0/gems/nio4r-1.2.1 for inspection.
Results logged to C:/rubyinstaller-2.4.7-1-x64/lib/ruby/gems/2.4.0/extensions/x64-mingw32/2.4.0/nio4r-1.2.1/gem_make.out