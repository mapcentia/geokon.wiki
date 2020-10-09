Herunder følger en vejledning i at få Vidi op at køre på Windows (testet på Win 7 og Win10)

**Installer Node og Npm:**   
[https://nodejs.org/dist/v14.10.1/node-v14.10.1-x64.msi](https://nodejs.org/dist/v14.10.1/node-v14.10.1-x64.msi)

**Installer Grunt-cli:**  
npm install -g grunt-cli

**Installer Git**  
[https://github.com/git-for-windows/git/releases/download/v2.28.0.windows.1/Git-2.28.0-64-bit.exe](https://github.com/git-for-windows/git/releases/download/v2.28.0.windows.1/Git-2.28.0-64-bit.exe)

**Launch "Git Bash" fra Start (eller hvordan man nu har valgt at bruge Git)**  

**Clone Vidi source til det dir du vil have det i:**  
git clone https://github.com/mapcentia/vidi.git

**Skift til vidi/extensions dir:**  
cd vidi/extensions   

**Clone Geokon extension source:**  
git clone https://github.com/mapcentia/geokon.git

**Skift tilbage til vidi/ dir:**   
cd ..   

**Installer npm moduler:**  
npm install

**Kopier config.js filen til vidi/config dir**  

**Transpile kode og templates:**  
grunt hogan browserify

**Start app'en:**  
node .

**I en browser gå til:**  
http://127.0.0.1:3000/app/geokon/?token=[permatoken]&client=978&locale=da_DK&config=978.json