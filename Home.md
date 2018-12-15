# React Native 環境構築メモ  
## React Nativeのインストール
`npm install -g react-native-cli`

## プロジェクトの作成と実行環境の追加
`react-native init dairy`  
`react-native run-ios`  
`react-native run-android`  

## git clone時
`npm install`で動くはず  

## 追加module  
`npm i -S react-native-router-flux`  
`npm i -S react-native-vector-icons`  
`npm install react-native-datepicker --save`
`npm install rnpm -g`  
`rnpm link react-native-vector-icons`  
`npm install --save realm`  
`react-native link realm`  
`rnpm link realm`  

## realmバク対応  
現バージョンだとrealmがsimulatorで動かない模様。そのため、moduleの資産を修正する。　　

~/node_modules/realm/src/RealmJS.xcodeproj/project.pbxproj  
863行目を以下に修正。

`shellScript = "if [[ -d \"$HOME/.asdf/shims\" ]]; then\n  export PATH=$HOME/.asdf/shims:$PATH\nfi\n\n[ -z \"$NVM_DIR\" ] && export NVM_DIR=\"$HOME/.nvm\"\n\nif [[ -s \"$HOME/.nvm/nvm.sh\" ]]; then\n  . \"$HOME/.nvm/nvm.sh\"\nelif [[ -x \"$(command -v brew)\" && -s \"$(brew --prefix nvm)/nvm.sh\" ]]; then\n  . \"$(brew --prefix nvm)/nvm.sh\"\nfi\n \nif [[ \"$(command -v nvm)\" ]]; then\n nvm install 7.10.0\nfi\n \n node ../scripts/download-realm.js ios --sync";`  