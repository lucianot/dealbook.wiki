## Requirements
The Dealbook requires: 
* Ruby 1.9.3
* Rails 3.2.3
* PostgreSQL

## Instalation
1. Clone the app repository: 
`git clone https://github.com/lucianot/dealbook.git`
2. Install all app dependencies:
`bundle install`
3. Installing PostgreSQL (using homebrew)
* Remove old versions of PG `brew rm postgresql --force`
* Update brew `brew update`
* Install PG `brew install postgresql`
4. Create the database 'rake db:create && rake db:migrate'
5. Run the seeds file to populate the initial database 'rake db:seed'
6. Run the tests 'bundle exec rspec spec'
7. Start the server and voilà!