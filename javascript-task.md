### Features

- Sourcemaps
- JavaScript ES6 (2015) support with Babel
- Concatenation
- Minification
- Asset revisioning

### Notes

Development builds:  
Always writes the concatenated 'all.js' file to the source dir (/assets/js/all.js). The file there is the source file for the 'revision' task when we build for production.  

While in development mode ('npm start') the task will write to the build folder, too (_site/assets/js/)

Production builds:  
Writes only to the source folder. The 'revison' task appends a content hash to the filename and writes it to the build folder.
