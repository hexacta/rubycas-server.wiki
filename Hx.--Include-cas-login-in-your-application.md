1. Add 'rubycas-client' to your Gemfile.
2. Add the helpers file 'cas_helpers.rb'.
3. In your .env file set APP_KEY with the application group name
4. In your .env file add these environment variables: TICKET_STORE_DIR, CAS_BASE_URL
5. Add this to your application: <br>
    `before do` <br>
        `    process_cas_login(request, session) ` <br>
        `    require_authorization(request, session) unless logged_in?(request, session)` <br>
    `end` <br>
6. Use the 'logout_cas' helper when implementing our application logout. In this method we configure the  'comeback' variable so when we sign in again it redirect us to the application.