1. I created a new repository on GitHub called **guam-ias-bolo**. Under **settings**, I enabled **GitHub pages** using **master branch** as the source.
2. On my local machine, I opened a terminal and did the following:
```bash
git clone https://github.com/hakimel/reveal.js.git guam-ias-bolo
cd guam-ias-bolo
git remote remove origin
git remote add origin https://github.com/aubreymoore/guam-ias-bolo.git
git push -u origin master
```
3. On my local machine, I edited code for the slides in **index.html** and stored images in a directory which is cleverly named **images**. Edits were pushed to GitHub using:
```bash
git add .
git commit -m 'edited index.html and added images'
git push
```
The slide show is now available at https://aubreymoore.github.io/guam-ias-bolo.
4. (Optional) I created a PDF version of the slide show pointing my Chrome browser at https://aubreymoore.github.io/guam-ias-bolo?print-pdf, then selecting File | Print | Save as PDF in the browser's menu and stored the resulting file as guam-ias-bolo/guam-ias-bolo.pdf. Finally, the PDF was pushed to GitHub using:
```bash
git add .
git commit -m 'added pdf version of slide show'
git push
```

 

