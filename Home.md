# Karma, Jasmine, Travis CI
## Note:
 I ran into some issues to install Karma,  Jasmine and Firefox plugins. I solved that by using ' sudo su ' . Install Karma and it's plugins on your projects repository.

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

 
 6. create a file with your configurations by running the following command:

        node_modules/karma/bin/karma init my.conf.js 

    * It will prompt questions to set up your configurations that will be saved at my.conf.js file, example: 

    ![alt tag](https://github.com/pawpepe/testingTools-/blob/master/Screen%20Shot%202016-06-24%20at%2010.56.42%20AM.png)

    * OBS: When it asks for the test directory, if you have not created one yet, you can still setup with a directory name that you will create. If you have a directory with the test on your project provide their name/path. This is only an example. You can change the browser option for chrome, Safari, Opera, etc. You can also setup for a different framework like Mocha, nunit, node unit, and qunit. But, remember to install the plugins for them!

 7. Configure Travis by creating a .travis.yml 

    ![alt tag](https://github.com/pawpepe/testingTools-/blob/master/Screen%20Shot%202016-06-24%20at%2011.34.35%20AM.png)


 






https://www.sitepoint.com/testing-javascript-jasmine-travis-karma/ 

# Mocha 

1. Go to admin account 

2. Make sure to have Node JS installed just like for Karma/Travis/Jasmin set up

3. Run 


         npm config set strict-ssl false
         sudo npm install mocha 

4. We need a library for assertions, as they are not natively supported in Mocha:

         npm install chai

5. We also need a library for test doubles:

         npm install sinon

6. Optionally, install Karma:
 
         npm install karma-mocha karma-firefox-launcher --save-dev

7. Make a directory named 'test'. This is where the tests for your application should live.

8. To run tests from the command line, type:

         mocha

9. For test examples and more options, check out [the official Mocha documentation](https://mochajs.org/#getting-started). Also take a look at Mocha's awesome list of [test reporters](https://mochajs.org/#reporters) (especially the [JSON reporter](https://mochajs.org/#json))



    
  
  