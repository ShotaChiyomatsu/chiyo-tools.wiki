# InsertJointsBetween
## 概要
選択した二つのジョイントの間に等間隔で指定した本数のジョイントを配置するツールです。
作成されるジョイントの軸は最初に選択したジョイントの軸と同じになります。

## 起動方法
パスが通っているフォルダの中に入れて`InsertJointsBetween.main()`をPythonのコマンドラインで実行してください。<br>
デフォルトだと`C:\Users\ユーザー名\Documents\maya\2024\scripts`にパスが通っていると思います。<br>
スクリプトを全文コピーしてMayaのスクリプトエディターに張り付けて実行でも大丈夫です。

## 使い方
![InsertJointsBetween](https://github.com/ShotaChiyomatsu/maya-tools-release/assets/63567522/bcb3d7b9-6cfc-463d-b029-e789f068b51e)<br>
Joitnsに追加したいジョイントの本数を入力してInsertボタンで作成出来ます。<br>
Chainにチェックを入れておくとチェーン状に親子付けされます。(チェックを入れない場合は最初に選択したジョイントの子に設定されます)


