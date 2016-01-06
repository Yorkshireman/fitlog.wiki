To run frontend server that works like spring (assuming nodemon is installed - I installed it globally on my machine):  
`nodemon src/app`  

To run node-inspector:  
`node-debug src/app` (browser should automatically open).  

To run both together effectively:  
1. In one tab run `nodemon --debug src/app`  
2. In another tab `node-inspector` and copy/paste the given url into a browser window.  
- The server will now serve the app on port 3000 (and update with any file changes) and the debugger will run in the other, already opened, tab.  


 

