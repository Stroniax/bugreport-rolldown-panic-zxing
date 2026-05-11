```powershell
git init
yarn init --workspace
cd ./packages
yarn create vite poc --template vanilla-ts
cd ..
ri ./packages/poc/node_modules -force -recurse
yarn install
yarn workspace poc add @zxing/browser
git add . && git commit -m 'scaffold & install zxing'
```
