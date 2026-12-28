# chemi RECEPTEBI
es aris saiti sadac chemi sakvareli sakvebis receptebi ikneba mocemuli

## shecdomis gasworeba
git config --global user.name "Luka Kapanadze"
mkdir chemi-receptebi
cd chemi-receptebi
git init
git add .
git commit -m "davamate menu"
git remote add origin https://github.com/luka/chemi-receptebi.git
git branch -M main
git push -u origin main

## refleksia
git aris api, github aris vebsaiti.
git add files amzadebs rom sheinaxos informacia, git commmit chvengan miwodebul informacias inaxavs terminalshi.
vfikrob ariko rtuli.

## shecdomebis gasworeba 2
git switch -c desertebi
git add .
git commit -m "davamate desertebi"
git switch main
git merge desertebi
git branch -d desertebi
git merge feri
git merge --abort

## refleksia 2
shtoebze vmushaobt radgan gvinda gamovcadot axali ideebi ise rom main shtos problema ar sheekmnas.
gilakit da terminalit movagvare konflikti.
pr gvchirdeba rom ar gamogveparos aranairi shecdoma da chvenma saitma yvelanairi sheferxebis gareshe imushaos.