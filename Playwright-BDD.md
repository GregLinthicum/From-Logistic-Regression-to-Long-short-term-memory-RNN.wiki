# Playwright 


## Playwright BDD
* A.1. [Install Playwright](https://youtu.be/TwuT_YZdr1Y)
* A.2. Install Cucumber for playwright:  npm install playwright @cucumber/cucumber
* A.3. Sample code with Javascript: ![Sample Gherkinn code](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/PlaywrightwithGherkin%3D%3DBDD.JPG)

* B.1. Gherkin implemented in Typescript: Install: npm install playwright @cucumber/cucumber typescript ts-node @types/node
* B.2. Create a tsconfig.json file to configure TypeScript:
`{
  "compilerOptions": {
    "target": "ESNext",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}`
* B.3. Sample code with Typescript: ![Sample Gherkinn code](https://github.com/GregLinthicum/From-Logistic-Regression-to-Long-short-term-memory-RNN/blob/main/WikiBitmaps/PlaywrightwithGherkin%2BTypescript%3D%3DBDD.JPG)
* B.4. Create package.json with the following content:
`"scripts": {
  "test": "cucumber-js --require-module ts-node/register --require ./steps/**/*.ts"
}`
* B.5. Using bash command line execute the script: npm run test 
