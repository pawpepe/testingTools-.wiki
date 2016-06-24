# Karma, Jasmine, Travis CI
## Note:
 I ran into some issues to install Karma,  Jasmine and Firefox plugins. I solved that by using ' sudo su ' . Be aware that Karma and the plugins installation has to be done inside of the repository you are working at. 

 1. sign up for Travis CI https://travis-ci.org/

 2. Select the repositories you want
  ![alt tag](https://github.com/pawpepe/testingTools-/blob/master/Screen%20Shot%202016-06-23%20at%2010.17.53%20AM.png)

 3. Download Node JS 
     
        brew install npm 


 4. If you don't have package.json and node_module run 

        git clone https://github.com/~
        npm init 

     * Install Karma 


        npm install karma --save-dev

     * If you have some certificate ERROR run the following to fix it and then run 
       
           
            npm config set strict-ssl false
            npm install karma --save-dev


 5. Install Karma plugins: karma-jasmin and karma-firefox

        npm install karma-jasmine karma-firefox-launcher --save-dev

6. run 

        karma init my.conf.js 

    * It will prompt with the following questions to set up your Karma: 

 ![alt tag](https://github.com/pawpepe/testingTools-/blob/master/Screen%20Shot%202016-06-24%20at%2010.56.42%20AM.png)




https://www.sitepoint.com/testing-javascript-jasmine-travis-karma/ 

# Mocha 

1. Go to admin account 

2. Make sure to have Node JS installed just like for Karma/Travis/Jasmin set up

3. run 


         npm config set strict-ssl false
         sudo npm install mocha 

4. run mocha 

    
  
  