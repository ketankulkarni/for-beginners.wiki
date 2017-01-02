##About Meteor  
Meteor is a full-stack JavaScript platform for developing modern web and mobile applications. Meteor includes a key set of technologies for building connected-client reactive applications, a build tool, and a curated set of packages from the Node.js and general JavaScript community.  

##Application Structure     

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

imports

Any directory named imports/ is not loaded anywhere and files must be imported using import.

node_modules

Any directory named node_modules/ is not loaded anywhere. node.js packages installed into node_modules directories must be imported using import or by using Npm.depends in package.js.

client

Any directory named client/ is not loaded on the server. Similar to wrapping your code in if (Meteor.isClient) { ... }. All files loaded on the client are automatically concatenated and minified when in production mode. In development mode, JavaScript and CSS files are not minified, to make debugging easier. CSS files are still combined into a single file for consistency between production and development, because changing the CSS file’s URL affects how URLs in it are processed.  
HTML files in a Meteor application are treated quite a bit differently from a server-side framework. Meteor scans all the HTML files in your directory for three top-level elements: <head>, <body>, and <template>. The head and body sections are separately concatenated into a single head and body, which are transmitted to the client on initial page load.  

server

Any directory named server/ is not loaded on the client. Similar to wrapping your code in if (Meteor.isServer) { ... }, except the client never even receives the code. Any sensitive code that you don’t want served to the client, such as code containing passwords or authentication mechanisms, should be kept in the server/ directory.

Meteor gathers all your JavaScript files, excluding anything under the client, public, and private subdirectories, and loads them into a Node.js server instance. In Meteor, your server code runs in a single thread per request, not in the asynchronous callback style typical of Node.

public

All files inside a top-level directory called public/ are served as-is to the client. When referencing these assets, do not include public/ in the URL, write the URL as if they were all in the top level. For example, reference public/bg.png as <img src='/bg.png' />. This is the best place for favicon.ico, robots.txt, and similar files.

private

All files inside a top-level directory called private/ are only accessible from server code and can be loaded via the Assets API. This can be used for private data files and any files that are in your project directory that you don’t want to be accessible from the outside.

client/compatibility

This folder is for compatibility with JavaScript libraries that rely on variables declared with var at the top level being exported as globals. Files in this directory are executed without being wrapped in a new variable scope. These files are executed before other client-side JavaScript files.  

    tests

    Any directory named tests/ is not loaded anywhere. Use this for any test code you want to run using a test runner outside of Meteor’s built-in test tools.

The following directories are also not loaded as part of your app code:

    Files/directories whose names start with a dot, like .meteor and .git
    packages/: Used for local packages
    cordova-build-override/: Used for advanced mobile build customizations
    programs: For legacy reasons

---

###VIEW  

__Routing__  
process of using URLs to drive the user interface (UI)  
URL's functions -  

    Bookmarking - Users can bookmark URLs in their web browser to save content they want to come back to later.
    Sharing - Users can share content with others by sending a link to a certain page.
    Navigation - URLs are used to drive the web browser’s back/forward functions.  

 data on wire???   

<table>
<tr>
<th>
URL</th>                             
<th>matches pattern?</th> 	     
<th> params</th> 	                     
<th>queryParams </th> 
</tr>


<tr>
<td>/</td> 	                            
<td>no</td>
</tr> 

<tr> 	
<td>/about</td>
<td>no</td>   	
</tr> 	

<tr> 		
<td>/lists/</td> 	                     
<td>no</td> 	
</tr> 	
	
<tr> 	
<td>/lists/eMtGij5AFESbTKfkT</td> 	     
<td>yes</td> 	      
<td>{ _id: “eMtGij5AFESbTKfkT”} { }</td>  
</tr> 	

<tr> 	
<td>/lists/1</td> 	                     
<td>yes</td> 	         
<td>{ _id: “1”}{ }</td>  
</tr> 	

<tr>
<td>/lists/1?todoSort=top</td> 	             
<td>yes</td> 	         
<td>{ _id: “1”}</td> 	                 
<td>{ todoSort: “top” }</td>
</tr>  

</table>  

*note - params & queryParams are always string so to use ID first convert it into number...e.g.parseInt(value,10)  

get route information  

    FlowRouter.getRouteName() gets the name of the route
    FlowRouter.getParam(paramName) returns the value of a single URL parameter
    FlowRouter.getQueryParam(paramName) returns the value of a single URL query parameter  


  
















