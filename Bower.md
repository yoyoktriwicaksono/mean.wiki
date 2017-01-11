# Bower
Bower is a package manager tool, designed to download and maintain frontend,
third-party libraries.  
If you don't have nodejs installed, you have to install it first since bower run on nodejs

1. Install Bower
```
npm install bower -g
```
2. Create .bowerrc file  
Bower installation process downloads the packages content and automatically place them under a bower_components default folder in the root application folder. Since these are frontend packages that should be served as static iles, and considering that our MEAN application only serves static iles placed under the public folder, you will have to change the default installation location for Bower packages. Coniguring the Bower installation process is done using a dedicated coniguration ile called *.bowerrc*.  
To install your frontend packages in a different location, go to the root folder of your application and create a ile named *.bowerrc* that contains the following lines of code:
```
{
    "directory": "public/lib/"
}
```
3. Create bower.json  
Once you have Bower installed, it's time to learn how to use it. Like npm, Bower uses a dedicated JSON ile to indicate which packages and what versions to install. To manage your frontend packages, go to the root folder of your application and create a ile named *bower.json* containing the following lines of code:  
```
{
  "name": "angularjs1",
  "description": "tutorial angularjs1",
  "main": "index.js",
  "authors": [
    "yoyok.thewicaksono@gmail.com"
  ],
  "license": "MIT",
  "homepage": "https://github.com/yoyoktriwicaksono/mean",
  "ignore": [
    "**/.*",
    "node_modules",
    "bower_components",
    "public/lib/",
    "test",
    "tests"
  ],
  "dependencies": {
    "angular": "^1.6.1"
  }
}
```
Another option is using init to cretae *bower.json* file automatically using bower.  
```
bower init
```
You'll have several questions to be answered, just *enter* if you aggree.  
4. install package  
If you already have *bower.json* with dependencies, then you can install all the dependencies using :  
```
bower install
```
Another option is install the dependency manually, course once the *bower.json* is created, you could install the dependency.
```
bower install angular --save
```
It will download the latest angular 1 and download to *public/lib* folder and add dependency line to *bower.json*.

