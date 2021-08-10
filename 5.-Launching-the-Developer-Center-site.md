1. Clone the SAP Staging repository: `git clone https://github.com/sap-staging/developer.concur.com.git`
2. Change directories to ***developer.concur.com*** `cd developer.concur.com`
3. Run the command: **bundle install** (Ruby did an upgrade to 2.7.2, so if you encounter an error advising that your Ruby versions don’t match the version in your Gemfile, then update the Ruby version in the Gemfile to 2.7.2), and run the command again.
The Jekyll Gemfile is located at the root of the **developer.concur.com** folder, `./developer.concur.com/Gemfile`
4. Next, run **bundle exec jekyll serve**
5. The site will be visible on **localhost: 4000/developer.concur.com/**
 (Note: that last slash needs to be there for the info on the page to render. Once the site receives its URL developer.concur.com from AWS, then “***/developer.concur.com/***” can be removed from the Jekyll **config.yml** file located at `./config.yml` by deleting it from the `baseurl:` tag on the file. It is currently there to ensure correct rendering of the CSS files when deployed to the Github repository, which appends ‘***developer.concur.com***’ to the end of its url, so there’s a match.)

