Welcome to the generator-upendodnn wiki!

# Want to Build a DNN Extension?  
If you're a DNN developer, all of the instructions you should need are in [the project README](https://github.com/UpendoVentures/generator-upendodnn#readme), including a useful video showing you everything. 

https://github.com/UpendoVentures/generator-upendodnn#readme  

# Want to Help Build this Tool?  
Here are some resources for those of you who would like to help build and iterate on the `upendodnn generator`.  

## Getting Started: Generator Development  

First, get to know how to [write a Yeoman generator](https://yeoman.io/authoring/).  

Next, [install this generator](https://github.com/UpendoVentures/generator-upendodnn#installation).  

Now, you'll want to use your normal cloning technique to clone the repository to your development computer.  

Finally, if you want to test the code you're writing - and you should - then, use the command prompt to navigate to the root folder where the generator project has been cloned in your file system.  Your command to get to the root folder might look like the example below.  

**Command**  
```  
cd C:\MyStuff\UpendoDnnGenerator\source-code\  
```  

Once you're there and you confirm this is the correct working directory, you will run the next command.  You should see a `package.json` in the same root folder, and the first line of real code in that file should `"name": "generator-upendodnn"`.  

**Command**  
```  
npm link  
```  

That's it!  The next time you run the `yo upendodnn` command, you should see your updates and/or errors to debug because of your updates.  :) 

## Frequently Asked Questions  

### What generators are installed already?  

To view a list of the generators you have installed, run the following command:  `yo --generators`  

### Troubleshooting Random Errors with Yeoman  

If you're running into weird issues with Yeoman, you can run the following command to troubleshoot it:  `yo doctor`  

### Switching using `npm link` now throws errors, but worked before the link  

When this happens, it's probably because you're using some older node dependencies.  Delete the `node_modules` folder in the generator source code folder where you're developing (e.g., C:\Work\Generator-UpendoDNN\source-code\node_modules\`).  It's sometimes necessary to reboot as well.  

Next, using the command line, navigate back to the source code folder, and run the `npm install` command.  

Once completed, in the command line window, you should now be able to navigate to your clean/test folder and the `yo upendodnn` command should work, and the running code should be the source code.  

### How do I debug the generator?  

You're in luck... We have a [documentation article on how to debug](https://github.com/UpendoVentures/generator-upendodnn/wiki/How-to-Debug-Upendo-DNN-Generator), just for you!  :) 