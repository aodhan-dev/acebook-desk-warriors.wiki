## How I learned to stop worrying and love CI

During our project we hit many difficulties, especially surrounding the generation of the encrypted API key to integrate Travis CI with Heroku for continuous deployment. 

In the end we managed to fix this after talking to Sophie and a liberal dose of readthedocs.now.

What we learned: 

* Travis is set up to work with Heroku and not the other way around.

* Make sure that you have logged into the Heroku and Travis CLI before you attempt to encrypt the API key

* Make sure this has worked properly before you accidentally do something stupid and get told off by GitHub

To set up the link between Travis and Heroku, first make sure you have installed both of the Command Line Interfaces

To install Heroku CLI, open the Terminal and enter `brew tap heroku/brew && brew install heroku`

To install Travis CLI, open the Terminal and enter ` 

To encrypt your API key, run `travis encrypt $(heroku auth:token) --add deploy.api_key`


