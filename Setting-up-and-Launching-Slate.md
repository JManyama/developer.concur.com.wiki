### Summary

 Installation of Slate based on your Operating system can be found here: https://github.com/slatedocs/slate 

**For Windows specifically, do the following**:
1. Change directories into the ‘Slate’ portion of the repository: `cd src/Slate-API-Explorer-Reference/slate`
2. Run the command **bundle install** (this will install all the necessary dependencies for Slate from Slate’s Gemfile located at `src/Slate-API-Explorer-Reference/slate/Gemfile`
3. Lastly, run **bundle exec middleman server**
4. The site for API Explorer will be visible at ***localhost:4567***
5. The site for API Reference will be visible at ***localhost:4567/api-reference.html***
