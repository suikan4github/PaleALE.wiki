2024年3月現在、SSHでリモート接続したサーバー上のPDFを表示できない問題が観測されています。

2022年にPaleALEをリリースした当時は、このような問題はありませんでした。詳細は不明ですが、以下の1行をsettings.jsonに追加すると解決しました。
````JSON
"remote.SSH.useExecServer": false,
````
GUIから設定することもできます。その場合はチェックを外してください。

![image](https://github.com/suikan4github/PaleALE/assets/26223147/b1ba5150-08e4-4848-9b8a-347e27f43e0b)

この問題は、2020年ごろにも[LaTex-Workshop#2206](https://github.com/James-Yu/LaTeX-Workshop/issues/2206)にて指摘されています。その際はかなり迷走したように見受けられ、あまりきれいではないワークアラウンドが提案されています。この問題はどうやらVS Codeのremote SSHの実装に依存しているようで、問題が鎮静化したためIssueはクローズされています。

2024年になって問題が再発した根本理由は不明です。
