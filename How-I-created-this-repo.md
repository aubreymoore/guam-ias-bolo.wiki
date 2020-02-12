### Installing reveal.js

1. I logged in to my account at https://github.com created a new repository called **guam-ias-bolo**. Under **settings**, I enabled **GitHub pages** using **master branch** as the source.
2. On my local machine, I opened a terminal and entered the following commands to create a local repository.
```bash
git clone https://github.com/hakimel/reveal.js.git guam-ias-bolo
cd guam-ias-bolo
git remote remove origin
git remote add origin https://github.com/aubreymoore/guam-ias-bolo.git
git push -u origin master
```
### Creating my own slide show in index.html

1. On my local machine, I edited code for the slides in **index.html** and stored images in a directory which is cleverly named **images**. Edits were pushed to GitHub using:
```bash
git add .
git commit -m 'edited index.html and added images'
git push
```
The slide show is now available at https://aubreymoore.github.io/guam-ias-bolo.

### (Optional) Creating a PDF version of the slide show
4. (Optional) I pointed my Chrome browser at https://aubreymoore.github.io/guam-ias-bolo?print-pdf, then selecting File | Print | Save as PDF in the browser's menu and stored the resulting file as guam-ias-bolo/guam-ias-bolo.pdf. Finally, the PDF was pushed to GitHub using:
```bash
git add .
git commit -m 'added pdf version of slide show'
git push
```
The PDF is now available at https://github.com/aubreymoore/guam-ias-bolo/blob/master/guam-ias-bolo.pdf.

You can download this PDF file and use just about any PDF reader to make the presentation in **presentation mode**.
 

