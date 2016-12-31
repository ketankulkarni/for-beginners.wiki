Welcome to the for-meteor wiki!  
Meteor is a full-stack JavaScript platform for developing modern web and mobile applications. Meteor includes a key set of technologies for building connected-client reactive applications, a build tool, and a curated set of packages from the Node.js and general JavaScript community.  

**ES2015**  
other name of JavaScript
latest version

__coffee-script__  
little language that transcecompiled into JS  
provide better syntax avoiding the quirky parts of JS  

__File Structure__  
meteor will load all files except imports directory    
create client and server separate directories 
Meteor ensures that any file in any directory named server/ will only be available on the server, and likewise for files in any directory named client/.   

main.js -
contains some important startup modules    

file load order -  

  1  HTML template files are always loaded before everything else
  2  Files beginning with main. are loaded last
  3  Files inside any lib/ directory are loaded next
  4  Files with deeper paths are loaded next
  5  Files are then loaded in alphabetical order of the entire path  

By default, any JavaScript files in your Meteor application folder are bundled and loaded on both the client and the server  











