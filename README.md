# wazo-react-native-demo

> [!NOTE]
> This repository is community-maintained.
> Have questions or need help? Join us on [Mattermost](https://mm.wazo.community/wazo-platform/)

A simple demonstration of Wazo's SDK with React Native

## Running

```sh
yarn install
yarn start
```

In another terminal:

```sh
yarn android
# or
yarn ios
```

## iOS build issues

To fix the React build, add the React scheme in Xcode: Product > Scheme > Manage Schemes.

To fix the glog build:

```sh
cd node_modules/react-native/third-party/glog-0.3.4
sh ../../scripts/ios-configure-glog.sh
```
