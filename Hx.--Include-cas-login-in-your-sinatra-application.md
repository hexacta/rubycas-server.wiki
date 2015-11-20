1. Add `'rack-cas'` to your Gemfile.<br>
2. In your `app.rb` file add `require 'rack/cas'` and `require 'rack/cas'`.<br>
3. In your `app.rb` file add these two lines: <br>
    `use Rack::Session::Cookie, :key => "<application_group_name>", :secret => '<super_secret_key>'`<br>
    `use Rack::CAS, server_url: '<cas_server_base_url>'`<br>
4.  Add this to your application: <br>
    `require 'rack-cas'` <br>
    `...` <br>
    `before do` <br>
        ` halt 401 unless request.session['cas'] and request.session['cas']['user']` <br>
    `end` <br>
RackCAS capture the 401 request and redirect to your CAS Server login page.<br>
5. Logout: Add your application base url to your logout route.<br>
RackCAS capture `/logout`. The easiest way is to generete the logout url like `/logout?service=#{request.base_url}`