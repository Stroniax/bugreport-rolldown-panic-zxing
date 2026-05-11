## Steps to Reproduce

### Run the following commands

```powershell
git init
yarn init --workspace
cd ./packages
yarn create vite poc --template vanilla-ts
cd ..
remove-item ./packages/poc/node_modules -force -recurse
yarn install
yarn workspace poc add @zxing/browser
git add . && git commit -m 'scaffold & install zxing'
```

### Append the following to `main.ts`

```typescript
try {
  await import('@zxing/browser');
} catch (e) {
  console.error(e);
  alert('Error occurred.' + String(e));
}
```

### Run the app

```powershell
yarn workspace poc run dev --open
```
