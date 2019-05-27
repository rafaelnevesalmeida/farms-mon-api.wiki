## .env file

* Create a .env file in the root directory and write this inside it

NODE_ENV=development

REACT_APP_SERVER=http://localhost:4000/api

* Generate DB using sequelize

./node_modules/.bin/sequelize db:migrate