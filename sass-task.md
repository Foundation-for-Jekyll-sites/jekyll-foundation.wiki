### Features

- Sourcemaps
- Vendor prefixing with autoprefixer
- Concatenation
- Minification
- Asset revisioning

### Notes

Development builds:  
Always writes the concatenated 'app.css' file to the source dir (/assets/css/app.css). The file there is the source file for the 'revision' task when we build for production.  

While in development mode ('npm start') the task will write to the build folder, too (_site/assets/css/)

Production builds:  
Writes only to the source folder. The 'revison' task appends a content hash to the filename and writes it to the build folder.
