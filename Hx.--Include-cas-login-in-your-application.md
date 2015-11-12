LEGACY

1. Add 'rubycas-client' to your Gemfile.
2. In your config.ru file add require `'rack/cas'`.
3. In your .env file set APP_KEY with the application group name
4. In your .env file add these environment variables: TICKET_STORE_DIR, CAS_BASE_URL
5. Add this to your application: <br>
     `before do` <br>
         `    process_cas_login(request, session) ` <br>
         `    require_authorization(request, session) unless logged_in?(request, session)` <br>
     `end` <br>
6. Use the 'logout_cas' helper when implementing our application logout. In this method we configure the  'comeback' variable so when we sign in again it redirect us to the application.

NEW <br>
<br>
1. Add 'rack-cas' to your Gemfile.<br>
2. Add the helpers file 'cas_helpers.rb'.<br>
3. In your config.ru file add these two lines: <br>
    `use Rack::Session::Cookie, :key => "<application_group_name>", :secret => '<super_secret_key>'`<br>
    `use Rack::CAS, server_url: '<cas_server_base_url>'`<br>
4.  Add this to your application: <br>
    `require 'rack-cas'` <br>
    `...` <br>
    `before do` <br>
        ` halt 401 unless request.session['cas'] and request.session['cas']['user']` <br>
    `end` <br>
RackCAS capture the 401 request and redirect to your CAS Server login page.<br>
5. Logout (?).