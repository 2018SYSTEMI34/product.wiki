#環境構築メモ
react-native init dairy
react-native run-ios
react-native run-android

npm i -S react-native-router-flux
npm i -S react-native-vector-icons
npm install react-native-datepicker --save

npm install rnpm -g
rnpm link react-native-vector-icons

npm install --save realm
react-native link realm
rnpm link realm

node_modules/realm/src/RealmJS.xcodeproj/project.pbxproj
863
shellScript = "if [[ -d \"$HOME/.asdf/shims\" ]]; then\n  export PATH=$HOME/.asdf/shims:$PATH\nfi\n\n[ -z \"$NVM_DIR\" ] && export NVM_DIR=\"$HOME/.nvm\"\n\nif [[ -s \"$HOME/.nvm/nvm.sh\" ]]; then\n  . \"$HOME/.nvm/nvm.sh\"\nelif [[ -x \"$(command -v brew)\" && -s \"$(brew --prefix nvm)/nvm.sh\" ]]; then\n  . \"$(brew --prefix nvm)/nvm.sh\"\nfi\n \nif [[ \"$(command -v nvm)\" ]]; then\n nvm install 7.10.0\nfi\n \n node ../scripts/download-realm.js ios --sync";
