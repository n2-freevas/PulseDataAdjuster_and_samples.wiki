# Pulse Data Adjuster について
Pulse Data Adjuster (PDA)は、任意のサンプル数を持つデータ対するフィルタイリング・整列・その他加工を行えるクラスオブジェクトライブラリです。
このwikiでは、簡単なサンプルを用いたライブラリの使い方をまとめています。
![](https://drive.google.com/file/d/14ZRGOAINlQRZO1AZqYWPq5lX3u2-2EP5/view?usp=sharing)
# PDAの使い方
## xdf readerについて
xdr_reader.pyは、xdfファイルをPDAで扱えるデータ形式にパースするクラスオブジェクトです。
サンプル:_part_test.pyを参考に使い方を追います。
### クラスオブジェクトxdfReaderの呼び出し
