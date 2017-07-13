Welcome to the exp1part3group1 wiki!
## Websocketのコード使い方
* 必要環境   
 phpをコマンドプロンプトから実行できる環境

* テスト用サーバー使い方   
　* 必要なもの   
　　sawada branchにあるserver.php   
　 sawada branchにあるvendorフォルダの中身階層構造そのままで全て   
　* 実行の仕方   
　　1. phpコマンドを使って、server.phpを実行   
　　2. webSocketのクライアント用ページをブラウザで読み込み  
　　3. コンソールログでconnection establishとか出てたら成功。  

* 問題点   
　ファイルのオブジェクトがwebsocketによってそのまま受け渡せず、"[Filelist object]"と言う文字列が受け渡されている。  
ここが参考になるかもしれない  
http://amaraimusi.sakura.ne.jp/note_prg/JavaScript/file_binary.html  
