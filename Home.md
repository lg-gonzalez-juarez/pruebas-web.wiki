# commands

ifconfig 
wget https://raw.githubusercontent.com/asrob-uc3m/tutoriales/master/assets/dotfiles/.bashrc-asrob -O ~/.bashrc-asrob
cp ~/.bashrc ~/.bashrc.orig
echo "source ~/.bashrc-asrob" >> ~/.bashrc
gedit .bashrc
gedit .bashrc-asrob 

cd repos/
rm -rf forty-jekyll-theme/
ls
cd pruebas-web/
ls


history 
reset
echo "cd repos" > comandos.sh
cd repos/pruebas-web/

cd
gedit comandos.sh 
chmod +x comandos.sh 
ls
reset

cat comandos.sh 
./comandos.sh 
reset
gedit ./comandos.sh 
ls

cat comandos.sh 
cp comandos.sh buscar-cosas.sh
ls
gedit buscar-cosas.sh 
./buscar-cosas.sh "my"
gedit buscar-cosas.sh 

mv buscar-cosas.sh buscar-texto.sh 
reset
ls

./buscar-texto.sh my
cat ./buscar-texto.sh
cd repos/pruebas-web; grep -nri "my" *

cd -
gedit buscar-texto.sh 
./buscar-texto.sh my
gedit buscar-texto.sh 
./buscar-texto.sh my
reset
./buscar-texto.sh my
gedit buscar-texto.sh 
./buscar-texto.sh my
reset
./buscar-texto.sh my
gedit buscar-texto.sh 
reset
./buscar-texto.sh my
cat ./buscar-texto.sh 
ls
cat comandos.sh 
cat ./buscar-texto.sh 
gedit ./buscar-texto.sh 
./buscar-texto.sh my
gedit ./buscar-texto.sh 
./buscar-texto.sh my
gedit repos/pruebas-web/README.md 
cd repos/
ls

cd forty-jekyll-theme/
git diff
gedit _config.yml 
bundle exec serve
bundle exec jekyll serve
cd ..
git clone https://github.com/lg-gonzalez-juarez/pruebas-web

cd pruebas-web/
n
nautilus .
ls
bundle exec jekyll serve
ls
git status 

rm -rf .sass-cache/
rm -rf _site/
rm Gemfile.lock 
git status 
git add *
   82  git commit -m"add all"
   83  git config --global user.email "lg.gonzalez.juarez@gmail.com"
   84  git config --global user.name "lg-gonzalez-juarez"
   85  git commit -m"add all"
   86  git push 
   87  git status 
   88  gedit .gitignore
   89  git status 
   90  git add .gitignore 
   91  git commit -m"add .gitignore" 
   92  git push 
   93  cd ..
   94  git clone https://github.com/git/git
   95  cd 
   96  ls
   97  gedit .bashrc-asrob 
   98  cd repos/pruebas-web/
   99  ls
  100  cd repos/
  101  ls
  102  cd pruebas-web/
  103  ls
  ls *.md
  gedit index.md
  gedit elements.md 
  git push
  git status 
  git commit -a

  110  cd repos/pruebas-web/
  111  cd ..
  112  comandos
git clone https://github.com/git/git
git push 
ls
  116  cd ..
 git push 
 git status 
 bundle exec jekyll serve
  cd repos/
  bundle exec jekyll serve
  122  git clone https://github.com/git/git
  123  git push 
cd pruebas-web/
ls
git push 
bundle exec jekyll serve
ls
cd ..
ls
cd ..
ls
comandos
cat ./buscar-texto.sh 
cd repos/pruebas-web/
ls
gedit elements.md
gedit landing.md
gedit README.md
ls *.md
gedit generic.md
gedit index.md
  143  git push 
  144  bundle exec jekyll serve
git commit -m"add .gitignore" 
git commit
ls *.md
gedit elements.md
cd repos/
ls
cd pruebas-web/
ls
gedit landing.md 
git status
cd ...
cd ..

ls
cd
gedit .bashrc
gedit .bashrc-asrob 
cd repos/pruebas-web/
bundle exec jekyll serve
git status
tp
gtp
git status
git diff
git add -u
git commit -m "si segundo commmit"
git log -n 2
git push
 history
history > ~/ficherito