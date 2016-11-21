# Rails Server Setup (assuming rails 4.2.7.1 or later  and ruby 2.3.1 or later)
  1. Download the git repo
  2. Run **bundle install** to install the project gems and their dependencies as specified in the Gemfile.
  3. Run **rake db:schema:load** to setup the database
  4. Go to the git repo directory (i.e. ~/cis-557-projects-fall-2016-applicanttracking/applicanttracking/)
  5. Run **rails s** to start the server. By default server runs at http://localhost:3000/     