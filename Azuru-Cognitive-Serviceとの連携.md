このアプリケーションでは、様々なレスポンスに音声を用いています。
その音声の生成のために、Azure Cognitive ServiceのSpeechを利用しています。
ここでは、連携を行うためにやることと、テスト動作について簡単に紹介します。

# 連携
## Microsoft Azureの開始
これは単純に https://azure.microsoft.com/ からアカウントを作ってもらうということです。  
アカウントの作り方は書きません。

## Speechリソースの追加
アカウントが作成できたら、Speechにアクセスするためにリソースを作ります。  
1. https://portal.azure.com/ を開き、リソースの作成を押します。
1. 検索ボックスに`Speech`と入力し、サジェストの一番上をクリックします。
1. 作成をクリックし、必要な事項を入力したら、ページ最下部にある作成を押しましょう
以上でリソースの追加が可能です。  
**リソースグループ**は、その場で適当に作って構いません。既存にあるものを使用してもよいです。

## キーとレギオンの取得 & Unityにセット
リソースの作成ができたら、 https://portal.azure.com/#blade/HubsExtension/BrowseAll に先ほど作成したリソースがあるはずです。先ほど作成したリソースをクリックしてください。  
すると、リソースの詳細情報が出てきたはずです。リソース管理の下にある`キーとエンドポイント`をクリックしてください。
注意書きにもあるように、そこにある情報は**他人に知られると悪用される情報**です。注意して取り扱ってください。  
ここまで来たら、プロジェクトのUnityを開き、[Hierarchy]>[AdditionalInfo]>AudioController を選択してください。  
先ほどのページにある**キー1(もしくはキー2)**を AudioController>Audio Controller (Script) > Subsc Key に貼り付けてください。  
同様に**場所**を Region　に貼り付けて下さい。  

以上で連携作業は終了です。

# テスト動作
上記を行うことで、音声合成ができるようになりましたが、実際に音声合成を行う操作は音声コマンドに含まれていません。  
新規の命令をMRTKを使って作成し、 SpeechInputHandler_Globalに追加してください。  
その際、Responseの`None(Object)`には [Hierarchy]>[AdditionalInfo]>AudioController を選択し、
`No Function`には [AudioController]>SynthesizeAudio (string) を選択してください。  
入力欄に読み上げたい文章を日本語で入れて下さい。英語を入れると、日本語っぽい発音で読み上げをします。