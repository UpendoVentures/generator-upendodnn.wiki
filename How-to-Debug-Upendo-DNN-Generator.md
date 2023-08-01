If you're working on the Upendo DNN Generator, you may find yourself wanting to debug certain workflows or use cases.  When this is the case, in addition to the [Yeoman debugging method](https://yeoman.io/authoring/debugging.html), you really have two options.  

## Option 1: Do it the Old School Way  

Do you remember before we had all of these shiny toolkits and browser tools to help us write client-side code?  Well, it doesn't matter if you don't.  

When you want to debug something quickly, you can simply emit some text values and/or forced error messages to provide more information.  

Then, run the code to see those values.  Remove them, then debug the next thing.  

This is quick, easy, and effective.  However, please remember to remove your debugging statements.  :)  

## Option 2: Run the Debugger  

Now, if you want a more comprehensive debugging experience, this project supports that too!  

1. Open the source code using [Visual Studio Code](https://code.visualstudio.com/download).  
2. In VS Code, click on the **Run and Debug** section.  

![image](https://github.com/UpendoVentures/generator-upendodnn/assets/938023/f711b1ab-57eb-42a8-82e1-22c01e194f48)  

3. Click on the `create a launch.json file` link.  

![image](https://github.com/UpendoVentures/generator-upendodnn/assets/938023/c1934031-c0ca-4584-b76c-e5544ddf6b68)  

4. Update the new launch.json file with the code below:  

```  
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug upendodnn",
            "type": "node",
            "request": "launch",
            "program": "${workspaceRoot}/node_modules/yo/lib/cli.js",
            "args": [
              "upendodnn",
              "--skip-install"
            ],
            "cwd": "<your work dir>",
            "console": "externalTerminal",
            "internalConsoleOptions": "neverOpen",
            "stopOnEntry": false
          }
    ]
}
```  

5. Replace `<your work dir>` with the root directory of where the solution structure was created using Upendo DNN Generator.  
6. Run the code and enjoy your debugging experience!  

#### References:  

- https://www.andrewconnell.com/blog/debugging-yeoman-generators-with-visual-studio-code/  
- https://yeoman.io/authoring/debugging.html  
