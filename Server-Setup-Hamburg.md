# Server Setup
## questions and issues:
Julius Plehn: juplehn@me.com
## API endpoint:
http://mlab.julius-plehn.com:3000
## server credentials:
user: mlab  
pass: D41mler:)
## ssh:
ssh mlab@julius-plehn.com
## refresh version:
    cd cis-557-projects-fall-2016-applicanttracking/
    git pull
    cd applicanttracking/
    bundle install --path vendor/bundle
## start command:  
    rails s -b 37.120.188.28 -d
## stop command:
    ps x | grep rails  
    kill pid