## [CI](https://github.com/LeoAndo/AndroidAppTemplate/blob/develop/.github/workflows/ci.yml)

全てのフレーバーでビルドすると時間がかかるため、developmentのみビルドしています。<br>

https://github.com/LeoAndo/AndroidAppTemplate/blob/develop/.github/workflows/ci.yml#L52:L64<br>
のアップロード設定を行い、Actionから成果物のダウンロードが可能です。<br>
ex: https://github.com/LeoAndo/AndroidAppTemplate/actions/runs/4335438299<br>

<img width="752" alt="スクリーンショット 2023-02-26 0 42 30" src="https://user-images.githubusercontent.com/16476224/221366040-6c519c4e-fd54-40c0-b17a-89cf597bebd8.png">

## [CD](https://github.com/LeoAndo/AndroidAppTemplate/blob/develop/.github/workflows/release.yml)
[tag](https://github.com/LeoAndo/AndroidAppTemplate/tags) の新規作成をトリガーにリリース署名されたapkとaabファイルを作成しAssetsとして公開されます。<br>
ex: https://github.com/LeoAndo/AndroidAppTemplate/releases/tag/v1.0.2

<img width="293" alt="スクリーンショット 2023-03-05 19 04 17" src="https://user-images.githubusercontent.com/16476224/222953953-b2e1dbf9-cac1-4bc1-939d-daf7f284a791.png">