# Karma, Jasmine, Travis CI
 1. sign up for Travis CI https://travis-ci.org/
 2. Select the repositories you want
  ![alt tag](https://github.com/pawpepe/testingTools-/blob/master/Screen%20Shot%202016-06-23%20at%2010.17.53%20AM.png)
 3. Download Node JS 
     
        brew install npm 


 4. If you don't have package.json and node_module run 

        git clone https://github.com/~
        npm init 

 5. Install Karma 

        npm install karma --save-dev

     * If you have some certificate ERROR run the following to fix it 
       
            npm install npm -g --ca=""
            npm config set strict-ssl false


 6. Install Karma plugins: karma-jasmin and karma-firefox

        npm install karma-jasmine karma-firefox-launcher --save-dev




https://www.sitepoint.com/testing-javascript-jasmine-travis-karma/ 
  
  
