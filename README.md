# UltraComboEditor: DataTable データのバインド

UltraComboEditor に `DataTable` をバインドするサンプルです。
`DataSource` に `DataTable` を設定し、`ValueMember` に値の列、`DisplayMember` に表示する列を指定します。
このサンプルでは、`ID` を値、`City` を表示テキストにしています。また、ボタンのクリックで、選択項目の値とテキストを取得して出力します。

詳しい解説は、KB 記事「[UltraComboEditor: DataTable データのバインド](https://kb.jp.infragistics.com/?p=7211)」を参照してください。

## ポイント

- [Form1.cs](UltraComboEditor_Demo_CS/Form1.cs): `Form1_Load` で `DataSource`、`ValueMember`、`DisplayMember` を設定しています。`getData` が、10 行のデータを持つ `DataTable` を作ります。`button1_Click` が、`Value` と `Text` を `Debug.WriteLine` で出力します。

## 実行方法

Visual Studio でソリューション `UltraComboEditor_Demo_CS.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics Windows Forms v21.1 (Infragistics4.Win.UltraWinEditors.v21.1 など) を参照しています。参照先の DLL は含まれていないため、Infragistics Ultimate UI for Windows Forms をインストールしたうえで、参照を解決してください。
作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
