# STEP1: Change Application id
example: https://github.com/LeoAndo/AndroidAppTemplate/pull/76/

# STEP2: [create release.keystore](https://developer.android.com/studio/publish/app-signing?hl=ja#generate-key)

please spec file name is `release.keystore`.**(required)**<br>
please put `release.keystore` at Project Root Directory. **(Optional)** <br>

# STEP3: create repository secrets

<img width="1179" alt="スクリーンショット 2023-03-05 18 55 11" src="https://user-images.githubusercontent.com/16476224/222953599-0bcc6e3d-ae91-4f21-a305-7e06394a141c.png">

`ANDROID_STORE_BASE64` value is this command result
```
cat release.keystore | base64
```
repository secrets value used Github Action CI /CD.

# STEP4: Workflow permissions: set 「read and write permissions」
<img width="795" alt="スクリーンショット 2023-07-28 21 40 06" src="https://github.com/LeoAndo/AndroidAppTemplate/assets/16476224/75678996-4651-4853-bc29-e3dd4f1b4ba3">

<img width="819" alt="スクリーンショット 2023-07-28 21 40 09" src="https://github.com/LeoAndo/AndroidAppTemplate/assets/16476224/0e94d86c-637f-4846-a5fa-1a36cd59ece1">


# STEP5: Run App

<img width="437" alt="スクリーンショット 2023-03-05 19 00 37" src="https://user-images.githubusercontent.com/16476224/222953784-33340c4b-0d6c-4e86-9ce5-0c14b58eba74.png">
