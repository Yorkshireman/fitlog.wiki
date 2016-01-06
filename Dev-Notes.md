To run a basic node server that serves up the code once and does not respond to file changes:  
`node src/app`  

To run frontend server that works like spring (assuming nodemon is installed - I installed it globally on my machine):  
`nodemon src/app`  

###Debugging  
To run node-inspector:  
`node-debug src/app` (browser should automatically open).  

To run both together effectively:  
1. In one tab run `nodemon --debug-brk src/app`  
- The `brk` flag is to fix a 'bug' where, when writing `debugger` in the code to set a breakpoint (see below), the server restarts so fast, the inspector doesn't stop at the `debugger` breakpoint.    
2. In another tab `node-inspector` and copy/paste the given url into a browser window.  
- The server will now serve the app on port 3000 (and update with any file changes) and the debugger will run in the other, already opened, tab. Leave the inspector running in that console tab.  
  
Breakpoints can be manually added in the Inspector, or they can added in the code simply by writing `debugger;` on its own line anywhere in the code.  

The main feature of this method of debugging is that you can open the console (on the Node Inspector page) and inspect the scope's variables.

 

