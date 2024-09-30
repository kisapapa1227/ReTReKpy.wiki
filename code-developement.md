だいたい 09202024 までの作業
* 検索結果をテキストファイルとして保存（暫定->データベース化）
* 反応経路の可視化
* 出力結果を pdf/pptx で保存

exe.py を変更
* cui = sys.argv[8]、csv = sys.argv[9]、substance = sys.argv[13] を受け取る。
* if cui==False:でOriginal(print_route_HTML) の処理を行う。それ以外は、myPrint_route_HTMLを呼び出す。
* if cui==True: で、外部コマンドで、makeReports/routeAnalyzer.py を呼び出し、レポートを作成。
**********************************************
myPrint_route_HTMLで、中間ファイル substance.txt を作成。<br>
route:#id<br>
smile1,smile2,>,smil3<br>
...</br>
を作成する。
**********************************************
make_reports/routeAnalyzer.py<br>
substance.txt -> 後処理 -> 反応経路の解析、smiles の画像作成 -> pdf/ppt への可視化<br>
データベース化などを含めて要検討





